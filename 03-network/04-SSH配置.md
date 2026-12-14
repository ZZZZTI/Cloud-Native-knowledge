> SSH 配置与加固：密钥认证、禁用密码与 root 直登、三种端口转发
> 两个场景（登录很慢、公钥登录失败）+ 加固实战

-----

### SSH基础连接

```Shell
ssh连接
ssh (-p 2222)(-J jumpserver) (-vvv) (-o StrictHostKeyChecking=no) user@hostname  'ls -la /data/'
#    指定端口    使用跳板机    连接详细情况       临时指定一个ssh配置                    执行单条命令后退出

# SSH安全加固（开多终端修改）
修改配置文件：/etc/ssh/sshd_config
PermitRootLogin no                    # 禁止root直接登录
PasswordAuthentication no             # 禁用密码登录（改用密钥）
PubkeyAuthentication yes              # 开启密钥认证
Port 2222                             # 更改默认22端口（防扫描）
MaxAuthTries 3                        # 最大重试次数
ClientAliveInterval 300               # 空闲超时自动断连
AllowUsers user1 user2                # 白名单用户（仅允许特定用户）
DenyUsers/Groups [user/group]         # 黑名单
  
sshd -t                               # 改完检查语法
systemctl restart sshd                # 改完执行

#4.ssh prod-web一次执行多个参数
# ~/.ssh/config
Host prod-web
    HostName 10.0.0.10
    User deploy
    Port 2222
    IdentityFile ~/.ssh/id_ed25519
    ServerAliveInterval 30
```

### 密钥配置

```bash
# 1. 在客户端本地生成密钥对（推荐 ed25519）
#    -t：密钥类型；-C：注释，便于识别密钥用途
#    生成：
#      ~/.ssh/id_ed25519     私钥（绝不可泄露）
#      ~/.ssh/id_ed25519.pub 公钥（可分发到服务器）
ssh-keygen -t ed25519 -C "your_email@example.com"

# 2. 确保客户端私钥权限为 600
#    权限过松时，SSH 客户端可能拒绝使用该私钥
chmod 600 ~/.ssh/id_ed25519

# 3. 将公钥部署到目标服务器对应用户的 authorized_keys
#    该命令会自动创建/追加到远端 ~/.ssh/authorized_keys
ssh-copy-id -i ~/.ssh/id_ed25519.pub user@remote-server

# 4. 登录服务器后，修正 SSH 严格模式要求的关键权限
#    ~/.ssh 必须是 700，authorized_keys 必须是 600
#    用户家目录不能对同组或其他用户开放写权限
ssh user@remote-server '
  chmod 700 ~/.ssh
  chmod 600 ~/.ssh/authorized_keys
  chmod g-w,o-w ~
  ls -ld ~ ~/.ssh ~/.ssh/authorized_keys
'

# 5. 从客户端使用指定私钥测试免密登录
#    成功登录说明密钥配置生效
ssh -i ~/.ssh/id_ed25519 user@remote-server

# 6. 安全提醒：
#    修改 sshd_config 关闭密码认证或禁止 root 登录后，先重载服务，
#    并务必新开一个终端验证密钥登录成功，再关闭当前会话，防止被锁在服务器外。
#    可选验证配置语法：sshd -t
#    重载服务示例：sudo systemctl reload sshd
```

### ssh -vvv输出

