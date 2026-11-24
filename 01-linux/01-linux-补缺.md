> Linux 补缺：现有 01-linux 里缺的、或只有碎片的知识点，集中成一篇。
> 覆盖：内核参数与限制、时间同步、备份恢复、日常巡检、安全加固、入侵排查、日志体系、网络进阶、性能工具、三个小工具。

------

### 一、内核参数与限制

#### 1.1 改内核参数的三层

```Shell
# 第 1 层：临时生效，重启丢失（调试用）
sysctl -w net.ipv4.ip_forward=1
echo 1 > /proc/sys/net/ipv4/ip_forward       # 等价写法

# 第 2 层：永久生效（推荐，自己建一个文件，不要改 sysctl.conf）
vi /etc/sysctl.d/99-tuning.conf
sysctl --system                              # 重新加载所有配置
sysctl -p /etc/sysctl.d/99-tuning.conf       # 只加载指定文件

# 第 3 层：开机自动跑（不推荐，和 systemd 的 sysctl 服务会打架）
# 放 /etc/rc.local 里手动 sysctl -w，属于老做法，只在前两层不可用时才用

# 查看当前值 / 确认是否生效
sysctl net.core.somaxconn
cat /proc/sys/net/core/somaxconn

# ⚠️ 加载顺序：/etc/sysctl.conf 先加载，然后按文件名字典序加载 /etc/sysctl.d/*.conf
#    同名参数后加载的覆盖前面的，所以自己的文件用 99- 前缀，保证最后生效
```

#### 1.2 网络参数（net.*）

```Shell
# ---- 连接队列：解决「高并发下连接被拒 / SYN 丢包」----
net.core.somaxconn = 32768                   # accept 队列上限，默认 4096，Nginx/Redis 必须调大
net.ipv4.tcp_max_syn_backlog = 16384         # 半连接（SYN）队列上限
net.core.netdev_max_backlog = 16384          # 网卡收包队列，万兆网卡建议调大

# ---- 端口与 TIME_WAIT：解决「端口耗尽 / TIME_WAIT 过多」----
net.ipv4.ip_local_port_range = 1024 65535    # 本地端口范围，默认 32768-60999 只有 2.8 万个
net.ipv4.tcp_tw_reuse = 1                    # 允许复用 TIME_WAIT 连接（仅对客户端有效）
net.ipv4.tcp_fin_timeout = 15                # FIN_WAIT_2 超时，默认 60
net.ipv4.tcp_max_tw_buckets = 20000          # TIME_WAIT 总量上限，超了直接清

# ⚠️ tcp_tw_reuse 需要同时开启 net.ipv4.tcp_timestamps=1（现在默认开）
# ⚠️ 不要再用 tcp_tw_recycle，Linux 4.12 起已移除

# ---- 保活：解决「长连接被中间设备静默断开」----
net.ipv4.tcp_keepalive_time = 600            # 空闲多久开始探测，默认 7200
net.ipv4.tcp_keepalive_intvl = 15            # 探测间隔
net.ipv4.tcp_keepalive_probes = 3            # 探测几次判定死亡

# ---- 防护 ----
net.ipv4.tcp_syncookies = 1                  # SYN flood 时启用 syncookie
net.ipv4.conf.all.rp_filter = 1              # 反向路径过滤，防 IP 欺骗

# ---- 转发：容器、NAT、路由器角色必须开 ----
net.ipv4.ip_forward = 1
net.bridge.bridge-nf-call-iptables = 1       # K8s + Docker 环境必开
```

#### 1.3 内存参数（vm.*）

```Shell
# ---- swap 倾向 ----
vm.swappiness = 10
# 默认 60；数据库/Oracle 建议 1-10
# 设为 0 表示「尽量不用」，但内存不足时仍会 swap，且极端情况下 OOM 更容易触发，不要迷信 0

# ---- overcommit：解决「程序申请内存失败 / fork 失败」----
vm.overcommit_memory = 1
# 0 = 启发式检查（默认），1 = 总是允许超额申请，2 = 严格按比例
# Redis 官方要求设为 1，否则后台 save 时 fork 可能失败

# ---- 单进程 mmap 数量：ES / 大内存服务需要 ----
vm.max_map_count = 262144
# 默认 65530；Elasticsearch 启动报 "max virtual memory areas vm.max_map_count is too low" 就调它

# ---- 脏页回写：解决「写入抖动 / IO 突刺」----
vm.dirty_ratio = 20                          # 脏页占内存超过这个比例，进程写入被阻塞
vm.dirty_background_ratio = 10               # 超过这个比例，后台开始回写
# 大内存机器建议改成字节数：vm.dirty_bytes / vm.dirty_background_bytes

# ---- OOM 行为 ----
vm.panic_on_oom = 0                          # 0 = 触发 OOM Killer 杀进程，1 = 直接 panic
```

