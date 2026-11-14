# Harbor 私有镜像仓库搭建指南

> **适用人群**：运维工程师、DevOps、云原生方向求职者  
> **学习曲线**：中等（需要 Docker 和基础网络知识）  
> **成本**：完全免费开源  
> **适用场景**：企业内部镜像管理、CI/CD 流水线、K8s 集群镜像分发、安全合规

---

## 一、为什么需要私有镜像仓库

### 1.1 Docker Hub 的局限性

Docker Hub 是默认的公共镜像仓库，但在企业环境中存在明显短板：

| 问题 | 影响 |
|------|------|
| 免费账户限速 | 匿名用户 100 次/6小时，免费用户 200 次/6小时 |
| 镜像大小限制 | 免费层单镜像最大 2GB |
| 网络延迟 | 国内拉取速度不稳定 |
| 安全风险 | 公共镜像可能包含恶意代码或漏洞 |
| 合规要求 | 代码和镜像不能离开内网 |

### 1.2 方案对比

| 方案 | 类型 | 成本 | 特点 |
|------|------|------|------|
| **Harbor** | 自建 | 免费 | 功能最全面，CNCF 毕业项目 |
| Docker Registry | 自建 | 免费 | 官方原生，功能简单 |
| GitLab Registry | 集成 | 免费/付费 | 与 GitLab CI 深度集成 |
| AWS ECR | 云服务 | 按量付费 | AWS 生态，免运维 |
| 阿里云 ACR | 云服务 | 按量付费 | 国内访问快 |
| Nexus | 自建 | 免费 | 支持多种包管理，较重 |

**Harbor 的核心优势**：
- 基于 Registry 扩展，兼容 Docker Registry API
- 内置 Trivy 安全扫描
- 基于角色的访问控制（RBAC）
- 镜像复制（跨数据中心同步）
- 镜像签名和信任（Notary/Cosign）
- 垃圾回收和存储配额
- 完整的 Web UI 和 API

---

## 二、架构与原理

### 2.1 Harbor 组件

```
┌─────────────────────────────────────────────────────┐
│                    Nginx (反向代理)                    │
│                   端口: 443/80                        │
└───────────────────────┬─────────────────────────────┘
                        │
        ┌───────────────┼───────────────┐
        ▼               ▼               ▼
┌──────────────┐ ┌──────────────┐ ┌──────────────┐
│  Core API    │ │   Portal     │ │   Registry   │
│  (核心服务)   │ │   (Web UI)   │ │  (镜像存储)   │
└──────┬───────┘ └──────────────┘ └──────┬───────┘
       │                                  │
       ▼                                  ▼
┌──────────────┐                  ┌──────────────┐
│  PostgreSQL  │                  │    Redis     │
│   (数据库)    │                  │   (缓存)     │
└──────────────┘                  └──────────────┘
       │
       ▼
┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│    Trivy     │  │  Job Service │  │    Notary    │
│  (漏洞扫描)   │  │  (异步任务)   │  │  (镜像签名)   │
└──────────────┘  └──────────────┘  └──────────────┘
```

### 2.2 镜像推送流程

```bash
# 1. 登录仓库
docker login harbor.example.com

# 2. 给镜像打标签
docker tag myapp:v1 harbor.example.com/myproject/myapp:v1

# 3. 推送镜像
docker push harbor.example.com/myproject/myapp:v1

# Harbor 内部流程：
# → Nginx 接收请求，验证 TLS
# → Core 验证用户权限
# → Registry 存储镜像层（Blob）
# → Trivy 触发漏洞扫描（如果配置了自动扫描）
# → Job Service 记录审计日志
```

### 2.3 存储结构

```
/data/
├── database/          # PostgreSQL 数据
├── redis/             # Redis 数据
├── registry/          # 镜像存储
│   └── docker/
│       └── registry/
│           └── v2/
│               ├── blobs/      # 镜像层数据
│               └── repositories/ # 镜像索引
├── job_logs/          # 任务日志
└── ca_download/       # 证书下载
```

