> Tempo 采集追踪数据（Traces）：记录一个请求在分布式系统中的完整调用链路，
> 展示每个服务的耗时和依赖关系，适合定位性能瓶颈和跨服务问题。
>
> OpenTelemetry（OTel）：提供 SDK 和 Collector 用于收集 Metrics、Logs、Traces 数据。
>
> 覆盖：核心概念、整条链路架构、Tempo 配置、OTel Collector、TraceQL、Metrics Generator、三者关联。

------

### 核心概念

```text
术语            含义
───────────────────────────────────────────────────────────────────────────
Trace           一次完整请求的调用链，由多个 Span 组成，共享同一个 Trace ID
Span            调用链中的一个操作单元，记录操作名、耗时、父子关系
Trace ID        全局唯一标识，贯穿整个调用链，用于串联所有 Span
Parent Span ID  标识当前 Span 的调用者，用于重建调用树结构
OTLP            OpenTelemetry Protocol，Tempo 的原生接收协议
```

```text
一次请求的树形结构

    trace_id: 4bf92f3577b34da6
    │
    └── span: api-gateway  (总计 120ms)
        ├── span: user-service  (45ms)
        │   └── span: mysql SELECT  (40ms)      ← 这里是大头
        └── span: order-service  (70ms)
            └── span: redis GET  (2ms)
```

```text
⚠️ 为什么需要 Parent Span ID
    只有 trace_id 的话，你知道「这些操作属于同一次请求」，
    但不知道谁调用了谁。有了 parent_span_id 才能重建这棵树，
    才能画出瀑布图（Waterfall），才能说「慢在哪个下游」。
```

```text
⚠️ trace_id 必须跨服务传递，否则链路会断
    · HTTP：放在 traceparent 请求头里（W3C 标准）
    · gRPC：放在 metadata 里
    · 消息队列：放在消息的 headers 里

    没传的话，每个服务都会生成新的 trace_id，
    一次请求被拆成好几条互不相关的链路，等于白做。
```

------

### 整条链路的架构

```text
1. 客户端埋点（Instrumentation）
   应用把 OpenTelemetry SDK 作为标准生成 Span 并传递给下游

2. 管道（OpenTelemetry Collector）
   Collector 接收应用的 OTLP 数据，做批处理、采样、属性修改，转发给 Tempo

3. 后端（Tempo）
   接收 Span，按 Trace ID 分片，存储为 Parquet 块，最终写入对象存储或本地文件系统

4. 可视化（Grafana）
   内置 Tempo 数据源，可以查看 Trace 瀑布图、搜索 Trace、从指标/日志跳转到 Trace
```

```text
数据流

    [应用 + OTel SDK]
            │ OTLP (4317 gRPC / 4318 HTTP)
            ▼
    [OTel Collector]
      批处理 / 采样 / 加属性
            │ OTLP
            ▼
    [Tempo] ── 存储 ──> 对象存储 / 本地
            │
            ▼
    [Grafana] 瀑布图 / 搜索 / 跳转
```

```text
为什么中间要放 Collector，不让应用直接发 Tempo
    · 应用只负责发，不需要知道后端地址（换后端不用改应用）
    · 采样、批处理、脱敏统一在 Collector 做，不用每个应用实现一遍
    · Collector 可以做多路导出（同时发 Tempo 和其他后端）
```

------

### Tempo 配置

```yaml
server:
  http_listen_port: 3200

distributor:
  receivers:
    otlp:
      protocols:
        grpc:
          endpoint: 0.0.0.0:4317
        http:
          endpoint: 0.0.0.0:4318

storage:
  trace:
    backend: local
    local:
      path: /var/tempo/traces
    wal:
      path: /var/tempo/wal
```

```text
三个配置块
    server        Tempo 的查询端口（3200），Grafana 连这个
    distributor   接收端，直接开 OTLP 的 gRPC(4317) 和 HTTP(4318)
    storage       存哪。backend 可以是 local / s3 / gcs / azure

⚠️ 生产不要用 local
    本地磁盘放不下多少 trace，而且没法扩容。
    trace 数据量比指标大得多，生产一般直接写对象存储。
```

