> logging + argparse：让脚本能打日志、能传参、能返回明确退出码。
>
> 这是“能用的脚本”和“一次性脚本”的区别。

------

### 一、logging 基础

```python
import logging

logging.basicConfig(
    level=logging.INFO,                                  # 只输出 INFO 及以上
    format="%(asctime)s %(levelname)s %(message)s",     # 时间/级别/消息
)

logging.info("开始巡检")          # 正常流程
logging.warning("磁盘使用率 85%")  # 可恢复的异常
logging.error("连接失败")          # 操作失败
```

### 二、logger + 文件轮转

```python
import logging
from logging.handlers import RotatingFileHandler

logger = logging.getLogger("ops")       # 按模块命名
logger.setLevel(logging.INFO)           # 日志级别

handler = RotatingFileHandler(
    "/var/log/ops/inspect.log",         # 日志文件
    maxBytes=10 * 1024 * 1024,          # 单文件 10MB
    backupCount=5,                      # 保留 5 个历史文件
    encoding="utf-8",                   # 中文不乱码
)
handler.setFormatter(logging.Formatter(
    "%(asctime)s %(levelname)s %(name)s %(message)s"  # 时间/级别/logger/消息
))
logger.addHandler(handler)              # 绑定 handler

logger.info("巡检开始")                  # 写入文件
```

### 三、记录异常栈

```python
try:
    1 / 0
except Exception:
    logger.exception("计算失败")   # 自动带 traceback，只在 except 里用
```

```text
logger.exception 只在 except 里用
不要只记录 str(e)，会丢栈
```

### 四、日志级别

```text
DEBUG     调试细节，生产一般关
INFO      正常流程
WARNING   可恢复的异常
ERROR     操作失败
CRITICAL  严重故障
```

### 五、argparse

```python
import argparse

parser = argparse.ArgumentParser(description="主机巡检")  # 脚本说明
parser.add_argument("host", help="主机名或 IP")           # 位置参数，必填
parser.add_argument("-p", "--port", type=int, default=22) # 可选参数，默认 22
parser.add_argument("--timeout", type=float, default=3.0) # 浮点参数
parser.add_argument("--json", action="store_true", help="输出 JSON")  # 开关
args = parser.parse_args()                                # 解析命令行

print(args.host, args.port, args.timeout, args.json)      # 使用参数
```

常用参数：

```text
位置参数      parser.add_argument("host")
可选参数      parser.add_argument("-p", "--port", type=int)
开关          action="store_true"
必填          required=True
默认值        default=...
环境变量默认  default=os.getenv("APP_PORT", 8080)
```

### 六、配置优先级

```python
import os

port = int(os.getenv("APP_PORT", args.port or 8080))  # 环境变量优先，其次命令行，再默认
```

```text
命令行 > 环境变量 > 配置文件 > 默认值
密码、AK/SK 只从环境变量/Secret 读
```

### 七、退出码

```python
import sys

def main() -> int:
    if not check():       # 检查不通过
        return 1
    return 0              # 成功

if __name__ == "__main__":
    sys.exit(main())      # 把返回值作为进程退出码
```

约定：

```text
0    成功
1    检查不通过/业务失败
2    参数错误/执行失败
```

### 八、完整骨架

```python
#!/usr/bin/env python3
import argparse
import logging
import sys

logger = logging.getLogger("ops")       # 全局 logger

def run(host: str, timeout: float) -> int:
    logger.info("check %s", host)       # 用参数化日志，别拼字符串
    return 0                            # 0 成功

def main() -> int:
    parser = argparse.ArgumentParser()
    parser.add_argument("host")                         # 必填主机
    parser.add_argument("--timeout", type=float, default=3.0)
    args = parser.parse_args()

    logging.basicConfig(
        level=logging.INFO,
        format="%(asctime)s %(levelname)s %(message)s",
    )

    try:
        return run(args.host, args.timeout)             # 正常执行
    except Exception:
        logger.exception("执行失败")                    # 记录完整栈
        return 2                                        # 执行失败

if __name__ == "__main__":
    sys.exit(main())                                    # 返回退出码
```

------

> 备注：脚本三件套：argparse 收参数、logging 留痕、sys.exit 返回码。
