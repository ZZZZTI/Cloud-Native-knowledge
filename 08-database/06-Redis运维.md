> Redis 运维：持久化、内存、主从/哨兵/集群、缓存三大问题、慢查询、备份、安全。
>
> 目标：能处理 OOM、主从延迟、缓存击穿/雪崩、热 key、持久化失败。

------

### 一、持久化

#### RDB

```conf
save 900 1          # 900 秒内至少 1 次写，触发 RDB
save 300 10         # 300 秒内至少 10 次写
save 60 10000       # 60 秒内至少 10000 次写
dbfilename dump.rdb # RDB 文件名
dir /data/redis     # RDB/AOF 存放目录
```

```bash
BGSAVE              # 后台 fork 子进程生成 RDB，不阻塞主线程
INFO persistence    # 看 rdb_last_bgsave_status / aof_last_write_status
```

```text
优点：文件小、恢复快
缺点：可能丢最后一次快照后的数据
fork 时可能造成延迟/内存翻倍
```

#### AOF

```conf
appendonly yes                    # 开启 AOF
appendfilename "appendonly.aof"   # AOF 文件名
appendfsync everysec              # 每秒刷盘，最多丢 1 秒
```

```bash
BGREWRITEAOF        # 后台重写 AOF，压缩命令历史
```

```text
everysec 最多丢 1 秒
always 最安全但性能差
no 交给 OS，可能丢更多
AOF 文件大，需要 rewrite
```

#### 混合持久化

```conf
aof-use-rdb-preamble yes   # 混合持久化：RDB 头 + AOF 增量
```

```text
AOF 重写时前半部分用 RDB，后半部分增量 AOF
兼顾恢复速度和丢数据少
```

#### 备份

```bash
BGSAVE                                      # 先生成最新快照
cp /data/redis/dump.rdb /backup/redis/dump-$(date +%F).rdb  # 再拷贝，文件名带日期
```

```text
RDB + AOF 都备份
备份到异地/对象存储
定期恢复演练
```

------

### 二、内存与淘汰

```bash
INFO memory                    # 看 used_memory / 碎片率
CONFIG GET maxmemory           # 看内存上限
CONFIG GET maxmemory-policy    # 看淘汰策略
```

```conf
maxmemory 4gb                  # 最大内存，按实例规格设置
maxmemory-policy allkeys-lru   # 缓存场景：所有 key 里淘汰最近最少使用
```

策略：

```text
noeviction      不淘汰，写满报错（默认）
allkeys-lru     所有 key 里淘汰最近最少使用
volatile-lru    只淘汰设置了过期时间的 key
allkeys-lfu     淘汰访问频率最低
volatile-lfu    只淘汰带 TTL 的 LFU
allkeys-random  随机淘汰
volatile-ttl    优先淘汰剩余 TTL 短的
```

```text
缓存场景常用 allkeys-lru / allkeys-lfu
不要把 Redis 当唯一存储还配淘汰
```

### 三、主从、哨兵、集群

#### 主从

```bash
REPLICAOF 10.0.0.11 6379   # 让当前实例成为 10.0.0.11 的从库
INFO replication           # 看 master_link_status / offset
```

```text
从库只读
主从异步复制，可能丢数据
主库挂了需要人工/哨兵切换
```

#### 哨兵

```conf
sentinel monitor mymaster 10.0.0.11 6379 2          # 监控主库，quorum=2
sentinel down-after-milliseconds mymaster 5000      # 5 秒不通就主观下线
sentinel failover-timeout mymaster 60000            # 故障转移超时 60 秒
```

```bash
redis-sentinel sentinel.conf              # 启动哨兵
redis-cli -p 26379 SENTINEL masters      # 看当前主库是谁
```

```text
哨兵负责监控、通知、自动故障转移
至少 3 个哨兵，奇数
客户端要连哨兵拿主库地址
```

#### Cluster

```bash
redis-cli --cluster create \
  10.0.0.11:6379 10.0.0.12:6379 10.0.0.13:6379 \
  --cluster-replicas 0                         # 3 主 0 从，生产建议 3 主 3 从

redis-cli --cluster check 10.0.0.11:6379       # 检查 slot/节点状态
```

```text
16384 个 slot
至少 3 主，生产建议 3 主 3 从
多 key 操作要在同一个 slot（hash tag）
```

### 四、缓存三大问题

#### 缓存穿透

```text
请求查不存在的数据，每次都打到 DB
```

解决：

```text
缓存空值 + 短 TTL
布隆过滤器
参数校验
```

#### 缓存击穿

```text
热点 key 过期瞬间，大量请求打到 DB
```

解决：

```text
互斥锁/单飞
逻辑过期，不物理过期
热点 key 永不过期 + 后台更新
```

#### 缓存雪崩

```text
大量 key 同时过期，或 Redis 整体挂掉
```

解决：

```text
TTL 加随机值
高可用（主从/哨兵/集群）
限流/降级
多级缓存
```

### 五、热 key / 大 key

```bash
redis-cli --bigkeys          # 找大 key（元素多/值大）
redis-cli --hotkeys          # 找热 key，需要 maxmemory-policy 带 LFU
MEMORY USAGE key             # 看单个 key 占多少内存
```

```text
大 key：value 过大、元素过多
  → 拆分、压缩、异步删除（UNLINK）
热 key：单 key QPS 过高
  → 本地缓存、拆分、读写分离、限流
```

### 六、慢查询与延迟

```bash
CONFIG SET slowlog-log-slower-than 10000   # 超过 10ms 记录（单位微秒）
SLOWLOG GET 10                             # 看最近 10 条慢查询
SLOWLOG LEN                                # 慢查询条数
SLOWLOG RESET                              # 清空慢查询
```

