> kubeadm 生产级部署：规划 → 系统前置 → containerd → 初始化 → 高可用 → CNI → 证书 → 升级 → 验收
> 三 master + keepalived VIP 的完整搭建流程与验证清单

------

## kubeadm集群

### 1.生产级规划

```
项            建议
控制平面数量  3 台（etcd 需多数派，2 台反而不如 1 台）
控制平面规格  4C / 8G 起，etcd 单独 SSD 数据盘
etcd 拓扑     Stacked（与控制面同机，简单）或 External（独立集群，故障域隔离）
Pod CIDR      与宿主机网段、VPC 网段不能重叠，如 10.244.0.0/16
Service CIDR  不与 Pod CIDR 重叠，如 10.96.0.0/12
版本策略      全集群同一 minor；升级一次只跨一个小版本
节点池        系统组件与业务负载分离，用污点 + 亲和
访问入口      VIP（keepalived）或云 SLB，指向 --control-plane-endpoint
```

------

### 2.系统前置配置

所有节点执行。

```bash
# 1. 关闭 swap（kubelet 默认拒绝在 swap 开启时启动）
swapoff -a
sed -ri 's/.*swap.*/#&/' /etc/fstab

# 2. 内核模块
cat > /etc/modules-load.d/k8s.conf <<EOF
overlay
br_netfilter
EOF
modprobe overlay && modprobe br_netfilter

# 3. 内核参数：网桥流量经 iptables + 开启转发
cat > /etc/sysctl.d/99-k8s.conf <<EOF
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
fs.inotify.max_user_watches         = 524288
net.core.somaxconn                  = 32768
EOF
sysctl --system

# 4. 时间同步（证书校验依赖时间）
timedatectl set-timezone Asia/Shanghai
systemctl enable --now chronyd

# 5. 主机名与 hosts（每个节点唯一）
hostnamectl set-hostname k8s-master-01
# /etc/hosts 中写入所有节点与 VIP

# 6. 文件句柄与进程数
printf '* soft nofile 655350\n* hard nofile 655350\n' > /etc/security/limits.d/99-k8s.conf

# 7. 防火墙：受控内网可关闭；否则按最小集放行
#    6443 apiserver | 2379-2380 etcd | 10250 kubelet | 10257/10259 控制面
#    8472/udp 或 4789/udp：CNI（Calico VXLAN / Flannel）
systemctl disable --now firewalld
```

检查：`swapon --show` 应为空；`sysctl net.ipv4.ip_forward` 为 1。

------

### 3.容器运行时（containerd）

```bash
dnf install -y containerd
mkdir -p /etc/containerd
containerd config default > /etc/containerd/config.toml

# ① 必须用 systemd cgroup 驱动，否则与 kubelet 冲突
sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml

# ② sandbox 镜像换成可达的仓库（国内环境）
sed -i 's#sandbox_image = .*#sandbox_image = "registry.aliyuncs.com/google_containers/pause:3.10"#' \
  /etc/containerd/config.toml

systemctl enable --now containerd

# crictl 指向 containerd（排障常用）
cat > /etc/crictl.yaml <<EOF
runtime-endpoint: unix:///run/containerd/containerd.sock
image-endpoint: unix:///run/containerd/containerd.sock
timeout: 10
EOF
```

**关键校验**：`containerd config dump | grep -i systemdcgroup` 必须是 `true`；`crictl ps` 能正常返回。

------

### 4.安装 kubeadm 组件

```bash
cat > /etc/yum.repos.d/kubernetes.repo <<EOF
[kubernetes]
name=Kubernetes
baseurl=https://mirrors.aliyun.com/kubernetes-new/core/stable/v1.31/rpm/
enabled=1
gpgcheck=1
gpgkey=https://mirrors.aliyun.com/kubernetes-new/core/stable/v1.31/rpm/repodata/repomd.xml.key
EOF

# 三件套版本必须锁定，避免节点间版本漂移
dnf install -y kubelet-1.31.0 kubeadm-1.31.0 kubectl-1.31.0 --disableexcludes=kubernetes
systemctl enable --now kubelet     # 此时会不断重启，属正常，等 init 后恢复

kubeadm version
kubelet --version
```

------

### 5.初始化控制平面

生产建议用配置文件而不是一长串 flag，便于版本化和复用。

```bash
kubeadm config print init-defaults > kubeadm-config.yaml
```

