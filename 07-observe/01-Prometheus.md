> Prometheus 采集指标数据（Metrics）：随时间聚合的数值，如延迟、错误率、CPU 使用率，适合告警和趋势分析。
> 可视化用 Grafana 面板，告警走 Alertmanager 或 webhook 中间件。
>
> 覆盖：核心概念与术语、组件架构、prometheus.yml、指标类型与常用指标、PromQL、Alertmanager。

------

### 核心概念

```text
一句话
    一个「主动去拉」指标数据的时序数据库 + 查询引擎 + 告警规则引擎。

三个关键决定
    1. 拉模型（Pull）       Prometheus 主动去 Target 抓，而不是等应用推
    2. 多维数据模型          指标名 + 一组标签 = 一条时间序列
    3. 自带查询语言          PromQL，聚合、计算、预测都在查询时做

它不管什么
    · 不采集日志（那是 Loki 的事）
    · 不做链路追踪（那是 Tempo 的事）
    · 不做可视化（那是 Grafana 的事）
    · 不做通知分发（那是 Alertmanager 的事）
```

```text
一条指标的完整长相
    node_cpu_seconds_total{mode="idle", cpu="0", instance="10.0.0.1:9100", job="node"} 12345

    node_cpu_seconds_total   指标名
    {mode="idle", cpu="0"}   标签（决定这条序列的唯一性）
    12345                    值
    后面隐式还有一个时间戳
```

```text
术语      含义
────────────────────────────────────────────────────────────────────
拉模型    Prometheus 主动去 Target 抓取指标，而非等应用推送
Target    被监控的对象，比如一台服务器、一个应用
Job       一组同类 Target 的集合，比如所有 Web 服务器
Exporter  一个把系统 / 应用指标暴露成 HTTP 接口的程序
Metrics   指标数据，格式如 node_cpu_seconds_total{mode="idle"} 12345
Scrape    Prometheus 主动去抓取一次数据的行为
Instance  一个具体的抓取目标地址
```

```text
⚠️ Job 和 Instance 的区别（面试常问）
    job      逻辑分组，写在 prometheus.yml 的 job_name 里
    instance  具体地址，通常是 「主机:端口」

    一台机器可以有多个 instance（node_exporter:9100、mysqld_exporter:9104），
    它们属于不同的 job。
```

------

### 接入新 Exporter（三步）

```Shell
# 1. 起容器：写进 docker-compose.yml
docker compose up -d

# 2. 配抓取：在 prometheus.yml 加 job_name，指向 Exporter 地址

# 3. 重启验证
docker compose restart prometheus
# 打开 Prometheus 的 Targets 页面，确认状态是 UP
```

```text
⚠️ Targets 显示 DOWN 的排查顺序
    1. Exporter 容器起来了吗          docker ps
    2. 端口通吗                       curl <ip>:<port>/metrics
    3. prometheus.yml 里的地址对吗    容器网络里不能用 127.0.0.1
    4. 有防火墙或网络策略吗
```

------

### prometheus.yml

```yaml
# 全局配置，作用于所有 job，可被单个 job 覆盖
global:
  scrape_interval: 15s       # 默认抓取间隔
  scrape_timeout: 10s        # 抓取超时时间（应小于 scrape_interval）
  evaluation_interval: 15s   # 告警规则和记录的评估间隔
  external_labels:           # 外部标签，附加到所有时间序列和告警上（常用于联邦/远程写入场景）
    cluster: my-cluster
    replica: A

# 告警规则文件列表
rule_files:
  - /etc/prometheus/rules/*.yml

# Alertmanager 配置
alerting:
  alertmanagers:
    - static_configs:
        - targets:
            - "alertmanager:9093"   # Alertmanager 地址
      # 也可用服务发现动态获取
      # - dns_sd_configs:
      #     - names: ['alertmanager']

# 抓取配置，可配置多个 job
scrape_configs:
  # 示例 1：抓取 Prometheus 自身指标
  - job_name: "prometheus"
    metrics_path: /metrics          # 默认就是 /metrics，可省略
    scheme: http                    # http 或 https
    static_configs:
      - targets: ["localhost:9090"] # Prometheus 自身地址
        labels:
          env: "prod"
          app: "prometheus"

  # 示例 2：抓取 node_exporter（主机监控）
  - job_name: "node"
    static_configs:
      - targets:
          - "node-exporter-1:9100"
          - "node-exporter-2:9100"
        labels:
          env: "prod"
          role: "server"
```

