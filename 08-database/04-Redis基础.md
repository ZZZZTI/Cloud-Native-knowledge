> Redis 基础：数据类型、常用命令、过期、事务、Pipeline。
>
> 目标：知道什么场景用什么类型，能看懂 Redis 里的数据。

------

### 一、连接与基本信息

```bash
redis-cli -h 127.0.0.1 -p 6379                         # 连接本机 Redis
redis-cli -h 127.0.0.1 -p 6379 -a 'password' --no-auth-warning  # 带密码，不打印警告
```

```text
PING                 # 探活，返回 PONG
INFO server          # 版本/运行时间
INFO memory          # 内存使用
INFO replication     # 主从状态
DBSIZE               # 当前库 key 数量
SELECT 0             # 切换到 0 号库
```

### 二、数据类型

#### String

```text
场景：缓存、计数器、分布式锁、Session
```

```bash
SET user:1:name "tom"        # 设置字符串
GET user:1:name              # 读取
SETNX lock:order:1 1         # 不存在才设置（简易锁，生产用 SET NX PX）
INCR page:view               # 原子自增，做计数器
EXPIRE user:1:name 3600      # 设置 1 小时过期
TTL user:1:name              # 看剩余秒数，-1 永不过期，-2 不存在
```

#### Hash

```text
场景：对象字段、用户属性
```

```bash
HSET user:1 name tom age 20   # 设置对象字段
HGET user:1 name              # 取单个字段
HGETALL user:1                # 取全部字段
HDEL user:1 age               # 删除字段
```

#### List

```text
场景：队列、栈、最新列表
```

```bash
LPUSH queue:job a b c        # 左侧入队
RPOP queue:job               # 右侧出队（FIFO）
LRANGE queue:job 0 -1        # 看全部元素（大 list 慎用）
```

#### Set

```text
场景：去重、标签、交集/并集
```

```bash
SADD tag:python a b c        # 加标签，自动去重
SMEMBERS tag:python          # 看所有成员
SINTER tag:python tag:ops    # 交集：同时有 python 和 ops 标签
```

#### Sorted Set（ZSet）

```text
场景：排行榜、延时队列、按分数范围查询
```

```bash
ZADD rank 100 tom 90 jerry             # 分数 + 成员
ZREVRANGE rank 0 9 WITHSCORES          # 从高到低取前 10，带分数
ZRANGEBYSCORE rank 90 100              # 按分数范围查
```

#### Stream

```text
场景：轻量消息队列、事件流
```

```bash
XADD events * type login user tom      # 追加一条消息，* 自动生成 ID
XLEN events                            # 消息数量
XREAD COUNT 10 STREAMS events 0        # 从 0 开始读 10 条
```

### 三、Key 管理

```bash
KEYS user:*            # 生产禁用，会阻塞整个 Redis
SCAN 0 MATCH user:* COUNT 100   # 渐进式遍历，生产用它
TYPE user:1            # 看 key 类型
EXISTS user:1          # 是否存在
DEL user:1             # 同步删除，大 key 会阻塞
UNLINK user:1          # 异步删除，大 key 优先用
```

```text
生产不要用 KEYS *，用 SCAN
大 key 删除用 UNLINK，避免阻塞
```

### 四、过期

```bash
EXPIRE key 60          # 60 秒后过期
TTL key                # 看剩余秒数
PERSIST key            # 去掉过期时间，永久保留
```

```text
过期是惰性删除 + 定期删除
大量 key 同时过期会造成抖动，TTL 加随机值
```

### 五、事务与 Pipeline

事务：

```bash
MULTI                  # 开启事务，后续命令入队
SET a 1                # 入队
INCR a                 # 入队
EXEC                   # 顺序执行；某条失败不回滚
```

```text
Redis 事务不是原子回滚：一条失败，其他仍执行
复杂原子操作优先用 Lua
```

Pipeline：

```python
import redis

r = redis.Redis()
pipe = r.pipeline()
for i in range(1000):
    pipe.set(f"k:{i}", i)
pipe.execute()
```

```text
Pipeline 减少 RTT，不保证原子性
```

### 六、发布订阅

```bash
SUBSCRIBE channel:order          # 订阅频道
PUBLISH channel:order "created"  # 发布消息，在线订阅者能收到
```

```text
Pub/Sub 不持久化，消费者离线就丢
可靠消息用 Stream 或 MQ
```

### 七、常见使用场景

```text
缓存               String/Hash
计数器             String INCR
分布式锁           SET NX PX + Lua 释放
排行榜             ZSet
去重               Set
队列               List/Stream
Session            String/Hash + TTL
```

### 八、Key 命名与容量

```text
推荐格式：业务:对象:ID:字段
  user:1001:profile
  order:20261201:1001
  lock:order:1001
```

```text
key 不要太长，也不要太短到不可读
统一分隔符，方便 SCAN/统计
大 key（value 过大/元素过多）要拆分
热 key 要加本地缓存/限流/拆分
```

### 九、更多常用命令

```bash
TYPE key                     # 看类型
EXISTS key                   # 是否存在
TTL key                      # 剩余过期时间（秒）
PTTL key                     # 剩余过期时间（毫秒）
PERSIST key                  # 去掉过期
RENAME old new               # 重命名
COPY src dst                 # 复制
OBJECT ENCODING key          # 看底层编码（listpack/quicklist/skiplist）
MEMORY USAGE key             # 看内存占用
DBSIZE                       # 当前库 key 数量
INFO keyspace                # 各库 key 数量/过期数
```