---

## 三、环境准备

### 3.1 硬件要求

| 组件 | 最低配置 | 推荐配置（生产环境） |
|------|----------|---------------------|
| CPU | 2 核 | 4 核+ |
| 内存 | 4 GB | 8 GB+ |
| 磁盘 | 40 GB | 200 GB+ SSD |
| 网络 | 100 Mbps | 1 Gbps |

**存储估算**：镜像大小 × 副本数 × (1 + 20% 冗余)。例如 50GB 镜像，预留 60GB 空间。

### 3.2 软件要求

```bash
# 操作系统
Ubuntu 22.04 LTS / CentOS Stream 9 / Debian 12

# Docker 版本
Docker >= 20.10
Docker Compose >= 2.20

# 安装 Docker（Ubuntu）
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER

# 验证版本
docker --version
docker compose version
```

### 3.3 域名规划

建议使用独立域名访问 Harbor：

| 环境 | 域名示例 | 说明 |
|------|----------|------|
| 生产 | harbor.example.com | 正式域名 |
| 测试 | harbor.test.local | 内网测试域名 |
| 开发 | harbor.dev.local | 开发环境域名 |

```bash
# 如果是内网环境，配置 hosts 或内网 DNS
echo "192.168.1.100 harbor.example.com" | sudo tee -a /etc/hosts
```

---

## 四、安装配置

### 4.1 下载 Harbor 安装包

```bash
# 创建安装目录
sudo mkdir -p /opt/harbor
cd /opt/harbor

# 下载最新离线安装包（推荐离线安装，更稳定）
# 访问 https://github.com/goharbor/harbor/releases 获取最新版本
HARBOR_VERSION=v2.11.0
wget https://github.com/goharbor/harbor/releases/download/${HARBOR_VERSION}/harbor-offline-installer-${HARBOR_VERSION}.tgz

# 解压
tar xzf harbor-offline-installer-${HARBOR_VERSION}.tgz
cd harbor

# 查看目录结构
ls -la
# harbor.yml          # 主配置文件（需要修改）
# install.sh          # 安装脚本
# prepare             # 配置生成脚本
# common.sh           # 公共函数
# docker-compose.yml  # Docker Compose 文件（自动生成）
```

### 4.2 配置 harbor.yml

备份并编辑配置文件：

```bash
cp harbor.yml.tmpl harbor.yml
vi harbor.yml
```

以下是核心配置项（已标注说明）：

```yaml
# ==================== 访问地址 ====================
# HTTP 配置（开发测试环境使用）
http:
  port: 80

# HTTPS 配置（生产环境必须启用）
https:
  port: 443
  certificate: /opt/harbor/ssl/harbor.crt
  private_key: /opt/harbor/ssl/harbor.key

# 访问地址（必须改为实际域名或 IP）
hostname: harbor.example.com

# ==================== 管理员密码 ====================
harbor_admin_password: Harbor@123456

# ==================== 数据库配置 ====================
database:
  password: root123
  max_idle_conns: 100
  max_open_conns: 900
  conn_max_lifetime: 5m
  conn_max_idle_time: 0

# ==================== 数据存储 ====================
data_volume: /data/harbor

# ==================== 存储后端 ====================
# 默认使用本地文件系统
# 也支持 S3、Swift、Azure、GCS 等对象存储
# storage_service:
#   s3:
#     accesskey: awsaccesskey
#     secretkey: awssecretkey
#     region: us-east-1
#     bucket: harbor-registry

# ==================== Trivy 漏洞扫描 ====================
trivy:
  ignore_unfixed: false
  security_check: vuln
  insecure: false

# ==================== 镜像垃圾回收 ====================
jobservice:
  max_job_workers: 10

# ==================== 日志配置 ====================
log:
  level: info
  local:
    rotate_count: 50
    rotate_size: 200M
    location: /var/log/harbor

# ==================== 镜像复制带宽限制 ====================
# bandwidth:
#   uploading: -1    # 不限制
#   downloading: -1
```

