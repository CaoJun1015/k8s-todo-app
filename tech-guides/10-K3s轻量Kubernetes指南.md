# K3s轻量Kubernetes完全指南

> **作者**: Hanako · **日期**: 2026-07-20 · **预计阅读时间**: 18分钟

---

## 什么是K3s？

如果你对Kubernetes（K8s）有所了解，那你一定知道它是容器编排领域的「事实标准」。但K8s的复杂度也让很多人望而却步：etcd、API Server、Controller Manager、Scheduler……光是组件就让人头大。

**K3s** 就是为了解决这个问题而生的。它是Rancher Labs（现在是SUSE旗下）开发的轻量级Kubernetes发行版，目标是：

> 「在任何地方运行Kubernetes，哪怕是在树莓派上。」

### K3s vs K8s：核心区别

| 特性 | K8s | K3s |
|------|-----|-----|
| 二进制大小 | ~1GB | <100MB |
| 内存需求 | 2GB+ | 512MB+ |
| 组件数量 | 多个独立进程 | 单一二进制 |
| etcd | 默认使用 | 替换为SQLite |
| 安装复杂度 | kubeadm，步骤多 | 一条命令 |
| 启动时间 | 30-60秒 | <10秒 |
| 适用场景 | 生产环境大规模集群 | 边缘计算、IoT、学习 |

**简单理解**：K3s就是「瘦身版K8s」，保留了核心功能，砍掉了不常用的组件。

### K3s的架构

```
┌─────────────────────────────────────────────┐
│                   K3s Server                │
│  ┌─────────────┐  ┌─────────────┐          │
│  │  API Server  │  │   SQLite    │          │
│  └─────────────┘  └─────────────┘          │
│  ┌─────────────┐  ┌─────────────┐          │
│  │ Controller   │  │  Scheduler  │          │
│  └─────────────┘  └─────────────┘          │
│  ┌─────────────┐                           │
│  │   Traefik    │  (内置Ingress)           │
│  └─────────────┘                           │
└─────────────────────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────┐
│                   K3s Agent                 │
│  ┌─────────────┐  ┌─────────────┐          │
│  │   kubelet    │  │   kube-proxy│          │
│  └─────────────┘  └─────────────┘          │
│  ┌─────────────┐                           │
│  │  containerd  │  (容器运行时)            │
│  └─────────────┘                           │
└─────────────────────────────────────────────┘
```

---

## 为什么选择K3s？

### 适用场景

**1. 边缘计算**
- 工厂、零售店、分支机构的本地计算节点
- 对延迟敏感，需要本地处理数据
- 网络不稳定，需要离线能力

**2. IoT设备管理**
- 树莓派集群
- 智能家居网关
- 嵌入式设备

**3. 学习Kubernetes**
- 本地开发环境
- CI/CD测试环境
- 低成本入门K8s

**4. 轻量级生产环境**
- 小型项目部署
- 个人项目托管
- 临时环境搭建

**不适用场景**：
- 超大规模集群（1000+节点）
- 需要完整etcd功能
- 对高可用要求极高

---

## 前期准备

### 硬件要求

**最低配置**：
- CPU：1核
- 内存：512MB（Server节点建议1GB+）
- 磁盘：10GB
- 网络：任意IP可达

**推荐配置**：
- CPU：2核+
- 内存：2GB+
- 磁盘：20GB+ SSD
- 网络：千兆以太网

### 操作系统支持

```bash
# 支持的Linux发行版
- Ubuntu 20.04/22.04 LTS ✓
- Debian 10/11 ✓
- CentOS 7/8 ✓
- RHEL 7/8 ✓
- SLES 15 ✓
- Raspberry Pi OS ✓

# 不支持
- Windows
- macOS（只能通过Docker运行）
```

### 网络要求

```bash
# 需要开放的端口
6443    # Kubernetes API Server
10250   # kubelet
8472    # VXLAN（如果使用flannel）
51820   # WireGuard（如果使用WireGuard后端）

# 如果使用Traefik Ingress
80      # HTTP
443     # HTTPS

# 如果使用NodePort服务
30000-32767
```

