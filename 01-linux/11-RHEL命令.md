> RHEL 系（CentOS/Rocky/Alma）与 Debian 系的命令差异：包管理、防火墙、SELinux、网络、服务管理
> 系统救援与故障排除路径，换发行版时按此对照

------

# RHEL

### 软件包管理 (Package Management)

```Shell
操作目的                    RHEL 10                             Ubuntu 
─────────────────────────────────────────────────────────────────────────────────
安装软件                    dnf install <package>               apt install <package>
删除软件                    dnf remove <package>                apt remove <package>
更新所有软件                dnf update                          apt update && apt upgrade
更新特定软件                dnf update <package>      apt install --only-upgrade <package>
搜索软件包                  dnf search <keyword>                apt search <keyword>
查看软件包信息              dnf info <package>                  apt show <package>
列出已安装包                dnf list installed                  apt list --installed
列出可用仓库                dnf repolist                        apt-cache policy
安装本地RPM包               rpm -ivh package.rpm                dpkg -i package.deb
查看RPM包信息               rpm -qi package                     dpkg -s package
列出RPM包文件               rpm -ql package                     dpkg -L package
安装软件组                 dnf groupinstall "Server"       apt install <package> (无组概念)
仓库配置文件                /etc/yum.repos.d/*.repo             /etc/apt/sources.list
清理缓存                    dnf clean all                       apt clean
```

### 防火墙 （Firewall）

```Shell
操作目的                    RHEL 10 (firewalld)                  Ubuntu (ufw)
─────────────────────────────────────────────────────────────────────────────────
查看当前防火墙规则         firewall-cmd --list-all             ufw status verbose
查看所有区域              firewall-cmd --get-zones            (无区域概念)
查看默认区域             firewall-cmd --get-default-zone     (无区域概念)
添加TCP端口(永久)       firewall-cmd --add-port=8080/tcp    ufw allow 8080/tcp 
添加UDP端口(永久)       firewall-cmd --add-port=53/udp      ufw allow 53/udp  
添加服务(永久)          firewall-cmd --add-service=http     ufw allow http      
移除端口(永久)    firewall-cmd --remove-port=8080/tcp  ufw delete allow 8080/tcp-permanent  
重载防火墙                  firewall-cmd --reload               ufw reload
启用防火墙                  systemctl enable firewalld          ufw enable
查看防火墙状态              systemctl status firewalld          ufw status
临时添加端口(立即生效)      firewall-cmd --add-port=80/tcp      ufw allow 80/tcp
                           (不加 --permanent)                   (默立即生效)
防火墙配置文件              /etc/firewalld/zones/*.xml          /etc/ufw/*.rules
运行时规则                  /run/firewalld/*.xml                (不适用)
```

### SELinux vs AppArmor

```Shell
操作目的                    RHEL 10 (SELinux)                   Ubuntu (AppArmor)
─────────────────────────────────────────────────────────────────────────────────
查看当前SELinux模式         getenforce                          aa-status
查看SELinux状态(详细)       sestatus                           (不适用)
临时启用SELinux(强制)       setenforce 1                       (不适用)
临时禁用SELinux(许可)       setenforce 0                       (不适用)
永久配置SELinux模式         /etc/selinux/config                (不适用)
                           SELINUX=enforcing                    
查看文件SELinux上下文       ls -Z <file>                       (不适用)
查看进程SELinux上下文       ps auxZ | grep <process>           (不适用)
恢复文件默认上下文          restorecon -Rv <directory>         (不适用)
修改文件上下文(临时)        chcon -t httpd_sys_content_t       (不适用)
                           <file>                               
修改文件上下文(永久)        semanage fcontext -a -t            (不适用)
                           httpd_sys_content_t "/web(/.*)?"    
添加端口到SELinux策略       semanage port -a -t http_port_t    (不适用)
                           -p tcp 8080                          
查看SELinux端口标签         semanage port -l                   (不适用)
修改SELinux布尔值           setsebool httpd_can_network_connect (不适用)
                           on                                   
查看SELinux布尔值           getsebool -a                       (不适用)
查看SELinux拒绝日志         ausearch -m avc -ts recent         (不适用)
查看SELinux审计日志         grep "denied" /var/log/audit/      (不适用)
                           audit.log                           
生成SELinux允许策略        audit2allow -a -M mypolicy         (不适用)
禁用SELinux(不推荐)         SELINUX=disabled in config         (不适用)
                             (需要重启)   
```