#### 1.4 文件系统参数（fs.*）

```Shell
# 系统级最大文件句柄数（所有进程之和）
fs.file-max = 2097152

# 单进程能打开的最大 fd 的硬上限
fs.nr_open = 2097152
# ⚠️ 必须 >= ulimit -n，否则 ulimit 设不上去，报 "Operation not permitted"

# inotify 监控数量：IDE、日志采集、Tail 类工具需要
fs.inotify.max_user_watches = 524288         # 默认 8192，跑 IDE + 文件监控容易耗尽
fs.inotify.max_user_instances = 512

# 查看当前系统已用句柄：第一列已分配、第二列空闲、第三列上限
cat /proc/sys/fs/file-nr
```

#### 1.5 ulimit 的三处配置（面试高频）

```Shell
# ============ 第 1 处：当前 shell 临时生效 ============
ulimit -n              # 查看当前限制
ulimit -n 65535        # 只在当前 shell 及其子进程生效，退出即失效
ulimit -a              # 看全部限制

# ============ 第 2 处：用户级永久（登录 shell 生效）============
vi /etc/security/limits.conf
# 格式：<域> <类型> <项> <值>
# *       soft    nofile      65535
# *       hard    nofile      65535
# root    soft    nofile      65535
# 也可以在 /etc/security/limits.d/99-nofile.conf 里单独写，优先级更高

# ⚠️ 关键坑：limits.conf 对 systemd 服务不生效！
#    systemd 启动的服务不经过 PAM 登录流程，读不到 limits.conf

# ============ 第 3 处：systemd 服务（生产服务必须用这个）============
# 单个服务：写进 unit 文件
systemctl edit myapp.service
# 在打开的文件里写：
# [Service]
# LimitNOFILE=65535
# LimitNPROC=65535

# 全局默认：改 /etc/systemd/system.conf
# DefaultLimitNOFILE=65535

systemctl daemon-reload
systemctl restart myapp

# ============ 验证（一定要看进程实际生效值）============
cat /proc/$(pgrep -f myapp | head -1)/limits | grep -i "open files"
# 输出 Max open files 65535 65535 files 才算真的生效
```

#### 1.6 调优的风险与验证

```Shell
# 改之前先备份现值
sysctl -a > /root/sysctl.before

# 一次只改一组，改完压测/观察 30 分钟，关注这些指标有没有恶化
ss -s                                          # 连接状态统计
netstat -s | grep -i "listen\|overflow"        # 队列溢出
cat /proc/net/sockstat                         # socket 内存占用
dmesg -T | tail -50                            # 有没有内核报错

# 回滚：直接删掉 /etc/sysctl.d/99-tuning.conf，再 sysctl --system
```

------

### 二、时间同步（chrony）

#### 2.1 为什么必须做

```text
证书校验     客户端与服务端时间差超过证书有效期边界会直接握手失败
JWT / Token  exp 判断错误，导致「刚签发就过期」或「过期还能用」
K8s          etcd 的 raft 租约、证书轮换、事件时间排序都依赖时钟
日志排查     多机日志时间不一致，根本拼不出故障时间线
定时任务     整点任务在时间跳变时可能重复执行或漏执行
```

经验阈值：**集群内节点之间偏差应 < 100ms，超过 1s 就可能出诡异问题**。

#### 2.2 chrony 配置

```Shell
# 安装（RHEL 系默认已装）
dnf install -y chrony
systemctl enable --now chronyd

vi /etc/chrony.conf

# ============ 时间源 ============
# 公网源（能上外网时用）
# pool 2.rhel.pool.ntp.org iburst
# 国内可用：
# server ntp.aliyun.com iburst
# server ntp1.tencent.com iburst

# 内网自建源（推荐，集群内只允许一台机器出网校时）
# server 10.0.0.1 iburst

# ============ 关键参数 ============
# driftfile /var/lib/chrony/drift     记录晶振漂移，重启后快速收敛
# makestep 1.0 3                      前 3 次校正若偏差 > 1 秒，直接跳变（不是慢慢调）
# rtcsync                             同步到硬件时钟
# logdir /var/log/chrony              排查时打开

# ============ 作为内网时间服务器时 ============
# allow 10.0.0.0/24                   允许这个网段来同步
# local stratum 10                    自己出问题时降级为 10 层，仍能给下游供时

systemctl restart chronyd
```

#### 2.3 排障