```yaml
apiVersion: kubeadm.k8s.io/v1beta4
kind: InitConfiguration
localAPIEndpoint:
  advertiseAddress: 192.168.1.11      # 本机 IP
  bindPort: 6443
nodeRegistration:
  criSocket: unix:///run/containerd/containerd.sock
  kubeletExtraArgs:
    - name: max-pods
      value: "200"
---
apiVersion: kubeadm.k8s.io/v1beta4
kind: ClusterConfiguration
kubernetesVersion: v1.31.0
controlPlaneEndpoint: "k8s-api.example.com:6443"   # VIP 或 DNS，HA 必须有
imageRepository: registry.aliyuncs.com/google_containers
networking:
  podSubnet: 10.244.0.0/16
  serviceSubnet: 10.96.0.0/12
  dnsDomain: cluster.local
apiServer:
  extraArgs:
    - name: audit-policy-file
      value: /etc/kubernetes/audit-policy.yaml
    - name: audit-log-path
      value: /var/log/kubernetes/audit.log
    - name: audit-log-maxage
      value: "30"
    - name: enable-admission-plugins
      value: NodeRestriction
  extraVolumes:                      # 审计文件必须挂进静态 Pod，否则读不到
    - { name: audit-policy, hostPath: /etc/kubernetes/audit-policy.yaml,
        mountPath: /etc/kubernetes/audit-policy.yaml, readOnly: true }
    - { name: audit-log, hostPath: /var/log/kubernetes, mountPath: /var/log/kubernetes }
etcd:
  local:
    dataDir: /var/lib/etcd          # 生产建议指向独立 SSD 盘
```

```bash
# 审计策略文件必须先存在！配置里引用但文件缺失会导致 apiserver 起不来、init 失败
mkdir -p /etc/kubernetes /var/log/kubernetes
cat > /etc/kubernetes/audit-policy.yaml <<EOF
apiVersion: audit.k8s.io/v1
kind: Policy
rules:
  # 顺序有意义：先匹配 Secret，再兜底
  - level: RequestResponse
    resources:
      - group: ""
        resources: ["secrets"]
  - level: Metadata
    omitStages: ["RequestReceived"]
EOF

kubeadm init --config kubeadm-config.yaml --upload-certs --v=5

# kubeconfig
mkdir -p $HOME/.kube
cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
chown $(id -u):$(id -g) $HOME/.kube/config
export KUBECONFIG=$HOME/.kube/config

kubectl get nodes          # 应为 NotReady，等 CNI 装好
kubectl -n kube-system get pod
```

`--upload-certs` 会把控制平面证书加密上传到 `kube-system/kubeadm-certs`，供其他 master 加入时自动下载，**有效期 2 小时**。

------

### 6.高可用控制平面（3 master）

**VIP + LB**：所有节点通过 `k8s-api.example.com:6443` 访问，该域名解析到 VIP。

```bash
# 三台 master 都装
dnf install -y keepalived haproxy
```

```Shell
# /etc/keepalived/keepalived.conf（master-01，BACKUP 节点改 state 与 priority）
vrrp_instance VI_1 {
    state MASTER
    interface eth0
    virtual_router_id 51
    priority 100                 # BACKUP 用 90 / 80
    advert_int 1
    authentication {
        auth_type PASS
        auth_pass k8s123          # 最长 8 位
    }
    virtual_ipaddress {
        192.168.1.100/24
    }
}

# /etc/haproxy/haproxy.cfg
frontend k8s-api
    bind *:6443
    mode tcp
    default_backend k8s-api-servers

backend k8s-api-servers
    mode tcp
    balance roundrobin
    option tcp-check
    server master-01 192.168.1.11:6443 check
    server master-02 192.168.1.12:6443 check
    server master-03 192.168.1.13:6443 check
```

```bash
systemctl enable --now keepalived haproxy
ip a | grep 192.168.1.100          # 确认 VIP 已在 MASTER 上

# 其余两台 master 加入
kubeadm join k8s-api.example.com:6443 \
  --token <token> \
  --discovery-token-ca-cert-hash sha256:<hash> \
  --control-plane \
  --certificate-key <key> \
  --apiserver-advertise-address=192.168.1.12
```

`--certificate-key` 用 `kubeadm init phase upload-certs --upload-certs` 重新生成；token 用 `kubeadm token create --print-join-command`。

**注意**：每台 master 的 `--apiserver-advertise-address` 必须写自己的 IP，不要写 VIP。

------

### 7.工作节点加入

```bash
kubeadm join k8s-api.example.com:6443 \
  --token <token> \
  --discovery-token-ca-cert-hash sha256:<hash>
```

```bash
# 在 master 上核对
kubectl get nodes -o wide
kubectl get csr                       # 有 Pending 需手动 approve
kubectl certificate approve <csr>
```

token 默认 24 小时过期，长期可用 `kubeadm token create --ttl 0`（不建议）。

------

### 8.CNI 与核心插件

