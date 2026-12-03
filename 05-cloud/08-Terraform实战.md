>
>

-----

### 命令

```shell
# 初始化工作目录，下载 provider、初始化 backend、安装模块
terraform init [选项]
-upgrade        # 升级 provider 和模块到允许的最新版本
-reconfigure    # 忽略已有 backend 配置，重新配置
-migrate-state  # 迁移已有 state 到新的 backend


terraform fmt [-recursive递归]  # 格式化 .tf 文件（统一缩进、对齐）
terraform validate             # 校验语法和配置合法性（不访问远端）


# 预览将要执行的操作（最重要，先看再改）
terraform plan [选项]
-out=tfplan               # 把计划保存到文件，供 apply 使用
-var="key=value"          # 传入变量
-var-file="prod.tfvars"   # 使用变量文件
-target=aws_instance.web  # 只针对指定资源做计划
-destroy                  # 预览销毁操作


# 执行变更（会再次确认）
terraform apply [选项]
-auto-approve             # 跳过确认，直接执行（CI/CD 常用）
tfplan                    # 执行之前保存的计划文件
-target=aws_instance.web  # 只应用指定资源
-refresh-only             # 刷新 state 与真实资源同步


# 销毁所有管理的基础设施（⚠️不然烧钱）
terraform destroy [选项]
-auto-approve             # 跳过确认销毁
-target=aws_instance.web  # 只销毁指定资源


# 查看当前 state 内容
terraform show [选项]
list                      # 列出 state 中所有资源
show <资源地址>            # 查看某个资源详情
mv <源> <目标>             # 重命名/移动资源（重构用）
rm <资源地址>              # 从 state 移除（不删除真实资源）
pull/push                 # 拉取/推送远端 state 到本地


terraform import <资源地址> <资源ID>  # 把已有资源导入 state
terraform output <名称> [-json输出]  # 查看 output


terraform workspace list          # 列出所有工作区
terraform workspace new <名称>     # 创建工作区
terraform workspace select <名称>  # 切换工作区
terraform workspace show          # 显示当前工作区
terraform workspace delete <名称>  # 删除工作区


terraform providers            # 列出当前配置使用的 provider
terraform providers lock       # 生成依赖锁文件 .terraform.lock.hcl
terraform graph                # 输出资源依赖图（DOT 格式）
terraform console              # 交互式控制台，测试表达式/函数
terraform version              # 查看版本
terraform -help                # 查看帮助
TF_LOG=DEBUG terraform apply   # 开启调试日志
```

### 内置函数速查

```hcl
# ---- 1. lookup：从 map 取值，没有就给默认 ----
locals {
  instance_type = lookup(var.env_sizes, var.env, "S5.MEDIUM4")
}


# ---- 2. templatefile：渲染模板（生成 cloud-init / inventory / 配置）----
resource "local_file" "inventory" {
  filename = "${path.module}/inventory.ini"
  content  = templatefile("${path.module}/templates/inventory.tpl", {
    hosts = tencentcloud_instance.web
  })
}


# ---- 3. cidrsubnet：按网段自动划子网（写网络模块必用）----
locals {
  # 从 10.0.0.0/16 切出 4 个 /24
  app_subnets = [for i in range(4) : cidrsubnet("10.0.0.0/16", 8, i)]
  # → 10.0.0.0/24 10.0.1.0/24 10.0.2.0/24 10.0.3.0/24
}
# cidrsubnet(prefix, newbits, netnum)
#   newbits：往右借几位（/16 → /24 是借 8）
#   netnum ：第几个子网


# ---- 4. flatten：多层列表压平 ----
locals {
  all_cidrs = flatten([for s in var.subnets : s.cidrs])
}


# ---- 5. jsonencode：生成 JSON（IAM 策略、容器配置必用）----
resource "tencentcloud_cam_policy" "readonly" {
  name = "readonly-cvm"
  policy_document = jsonencode({
    version = "2.0"
    statement = [{
      effect    = "allow"
      action    = ["cvm:Describe*"]
      resource  = ["*"]
    }]
  })
}


# ---- 6. file / filebase64：读本地文件 ----
locals {
  pub_key  = file("~/.ssh/id_rsa.pub")
  userdata = filebase64("${path.module}/cloud-init.sh")
}


# ---- 7. try / can：容错取值（属性不存在不报错）----
locals {
  public_ip = try(tencentcloud_instance.web[0].public_ip, "")
}


# ---- 8. merge / toset：合并与类型转换 ----
locals {
  tags = merge(var.common_tags, { Name = "web", Env = var.env })
  azs  = toset(["ap-guangzhou-3", "ap-guangzhou-4"])   # for_each 必须 set/map
}
```