```Shell
# 看当前与源的同步状态
chronyc sources -v
# 输出里看两个字符：
#   M 列：^* 表示当前选中的源（这是关键）
#        ^+ 备选   ^- 排除   ^? 不可达
#   S 列：s 表示已同步

# 看整体同步状态
chronyc tracking
# 重点三个字段：
#   System time   ：本机时间偏差，正常应 < 0.1 秒
#   Last offset   ：上次校正的偏差
#   Leap status   ：Normal 才正常

# 手动强制校正一次（偏差很大时）
chronyc makestep

# 系统层面确认
timedatectl status
#  System clock synchronized: yes    ← 必须为 yes
#  NTP service: active

# 检查与设置时区
timedatectl list-timezones | grep -i shanghai
timedatectl set-timezone Asia/Shanghai
```

#### 2.4 常见故障对照

```text
现象                           原因                   处理
chronyc sources 全是 ^?        UDP 123 被防火墙拦     放行 123/udp
System clock synchronized: no  chronyd 没起/无可用源  systemctl status chronyd
偏差一直很大                   makestep 没配/源太远   配 makestep 1.0 3，换近的源
虚拟机时间越走越慢             宿主没开时间同步       宿主侧开启，客户机装 chrony
容器里时间不对                 容器共享宿主时钟       只能修宿主，容器里改不了
```

------

### 三、备份与恢复

#### 3.1 先定指标，再选工具

```text
RPO（Recovery Point Objective）  能容忍丢多少数据 → 决定备份频率
RTO（Recovery Time Objective）   能容忍停多久     → 决定备份方式和恢复手段

3-2-1 原则
    3 份副本（1 份生产 + 2 份备份）
    2 种介质（本地磁盘 + 对象存储/磁带）
    1 份异地（防机房级故障）

⚠️ 备份没验证过恢复 = 没有备份
```

```text
数据类型  推荐方式                      频率
配置文件  tar + git 版本管理            每次变更
业务文件  rsync 增量                    每小时/每天
数据库    逻辑备份 + binlog / 物理备份  每天全量 + 实时增量
整机      快照 / 镜像                   变更前
```

#### 3.2 rsync 增量备份

```Shell
# 基本用法（注意末尾斜杠：/data/ 表示复制目录内容，/data 表示复制目录本身）
rsync -avz /data/ backup@10.0.0.2:/backup/data/

# 生产常用：保留属主权限、删除目标多余文件、限速、断点续传
rsync -avz --delete --partial --bwlimit=50M \
      --exclude='*.log' --exclude='cache/' --exclude='tmp/' \
      /app/ backup@10.0.0.2:/backup/app/

# 先演练，看清楚要删什么再真跑（强烈建议）
rsync -avz --delete --dry-run /app/ backup@10.0.0.2:/backup/app/

# 走非标准端口
rsync -avz -e "ssh -p 2222" /data/ backup@10.0.0.2:/backup/data/

# 只拉增量清单
rsync -avzn --delete /app/ backup@10.0.0.2:/backup/app/ | grep -v '^\.'

# ⚠️ --delete 是双刃剑：源目录被误删，一跑就把备份也删了
#    防护：备份端做只读快照，或用 --backup --backup-dir 保留被删文件
rsync -avz --delete --backup --backup-dir=/backup/deleted/$(date +%F) /app/ /backup/app/
```

#### 3.3 tar 全量归档

```Shell
# 备份 /etc（配置最常见，也最容易改坏）
tar -czf /backup/etc-$(date +%F).tar.gz \
    --exclude='/etc/ssh/ssh_host_*' \
    /etc

# 备份整个系统（要排除虚拟文件系统，否则会卡死或备份出垃圾）
tar -czf /backup/rootfs-$(date +%F).tar.gz \
    --exclude=/proc --exclude=/sys --exclude=/dev \
    --exclude=/run --exclude=/tmp --exclude=/backup \
    --exclude=/data \
    /

# 查看包内容 / 只解压其中一部分
tar -tzf /backup/etc-2026-11-23.tar.gz | head -20
tar -xzf /backup/etc-2026-11-23.tar.gz -C /tmp/restore etc/nginx/

# 校验包是否完整
gzip -t /backup/etc-2026-11-23.tar.gz && echo "包完好"
```

#### 3.4 快照（LVM / 文件系统）

```Shell
# LVM 快照：瞬间完成，不占额外 IO，适合「变更前打点」
lvcreate -L 10G -s -n lv_data_snap /dev/vg0/lv_data
mount -o ro /dev/vg0/lv_data_snap /mnt/snap

# 从快照里拷文件出来
cp -a /mnt/snap/important /backup/

umount /mnt/snap
lvremove -f /dev/vg0/lv_data_snap

# ⚠️ 快照空间必须留够「快照存活期间的数据变化量」
#    写满后快照自动失效（xfs/ext4 上会直接丢弃），且不会报警

# xfs 的 reflink 快照（需要底层支持，本地盘 xfs 一般可以）
cp --reflink=always /data/bigfile /backup/bigfile
```