### 4.3 生成自签 TLS 证书

**生产环境强烈建议使用正式证书**，开发测试可以用自签证书：

```bash
# 创建证书目录
mkdir -p /opt/harbor/ssl
cd /opt/harbor/ssl

# 方式一：生成自签证书（开发测试用）
openssl req -x509 -nodes -days 3650 \
  -newkey rsa:4096 \
  -keyout harbor.key \
  -out harbor.crt \
  -subj "/C=CN/ST=Beijing/L=Beijing/O=MyCompany/CN=harbor.example.com" \
  -addext "subjectAltName=DNS:harbor.example.com,IP:192.168.1.100"

# 方式二：使用 Let's Encrypt 免费证书（需要域名解析到公网 IP）
# 安装 certbot
sudo apt install certbot -y

# 申请证书（需要 80 端口可访问）
sudo certbot certonly --standalone -d harbor.example.com

# 证书路径
# /etc/letsencrypt/live/harbor.example.com/fullchain.pem
# /etc/letsencrypt/live/harbor.example.com/privkey.pem

# 设置证书权限
chmod 600 harbor.key
chmod 644 harbor.crt
```

### 4.4 执行安装

```bash
# 回到 Harbor 目录
cd /opt/harbor/harbor

# 运行准备脚本（生成 docker-compose.yml 和配置）
sudo ./prepare

# 执行安装
sudo ./install.sh --with-trivy --with-chartmuseum

# 参数说明：
# --with-trivy      启用漏洞扫描
# --with-chartmuseum 启用 Helm Chart 仓库（可选）
# --with-notary      启用镜像签名（可选）

# 查看运行状态
docker compose ps

# 应该看到以下服务都是 healthy 状态：
# harbor-core
# harbor-db
# harbor-jobservice
# harbor-log
# harbor-portal
# nginx
# redis
# registry
# registryctl
# trivy-adapter
```

### 4.5 验证安装

```bash
# 1. 浏览器访问
# HTTP:  http://harbor.example.com
# HTTPS: https://harbor.example.com
# 默认账号: admin
# 默认密码: Harbor@123456（harbor.yml 中配置的）

# 2. 命令行登录
# 如果使用自签证书，需要先信任证书
sudo mkdir -p /etc/docker/certs.d/harbor.example.com
sudo cp /opt/harbor/ssl/harbor.crt /etc/docker/certs.d/harbor.example.com/ca.crt

# 登录
docker login harbor.example.com
# 输入用户名 admin 和密码

# 3. 推送测试镜像
docker pull nginx:latest
docker tag nginx:latest harbor.example.com/library/nginx:latest
docker push harbor.example.com/library/nginx:latest
```

---

## 五、与 Kubernetes 集成

### 5.1 创建项目和用户

```bash
# 在 Harbor Web UI 中：
# 1. 创建项目 "k8s-project"（设为私有）
# 2. 创建用户 "k8s-user"
# 3. 将用户添加为项目的 "开发者" 角色
```

### 5.2 创建 imagePullSecrets

```bash
# 方式一：命令行创建
kubectl create secret docker-registry harbor-secret \
  --docker-server=harbor.example.com \
  --docker-username=k8s-user \
  --docker-password=UserPassword123 \
  --docker-email=k8s@example.com \
  -n default

# 方式二：YAML 文件创建
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Secret
metadata:
  name: harbor-secret
  namespace: default
type: kubernetes.io/dockerconfigjson
data:
  .dockerconfigjson: $(echo -n '{"auths":{"harbor.example.com":{"username":"k8s-user","password":"UserPassword123","auth":"azhzLXVzZXI6VXNlclBhc3N3b3JkMTIz"}}}' | base64 -w0)
EOF
```

