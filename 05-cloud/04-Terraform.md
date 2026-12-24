> Terraform 是一个开源的基础设施即代码（IaC）工具，通过声明式配置文件来安全、可预测地创建、变更和管理云基础设施资源。

-----

## 基础

### 配置文件和架构

```bash
project/
├── main.tf               核心资源配置
├── provider.tf           Provider 声明（云厂商）
├── variables.tf          输入变量（所有 variable，必须写 type + description）
├── outputs.tf            执行后的对外输出
├── versions.tf           required_version + required_providers + backend
├── locals.tf             locals
├── terraform.tfvars      变量值（敏感值不要写这里，用 TF_VAR_ 环境变量）
├── terraform.tfstate     状态文件（本地仅开发用，生产必须远程）
└── .terraform.lock.hcl   provider 版本锁，必须提交进仓库

# .gitignore
.terraform/
*.tfstate
*.tfstate.backup
*.tfplan
*.tfvars

┌─────────────────────────────────────────────┐
│              Terraform Core                 │
│  配置解析 / 依赖图 / State 管理 / 执行计划      │
└───────────────┬─────────────────────────────┘
                │
                ▼
┌─────────────────────────────────────────────┐
│              Provider 插件                   │
│        腾讯云 / AWS / 阿里云 / K8s            │
└───────────────┬─────────────────────────────┘
                │
                ▼
              云 API

Provider     跟谁对话（腾讯云/AWS/本地文件/K8s）
Resource     要创建/管理什么（CVM、VPC、DNS 记录）
Data Source  只读查询已有东西（现有 VPC ID、镜像列表）
State        Terraform 记录“我管了哪些资源、它们现在啥样”的账本
Plan         先算 diff，再决定 create/update/destroy/replace

```

### 基础命令

```bash
# 获取云API密钥 -> 配置鉴权
export TENCENTCLOUD_SECRET_ID="你的SecretId"
export TENCENTCLOUD_SECRET_KEY="你的SecretKey"

# 初始化工作目录
terraform init                              # 下载 provider、初始化 backend、安装模块
terraform init -upgrade                     # 升级 provider 和模块到版本约束允许的最新版本
terraform init -migrate-state               # 迁移已有 state 到新的 backend

# 格式化与校验
terraform fmt -recursive                    # 递归格式化当前目录及子目录下的 .tf 文件
terraform validate                          # 校验语法和配置合法性（不访问远端云 API）

# 预览将要执行的操作（最重要，先看再改）
terraform plan                              # 预览将要执行的变更
terraform plan -out=tfplan                  # 把执行计划保存到文件，供 apply 使用
terraform plan -var="key=value"             # 通过命令行传入单个变量
terraform plan -var-file="prod.tfvars"      # 使用指定的变量文件

# 执行变更
terraform apply                             # 执行变更，会再次确认
terraform apply tfplan                      # 执行之前保存的计划文件，不再重新计算计划
terraform apply -auto-approve               # 跳过确认，直接执行（CI/CD 常用）

# 销毁所有管理的基础设施
terraform destroy                           # 预览并销毁所有由 Terraform 管理的资源，会要求确认
terraform destroy -auto-approve             # 跳过确认直接销毁（高风险）

# 查看 output
terraform output                            # 查看当前配置的所有输出
terraform output vpc_id                     # 查看指定名称的输出
terraform output -json                      # 以 JSON 格式输出所有 output，便于脚本解析
terraform output -raw vpc_id                # 输出原始值，不做转义，适合脚本引用

# 查看当前 state 内容
terraform state list                        # 列出 state 中所有资源地址
terraform state show tencentcloud_vpc.main  # 查看某个资源的详细属性

# 把已有资源导入 state
terraform import tencentcloud_instance.web ins-xxxxx  # 把已有资源导入 state（只写 state，不生成配置）

# 版本
terraform version                           # 查看 Terraform 版本及当前配置使用的 provider 版本
```