### 网络配置 (Network Configuration)

```Shell
操作目的                    RHEL 10 (NetworkManager)            Ubuntu (Netplan)
─────────────────────────────────────────────────────────────────────────────────
查看网络设备                nmcli device status                 ip link show
查看网络连接                nmcli connection show               ip addr show
创建静态IP连接              nmcli con add type ethernet         netplan配置文件:
                           ifname eth0 con-name static-eth0     /etc/netplan/*.yaml
                           ipv4.addresses 192.168.1.100/24      network:
                           ipv4.gateway 192.168.1.1              version: 2
                           ipv4.dns 8.8.8.8                      ethernets:
                           ipv4.method manual                     eth0:
重新加载网络配置            nmcli con reload                    netplan apply
设置主机名                  hostnamectl set-hostname           hostnamectl set-hostname
                           server10.example.com                server10.example.com
查看主机名                  hostnamectl status                  hostnamectl status
修改DNS配置                 /etc/resolv.conf (或nmcli)          /etc/resolv.conf
                           nameserver 8.8.8.8                  nameserver 8.8.8.8
设置开机自启网络            nmcli con mod static-eth0           (Netplan默认启用)
                           autoconnect yes                     
网络配置文件目录            /etc/NetworkManager/system-         /etc/netplan/*.yaml
                           connections/*.nmconnection          
传统网络脚本(已弃用)        /etc/sysconfig/network-scripts/     /etc/network/interfaces
                           ifcfg-*                             (旧版)
重启网络服务                systemctl restart NetworkManager    netplan apply
```

### 服务管理 （Service Management）

```Shell
操作目的                    RHEL 10                             Ubuntu
─────────────────────────────────────────────────────────────────────────────────
启动服务                    systemctl start httpd               systemctl start apache2
停止服务                    systemctl stop httpd                systemctl stop apache2
重启服务                    systemctl restart httpd             systemctl restart apache2
查看服务状态                systemctl status httpd              systemctl status apache2
设置开机自启                systemctl enable httpd              systemctl enable apache2
禁用开机自启                systemctl disable httpd             systemctl disable apache2
查看所有服务                systemctl list-units --type=service systemctl list-units --type=service
查看服务日志                journalctl -u httpd                 journalctl -u apache2
实时查看日志                journalctl -u httpd -f              journalctl -u apache2 -f
查看启动日志                journalctl -b                       journalctl -b
查看所有日志(时间范围)      journalctl --since "1 hour ago"    journalctl --since "1 hour ago"
设置日志保留时间            /etc/systemd/journald.conf          /etc/systemd/journald.conf
                           MaxRetentionSec=3day                MaxRetentionSec=3day
查看当前运行目标            systemctl get-default               systemctl get-default
切换运行目标                systemctl isolate multi-user.target systemctl isolate multi-user.target
设置默认运行目标            systemctl set-default               systemctl set-default
                           multi-user.target                   multi-user.target
```

### 系统救援与故障排除 （Troubleshooting）

```Shell
操作目的                    RHEL 10                             Ubuntu
─────────────────────────────────────────────────────────────────────────────────
进入救援模式(启动时)       在grub菜单按'e'，在linux行末尾添加:  recovery mode (从GRUB选择)
                           rd.break                            
进入紧急模式               systemctl rescue                    systemctl rescue
重置root密码(救援模式)     1. rd.break                        1. recovery mode -> drop to root
                          2. mount -o remount,rw /sysroot     2. mount -o remount,rw /
                          3. chroot /sysroot                  3. passwd root
                          4. passwd root                      
修复fstab错误              rd.break进入后:                      recovery mode 或
                           mount -o remount,rw /sysroot        fsck /dev/sda1
                           vim /sysroot/etc/fstab             
重新生成initramfs          dracut -f                          update-initramfs -u
更新GRUB配置               grub2-mkconfig -o /boot/grub2/      update-grub
                           grub.cfg                           
查看系统日志(启动时)       journalctl -b -p err               journalctl -b -p err
查看硬件信息               lspci, lsusb, lscpu                lspci, lsusb, lscpu
查看内存信息               free -h                             free -h
查看磁盘I/O                iostat                              iostat
查看CPU负载                top / htop                         top / htop
```

### 其他常用命令差异