```bash
# Calico（生产常用，支持 NetworkPolicy）
kubectl apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.28.2/manifests/calico.yaml
# 若 podSubnet 不是 192.168.0.0/16，需同步修改 CALICO_IPV4POOL_CIDR

# metrics-server（kubectl top / HPA 依赖）
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
# 自签证书环境需加 --kubelet-insecure-tls

# Ingress Controller
helm upgrade --install ingress-nginx ingress-nginx \
  --repo https://kubernetes.github.io/ingress-nginx \
  -n ingress-nginx --create-namespace

kubectl get pod -n kube-system -l k8s-app=calico-node
kubectl get node                   # 应变为 Ready
```

**装完 CNI 前节点都是 NotReady，这是正常现象，不要去改节点状态。**

------

### 9.证书管理

```bash
# 默认：CA 10 年，其余叶子证书 1 年
kubeadm certs check-expiration

# 续期（全部）
kubeadm certs renew all
systemctl restart kubelet
# 续期后必须更新 kubeconfig，否则 kubectl 仍用旧证书
cp /etc/kubernetes/admin.conf $HOME/.kube/config

# 续期单个组件
kubeadm certs renew apiserver
```

证书到期表现：`kubectl` 报 `x509: certificate has expired`，或节点 NotReady。建议把 `certs check-expiration` 接进监控。

------

### 10.升级

```bash
# ① 前置：读 Release Notes、扫描废弃 API、备份 etcd（见「安全.md」）
kubeadm upgrade plan
pluto detect-api-resources

# ② 第一个控制平面节点
kubectl drain <cp-01> --ignore-daemonsets
dnf install -y kubeadm-1.31.1 --disableexcludes=kubernetes
kubeadm upgrade apply v1.31.1
dnf install -y kubelet-1.31.1 kubectl-1.31.1 --disableexcludes=kubernetes
systemctl daemon-reload && systemctl restart kubelet && kubectl uncordon <cp-01>

# ③ 其余控制平面 + ④ 工作节点
#    注意：drain/uncordon 在管理机上执行，但 dnf install 与 kubeadm upgrade node
#    必须跑在**目标节点自己**上，所以要用 ssh 进去执行；否则会把包装到当前机器。
for n in cp-02 cp-03 worker-01; do
  kubectl drain "$n" --ignore-daemonsets --delete-emptydir-data
  ssh "$n" '
    dnf install -y kubeadm-1.31.1 kubelet-1.31.1 --disableexcludes=kubernetes &&
    kubeadm upgrade node &&
    systemctl daemon-reload && systemctl restart kubelet
  ' || { echo "$n 升级失败，停止"; break; }
  kubectl uncordon "$n"
done
```

**版本 skew 规则**：kubelet 可落后 kube-apiserver **2 个小版本**，kubectl 只允许 **±1**。一次只升一个 minor，不要跳版本。

------

### 11.集群验收

```bash
kubectl get nodes -o wide                     # 全部 Ready，无 SchedulingDisabled
kubectl get pod -A | grep -v Running          # 应为空（Job 的 Completed 除外）
kubectl -n kube-system get pod -l k8s-app=kube-dns     # 2 副本 Running
kubectl -n kube-system get pod -l k8s-app=calico-node  # 每节点 1 个 Ready
kubectl run test --image=busybox:1.36 --rm -it --restart=Never -- nslookup kubernetes.default
kubectl top node                              # metrics-server 生效
kubeadm certs check-expiration                # 剩余 > 30 天
# etcd 健康：宿主机一般没有 etcdctl，进 etcd 静态 Pod 里执行
kubectl -n kube-system exec etcd-<节点名> -- etcdctl \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key \
  endpoint health
swapon --show; timedatectl | head -1          # swap 为空、时间同步正常
```

除命令外还要确认这几项**没有命令能直接验证**：默认 StorageClass 能 Bound、etcd 定时备份**且做过恢复演练**、节点/容器/控制面/etcd 四层指标齐全。

## 多集群方案

初级岗位了解概念即可，面试被问到能说清「为什么」和「有哪几类做法」。

```
动机
    故障隔离（一个集群炸了不影响另一个）
    合规（数据不出境）
    多环境（dev/staging/prod 物理隔离）
    规模（单集群 5000 节点 / 15 万 Pod 上限）
    多租户（团队之间强隔离）

方案分层
    切换类    多个 kubeconfig context，kubectl --context 切；最土但最常见
    部署类    cluster-api（用 K8s 管 K8s）、kubeadm 批量脚本
    应用分发  ArgoCD 多集群（一个 ArgoCD 管 N 个集群）、Flux
    联邦       Karmada / KubeFed：把多个集群当一个资源池调度
    流量层    Ingress/LB 做跨集群分流，或服务网格多集群
```

```bash
# 最常见的方式：context 切换
kubectl config get-contexts
kubectl config use-context prod
kubectl --context=prod get nodes
kubectl --context=dev get pods -n app
```

------
