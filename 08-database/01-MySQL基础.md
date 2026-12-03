> MySQL 基础：连接、库表、CRUD、索引、事务、锁、权限。
>
> 目标：能看懂表结构、写基本 SQL、解释索引和事务，不深挖优化器。

------

### 一、连接与常用命令

```bash
mysql -h 127.0.0.1 -P 3306 -u app -p          # 交互式登录：主机/端口/用户，回车再输密码
mysql -h 127.0.0.1 -u root -p -e "SHOW DATABASES;"  # 不进入交互，直接执行一条 SQL
```

```sql
SELECT VERSION();                 -- 看 MySQL 版本
SHOW DATABASES;                   -- 列出所有库
USE app;                          -- 切换到 app 库
SHOW TABLES;                      -- 看当前库有哪些表
SHOW CREATE TABLE orders\G        -- 看建表语句（\G 竖排，字段多时更好读）
SHOW INDEX FROM orders;           -- 看索引
SHOW PROCESSLIST;                 -- 看当前连接/正在执行的 SQL
```

### 二、库表

```sql
CREATE DATABASE IF NOT EXISTS app              -- 不存在才创建，避免报错
  CHARACTER SET utf8mb4                        -- 完整 UTF-8，支持 emoji
  COLLATE utf8mb4_unicode_ci;                  -- 排序规则：大小写不敏感

CREATE TABLE orders (
  id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,  -- 自增主键，顺序写，减少页分裂
  user_id BIGINT UNSIGNED NOT NULL,            -- 关联用户 ID
  amount DECIMAL(10,2) NOT NULL,               -- 金额用 DECIMAL，避免浮点误差
  status VARCHAR(20) NOT NULL DEFAULT 'created', -- 状态，给默认值
  created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP, -- 创建时间
  PRIMARY KEY (id),                            -- 主键：聚簇索引
  KEY idx_user_created (user_id, created_at)   -- 联合索引：按用户查最近订单
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;       -- InnoDB 支持事务/行锁
```

常用类型：

```text
整数      TINYINT / INT / BIGINT
金额      DECIMAL，不要用 FLOAT/DOUBLE
字符串    VARCHAR，长度按需；大文本用 TEXT
时间      DATETIME / TIMESTAMP
布尔      TINYINT(1)
JSON      JSON（MySQL 5.7+）
```

### 三、CRUD

```sql
INSERT INTO orders (user_id, amount, status)
VALUES (1001, 99.00, 'created');               -- 插入一条订单

SELECT id, user_id, amount
FROM orders
WHERE user_id = 1001                           -- 只查指定用户
ORDER BY created_at DESC                       -- 按时间倒序
LIMIT 20;                                      -- 只取 20 条

UPDATE orders
SET status = 'paid'
WHERE id = 1;                                  -- 一定带 WHERE，否则全表更新

DELETE FROM orders
WHERE id = 1 AND status = 'cancelled';         -- 删除前先确认状态，避免误删
```

```text
UPDATE/DELETE 一定带 WHERE
生产先 SELECT 验证条件
大批量删除分批做，避免长事务和锁表
```

### 四、索引

```sql
CREATE INDEX idx_status_created ON orders (status, created_at); -- 联合索引：先 status 再 created_at
DROP INDEX idx_status_created ON orders;                        -- 删除索引，确认没有 SQL 依赖
```

```text
最左前缀：联合索引 (a,b,c) 能用于 a、a+b、a+b+c
不要在索引列上做函数/运算
区分度低的列（性别、状态）单独建索引意义不大
长字符串用前缀索引
```

看执行计划：

```sql
EXPLAIN SELECT * FROM orders WHERE user_id = 1001; -- 看优化器选的索引/扫描行数
EXPLAIN ANALYZE SELECT ...;   -- MySQL 8.0.18+，实际执行并给出耗时
```

重点关注：

```text
type         ALL 全表扫描；ref/range 较好
key          实际使用的索引
rows         预估扫描行数
Extra        Using filesort / Using temporary 要关注
```

### 五、事务与隔离级别

```sql
START TRANSACTION;                                      -- 开启事务
UPDATE account SET balance = balance - 100 WHERE id = 1; -- A 账户扣 100
UPDATE account SET balance = balance + 100 WHERE id = 2; -- B 账户加 100
COMMIT;                                                 -- 两条都成功才提交
-- 失败：ROLLBACK;                                      -- 任一步失败就回滚
```

```sql
SELECT @@transaction_isolation;                         -- 看当前隔离级别
SET SESSION TRANSACTION ISOLATION LEVEL READ COMMITTED; -- 只改当前会话
```

四种隔离级别：