```text
WAL（write-ahead log）是干什么的
    Tempo 收到 span 后先写 WAL，再批量 flush 到后端存储。
    进程崩溃时可以从 WAL 恢复，避免丢最近的数据。
```

------

### OTel Collector

```yaml
# OTel Collector 配置（接收数据 → 处理数据 → 导出到后端）
receivers:   # 数据从哪里来
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318

processors:  # 数据怎么处理
  batch:
    send_batch_size: 512
    timeout: 5s
  tail_sampling:          # 尾部采样
    decision_wait: 10s
    policies:
      - name: errors-policy
        type: status_code
        status_code:
          status_codes: [ERROR]     # 所有错误 Trace 都保留
      - name: probabilistic-policy
        type: probabilistic
        probabilistic:
          sampling_percentage: 10   # 其他保留 10%

exporters:   # 数据发到哪里
  otlp/tempo:
    endpoint: tempo:4317
    tls:
      insecure: true

service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [batch, tail_sampling]
      exporters: [otlp/tempo]
```

```text
四个块的职责
    receivers   数据从哪进来（otlp / jaeger / zipkin / prometheus）
    processors  中间处理（batch 批量、tail_sampling 采样、attributes 增删标签）
    exporters   数据往哪去（otlp/tempo / logging / prometheusremotewrite）
    service     把前面三个串成 pipeline
```

```text
⚠️ processors 的顺序有讲究
    batch 要放在最后（在 sampling 之后），
    否则先 batch 再 sampling，采样的决策会作用在已经打包的批次上。
    常见写法：processors: [tail_sampling, batch]
```

### OTLP 协议

```text
OTLP（OpenTelemetry Protocol）是 OTel 的原生传输协议。
应用用 OTLP 把数据发给 Collector，Collector 也用 OTLP 发给后端。
它支持 gRPC（默认端口 4317）和 HTTP（默认端口 4318）两种传输方式。

应用端配置环境变量：
    OTEL_EXPORTER_OTLP_ENDPOINT=http://collector:4317

数据就会自动流向 Collector，再被转发到后端。
```

```text
两种传输怎么选
    gRPC 4317   性能好，是默认推荐
    HTTP 4318   调试方便（可以用 curl 直接发），防火墙友好
```

### TraceQL

```text
基础结构：{ 选择器 } | 管道操作

    { } 里面是筛选条件，| 后面是对结果的操作（聚合、提示）
    和 LogQL 的写法很像。
```

```bash
# 按资源属性筛选
{ resource.service.name = "user-service" }
{ resource.service.name = "api-gateway" }
{ resource.deployment.environment = "prod" }

# 按 Span 属性筛选（status / duration / name / kind）
{ name = "GET /api/users" }
{ status = error }                    # 等值
{ duration > 5s }                     # 持续时间（纳秒/ms/s/m/h）
{ span.db.system = "postgresql" }     # Span 属性

# 整条 Trace 级别
{ trace:duration > 2s }
{ trace:rootService = "api" }

# 逻辑运算符
=  !=  >  >=  <  <=  =~  !~  &&  ||

# 同一个 Span 内
{ resource.service.name = "api" && duration >= 5s }

# 同一条 Trace 的不同 Span（两边都要满足）
{ resource.service.name = "frontend" } && { resource.service.name = "backend" }

# 结构运算符（这是 TraceQL 独有的）
{ span.name = "GET /" } >> { span.db.system = "postgresql" }   # 祖先 >> 后代
{ span.name = "parent" } > { span.name = "child" }             # 父 > 子
{ span.kind = "client" } ~ { span.kind = "server" }            # 兄弟

# 管道聚合（把查询转成指标）
{ span.db.operation = "SELECT" } | count() > 3
{ resource.service.name = "api" } | avg(duration)
{ span.name = "GET /" } | quantile_over_time(duration, .99) by (span.http.target)
{ status = error } | rate() by (resource.service.name)

# 查询提示：返回最近结果
{ resource.service.name = "api" } with (most_recent=true)
```

