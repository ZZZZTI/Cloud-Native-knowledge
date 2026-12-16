> CPU 与内存：负载与核数的关系、CPU 使用率拆解、内存与 buff/cache、OOM 判定
> 四个高频场景（CPU 100%、load 高但 CPU 空闲、内存不足/OOM、软中断不均）+ 问答

------

### 负载与整体

```Shell
# 查看系统平均负载->负载高看CPU和磁盘IO

uptime 
#时间       运行时间      用户数       负载      1分钟   5分钟   15分钟
15:30:45   up 10 days, 1 user, load average: 2.5,    3.0,   2.8

# load average < 1 为正常，负载高的几种可能
CPU不够用（us/sy占比高） → 加CPU或优化程序
磁盘太慢（wa占比高） → 换SSD或减少磁盘读写
内存不够（频繁Swap） → 加内存

w
# 用户     终端      来源IP      登陆时间   空闲时间   累计占用   当前占用   当前命令
  USER     TTY      FROM        LOGIN@   IDLE     JCPU      PCPU      WHAT
  root    pts/0  10.211.55.2    15:26    0.00s    2.75s     2.58s     sudo -i

uname -a                              # 查看系统整体信息（内核版本、架构、发行版）
lshw -short                           # 显示完整的硬件配置摘要（需要 root 权限）
lsmod                                 # 查看已加载的内核模块（驱动程序）
dmesg | grep -i "hardware\|detected"  # 查看内核检测到的硬件信息（从 dmesg 中提取）
```

### CPU

```Shell
# 实时 CPU 使用率

sar -u 2 5

top / htop [-u username] [-H（线程模式）] [-p PID]
top -bn1
# 第一行：负载
# 第二行：任务/进程数
# 第三行：%Cpu(s)
us = 应用程序占用（正常 < 70）
sy = 系统占用（正常 < 20，如果持续高说明有频繁系统调用）
id = 空闲（如果接近0说明CPU已满）
wa = I/O等待时间（如果 > 20 说明磁盘是瓶颈）
st = 被虚拟机偷走的时间（如果 > 10 说明母机超售严重）

us高 → 应用程序密集计算（死循环、复杂运算）→ 优化代码或扩容
sy高 → 系统调用频繁（上下文切换）→ 查看 vmstat 的 cs（context switch）列
wa高 → 磁盘慢 → 查 iostat，不是CPU的问题

# 进程  用户          优先级         内存       状态  占用比           占用时间   命令名
  PID  USER      PR   NI   VIRT    RES    SHR  S   %CPU   %MEM     TIME+    COMMAND
  1234 root      20   0    1680m   123m   9.2m S   0.3    1.5      1:23.45  gnome-shell
  5678 parallel  20   0    12.4g   456m   8.3m S   0.0    5.6      0:56.78  chrome
# 状态：R（运行中/可运行）、S（可中断睡眠，通常空闲）、D（不可中断睡眠，通常在等硬盘）、Z（僵尸进程）、T（被暂停/跟踪）。
# P:按CPU使用率排序/M：按内存使用率排序/q：退出/按 c：显示完整的 COMMAND 命令路径


mpstat -P ALL [每秒输出] [总次数]   # 查看 CPU 使用率的快照
lscpu                             # 查看 CPU 的详细信息（型号、频率、核数）
sar -u -f /var/log/sysstat/sa10   # 查看某天的 CPU 数据
```

### 内存

```Shell
# 查看内存总量、已用、可用 -> 内存高看Swap和缓存
sar -r 2 5

free -h
#              总内存       已使用       空闲      共享内存      缓存          可用内存
               total       used        free      shared      buff/cache   available
Mem:（物理内存） 7.6G        2.1G        1.2G      123M        4.3G         5.0G
Swap:（交换）   2.0G        0.0B        2.0G
# available < 10% → 内存紧张   Swap 使用持续增长 → 物理内存不够
关键行含义、常见异常值
   - free 小但 available 大 → 内存健康（cache 用掉了而已），别误判为内存不足
   - available 长期只有几百MB → 内存紧张，应用随时可能被 OOM 杀掉
   - Swap used 持续增长 → 内存不足在频繁换页（性能灾难），用 top 按 RES 找占用大户
   - Swap total 为 0 → 没配交换分区（云主机常见），内存吃紧时没有缓冲，直接 OOM
   - buff/cache 越积越多 → 正常缓存行为；怀疑泄漏要看 available 是否持续下降


vmstat 2 5
# 运行/阻塞队列     内存               交换分区读写    io读写     系统中断/切换   CPU 时间分配
 procs -----------memory----------   ---swap--  -----io----   -system--   ------cpu-----
 r  b   swpd   free   buff  cache     si   so    bi    bo     in   cs     us sy id wa st
 1  0    0     6200M  100M  500M      0    0     10    20     100  200    2  1  97  0  0
关键行含义、常见异常值
   - r 持续 ≥ CPU核数 → CPU 饱和（配合 top 找吃CPU的进程）
   - b 持续 > 0 → IO 等待（磁盘慢/NFS 挂死）
   - so 持续 > 0 → 内存不足在换页，性能断崖（找内存大户）
   - wa 持续 > 10~20% → IO 瓶颈
   - cs 异常高 → 线程过多/锁竞争/网络中断风暴
   - 注意：不带参数时 vmstat 输出的是开机以来平均值，参考意义弱；排障必须带"间隔 次数"


# 查看详细的内存信息（包括 swap、缓存）
cat /proc/meminfo
# 查看内存使用率最高的进程（带命令行）
top -o %MEM
# 查看共享内存段
ipcs -m
# 清理系统缓存（谨慎使用，应先 sync）
sync && echo 3 > /proc/sys/vm/drop_caches   # 清理 pagecache、dentries、inodes
```