```bash
SCAN 0 MATCH user:* COUNT 100  # 渐进式遍历，生产用它替代 KEYS
```

### 十、Lua 脚本

```lua
-- 原子释放分布式锁：只有 value 匹配才删除
if redis.call("GET", KEYS[1]) == ARGV[1] then
  return redis.call("DEL", KEYS[1])
else
  return 0
end
```

```bash
EVAL "return redis.call('GET', KEYS[1])" 1 user:1  # 1 表示 1 个 key，后面跟 key
```

```text
Lua 在 Redis 单线程里原子执行
脚本要短，不能有死循环/大量计算
KEYS/ARGV 分开传，不要拼字符串
```

### 十一、redis-py 客户端

```python
import redis

r = redis.Redis(
    host="127.0.0.1",            # Redis 地址
    port=6379,                   # 端口
    password="***",              # 密码，生产从环境变量/Secret 读
    decode_responses=True,       # 返回 str，不是 bytes
    socket_timeout=3,            # 读写超时，防止挂死
)

r.set("user:1:name", "tom", ex=3600)   # ex=秒级过期
print(r.get("user:1:name"))            # 取不到返回 None

# Pipeline：减少 RTT，不保证原子
pipe = r.pipeline()
for i in range(100):
    pipe.set(f"k:{i}", i)              # 只入队，不发网络
pipe.execute()                         # 一次性发送
```

```text
生产配连接池/超时
decode_responses=True 省去 decode
不要在循环里频繁 new Redis()
```

### 十二、常见模式与坑

```text
缓存空值            防穿透，TTL 要短
互斥锁              防击穿，注意超时/续期
随机 TTL            防雪崩
逻辑过期            热点 key 不物理过期
布隆过滤器          防穿透，有误判
```

```text
不要用 KEYS * 扫生产
不要用 FLUSHALL 清库
不要把 Redis 当唯一数据库
不要在大 key 上做 O(N) 操作
不要用过期时间做精确业务定时
```

### 十三、面试速答

```text
Q：Redis 为什么快？
A：内存、单线程无锁竞争、IO 多路复用、高效数据结构。

Q：String 和 Hash 怎么选？
A：简单值/计数用 String；对象多字段用 Hash，便于局部更新。

Q：ZSet 底层是什么？
A：跳表 + 哈希表，支持按分数范围/排名。

Q：Redis 事务原子吗？
A：MULTI/EXEC 按顺序执行，但一条失败不回滚；强原子用 Lua。

Q：Pipeline 和事务区别？
A：Pipeline 只减少 RTT，不保证原子；事务保证按顺序执行但不回滚。

Q：大 key 有什么问题？
A：删除/读取阻塞、网络拥塞、内存不均；要拆分/异步删除。
```

### 十四、缓存读写模式

```python
# Cache Aside：先读缓存，未命中读 DB 并回填（伪代码）
def get_user(uid):
    key = f"user:{uid}"                 # 缓存 key
    value = r.get(key)                  # 先查缓存
    if value is not None:
        return value                    # 命中直接返回
    value = db_query(uid)               # 未命中查 DB
    r.set(key, value, ex=300)           # 回填，TTL 加随机
    return value
```

```text
更新：先更新 DB，再删除缓存（常用）
不要先删缓存再更新 DB，容易读到旧值
强一致场景用延迟双删/binlog 订阅
```

### 十五、计数与限流

```python
# 计数器：INCR 原子自增
r.incr("page:view")                     # 每次访问 +1

# 固定窗口限流：key 按分钟
key = f"rate:{uid}:{int(time.time()) // 60}"  # 同一分钟同一个 key
count = r.incr(key)                     # 先自增
if count == 1:
    r.expire(key, 60)                   # 第一次设置过期，窗口结束自动清
if count > 100:
    raise RuntimeError("rate limited")  # 超过 100 次/分钟
```

```text
INCR + EXPIRE 不是原子组合
严格限流用 Lua 或滑动窗口
```

### 十六、分布式锁入门

```python
import uuid

token = str(uuid.uuid4())
ok = r.set("lock:order:1", token, nx=True, px=30000)  # NX + 30s 过期
if not ok:
    raise RuntimeError("lock busy")

try:
    do_work()
finally:
    # 只删自己的锁，避免误删别人的
    r.eval(
        "if redis.call('get', KEYS[1]) == ARGV[1] then "
        "return redis.call('del', KEYS[1]) else return 0 end",
        1, "lock:order:1", token,
    )
```

```text
SET NX PX 是加锁原子操作
释放要用 Lua 比较 token
业务超时要续期/看门狗
Redis 主从异步复制，极端情况锁可能丢，强一致用 etcd/ZK
```

### 十七、常见数据结构选择

```text
计数/缓存对象字段     String / Hash
队列/最新列表         List / Stream
去重/标签             Set
排行榜/延时队列       ZSet
海量 UV               HyperLogLog（有误差）
签到/布隆过滤器       Bitmap
消息可靠消费          Stream
```

------

> 备注：先按场景选类型，再记命令；不要背完整命令表。
