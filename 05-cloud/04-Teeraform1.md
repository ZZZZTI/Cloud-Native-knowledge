> Terraform 是开源的基础设施即代码（IaC）工具，通过声明式配置文件安全、可预测地创建、变更和管理云资源。

---

## 1. 核心概念

```text
Provider    跟谁对话：AWS/腾讯云/阿里云/K8s/本地文件
Resource    要创建和管理什么：VPC、子网、安全组、实例、数据库
Data Source 只读查询已有资源：现有 VPC ID、可用区列表、镜像 ID
State       Terraform 的账本：记录“我管了哪些资源、它们现在什么样”
Plan        先算 diff，再决定 create/update/destroy/replace
```

```text
声明式：只描述最终要什么，Terraform 自己算怎么做。
价值：幂等、可重复、能 plan diff、能纳入 Git 和 CI。
```

---

## 2. 推荐目录结构

```text
project/
├── main.tf               核心资源配置
├── provider.tf           Provider 声明
├── variables.tf          输入变量：必须写 type + description
├── outputs.tf            对外输出
├── versions.tf           required_version + required_providers + backend
├── locals.tf             局部值
├── terraform.tfvars      变量值；敏感值不要写这里
├── terraform.tfstate     状态文件；生产不要放本地
└── .terraform.lock.hcl   Provider 版本锁，必须提交仓库
```

```text
多环境推荐目录隔离：
environments/
├── dev/
│   ├── main.tf
│   └── backend.tf
└── prod/
    ├── main.tf
    └── backend.tf
```

---

## 3. HCL 语法与块类型

```hcl
# 块格式
块类型 "标签1" "标签2" {
  参数名 = 表达式

  嵌套块 {
    参数名 = 表达式
  }
}
```

```text
resource  "资源类型" "本地名" {}   创建和管理资源
data      "数据类型" "本地名" {}   只读查询已有资源
variable  "变量名" {}             模块输入变量
output    "输出名" {}             对外输出
provider  "云厂商" {}             配置连接和认证
module    "子模块" {}             引用可复用模块
terraform {}                      配置 Terraform 自身
locals    {}                      定义内部局部值
lifecycle {}                      嵌套块，控制资源生命周期
```

```hcl
# 引用方式
var.region                         # 变量
local.name_prefix                  # 局部值
aws_instance.web.id                # 资源属性
data.aws_ami.ubuntu.id             # data 属性
module.vpc.vpc_id                  # 模块输出
```

---

## 4. 最小可运行模板

```hcl
# versions.tf
terraform {
  required_version = ">= 1.5.0"

  required_providers {
    tencentcloud = {
      source  = "tencentcloudstack/tencentcloud"
      version = "~> 1.81"
    }
  }

  backend "cos" {
    bucket = "tfstate-1300000000"
    key    = "prod/terraform.tfstate"
    region = "ap-guangzhou"
  }
}
```

```hcl
# provider.tf
provider "tencentcloud" {
  region = var.region
}
```

```hcl
# variables.tf
variable "region" {
  type        = string
  default     = "ap-guangzhou"
  description = "腾讯云区域"
}

variable "env" {
  type        = string
  default     = "dev"
  description = "环境：dev/prod"

  validation {
    condition     = contains(["dev", "prod"], var.env)
    error_message = "env 必须是 dev 或 prod。"
  }
}
```

```hcl
# main.tf
resource "tencentcloud_vpc" "main" {
  name       = "${var.env}-vpc"
  cidr_block = "10.0.0.0/16"
}

resource "tencentcloud_subnet" "app" {
  name       = "${var.env}-app"
  vpc_id     = tencentcloud_vpc.main.id
  cidr_block = "10.0.1.0/24"
  availability_zone = "ap-guangzhou-3"
}

output "vpc_id" {
  value       = tencentcloud_vpc.main.id
  description = "VPC ID"
}
```

```shell
terraform init
terraform validate
terraform plan
terraform apply
```

---

## 5. variable / locals / output

```hcl
# variable：外部入参
variable "instance_type" {
  type        = string
  default     = "S5.MEDIUM4"
  description = "实例规格"
  sensitive   = false
  nullable    = false
}
```