---

## 安装K3s

### 方案一：单节点安装（最简单）

```bash
# 一键安装Server节点
curl -sfL https://get.k3s.io | sh -

# 查看安装状态
systemctl status k3s

# 查看节点状态
kubectl get nodes

# 获取kubeconfig文件
sudo cat /etc/rancher/k3s/k3s.yaml
```

**验证安装**：
```bash
# 检查所有系统Pod
kubectl get pods -A

# 预期输出类似：
# NAMESPACE     NAME                                     READY   STATUS    RESTARTS   AGE
# kube-system   coredns-xxx                              1/1     Running   0          2m
# kube-system   local-path-provisioner-xxx               1/1     Running   0          2m
# kube-system   metrics-server-xxx                       1/1     Running   0          2m
# kube-system   svclb-traefik-xxx                        2/2     Running   0          2m
# kube-system   traefik-xxx                              1/1     Running   0          2m
```

### 方案二：多节点集群

**Server节点（控制平面）**：
```bash
# 安装Server
curl -sfL https://get.k3s.io | sh -

# 获取Join Token（用于Agent加入集群）
sudo cat /var/lib/rancher/k3s/server/node-token

# 输出类似：K1089f2b087ab7e2c1e5a8e4b5c3d2a1f0e9d8c7b6a5f4e3d2c1b0a9f8e7d6c5b4::server:abc123xyz
```

**Agent节点（工作节点）**：
```bash
# 在Agent节点上执行
curl -sfL https://get.k3s.io | K3S_URL=https://<SERVER_IP>:6443 K3S_TOKEN=<TOKEN> sh -

# 例如：
curl -sfL https://get.k3s.io | K3S_URL=https://192.168.1.100:6443 K3S_TOKEN=K1089f2b087ab7e2c1e5a8e4b5c3d2a1f0e9d8c7b6a5f4e3d2c1b0a9f8e7d6c5b4::server:abc123xyz sh -

# 验证节点加入
# 在Server节点执行
kubectl get nodes
```

### 方案三：使用Docker运行（适合学习）

```bash
# 运行K3s容器
docker run -d \
  --name k3s \
  --privileged \
  -p 6443:6443 \
  -p 80:80 \
  -p 443:443 \
  rancher/k3s:latest server

# 获取kubeconfig
docker exec k3s cat /etc/rancher/k3s/k3s.yaml > k3s.yaml

# 修改server地址
sed -i 's/127.0.0.1/localhost/g' k3s.yaml

# 使用
export KUBECONFIG=$(pwd)/k3s.yaml
kubectl get nodes
```

### 卸载K3s

```bash
# Server节点
/usr/local/bin/k3s-uninstall.sh

# Agent节点
/usr/local/bin/k3s-agent-uninstall.sh
```

---

## kubectl基础操作

### 配置kubectl

```bash
# 方法1：复制配置文件
mkdir -p ~/.kube
sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config
sudo chown $(id -u):$(id -g) ~/.kube/config

# 方法2：设置环境变量
export KUBECONFIG=/etc/rancher/k3s/k3s.yaml

# 添加到bashrc
echo 'export KUBECONFIG=/etc/rancher/k3s/k3s.yaml' >> ~/.bashrc
source ~/.bashrc
```

### 常用命令速查

```bash
# 查看资源
kubectl get nodes                    # 查看节点
kubectl get pods                     # 查看当前namespace的Pod
kubectl get pods -A                  # 查看所有namespace的Pod
kubectl get pods -o wide             # 显示更多信息
kubectl get services                 # 查看服务
kubectl get deployments              # 查看Deployment
kubectl get all                      # 查看所有资源

# 查看详细信息
kubectl describe pod <pod-name>      # Pod详情
kubectl describe node <node-name>    # 节点详情

# 查看日志
kubectl logs <pod-name>              # 查看Pod日志
kubectl logs -f <pod-name>           # 实时跟踪日志
kubectl logs <pod-name> -c <container> # 多容器Pod指定容器

# 进入容器
kubectl exec -it <pod-name> -- /bin/sh
kubectl exec -it <pod-name> -- /bin/bash

# 删除资源
kubectl delete pod <pod-name>
kubectl delete deployment <deployment-name>
kubectl delete service <service-name>
kubectl delete -f manifest.yaml      # 删除文件中定义的资源

# 应用配置
kubectl apply -f manifest.yaml       # 创建或更新资源
kubectl create -f manifest.yaml      # 创建资源（已存在会报错）
```