#### 3.5 数据库备份要点

```Shell
# MySQL 逻辑备份：一致性好、可跨版本，但大库慢
mysqldump --single-transaction --routines --triggers \
          --all-databases > /backup/mysql-$(date +%F).sql
#  --single-transaction：InnoDB 下不锁表（关键）

# MySQL 物理备份：快，需要 xtrabackup
xtrabackup --backup --target-dir=/backup/mysql/$(date +%F)

# binlog 增量：全量 + binlog 回放 = 精确到秒的恢复
mysqlbinlog --start-datetime="2026-11-23 10:00:00" \
            /var/lib/mysql/binlog.000123 > /tmp/incr.sql

# 恢复顺序：先全量，再按顺序回放 binlog
mysql < /backup/mysql-2026-11-23.sql
mysql < /tmp/incr.sql

# Redis
redis-cli BGSAVE                       # 生成 dump.rdb
redis-cli --rdb /backup/redis.rdb      # 直接拉一份
```

#### 3.6 恢复演练（每季度一次）

```Shell
# 1. 在隔离环境/临时目录恢复，不碰生产
mkdir -p /tmp/restore && tar -xzf /backup/etc-2026-11-23.tar.gz -C /tmp/restore

# 2. 校验关键文件内容与权限
diff -r /tmp/restore/etc/nginx /etc/nginx && echo "配置一致"

# 3. 记录耗时（这个数字就是你的 RTO）
time tar -xzf /backup/rootfs-2026-11-23.tar.gz -C /mnt/restore

# 4. 把演练结果写进文档：包大小、恢复耗时、踩到的坑
```

------

### 四、日常巡检

#### 4.1 60 秒看一台机器

```Shell
uptime                         # 负载、运行时长
free -h                        # 内存与 swap
df -h                          # 磁盘空间（每块盘都要看）
df -i                          # inode（小文件多的机器必看）
ss -s                          # 连接状态总览
top -bn1 | head -15            # CPU Top
dmesg -T | tail -20            # 内核最近报错（OOM、IO error、网卡 down）
systemctl --failed             # 失败的服务
```

#### 4.2 每日巡检清单

```text
□ 磁盘空间：所有分区使用率 < 80%，无增长异常
□ inode：使用率 < 80%
□ 内存：available 充足，swap 使用无持续增长
□ 负载：15 分钟负载 < CPU 核数 × 0.7
□ 服务：systemctl --failed 为空
□ 端口：关键端口在监听（ss -lntp）
□ 备份：昨天的备份任务成功，包大小正常（不是 0 也不是明显变小）
□ 日志：ERROR 数量与昨日相比无突增
□ 证书：剩余有效期 > 30 天
□ 时间：chronyc tracking 偏差 < 0.1s，synchronized: yes
□ 连接：TIME_WAIT / CLOSE_WAIT 无异常增长
□ 告警：昨晚告警是否都已处理并记录
```

#### 4.3 每周巡检清单

```text
□ 系统更新：安全补丁是否需应用（dnf updateinfo list security）
□ 账号：新增/离职账号是否已处理，sudo 权限是否定期复核
□ 定时任务：是否有失败记录（grep CRON /var/log/cron）
□ 日志轮转：/var/log 总量是否受控，旧日志是否被清理
□ 备份验证：随机抽一个包做恢复演练
□ 容量趋势：磁盘/内存/连接数近 30 天趋势，预判何时到阈值
□ 证书：全量扫描所有证书到期时间
□ 配置漂移：关键配置文件与基线比对（/etc/ssh/sshd_config 等）
```

#### 4.4 指标基线（判断「异常」的依据）

```text
指标            正常范围      需要关注          告警
load (15min)    < 核数 × 0.7  核数 × 0.7 ~ 1.0  > 核数 × 1.0 持续 5min
内存 available  > 总内存 20%  10% ~ 20%         < 10%
swap 使用       0             缓慢增长          持续增长或 > 30%
磁盘使用率      < 70%         70% ~ 85%         > 85%
inode 使用率    < 70%         70% ~ 85%         > 85%
TIME_WAIT       几百 ~ 几千   > 1 万            持续 > 2 万
CLOSE_WAIT      0             几十              持续增长（应用没关连接）
%util (磁盘)    < 60%         60% ~ 80%         > 80% 且 await > 20ms
```

