> Redis 原理：单线程、IO 多路复用、底层数据结构、持久化、复制、集群。
>
> 目标：面试能解释“为什么快、数据怎么存、主从怎么同步”。

------

### 一、Redis 为什么快

```text
1. 纯内存操作
2. 单线程执行命令，无锁竞争/上下文切换
3. IO 多路复用（epoll/kqueue），一个线程处理大量连接
4. 高效数据结构（SDS、跳表、listpack）
5. 协议简单（RESP）
```

```text
单线程指的是“命令执行”单线程
网络 IO 用多路复用
持久化/删除大 key 等有后台线程/子进程
```

### 二、IO 多路复用

```text
传统阻塞 IO：一个连接一个线程，连接多了线程爆炸
IO 多路复用：一个线程监听多个 fd，谁就绪处理谁
Redis 事件循环：aeEventLoop
  → 监听 socket 可读
  → 读请求、解析命令
  → 执行命令
  → 写响应
```

```text
单线程 + 多路复用适合高并发短命令
一个慢命令会阻塞所有请求（KEYS、大 key、Lua 死循环）
```

### 三、底层数据结构

#### String：SDS

```text
SDS（Simple Dynamic String）
  len      已用长度
  alloc    分配长度
  buf      字节数组
优势：O(1) 取长度、二进制安全、预分配、防缓冲区溢出
```

#### List：quicklist

```text
quicklist = 双向链表 + 每个节点一个 listpack
兼顾插入/删除和内存紧凑
```

#### Hash：listpack / 哈希表

```text
元素少：listpack（紧凑）
元素多：哈希表 + 渐进式 rehash
rehash 不是一次完成，分批迁移，避免阻塞
```

#### Set：intset / listpack / 哈希表

```text
全整数且元素少：intset
元素少：listpack
元素多：哈希表
```

#### ZSet：listpack / 跳表 + 哈希表

```text
元素少：listpack
元素多：跳表（按 score 排序）+ 哈希表（key→score）
跳表：多层索引，查询 O(log n)，实现比平衡树简单
```

```text
不要死记阈值，知道“元素少用紧凑结构，元素多用哈希/跳表”
OBJECT ENCODING key 可以看实际编码
```

### 四、过期与淘汰

```text
过期删除：
  惰性删除：访问 key 时检查
  定期删除：随机抽查，删过期 key
```

```text
内存淘汰：
  maxmemory 达到上限，按 maxmemory-policy 淘汰
  LRU/LFU 是近似算法，采样若干 key 选最久/最少使用
  noeviction 写满直接报错
```

```text
大量 key 同时过期 → 定期删除压力大/请求抖动
TTL 加随机值
```

### 五、RDB 与 fork/COW

```text
BGSAVE：
  fork 子进程
  子进程写临时 RDB，完成后替换
  fork 采用 COW（写时复制）
```

```text
COW：父子进程共享内存页，写时复制
写入多 → 复制页多 → 内存上涨/延迟
大内存实例 fork 可能耗时几百 ms
```

### 六、AOF 与重写

```text
AOF 记录写命令
appendfsync：
  always    每条 fsync，最安全最慢
  everysec  每秒 fsync，最多丢 1 秒
  no        交给 OS
```

```text
AOF 重写：把命令历史压缩成最小命令集
BGREWRITEAOF fork 子进程
混合持久化：RDB 头 + AOF 增量，恢复快
```

### 七、主从复制

```text
全量同步：
  slave 发 PSYNC
  master 生成 RDB + 发送积压命令
  slave 加载 RDB，再重放增量

增量同步：
  基于 offset + replication backlog
  断线重连从 offset 继续
```

```text
master_repl_offset / slave_repl_offset 看差距
repl-backlog 太小，断线久了只能全量同步
主从异步，故障可能丢最后一段写
```

### 八、哨兵