```hcl
# locals：内部复用值，不能从外部覆盖
locals {
  name_prefix = "${var.env}-myapp"

  common_tags = {
    Project     = "myapp"
    Environment = var.env
    ManagedBy   = "terraform"
  }
}
```

```hcl
# output：对外输出
output "instance_id" {
  value       = tencentcloud_instance.web.id
  description = "实例 ID"
  sensitive   = false
}
```

```text
变量优先级：default → terraform.tfvars → *.auto.tfvars
            → -var-file → -var → TF_VAR_ 环境变量
实际常用：-var-file 指定环境文件；CI 用 TF_VAR_ 注入敏感值。
```

```text
variable：外部入参，可覆盖
locals：内部中间值，不可外部改
output：对外暴露，可被其他 module 或 CLI 使用
```

---

## 6. data 与 module

```hcl
# data：只读查询，不创建资源
data "tencentcloud_images" "ubuntu" {
  image_type = ["PUBLIC_IMAGE"]
  os_name    = "ubuntu"
}
```

```hcl
# module：引用可复用子模块
module "vpc" {
  source  = "terraform-tencentcloud-modules/vpc/tencentcloud"
  version = "1.0.0"

  name = "${local.name_prefix}-vpc"
  cidr = "10.0.0.0/16"
  azs  = ["ap-guangzhou-3", "ap-guangzhou-4"]

  private_subnets = ["10.0.1.0/24", "10.0.2.0/24"]
  public_subnets  = ["10.0.101.0/24", "10.0.102.0/24"]
}
```

```text
source 常见写法：
./modules/app                                     本地
git::https://git.example.com/tf/mod-app.git?ref=v1.2.0
terraform-aws-modules/vpc/aws                     Registry
s3::https://.../mod.zip                           对象存储

生产建议：用 git tag 或 Registry 版本锁版本，不要用分支。
```

```hcl
# 模块输出
output "vpc_id" {
  value = module.vpc.vpc_id
}
```

---

## 7. resource 与 meta-arguments

```hcl
resource "tencentcloud_instance" "web" {
  instance_name      = "${var.env}-web"
  availability_zone  = "ap-guangzhou-3"
  image_id           = data.tencentcloud_images.ubuntu.images[0].image_id
  instance_type      = var.instance_type
  subnet_id          = tencentcloud_subnet.app.id
  security_groups    = [tencentcloud_security_group.web.id]
  allocate_public_ip = false

  tags = merge(local.common_tags, { Name = "web" })
}
```

```text
resource 里的五种特殊参数：
count          按索引创建；删中间一个会导致后面重建
for_each       按 key 创建，推荐；与 count 互斥
depends_on     显式依赖，无法通过引用表达时用
provider       指定 provider 别名，多区域/多云
lifecycle      生命周期控制
```

```hcl
# for_each 示例：按可用区创建子网
resource "tencentcloud_subnet" "app" {
  for_each = toset(["ap-guangzhou-3", "ap-guangzhou-4"])

  name              = "${var.env}-app-${each.key}"
  vpc_id            = tencentcloud_vpc.main.id
  availability_zone = each.key
  cidr_block        = each.key == "ap-guangzhou-3" ? "10.0.1.0/24" : "10.0.2.0/24"
}
```

```text
count vs for_each：
count    按数组下标创建，删中间一个会导致后面全部重建
for_each 按 map/set 的 key 创建，增删只影响对应资源
推荐：绝大多数场景用 for_each；数量固定的同构资源可用 count。
```

```hcl
# lifecycle
resource "tencentcloud_instance" "web" {
  # ... 正常参数 ...

  lifecycle {
    create_before_destroy = true        # 先建新再删旧，零中断
    prevent_destroy       = true        # 禁止销毁，保护生产库/存储桶
    ignore_changes        = [tags]      # 忽略外部系统改动
    replace_triggered_by  = [tencentcloud_vpc.main.id]
  }
}
```