```text
三个容易搞错的地方
    scrape_timeout 必须小于 scrape_interval
    两者相等会导致上一轮还没抓完，下一轮就开始了，样本堆积。

    evaluation_interval 和 scrape_interval 是两个频率
    前者决定「多久检查一次告警规则」，后者决定「多久抓一次数据」。
    规则评估比采集快没有意义。

    external_labels 用于区分不同的 Prometheus 实例
    联邦或远程写入时，多个 Prometheus 的数据会汇总到一起，
    没有这个标签就分不清数据来自哪个集群/副本。
```

------

### 指标

#### 6.1 四种指标类型

```text
类型       特点                          典型用途            例子
──────────────────────────────────────────────────────────────────────────────────────────
Counter    只增不减的计数器（重置除外）  累计值              node_cpu_seconds_total
Gauge      可增可减的瞬时值              当前状态/水位       node_load1
Histogram  分桶统计，服务端算分位数      延迟分布            http_request_duration_seconds
Summary    客户端预计算分位数            延迟（分位数固定）  rpc_duration_seconds
```

```text
⚠️ Histogram 和 Summary 的区别（面试常问）
    Histogram   应用暴露多个 bucket（le 标签），Prometheus 查询时用
                histogram_quantile() 算分位数。分位数可以事后任意组合聚合。
    Summary     应用自己算好 P50/P90/P99 暴露出来。分位数在应用启动时就固定了，
                多个实例的 P99 不能聚合（不能平均）。

    结论：要跨实例聚合就用 Histogram，省钱省事就用 Summary。
```

#### 6.2 常用指标清单

