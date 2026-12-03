> MySQL 运维：备份恢复、主从复制、慢查询、连接数、锁、磁盘、高可用。
>
> 目标：初级云运维能处理日常备份、主从延迟、慢查询、连接数满、死锁、磁盘满。

------

### 一、备份与恢复

#### 1.1 mysqldump 逻辑备份

```bash
# -h/-u/-p：连接信息，回车输密码
# --single-transaction：InnoDB 一致性快照，不锁表
# --routines --triggers --events：导出存储过程/触发器/事件
# --source-data=2：记录 binlog 位点，便于 PITR
# --databases app：只导 app 库；输出文件名带日期
mysqldump -h 127.0.0.1 -u root -p \
  --single-transaction \
  --routines --triggers --events \
  --source-data=2 \
  --databases app > app-$(date +%F).sql
```

```text
--single-transaction   InnoDB 一致性快照，不锁表
--routines --triggers  存储过程/触发器（如果还在用）
--source-data=2        记录 binlog 位点，便于 PITR；旧版本用 --master-data=2
```

恢复：

```bash
mysql -h 127.0.0.1 -u root -p < app-2026-12-01.sql  # 把 SQL 灌回目标实例
```

#### 1.2 xtrabackup 物理备份

```bash
# 全备：热备 InnoDB，不阻塞读写
xtrabackup --backup --target-dir=/backup/mysql/full

# 准备：把 redo 应用到数据文件，保证一致性
xtrabackup --prepare --target-dir=/backup/mysql/full

# 恢复：必须停库，datadir 要为空
systemctl stop mysqld
xtrabackup --copy-back --target-dir=/backup/mysql/full
chown -R mysql:mysql /var/lib/mysql            # 属主必须是 mysql
systemctl start mysqld
```

```text
物理备份快，适合大库
恢复必须停库
备份后一定要做恢复演练
```

#### 1.3 binlog 按时间点恢复

```bash
# 看当前有哪些 binlog
mysql -e "SHOW BINARY LOGS;"

# 解析某个时间段的 binlog，并直接灌回 MySQL（PITR）
mysqlbinlog --start-datetime="2026-12-01 10:00:00" \
            --stop-datetime="2026-12-01 10:30:00" \
            /var/lib/mysql/binlog.000123 | mysql -u root -p
```

```text
PITR = 全备 + binlog
binlog 要开：log_bin=ON，binlog_format=ROW
binlog 不能和 datadir 放同一块盘
```

#### 1.4 备份策略

```text
3-2-1：3 份副本、2 种介质、1 份异地
全备每周，增量/binlog 每天
备份加密、校验、定期恢复演练
保留期按合规要求（常见 6 个月～1 年）
```

------

### 二、主从复制

#### 2.1 原理

```text
主库写 binlog
  → 从库 IO 线程拉取，写 relay log
  → 从库 SQL 线程重放 relay log
```

关键参数：

```text
server-id                主从必须不同
log_bin                  主库开启
binlog_format=ROW        推荐
gtid_mode=ON             GTID 模式
read_only=ON             从库只读（super 用户仍可写）
```

#### 2.2 搭建步骤（GTID）

```sql
-- 主库：创建复制账号，只允许 10 网段
CREATE USER 'repl'@'10.%' IDENTIFIED BY '***';
GRANT REPLICATION SLAVE ON *.* TO 'repl'@'10.%';

-- 从库：指向主库，使用 GTID 自动定位
CHANGE REPLICATION SOURCE TO
  SOURCE_HOST='10.0.0.11',       -- 主库地址
  SOURCE_PORT=3306,              -- 主库端口
  SOURCE_USER='repl',            -- 复制账号
  SOURCE_PASSWORD='***',         -- 复制密码
  SOURCE_AUTO_POSITION=1;        -- 开启 GTID 自动定位

START REPLICA;                   -- 启动复制线程
SHOW REPLICA STATUS\G           -- 看 IO/SQL 线程和延迟
```

MySQL 8.0.23 之前用 `CHANGE MASTER TO` / `START SLAVE` / `SHOW SLAVE STATUS`。

#### 2.3 看延迟

```sql
SHOW REPLICA STATUS\G           -- 看复制状态；旧版是 SHOW SLAVE STATUS
```

重点字段：

```text
Replica_IO_Running       Yes
Replica_SQL_Running      Yes
Seconds_Behind_Source    延迟秒数（旧版 Seconds_Behind_Master）
Last_Error               最近错误
Retrieved_Gtid_Set       已拉取的 GTID
Executed_Gtid_Set        已执行的 GTID
```

```text
Seconds_Behind_Source 不准时，用 pt-heartbeat 测真实延迟
```

#### 2.4 延迟常见原因

```text
从库配置差/磁盘慢
大事务、长事务
从库单线程回放（可开并行复制）
无主键表/大表 DDL
从库被读请求打满
网络延迟
```

#### 2.5 主从不一致

```bash
pt-table-checksum
pt-table-sync
```

```text
先校验，再修复
修复前备份
不要直接跳过错误，先确认能不能丢
```

------

### 三、慢查询

#### 3.1 开启慢日志

```sql
SET GLOBAL slow_query_log = ON;                 -- 开启慢查询日志
SET GLOBAL long_query_time = 1;                 -- 超过 1 秒记录
SET GLOBAL log_queries_not_using_indexes = ON;  -- 没走索引的也记录（可能很多）
SHOW VARIABLES LIKE 'slow_query_log_file';      -- 看日志文件路径
```

`my.cnf`：

```ini
[mysqld]
slow_query_log = 1                              # 永久开启
long_query_time = 1                             # 慢查询阈值（秒）
slow_query_log_file = /var/log/mysql/slow.log   # 日志路径
```