```text
按用途速记
    取值容错   lookup / try / can / coalesce
    模板文件   templatefile / file / filebase64
    网络计算   cidrsubnet / cidrhost
    结构变换   flatten / merge / concat / toset / tolist / zipmap
    编码       jsonencode / yamlencode / base64encode
    字符串     format / join / split / replace / lower / upper / trimspace
    判断       contains / length / startswith / endswith
```

### 云厂商认证方式

```hcl
# ❌ 不要把 AK/SK 写进 provider 块
provider "tencentcloud" {
  secret_id  = "AKIDxxxxx"      # 会进仓库，等于泄露
  secret_key = "xxxxx"
  region     = "ap-guangzhou"
}

# ✅ provider 留空，让它从环境变量读
provider "tencentcloud" {
  region = var.region
}
```

```Shell
# 方式一：环境变量（最常用，CI 里注入 secret）
export TENCENTCLOUD_SECRET_ID="AKIDxxxxx"
export TENCENTCLOUD_SECRET_KEY="xxxxx"
terraform plan

# 方式二：CLI 配置文件（本地开发）
tccli configure
# 会写到 ~/.tccli/default.credential，terraform 会自动读

# 方式三：CI 里的角色/临时凭证（推荐）
# 云厂商 CI 通常支持 OIDC 换取临时凭证，无需长期 AK
```

```text
跨云对照（环境变量名）
    腾讯云    TENCENTCLOUD_SECRET_ID / TENCENTCLOUD_SECRET_KEY
    阿里云    ALICLOUD_ACCESS_KEY / ALICLOUD_SECRET_KEY
    AWS       AWS_ACCESS_KEY_ID / AWS_SECRET_ACCESS_KEY
```

### Terraform实战

#### 场景 1：从零建一套 VPC + 子网 + 安全组 + 实例

```hcl
# versions.tf —— 锁版本，团队协作必须
terraform {
  required_version = ">= 1.5"
  required_providers {
    tencentcloud = {
      source  = "tencentcloudstack/tencentcloud"
      version = "~> 1.81"
    }
  }
}

# main.tf
provider "tencentcloud" {
  region = var.region
}

variable "region" {
  type    = string
  default = "ap-guangzhou"
}

# VPC
resource "tencentcloud_vpc" "main" {
  name       = "${var.env}-vpc"
  cidr_block = "10.0.0.0/16"
}

# 两个可用区各一个子网
resource "tencentcloud_subnet" "app" {
  for_each          = toset(["ap-guangzhou-3", "ap-guangzhou-4"])
  name              = "${var.env}-app-${each.key}"
  vpc_id            = tencentcloud_vpc.main.id
  cidr_block        = each.key == "ap-guangzhou-3" ? "10.0.1.0/24" : "10.0.2.0/24"
  availability_zone = each.key
}

# 安全组：只放 22 和 80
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

# 实例：引用上面的子网和安全组（隐式依赖，TF 自动算顺序）
resource "tencentcloud_instance" "web" {
  for_each                  = tencentcloud_subnet.app
  instance_name             = "${var.env}-web-${each.key}"
  availability_zone         = each.key
  image_id                  = "img-xxxxx"
  instance_type             = "S5.MEDIUM4"
  subnet_id                 = each.value.id
  security_groups           = [tencentcloud_security_group.web.id]
  allocate_public_ip        = false
}

output "private_ips" {
  value = { for k, v in tencentcloud_instance.web : k => v.private_ip }
}
```