```Shell
操作目的                    RHEL 10                             Ubuntu
─────────────────────────────────────────────────────────────────────────────────
查看发行版信息             cat /etc/redhat-release            cat /etc/os-release
查看内核版本               uname -r                            uname -r
查看系统架构               arch                                arch
文本编辑器                  vi (默认) 或 vim                   vi 或 vim
日志文件目录               /var/log/messages                  /var/log/syslog
                           /var/log/secure (认证日志)          /var/log/auth.log
                           /var/log/maillog                   /var/log/mail.log
                           /var/log/cron                      /var/log/cron.log (需配置)
启动脚本位置               /etc/rc.d/rc.local                 /etc/rc.local
时间同步                   chrony (默认)                       chrony 或 systemd-timesyncd
                           /etc/chrony.conf                   /etc/chrony.conf
切换到root                 su -                                su -
执行单条root命令           sudo <command>                      sudo <command>
查看命令路径               which <command>                     which <command>
查找文件                   find / -name <file>                find / -name <file>
搜索文件内容               grep -r "text" /path               grep -r "text" /path
归档压缩                   tar -czf archive.tar.gz /path      tar -czf archive.tar.gz /path
解压                       tar -xzf archive.tar.gz            tar -xzf archive.tar.gz



关键差异点                  RHEL 10 特性                       Ubuntu 不同之处
─────────────────────────────────────────────────────────────────────────────────
默认文件系统                XFS                                 ext4
默认防火墙                  firewalld                           ufw
强制访问控制                SELinux                             AppArmor
软件包格式                  RPM (.rpm)                          DEB (.deb)
包管理器                    DNF                                 APT
网络配置工具                nmcli (NetworkManager)              netplan
服务管理                    systemd (通用)                      systemd (通用)
系统日志                    journald (通用)                     journald (通用)
默认Shell                   bash (通用)                         bash (通用)
容器引擎                   Podman (无守护进程)                 Docker (有守护进程)
默认仓库                   Red Hat CDN / 订阅                 Ubuntu Archive
启动引导器                 GRUB2 (通用)                        GRUB2 (通用)
救援模式                   rd.break (内核参数)                 recovery mode (GRUB菜单)
```

### dnf 进阶（RHEL 特有）

```Shell
# ============ 事务历史与回滚：救火神器 ============
dnf history                        # 列出所有事务（每次 install/remove/update 是一条）
dnf history info 12                # 看第 12 条事务具体装了什么、删了什么
dnf history undo 12                # 撤销第 12 条（对应包回到之前版本）
dnf history rollback 10            # 回滚到第 10 条之后的状态（中间的改动都退掉）
dnf history userinstalled          # 只看用户主动装的（排除依赖）

# ============ 仓库管理 ============
dnf repolist                       # 已启用的源
dnf repolist all                   # 含已禁用的
dnf config-manager --add-repo https://example.com/epel.repo
dnf config-manager --set-enabled epel
dnf config-manager --set-disabled epel
dnf --disablerepo='*' --enablerepo=epel install nginx   # 临时只用某个源
ls /etc/yum.repos.d/               # 仓库配置文件位置

# ============ 版本控制 ============
dnf list available 'nginx*'                 # 可装版本
dnf --showduplicates list nginx             # 含所有可用版本
dnf install nginx-1.24.0-1.el9              # 装指定版本（全名）
dnf downgrade nginx                         # 降级到上一个版本

# ============ 安全更新 ============
dnf updateinfo list security                # 有哪些安全补丁
dnf update --security                       # 只装安全补丁
dnf updateinfo info                         # 补丁详情（含 CVE 号）

# ============ 模块：RHEL 8+ 的 AppStream 机制 ============
dnf module list nginx                       # 有哪些版本流
dnf module list nginx --enabled             # 当前启用哪个
dnf module enable nginx:1.22                # 切到 1.22 版本流
dnf module install nginx:1.22/server        # 装指定 profile
dnf module reset nginx                      # 重置回默认
# ⚠️ 切换版本流前先查依赖方，否则会把一串包一起换掉

# ============ 离线与缓存 ============
dnf download --resolve nginx                # 只下载 rpm 到当前目录（含依赖）
dnf install --downloadonly --downloaddir=/tmp/pkgs nginx
dnf reinstall nginx                         # 重装（配置文件被改坏时用）
dnf makecache                               # 重建元数据缓存
dnf clean all                               # 清缓存（缓存异常时用）

# ============ 组 ============
dnf grouplist
dnf groupinstall "Development Tools"
dnf groupinfo "Development Tools"
```

