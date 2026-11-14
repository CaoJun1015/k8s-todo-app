# WireGuard VPN 搭建指南

> **适用场景**：远程办公访问内网、安全接入家庭网络、跨地域开发环境互联、保护公共 Wi-Fi 下的流量安全  
> **学习曲线**：中等（需要基本的 Linux 命令行和网络概念）  
> **成本**：一台公网 VPS（约 ¥30/月起）或已有公网 IP 的机器，软件本身免费开源

---

## 一、背景与原理

### 为什么需要 VPN？

你在咖啡厅连上公共 Wi-Fi，打开浏览器开始干活。但你不知道的是，同一网络里的某个人可能正在用 Wireshark 抓包。VPN 的本质是在你和远程服务器之间建立一条加密隧道，所有流量经过这条隧道传输，外界看到的只是一团加密数据。

### WireGuard vs OpenVPN：为什么 WireGuard 更快？

如果你搜过 VPN 方案，一定见过 OpenVPN。它是老牌方案，功能全面，但架构上有个先天劣势：它工作在用户态（User Space），数据包要从内核态拷贝到用户态再拷贝回去，来回折腾。

WireGuard 的设计哲学完全不同：

| 对比维度 | OpenVPN | WireGuard |
|---------|---------|-----------|
| 代码行数 | ~100,000 行 | ~4,000 行 |
| 加密算法 | 可配置多种（选择困难） | 固定 ChaCha20 + Curve25519（没得选，反而安全） |
| 运行方式 | 用户态 | 内核态（Linux 5.6+ 已内置） |
| 握手速度 | TCP 握手 + TLS 握手，慢 | UDP，1-RTT 完成握手 |
| 漫游支持 | IP 变化需重连 | IP 变化自动恢复，无缝切换 |

简单说：WireGuard 把"能做的选择"都帮你选好了，换来的是极致的性能和极小的攻击面。4000 行代码意味着安全审计容易得多。

### 核心概念

WireGuard 的模型很简洁：

```
[你的设备] <-- 加密隧道 (UDP) --> [VPN 服务器] --> [目标网络/互联网]
```

每个节点有一个**私钥**和一个**公钥**，节点之间通过公钥互相识别。配置的本质就是告诉本机："这个公钥对应的节点，它的 Endpoint 在哪里，AllowedIPs 是哪些。"

---

## 二、前期准备

### 硬件/云服务器

- **VPS 推荐**：腾讯云轻量、阿里云 ECS、Vultr、DigitalOcean（任选其一）
- **最低配置**：1 核 CPU / 512MB 内存 / 10GB 磁盘（WireGuard 对资源消耗极低）
- **操作系统**：Ubuntu 22.04 LTS / Debian 12（本文以 Ubuntu 为例）
- **网络要求**：需要公网 IP，开放 UDP 51820 端口

### 客户端

- **Linux**：Ubuntu 20.04+ / Debian 10+ / Arch Linux
- **Windows**：Windows 10 1803+
- **macOS**：通过 Homebrew 或 App Store 安装
- **iOS / Android**：App Store / Google Play 搜索 "WireGuard"

### 知识储备

- 基本的 Linux 命令行操作
- 了解 IP 地址、子网掩码、端口的概念
- SSH 连接远程服务器的能力

---

## 三、安装与配置

### 3.1 服务端安装（Ubuntu 22.04）

```bash
# 更新系统
sudo apt update && sudo apt upgrade -y

# 安装 WireGuard
sudo apt install wireguard -y

# 验证安装
wg --version
```

如果内核版本低于 5.6，可能需要额外安装内核模块：

```bash
sudo apt install wireguard-dkms -y
```

### 3.2 生成密钥对

```bash
# 生成服务端密钥对
cd /etc/wireguard
umask 077
wg genkey | tee server_private.key | wg pubkey > server_public.key

# 查看密钥（记住它们，后面要用）
cat server_private.key
cat server_public.key
```

### 3.3 配置服务端

创建配置文件 `/etc/wireguard/wg0.conf`：