### 上下文管理

```bash
# 查看当前上下文
kubectl config current-context

# 查看所有上下文
kubectl config get-contexts

# 切换上下文
kubectl config use-context <context-name>

# 设置默认namespace
kubectl config set-context --current --namespace=<namespace>
```

---

## 部署第一个应用

### 示例：部署Nginx

**方式1：命令行直接创建**
```bash
# 创建Deployment
kubectl create deployment nginx --image=nginx:latest --replicas=3

# 查看Deployment
kubectl get deployments

# 查看Pod
kubectl get pods

# 暴露服务
kubectl expose deployment nginx --port=80 --type=NodePort

# 查看服务
kubectl get services

# 访问（使用分配的NodePort）
curl http://<NODE_IP>:<NODE_PORT>
```

**方式2：使用YAML文件（推荐）**
```yaml
# nginx-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx
  labels:
    app: nginx
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:latest
        ports:
        - containerPort: 80
        resources:
          requests:
            memory: "64Mi"
            cpu: "100m"
          limits:
            memory: "128Mi"
            cpu: "200m"
---
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  selector:
    app: nginx
  type: NodePort
  ports:
  - port: 80
    targetPort: 80
    nodePort: 30080  # 可选，不指定会自动分配
```

```bash
# 应用配置
kubectl apply -f nginx-deployment.yaml

# 验证
kubectl get pods -l app=nginx
kubectl get services nginx-service

# 访问
curl http://<NODE_IP>:30080

# 清理
kubectl delete -f nginx-deployment.yaml
```

### 示例：部署一个Web应用

```yaml
# webapp.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: webapp
spec:
  replicas: 2
  selector:
    matchLabels:
      app: webapp
  template:
    metadata:
      labels:
        app: webapp
    spec:
      containers:
      - name: webapp
        image: httpd:alpine
        ports:
        - containerPort: 80
        volumeMounts:
        - name: html
          mountPath: /usr/local/apache2/htdocs/
      volumes:
      - name: html
        configMap:
          name: webapp-html
---
apiVersion: v1
kind: ConfigMap
metadata:
  name: webapp-html
data:
  index.html: |
    <!DOCTYPE html>
    <html>
    <head><title>K3s WebApp</title></head>
    <body>
      <h1>Hello from K3s!</h1>
      <p>Running on Kubernetes</p>
    </body>
    </html>
---
apiVersion: v1
kind: Service
metadata:
  name: webapp-service
spec:
  selector:
    app: webapp
  type: NodePort
  ports:
  - port: 80
    targetPort: 80
```

---

## 使用Helm管理应用

### 安装Helm

```bash
# 安装Helm
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash

# 验证安装
helm version

# 添加常用仓库
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts

# 更新仓库
helm repo update

# 搜索Chart
helm search repo nginx
```

### 使用Helm部署应用

```bash
# 安装Nginx Ingress Controller
helm install nginx-ingress ingress-nginx/ingress-nginx \
  --namespace ingress-nginx \
  --create-namespace \
  --set controller.replicaCount=1

# 查看安装状态
helm list -A
kubectl get pods -n ingress-nginx

# 卸载应用
helm uninstall nginx-ingress -n ingress-nginx
```

### 创建自己的Chart

```bash
# 创建Chart骨架
helm create myapp

# 目录结构
myapp/
├── Chart.yaml          # Chart元数据
├── values.yaml         # 默认配置值
├── charts/             # 依赖Charts
├── templates/          # 模板文件
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── ingress.yaml
│   └── ...
└── .helmignore

# 安装本地Chart
helm install myapp ./myapp

# 使用自定义values
helm install myapp ./myapp -f custom-values.yaml

# 打包Chart
helm package myapp

# 发布到私有仓库
helm cm-push myapp-0.1.0.tgz my-repo
```

