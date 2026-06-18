# brpc RDMA `block_pool` 实现分析

本文基于 `brpc/src/brpc/rdma/block_pool.h` 和 `brpc/src/brpc/rdma/block_pool.cpp`，梳理 `block_pool` 的设计目标、核心数据结构、分配与释放路径，以及底层内存的生命周期和管理方式。

相关源码入口：

- `brpc/src/brpc/rdma/block_pool.h`
- `brpc/src/brpc/rdma/block_pool.cpp`
- `brpc/src/brpc/rdma/rdma_helper.cpp`

## 1. 设计目标

`block_pool` 是 brpc RDMA 路径下使用的内存池。它解决的核心问题是：

- RDMA 只能直接访问已经注册过的内存。
- 如果每次发送或接收都临时 `malloc` 再 `ibv_reg_mr`，开销会非常大。
- 因此 brpc 先批量申请一大块连续内存并注册成 RDMA MR，再从这块已注册内存里切出固定大小的 block 供 `IOBuf` 和 RDMA 收发路径使用。

从实现上看，`block_pool` 不是按字节分配的通用内存池，而是一个定长块分配器：

- 支持三种 block 大小：
  - `8KB`，默认类型
  - `64KB`
  - `2MB`
- 当申请大小不是这三种之一时，选择“不小于请求大小的最小 block”。
  - 例如申请 `9KB`，实际会分配一个 `64KB` block。

## 2. 整体结构

可以把 `block_pool` 理解成三层结构：

1. `Region`
2. 全局空闲链表 `idle_list`
3. 线程本地缓存 TLS，仅用于 `8KB` block

整体关系如下：

```text
                        +----------------------+
                        |     block_pool       |
                        +----------------------+
                                   |
               +-------------------+-------------------+
               |                                       |
         +-----------+                           +-------------+
         | g_regions |                           |   g_info    |
         +-----------+                           +-------------+
               |                                       |
     +---------+---------+                  +----------+-----------+
     |                   |                  |                      |
 Region[0]           Region[1]          idle_list[type][bucket]   locks
 type=8KB            type=64KB          idle_size[type][bucket]
 id=lkey0            id=lkey1
 start=A             start=B
     |                   |
 registered MR       registered MR
     |
 +---+-----------------------------------------------------------+
 |                      region memory                             |
 |  bucket0 slice | bucket1 slice | bucket2 slice | bucket3 slice |
 +---------------------------------------------------------------+
```

## 3. 核心数据结构

### 3.1 `Region`

`Region` 描述一块已经申请并完成 RDMA 注册的大块内存。

关键字段：

- `start`：region 起始地址
- `size`：region 总大小
- `block_type`：当前 region 对应的 block 规格
- `id`：RDMA 的 `lkey`

这意味着：

- 一个 region 只服务一种 block size。
- 不同 block size 的内存不会混在一个 region 里。
- region 是 RDMA 注册和管理的基本单位。

### 3.2 `IdleNode`

`IdleNode` 表示一段空闲内存：

- `start`：空闲段起始地址
- `len`：空闲段长度
- `next`：单链表指针

它不是复杂的伙伴系统或 slab 元数据，而是一个非常轻量的空闲段链表节点。

初始情况下，每个 bucket 对应一个大空闲段。分配时从这个空闲段头部切掉一个 block。

### 3.3 `GlobalInfo`

`GlobalInfo` 为每种 block size 维护：

- `idle_list[type][bucket]`：全局空闲链表
- `lock[type][bucket]`：每个 bucket 一把锁
- `idle_size[type][bucket]`：该 bucket 当前空闲字节数
- `extend_lock`：扩容锁

这个结构体现了两个设计点：

- 按 block size 分池
- 按 bucket 分片，降低多线程竞争

### 3.4 TLS 缓存

只有默认 `8KB` block 使用线程本地缓存：

- `tls_idle_list`
- `tls_idle_num`

目的是让最常见的 block 分配和释放尽可能不走全局锁。

## 4. 初始化流程

初始化发生在 `rdma_helper.cpp` 中：

```text
GlobalInit
  -> InitBlockPool(RdmaRegisterMemory)
      -> 初始化 g_info 和各类锁
      -> ExtendBlockPool(initial_size_mb, BLOCK_DEFAULT)
          -> posix_memalign 申请大块内存
          -> ibv_reg_mr 注册整块 region
          -> 保存 lkey 到 Region.id
          -> 将 region 按 bucket 均分
          -> 每个 bucket 放入一个初始 IdleNode
```

这里有两个关键点：

- 底层内存是通过 `posix_memalign` 申请的，并且要求 `4096` 字节对齐。
- RDMA 注册是对整个 region 一次完成，不是对单个 block 注册。