### rpm 查询与校验

```Shell
rpm -qa                            # 已安装的所有包
rpm -qa | grep nginx               # 找某个包
rpm -qi nginx                      # 包信息（版本、安装时间、来源）
rpm -ql nginx                      # 包内所有文件
rpm -qc nginx                      # 只列配置文件
rpm -qd nginx                      # 只列文档
rpm -qf /usr/sbin/nginx            # 某个文件属于哪个包
rpm -qR nginx                      # 依赖关系
rpm -qpil pkg.rpm                  # 看未安装的 rpm 包（p = 针对包文件）

# ============ 校验：文件有没有被改过 ============
rpm -V nginx                       # 校验某个包的所有文件
# 无输出 = 都正常；有输出看标记位：
#   S 大小变  M 权限变  D 设备号变  T 时间戳变
#   U 属主变  G 属组变  C 配置文件变  . 该项正常
# 例：S.5....T.  /etc/nginx/nginx.conf   → 大小、MD5、时间都变了（被人改过）

rpm -Va                            # 校验全部包（慢，但能发现被替换的系统命令）
# ⚠️ 入侵排查时用它：/bin/ps、/usr/bin/ls 被替换会在这里暴露

# ============ 安装与卸载 ============
rpm -ivh pkg.rpm                   # 安装
rpm -Uvh pkg.rpm                   # 升级（没装过则安装）
rpm -e nginx                       # 卸载
rpm -ivh --nodeps pkg.rpm          # 忽略依赖（慎用，容易搞坏系统）
rpm -ivh --force pkg.rpm           # 强制覆盖

# ============ GPG 签名 ============
rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-redhat-release
rpm -K pkg.rpm                     # 校验包签名
rpm -q --qf '%{NAME} %{SIGPGP:pgpsig}\n' nginx     # 看已安装包的签名
```

### firewalld 进阶

```Shell
# ============ 核心概念：zone ============
# 每张网卡挂一个 zone，zone 里定义「放行什么」，默认 public
firewall-cmd --get-default-zone
firewall-cmd --get-active-zones              # 哪张网卡在哪个 zone
firewall-cmd --zone=internal --add-service=ssh --permanent
firewall-cmd --change-interface=eth1 --zone=internal --permanent

# ============ runtime vs permanent（最容易踩的坑）============
# 不加 --permanent：只改运行时，reload 后丢失
# 加 --permanent：写入配置，但不 reload 不生效
firewall-cmd --add-port=8080/tcp                     # 立即生效，重启丢失
firewall-cmd --add-port=8080/tcp --permanent         # 写入配置，需 reload
firewall-cmd --reload                                # 应用 permanent 配置
firewall-cmd --runtime-to-permanent                  # 把当前运行时规则固化

# ============ 富规则：比服务/端口更细 ============
# 只允许内网访问 3306
firewall-cmd --permanent --add-rich-rule='
  rule family="ipv4" source address="10.0.0.0/8"
  port port="3306" protocol="tcp" accept'

# 拒绝某个 IP 访问 SSH
firewall-cmd --permanent --add-rich-rule='
  rule family="ipv4" source address="1.2.3.4"
  service name="ssh" reject'

# 给 HTTP 加日志并限速（排查攻击时用）
firewall-cmd --permanent --add-rich-rule='
  rule family="ipv4" service name="http"
  log prefix="HTTP-ACCESS " level="info" limit value="10/m" accept'

# 按源 IP 限速（每分钟最多 20 个新连接）
firewall-cmd --permanent --add-rich-rule='
  rule family="ipv4" source address="10.0.0.0/8" service name="ssh"
  limit value="20/m" accept'

firewall-cmd --permanent --list-rich-rules

# ============ 端口转发与 NAT ============
firewall-cmd --permanent --add-forward-port=port=8080:proto=tcp:toport=80:toaddr=10.0.0.5
firewall-cmd --permanent --add-masquerade            # 出网 NAT

# ============ 应急 ============
firewall-cmd --panic-on                              # 断开所有入站（远程会掉线！）
firewall-cmd --panic-off
firewall-cmd --complete-reload                       # 完全重载（会断开已建立连接）

# ============ 看最终落到内核的规则 ============
iptables -L -n -v                 # firewalld 最终会转成 iptables/nft 规则
nft list ruleset                  # RHEL 9+ 底层是 nftables
```

### SELinux 排查流程