```bash
1.$ ssh -vvv user@server
OpenSSH_9.6p1, OpenSSL 3.2.1 30 Jan 2024
debug1: Reading configuration data /etc/ssh/ssh_config
debug1: Reading configuration data /home/user/.ssh/config
debug2: resolving "server" port 22
debug1: Connecting to server [192.168.1.100] port 22.
debug1: Connection established.
debug1: identity file /home/user/.ssh/id_ed25519 type 3
debug1: Authenticating to 192.168.1.100:22 as 'user'
debug1: Server host key: ssh-ed25519 SHA256:xxxxxxxxxxxxxxxxxxxxx
debug1: Host 'server' is known and matches the ED25519 host key.
debug1: Authentications that can continue: publickey,password
debug1: Offering public key: /home/user/.ssh/id_ed25519 ED25519 SHA256:...
debug1: Server accepts key: /home/user/.ssh/id_ed25519 ED25519 SHA256:...
debug1: Authentication succeeded (publickey).
debug1: channel 0: new [client-session]
debug1: Entering interactive session.

2. 字段解释（连接建立顺序）
   Reading configuration data → 依次读全局配置(/etc/ssh/ssh_config)和个人配置(~/.ssh/config)
   resolving/Connecting      → DNS 解析 + TCP 建连
   identity file             → 尝试使用的密钥（type 3 = ED25519）
   Server host key           → 对方主机的公钥指纹
   known and matches         → 与 known_hosts 中的记录一致（首次连接会问 yes/no 并写入）
   Authentications that can continue → 服务器允许的认证方式
   Offering/Server accepts key → 密钥尝试与接受
   Authentication succeeded  → 认证完成；Entering interactive session → 会话建立

3. 关键行含义、常见异常值（按阶段对照故障）
   - "Could not resolve hostname"        → DNS 失败
   - "Connection refused"                → sshd 没跑/端口被 REJECT
   - "Connection timed out"              → 防火墙 DROP（22 端口未放行）或网络不通
   - "Connection reset by peer"          → TCP 连上即被重置：fail2ban 封了你的 IP、hosts.deny、sshd 拒绝策略
   - "kex_exchange_identification: Connection closed by remote host" → banner 交换失败：fail2ban、sshd 没起来、端口上跑的不是 sshd
   - "REMOTE HOST IDENTIFICATION HAS CHANGED" → 主机密钥变了：重装系统(正常)或中间人攻击(危险)，核实后从 ~/.ssh/known_hosts 删旧行再连
   - "Permission denied (publickey)"     → 密钥对不上：公钥没进服务器 ~/.ssh/authorized_keys，或 authorized_keys 权限不对（必须 600）
   - "Too many authentication failures"  → 客户端带的密钥太多，超过服务器 MaxAuthTries（可用 -o IdentitiesOnly=yes 指定单密钥）
   - "no such identity: ...: No such file" → 密钥路径错；密钥文件权限必须 600，~/.ssh 目录 700
```

### SSH 端口转发（隧道）

```Shell

# ---- ① 本地转发 -L：把远端能访问的服务，映射到本地 -------------------------------
# 本机 → SSH服务器 → 固定目标
# 场景：本地机器访问不到内网 10.0.0.5:3306，但跳板机能访问
ssh -L 13306:10.0.0.5:3306 user@jump-host
#     本地 127.0.0.1:13306 → 跳板机 → 10.0.0.5:3306
mysql -h 127.0.0.1 -P 13306 -u root -p
# 常用参数
-N          只转发，不打开 shell
-f          后台运行
-C          压缩（慢链路有用）
-g          允许其他机器连本地的转发端口（默认只监听 127.0.0.1）
# 组合：后台跑一个不占终端的隧道
ssh -fN -L 13306:10.0.0.5:3306 user@jump-host



# ---- ② 远程转发 -R：把本地服务暴露到远端（内网穿透）-------------------------------
# 远端服务器 → 你的本机 → 固定目标
# 场景：本地开发机有服务，想让公网服务器能访问
ssh -R 8080:127.0.0.1:3000 user@public-server
#     public-server:8080 → 隧道 → 本地 127.0.0.1:3000
# 注意：默认只监听远端的 127.0.0.1，要对外开放需在 sshd_config 里设
#       GatewayPorts yes


# ---- ③ 动态转发 -D：建一个 SOCKS5 代理，通过SSH服务器，访问其能到达的所有目标 --------
# 本机 → SSH服务器 → 可变目标
ssh -D 1080 user@jump-host
# 之后浏览器/程序配 socks5://127.0.0.1:1080，所有流量走跳板机
# ---- 保活：隧道容易断，加上这些参数 ----
ssh -o ServerAliveInterval=30 -o ServerAliveCountMax=3 -fN -L ...
```


## 场景 1：SSH 登录很慢

**现象**：`ssh user@host` 输入密码后要等 10～30 秒才进入 Shell，登录后操作正常。

**可能原因**：