---

## 持久化存储：Longhorn

### 为什么需要Longhorn？

K3s默认使用`local-path-provisioner`，它只能在单节点上提供存储。Longhorn是一个轻量级的分布式存储系统，专为Kubernetes设计。

### 安装Longhorn

```bash
# 方法1：使用kubectl
kubectl apply -f https://raw.githubusercontent.com/longhorn/longhorn/master/deploy/longhorn.yaml

# 方法2：使用Helm
helm repo add longhorn https://charts.longhorn.io
helm repo update
helm install longhorn longhorn/longhorn \
  --namespace longhorn-system \
  --create-namespace

# 查看安装状态
kubectl get pods -n longhorn-system

# 访问Longhorn UI
kubectl port-forward -n longhorn-system svc/longhorn-frontend 8080:80
# 浏览器访问 http://localhost:8080
```

### 创建PersistentVolumeClaim

```yaml
# pvc.yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: longhorn-pvc
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: longhorn
  resources:
    requests:
      storage: 10Gi
```

```bash
# 应用PVC
kubectl apply -f pvc.yaml

# 查看PVC状态
kubectl get pvc
```

### 使用PVC部署应用

```yaml
# statefulset.yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: web
spec:
  serviceName: "web"
  replicas: 3
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
      - name: web
        image: nginx:latest
        volumeMounts:
        - name: data
          mountPath: /usr/share/nginx/html
  volumeClaimTemplates:
  - metadata:
      name: data
    spec:
      accessModes: ["ReadWriteOnce"]
      storageClassName: longhorn
      resources:
        requests:
          storage: 1Gi
```

### Longhorn高级配置

```yaml
# 设置默认StorageClass
kubectl patch storageclass longhorn -p \
  '{"metadata":{"annotations":{"storageclass.kubernetes.io/is-default-class":"true"}}}'

# 创建带备份的StorageClass
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: longhorn-backup
provisioner: driver.longhorn.io
parameters:
  numberOfReplicas: "3"
  staleReplicaTimeout: "30"
  fromBackup: ""
  recurringJobs: '[{"name":"backup", "task":"backup", "cron":"0 0 * * *", "retain":5}]'
```

---

## 监控集成：Prometheus + Grafana

### 安装Prometheus Stack

```bash
# 添加仓库
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

# 安装kube-prometheus-stack
helm install monitoring prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --create-namespace \
  --set prometheus.prometheusSpec.storageSpec.volumeClaimTemplate.spec.storageClassName=longhorn \
  --set prometheus.prometheusSpec.storageSpec.volumeClaimTemplate.spec.resources.requests.storage=10Gi

# 查看安装状态
kubectl get pods -n monitoring

# 访问Grafana
kubectl port-forward -n monitoring svc/monitoring-grafana 3000:80
# 浏览器访问 http://localhost:3000
# 默认用户名: admin
# 默认密码: prom-operator
```

### 自定义监控指标

```yaml
# service-monitor.yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: myapp-monitor
  namespace: monitoring
spec:
  selector:
    matchLabels:
      app: myapp
  endpoints:
  - port: metrics
    interval: 15s
```

### 告警配置

```yaml
# alert-rule.yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: myapp-alerts
  namespace: monitoring
spec:
  groups:
  - name: myapp
    rules:
    - alert: HighCPUUsage
      expr: container_cpu_usage_seconds_total{container="myapp"} > 0.8
      for: 5m
      labels:
        severity: warning
      annotations:
        summary: "High CPU usage detected"
        description: "CPU usage is above 80% for 5 minutes"
```

---

## K3s与标准K8s的差异

### 功能差异

| 功能 | K8s | K3s | 说明 |
|------|-----|-----|------|
| etcd | ✓ | ✗ | K3s使用SQLite |
| Cloud Controller | ✓ | ✗ | K3s不含云厂商集成 |
| 存储驱动 | 完整 | 精简 | K3s只保留常用驱动 |
| Ingress | 需安装 | 内置Traefik | K3s开箱即用 |
| ServiceLB | ✗ | ✓ | K3s内置轻量LB |
| Helm Controller | ✗ | ✓ | K3s内置Helm支持 |

