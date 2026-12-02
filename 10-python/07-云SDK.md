> 云 SDK：用 Python 管理云资源，不靠控制台点。
>
> 以 boto3 为例，腾讯云/阿里云 SDK 的套路类似：认证、分页、过滤、等待、异常。

------

### 一、认证

```text
不要硬编码 AK/SK
本地：~/.aws/credentials 或环境变量
CI/云上：实例角色 / 角色临时凭证
```

```bash
export AWS_ACCESS_KEY_ID=...          # 访问密钥 ID
export AWS_SECRET_ACCESS_KEY=...      # 访问密钥 Secret
export AWS_DEFAULT_REGION=ap-guangzhou # 默认地域
```

### 二、boto3 基本结构

```python
import boto3

session = boto3.Session(region_name="ap-guangzhou")  # 指定地域
ec2 = session.client("ec2")                          # EC2 客户端

resp = ec2.describe_instances()                      # 查询实例
for r in resp["Reservations"]:                       # 每个 Reservation
    for i in r["Instances"]:                         # 每个实例
        print(i["InstanceId"], i["State"]["Name"])   # ID + 状态
```

### 三、分页

```python
paginator = ec2.get_paginator("describe_instances")  # 分页器
for page in paginator.paginate():                    # 自动翻页
    for r in page["Reservations"]:
        for i in r["Instances"]:
            print(i["InstanceId"])                   # 打印实例 ID
```

```text
云 API 默认分页，不要假设一次拿完
优先用 SDK 的 paginator，不要手写 NextToken
```

### 四、过滤

```python
resp = ec2.describe_instances(
    Filters=[
        {"Name": "instance-state-name", "Values": ["running"]},  # 只查运行中
        {"Name": "tag:env", "Values": ["prod"]},                 # 只查 prod
    ]
)
```

### 五、等待器

```python
waiter = ec2.get_waiter("instance_running")          # 等待实例 running
waiter.wait(InstanceIds=["i-1234567890abcdef0"])     # 阻塞直到状态满足
```

```text
启动/停止/删除后不要 sleep 固定秒数
用 waiter 等状态，或自己轮询 + 超时
```

### 六、异常

```python
from botocore.exceptions import ClientError

try:
    ec2.stop_instances(InstanceIds=["i-xxx"])        # 停止实例
except ClientError as e:
    code = e.response["Error"]["Code"]               # 错误码
    msg = e.response["Error"]["Message"]             # 错误信息
    print(code, msg)
```

常见错误：

```text
AuthFailure          认证失败
UnauthorizedOperation 没权限
InvalidInstanceID    实例 ID 错
RequestLimitExceeded 限流，需退避重试
```

### 七、腾讯云 / 阿里云

```python
# 腾讯云
from tencentcloud.common import credential
from tencentcloud.cvm.v20170312 import cvm_client, models

cred = credential.Credential(secret_id, secret_key)  # 认证
client = cvm_client.CvmClient(cred, "ap-guangzhou")  # 地域
req = models.DescribeInstancesRequest()              # 请求对象
resp = client.DescribeInstances(req)                 # 发请求
```

```python
# 阿里云
from aliyunsdkcore.client import AcsClient
from aliyunsdkecs.request.v20140526 import DescribeInstancesRequest

client = AcsClient(ak, sk, "cn-hangzhou")            # 认证 + 地域
req = DescribeInstancesRequest()                     # 请求对象
resp = client.do_action_with_exception(req)          # 发请求
```

要点：

```text
认证方式看 SDK 文档
分页参数名不同：NextToken / PageNumber / Marker
限流要退避重试
删除/停止前先打印资源清单，二次确认
```

### 八、安全

```text
AK/SK 只从环境变量/角色/Secret 读
最小权限，不要给 *:*
删除类操作先 dry-run 打印
生产操作加 --yes 确认
```

------

> 备注：云 SDK 学会四件事：认证、分页、过滤、等待；剩下的查官方文档。