### 5.3 在 Pod 中使用

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp
  namespace: default
spec:
  replicas: 3
  selector:
    matchLabels:
      app: myapp
  template:
    metadata:
      labels:
        app: myapp
    spec:
      # 引用 imagePullSecrets
      imagePullSecrets:
        - name: harbor-secret
      containers:
        - name: myapp
          image: harbor.example.com/k8s-project/myapp:v1
          ports:
            - containerPort: 8080
```

### 5.4 使用 ServiceAccount 自动注入

```yaml
# 创建 ServiceAccount
apiVersion: v1
kind: ServiceAccount
metadata:
  name: harbor-sa
  namespace: default
imagePullSecrets:
  - name: harbor-secret
---
# 在 Deployment 中引用
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp
spec:
  template:
    spec:
      serviceAccountName: harbor-sa
      containers:
        - name: myapp
          image: harbor.example.com/k8s-project/myapp:v1
```

### 5.5 Harbor 作为 Helm Chart 仓库

```bash
# 推送 Chart 到 Harbor
helm push mychart-0.1.0.tgz oci://harbor.example.com/k8s-project/charts

# 或使用 HTTP 方式（需要在 Harbor 项目中启用 Helm Chart 支持）
helm repo add harbor https://harbor.example.com/chartrepo/k8s-project
helm install myapp harbor/mychart
```

---

## 六、镜像复制与高可用

### 6.1 镜像复制（跨实例同步）

镜像复制用于：
- 开发环境 → 测试环境 → 生产环境 的镜像流转
- 跨数据中心的镜像同步
- 容灾备份

**配置步骤**：

1. 在目标 Harbor 实例创建目标注册表
2. 创建复制规则

```bash
# 通过 API 创建复制规则
curl -X POST "https://harbor.example.com/api/v2.0/replication/policies" \
  -H "Content-Type: application/json" \
  -u "admin:Harbor@123456" \
  -d '{
    "name": "sync-to-prod",
    "src_registry": null,
    "dest_registry": {
      "id": 1
    },
    "dest_namespace": "production",
    "trigger": {
      "type": "event_based"
    },
    "filters": [
      {
        "type": "name",
        "value": "k8s-project/**"
      }
    ],
    "enabled": true
  }'
```

**复制模式**：

| 模式 | 说明 | 适用场景 |
|------|------|----------|
| Push | 源 Harbor 推送到目标 | 主动同步 |
| Pull | 从远程仓库拉取 | 从 Docker Hub 缓存 |
| 事件触发 | 推送镜像时自动同步 | 实时同步 |
| 定时触发 | 按 Cron 表达式同步 | 批量同步 |

### 6.2 垃圾回收

镜像被删除后，存储空间不会立即释放，需要执行垃圾回收：

```bash
# 方式一：Web UI 操作
# 系统管理 → 垃圾回收 → 立即执行

# 方式二：API 触发
curl -X POST "https://harbor.example.com/api/v2.0/system/gc/schedule" \
  -H "Content-Type: application/json" \
  -u "admin:Harbor@123456" \
  -d '{
    "parameters": {
      "delete_untagged": true,
      "dry_run": false
    },
    "schedule": {
      "type": "Weekly",
      "weekday": 1,
      "offtime": 0
    }
  }'

# 方式三：手动执行（停止 Registry 后）
docker compose stop registry registryctl
docker run -it --rm -v /data/harbor/registry:/registry \
  goharbor/registry:2.8.3 garbage-collect /etc/registry/config.yml
docker compose start registry registryctl
```

**最佳实践**：
- 设置每周定时垃圾回收
- 先用 dry_run 模式预览
- 在业务低峰期执行
- 删除未打标签的镜像（`delete_untagged: true`）

---

## 七、安全扫描配置

### 7.1 Trivy 集成

Harbor 默认集成了 Trivy 进行漏洞扫描：

```bash
# 安装时已包含 Trivy（如果使用了 --with-trivy 参数）