- `UseDNS yes` 反向解析慢
- GSSAPI 认证超时
- PAM/SSSD/LDAP 慢
- 家目录在 NFS/autofs 上
- Shell 启动脚本里有耗时命令

**排查命令**：

```bash
ssh -vvv user@host  # 调试 SSH 连接
time ssh user@host true  # 统计 SSH 登录耗时
sshd -T | grep -Ei 'usedns|gssapi|pubkey|password'  # 查看 sshd 生效配置
grep -Ei 'usedns|gssapi' /etc/ssh/sshd_config  # 检查 sshd 配置文件
journalctl -u sshd -n 100 --no-pager  # 查看服务日志
tail -n 100 /var/log/secure  # 查看文件尾部
dig -x <客户端IP>  # 反向 DNS 解析
getent hosts <客户端IP>  # 查询系统解析结果
```

**处理命令**：

```bash
# /etc/ssh/sshd_config
# 关闭 SSH 反向 DNS
UseDNS no
# 关闭 GSSAPI 认证
GSSAPIAuthentication no

sshd -t  # 测试 sshd 配置
systemctl reload sshd  # 平滑重载服务
```

**注意**：如果认证完成后才慢，重点查 PAM、SSSD、家目录挂载和 `.bashrc`。

------

## 场景 2：SSH 公钥登录失败

**现象**：配置了免密登录，但仍然提示输入密码，或直接 `Permission denied (publickey)`。

**可能原因**：

- 私钥/公钥不匹配
- `authorized_keys` 权限或属主不对
- 家目录权限过宽
- SELinux 上下文错误
- sshd 禁止 PubkeyAuthentication
- 登录用户被 AllowUsers/DenyUsers 限制

**排查命令**：

```bash
ssh -vvv user@host  # 调试 SSH 连接
ls -ld ~ ~/.ssh  # 查看目录/文件权限
ls -l ~/.ssh/authorized_keys  # 查看文件权限
namei -l ~/.ssh/authorized_keys  # 检查路径权限
sshd -T | grep -Ei 'pubkey|authorizedkeys|permitrootlogin|allowusers'  # 查看 sshd 生效配置
tail -n 100 /var/log/secure  # 查看文件尾部
ausearch -m avc -ts recent  # 查询审计日志
```

**处理命令**：

```bash
chmod 700 ~/.ssh  # 设置 SSH 目录权限
chmod 600 ~/.ssh/authorized_keys  # 设置公钥权限
chown -R user:user ~/.ssh  # 修改文件属主
restorecon -Rv ~/.ssh  # 恢复 SELinux 上下文

# 测试
ssh -i ~/.ssh/id_ed25519 user@host  # 指定私钥登录
```

**注意**：私钥权限必须是 `600`，家目录不能 group/other 可写；SELinux 下还要看 `~/.ssh` 的上下文。


-----

## 场景 3：密钥认证 + 禁用密码与 root 直登（SSH 加固的第一优先级）

**场景**：新服务器上线，必须把 SSH 从“密码可爆破”状态切换到“仅密钥”状态。

完整的安全顺序（跳过任何一步都可能自锁）：

```bash
# 1. 客户端生成密钥，部署公钥（此时密码登录仍然可用，作为回退路径）
ssh-keygen -t ed25519 -C "ops@laptop"
ssh-copy-id -i ~/.ssh/id_ed25519.pub user@server

# 2. 验证密钥登录确实可用——在改配置之前完成
ssh -i ~/.ssh/id_ed25519 user@server

# 3. 服务端修正权限（权限过宽时 sshd 会静默拒绝密钥登录）
chmod 700 ~/.ssh && chmod 600 ~/.ssh/authorized_keys

# 4. 编辑 /etc/ssh/sshd_config
PasswordAuthentication no
PermitRootLogin no
PubkeyAuthentication yes
MaxAuthTries 3

# 5. 语法校验 → 重载（不要 restart，不要关当前会话）
sshd -t && systemctl reload sshd

# 6. 新开终端验证密钥登录成功，再关闭旧会话
```

**绝不要先关密码再测试密钥，这是将自己锁在服务器外的头号原因。**