```text
lifecycle 取舍：
create_before_destroy  要零中断时用；注意配额和端口冲突
prevent_destroy        生产库/存储桶必加，防手滑 destroy
ignore_changes         字段被外部管理时用
replace_triggered_by   比手动 taint 更优雅，声明式表达“什么变了要重建”
```

```hcl
# 版本约束
terraform {
  required_version = ">= 1.5.0"

  required_providers {
    tencentcloud = {
      source  = "tencentcloudstack/tencentcloud"
      version = "~> 1.81"
    }
  }
}
```

```text
版本约束符号：
= 1.2.3          精确
!= 1.2.3         排除
> >= < <=        比较
~> 1.2           允许 1.x 升级
~> 1.2.3         只允许补丁升级
>= 1.2, < 2.0    区间组合
```

---

## 8. plan 输出怎么看

```text
Terraform will perform the following actions:

  # tencentcloud_instance.web will be created
  + resource "tencentcloud_instance" "web" {
      + instance_name = "web"
      + instance_id   = (known after apply)
    }

  # tencentcloud_instance.old will be destroyed
  - resource "tencentcloud_instance" "old" {
      - instance_id = "ins-old" -> null
    }

  # tencentcloud_security_group.web will be updated in-place
  ~ resource "tencentcloud_security_group" "web" {
      ~ description = "web" -> "web tier"
    }

  # tencentcloud_instance.app must be replaced
-/+ resource "tencentcloud_instance" "app" {
      ~ image_id = "img-old" -> "img-new" # forces replacement
    }

Plan: 1 to add, 0 to change, 1 to destroy.
```

```text
符号                 含义                 危险度
+                    创建                 低
-                    销毁                 高
~                    原地更新             低
-/+                  销毁后重建           ⚠️ 最高，可能丢数据
<=                   读取 data source     无影响
(known after apply)  值在 apply 后才知道  正常
```

```text
看到 -/+ 必须确认：
1. 为什么会重建？plan 会标注 # forces replacement
2. 会不会丢数据？数据库、云盘、EIP 重建可能丢数据
3. 有没有保护？prevent_destroy 兜底，create_before_destroy 减少中断
```

```shell
# 只看某个资源
terraform plan -target=tencentcloud_instance.app

# 保存计划，供 apply 使用
terraform plan -out=tfplan
terraform apply tfplan

# 机器可读，CI 检查删除操作
terraform show -json tfplan | jq '.resource_changes[] | select(.change.actions[] == "delete")'
```

---

## 9. State 与后端

```text
state 是“配置 ↔ 真实资源”的映射表，包含资源 ID、属性、依赖、output。
没有 state 就不知道资源是不是我创建的，也无法算 diff 和销毁。
```

```text
为什么生产不能放本地：
1. 多人协作会冲突
2. CI 机器换了 state 就丢
3. 没有锁，并发 apply 会互相覆盖
4. 无法审计和备份
```

```hcl
# backend 示例：远程 state + 锁
terraform {
  backend "cos" {
    bucket = "tfstate-1300000000"
    key    = "prod/terraform.tfstate"
    region = "ap-guangzhou"
  }
}
```

```text
锁的作用：apply 时加锁，第二个 apply 等待或报错，防止并发写坏 state。
后端支持锁：S3+DynamoDB、COS、Terraform Cloud 等。
中途崩溃留下的锁：terraform force-unlock <LOCK_ID>
```

```shell
terraform init -migrate-state       # 迁移本地 state 到远程
terraform force-unlock <LOCK_ID>    # 手动解卡
```

```text
state 常用操作：
terraform state list                # 列出 state 中资源
terraform state show <资源地址>      # 查看资源详情
terraform state mv <源> <目标>       # 重命名/移动资源
terraform state rm <资源地址>        # 从 state 移除，不删真实资源
```

---

## 10. 常用命令