## 5. Region 是如何管理的

### 5.1 Region 的含义

在 `block_pool` 中，region 表示一次大块内存申请的结果，也是一次 RDMA 注册的单位。

一个 region 的生命周期通常是：

1. `posix_memalign` 分配一大块连续内存
2. 调用回调 `RdmaRegisterMemory`
3. 通过 `ibv_reg_mr` 将整个 region 注册为 MR
4. 保存 `lkey`
5. 将 region 分成多个 bucket slice，挂入空闲链表

图示如下：

```text
Region0
+------------------- 1GB registered MR -------------------+
| bucket0 slice | bucket1 slice | bucket2 slice | bucket3 slice |
+---------------------------------------------------------+
^                                                         ^
start                                                   end

Region metadata:
- start = region_base
- size  = 1GB
- block_type = 8KB
- id = lkey
```

### 5.2 Region 与 block 的关系

需要特别注意：

- block 本身不保存 MR 元数据
- block 只是一段地址范围
- 当需要知道某个 block 属于哪个 MR 时，通过地址反查所属 region

也就是说：

```text
buf pointer
  -> GetRegion(buf)
  -> region.id
  -> lkey
```

这个设计减少了单个 block 的元数据开销，但查找 region 时需要线性扫描 `g_regions`。

### 5.3 Region 数量限制

实现里最多支持 `16` 个 region。

这是因为：

- `GetRegion()` 通过线性扫描判断地址落在哪个 region 内
- region 越多，这个查找成本越高
- 作者明确不希望用户过度依赖运行时扩容

因此更推荐：

- 尽量预估 RDMA 内存使用量
- 尽量让 pool 初始容量足够大
- 尽量少混用多种 block size

## 6. bucket 是如何组织的

为了降低锁竞争，`block_pool` 把每个 region 按 bucket 均分。

假设：

- `g_buckets = 4`
- `region_size = 1GB`

则该 region 会被分成 4 段，每段 `256MB`：

```text
region: [ bucket0 | bucket1 | bucket2 | bucket3 ]
```

初始化时，每个 bucket 挂一个 `IdleNode`：

```text
idle_list[BLOCK_DEFAULT][0] -> [start=A0, len=256MB]
idle_list[BLOCK_DEFAULT][1] -> [start=A1, len=256MB]
idle_list[BLOCK_DEFAULT][2] -> [start=A2, len=256MB]
idle_list[BLOCK_DEFAULT][3] -> [start=A3, len=256MB]
```

### 6.1 分配时如何选择 bucket

分配时使用随机 bucket：

```text
index = fast_rand() % g_buckets
```

目的很直接：让多线程尽量打散到不同 bucket，避免所有线程抢一把锁。

### 6.2 释放时如何定位 bucket

释放时不是随机，而是通过地址反推：

```text
index = ((buf - region.start) * g_buckets) / region.size
```

这是成立的，因为 region 初始化时本来就是均匀切成多个 bucket slice。

## 7. 分配路径

### 7.1 按请求大小选 block 类型

入口 `AllocBlock(size)` 的逻辑很简单：

```text
AllocBlock(size)
  -> size <= 8KB   ? BLOCK_DEFAULT
  -> size <= 64KB  ? BLOCK_LARGE
  -> size <= 2MB   ? BLOCK_HUGE
  -> else fail
```

也就是说它是典型的“size class”分配。

### 7.2 默认 `8KB` block 的 TLS 快路径

当申请的是默认 block：

```text
线程 alloc(4KB)
  -> 归类到 8KB
  -> TLS cache 有空闲块？
     -> 有：直接返回
     -> 无：走全局 bucket
```

如果 `tls_idle_list` 非空，直接从 TLS 链表头取一个 block，完全不需要全局锁。

### 7.3 全局分配路径

当 TLS 没有可用 block，或者申请的是 `64KB / 2MB` block 时，会进入全局分配流程：

```text
alloc
  -> 随机选择 bucket
  -> 获取 bucket 锁
  -> 检查 idle_list[type][bucket]
     -> 有空闲段：从头部切一个 block
     -> 没有空闲段：
        -> 获取 extend_lock
        -> 扩一个新 region
        -> 再尝试分配
```

### 7.4 切块方式

它的切块方式不是从空闲链表里查找最优块，而是对链表头做线性切分：

分配前：

```text
IdleNode(start=A0, len=256MB)
```

分配一个 `8KB` 后：

```text
返回 ptr = A0
IdleNode(start=A0+8KB, len=256MB-8KB)
```

如果 `len` 正好等于一个 block，则这个 `IdleNode` 会被直接移除。

### 7.5 TLS 批量预取

对于默认 `8KB` block，全局分配完成后，还会顺手把当前 bucket 中一部分“整块节点”挪到 TLS：