#### 4.5 巡检脚本骨架

```bash
#!/usr/bin/env bash
# /opt/check/daily.sh —— 每日巡检，异常项打到 stdout，全部正常则退出码 0
set -uo pipefail

THRESH_DISK=85
THRESH_INODE=85
THRESH_MEM=10
fail=0

note() { printf '[%s] %s\n' "$1" "$2"; }

# ---- 磁盘 ----
while read -r used mount; do
    pct=${used%\%}
    if [ "$pct" -ge "$THRESH_DISK" ]; then
        note FAIL "磁盘 $mount 使用率 ${pct}%"; fail=1
    fi
done < <(df -hP | awk 'NR>1 && $1!="tmpfs"{print $5, $6}')

# ---- inode ----
while read -r used mount; do
    pct=${used%\%}
    if [ "$pct" -ge "$THRESH_INODE" ]; then
        note FAIL "inode $mount 使用率 ${pct}%"; fail=1
    fi
done < <(df -iP | awk 'NR>1 && $1!="tmpfs"{print $5, $6}')

# ---- 内存 ----
mem_avail=$(awk '/MemAvailable/{printf "%d", $2*100/$1}' /proc/meminfo)
[ "$mem_avail" -lt "$THRESH_MEM" ] && { note FAIL "可用内存仅 ${mem_avail}%"; fail=1; }

# ---- 失败的服务 ----
if systemctl --failed --no-legend | grep -q .; then
    note FAIL "存在失败服务"; systemctl --failed --no-legend; fail=1
fi

# ---- 时间同步 ----
chronyc tracking 2>/dev/null | grep -q "Leap status *: Normal" \
    || { note FAIL "时间同步异常"; fail=1; }

[ "$fail" -eq 0 ] && echo "ALL OK"
exit "$fail"
```

------

### 五、安全加固基线

#### 5.1 账号与认证

```Shell
# ---- 清理账号 ----
awk -F: '$3==0 {print $1}' /etc/passwd          # 查所有 UID=0 的账号，只应有 root
awk -F: '$2=="" {print $1}' /etc/shadow         # 空密码账号，必须处理
awk -F: '$7!~/nologin|false/ {print $1,$7}' /etc/passwd   # 可登录 shell 的账号

# 锁定 / 解锁 / 删除
usermod -L olduser                  # 锁定（前面加 !）
usermod -U olduser                  # 解锁
usermod -s /sbin/nologin olduser    # 禁止登录，但保留账号给服务用
userdel -r olduser                  # 删除账号与家目录

# 密码有效期
chage -l alice
chage -M 90 -m 8 -W 7 alice         # 最长 90 天、最短 8 天、提前 7 天提醒
```

```Shell
# ---- 密码复杂度 ----
vi /etc/security/pwquality.conf
# minlen = 10                       最短长度
# minclass = 3                      至少包含 3 类字符
# dcredit = -1                      至少 1 个数字
# ucredit = -1                      至少 1 个大写
# maxrepeat = 3                     不允许连续 3 个相同字符

# ---- 登录失败锁定 ----
vi /etc/security/faillock.conf
# deny = 5                          连续失败 5 次
# unlock_time = 900                 锁定 15 分钟

# ---- 登录超时 ----
echo 'TMOUT=600' >> /etc/profile.d/timeout.sh   # 10 分钟无操作自动退出
```

#### 5.2 sudo 精细控制

```Shell
# 永远用 visudo 编辑，保存时会做语法检查
visudo -f /etc/sudoers.d/ops

# 只允许执行指定命令（最推荐）
# alice ALL=(root) /usr/bin/systemctl restart nginx, /usr/bin/systemctl status nginx

# 允许一组命令
# Cmnd_Alias NGINX = /usr/bin/systemctl * nginx, /usr/bin/nginx -t
# alice ALL=(root) NGINX

# 免密（仅限自动化账号，且命令要极窄）
# deploy ALL=(root) NOPASSWD: /usr/bin/systemctl restart myapp

# 禁止某用户用 sudo
# bob ALL=(ALL) !ALL

# ---- 审计：谁在什么时候 sudo 做了什么 ----
grep -i sudo /var/log/secure           # RHEL
grep -i sudo /var/log/auth.log         # Debian
```

#### 5.3 SSH 加固