```shell
# 初始化：下载 provider、初始化 backend、安装模块
terraform init
terraform init -upgrade             # 升级 provider/模块到允许最新版
terraform init -reconfigure         # 忽略已有 backend 配置，重新配置
terraform init -migrate-state       # 迁移已有 state 到新 backend

# 格式化与校验
terraform fmt -recursive            # 格式化 .tf
terraform validate                  # 校验语法和配置合法性，不访问远端

# 预览
terraform plan
terraform plan -out=tfplan
terraform plan -var="key=value"
terraform plan -var-file="prod.tfvars"
terraform plan -target=tencentcloud_instance.web
terraform plan -destroy

# 执行
terraform apply
terraform apply -auto-approve       # CI 常用
terraform apply tfplan              # 执行保存的计划
terraform apply -target=tencentcloud_instance.web
terraform apply -refresh-only       # 只刷新 state 与真实资源同步

# 销毁
terraform destroy
terraform destroy -auto-approve
terraform destroy -target=tencentcloud_instance.web

# 查看
terraform show
terraform show <资源地址>
terraform output
terraform output -json

# 导入已有资源
terraform import tencentcloud_instance.web ins-xxxxx

# workspace
terraform workspace list
terraform workspace new prod
terraform workspace select prod
terraform workspace show
terraform workspace delete prod

# 其他
terraform providers
terraform providers lock
terraform graph
terraform console
terraform version
TF_LOG=DEBUG terraform apply
```

---

## 11. 内置函数速查

```hcl
# lookup：从 map 取值，没有就给默认
locals {
  instance_type = lookup(var.env_sizes, var.env, "S5.MEDIUM4")
}
```

```hcl
# templatefile：渲染模板
resource "local_file" "inventory" {
  filename = "${path.module}/inventory.ini"
  content = templatefile("${path.module}/templates/inventory.tpl", {
    hosts = tencentcloud_instance.web
  })
}
```

```hcl
# cidrsubnet：自动划子网
locals {
  app_subnets = [for i in range(4) : cidrsubnet("10.0.0.0/16", 8, i)]
  # 10.0.0.0/24 10.0.1.0/24 10.0.2.0/24 10.0.3.0/24
}
```

```hcl
# flatten：多层列表压平
locals {
  all_cidrs = flatten([for s in var.subnets : s.cidrs])
}
```

```hcl
# jsonencode：生成 JSON，IAM 策略常用
resource "tencentcloud_cam_policy" "readonly" {
  name = "readonly-cvm"
  policy_document = jsonencode({
    version = "2.0"
    statement = [{
      effect   = "allow"
      action   = ["cvm:Describe*"]
      resource = ["*"]
    }]
  })
}
```

```hcl
# file / filebase64：读本地文件
locals {
  pub_key  = file("~/.ssh/id_rsa.pub")
  userdata = filebase64("${path.module}/cloud-init.sh")
}
```

```hcl
# try / can：容错取值
locals {
  public_ip = try(tencentcloud_instance.web[0].public_ip, "")
}
```

```hcl
# merge / toset：合并与类型转换
locals {
  tags = merge(var.common_tags, { Name = "web", Env = var.env })
  azs  = toset(["ap-guangzhou-3", "ap-guangzhou-4"])
}
```

```text
按用途速记：
取值容错   lookup / try / can / coalesce
模板文件   templatefile / file / filebase64
网络计算   cidrsubnet / cidrhost
结构变换   flatten / merge / concat / toset / tolist / zipmap
编码       jsonencode / yamlencode / base64encode
字符串     format / join / split / replace / lower / upper / trimspace
判断       contains / length / startswith / endswith
```

---

## 12. 云厂商认证方式

```hcl
# ❌ 不要把 AK/SK 写进 provider 块
provider "tencentcloud" {
  secret_id  = "AKIDxxxxx"
  secret_key = "xxxxx"
  region     = "ap-guangzhou"
}
```

```hcl
# ✅ provider 留空，从环境变量读取
provider "tencentcloud" {
  region = var.region
}
```

```shell
# 方式一：环境变量，CI 注入 secret
export TENCENTCLOUD_SECRET_ID="AKIDxxxxx"
export TENCENTCLOUD_SECRET_KEY="xxxxx"
terraform plan

# 方式二：CLI 配置文件，本地开发
tccli configure
# 写入 ~/.tccli/default.credential，Terraform 自动读取

# 方式三：CI 使用角色/临时凭证，推荐
# 云厂商 CI 通常支持 OIDC 换取临时凭证，无需长期 AK
```