### plan 的输出

```bash
Terraform will perform the following actions:

  # tencentcloud_instance.web[0] will be created
  + resource "tencentcloud_instance" "web" {
      + instance_name = "web-0"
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


+   创建
-   销毁
~   原地更新
-/+ 销毁后重建（危险度最高，可能丢数据）
<=  读取 data source 
```

## tf文件配置

### 基础格式

```json
# 一个块的格式
块类型 "标签1" "标签2" {
  参数名 = 表达式
  参数名 = {  # 嵌套
    ...
  }
}

# 常见块类型
resource  "资源类型" "本地名称" {}    # 创建和管理基础设施资源
data      "数据类型" "本地名称" {}    # 读取已有资源信息，不创建或管理
variable  "变量名"   {}             # 声明模块输入变量，实现参数化
output    "输出名"   {}             # 声明模块或根配置对外输出的值
provider  "云厂商"   {}             # 配置云厂商连接和认证
module    "子模块"   {}             # 引用可复用的子模块
terraform {}                       # 配置 Terraform 自身
locals    {}                       # 定义模块内部复用的局部值
lifecycle {}                       # 嵌套块，控制资源生命周期

# 引用资源属性
resource.资源类型.本地名称.属性
```

### 块的配置

```json
# 1. terraform 块 —— 配置 Terraform 自身（版本、Provider 来源、backend）
terraform {                                              # 声明 terraform 块，全局唯一
  required_version = ">= 1.5.0"                          # 要求 Terraform 版本不低于 1.5.0

  required_providers {                                   # 声明本配置依赖的 Provider
    aws = {                                              # Provider 本地键名为 aws
      source  = "hashicorp/aws"                          # Provider 来源地址（Registry）
      version = "~> 5.0"                                 # 版本约束：5.x 最新版（5.0-5.9）
    }
  }

  backend "s3" {                                         # 配置远端 state 存储
    bucket         = "my-terraform-state"                # state 存放的 S3 桶
    key            = "prod/terraform.tfstate"            # state 文件在桶内的路径
    region         = "us-west-2"                         # S3 桶所在区域
    dynamodb_table = "terraform-lock"                    # 用 DynamoDB 表实现状态锁
    encrypt        = true                                # 启用服务端加密
  }
}

# 2. provider 块 —— 配置云厂商连接与认证
provider "aws" {                                         # 声明 AWS Provider
  region  = var.region                                   # 区域由变量传入
  profile = "default"                                    # 使用本地 AWS CLI 的 default profile

  default_tags {                                         # 为所有资源自动附加默认标签
    tags = {
      Environment = var.env                              # 标签：环境
      ManagedBy   = "terraform"                          # 标签：管理工具
    }
  }
}

provider "aws" {                                         # 第二个同类型 Provider
  alias  = "east"                                        # 别名 east，用于多区域场景
  region = "us-east-1"                                   # 该别名指向 us-east-1
}

# 3. variable 块 —— 声明输入变量
variable "region" {                                      # 声明变量 region
  type        = string                                   # 类型为字符串
  default     = "us-west-2"                              # 默认值
  description = "AWS 区域"                               # 变量说明
}

variable "env" {                                         # 声明变量 env
  type        = string                                   # 类型为字符串
  default     = "dev"                                    # 默认值
  sensitive   = false                                    # 是否在输出中隐藏
  nullable    = false                                    # 禁止传 null

  validation {                                           # 变量校验块
    condition     = contains(["dev", "prod"], var.env)   # 校验条件：只能是 dev 或 prod
    error_message = "env 必须是 dev 或 prod。"             # 校验失败提示
  }
}

variable "instance_type" {                               # 声明变量 instance_type
  type    = string                                       # 类型为字符串
  default = "t3.micro"                                   # 默认值
}

# 4. locals 块 —— 定义模块内部复用的局部值
locals {                                                 # 声明 locals 块（可多个，会合并）
  common_tags = {                                        # 定义局部值 common_tags
    Project     = "myapp"                                # 标签：项目名
    Environment = var.env                                # 标签：引用变量 env
    ManagedBy   = "terraform"                            # 标签：管理工具
  }

  name_prefix = "${var.env}-myapp"                       # 定义局部值 name_prefix，字符串插值
}

# 5. data 块 —— 读取已有资源信息（只读，不创建）
data "aws_ami" "ubuntu" {                                # 声明数据源 aws_ami，本地名 ubuntu
  most_recent = true                                     # 只取最新的一条结果

  filter {                                               # 过滤条件块
    name   = "name"                                      # 过滤字段：name
    values = ["ubuntu/images/hvm-ssd/*"]                 # 匹配的取值列表
  }

  owners = ["099720109477"]                              # 限制镜像所有者（Canonical）
}

# 6. module 块 —— 引用可复用的子模块
module "vpc" {                                           # 声明模块实例，本地名 vpc
  source  = "terraform-aws-modules/vpc/aws"              # 模块来源（必须是字面字符串）
  version = "5.0.0"                                      # 模块版本约束

  name = "${local.name_prefix}-vpc"                      # 传给子模块 variable：name
  cidr = "10.0.0.0/16"                                   # 传给子模块 variable：cidr
  azs  = ["us-west-2a", "us-west-2b"]                    # 传给子模块 variable：azs

  private_subnets = ["10.0.1.0/24", "10.0.2.0/24"]       # 传给子模块 variable：私有子网
  public_subnets  = ["10.0.101.0/24", "10.0.102.0/24"]   # 传给子模块 variable：公有子网

  providers = {                                          # 将 Provider 配置传给子模块
    aws = aws.east                                       # 子模块使用别名为 east 的 Provider
  }

  depends_on = [aws_iam_role_policy.example]             # 显式声明模块依赖
}

# 7. resource 块 —— 创建和管理基础设施资源
resource "aws_instance" "web" {                          # 声明资源 aws_instance，本地名 web
  ami           = data.aws_ami.ubuntu.id                 # 参数：引用 data 块的属性
  instance_type = var.instance_type                      # 参数：引用变量
  subnet_id     = module.vpc.public_subnets[0]           # 参数：引用模块输出
  count         = var.env == "prod" ? 3 : 1              # 元参数 count：条件表达式决定数量
  provider      = aws.east                               # 元参数 provider：指定使用别名 Provider

  tags = merge(local.common_tags, { Name = "web" })      # 参数：调用函数合并局部值

  user_data = <<-EOT                                     # 参数：Heredoc 多行字符串
    #!/bin/bash
    echo "Hello, ${var.env}"
  EOT

  lifecycle {                                            # 嵌套块：控制资源生命周期
    create_before_destroy = true                         # 先建新再删旧，实现零停机
    prevent_destroy       = false                        # 是否阻止销毁
    ignore_changes        = [tags]                       # 忽略 tags 的外部变更
    replace_triggered_by  = [aws_security_group.web.id]  # 安全组变更时触发替换

    precondition {                                       # 前置条件校验
      condition     = var.instance_type != ""            # 校验条件
      error_message = "instance_type 不能为空。"           # 失败提示
    }

    postcondition {                                      # 后置条件校验
      condition     = self.public_ip != ""               # 校验资源创建结果
      error_message = "实例未分配公网 IP。"                 # 失败提示
    }
  }
}

resource "aws_security_group" "web" {                    # 声明安全组资源
  name   = "${local.name_prefix}-sg"                     # 参数：引用局部值
  vpc_id = module.vpc.vpc_id                             # 参数：引用模块输出

  ingress {                                              # 嵌套块：入站规则
    from_port   = 80                                     # 起始端口
    to_port     = 80                                     # 结束端口
    protocol    = "tcp"                                  # 协议
    cidr_blocks = ["0.0.0.0/0"]                          # 允许的来源网段
  }

  egress {                                               # 嵌套块：出站规则
    from_port   = 0                                      # 起始端口
    to_port     = 0                                      # 结束端口
    protocol    = "-1"                                   # -1 表示全部协议
    cidr_blocks = ["0.0.0.0/0"]                          # 允许的目标网段
  }
}

# 8. output 块 —— 声明对外输出的值
output "instance_id" {                                   # 声明输出 instance_id
  value       = aws_instance.web.id                      # 必需：输出值（引用资源属性）
  description = "EC2 实例 ID"                             # 输出说明
  sensitive   = false                                    # 是否在 CLI 输出中隐藏
}

output "vpc_id" {                                        # 声明输出 vpc_id
  value = module.vpc.vpc_id                              # 引用模块输出
}
```