```ini
[Interface]
# 服务端私钥（从 server_private.key 中复制）
PrivateKey = <服务端私钥>
# VPN 子网中的服务端 IP
Address = 10.0.0.1/24
# 监听端口
ListenPort = 51820
# 启动时执行的 iptables 规则（NAT 转发）
PostUp = iptables -A FORWARD -i wg0 -j ACCEPT; iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
PostDown = iptables -D FORWARD -i wg0 -j ACCEPT; iptables -t nat -D POSTROUTING -o eth0 -j MASQUERADE
# 保存配置（使用 wg-quick 时可选）
SaveConfig = false
```

**注意**：`eth0` 是你服务器的主网卡名称，可以通过 `ip a` 查看，可能是 `ens3`、`enp0s3` 等。

### 3.4 启动服务端

```bash
# 启动 WireGuard 接口
sudo wg-quick up wg0

# 设置开机自启
sudo systemctl enable wg-quick@wg0

# 查看状态
sudo wg show
```

### 3.5 开放防火墙端口

```bash
# UFW 防火墙
sudo ufw allow 51820/udp
sudo ufw reload

# 或者 iptables
sudo iptables -A INPUT -p udp --dport 51820 -j ACCEPT
```

如果使用云服务器，记得在安全组/防火墙规则中也放行 UDP 51820。

### 3.6 开启 IP 转发

```bash
# 临时开启
sudo sysctl -w net.ipv4.ip_forward=1

# 永久开启
echo "net.ipv4.ip_forward = 1" | sudo tee -a /etc/sysctl.conf
sudo sysctl -p
```

### 3.7 客户端配置

在服务端为客户端生成密钥：

```bash
# 生成客户端密钥对
wg genkey | tee client1_private.key | wg pubkey > client1_public.key

# 生成预共享密钥（增加安全性）
wg genpsk > psk.key
```

**将客户端添加到服务端**，编辑 `/etc/wireguard/wg0.conf`，追加：

```ini
[Peer]
# 客户端公钥
PublicKey = <client1_public.key 的内容>
# 预共享密钥
PresharedKey = <psk.key 的内容>
# 客户端在 VPN 子网中的 IP
AllowedIPs = 10.0.0.2/32
```

重启 WireGuard：

```bash
sudo wg-quick down wg0 && sudo wg-quick up wg0
```

---

## 四、各平台客户端配置

### 4.1 Linux 客户端

```bash
sudo apt install wireguard -y
```

创建 `/etc/wireguard/wg0.conf`：

```ini
[Interface]
PrivateKey = <client1_private.key 的内容>
Address = 10.0.0.2/24
DNS = 1.1.1.1, 8.8.8.8

[Peer]
PublicKey = <server_public.key 的内容>
PresharedKey = <psk.key 的内容>
Endpoint = <服务器公网IP>:51820
# 路由所有流量通过 VPN（全局模式）
AllowedIPs = 0.0.0.0/0, ::/0
# 保持连接（NAT 穿透）
PersistentKeepalive = 25
```

```bash
sudo wg-quick up wg0
```

如果只想访问内网而非全部流量，把 `AllowedIPs` 改为内网网段：

```ini
AllowedIPs = 10.0.0.0/24, 192.168.1.0/24
```

### 4.2 Windows 客户端