#### 3.2 分析

```bash
pt-query-digest /var/log/mysql/slow.log
```

```sql
EXPLAIN SELECT ...;           -- 看执行计划：type/key/rows/Extra
EXPLAIN ANALYZE SELECT ...;   -- 8.0.18+，实际执行并给出耗时
```

重点：

```text
type=ALL            全表扫描
key=NULL            没走索引
rows 很大            扫描行数多
Using filesort      额外排序
Using temporary     临时表
```

常见优化：

```text
补合适索引
避免 SELECT *
避免在索引列上做函数
分页大偏移用游标/延迟关联
大事务拆小
```

------

### 四、连接数满

```sql
SHOW VARIABLES LIKE 'max_connections';       -- 最大连接数
SHOW STATUS LIKE 'Threads_connected';        -- 当前已连接数
SHOW STATUS LIKE 'Threads_running';          -- 正在执行的线程数
SHOW PROCESSLIST;                            -- 看每个连接在干什么
```

```sql
-- 按用户/状态统计，快速看出谁占了很多连接
SELECT user, command, COUNT(*)
FROM information_schema.processlist
GROUP BY user, command;
```

常见原因：

```text
应用连接池配置过大
连接泄漏，Sleep 连接不释放
慢查询占住连接
max_connections 太小
```

处理：

```text
先 kill 明确空闲/异常连接（谨慎）
优化慢查询
调整连接池/最大连接数
加监控：Threads_connected / Threads_running
```

------

### 五、锁与死锁

```sql
SHOW ENGINE INNODB STATUS\G                    -- 看死锁段/事务/锁等待
SELECT * FROM performance_schema.data_locks;    -- 当前锁
SELECT * FROM performance_schema.data_lock_waits; -- 等待关系
SELECT * FROM information_schema.innodb_trx\G  -- 正在运行的事务
```

```text
死锁：InnoDB 自动回滚一个事务
看 LATEST DETECTED DEADLOCK 段
常见原因：加锁顺序不一致、无索引更新、长事务
处理：统一加锁顺序、补索引、拆小事务、重试
```

------

### 六、磁盘满

```bash
df -h                                  # 先看哪块盘满
du -sh /var/lib/mysql/* | sort -h      # 再看 MySQL 目录谁占空间
```

常见占用：

```text
binlog 太多
慢日志/错误日志太大
undo 表空间膨胀（长事务）
ibdata1 增长
临时文件
```

处理：

```sql
-- 清理指定时间之前的 binlog；不要直接 rm
PURGE BINARY LOGS BEFORE '2026-12-01 00:00:00';
```

```text
不要直接 rm binlog，用 PURGE
清理前确认从库/备份是否依赖
长事务要 kill 并排查
```

------

### 七、常见错误

```text
Can't connect to MySQL server    服务没起/端口/防火墙/ bind-address
Access denied for user           账号密码/来源 IP/权限
Too many connections             max_connections/连接泄漏
Lock wait timeout exceeded        行锁等待，查 innodb_trx/data_lock_waits
Deadlock found                    死锁，看 INNODB STATUS
Disk full                         清 binlog/日志/扩容
Table is marked as crashed        表损坏，CHECK/REPAIR/恢复备份
```

------

### 八、高可用与监控

```text
高可用：MHA、Orchestrator、ProxySQL、云 RDS 主备
云上优先用托管 RDS 的自动故障切换
自建要做：主从 + VIP/代理 + 切换脚本 + 演练
```

监控指标：

```text
QPS/TPS
连接数/运行线程
慢查询数
主从延迟
InnoDB 缓冲池命中率
磁盘使用率/binlog 增长
死锁次数
```

------

### 九、面试速答

```text
Q：MySQL 备份怎么做？
A：逻辑用 mysqldump --single-transaction，物理用 xtrabackup；binlog 做 PITR；定期恢复演练。

Q：主从延迟怎么查？
A：SHOW REPLICA STATUS 看 Seconds_Behind_Source，pt-heartbeat 看真实延迟；再查大事务、从库负载、并行复制。

Q：慢查询怎么定位？
A：开 slow_query_log，pt-query-digest 聚合，EXPLAIN 看 type/key/rows/Extra。

Q：连接数满了怎么办？
A：看 processlist 和 Threads_running，先处理慢查询/泄漏，再评估 max_connections 和连接池。

Q：死锁怎么处理？
A：看 SHOW ENGINE INNODB STATUS 的 LATEST DETECTED DEADLOCK；统一加锁顺序、补索引、拆小事务、应用重试。

Q：磁盘满了怎么办？
A：先 df/du 定位，清 binlog 用 PURGE，清日志，处理长事务/undo，必要时扩容。
```

### 十、在线 DDL 与云 RDS

```text
大表加列/加索引不要直接 ALTER：
  1. 先看表大小、QPS、是否有长事务
  2. 低峰执行，准备回滚
  3. 优先 online DDL 工具
```

```bash
# gh-ost：影子表 + binlog 同步，可暂停/限流
gh-ost \
  --host=127.0.0.1 --user=root --password='***' \
  --database=app --table=orders \
  --alter="ADD COLUMN remark VARCHAR(255) NULL" \
  --allow-on-master --execute

# pt-online-schema-change：触发器同步
pt-online-schema-change \
  --alter="ADD INDEX idx_status (status)" \
  D=app,t=orders --execute
```

```text
云 RDS 优先用控制台的“无锁变更/在线 DDL”
变更前备份，变更后校验表结构和数据
不要在高流量时直接 ALTER 大表
```

------

> 备注：MySQL 运维先保备份、再看主从、然后慢查询/连接/锁/磁盘；这五块能覆盖大部分初级面试。