```text
⚠️ 三个结构运算符是最容易忘也最有用的
    >>   祖先 → 后代（跨层级）
    >    父 → 子（直接父子）
    ~    兄弟（同一个父下的两个子）

    典型用法：「网关的请求里，哪些走到了 mysql 查询」
        { span.name = "GET /api/orders" } >> { span.db.system = "mysql" }
```

```text
Waterfall（瀑布图）长什么样

    telemetrygen (root span, 整个请求)
    ├── OK (子 span)
    ├── OK (子 span)
    └── OK (子 span)

    Grafana 里横向是时间轴，每个 span 一个条，
    一眼能看出「谁占了大部分耗时」。
```

------

### 三者怎么关联

```text
关联           手段                              作用
──────────────────────────────────────────────────────────────────────────────────────────
Metrics→Trace  Exemplars                         指标图上的一个点上，带一条示例 trace_id
Logs→Trace     TraceID 注入日志                  日志里打印 trace_id，从日志跳到链路
统一标签       Service / Env / Version / Region  三类数据用同一套标签，能互相筛选
统一采集       OpenTelemetry                     一套 SDK 同时产出 Metrics / Logs / Traces
```

```text
Exemplars 怎么工作
    Prometheus 存指标时，顺带存几个「代表性的 trace_id」。
    Grafana 上某个延迟尖峰的那一个点，鼠标悬停能看到「示例 trace」，
    点进去就是那次慢请求的完整链路。

    这是从「指标异常」到「具体哪次请求异常」最快的路。

⚠️ 前提：应用要输出 exemplar
    OTel SDK 默认支持，但 Prometheus 那边要开 --enable-feature=exemplar-storage。
```

```text
⚠️ 最常见的断链
    日志里没有 trace_id。出问题时只能靠「时间点 + 关键词」猜，
    分布式系统下几乎不可能精确关联到具体请求。
```

```
方式          代表                    特点                      适合
──────────────────────────────────────────────────────────────────────
Pull          Prometheus              服务暴露 /metrics，采集端来拉   长期运行的服务
Push          Pushgateway / StatsD    客户端主动推                   短生命周期任务
Agent 上报    Zabbix Agent / 云监控    装 agent，主动上报              主机 / 网络设备
Agentless     SNMP / IPMI / WMI       不装 agent，走标准协议          交换机 / 硬件
SDK 埋点      应用内嵌 SDK             应用自己算好指标                业务指标
日志解析      mtail / Fluent Bit      从日志里抽指标                  改不了代码的老系统

为什么 Prometheus 选 Pull
    · 采集端知道「谁该被采」，目标下线立刻能发现（up == 0）
    · 目标不需要知道采集端地址，配置集中在采集端
    · 可以手工 curl /metrics 排查
```

### 排障：一次慢请求怎么查

```text
1. 看 Metrics
   P99 延迟从 200ms 涨到 2s

2. 看 Heatmap
   是不是双峰（一部分请求正常、一部分慢）
   双峰通常意味着「只有某个下游/某些实例慢」

3. 从 Exemplar 或日志跳到具体 Trace
   找到一次慢请求的完整链路

4. 看 Waterfall
   找到耗时最长的 span，看它是哪个服务、哪个操作

5. 判断类型
   · DB 慢      → 看 span.db.statement，去查慢日志
   · 下游慢     → 看那个下游自己的指标
   · 网络慢     → client span 和 server span 的时间差就是网络耗时
   · 自身慢     → 看 CPU/内存，看是否有 GC

6. 回到 Metrics 确认范围
   是个别实例还是全部实例
```

```text
⚠️ client span 和 server span 的时间差
    如果你在 A 服务看到 client span 耗时 100ms，
    在 B 服务看到对应的 server span 只用了 10ms，
    那 90ms 就消耗在网络上（或排队上）。这是定位网络问题的关键手法。
```

------
