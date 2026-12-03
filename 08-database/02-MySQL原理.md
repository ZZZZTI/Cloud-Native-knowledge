> MySQL 原理：InnoDB、B+ 树、MVCC、redo/undo、binlog、执行计划。
>
> 目标：面试能解释“为什么这样设计”，不背源码。

------

### 一、MySQL 分层架构

```text
连接层
  → 连接管理、认证、线程池
服务层
  → 解析器、优化器、执行器、binlog
存储引擎层
  → InnoDB（默认）、MyISAM 等
文件系统层
  → .ibd、redo log、binlog、undo
```

```text
一条 SQL：连接 → 解析 → 优化 → 执行 → 存储引擎读写 → 返回
优化器决定用哪个索引、JOIN 顺序
执行器调用 InnoDB 接口读写页
```

### 二、InnoDB 页与 B+ 树

```text
InnoDB 以页（16KB）为单位读写
B+ 树：非叶子节点只存索引键，叶子节点存数据/主键
树高通常 3～4 层，查一次只需几次磁盘 IO
叶子节点按主键顺序排列，支持范围查询
```

```text
B+ 树 vs B 树：
  B+ 树数据只在叶子，非叶子更小，扇出更大，树更矮
  叶子有链表，范围扫描快
```

### 三、聚簇索引与二级索引

```text
聚簇索引：主键索引，叶子节点存整行数据
二级索引：叶子节点存“索引列 + 主键”
回表：二级索引查到主键，再回聚簇索引取整行
覆盖索引：查询列都在索引里，不用回表
```

```sql
-- 覆盖索引：只查 user_id 和 created_at，索引里都有
SELECT user_id, created_at
FROM orders
WHERE user_id = 1001;

-- 回表：索引只有 status，查 * 要回表
SELECT * FROM orders WHERE status = 'paid';
```

```text
联合索引最左前缀：(a,b,c) 能用于 a、a+b、a+b+c
范围查询后面的列通常用不上索引
区分度低的列放联合索引后面
```

### 四、MVCC

```text
MVCC = 多版本并发控制
每行有隐藏字段：DB_TRX_ID、DB_ROLL_PTR
undo log 保存旧版本
ReadView 决定当前事务能看到哪个版本
```

```text
RC（读已提交）：每次 SELECT 生成新 ReadView
RR（可重复读）：事务第一次 SELECT 生成 ReadView，之后复用
RR 下快照读看不到别的事务新提交的数据
当前读（SELECT ... FOR UPDATE）读最新版本并加锁
```

### 五、redo / undo / binlog

```text
redo log：InnoDB 物理日志，保证崩溃恢复（WAL）
undo log：逻辑旧版本，支撑 MVCC 和回滚
binlog：MySQL Server 层逻辑日志，主从复制/PITR
```

```text
更新流程：
  1. 改 buffer pool 页
  2. 写 redo log（prepare）
  3. 写 binlog
  4. redo log commit
  5. 后台刷脏页
```

```text
两阶段提交：redo prepare → binlog → redo commit
保证 redo 和 binlog 一致，崩溃恢复不丢/不重
```

### 六、Buffer Pool、Change Buffer、Doublewrite

```text
Buffer Pool：缓存数据页/索引页，减少磁盘 IO
Change Buffer：缓存非唯一二级索引的写，后续合并
Doublewrite：防止页写到一半崩溃导致页损坏
```

```text
buffer pool 命中率低 → 加内存/优化 SQL
change buffer 适合写多读少的非唯一索引
doublewrite 有性能开销，但保证页完整性
```

### 七、锁

```text
共享锁 S：读锁
排他锁 X：写锁
意向锁 IS/IX：表级，表示行级要加锁
记录锁 Record Lock：锁住索引记录
间隙锁 Gap Lock：锁住索引区间，防幻读
Next-Key Lock：记录锁 + 间隙锁
```

```text
没走索引的 UPDATE/DELETE 可能锁大量行/全表
RR 下范围查询可能加间隙锁
死锁：两个事务互相等待，InnoDB 回滚一个
```

### 八、隔离级别与幻读

```text
READ UNCOMMITTED  脏读
READ COMMITTED    不可重复读
REPEATABLE READ   幻读（InnoDB 用 MVCC + Next-Key Lock 基本解决）
SERIALIZABLE      串行化
```

```text
快照读：普通 SELECT，走 MVCC
当前读：SELECT ... FOR UPDATE / UPDATE / DELETE，读最新并加锁
```

### 九、执行计划

```sql
EXPLAIN SELECT * FROM orders WHERE user_id = 1001;
EXPLAIN ANALYZE SELECT ...;       -- 8.0.18+，实际执行
```

重点字段：

```text
id           执行顺序
select_type  查询类型
table        表
type         访问类型：const > eq_ref > ref > range > index > ALL
possible_keys 可能用的索引
key          实际用的索引
rows         预估扫描行数
filtered     过滤比例
Extra        Using index / Using filesort / Using temporary
```

```text
type=ALL + rows 大 → 重点优化
Using index 是覆盖索引，较好
Using filesort/Using temporary 要关注
```

### 十、常见面试题

