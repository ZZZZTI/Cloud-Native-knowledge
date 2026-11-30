> 安全基础 → 容器/K8s安全→ 供应链/策略 → 运行时/可观测 → 网络零信任/密钥 → 云平台安全 → DevSecOps → 攻防靶场 → 认证（CKS → 云安全认证 → OSCP）

------

### 概念

```Shell
安全基础包括 TCP/IP、HTTP/TLS、Linux 权限与隔离、密码学/PKI、OAuth2/OIDC/JWT 和 OWASP Top 10，用于理解通信、认证与 Web 风险
容器/K8s 安全围绕 Docker 和 Kubernetes 的 RBAC、NetworkPolicy、PSA、审计及 CKS，配合 Trivy、kube-bench、kube-hunter 做镜像扫描、基线核查和攻击面发现
供应链/策略即代码用 SBOM、Cosign/Sigstore、OPA/Gatekeeper、Kyverno、Checkov、Semgrep 保障镜像、依赖和 IaC 的可信与合规
运行时/可观测通过 Falco、Tetragon、Prometheus/Loki、SIEM 检测异常行为与安全事件
网络零信任与密钥管理借助 Cilium/Calico、Istio/Linkerd mTLS、SPIFFE/SPIRE、Vault 实现服务身份、加密通信和密钥保护
云平台安全覆盖 AWS/Azure/GCP 的 IAM、VPC、KMS、CloudTrail/GuardDuty 及 CSPM/CWPP/CIEM，用于云配置、工作负载和权限风险治理
DevSecOps 把 SAST/DAST/SCA 和 CI/CD 安全门禁、GitOps 安全嵌入研发流程
攻防靶场与认证则用 Kali/Burp、Kubernetes Goat、CloudGoat、MITRE ATT&CK 以及 CKS、云安全认证、OSCP 来验证实战能力。
```

```
层级        负责方                 关键措施
Cloud      云厂商 / 基础设施团队    网络隔离、IAM、物理安全、VPC
Cluster    集群管理员              RBAC、准入控制、NetworkPolicy、etcd 加密
Container  应用开发者 / 安全团队    镜像扫描、最小化镜像、非 root 运行、只读文件系统
Code       开发者                 代码审计、依赖扫描、SAST/DAST
```


1. linux安全进阶
2. k8s安全，CKS，Trivy
3. Wireshark（抓包与协议分析）、tcpdump
4. 边界与 Web 防护：WAF、nginx
5. 主机与内网安全：Wazuh，jumpserver
6. 安全合规，等保2.0



安全与策略（左移的安全保障）

安全需要嵌入到 IaC 和 CI/CD 流程中（DevSecOps）。

策略即代码 (Policy as Code)：OPA/Gatekeeper 或 Kyverno，用于在 K8s 准入阶段实施策略（例如，禁止部署没有资源限制的 Pod）。Checkov 等工具则可用于扫描 IaC 代码中的安全配置错误。
镜像与供应链安全：Trivy，用于扫描容器镜像、文件系统和 IaC 配置中的漏洞。Harbor 作为私有镜像仓库，也内置了漏洞扫描能力。