#### 场景 2：多环境隔离

```Shell
# 方案 A：workspace（同一份配置，不同 state）
terraform workspace new prod
terraform workspace select prod
terraform apply -var-file=env/prod.tfvars

# 方案 B：目录隔离（推荐，环境间完全独立）
environments/
├── dev/
│   ├── main.tf        → module 调用
│   └── backend.tf
└── prod/
    ├── main.tf
    └── backend.tf
```

```hcl
# 两个环境共用同一套模块
module "app" {
  source = "../../modules/app"
  env    = "prod"
  region = "ap-guangzhou"
}
```

```text
workspace vs 目录
    workspace   简单，但 state 容易误删、难以差异化配置
    目录         干净，环境完全隔离，CI 好做权限控制 —— 生产推荐
```

#### 场景 3：远程 state + 锁

```hcl
# backend.tf
terraform {
  backend "cos" {
    bucket = "tfstate-1300000000"
    key    = "prod/terraform.tfstate"
    region = "ap-guangzhou"
  }
}
```

```text
为什么必须远程
    · 本地 state 只有你有，别人 apply 会冲突
    · CI 里跑，机器换了 state 就丢了
    · 没有锁，两个人同时 apply 会互相覆盖

锁的作用
    apply 时加锁，第二个 apply 会等待或报错，防止并发写坏 state
```

```Shell
# 初始化后端（迁移本地 state 到远程）
terraform init -migrate-state

# 手动解卡（apply 中途崩了会留锁）
terraform force-unlock <LOCK_ID>
```

#### 场景 4：模块化

```text
modules/
└── app/
    ├── main.tf       资源定义
    ├── variables.tf  入参（必须有 description 和 type）
    ├── outputs.tf    出参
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

# 调用
module "app_prod" {
  source         = "../../modules/app"
  env            = "prod"
  instance_count = 4
}
```

```Shell
# source 的四种写法
source = "./modules/app"                      # 本地
source = "git::https://git.example.com/tf/mod-app.git?ref=v1.2.0"   # git
source = "terraform-aws-modules/vpc/aws"      # registry
source = "s3::https://s3.../mod.zip"          # 对象存储
```

#### 场景 5：import 现有资源

```Shell
# 手工创建的资源纳入 TF 管理
terraform import tencentcloud_instance.web ins-xxxxx

# 批量（TF 1.5+）
```

```hcl
import {
  to = tencentcloud_instance.web
  id = "ins-xxxxx"
}
```

```text
⚠️ import 只写 state，不生成配置
    正确顺序：先照着现有资源手写 resource 块 → import → terraform plan
    如果 plan 显示有 diff，说明配置写得和实际不一致，继续改到无 diff 为止
    不能「先 import 再让 TF 生成配置」——那会让 TF 以为资源不存在而销毁
```

#### 场景 6：CI 里跑（plan 审批后 apply）

```Shell
# CI 里标准流程
terraform init
terraform validate
terraform fmt -check
terraform plan -out=tfplan        # 存成文件，apply 时用同一个 plan
# 人工审批
terraform apply tfplan

# 注意
# · plan 和 apply 之间资源可能变了 → apply 会报错，需要重新 plan
# · 生产环境必须「plan 存档 → 审批 → apply 同一份 plan」
# · 敏感变量从 CI secret 注入，不要写进 tfvars 提交
```

```text
常用配套工具
    Atlantis      PR 里自动跑 plan，评论 approve 后 apply
    Terraform Cloud / Spacelift   托管 state + 审批流 + 策略检查
    OPA / Sentinel                 强制策略（如禁止开公网、必须打标签）
```