```text
跨云环境变量名：
腾讯云  TENCENTCLOUD_SECRET_ID / TENCENTCLOUD_SECRET_KEY
阿里云  ALICLOUD_ACCESS_KEY / ALICLOUD_SECRET_KEY
AWS     AWS_ACCESS_KEY_ID / AWS_SECRET_ACCESS_KEY
```

---

## 13. 实战 1：VPC + 子网 + 安全组 + 实例

```hcl
# versions.tf
terraform {
  required_version = ">= 1.5"
  required_providers {
    tencentcloud = {
      source  = "tencentcloudstack/tencentcloud"
      version = "~> 1.81"
    }
  }
}
```

```hcl
# main.tf
provider "tencentcloud" {
  region = var.region
}

variable "region" {
  type    = string
  default = "ap-guangzhou"
}

variable "env" {
  type    = string
  default = "dev"
}

resource "tencentcloud_vpc" "main" {
  name       = "${var.env}-vpc"
  cidr_block = "10.0.0.0/16"
}

resource "tencentcloud_subnet" "app" {
  for_each          = toset(["ap-guangzhou-3", "ap-guangzhou-4"])
  name              = "${var.env}-app-${each.key}"
  vpc_id            = tencentcloud_vpc.main.id
  availability_zone = each.key
  cidr_block        = each.key == "ap-guangzhou-3" ? "10.0.1.0/24" : "10.0.2.0/24"
}

resource "tencentcloud_security_group" "web" {
  name        = "${var.env}-web-sg"
  description = "web tier"
}

resource "tencentcloud_security_group_rule" "ssh" {
  security_group_id = tencentcloud_security_group.web.id
  type              = "ingress"
  protocol          = "tcp"
  port_range        = "22"
  cidr_ip           = "10.0.0.0/8"
}

resource "tencentcloud_security_group_rule" "http" {
  security_group_id = tencentcloud_security_group.web.id
  type              = "ingress"
  protocol          = "tcp"
  port_range        = "80"
  cidr_ip           = "0.0.0.0/0"
}

resource "tencentcloud_instance" "web" {
  for_each           = tencentcloud_subnet.app
  instance_name      = "${var.env}-web-${each.key}"
  availability_zone  = each.key
  image_id           = "img-xxxxx"
  instance_type      = "S5.MEDIUM4"
  subnet_id          = each.value.id
  security_groups    = [tencentcloud_security_group.web.id]
  allocate_public_ip = false
}

output "private_ips" {
  value = { for k, v in tencentcloud_instance.web : k => v.private_ip }
}
```

```shell
terraform init
terraform fmt -recursive
terraform validate
terraform plan -out=tfplan
terraform apply tfplan
```

---

## 14. 实战 2：多环境、模块、import、CI

```hcl
# 环境目录调用同一模块
module "app" {
  source = "../../modules/app"
  env    = "prod"
  region = "ap-guangzhou"
}
```

```text
modules/app/
├── main.tf
├── variables.tf   # 入参必须有 type + description
├── outputs.tf
└── README.md
```

```hcl
# modules/app/variables.tf
variable "env" {
  type        = string
  description = "环境名：dev/test/prod"
}

variable "instance_count" {
  type        = number
  default     = 2
  description = "实例数量"
}

# modules/app/outputs.tf
output "instance_ids" {
  value = tencentcloud_instance.web[*].id
}
```

```shell
# import 已有资源
terraform import tencentcloud_instance.web ins-xxxxx
```

```hcl
# Terraform 1.5+ 批量 import
import {
  to = tencentcloud_instance.web
  id = "ins-xxxxx"
}
```

```text
import 只写 state，不生成配置。
正确顺序：
1. 照着现有资源手写 resource 块
2. terraform import
3. terraform plan 到无 diff
不能“先 import 再让 TF 生成配置”，否则可能误销毁。
```