```Shell
# ============ 主机类 (node_exporter) ============
node_cpu_seconds_total                                  # CPU 各模式累计时间（Counter，单位秒）
node_memory_MemTotal_bytes                              # 物理内存总量（Gauge，单位字节）
node_memory_MemAvailable_bytes                          # 可用内存（Gauge，单位字节）
node_filesystem_avail_bytes                             # 文件系统可用空间（Gauge，单位字节）
node_filesystem_size_bytes                              # 文件系统总空间（Gauge，单位字节）
node_disk_read_bytes_total                              # 磁盘读取字节数（Counter，单位字节）
node_disk_written_bytes_total                           # 磁盘写入字节数（Counter，单位字节）
node_network_receive_bytes_total                        # 网卡接收字节数（Counter，单位字节）
node_network_transmit_bytes_total                       # 网卡发送字节数（Counter，单位字节）
node_load1/5/15                                         # 1/5/15 分钟平均负载（Gauge）
# ============ 容器类 (cAdvisor / kubelet) ============
container_cpu_usage_seconds_total                       # 容器 CPU 累计使用时间（Counter，单位秒）
container_memory_usage_bytes                            # 容器内存使用量（Gauge，单位字节）
container_memory_working_set_bytes                      # 容器内存工作集（Gauge，单位字节）
container_fs_usage_bytes                                # 容器文件系统使用量（Gauge，单位字节）
container_network_receive_bytes_total                   # 容器网络接收字节数（Counter，单位字节）
container_network_transmit_bytes_total                  # 容器网络发送字节数（Counter，单位字节）
# ============ Kubernetes 类 (kube-state-metrics) ============
kube_pod_status_phase                                   # Pod 所处阶段（Gauge，1/0，标签 phase）
kube_pod_status_ready                                   # Pod 是否 Ready（Gauge，1/0）
kube_pod_container_status_restarts_total                # 容器重启次数（Counter）
kube_pod_container_resource_requests                    # 容器资源 requests（Gauge，标签 resource/unit）
kube_pod_container_resource_limits                      # 容器资源 limits（Gauge，标签 resource/unit）
kube_deployment_status_replicas                         # Deployment 期望副本数（Gauge）
kube_deployment_status_replicas_available               # Deployment 可用副本数（Gauge）
kube_node_status_condition                              # 节点状态条件（Gauge，1/0，标签 condition/status）
kube_node_status_allocatable                            # 节点可分配资源（Gauge，标签 resource/unit）
kube_node_status_capacity                               # 节点总容量资源（Gauge，标签 resource/unit）
# ============ HTTP / 应用类 ============
http_requests_total                                     # HTTP 请求总数（Counter，标签 method/status/path）
http_request_duration_seconds_bucket                    # 请求耗时直方图分桶（Histogram，标签 le）
http_request_duration_seconds_sum                       # 请求耗时总和（Histogram，单位秒）
http_request_duration_seconds_count                     # 请求总数（Histogram，单位次）
http_requests_in_flight                                 # 当前处理中请求数（Gauge）
process_cpu_seconds_total                               # 进程 CPU 累计时间（Counter，单位秒）
process_resident_memory_bytes                           # 进程常驻内存（Gauge，单位字节）
go_goroutines                                           # Go 协程数（Gauge）
go_memstats_alloc_bytes                                 # Go 已分配内存（Gauge，单位字节）
# ============ MySQL 类 (mysqld_exporter) ============
mysql_global_status_threads_connected                   # 当前连接数（Gauge）
mysql_global_status_threads_running                     # 当前运行线程数（Gauge）
mysql_global_status_slow_queries                        # 慢查询总数（Counter）
mysql_global_variables_max_connections                  # 最大连接数（Gauge）
mysql_global_status_uptime                              # MySQL 运行时长（Gauge，单位秒）
# ============ Redis 类 (redis_exporter) ============
redis_up                                               # Redis 是否存活（Gauge，1/0）
redis_connected_clients                                # 当前客户端连接数（Gauge）
redis_memory_used_bytes                                # 已用内存（Gauge，单位字节）
redis_memory_max_bytes                                 # 最大内存限制（Gauge，单位字节）
redis_keyspace_hits_total                              # 命中次数（Counter）
redis_keyspace_misses_total                            # 未命中次数（Counter）
# ============ Nginx 类 (nginx-prometheus-exporter) ============
nginx_connections_active                               # 活跃连接数（Gauge）
nginx_http_requests_total                              # HTTP 请求总数（Counter）
nginx_up                                               # Nginx 是否存活（Gauge，1/0）
# ============ Prometheus 自身 ============
up                                                     # 采集目标是否存活（Gauge，1/0）
scrape_duration_seconds                                # 单次采集耗时（Gauge，单位秒）
scrape_samples_scraped                                 # 单次采集样本数（Gauge）
prometheus_tsdb_head_series                            # 当前 head 中 series 数（Gauge）
prometheus_target_scrape_pool_targets                  # 采集目标数（Gauge）
```

```text
⚠️ 命名后缀的含义（看到就能判断类型）
    _total        大多数是 Counter（累计）
    _bytes        多数是 Gauge（当前值），但 xxx_bytes_total 是 Counter
    _seconds      可能是 Counter（累计时间）也可能是 Gauge（本次耗时）
    _bucket       Histogram 的分桶
    _sum / _count Histogram 的配套指标

    判断依据：看指标注释里的类型说明，不要只看后缀。
```

------

### PromQL

#### 7.1 过滤

```bash
# 按标签过滤
node_cpu_seconds_total{mode="idle", cpu="0"}
node_cpu_seconds_total{mode=~"idle|user|system"}
node_cpu_seconds_total{mode!~"idle|user|system"}

# 按时间过滤：最近 5分钟/1小时/1天
node_load1[5m/1h/1d]

# 1小时前的值
node_load1 offset 1h
```

#### 7.2 计算后输出

```promql
node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes * 100

node_load1 > 5

node_filesystem_avail_bytes < 1073741824
```

#### 7.3 聚合运算

```promql
sum(node_cpu_seconds_total) by (mode)
avg(node_load1) by (instance)
max(node_memory_usage_bytes) without (cpu)

# 其他聚合函数
min / count / stddev / stdvar

topk(5, node_load1)
bottomk(3, node_load1)
```

```text
by 和 without 的区别
    by (mode)       只保留 mode 标签，其他全部丢掉
    without (cpu)   丢掉 cpu，其他全部保留

⚠️ 做聚合时想清楚「还要不要 instance」
    丢了 instance 就看不到是哪台机器异常了。
```

#### 7.4 函数计算

