> requests：调 HTTP API、健康检查、云平台接口。
>
> 重点：超时、状态码、重试、分页、认证、错误处理。

------

### 一、安装与基本请求

```bash
pip install requests      # 安装第三方 HTTP 库
```

```python
import requests

resp = requests.get(
    "https://api.example.com/health",   # 请求地址
    timeout=5,                           # 最多等 5 秒，必须写
)
print(resp.status_code)   # HTTP 状态码，200 表示成功
print(resp.text)          # 响应正文，字符串
```

### 二、四个必配项

```python
resp = requests.get(
    url,                                       # 接口地址
    headers={"Authorization": f"Bearer {token}"},  # 认证头
    params={"page": 1, "size": 20},            # URL 查询参数
    timeout=(3, 10),                           # 连接 3s，读取 10s
)
resp.raise_for_status()       # 4xx/5xx 抛异常，别让错误静默
data = resp.json()             # 解析 JSON；不是 JSON 会抛 ValueError
```

```text
timeout 必须写，否则可能永久挂住
先 raise_for_status，再解析 body
返回不一定是 JSON，解析前先看 Content-Type 或打印原文
```

### 三、GET / POST

```python
# GET：参数拼在 URL 上，适合查询
requests.get(url, params={"env": "prod"}, timeout=5)

# POST JSON：请求体是 JSON，接口最常用
requests.post(
    url,
    json={"name": "web-01"},                       # 自动序列化 + Content-Type
    headers={"Content-Type": "application/json"},  # 可省略，requests 会自动加
    timeout=5,
)

# POST 表单：application/x-www-form-urlencoded
requests.post(url, data={"user": "admin"}, timeout=5)
```

### 四、Session：复用连接

```python
import requests

session = requests.Session()                             # 复用 TCP/TLS
session.headers.update({"Authorization": f"Bearer {token}"})  # 统一认证头

for path in ["/api/a", "/api/b", "/api/c"]:
    resp = session.get(f"https://api.example.com{path}", timeout=5)
    resp.raise_for_status()                              # 失败抛异常
    print(resp.json())                                   # 解析 JSON
```

批量调用必须用 Session，避免每次重新 TCP/TLS 握手。

### 五、重试

```python
from requests.adapters import HTTPAdapter
from urllib3.util.retry import Retry

session = requests.Session()
retry = Retry(
    total=3,                                          # 最多重试 3 次
    backoff_factor=0.5,                               # 退避：0.5s, 1s, 2s
    status_forcelist=[429, 500, 502, 503, 504],       # 这些状态码重试
    allowed_methods=["GET", "HEAD"],                  # 只重试幂等方法
)
session.mount("https://", HTTPAdapter(max_retries=retry))  # 挂到 https
```

```text
只重试幂等请求（GET/HEAD）
POST 重试要确保接口幂等，否则可能重复下单
429 要按 Retry-After 等待
```

### 六、分页

```python
def list_all(session, url):
    page = 1
    while True:
        resp = session.get(
            url,
            params={"page": page, "size": 100},   # 每页 100 条
            timeout=10,
        )
        resp.raise_for_status()                   # 失败抛异常
        body = resp.json()                        # 解析响应
        items = body.get("items", [])             # 取数据列表
        if not items:                             # 没有数据就结束
            break
        yield from items                          # 逐条产出
        if len(items) < 100:                      # 最后一页
            break
        page += 1                                 # 下一页
```

不要假设一页能拿完；云 API 通常有 `NextToken` / `Marker`。

### 七、认证

```python
# Bearer Token：最常见
headers = {"Authorization": f"Bearer {token}"}   # token 从环境变量/Secret 读

# Basic Auth：用户名密码
requests.get(url, auth=("user", "pass"), timeout=5)

# 云厂商签名
# 不要自己实现 SigV4/TC3，用官方 SDK
```

### 八、错误处理

```python
import requests

def get_json(url: str, timeout: float = 5) -> dict:
    try:
        resp = requests.get(url, timeout=timeout)   # 发请求
        resp.raise_for_status()                     # 4xx/5xx 抛 HTTPError
        return resp.json()                          # 解析 JSON
    except requests.Timeout as e:
        raise RuntimeError(f"请求超时: {url}") from e
    except requests.HTTPError as e:
        raise RuntimeError(f"HTTP {resp.status_code}: {resp.text[:200]}") from e
    except ValueError as e:
        raise RuntimeError(f"返回不是 JSON: {resp.text[:200]}") from e
```

### 九、健康检查示例

```python
import sys
import requests

def check(url: str) -> bool:
    try:
        resp = requests.get(url, timeout=3)   # 3 秒超时
        return resp.status_code == 200        # 200 才算健康
    except requests.RequestException:         # 超时/连接失败都算不健康
        return False

if __name__ == "__main__":
    url = sys.argv[1] if len(sys.argv) > 1 else "https://example.com/health"
    sys.exit(0 if check(url) else 1)          # 0 健康，1 不健康
```

------

> 备注：requests 脚本记住五件事：timeout、raise_for_status、Session、重试、分页。