```text
READ UNCOMMITTED   脏读
READ COMMITTED     不可重复读
REPEATABLE READ    幻读（InnoDB 用间隙锁基本解决）  MySQL 默认
SERIALIZABLE       串行化，性能最差
```

### 六、锁

```sql
SHOW ENGINE INNODB STATUS\G                         -- 看死锁/事务/锁等待
SELECT * FROM performance_schema.data_locks;         -- 当前持有/等待的锁
SELECT * FROM performance_schema.data_lock_waits;    -- 谁在等谁
SELECT * FROM information_schema.innodb_trx\G       -- 当前运行的事务
```

```text
InnoDB 默认行锁
没走索引的 UPDATE/DELETE 可能锁全表
长事务会拖住 purge，导致 undo 膨胀
死锁：InnoDB 自动回滚一个事务，看 SHOW ENGINE INNODB STATUS
```

### 七、用户与权限

```sql
CREATE USER 'app'@'10.%' IDENTIFIED BY '***';          -- 只允许 10 网段登录
GRANT SELECT, INSERT, UPDATE, DELETE ON app.* TO 'app'@'10.%'; -- 按库授权，不给 root
FLUSH PRIVILEGES;                                      -- 让权限立即生效

SHOW GRANTS FOR 'app'@'10.%';                          -- 查看已授权限
REVOKE DELETE ON app.* FROM 'app'@'10.%';              -- 回收删除权限
```

```text
应用账号不要用 root
按库/表/操作授权
来源 IP 尽量收窄
定期清理无用账号
```

------

### 八、JOIN 与聚合

```sql
-- 内连接：只返回两边都匹配的行
SELECT o.id, o.amount, u.name
FROM orders o
INNER JOIN users u ON u.id = o.user_id
WHERE o.status = 'paid';

-- 左连接：左表全保留，右表没有就补 NULL
SELECT u.id, u.name, COUNT(o.id) AS order_count
FROM users u
LEFT JOIN orders o ON o.user_id = u.id
GROUP BY u.id, u.name;

-- 分组过滤：WHERE 过滤行，HAVING 过滤分组
SELECT user_id, COUNT(*) AS cnt, SUM(amount) AS total
FROM orders
WHERE status = 'paid'                 -- 先过滤行
GROUP BY user_id
HAVING total > 1000                   -- 再过滤分组
ORDER BY total DESC
LIMIT 10;

-- 子查询：先查每个用户最近一单
SELECT *
FROM orders o
WHERE created_at = (
  SELECT MAX(created_at)
  FROM orders
  WHERE user_id = o.user_id
);

-- EXISTS：只判断有没有，不关心具体值
SELECT u.*
FROM users u
WHERE EXISTS (
  SELECT 1 FROM orders o WHERE o.user_id = u.id
);
```

```text
JOIN 字段要有索引，否则容易全表扫描
小表驱动大表，EXPLAIN 看驱动顺序
GROUP BY 后 select 的列要么在 group by 里，要么用聚合函数
大偏移分页用游标/延迟关联，不要 LIMIT 100000,20
```

### 九、常用函数（够用即可）

```sql
-- 字符串
SELECT CONCAT('web-', 1);                  -- 拼接：web-1
SELECT LENGTH('你好'), CHAR_LENGTH('你好'); -- 字节数 / 字符数
SELECT SUBSTRING('abcdef', 2, 3);          -- 从第 2 位取 3 个：bcd
SELECT REPLACE('a-b', '-', '_');           -- 替换：a_b

-- 时间
SELECT NOW(), CURDATE(), CURTIME();        -- 当前时间 / 日期 / 时分秒
SELECT DATE_FORMAT(NOW(), '%Y-%m-%d %H:%i:%s'); -- 格式化时间
SELECT DATE_SUB(NOW(), INTERVAL 7 DAY);    -- 7 天前，常用于范围查询

-- 条件
SELECT IF(status = 'paid', 1, 0) FROM orders; -- 简单二选一
SELECT CASE WHEN amount > 100 THEN 'big' ELSE 'small' END FROM orders; -- 多条件

-- 聚合
SELECT COUNT(*), SUM(amount), AVG(amount), MAX(amount), MIN(amount)
FROM orders;                               -- 行数/总额/均值/最大/最小
```

```text
函数不要包在索引列上：WHERE DATE(created_at)=... 会导致索引失效
改成范围查询：created_at >= '2026-12-01' AND created_at < '2026-12-02'
```

### 十、字符集与排序规则