### 内置函数速查

```json
# ---- 1. lookup：从 map 取值，没有就给默认 ----
locals {
  instance_type = lookup(var.env_sizes, var.env, "S5.MEDIUM4")
}

# ---- 2. merge / toset：合并与类型转换 ----
locals {
  tags = merge(var.common_tags, { Name = "web", Env = var.env })
  azs  = toset(["ap-guangzhou-3", "ap-guangzhou-4"])   # for_each 必须 set/map
}

# ---- 3. try：容错取值 ----
locals {
  public_ip = try(tencentcloud_instance.web[0].public_ip, "")
}

# ---- 4. jsonencode：生成 JSON（IAM 策略等）----
locals {
  policy = jsonencode({
    version = "2.0"
    statement = [{
      effect   = "allow"
      action   = ["cvm:Describe*"]
      resource = ["*"]
    }]
  })
}

取值容错   lookup / try / coalesce
结构变换   merge / toset / flatten
字符串    format / join / split
编码      jsonencode
```

### 云厂商认证方式

```json
# ❌ 不要把 AK/SK 写进 provider 块
provider "tencentcloud" {
  secret_id  = "AKIDxxxxx"
  secret_key = "xxxxx"
  region     = "ap-guangzhou"
}

# ✅ provider 留空，让它从环境变量读
provider "tencentcloud" {
  region = var.region
}
```