```promql
rate(http_requests_total[5m])              # Counter 每秒增长率
irate(http_requests_total[5m])             # 瞬时速率
increase(http_requests_total[1h])          # 1 小时增量
delta(node_load1[1h])                      # Gauge 变化量
idelta(node_load1[5m])
changes(node_load1[1h])                    # 变化次数
deriv(node_load1[5m])                      # 导数
predict_linear(node_filesystem_avail_bytes[1h], 4*3600)   # 预测 4h 后
time()                                     # 时间
timestamp(node_load1)
hour() / day_of_week() / month()
sort(node_load1)                           # 排序
sort_desc(node_load1)
```

```text
⚠️ rate 只对 Counter 有效
    Gauge（内存、连接数、负载）不能套 rate，要用 delta / avg_over_time / max_over_time。

⚠️ rate 的窗口至少是采集间隔的 4 倍
    scrape_interval=15s 时，rate(x[1m]) 只有 4 个点，勉强够；
    rate(x[30s]) 只有 2 个点，结果会剧烈抖动。
```

#### 7.5 常用查询模板

```promql
# cpu使用率
100 - (avg(rate(node_cpu_seconds_total{mode="idle"}[5m])) by (instance) * 100)

# 内存使用率
100 * (1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)

# 磁盘使用率
100 * (1 - node_filesystem_avail_bytes{mountpoint="/"} / node_filesystem_size_bytes{mountpoint="/"})

# 网络接收速率
rate(node_network_receive_bytes_total{device="eth0"}[5m])

# 容器cpu使用率
sum(rate(container_cpu_usage_seconds_total{name!=""}[5m])) by (name)
```

------

### K8s 上的 Prometheus

#### 8.1 为什么 K8s 上不手写 prometheus.yml

```text
问题
    Pod 是动态的：每次发布、每次扩缩容，IP 都变。
    手写 static_configs 根本跟不上。

K8s 的解法
    用 Prometheus Operator，把「抓谁」变成一个 K8s 资源（CRD）。
    Prometheus 自己 watch 这些资源，Pod 上线自动开始抓，下线自动停止。
```

```text
四个 CRD（面试常问）
    ServiceMonitor    声明「抓哪些 Service 的 /metrics」
    PodMonitor        声明「抓哪些 Pod」（Service 之外的需求）
    PrometheusRule    声明告警规则（相当于 rule_files 的 K8s 版本）
    Prometheus        声明一个 Prometheus 实例（副本数、保留期、存储）
```

#### 8.2 ServiceMonitor 怎么写

```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: shop-api
  namespace: shop
  labels:
    release: kube-prom            # ⚠️ 必须匹配 Prometheus 的 selector
spec:
  selector:
    matchLabels:
      app: shop-api               # 选中带这个标签的 Service
  namespaceSelector:
    matchNames: [shop]
  endpoints:
    - port: http                  # Service 里定义的端口名
      path: /metrics
      interval: 15s
      scrapeTimeout: 10s
```

```text
⚠️ 90% 的「配了 ServiceMonitor 但没数据」都是这个原因
    Prometheus 只 watch 带特定 label 的 ServiceMonitor。
    这个 label 由 kube-prometheus-stack 的 values 里的
    serviceMonitorSelector 决定，默认是 release: kube-prometheus-stack。

    要么给 ServiceMonitor 打上正确的 label，
    要么在 values 里设 serviceMonitorSelectorNilUsesHelmValues: false（推荐）。

    这个坑没有任何报错，只是「静默地不生效」。
```

#### 8.3 PrometheusRule

```yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: shop-rules
  namespace: shop
  labels:
    release: kube-prom
spec:
  groups:
    - name: shop.api
      rules:
        - alert: ShopHighErrorRate
          expr: |
            sum(rate(http_requests_total{code=~"5.."}[5m]))
            / sum(rate(http_requests_total[5m])) > 0.05
          for: 5m
          labels: { severity: critical }
          annotations:
            summary: "shop-api 5xx 占比 {{ $value | humanizePercentage }}"
```

```text
和传统写法的对应关系
    rule_files: rules/*.yml      →  PrometheusRule 资源
    job_name + static_configs    →  ServiceMonitor / PodMonitor
    prometheus.yml               →  Prometheus 资源（由 Operator 生成实际配置）

好处
    规则和配置都是 K8s 对象，可以和业务代码放同一个仓库、走同一个 CI。
```

------