1. 从 [wireguard.com/install](https://www.wireguard.com/install/) 下载安装包
2. 打开 WireGuard 应用，点击 "Add Empty Tunnel"
3. 粘贴以下配置（私钥会自动生成）：

```ini
[Interface]
PrivateKey = <自动生成>
Address = 10.0.0.2/24
DNS = 1.1.1.1, 8.8.8.8

[Peer]
PublicKey = <server_public.key 的内容>
PresharedKey = <psk.key 的内容>
Endpoint = <服务器公网IP>:51820
AllowedIPs = 0.0.0.0/0, ::/0
PersistentKeepalive = 25
```

4. 把生成的客户端公钥添加到服务端的 `[Peer]` 配置中
5. 点击 "Activate" 连接

### 4.3 移动端（iOS / Android）

最方便的方式是用**配置文件二维码**。

在服务端生成二维码：

```bash
sudo apt install qrencode -y

# 创建客户端配置文件内容（不含私钥部分，因为要导入后生成）
qrencode -t ansiutf8 < client1.conf
```

或者直接在手机 App 中手动填写配置信息，步骤和 Windows 客户端类似。

---

## 五、使用方法

### 日常操作命令

```bash
# 启动隧道
sudo wg-quick up wg0

# 关闭隧道
sudo wg-quick down wg0

# 查看连接状态
sudo wg show

# 查看详细信息（包括握手时间、传输数据量）
sudo wg show wg0 dump
```

### 测试连接

```bash
# 在客户端 ping 服务端
ping 10.0.0.1

# 查看流量是否走 VPN
traceroute 8.8.8.8
# 第一跳应该是 10.0.0.1

# 检查出口 IP（应为服务器 IP）
curl ifconfig.me
```

---

## 六、性能优化与安全加固

### 6.1 性能优化

**MTU 调整**：默认 MTU 可能不是最优的，特别是经过 PPPoE 或某些 ISP 时。

```ini
# 在 [Interface] 中添加
MTU = 1420
```

如果遇到网页加载不完整或 SSH 卡顿，逐步降低 MTU 值（1400、1380）。

**DNS 优化**：使用低延迟的 DNS 服务器。

```ini
DNS = 1.1.1.1, 223.5.5.5
# Cloudflare + 阿里 DNS，兼顾速度和隐私
```

### 6.2 安全加固

**更换默认端口**：不使用 51820，改用一个随机高端口，减少被扫描的概率。

```ini
ListenPort = 48573
```

**限制转发范围**：只允许访问特定内网段，而不是全部流量。

```bash
# 服务端 PostUp 规则精细化
PostUp = iptables -A FORWARD -i wg0 -o eth0 -s 10.0.0.0/24 -j ACCEPT
PostUp = iptables -A FORWARD -i eth0 -o wg0 -d 10.0.0.0/24 -m state --state ESTABLISHED,RELATED -j ACCEPT
PostUp = iptables -t nat -A POSTROUTING -s 10.0.0.0/24 -o eth0 -j MASQUERADE
```

**定期轮换密钥**：WireGuard 的密钥不是证书，没有过期概念，建议每 6-12 个月手动轮换。

**禁用未使用的 Peer**：不再使用的客户端配置及时从服务端移除。

---

## 七、故障排查

### 常见问题速查表

| 症状 | 可能原因 | 解决方案 |
|------|---------|---------|
| 客户端无法握手 | 防火墙未放行 UDP 端口 | 检查云服务器安全组和本地防火墙 |
| 握手成功但无法上网 | IP 转发未开启 | `sysctl net.ipv4.ip_forward` 确认为 1 |
| 握手成功但无法访问内网 | iptables 规则有误 | 检查 PostUp/PostDown 规则，确认网卡名 |
| 连接断断续续 | MTU 过大 | 降低 MTU 到 1380 |
| 手机切换 Wi-Fi/4G 后断连 | NAT 穿透问题 | 确保 PersistentKeepalive = 25 |

### 排查命令

```bash
# 查看 WireGuard 接口状态
sudo wg show

# 查看接口是否存在
ip link show wg0

# 查看路由表
ip route show table all | grep wg0

# 查看防火墙规则
sudo iptables -L -n -v
sudo iptables -t nat -L -n -v

# 实时抓包（确认 UDP 包是否到达）
sudo tcpdump -i eth0 udp port 51820

# 查看系统日志
sudo journalctl -u wg-quick@wg0 -f
```

### 日志调试

如果 `wg-quick` 报错，加上 `bash -x` 看详细执行过程：

```bash
sudo bash -x /usr/bin/wg-quick up wg0
```

---

## 八、参考资源

- **官方文档**：https://www.wireguard.com/
- **官方论文**：https://www.wireguard.com/protocol/（协议设计细节，值得一读）
- **WireGuard Quick Start**：https://www.wireguard.com/quickstart/
- **ArchWiki WireGuard**：https://wiki.archlinux.org/title/WireGuard（最详尽的社区文档）
- **wg-quick 手册**：`man wg-quick`

---

> **写给曹骏的话**：WireGuard 是你面试云原生/运维岗位时可以聊的加分项。它的架构简洁，面试官问起来你能从协议层讲清楚为什么比 OpenVPN 快，会是一个很好的技术亮点。搭一次环境，抓一次包，理解就深了。