```bash
# 方式一：环境变量（最常用，CI 里注入 secret）
export TENCENTCLOUD_SECRET_ID="AKIDxxxxx"
export TENCENTCLOUD_SECRET_KEY="xxxxx"
terraform plan

# 方式二：CLI 配置文件（本地开发）
tccli configure
# 会写到 ~/.tccli/default.credential，terraform 会自动读
```

```text
CI 里推荐用 OIDC 或临时凭证，不落长期 AK。
```

## 实战

### 场景 1：从零建一套 VPC + 子网 + 安全组 + 实例

```json
# versions.tf —— 锁版本，团队协作必须
terraform {
  required_version = ">= 1.5"                 # 要求 Terraform 版本不低于 1.5

  required_providers {
    tencentcloud = {                          # 声明腾讯云 Provider
      source  = "tencentcloudstack/tencentcloud"  # Provider 来源地址
      version = "~> 1.81"                     # 版本约束：允许 1.81.x 补丁升级
    }
  }
}

# main.tf —— 核心资源配置
provider "tencentcloud" {
  region = var.region                         # 区域由变量传入，AK/SK 从环境变量读
}

# 输入变量：区域
variable "region" {
  type    = string                            # 类型为字符串
  default = "ap-guangzhou"                    # 默认值：广州
}

# 输入变量：环境名
variable "env" {
  type    = string                            # 类型为字符串
  default = "dev"                             # 默认值：dev
}

# VPC —— 创建私有网络
resource "tencentcloud_vpc" "main" {
  name       = "${var.env}-vpc"               # VPC 名称，带环境前缀
  cidr_block = "10.0.0.0/16"                  # VPC 网段
}

# 子网 —— 两个可用区各一个
resource "tencentcloud_subnet" "app" {
  for_each          = toset(["ap-guangzhou-3", "ap-guangzhou-4"])  # 按可用区集合创建两个子网
  name              = "${var.env}-app-${each.key}"                 # 子网名带可用区后缀
  vpc_id            = tencentcloud_vpc.main.id                     # 引用 VPC ID（隐式依赖）
  cidr_block        = each.key == "ap-guangzhou-3" ? "10.0.1.0/24" : "10.0.2.0/24"  # 按可用区分不同网段
  availability_zone = each.key                                     # 子网所在可用区
}

# 安全组 —— 只放 22 和 80
resource "tencentcloud_security_group" "web" {
  name        = "${var.env}-web-sg"           # 安全组名称
  description = "web tier"                    # 安全组描述
}

# 入站规则：允许内网 SSH
resource "tencentcloud_security_group_rule" "ssh" {
  security_group_id = tencentcloud_security_group.web.id  # 引用安全组 ID
  type              = "ingress"                           # 入站
  protocol          = "tcp"                               # TCP 协议
  port_range        = "22"                                # 端口 22
  cidr_ip           = "10.0.0.0/8"                        # 仅允许内网网段
}

# 入站规则：允许公网 HTTP
resource "tencentcloud_security_group_rule" "http" {
  security_group_id = tencentcloud_security_group.web.id  # 引用安全组 ID
  type              = "ingress"                           # 入站
  protocol          = "tcp"                               # TCP 协议
  port_range        = "80"                                # 端口 80
  cidr_ip           = "0.0.0.0/0"                         # 允许所有来源
}

# 实例 —— 引用上面的子网和安全组（隐式依赖）
resource "tencentcloud_instance" "web" {
  for_each           = tencentcloud_subnet.app              # 按子网 map 创建实例，每个可用区一台
  instance_name      = "${var.env}-web-${each.key}"         # 实例名带可用区后缀
  availability_zone  = each.key                             # 实例所在可用区（与子网 key 一致）
  image_id           = "img-xxxxx"                          # 镜像 ID，实际使用需替换为真实镜像
  instance_type      = "S5.MEDIUM4"                         # 实例规格
  subnet_id          = each.value.id                        # 引用对应子网的 ID（隐式依赖）
  security_groups    = [tencentcloud_security_group.web.id] # 绑定安全组（隐式依赖）
  allocate_public_ip = false                                # 不分配公网 IP，走内网
}

# 输出 —— 对外暴露每台实例的私网 IP
output "private_ips" {
  value = { for k, v in tencentcloud_instance.web : k => v.private_ip }  # 按可用区 key 输出私网 IP
}
```