```text
sentinel 监控 master/slave
主观下线：单个 sentinel 认为挂了
客观下线：quorum 个 sentinel 都认为挂了
选举 leader sentinel 执行 failover
选新 master：优先级/offset/runid
旧 master 恢复后变 slave
```

### 九、Cluster

```text
16384 slot
key → CRC16(key) % 16384 → slot → 节点
节点间 gossip 交换状态
主节点挂，从节点选举提升
```

```text
MOVED：slot 已迁移到别的节点，客户端更新路由
ASK：slot 正在迁移，临时去目标节点
hash tag：{user:1}:name 让相关 key 落同一 slot
```

### 十、缓存一致性与分布式锁

```text
Cache Aside：先更新 DB，再删缓存
延迟双删：更新 DB → 删缓存 → 延迟 → 再删
binlog 订阅：异步删缓存，最终一致
```

```text
分布式锁：
  SET key token NX PX 30000
  释放用 Lua 比较 token
  超时续期/看门狗
  Redlock 有争议，强一致用 etcd/ZK
```

### 十一、常见面试题

```text
Q：Redis 单线程为什么快？
A：内存、无锁、IO 多路复用、高效结构；慢命令会阻塞。

Q：ZSet 底层？
A：元素少 listpack；元素多跳表 + 哈希表。

Q：RDB 和 AOF 区别？
A：RDB 快照、恢复快、可能丢；AOF 命令日志、丢得少、文件大。

Q：主从复制流程？
A：PSYNC → 全量 RDB + 增量 → 基于 offset 增量同步。

Q：哨兵和集群区别？
A：哨兵管主从切换，不分片；Cluster 分片 + 故障转移。

Q：缓存一致性怎么做？
A：Cache Aside + 删缓存；延迟双删/binlog 订阅做最终一致。

Q：分布式锁怎么实现？
A：SET NX PX + Lua 释放 + 超时续期；强一致用 etcd/ZK。
```

### 十二、内存碎片与阻塞

```text
mem_fragmentation_ratio = used_memory_rss / used_memory
  > 1.5   碎片较多
  < 1     可能使用了 swap
```

```text
碎片来源：频繁增删、不同大小 key、COW
处理：重启、activedefrag（4.0+）、调整分配器
```

```text
阻塞来源：
  大 key 删除/读取
  KEYS *、FLUSHALL
  Lua 长脚本
  AOF fsync
  fork（RDB/AOF rewrite）
  慢查询/复杂命令
```

### 十三、事务、Lua、原子性

```text
MULTI/EXEC：
  命令入队，EXEC 顺序执行
  某条失败不回滚，其他继续
  不满足严格原子性
```

```text
Lua：
  单线程内原子执行
  适合“比较+删除”“限流”等组合操作
  脚本要短，不能死循环
```

```text
WATCH：
  乐观锁，EXEC 前 key 被改则放弃
  适合简单 CAS
```

### 十四、集群故障转移

```text
节点心跳/gossip
主观下线 → 客观下线
从节点选举：offset、runid
新主接管 slot，广播配置
客户端收到 MOVED 更新路由
```

```text
集群脑裂：网络分区，双方都认为对方挂
可能丢写；要配 min-replicas/max-lag 降低风险
```

### 十五、性能排查

```bash
INFO commandstats          # 命令调用次数/耗时
SLOWLOG GET 10
LATENCY DOCTOR
redis-cli --bigkeys
redis-cli --hotkeys
```

```text
先看慢查询/大 key/热 key
再看 CPU、内存、网络、磁盘
最后看 fork/持久化/主从
```

### 十六、原理速记

```text
单线程命令 + IO 多路复用
SDS、quicklist、listpack、跳表
过期惰性+定期删除，内存按策略淘汰
RDB fork+COW，AOF everysec+rewrite
主从 PSYNC + offset + backlog
哨兵选主，Cluster 分 slot
```

------

> 备注：原理篇抓住五件事：单线程/多路复用、底层结构、持久化、复制、集群。