```shell
# CI 标准流程
terraform init
terraform validate
terraform fmt -check
terraform plan -out=tfplan
# 人工审批
terraform apply tfplan
```

```text
注意：
plan 和 apply 之间资源可能变化，apply 可能报错，需要重新 plan。
生产必须“plan 存档 → 审批 → apply 同一份 plan”。
敏感变量从 CI secret 注入，不要写进 tfvars 提交。
```

```text
workspace vs 目录隔离：
workspace  一份配置多套 state，简单但环境差异难处理，state 容易误删
目录       每个环境独立配置 + 独立 backend，隔离彻底，权限好控
生产推荐：目录隔离。
```

---

## 15. 关键问答

```text
Q1 声明式和命令式的区别？
A  命令式告诉系统“怎么做”，一步步执行。
   声明式只描述“最终要什么”，工具自己算怎么做。
   Terraform 的价值：幂等、可重复、能算 diff。

Q2 state 是什么？为什么必须有？
A  state 是“配置 ↔ 真实资源”的映射表。
   没有 state 就不知道资源是不是我创建的，也无法算 diff 和销毁。

Q3 为什么生产不能把 state 放本地？
A  多人冲突、CI 换机器丢失、无锁并发覆盖、无法审计备份。
   生产必须远程 state + 锁 + 加密 + 限制访问。

Q4 plan 做了什么？
A  refresh 读真实资源 → diff 比对配置和 state → 生成执行计划。
   plan 不修改真实资源，但 refresh 会读云 API。

Q5 配置漂移是什么？怎么处理？
A  有人在控制台手改资源，与代码不一致。
   发现：plan 出现意外 update，或 terraform plan -refresh-only。
   处理：把改动写回代码，或 apply 覆盖回去。
   根治：禁止控制台改生产资源，用权限限制。

Q6 依赖关系怎么表达？
A  隐式依赖：A 引用 B 的属性，Terraform 自动建依赖图。
   显式依赖：depends_on，只在无法通过引用表达时用。
   执行顺序由依赖图决定，可并行的地方会并行。

Q7 count 和 for_each 推荐哪个？
A  推荐 for_each。count 删中间一个会导致后面全部重建；
   for_each 按 key 增删，只影响对应资源。

Q8 variable、locals、output 区别？
A  variable 外部入参，可覆盖；
   locals 内部中间值，不可外部改；
   output 对外暴露，可被 module 或 CLI 使用。

Q9 module source 怎么选？
A  本地路径、Git、Registry、对象存储。
   生产用 git tag 或 Registry 版本锁版本，不要用分支。

Q10 怎么锁 provider 版本？
A  required_providers 写 version = "~> 1.81"，
   配合 .terraform.lock.hcl 提交仓库，保证团队版本一致。

Q11 敏感值怎么处理？
A  variable 加 sensitive = true；state 里仍是明文，
   所以 state 必须加密 + 限制访问；密钥用 KMS/Vault 管，
   不要把 secret 写进 tfvars 提交仓库。

Q12 Terraform 和 Ansible 分工？
A  Terraform 管资源的存在：VPC、VM、DB、LB，声明式、有 state。
   Ansible 管资源内部配置：装软件、改配置、起服务，过程式、无 state。
   典型流程：TF 创建机器 → output IP → 生成 inventory → Ansible 配置。
```

---

## 16. 常见事故与注意

```text
1. 本地 state 覆盖远程 state
2. 两人同时 apply，没锁，state 损坏
3. 误删 resource 块，apply 把生产资源销毁
4. count 改顺序导致全量重建
5. 控制台手改资源，下次 apply 被覆盖
6. provider 大版本升级，资源 schema 变化
7. 看到 -/+ 不确认就 apply，有状态资源可能丢数据
8. 把 AK/SK 写进 provider 或 tfvars 并提交仓库
```

```text
初级运维必须记住：
先 plan 再 apply；
生产 state 远程 + 锁 + 加密；
生产资源加 prevent_destroy；
敏感值不进仓库；
for_each 优先于 count；
看到 -/+ 必须停下来确认；
import 只写 state，不生成配置；
不要手改控制台生产资源。
```