```Shell
vi /etc/ssh/sshd_config

# Port 22                             改端口只是降噪，不是安全措施
# PermitRootLogin no                  禁止 root 直接登录
# PasswordAuthentication no           只允许密钥
# PubkeyAuthentication yes
# PermitEmptyPasswords no
# MaxAuthTries 3                      认证失败 3 次断开
# LoginGraceTime 30                   登录超时
# ClientAliveInterval 300             5 分钟无操作断开
# ClientAliveCountMax 2
# AllowUsers ops deploy               白名单，比 DenyUsers 安全
# UseDNS no                           关闭反向解析，登录快很多
# X11Forwarding no
# Banner /etc/issue.net

sshd -t                              # 先检查语法
systemctl reload sshd

# ⚠️ 改完端口/认证方式前，务必保持一个已登录会话，另开会话验证成功再退出
```

#### 5.4 文件权限与完整性

```Shell
# ---- 关键文件权限 ----
chmod 644 /etc/passwd
chmod 000 /etc/shadow               # 或 640 root:shadow
chmod 644 /etc/group
chmod 600 /etc/ssh/ssh_host_*_key
chmod 700 /root /home/*             # 家目录不希望被别人读

# ---- 查「意外可写」的文件 ----
find /etc /usr/bin /usr/sbin -type f -perm -o+w -ls     # 其他人可写，危险
find / -type f -perm -4000 -ls                          # 所有 SUID 文件，逐个核对
```

```Shell
# ---- AIDE 文件完整性 ----
dnf install -y aide
aide --init
mv /var/lib/aide/aide.db.new.gz /var/lib/aide/aide.db.gz
aide --check                        # 每日 cron 跑，输出被改动的文件
```

#### 5.5 CIS 基线 10 条速查

```text
1   禁用 root 远程登录            PermitRootLogin no
2   SSH 只允许密钥                PasswordAuthentication no
3   密码策略：长度/复杂度/有效期  pwquality + chage
4   登录失败锁定                  faillock deny=5
5   关闭不需要的服务              systemctl list-unit-files --state=enabled
6   防火墙默认拒绝                firewall-cmd --set-default-zone=drop
7   SELinux enforcing             getenforce
8   关键文件权限收敛              shadow/passwd/ssh key
9   审计开启                      auditd 运行 + 关键规则
10  补丁及时                      dnf updateinfo list security
```

```Shell
# 现状自查（一条命令看个大概）
getenforce; systemctl is-active firewalld auditd; \
grep -E '^(PermitRootLogin|PasswordAuthentication)' /etc/ssh/sshd_config; \
ss -lntp | wc -l
```

------

### 六、入侵排查

#### 6.1 处置顺序

```text
1. 先隔离，不要先删：断网（不要关机，内存里有证据）、快照留存
2. 保留现场：/var/log 全量打包、ps/last/ss 输出存证
3. 确认范围：单机还是横向扩散，同网段其他机器是否也中招
4. 取证分析：账号/进程/网络/启动项/文件
5. 处置：清理或重装（生产环境强烈建议重装，不信任任何残留）
6. 复盘：入口是什么，同类机器是否都有这个洞
```

#### 6.2 五个必查方向

```Shell
# ============ 1. 账号 ============
awk -F: '$3==0{print}' /etc/passwd          # 有没有新增的 UID=0
awk -F: '$2==""{print}' /etc/shadow         # 空密码账号
last | head -20                             # 最近登录记录
lastb | head -20                            # 失败登录（爆破痕迹）
grep -i "accepted\|failed" /var/log/secure | tail -50

# ============ 2. 进程 ============
ps auxf                                     # 看进程树，注意父进程是 1 但没有服务名的
ps -eo pid,ppid,user,%cpu,%mem,etime,cmd --sort=-%cpu | head -20
ls -l /proc/<PID>/exe                       # 该进程的真实可执行文件路径
ls -l /proc/<PID>/cwd                       # 工作目录
cat /proc/<PID>/cmdline | tr '\0' ' '       # 完整命令行（ps 可能被篡改）
lsof -p <PID>                               # 打开的文件和连接

# 挖矿特征：CPU 长期 100%，进程名伪装成 kdevtmpfsi / kinsing / [kworkerds]
# 常见位置：/tmp /var/tmp /dev/shm（这几个目录的可执行文件一律可疑）

# ============ 3. 网络 ============
ss -antp                                    # 所有连接与对应进程
ss -antp | grep ESTAB                       # 看外联，陌生公网 IP 要警惕
ss -lntp                                    # 异常的监听端口
netstat -rn                                 # 路由被改（流量劫持）

# ============ 4. 启动项 / 持久化 ============
crontab -l; ls -l /etc/cron.* /var/spool/cron/
systemctl list-unit-files --state=enabled
cat /etc/rc.local 2>/dev/null
ls -l /etc/ld.so.preload                    # 有内容就是恶意（LD_PRELOAD 劫持）
cat ~/.bashrc ~/.bash_profile /etc/profile  # 有没有追加的可疑命令
ls -l /etc/systemd/system/*.service         # 有没有伪装成系统服务的

# ============ 5. 文件 ============
find /tmp /var/tmp /dev/shm -type f -perm -u+x -ls   # 临时目录的可执行文件
find / -mtime -2 -type f -perm -u+x 2>/dev/null | grep -vE '^/(proc|sys)' | head -50
lsattr -R /tmp /dev/shm 2>/dev/null | grep -i 'i'    # 被加了不可变属性的文件

# rootkit 检测
dnf install -y rkhunter chkrootkit
rkhunter --check --skip-keypress
chkrootkit
```