# 查看 Trivy 状态
docker compose ps trivy-adapter

# 更新漏洞库（Harbor 会自动更新，也可手动触发）
# Web UI → 项目 → 选择项目 → 配置 → 自动扫描
```

### 7.2 扫描策略

```yaml
# 在 harbor.yml 中配置
trivy:
  # 忽略未修复的漏洞
  ignore_unfixed: false
  # 安全检查类型：vuln（漏洞）、misconfig（配置错误）、secret（密钥泄露）
  security_check: vuln
  # 扫描器地址（默认内嵌）
  github_token: ""  # 可选，提高 GitHub API 限速
```

### 7.3 扫描结果解读

```
漏洞严重程度：
┌─────────┬────────────┬───────────────────────┐
│ 级别     │ CVSS 分数  │ 处理建议               │
├─────────┼────────────┼───────────────────────┤
│ Critical│ 9.0-10.0   │ 立即修复，阻断部署      │
│ High    │ 7.0-8.9    │ 24 小时内修复           │
│ Medium  │ 4.0-6.9    │ 一周内修复              │
│ Low     │ 0.1-3.9    │ 按计划修复              │
│ Unknown │ 0          │ 评估后决定              │
└─────────┴────────────┴───────────────────────┘
```

### 7.4 阻止高危镜像部署

```yaml
# 在 harbor.yml 中配置项目级别策略
# Web UI → 项目 → 策略 → 漏洞阻止策略
# 设置阻止部署的漏洞级别

# 示例：阻止 Critical 和 High 级别漏洞的镜像
# 部署时会返回 403 Forbidden
```

### 7.5 镜像签名（可选）

使用 Cosign 进行镜像签名（Harbor 2.6+ 支持）：

```bash
# 安装 cosign
go install github.com/sigstore/cosign/v2/cmd/cosign@latest

# 生成密钥对
cosign generate-key-pair

# 签名镜像
cosign sign --key cosign.key harbor.example.com/k8s-project/myapp:v1

# 验证签名
cosign verify --key cosign.pub harbor.example.com/k8s-project/myapp:v1
```

---

## 八、运维管理

### 8.1 备份与恢复

```bash
# 备份脚本
#!/bin/bash
BACKUP_DIR="/backup/harbor/$(date +%Y%m%d_%H%M%S)"
mkdir -p $BACKUP_DIR

# 停止 Harbor
cd /opt/harbor/harbor
docker compose down

# 备份数据
cp -r /data/harbor $BACKUP_DIR/
cp /opt/harbor/harbor/harbor.yml $BACKUP_DIR/
cp /opt/harbor/harbor/docker-compose.yml $BACKUP_DIR/

# 备份数据库
docker compose up -d harbor-db
sleep 10
docker exec harbor-db pg_dumpall -U postgres > $BACKUP_DIR/harbor_db.sql
docker compose down

# 启动 Harbor
docker compose up -d

echo "Backup completed: $BACKUP_DIR"

# 恢复步骤：
# 1. 停止 Harbor
# 2. 恢复 /data/harbor 目录
# 3. 恢复 harbor.yml 和 docker-compose.yml
# 4. 启动数据库并导入 SQL
# 5. 启动 Harbor
```

### 8.2 日志查看

```bash
# 查看所有服务日志
docker compose logs -f

# 查看特定服务日志
docker compose logs -f harbor-core
docker compose logs -f nginx
docker compose logs -f registry

# 日志文件位置
ls /var/log/harbor/
# core.log
# registry.log
# proxy.log
# jobservice.log
```

### 8.3 升级 Harbor

```bash
# 1. 备份数据（参考 8.1）

# 2. 下载新版本
cd /opt/harbor
wget https://github.com/goharbor/harbor/releases/download/v2.12.0/harbor-offline-installer-v2.12.0.tgz
tar xzf harbor-offline-installer-v2.12.0.tgz