```bash
redis-cli --latency              # 持续采样延迟
redis-cli --latency-history      # 分段看延迟变化
LATENCY DOCTOR                   # 让 Redis 给出延迟诊断建议
```

常见原因：

```text
大 key 操作
KEYS * / FLUSHALL
Lua 脚本耗时
AOF fsync 阻塞
fork（RDB/AOF rewrite）
网络/CPU/内存
```

### 七、常见故障

```text
OOM command not allowed     maxmemory 满且 noeviction
MISCONF Redis is configured to save RDB snapshots but is currently not able to persist
                           磁盘满/权限问题，BGSAVE 失败
主从延迟                    网络、从库负载、大 key、AOF
集群 slot 迁移卡住          看 cluster nodes / migrate
连接数满                    maxclients、连接泄漏
```

### 八、安全

```conf
bind 127.0.0.1 10.0.0.11      # 只监听本机/内网，不监听 0.0.0.0
protected-mode yes            # 没密码/没 bind 时拒绝外部连接
requirepass strong-password   # 访问密码，生产用强密码
```

```text
不要暴露公网 6379
用 ACL 按用户/命令授权
rename-command FLUSHALL ""
rename-command CONFIG ""
开 TLS（云上/跨网）
```

### 九、监控指标

```text
used_memory / maxmemory
evicted_keys
keyspace_hits / keyspace_misses
connected_clients
blocked_clients
instantaneous_ops_per_sec
latest_fork_usec
master_link_status
master_last_io_seconds_ago
```

### 十、面试速答

```text
Q：RDB 和 AOF 怎么选？
A：RDB 恢复快、文件小，可能丢数据；AOF 丢数据少、文件大；生产常用混合持久化。

Q：缓存穿透、击穿、雪崩的区别？
A：穿透查不存在的数据；击穿是热点 key 过期；雪崩是大量 key 同时过期或 Redis 挂了。

Q：Redis 内存满了怎么办？
A：看 maxmemory-policy；缓存可淘汰，存储不能淘汰；再查大 key/热 key 和容量。

Q：主从延迟怎么查？
A：INFO replication 看 master_link_status、offset；查网络、从库负载、大 key、AOF。

Q：大 key 怎么处理？
A：--bigkeys 找出来，拆分/压缩/异步删除，避免阻塞。
```

### 十一、缓存一致性

```text
Cache Aside：
  读：先读缓存，未命中读 DB，再回填缓存
  写：先更新 DB，再删除缓存
```

```text
为什么删除而不是更新缓存？
  并发写时更新缓存可能写入旧值
  删除更简单，下次读再回填
```

```text
延迟双删：
  更新 DB → 删缓存 → 延迟几百 ms → 再删一次
  适合缓存脏读窗口，但不是强一致
```

```text
强一致：
  用 binlog/canal 订阅 DB 变更，异步删缓存
  或读请求串行化/加分布式锁
  大多数业务最终一致即可
```

### 十二、哨兵与集群故障转移

```text
哨兵：
  多个 sentinel 监控 master
  主观下线 → 客观下线（quorum）
  选一个 sentinel 执行 failover
  提升 slave 为新 master，通知其他 slave
  客户端通过 sentinel 拿新 master
```

```bash
redis-cli -p 26379 SENTINEL masters                        # 看哨兵监控的主库
redis-cli -p 26379 SENTINEL get-master-addr-by-name mymaster # 查主库地址
```

```text
哨兵至少 3 个、奇数
down-after-milliseconds 别太小，避免网络抖动误判
failover-timeout 要大于主从切换时间
```

```text
Cluster：
  16384 slot，key 按 CRC16 映射
  主节点挂掉，从节点自动提升
  集群脑裂/网络分区时可能丢写
  多 key 操作要用 hash tag 放同一 slot
```

### 十三、备份与恢复演练

```bash
# 触发 RDB 并确认成功
redis-cli BGSAVE
redis-cli INFO persistence | grep rdb_last_bgsave_status

# 备份：把最新 RDB 拷到备份目录，文件名带日期
cp /data/redis/dump.rdb /backup/redis/dump-$(date +%F).rdb

# 恢复：停 Redis，替换 dump.rdb，改属主，再启动
systemctl stop redis
cp /backup/redis/dump-2026-12-01.rdb /data/redis/dump.rdb
chown redis:redis /data/redis/dump.rdb
systemctl start redis
```

```text
备份要异地/对象存储
AOF 和 RDB 都备份
定期做恢复演练，不要只备份不恢复
```

### 十四、容量与监控

```text
容量：
  used_memory / maxmemory
  平均 key 大小、key 数量
  峰值 QPS、连接数
  增长率（日增/月增）
```

```text
监控：
  used_memory、mem_fragmentation_ratio
  evicted_keys、expired_keys
  keyspace_hits/misses
  connected_clients、blocked_clients
  instantaneous_ops_per_sec
  latest_fork_usec
  master_link_status、offset
```

```text
内存碎片 > 1.5 关注
evicted_keys 持续增长说明内存不够
blocked_clients 高说明有阻塞命令
fork 耗时长说明大内存 RDB 有风险
```

### 十五、故障排查顺序

```text
1. 先看是否 OOM/被系统 kill：dmesg、Redis 日志
2. 看 INFO memory / INFO persistence / INFO replication
3. 看慢查询 SLOWLOG、LATENCY DOCTOR
4. 看大 key/热 key：--bigkeys、--hotkeys
5. 看主从/哨兵/集群状态
6. 看网络、连接数、CPU、磁盘
7. 最后再考虑重启/主从切换
```

```text
不要一上来重启
重启前尽量保留 RDB/AOF 和日志
主从切换确认新主数据已追上
```

------

> 备注：Redis 运维先看持久化、内存、主从，再看缓存三大问题、大 key/热 key 和慢查询。