#### 6.3 常见后门位置速查

```text
位置                             说明
/etc/ld.so.preload               动态库劫持，最常见也最隐蔽
/etc/cron.d/ /var/spool/cron/    定时回连
~/.ssh/authorized_keys           追加的公钥（登录不留密码）
/etc/systemd/system/xxx.service  伪装成系统服务
/etc/rc.local /etc/profile.d/    开机/登录执行
/usr/bin/ /usr/sbin/             替换常用命令（ps/netstat/ls 被换）
SSH 的 PAM 模块                  /lib*/security/
内核模块                         lsmod 里的陌生模块
```

------

### 七、日志体系

#### 7.1 分级规范（团队约定比工具重要）

```text
级别      什么时候打                                线上是否输出
ERROR     影响业务的失败，需要人介入                 是，必须带上下文
WARN      能自愈但值得关注（重试成功、降级）         是
INFO      关键业务节点（启动、配置加载、请求摘要）   是，控制量
DEBUG     排查细节                                  否，需要时动态打开

⚠️ 反模式
    · 每行日志都打 ERROR（告警疲劳，真问题被淹没）
    · 日志里打密码、token、身份证、完整手机号（合规问题）
    · 一条请求打 20 行 INFO（存储成本爆炸，检索困难）
    · 用 print / echo 代替结构化日志
```

```text
一条好日志应该包含
    时间（带时区） + 级别 + 服务名 + trace_id/request_id + 关键字段 + 结果

反面例子
    error: failed

正面例子
    2026-11-23T10:00:01+08:00 ERROR order-svc create_order trace_id=abc123
    user_id=42 amount=99.00 reason="inventory timeout" cost_ms=3000
```

#### 7.2 logrotate 完整配置

```Shell
# 主配置（全局默认，一般不用改）
vi /etc/logrotate.conf

# 为单个服务建片段：/etc/logrotate.d/myapp
```

```text
/var/log/myapp/*.log {
    daily                   # 每天轮转（也可 weekly / monthly / size 100M）
    rotate 14               # 保留 14 份
    missingok               # 文件不存在不报错
    notifempty              # 空文件不轮转
    compress                # 压缩旧日志
    delaycompress           # 最近一份先不压（还在写）
    dateext                 # 用日期做后缀（.2026-11-23）而不是 .1 .2
    maxsize 100M            # 超过 100M 也立即轮转（和 daily 取「或」）
    create 0644 app app     # 轮转后新建文件，指定权限和属主
    sharedscripts
    postrotate
        # 让应用重新打开日志文件（否则应用继续写旧 inode，日志丢失）
        systemctl reload myapp 2>/dev/null || true
        # 或 kill -USR1 $(cat /var/run/myapp.pid)
    endscript
}
```

```Shell
# ⚠️ 两种模式只能选一个：
#    create 模式 + postrotate 通知应用重开（推荐，不丢日志）
#    copytruncate 模式（不支持重开的应用才用，有丢日志风险）

# 测试与手动执行
logrotate -d /etc/logrotate.d/myapp        # dry-run，看它要做什么
logrotate -vf /etc/logrotate.d/myapp       # 强制执行一次
logrotate -s /var/lib/logrotate/logrotate.status /etc/logrotate.conf   # 指定状态文件
```

#### 7.3 集中采集（rsyslog 转发）

```Shell
# ============ 客户端：转发到日志服务器 ============
vi /etc/rsyslog.d/50-forward.conf
# *.* @@10.0.0.100:514        # @@ 是 TCP，@ 是 UDP（推荐 TCP，不丢）
# 只转发指定级别：
# *.info;mail.none;authpriv.none  @@10.0.0.100:514

systemctl restart rsyslog
```

```Shell
# ============ 服务端：接收 ============
vi /etc/rsyslog.conf
# module(load="imtcp")
# input(type="imtcp" port="514")

# 按来源 IP 分目录存放
# $template RemoteLogs,"/data/logs/%FROMHOST-IP%/%$YEAR%-%$MONTH%/%syslogfacility-text%.log"
# *.* ?RemoteLogs
# & ~                          # 收下后不再写本地

systemctl restart rsyslog

# 防火墙放行
firewall-cmd --add-port=514/tcp --permanent && firewall-cmd --reload
```