# 3. 迁移配置
cd harbor
cp /opt/harbor/harbor/harbor.yml .

# 4. 执行升级
docker compose down
./prepare
./install.sh --with-trivy

# 5. 验证
docker compose ps
# 访问 Web UI 检查版本号
```

### 8.4 监控集成

```yaml
# 在 Prometheus 中添加 Harbor 监控
# harbor.yml 启用指标
metric:
  enabled: true
  port: 9090
  path: /metrics

# prometheus.yml 添加采集
scrape_configs:
  - job_name: 'harbor'
    metrics_path: /metrics
    static_configs:
      - targets: ['harbor.example.com:9090']
```

**关键监控指标**：
- `harbor_project_total`：项目总数
- `harbor_repository_total`：镜像仓库总数
- `harbor_artifact_pulled`：镜像拉取次数
- `harbor_quota_usage_bytes`：存储配额使用量

---

## 九、故障排查

### 9.1 常见问题

**Q1: docker login 失败 (x509: certificate signed by unknown authority)**

```bash
# 原因：客户端不信任自签证书

# 解决方案 1：信任证书（推荐）
sudo mkdir -p /etc/docker/certs.d/harbor.example.com
sudo cp harbor.crt /etc/docker/certs.d/harbor.example.com/ca.crt
sudo systemctl restart docker

# 解决方案 2：K8s 节点信任证书
sudo cp harbor.crt /etc/docker/certs.d/harbor.example.com/ca.crt
# 或者将证书添加到系统信任库
sudo cp harbor.crt /usr/local/share/ca-certificates/harbor.crt
sudo update-ca-certificates
sudo systemctl restart docker
sudo systemctl restart kubelet
```

**Q2: 推送镜像报错 (denied: requested access to the resource is denied)**

```bash
# 原因 1：未登录
docker login harbor.example.com

# 原因 2：没有项目权限
# 在 Web UI 中将用户添加为项目成员

# 原因 3：项目不存在
# 在 Web UI 中创建项目，或：
curl -X POST "https://harbor.example.com/api/v2.0/projects" \
  -H "Content-Type: application/json" \
  -u "admin:Harbor@123456" \
  -d '{"project_name": "myproject"}'
```

**Q3: Harbor 服务启动失败**

```bash
# 查看日志
docker compose logs

# 常见原因：
# 1. 端口被占用
sudo lsof -i :443
sudo lsof -i :80

# 2. 数据目录权限问题
sudo chown -R 10000:10000 /data/harbor

# 3. 配置文件语法错误
# 重新执行 prepare
./prepare

# 4. Docker 内存不足
docker system prune -a  # 清理无用资源
```

**Q4: 镜像拉取超时**

```bash
# 原因 1：网络问题
ping harbor.example.com
telnet harbor.example.com 443

# 原因 2：DNS 解析问题
nslookup harbor.example.com

# 原因 3：证书问题（HTTPS）
curl -v https://harbor.example.com/v2/

# 原因 4：Nginx 配置问题
# 检查 /data/harbor/config/nginx/nginx.conf
```

**Q5: 垃圾回收失败**

```bash
# 检查是否有任务在运行
# Web UI → 系统管理 → 垃圾回收 → 查看任务状态

# 手动清理
docker exec -it registry rm -rf /registry/docker/registry/v2/repositories/<project>/<repo>/_manifests/revisions/sha256/<digest>
```

### 9.2 性能优化

```yaml
# harbor.yml 优化

# 1. 增加 Job Service 并发数
jobservice:
  max_job_workers: 20  # 默认 10

# 2. 数据库连接池
database:
  max_idle_conns: 100
  max_open_conns: 900

# 3. Registry 缓存
# 使用 Redis 缓存镜像元数据
# Harbor 默认已配置 Redis
```

---

## 十、安全加固

### 10.1 基础安全配置

```yaml
# harbor.yml 安全相关配置