### 场景 1：CPU 使用率持续 100%

**现象**：监控告警 CPU 使用率接近 100%，业务响应变慢，登录后 `top` 看到某个进程长期占满 CPU。

**可能原因**：

- 应用死循环、复杂计算、正则回溯
- JVM Full GC 频繁
- 定时任务、批处理、备份、压缩突然启动
- 系统调用频繁、软中断高
- 病毒、挖矿、异常子进程

**排查命令**：

```bash
uptime  # 查看运行时间和负载
top  # 实时查看系统资源
ps -eo pid,ppid,%cpu,%mem,stat,cmd --sort=-%cpu | head -20  # 按 CPU 排序查看进程
top -H -p <PID>  # 查看进程内线程
ps -L -p <PID> -o pid,tid,pcpu,stat,cmd  # 查看进程线程
pidstat -u -p <PID> 1 5  # 查看进程资源使用
vmstat 1 5  # 查看系统整体状态
mpstat -P ALL 1  # 查看各 CPU 核心
```

#### 进一步定位：

```bash
strace -f -T -tt -p <PID> -o /tmp/strace.log  # 跟踪系统调用
perf top -p <PID>  # 性能采样分析
jstack <PID> > /tmp/jstack.txt          # Java
printf '%x\n' <TID>                     # 线程 TID 转十六进制
```

**处理命令**：

```bash
renice 10 -p <PID>                      # 降低优先级
kill -TERM <PID>                        # 先优雅终止
systemctl restart <service>             # 重启异常服务
# 如果是软中断/网络问题，查网卡、驱动、中断亲和性
```

**注意**：不要一上来就 `kill -9`，先保留现场；`%sy` 高看系统调用，`%wa` 高看磁盘，`%si` 高看网络中断。

------

### 场景 2：load average 很高但 CPU 空闲

**现象**：`uptime` 显示 15 分钟负载 20 以上，但 `top` 中 CPU 空闲率超过 80%，业务明显变慢。

**可能原因**：

- 大量进程处于 D 状态，卡在磁盘 I/O
- NFS/网络文件系统挂起
- 磁盘故障、RAID 重建
- 内存回收、锁竞争
- 进程 fork 过多，可运行队列堆积

**排查命令**：

```bash
uptime  # 查看运行时间和负载
cat /proc/loadavg  # 查看系统负载
vmstat 1 5  # 查看系统整体状态
ps -eo state,pid,ppid,wchan:32,cmd | awk '$1 == "D"'  # 查找 D 状态进程
iostat -x 1 5  # 查看磁盘 I/O
iotop -o  # 查看进程 I/O
pidstat -d 1  # 查看进程资源使用
mount | grep -E 'nfs|cifs'  # 查看 NFS/CIFS 挂载
nfsstat -c  # 查看 NFS 统计
dmesg -T | tail -50  # 查看内核日志尾部
cat /proc/pressure/io  # 查看 IO 压力
```

**处理命令**：

```bash
# NFS 卡住：恢复网络，必要时强制卸载
umount -f /mnt/nfs  # 强制卸载
umount -l /mnt/nfs  # 懒卸载

# 磁盘故障：备份数据，更换磁盘
smartctl -a /dev/sdb  # 查看磁盘健康
cat /proc/mdstat  # 查看软 RAID 状态

# 单个进程 I/O 太大：限速或降优先级
ionice -c2 -n7 -p <PID>  # 调整 I/O 优先级
renice 10 -p <PID>  # 调整进程优先级
```