```Shell
# ============ 第 1 步：确认模式 ============
getenforce                     # Enforcing / Permissive / Disabled
sestatus -v                    # 详细：策略版本、加载的模块、挂载点

# ============ 第 2 步：复现问题，看 AVC 拒绝日志 ============
# 这是排查 SELinux 的核心，不看日志就是瞎猜
ausearch -m avc -ts recent                  # 最近的拒绝
ausearch -m avc -ts today | tail -30
ausearch -m avc -c httpd                    # 只看某个进程
journalctl -t audit | grep -i denied | tail -20

# ============ 第 3 步：翻译成人话 ============
audit2why -a                   # 翻成「缺布尔值 / 上下文错 / 端口没标记」
audit2allow -a                 # 看建议放行什么（先看，别直接装）

# ============ 第 4 步：三种修法，按优先级 ============
# ① 文件上下文错了（最常见：文件挪到别处，或用 cp 而不是 mv）
ls -Z /var/www/html/index.html          # 看当前上下文
restorecon -Rv /var/www/html            # 恢复成默认上下文
semanage fcontext -a -t httpd_sys_content_t "/web(/.*)?"   # 给新目录定默认标签
restorecon -Rv /web

# ② 端口没标记（改端口后服务起不来）
semanage port -l | grep http            # 看 http 允许哪些端口
semanage port -a -t http_port_t -p tcp 8080
# 已存在时改用 -m：semanage port -m -t http_port_t -p tcp 8080

# ③ 需要放行某项能力（布尔值）
getsebool -a | grep httpd
setsebool -P httpd_can_network_connect on    # -P 永久生效
getsebool httpd_can_network_connect

# ============ 第 5 步：最后手段（自定义策略）============
ausearch -m avc -ts today | audit2allow -M mypolicy_httpd
semodule -i mypolicy_httpd.pp
semodule -l | grep mypolicy                  # 确认已加载

# ============ 验证：先切 permissive 确认是不是 SELinux 的锅 ============
setenforce 0
# 复现问题 → 好了，说明就是 SELinux
setenforce 1                       # ⚠️ 立刻切回来，别放着不管
```

```text
SELinux 排障的四个误区
    1. 一上来就 setenforce 0 —— 等于关掉防护，问题被掩盖，事后审计会发现
    2. 直接 audit2allow -M 装策略 —— 放行了过多权限，比关掉还危险
    3. 用 chcon 改上下文 —— 重启后会被 restorecon 覆盖，应该用 semanage fcontext
    4. 只看 error_log 不看 audit.log —— AVC 拒绝只在审计日志里，
       应用日志只会显示「Permission denied」，看不出是 SELinux 拦的
```

### nmcli 进阶

```Shell
# ============ 基础查看 ============
nmcli general status               # 总览
nmcli device status                # 设备状态
nmcli connection show              # 连接配置
nmcli connection show eth0         # 某个连接的详细配置

# ============ 静态 IP ============
nmcli con mod eth0 ipv4.method manual
nmcli con mod eth0 ipv4.addresses 192.168.1.100/24
nmcli con mod eth0 ipv4.gateway 192.168.1.1
nmcli con mod eth0 ipv4.dns "8.8.8.8 114.114.114.114"
nmcli con mod eth0 ipv4.dns-search example.com
nmcli con up eth0

# ============ 静态路由 ============
nmcli con mod eth0 +ipv4.routes "10.20.0.0/16 192.168.1.1"
nmcli con mod eth0 -ipv4.routes "10.20.0.0/16 192.168.1.1"    # 删除
nmcli con up eth0

# ============ bond（双网卡绑定）============
nmcli con add type bond con-name bond0 ifname bond0 \
      bond.options "mode=active-backup,miimon=100"
nmcli con add type ethernet con-name bond0-p1 ifname eth1 master bond0
nmcli con add type ethernet con-name bond0-p2 ifname eth2 master bond0
nmcli con up bond0
cat /proc/net/bonding/bond0        # 看当前 active slave

# ============ VLAN ============
nmcli con add type vlan con-name vlan100 dev eth0 id 100 \
      ipv4.addresses 192.168.100.10/24 ipv4.method manual
nmcli con up vlan100

# ============ 排障 ============
nmcli device show eth0             # 实际生效的 IP/DNS/路由
nmcli -f IP4 con show eth0         # 只看 IPv4 配置
nmcli connection reload            # 重读配置文件
nmcli networking off/on            # 关/开所有网络（远程操作慎用）
```