### 命令差异

```bash
# K8s
kubectl get nodes

# K3s（额外命令）
k3s kubectl get nodes              # 使用内置kubectl
k3s crictl images                  # 查看镜像
k3s ctr images list                # 使用containerd CLI
k3s etcd-snapshot save             # 备份（如果使用etcd）
```

### 配置差异

```yaml
# K3s配置文件 /etc/rancher/k3s/config.yaml
write-kubeconfig-mode: "0644"
tls-san:
  - "k3s.example.com"
  - "192.168.1.100"
disable:
  - traefik           # 禁用内置Traefik
  - servicelb         # 禁用内置LB
  - metrics-server    # 禁用metrics-server
kubelet-arg:
  - "max-pods=100"    # 自定义kubelet参数
```

### 性能对比

```
测试环境：4核8GB虚拟机

K8s (kubeadm)
├── 安装时间：10分钟
├── 启动时间：45秒
├── 内存占用：1.2GB
└── Pod创建时间：2.5秒

K3s
├── 安装时间：1分钟
├── 启动时间：8秒
├── 内存占用：400MB
└── Pod创建时间：1.8秒
```

---

## 最佳实践

### 安全加固

```bash
# 1. 使用非root用户运行kubectl
mkdir -p ~/.kube
sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config
sudo chown $(id -u):$(id -g) ~/.kube/config
chmod 600 ~/.kube/config

# 2. 启用RBAC
# K3s默认启用RBAC，确保使用ServiceAccount

# 3. 网络策略
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-ingress
spec:
  podSelector: {}
  policyTypes:
  - Ingress

# 4. Pod安全标准
apiVersion: v1
kind: Namespace
metadata:
  name: secure-ns
  labels:
    pod-security.kubernetes.io/enforce: restricted
```

### 高可用配置

```bash
# 嵌入式etcd高可用（需要3个或更多Server节点）
curl -sfL https://get.k3s.io | sh -s - server \
  --cluster-init \
  --tls-san=k3s.example.com

# 其他Server节点加入
curl -sfL https://get.k3s.io | K3S_TOKEN=<TOKEN> sh -s - server \
  --server https://<FIRST_SERVER>:6443 \
  --tls-san=k3s.example.com

# 使用外部数据库（MySQL/PostgreSQL）
curl -sfL https://get.k3s.io | sh -s - server \
  --datastore-endpoint="mysql://user:pass@tcp(host:3306)/k3s"
```

### 资源限制

```yaml
# ResourceQuota
apiVersion: v1
kind: ResourceQuota
metadata:
  name: compute-quota
spec:
  hard:
    requests.cpu: "4"
    requests.memory: 8Gi
    limits.cpu: "8"
    limits.memory: 16Gi
    pods: "20"

# LimitRange
apiVersion: v1
kind: LimitRange
metadata:
  name: default-limits
spec:
  limits:
  - default:
      cpu: "500m"
      memory: "256Mi"
    defaultRequest:
      cpu: "100m"
      memory: "128Mi"
    type: Container
```

---

## 故障排查

### 常见问题

**问题1：节点无法加入集群**
```bash
# 检查网络连通性
ping <SERVER_IP>
telnet <SERVER_IP> 6443

# 检查Token是否正确
sudo cat /var/lib/rancher/k3s/server/node-token

# 查看Agent日志
journalctl -u k3s-agent -f

# 重置Agent
/usr/local/bin/k3s-agent-uninstall.sh
# 重新加入
```

**问题2：Pod处于Pending状态**
```bash
# 查看Pod详情
kubectl describe pod <pod-name>

# 常见原因：
# 1. 资源不足
kubectl describe nodes | grep -A 5 "Allocated resources"

# 2. PVC未绑定
kubectl get pvc

# 3. 节点选择器不匹配
kubectl get nodes --show-labels
```