```text
Q：为什么用 B+ 树不用 B 树/哈希？
A：B+ 树矮、扇出大、叶子链表适合范围查询；哈希只适合等值。

Q：聚簇索引和二级索引区别？
A：聚簇索引叶子存整行；二级索引叶子存索引列+主键，查整行要回表。

Q：什么是覆盖索引？
A：查询列都在索引里，不需要回表。

Q：MVCC 怎么实现的？
A：隐藏事务 ID + undo log + ReadView，按可见性找版本。

Q：redo 和 binlog 区别？
A：redo 是 InnoDB 物理日志，崩溃恢复；binlog 是 Server 层逻辑日志，复制/PITR。

Q：为什么 RR 能解决幻读？
A：快照读靠 MVCC；当前读靠 Next-Key Lock 锁区间。

Q：死锁怎么排查？
A：SHOW ENGINE INNODB STATUS 看 LATEST DETECTED DEADLOCK；统一加锁顺序、补索引、拆小事务。
```

### 十一、InnoDB 内存与线程

```text
内存
  Buffer Pool       缓存数据页/索引页，最重要
  Change Buffer     缓存非唯一二级索引写
  Log Buffer        redo log 先写内存，再刷盘
  Adaptive Hash     自适应哈希，等值查询加速

线程
  Master Thread     后台刷脏、合并 change buffer
  IO Thread         读/写线程
  Purge Thread      清理 undo
  Page Cleaner      刷脏页
```

```text
buffer pool 一般给物理内存的 50%～70%
脏页比例高/刷脏慢会导致抖动
长事务会阻止 purge，undo 越来越大
```

### 十二、JOIN 与优化器

```text
NLJ（嵌套循环）：驱动表一行行去被驱动表查索引
Hash Join：MySQL 8.0.18+，无索引等值 JOIN 可用
BNL（Block Nested Loop）：旧版无索引 JOIN，性能差
```

```text
小表驱动大表
被驱动表 JOIN 字段要有索引
EXPLAIN 看驱动顺序和 type
不要 SELECT *，减少回表/网络传输
```

### 十三、redo / undo 细节

```text
redo log 是环形文件，写满后要 checkpoint
checkpoint 把 buffer pool 脏页刷盘，推进可复用位置
redo 保证已提交事务不丢（WAL）
undo 保证未提交事务可回滚、MVCC 可读旧版本
```

```text
redo 写满 + 刷脏跟不上 → 更新被阻塞
长事务 → undo 不能 purge → 磁盘膨胀
```

### 十四、binlog 格式与复制

```text
STATEMENT  记录 SQL，日志小，但函数/随机可能导致主从不一致
ROW        记录行变更，最安全，日志大
MIXED      混合，一般用 ROW
```

```text
binlog 用于主从复制和 PITR
ROW 模式下 update 前镜像/后镜像都记录
binlog_row_image=FULL/MINIMAL 影响日志大小
```

### 十五、统计信息与索引选择

```text
优化器根据统计信息估算 rows，选择索引
统计信息不准 → 选错索引
ANALYZE TABLE 更新统计信息
索引区分度低/数据倾斜 → 可能全表扫描更划算
```

```sql
ANALYZE TABLE orders;
SHOW INDEX FROM orders;
```

```text
不要盲目 FORCE INDEX
先 ANALYZE，再看 EXPLAIN
长期选错索引，考虑改写 SQL/调整索引
```

### 十六、原理速记

```text
InnoDB 以页为单位，B+ 树矮胖，叶子存数据/主键
聚簇索引存整行，二级索引存主键，查整行要回表
覆盖索引不回表
MVCC = 隐藏事务 ID + undo + ReadView
redo 崩溃恢复，undo 回滚/MVCC，binlog 复制/PITR
RR 快照读靠 MVCC，当前读靠 Next-Key Lock
```

### 十七、常见误区

```text
索引越多越好？        错，写放大、占空间、优化器选择更难
区分度低不能建索引？  可以，但联合索引更合适
NULL 不能用索引？     InnoDB 可以，但 NOT NULL + 默认值更好
COUNT(*) 很慢？        要看表大小/索引，不能一概而论
DELETE 不释放空间？    会留空洞，需要 OPTIMIZE/重建
自增 ID 一定连续？     不保证，回滚/批量插入会跳号
utf8 就是 utf8mb4？    不是，MySQL 的 utf8 最多 3 字节，utf8mb4 才是完整 UTF-8
DATETIME 和 TIMESTAMP？DATETIME 不带时区，TIMESTAMP 受时区影响
```

### 十八、面试追问

```text
Q：为什么 InnoDB 必须有主键？
A：聚簇索引按主键组织数据；没有主键会用唯一非空索引，再没有就生成隐藏 row_id。

Q：页分裂是什么？
A：随机主键/中间插入导致页满分裂，影响性能和空间；自增主键顺序写更好。

Q：为什么推荐自增主键？
A：顺序插入，减少页分裂，二级索引也更小。

Q：大事务有什么问题？
A：undo 膨胀、锁持有时间长、主从延迟、回滚慢。

Q：为什么 binlog 不能和 datadir 放同一块盘？
A：磁盘满/损坏会同时丢数据和日志，无法恢复。
```

------

> 备注：原理篇抓住四件事：B+ 树、MVCC、redo/undo/binlog、锁；其余都是展开。