```text
global bucket -> TLS cache
```

这样后续同线程的多个小块申请就不必每次加全局锁。

## 8. 释放路径

### 8.1 先判断 block 属于哪个 region

释放时，第一步是 `GetRegion(buf)`：

- 在 `g_regions` 数组中线性扫描
- 找到地址所在的 region
- 得到 `block_type`
- 也间接得到了 region 的 `lkey`

如果找不到所属 region，则返回 `ERANGE`。

### 8.2 `8KB` block 的释放策略

默认 block 优先回线程本地缓存：

```text
free(8KB block)
  -> tls_idle_num < 上限？
     -> 是：直接放回 TLS
     -> 否：将 TLS 中一半 block 刷回全局，再保留剩余部分
```

第一次使用 TLS 时，还会注册线程退出回调：

```text
butil::thread_atexit(RecycleAll)
```

线程退出时，TLS 中剩余 block 会被统一归还到全局链表。

### 8.3 `64KB / 2MB` block 的释放策略

大块不走 TLS，而是直接回收到对应 bucket 的全局空闲链表：

```text
free(buf)
  -> 根据地址计算 bucket
  -> 获取 bucket 锁
  -> 头插到 idle_list[type][bucket]
```

## 9. 内存管理的本质

如果只从“内存如何被管理”这个角度看，`block_pool` 的核心机制可以概括为：

### 9.1 申请

- 从系统一次申请一整块 region
- region 做 RDMA 注册
- region 按 bucket 均分
- bucket 里的空闲段通过链表维护

### 9.2 分配

- 按 size class 选择 block 类型
- 优先走 TLS
- 否则从全局 bucket 头部切出一个 block

### 9.3 释放

- 默认 block 优先回 TLS
- 大块直接回全局 bucket
- 释放后并不归还给系统

### 9.4 扩容

- 当某个 block type 的 bucket 空了
- 在 `extend_lock` 保护下为该 block type 新建一个 region
- 新 region 注册为新的 MR，拥有新的 `lkey`

### 9.5 销毁

- 测试路径下会统一释放所有 region
- 正常运行时基本是“只扩不缩”

## 10. 这个实现不是做什么的

为了避免误解，需要明确 `block_pool` 不具备以下能力：

- 不是通用 malloc 替代品
- 不是按字节精细管理的分配器
- 不会对空闲块做复杂合并
- 不会在运行中自动 shrink
- 不会主动把空闲 region 归还给系统

它的目标很单纯：为 RDMA 提供低开销、可复用、已注册的定长块内存。

## 11. 内存生命周期图

```text
[进程初始化]
  -> InitBlockPool
  -> 申请 region 内存
  -> ibv_reg_mr 注册
  -> region 进入 g_regions
  -> 空闲区进入 global idle list

[运行时分配]
  -> 从 TLS 或 global idle list 切出一个 block
  -> block 交给 IOBuf / RDMA send/recv

[运行时释放]
  -> 8KB: 优先回线程 TLS
  -> 64KB/2MB: 直接回 global idle list
  -> 线程退出: TLS 剩余块刷回 global

[扩容]
  -> 当前 block type 无可用块
  -> 新建 region
  -> 注册新的 MR
  -> 加入 g_regions 和 idle_list

[销毁]
  -> DestroyBlockPool 中 free(region)
```

## 12. 这个实现的优点

- RDMA 注册成本被摊薄到 region 级别，而不是每个 block 单独注册。
- 分配路径非常短，通常只是链表头切块或 TLS 取块。
- bucket 分片能缓解多线程竞争。
- 默认 `8KB` block 引入 TLS 缓存后，热点路径更快。
- block 自身不带复杂 header，元数据成本低。

## 13. 这个实现的代价与限制

- 有内部碎片。
  - 例如申请 `9KB` 会消耗一个 `64KB` block。
- region 只扩不缩，峰值内存会长期保留在 pool 中。
- `GetRegion()` 是线性扫描，region 过多时性能会下降。
- 不做复杂空闲段合并，设计依赖“固定 block 大小”来控制碎片复杂度。
- 初始只创建默认 block 对应的 region，其他 block type 需要按需扩容。

## 14. 一句话总结

`block_pool` 的本质是一个“按 block size 分层、按 bucket 分片、按 region 完成 RDMA 注册、对默认小块使用 TLS 加速”的定长 RDMA 内存池。

如果只记住最关键的四点，可以概括为：

1. 先申请并注册大块 region，再在 region 内切 block。
2. 一个 region 只对应一种 block size。
3. 默认 `8KB` block 有 TLS 缓存，其他 block 直接走全局桶。
4. 内存释放只是回到 pool，不回到系统，整体是“只扩不缩”的管理模型。