### 场景 2：多环境隔离

```text
# 目录隔离（环境间完全独立）
environments/
├── dev/
│   ├── main.tf        → module 调用
│   └── backend.tf
└── prod/
    ├── main.tf
    └── backend.tf
```

```json
# 两个环境共用同一套模块
module "app" {
  source = "../../modules/app"
  env    = "prod"
  region = "ap-guangzhou"
}
```

### 场景 3：远程 state + 锁

```json
# backend.tf
terraform {
  backend "cos" {
    bucket = "tfstate-1300000000"           # state 存放的 COS 桶
    key    = "prod/terraform.tfstate"       # state 文件在桶内的路径
    region = "ap-guangzhou"                 # COS 桶所在区域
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

```bash
# 初始化后端（迁移本地 state 到远程）
terraform init -migrate-state
```

### 场景 4：调用模块

```json
module "app_prod" {
  source         = "../../modules/app"      # 本地模块路径
  env            = "prod"                   # 环境名
  region         = "ap-guangzhou"           # 区域
  instance_count = 4                        # 实例数量
}
```

```text
source 初级掌握两种
    source = "./modules/app"                  # 本地
    source = "terraform-aws-modules/vpc/aws"  # Registry
生产建议用 git tag 锁版本，不要用分支。
```

### 场景 5：CI 里跑（plan 审批后 apply）

```bash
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


