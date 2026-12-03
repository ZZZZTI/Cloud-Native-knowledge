> paramiko：SSH 远程执行、SFTP 传文件、批量操作。
>
> 重点：密钥登录、超时、批量并发、结果收集。

------

### 一、安装

```bash
pip install paramiko      # Python SSH 库
```

### 二、SSH 执行命令

```python
import paramiko

client = paramiko.SSHClient()
client.set_missing_host_key_policy(paramiko.AutoAddPolicy())  # 临时接受未知主机；生产用 known_hosts

client.connect(
    hostname="10.0.0.11",                       # 目标主机
    port=22,                                    # SSH 端口
    username="ops",                             # 登录用户
    key_filename="/home/ops/.ssh/id_ed25519",   # 私钥路径
    timeout=5,                                  # 连接超时
)

stdin, stdout, stderr = client.exec_command("uptime", timeout=10)  # 执行命令
exit_code = stdout.channel.recv_exit_status()  # 取退出码，必须在 read 前调用
print(stdout.read().decode())                  # 标准输出
print(stderr.read().decode())                  # 标准错误
print(exit_code)                               # 0 成功

client.close()                                 # 关闭连接
```

要点：

```text
优先密钥登录，不要在代码里写密码
timeout 必须设
命令失败要看 exit_code，不只看输出
生产环境用 known_hosts 校验，不要长期 AutoAddPolicy
```

### 三、SFTP 上传下载

```python
import paramiko

transport = paramiko.Transport(("10.0.0.11", 22))  # 底层传输
transport.connect(
    username="ops",
    pkey=paramiko.Ed25519Key.from_private_key_file("/home/ops/.ssh/id_ed25519"),  # 私钥
)

sftp = paramiko.SFTPClient.from_transport(transport)  # 打开 SFTP
sftp.put("/tmp/app.tar.gz", "/data/app.tar.gz")       # 本地上传 → 远程
sftp.get("/var/log/app.log", "/tmp/app.log")          # 远程下载 → 本地
sftp.close()                                          # 关闭 SFTP
transport.close()                                     # 关闭传输
```

### 四、批量执行

```python
from concurrent.futures import ThreadPoolExecutor, as_completed
import paramiko

HOSTS = ["10.0.0.11", "10.0.0.12", "10.0.0.13"]   # 目标主机列表
KEY = "/home/ops/.ssh/id_ed25519"                  # 统一私钥

def run(host: str, cmd: str, timeout: int = 10) -> dict:
    client = paramiko.SSHClient()
    client.set_missing_host_key_policy(paramiko.AutoAddPolicy())  # 临时策略
    try:
        client.connect(host, username="ops", key_filename=KEY, timeout=5)
        _, stdout, stderr = client.exec_command(cmd, timeout=timeout)
        rc = stdout.channel.recv_exit_status()      # 取退出码
        return {
            "host": host,                           # 哪台机器
            "rc": rc,                               # 返回码
            "stdout": stdout.read().decode(errors="ignore"),  # 输出
            "stderr": stderr.read().decode(errors="ignore"),  # 错误
        }
    except Exception as e:
        return {"host": host, "rc": -1, "stdout": "", "stderr": str(e)}
    finally:
        client.close()                              # 无论成败都关闭

with ThreadPoolExecutor(max_workers=5) as pool:     # 并发上限 5
    futures = [pool.submit(run, h, "uptime") for h in HOSTS]
    for f in as_completed(futures):                 # 谁先完成先处理
        r = f.result()
        print(r["host"], r["rc"], r["stdout"].strip())
```

并发数：

```text
5～10 台起步
不要一次开几百个 SSH
失败要收集，不要一个失败就全丢
```

### 五、Fabric（可选）

Fabric 是 paramiko 的高层封装：

```python
from fabric import Connection

with Connection(
    "10.0.0.11",
    user="ops",
    connect_kwargs={"key_filename": KEY},   # 私钥
) as c:
    r = c.run("uptime", hide=True)          # hide=True 不打印命令输出
    print(r.stdout)                         # 手动打印
```

初级知道 paramiko 就够，Fabric 看到能懂即可。

### 六、安全注意

```text
不要在代码里硬编码密码
私钥权限 600
生产禁用 AutoAddPolicy，配 known_hosts
不要用 root 直连，用 ops + sudo
批量命令先 --limit 一台验证
```

------

> 备注：paramiko 的核心是 connect → exec_command → recv_exit_status → read；批量再加线程池和超时。