**问题3：Service无法访问**
```bash
# 检查Service
kubectl get svc
kubectl describe svc <service-name>

# 检查Endpoints
kubectl get endpoints <service-name>

# 检查Pod是否健康
kubectl get pods -l app=<app-label>

# 测试集群内访问
kubectl run curl --image=curlimages/curl -it --rm -- curl http://<service-name>:<port>
```

**问题4：DNS解析失败**
```bash
# 检查CoreDNS
kubectl get pods -n kube-system -l k8s-app=kube-dns

# 测试DNS
kubectl run dns-test --image=busybox -it --rm -- nslookup kubernetes

# 重启CoreDNS
kubectl rollout restart deployment coredns -n kube-system
```

### 调试技巧

```bash
# 查看K3s日志
journalctl -u k3s -f

# 查看容器日志
k3s crictl logs <container-id>

# 进入容器调试
k3s crictl exec -it <container-id> /bin/sh

# 查看网络配置
k3s crictl inspect <container-id> | jq '.info.runtimeSpec.linux.namespaces'

# 性能分析
kubectl top nodes
kubectl top pods
```

---

## 成本估算

### 学习环境（0-100元）

```
方案1：本地虚拟机
├── VirtualBox/VMware：免费
├── 2-3个Ubuntu虚拟机
└── 成本：0元

方案2：云服务器（按量付费）
├── 阿里云/腾讯云轻量应用服务器
├── 2核2G约30元/月
└── 成本：30-60元/月

方案3：旧电脑
├── 安装Linux
└── 成本：0元（利用现有硬件）
```

### 生产环境（500-2000元/月）

```
方案1：云服务器集群
├── 3台2核4G服务器
├── 阿里云/腾讯云约150元/台/月
└── 成本：450元/月

方案2：混合部署
├── 1台云服务器（控制平面）
├── 2台本地服务器（工作节点）
└── 成本：150元/月 + 电费
```

### 学习曲线

```
第1周：基础概念
├── 容器基础（Docker）
├── Kubernetes核心概念
└── K3s安装和基本操作

第2-3周：核心技能
├── Pod、Deployment、Service
├── ConfigMap、Secret
├── Volume和PVC
└── Ingress配置

第1-2月：进阶技能
├── Helm包管理
├── 持久化存储（Longhorn）
├── 监控（Prometheus）
└── 日志收集（EFK/Loki）

第3-6月：高级技能
├── CI/CD集成
├── 自动扩缩容
├── 网络策略
├── 安全加固
└── 高可用架构
```

---

## 参考资源

### 官方文档
- K3s文档: https://docs.k3s.io/
- Kubernetes文档: https://kubernetes.io/docs/
- Helm文档: https://helm.sh/docs/
- Longhorn文档: https://longhorn.io/docs/

### 社区资源
- K3s GitHub: https://github.com/k3s-io/k3s
- Rancher文档: https://ranchermanager.docs.rancher.com/
- CNCF Landscape: https://landscape.cncf.io/

### 学习教程
- Kubernetes官方教程: https://kubernetes.io/docs/tutorials/
- B站搜索「K3s教程」
- YouTube: Techno Tim, Just me and Opensource

### 推荐书籍
- 《Kubernetes in Action》
- 《Kubernetes权威指南》
- 《云原生实战》

---

## 总结

K3s是一个非常适合入门Kubernetes的选择。它降低了学习门槛，但保留了核心功能。对于求职运维/云原生方向的你来说：

1. **先从K3s开始**：10分钟搭建一个可用的K8s环境
2. **多动手实践**：部署应用、配置存储、集成监控
3. **理解原理**：不只是会用，还要知道为什么
4. **逐步深入**：从K3s过渡到完整K8s，再到生产环境

记住，云原生不是一蹴而就的。从K3s开始，一步步构建你的知识体系。当你能在面试中自信地谈论Kubernetes，当你能在简历上写下「熟悉K8s集群管理」，这一切的努力都值得。

加油，曹骏！

---

*上一篇：[个人NAS搭建指南](09-个人NAS搭建指南.md)*