```sql
SHOW VARIABLES LIKE 'character_set%';   -- 看服务端/连接字符集
SHOW VARIABLES LIKE 'collation%';       -- 看排序规则

CREATE DATABASE app
  CHARACTER SET utf8mb4                 -- 完整 UTF-8
  COLLATE utf8mb4_unicode_ci;           -- 大小写不敏感
```

```text
统一用 utf8mb4，避免 emoji/生僻字乱码
utf8mb4_unicode_ci 大小写不敏感
utf8mb4_bin 区分大小写
库/表/连接字符集要一致，否则可能乱码或索引失效
```

### 十一、SQL 书写与排错习惯

```text
1. UPDATE/DELETE 先写 WHERE，再补 SET
2. 执行前先用 SELECT 验证条件
3. 大表 DDL/批量删除先看执行计划和时间
4. 事务里不要放网络调用/长时间等待
5. 生产 SQL 走审核，避免全表更新
6. 遇到慢 SQL，先 EXPLAIN，不要盲目加索引
```

```sql
-- 看表结构/索引
SHOW CREATE TABLE orders\G
SHOW INDEX FROM orders;

-- 看当前连接/慢 SQL
SHOW FULL PROCESSLIST;

-- 看 InnoDB 状态（锁、死锁、事务）
SHOW ENGINE INNODB STATUS\G
```

------

### 十二、SQL 注入与安全

```python
# ❌ 错误：字符串拼接，用户输入可以改变 SQL 结构（SQL 注入）
sql = "SELECT * FROM users WHERE name = '" + name + "'"

# ✅ 正确：参数化查询，驱动会转义参数
cursor.execute("SELECT * FROM users WHERE name = %s", (name,))
```

```text
应用账号只给必要权限
不要用 root 连应用
参数化查询，不要拼 SQL
错误信息不要直接返回给前端
敏感表加审计/脱敏
```

### 十三、常见 SQL 面试题

```text
Q：COUNT(*)、COUNT(1)、COUNT(列) 区别？
A：COUNT(*) 统计行数；COUNT(1) 同理；COUNT(列) 不统计 NULL。

Q：VARCHAR 和 CHAR 区别？
A：VARCHAR 变长、省空间；CHAR 定长、适合短固定值。

Q：DELETE、TRUNCATE、DROP 区别？
A：DELETE 可带 WHERE、可回滚；TRUNCATE 清空表、快、不可回滚；
   DROP 删表结构。

Q：UNION 和 UNION ALL 区别？
A：UNION 去重排序；UNION ALL 不去重、快。

Q：IN 和 EXISTS 怎么选？
A：子查询结果小用 IN；外表小、子查询大常用 EXISTS；最终看 EXPLAIN。

Q：NULL 和空字符串区别？
A：NULL 表示未知，参与运算/比较要用 IS NULL；空字符串是确定值。

Q：索引什么时候失效？
A：列上做函数/运算、隐式类型转换、前导模糊 LIKE '%x'、
   联合索引不满足最左前缀、区分度太低。
```

### 十四、MySQL 8 常用命令

```bash
# 查看版本/状态
mysql --version
mysqladmin -u root -p status
mysqladmin -u root -p ping

# 导出/导入
mysqldump -u root -p --single-transaction app > app.sql
mysql -u root -p app < app.sql

# 查看连接/进程
mysql -u root -p -e "SHOW FULL PROCESSLIST;"

# 查看变量
mysql -u root -p -e "SHOW VARIABLES LIKE 'max_connections';"
```

------

### 十五、库表设计习惯

```sql
CREATE TABLE orders (
  id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,   -- 代理主键，避免业务字段做主键
  order_no CHAR(32) NOT NULL,                    -- 业务单号，加唯一索引
  user_id BIGINT UNSIGNED NOT NULL,              -- 关联用户
  amount DECIMAL(12,2) NOT NULL,                 -- 金额用 DECIMAL，避免精度丢失
  status TINYINT NOT NULL DEFAULT 0,             -- 状态用数字，别用长字符串
  created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP, -- 创建时间自动填
  updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP, -- 更新自动刷新
  PRIMARY KEY (id),                              -- 主键
  UNIQUE KEY uk_order_no (order_no),             -- 业务唯一键
  KEY idx_user_created (user_id, created_at)     -- 高频查询联合索引
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;         -- 事务引擎 + utf8mb4
```

```text
每张表要有主键
金额用 DECIMAL，不用 FLOAT/DOUBLE
时间字段统一 created_at/updated_at
状态用 TINYINT + 注释，别用长字符串
业务唯一键加 UNIQUE
高频查询列建联合索引，注意最左前缀
外键在互联网高并发场景少用，靠应用保证
大表分页/归档/分区要提前设计
```

------

> 备注：基础篇到这里够用了；原理看 02，运维看 03。