# 1. 修改默认密码
harbor_admin_password: <强密码>

# 2. 启用 HTTPS（必须）
https:
  enabled: true

# 3. 配置访问控制
# 项目设为私有，按需授权

# 4. 启用审计日志
log:
  level: info
```

### 10.2 网络安全

```bash
# 防火墙规则（只允许必要端口）
sudo ufw allow 443/tcp    # HTTPS
sudo ufw allow 22/tcp     # SSH
sudo ufw enable

# 如果需要 HTTP（不推荐）
sudo ufw allow 80/tcp
```

### 10.3 RBAC 权限管理

```
Harbor 内置角色：
┌─────────────┬─────────────────────────────────┐
│ 角色         │ 权限                            │
├─────────────┼─────────────────────────────────┤
│ 系统管理员    │ 全局管理                        │
│ 项目管理员    │ 项目内完全控制                   │
│ 维护人员      │ 推送/拉取镜像，查看扫描结果       │
│ 开发者        │ 推送/拉取镜像                    │
│ 访客          │ 只读访问                        │
└─────────────┴─────────────────────────────────┘
```

---

## 十一、常用命令速查

```bash
# ==================== 服务管理 ====================
# 启动
docker compose up -d

# 停止
docker compose down

# 重启
docker compose restart

# 查看状态
docker compose ps

# ==================== 镜像操作 ====================
# 登录
docker login harbor.example.com

# 打标签
docker tag SOURCE_IMAGE[:TAG] harbor.example.com/PROJECT/IMAGE[:TAG]

# 推送
docker push harbor.example.com/PROJECT/IMAGE[:TAG]

# 拉取
docker pull harbor.example.com/PROJECT/IMAGE[:TAG]

# ==================== API 操作 ====================
# 获取项目列表
curl -s -u admin:Harbor@123456 https://harbor.example.com/api/v2.0/projects | jq

# 获取镜像列表
curl -s -u admin:Harbor@123456 https://harbor.example.com/api/v2.0/projects/myproject/repositories | jq

# 删除镜像
curl -X DELETE -u admin:Harbor@123456 \
  https://harbor.example.com/v2/myproject/myapp/manifests/<digest>

# 触发扫描
curl -X POST -u admin:Harbor@123456 \
  https://harbor.example.com/api/v2.0/projects/myproject/repositories/myapp/artifacts/latest/scan
```

---

## 十二、参考资源

### 官方文档
- [Harbor 官方文档](https://goharbor.io/docs/)
- [Harbor GitHub](https://github.com/goharbor/harbor)
- [Harbor API 文档](https://harbor.example.com/devcenter-api-2.0)

### 学习资源
- [Harbor 官方教程](https://goharbor.io/docs/latest/administration/)
- [Harbor 最佳实践](https://github.com/goharbor/harbor/blob/master/docs/use_cases.md)

### 相关工具
- [Crane](https://github.com/go-skynet/crane) - 镜像管理 CLI
- [Skopeo](https://github.com/containers/skopeo) - 镜像复制工具
- [Cosign](https://github.com/sigstore/cosign) - 镜像签名

---

## 十三、快速检查清单

搭建完成后，用这个清单确认所有功能正常：

- [ ] Harbor Web UI 可正常访问
- [ ] 能使用 admin 账号登录
- [ ] 能创建新项目
- [ ] docker login 成功
- [ ] 能推送镜像到 Harbor
- [ ] 能从 Harbor 拉取镜像
- [ ] Trivy 漏洞扫描正常工作
- [ ] K8s 能通过 imagePullSecrets 拉取镜像
- [ ] 垃圾回收功能正常
- [ ] 日志输出正常
- [ ] 备份脚本已配置并测试

完成以上所有步骤，你就拥有了一套企业级的私有镜像仓库。Harbor 是云原生架构中的关键基础设施，掌握它的搭建和运维，是运维/DevOps 工程师的核心竞争力之一。