**注意**：D 状态进程在 I/O 返回前通常杀不掉，`kill -9` 也可能无效；重点查存储和 NFS。

------

### 场景 3：内存不足与 OOM

**现象**：服务进程偶尔被杀，`systemctl status` 显示 `killed`，系统日志出现 `Out of memory: Killed process`。

**可能原因**：

- 应用内存泄漏
- JVM 堆或容器 limit 设置不合理
- 缓存/连接池无限增长
- 系统内存被多个服务挤占
- swap 不足或 `overcommit` 策略

**排查命令**：

```bash
free -h  # 查看内存使用
cat /proc/meminfo  # 查看内存详情
vmstat 1 5  # 查看系统整体状态
ps -eo pid,ppid,rss,vsz,cmd --sort=-rss | head -20  # 按内存排序查看进程
dmesg -T | grep -iE 'oom|killed process'  # 查 OOM 记录
journalctl -k | grep -i oom  # 查内核 OOM 记录
grep -i oom /var/log/messages  # 查 OOM 记录

cat /proc/<PID>/oom_score  # 查看 OOM 分数
cat /proc/<PID>/oom_score_adj  # 查看 OOM 调整值
systemd-cgtop  # 查看 cgroup 资源
cat /sys/fs/cgroup/system.slice/<service>/memory.max  # 查看 cgroup 内存硬限制
cat /sys/fs/cgroup/system.slice/<service>/memory.current  # 查看 cgroup 当前内存
cat /sys/fs/cgroup/system.slice/<service>/memory.events  # 查看 cgroup 内存事件
```

**处理命令**：

```bash
# 限制服务内存
systemctl set-property <service> MemoryMax=1G MemoryHigh=800M  # 设置 cgroup 资源限制

# 保护关键进程（需要权限）
echo -500 > /proc/<PID>/oom_score_adj  # 调整 OOM 分数

# 调整应用堆、连接池、缓存上限
# 必要时扩容或拆分服务
```

**注意**：增加 swap 只能缓解，不能根治泄漏；`available` 比 `free` 更有参考价值，buff/cache 大部分可回收。

------
  
### 场景 4：软中断高 / 网卡中断不均

**现象**：`top` 中 `%si` 很高，某个 CPU 核被占满，网络延迟增大或丢包。

**可能原因**：

- 网络 PPS 过高、小包攻击
- 网卡只有单队列，未开启 RSS
- 中断都落在 CPU0
- 驱动/网卡 ring buffer 太小

**排查命令**：

```bash
mpstat -P ALL 1  # 查看各 CPU 核和软中断
cat /proc/interrupts | grep -E 'eth|ens'  # 查看网卡中断分布
ethtool -l eth0  # 查看网卡队列
ethtool -S eth0 | grep -iE 'drop|error'  # 查看网卡丢包/错误
cat /proc/softirqs  # 查看软中断统计
```

**处理命令**：

```bash
systemctl status irqbalance  # 查看中断均衡服务
ethtool -G eth0 rx 4096 tx 4096  # 调整 ring buffer
cat /proc/irq/<IRQ>/smp_affinity_list  # 查看中断绑核
echo <CPU> > /proc/irq/<IRQ>/smp_affinity_list  # 绑定中断到指定 CPU
```

**注意**：先确认是业务流量还是攻击；多队列/RSS 需要网卡和驱动支持，改中断亲和性前先记录原值。

-----

## 问答

### Q1：load average 到底是什么？

```text
一句话：load average 是“可运行 + 不可中断睡眠”进程数的 1/5/15 分钟平均值。

展开：

- 不等于 CPU 使用率，Linux 把 D 状态进程也算进去。
- 单核 load 1 表示刚好跑满，4 核 load 4 表示跑满。
- load 高但 CPU 空闲，通常是 I/O、NFS、锁等待。

uptime
cat /proc/loadavg
```

------

### Q2：CPU 的 us/sy/wa/si/st 怎么看？

```text
us  用户态，应用计算
sy  内核态，系统调用/上下文切换
wa  I/O 等待
si  软中断，网络/磁盘中断
st  被虚拟化层偷走的时间

判断：

- us 高：应用计算密集，查代码/GC。
- sy 高：系统调用频繁，查 strace、vmstat cs。
- wa 高：磁盘/NFS 慢，查 iostat。
- si 高：网络软中断高，查网卡/流量。
- st 高：宿主机超售，找云厂商。
```

------

### Q3：CPU、内存、IO 瓶颈怎么快速判断？