#### 7.4 成本与保留

```text
日志量估算
    单条 200 字节 × 每天 1000 万条 ≈ 2 GB/天 ≈ 60 GB/月
    压缩后通常降到 1/10

保留策略（按合规与排障需要取较大值）
    访问日志       7-30 天
    应用日志       30-90 天
    审计/安全日志  180 天以上（等保要求 6 个月）
    数据库慢日志   7-30 天

控制手段
    1. 降级：不必要的高频日志改到 DEBUG
    2. 采样：高 QPS 接口按 1% 采样
    3. 轮转：logrotate maxsize + rotate 控制总量
    4. 分离：热点日志与审计日志分不同存储，前者可短留
```

------

### 九、性能工具进阶

#### 9.1 perf + 火焰图

```Shell
# 采样 30 秒（99Hz 是经验值，减少对系统干扰）
perf record -F 99 -p <PID> -g -- sleep 30
perf report                        # 交互式看热点

# 生成火焰图（需要 FlameGraph 工具集）
git clone https://github.com/brendangregg/FlameGraph.git
perf script > /tmp/perf.out
./FlameGraph/stackcollapse-perf.pl /tmp/perf.out > /tmp/perf.folded
./FlameGraph/flamegraph.pl /tmp/perf.folded > /tmp/flame.svg
```

```text
看图要点
    x 轴宽度 = 该函数占用的 CPU 时间比例（不是调用顺序）
    顶层宽块 = 热点，从最宽的块往下找业务代码
    同一个函数被多个调用方调用，会显示成多块

采样不到符号（显示 [unknown]）时
    · 应用带 -g 编译，保留 debuginfo 或者至少不 strip
    · perf record 加 -g 拿调用栈
    · 内核符号装 kernel-debuginfo 包
```

#### 9.2 bpftrace / bcc 一行式

```Shell
# 安装
dnf install -y bpftrace bcc-tools
# Ubuntu: apt install bpftrace bpfcc-tools

# ============ 观测类（不修改系统，最安全）============
execsnoop-bpfcc                 # 谁在执行新程序（排查挖矿、异常脚本）
opensnoop-bpfcc                 # 谁在打开文件（排查配置读不到、文件句柄暴涨）
biolatency-bpfcc -D             # 磁盘 IO 延迟分布（比 iostat 更能定位单次慢 IO）
runqlat-bpfcc                   # 进程调度延迟（判断是不是 CPU 抢不到）
tcplife-bpfcc                   # TCP 连接生命周期（算 RTT、定位短连接）
syscount-bpfcc -L -p <PID>      # 系统调用耗时
```

```Shell
# bpftrace 自定义：统计 openat 的文件名 Top
bpftrace -e '
tracepoint:syscalls:sys_enter_openat {
    @[str(args->filename)] = count();
}
interval:s:10 { print(@); exit(); }
'

# ⚠️ 生产环境慎用：eBPF 工具本身开销小，但高频 tracepoint 仍可能有影响
#    先在非核心机器验证，再上生产
```

#### 9.3 sar：历史数据回看

```Shell
# 安装 sysstat 后会自动启用采集（每 10 分钟一次，保留 7-30 天）
systemctl enable --now sysstat
ls /var/log/sa/                    # sa01 ~ sa31 = 每天一个文件

# 看昨天的 CPU
sar -u -f /var/log/sa/sa22
# 看今天 14:00-15:00 的内存
sar -r -s 14:00:00 -e 15:00:00
# 看指定日期的磁盘 IO
sar -d -f /var/log/sa/sa22 | grep -v loop
# 看网络
sar -n DEV 1 5

# 价值：故障已经恢复、现场没了的第二天，还能还原当时的指标曲线
```

#### 9.4 压测工具（验证调优效果）

```Shell
# 磁盘：随机读 IOPS
fio --name=randread --ioengine=libaio --direct=1 --bs=4k \
    --iodepth=32 --numjobs=4 --runtime=60 --group_reporting \
    --filename=/data/testfile --size=2G --rw=randread

# CPU / 内存
stress-ng --cpu 8 --timeout 60s
stress-ng --vm 4 --vm-bytes 2G --timeout 60s

# HTTP
wrk -t4 -c100 -d30s --latency http://127.0.0.1:8080/health
ab -n 10000 -c 100 http://127.0.0.1:8080/

# ⚠️ 压测前确认不在业务机、不在业务时段、不影响共享存储
```

------