```text
uptime
vmstat 1 5
mpstat -P ALL 1
pidstat -u -r -d 1
iostat -x 1
free -h

思路：

- CPU：us/sy 高，id 低。
- 内存：available 低，si/so 持续非零，OOM。
- IO：wa 高，%util 高，await 大。
- 网络：ss -s、sar -n DEV、tcpdump。
```

------

### Q4：strace 和 perf 有什么区别？

```text
一句话：strace 跟踪系统调用，perf 做采样和性能分析。

strace：看进程调用了哪些系统调用、参数、耗时、错误
perf：采样 CPU、调用栈、热点函数，开销相对低

strace -f -T -tt -p <PID> -o /tmp/strace.log
perf top -p <PID>
perf record -F 99 -g -p <PID> -- sleep 30
```

------

### Q5：CPU 100% 怎么定位到线程和代码？

```text
top
top -H -p <PID>
ps -L -p <PID> -o pid,tid,pcpu,stat,cmd
printf '%x\n' <TID>
jstack <PID> > /tmp/jstack.txt    # Java
perf top -p <PID>

思路：进程 → 线程 → 线程栈/系统调用 → 代码或配置。
```

------

### Q6：系统变慢的排查顺序？

```text
1. 现象：慢在哪、什么时候开始、影响范围
2. 变更：发布、配置、流量、依赖
3. 资源：CPU、内存、IO、网络
4. 应用：线程、GC、连接池、慢查询
5. 分层：入口 -> 应用 -> OS -> 存储
6. 处理：先止血，再根因
7. 验证：指标、日志、业务
```


### Q7：虚拟内存是什么？

```text
一句话：每个进程有独立虚拟地址空间，通过页表映射到物理内存。

展开：

- MMU 负责虚拟地址到物理地址的转换。
- 访问的页不在内存时触发缺页异常，从磁盘换入。
- 虚拟内存让进程隔离、内存复用、按需分配成为可能。

追问：VSZ 很大代表内存占用高吗？→ 不一定，VSZ 是虚拟地址空间，RSS 才是常驻物理内存。
```

------

### Q8：RSS、VSZ、PSS 有什么区别？

```text
VSZ  虚拟地址空间大小，包含未分配/未使用的映射
RSS  常驻物理内存，包含共享库
PSS  按共享比例分摊后的物理内存，更接近真实占用

排查：

ps -eo pid,rss,vsz,cmd --sort=-rss | head
smem -rk
pmap -x <PID>
```

------

### Q9：free 里的 buff/cache 和 available 是什么？

```text
一句话：buff/cache 是页缓存和目录项缓存，大部分可回收；available 是系统估计的可用内存。

buff/cache = page cache + dentry/inode cache + buffers
available  = free + 可回收的 cache（比 free 更有参考价值）

注意：drop_caches 只适合测试，生产上不要用它“优化”内存。

sync
echo 3 > /proc/sys/vm/drop_caches
```

------

### Q10：swap 的作用是什么？

```text
一句话：swap 把不常用的内存页换到磁盘，缓解内存压力，但不能替代物理内存。

展开：

- 内存不足时，内核把冷页换出，给热页腾空间。
- vm.swappiness 控制换出倾向，0～100，默认通常 60。
- 频繁 swap 会导致 I/O 升高、延迟变大，说明内存真的不够。

free -h
swapon --show
sysctl vm.swappiness
```

------

### Q11：OOM Killer 是怎么选进程的？

```text
一句话：内核根据 oom_score 选择“最该杀”的进程，oom_score_adj 可以人工调整。

展开：

- oom_score 综合内存占用、运行时间、nice 等因素。
- oom_score_adj 范围 -1000～1000，越低越不容易被杀。
- cgroup memory limit 触发的是 cgroup 内 OOM，不一定是全局 OOM。

dmesg -T | grep -iE 'oom|killed process'
cat /proc/<PID>/oom_score
cat /proc/<PID>/oom_score_adj
```

------

### Q12：内存泄漏怎么判断？

```text
一句话：观察进程 RSS 是否持续增长，且不随业务下降而回落。

展开：

- ps/smem 看 RSS 趋势。
- pmap -x 看内存段。
- Java 用 jmap/heap dump，C/C++ 用 Valgrind/ASan。
- 临时处理：重启、限制内存；根治：修代码。

ps -eo pid,rss,cmd --sort=-rss | head
pmap -x <PID>
```

------

### Q13：page cache 和脏页是什么？

```text
一句话：page cache 缓存文件数据，脏页是已修改但还没写回磁盘的页。

展开：

- 读文件先查 page cache，命中就不读磁盘。
- 写文件先写 page cache，标记为 dirty，由内核回写。
- sync/fsync 可以触发回写；突然断电可能丢脏页。

cat /proc/meminfo | grep -i dirty
sync
```

------

