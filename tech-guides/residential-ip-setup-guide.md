# 个人住宅IP搭建完整指南

> **版本**：v1.0 | **更新时间**：2026-07-20  
> **适用场景**：科学上网、访问AI服务（OpenAI/Claude/Gemini）、海外账号注册  
> **技术方案**：VLESS + Reality + 3x-ui

---

## 目录

- [一、背景与原理](#一背景与原理)
- [二、前期评估](#二前期评估)
- [三、方案选择](#三方案选择)
- [四、硬件准备](#四硬件准备)
- [五、软件安装与配置](#五软件安装与配置)
- [六、客户端配置](#六客户端配置)
- [七、稳定性优化](#七稳定性优化)
- [八、安全加固](#八安全加固)
- [九、故障排查](#九故障排查)
- [十、成本估算](#十成本估算)
- [附录A：协议对比](#附录a协议对比)
- [附录B：常见问题FAQ](#附录b常见问题faq)
- [附录C：参考资源](#附录c参考资源)

---

## 一、背景与原理

### 1.1 为什么需要住宅IP

很多海外服务（特别是AI类：OpenAI、Claude、Gemini）会做IP风控：

- 检测IP是否来自已知的数据中心段
- 检查IP的ASN（自治系统号）是否属于云服务商
- 检测IP的反向DNS记录（通常包含云服务商标识）
- 统计同一IP的请求频率和行为模式

**结论**：你需要的是一个看起来像"普通家庭用户"的出口IP。

### 1.2 IP分类对比

| 类型 | 来源 | 特征 | 典型用途 |
|------|------|------|----------|
| **住宅IP (Residential)** | ISP分配给家庭宽带用户 | 被识别为"真人用户"，信任度高 | 访问严格风控的服务 |
| **移动IP (Mobile)** | 运营商分配给手机/移动网络 | 动态变化，信任度最高 | 移动端服务、社交平台 |
| **机房IP (Datacenter)** | 云服务商（AWS/Azure/阿里云等） | 段集中，容易被识别和封禁 | 服务器、开发测试 |

### 1.3 本方案原理

利用海外亲友的家庭宽带网络作为出口，通过代理协议将你的流量转发到他们的网络，从而获得纯净的住宅IP。

**架构图**：
```
你的设备
    ↓
国际互联网
    ↓
亲友路由器（端口转发）
    ↓
亲友电脑（代理服务端）
    ↓
目标网站（看到的是亲友的家庭IP）
```

---

## 二、前期评估

### 2.1 需要和亲友确认的事项

| 需要确认的事项 | 为什么重要 | 如何确认 |
|---------------|-----------|---------|
| **操作系统** | Windows最简单，macOS/Linux需要多一步 | 直接询问 |
| **是否有公网IP** | 决定能否直接连通 | 见下方方法 |
| **宽带类型** | 光纤最佳，ADSL次之，移动网络不稳定 | 直接询问 |
| **路由器型号** | 需要配置端口转发 | 查看路由器背面标签 |
| **电脑是否常开** | 决定是否需要买专用设备 | 直接询问 |
| **技术配合意愿** | 决定方案复杂度 | 直接询问 |
| **所在国家/地区** | 影响延迟和VPS选择 | 直接询问 |

### 2.2 如何判断是否有公网IP

让亲友在他们的电脑上操作：

**方法一：命令行**
```powershell
# Windows PowerShell
curl ifconfig.me

# 或者
nslookup myip.opendns.com resolver1.opendns.com
```

**方法二：网页查看**
- 访问 https://whatismyipaddress.com/
- 或访问 https://whatismyip.com/

**方法三：对比路由器WAN口IP**
1. 登录路由器管理页面（通常 `192.168.1.1` 或 `192.168.0.1`）
2. 找到"WAN口状态"或"网络状态"
3. 查看WAN口IP地址
4. 与上面查到的公网IP对比

**判断结果**：
- **一致** → 有公网IP，可以直接连接
- **不一致** → 在NAT后面，没有公网IP，需要中转方案

### 2.3 网络环境评估

| 网络类型 | 上行带宽 | 稳定性 | 适合程度 |
|---------|---------|--------|---------|
| 光纤宽带 | 10-100Mbps | 高 | ★★★★★ |
| ADSL | 1-5Mbps | 中 | ★★★ |
| 有线电视宽带 | 5-50Mbps | 中 | ★★★★ |
| 4G/5G移动网络 | 10-50Mbps | 低（动态IP） | ★★ |

---

## 三、方案选择

### 3.1 方案对比

| 方案 | 条件 | 复杂度 | 成本 | 推荐度 |
|------|------|--------|------|--------|
| **A. 直连方案** | 有公网IP | 低 | 0元 | ★★★★★ |
| **B. VPS中转方案** | 无公网IP | 中 | $3-5/月 | ★★★★ |
| **C. Cloudflare Tunnel** | 无公网IP | 中 | 0元 | ★★★ |

### 3.2 选择建议

- **有公网IP** → 方案A（最简单，30分钟完成）
- **无公网IP，愿意花小钱** → 方案B（最稳定）
- **无公网IP，不想花钱** → 方案C（免费但有坑）

---

## 四、硬件准备

### 4.1 方案一：使用现有电脑（推荐）

**优点**：
- 零成本
- 无需额外设备
- 性能足够

**缺点**：
- 电脑关机就断线
- 可能影响亲友正常使用

**适用场景**：亲友有闲置电脑或电脑长期开机

### 4.2 方案二：购买专用设备

#### 树莓派方案

| 型号 | 价格 | 适用场景 |
|------|------|---------|
| Raspberry Pi 3B+ | ¥150-200 | 轻度使用 |
| Raspberry Pi 4B 2GB | ¥300-400 | 推荐选择 |
| Raspberry Pi 4B 4GB | ¥400-500 | 需要运行其他服务 |
| Raspberry Pi 5 | ¥500+ | 高性能需求 |

**配件清单**：
- 树莓派主板：1个
- MicroSD卡（16GB+）：1张
- 电源适配器：1个
- 网线：1根
- 散热片+外壳：1套

**总成本**：约¥400-600

#### 迷你PC方案

| 品牌 | 型号示例 | 价格 | 优点 |
|------|---------|------|------|
| Intel NUC | NUC11 | ¥800-1500 | 性能强，扩展性好 |
| Gigabyte BRIX | GB-BACE | ¥600-1000 | 体积小，功耗低 |
| Beelink | Mini S | ¥500-800 | 性价比高 |

**总成本**：约¥600-1500

### 4.3 方案三：云服务器（VPS）

如果亲友没有公网IP，需要一台VPS做中转。

**推荐商家**：

| 地区 | 推荐商家 | 价格 | 线路质量 |
|------|---------|------|---------|
| 美国 | RackNerd | $10-20/年 | 普通 |
| 美国 | Bandwagon Host | $50-100/年 | CN2 GIA优化 |
| 美国 | DMIT | $40-80/年 | 优化线路 |
| 欧洲 | Hetzner | €3-5/月 | 欧洲优化 |
| 日本 | Vultr | $5/月 | 日本软银 |
| 新加坡 | Vultr | $5/月 | 东南亚优化 |

**选购建议**：
- 选择亲友所在国家/地区的VPS，延迟最低
- 1核CPU、512MB内存、10GB硬盘即可
- 带宽：1TB/月足够个人使用

---

## 五、软件安装与配置

### 5.1 方案A：直连方案（有公网IP）

#### 第1步：亲友端安装3x-ui面板

**Windows系统**：

1. **下载3x-ui**
   ```
   访问：https://github.com/MHSanaei/3x-ui/releases
   下载：x-ui-windows-amd64.zip
   ```

2. **解压并运行**
   ```
   解压到：C:\x-ui
   双击运行：x-ui.exe
   ```

3. **首次运行信息**
   ```
   面板地址：http://localhost:54321
   用户名：admin
   密码：随机生成（显示在控制台）
   ```
   **务必记下这些信息！**

4. **设置开机自启**
   ```batch
   # 创建批处理文件 start-xui.bat
   @echo off
   cd /d C:\x-ui
   x-ui.exe
   ```
   
   按 `Win+R`，输入 `shell:startup`，把批处理文件的快捷方式放进去。

**macOS/Linux系统**：

```bash
# 安装3x-ui
bash <(curl -Ls https://raw.githubusercontent.com/mhsanaei/3x-ui/master/install.sh)

# 按提示完成安装
# 安装完成后会显示面板登录信息
```

#### 第2步：配置VLESS Reality节点

1. **登录面板**
   - 浏览器打开：`http://localhost:54321`（或亲友电脑IP:54321）
   - 输入用户名密码登录

2. **创建入站**
   - 左侧菜单点击 **"入站"**
   - 点击 **"添加入站"**

3. **填写基础配置**

   | 字段 | 填写内容 | 说明 |
   |------|---------|------|
   | 备注 | HomeProxy | 节点名称 |
   | 协议 | vless | 选择协议 |
   | 端口 | 443 | 使用HTTPS端口 |
   | 监听地址 | 留空 | 监听所有IP |

4. **配置协议**
   - 切换到 **"协议"** 标签页
   - 解密：none
   - 加密：none

5. **配置传输**
   - 切换到 **"传输"** 标签页
   - 传输方式：RAW（默认）

6. **配置安全**
   - 切换到 **"安全"** 标签页
   - 安全类型：**Reality**
   - uTLS：chrome
   - 目标：`www.microsoft.com:443`
   - SNI：`www.microsoft.com`
   - 点击 **"生成"** 生成密钥对
   - 点击 **"生成"** 生成Short ID
   - SpiderX：`/`

7. **添加客户端**
   - 切换到 **"客户端"** 标签页
   - 点击 **"+"** 添加客户端
   - 邮箱：随意填写（如 `user1`）
   - UUID：自动生成（或点击生成）
   - Flow：`xtls-rprx-vision`

8. **保存配置**
   - 点击 **"创建"** 按钮

#### 第3步：获取连接信息

1. 在入站列表中找到刚创建的节点
2. 点击右侧的 **"二维码"** 图标
3. 会显示：
   - 二维码（可用手机扫描）
   - 链接（复制发给自己）

**链接格式示例**：
```
vless://uuid-here@亲友IP:443?encryption=none&flow=xtls-rprx-vision&security=reality&sni=www.microsoft.com&fp=chrome&pbk=公钥&sid=短ID&type=tcp#HomeProxy
```

#### 第4步：配置路由器端口转发

让亲友登录路由器管理页面：

1. **登录路由器**
   - 浏览器打开：`192.168.1.1` 或 `192.168.0.1`
   - 输入路由器密码

2. **找到端口转发设置**
   - 通常在：高级设置 → 端口转发 / 虚拟服务器 / NAT设置

3. **添加规则**

   | 外部端口 | 内部IP | 内部端口 | 协议 |
   |---------|--------|---------|------|
   | 443 | 亲友电脑内网IP | 443 | TCP |

4. **如何查看电脑内网IP**
   ```powershell
   # Windows PowerShell
   ipconfig
   # 找到 "IPv4 地址"，通常是 192.168.x.x
   ```

5. **保存并应用**

#### 第5步：配置Windows防火墙

1. **打开Windows防火墙**
   - 控制面板 → 系统和安全 → Windows Defender 防火墙

2. **添加入站规则**
   - 点击 **"高级设置"**
   - 左侧点击 **"入站规则"**
   - 右侧点击 **"新建规则"**
   - 选择 **"端口"**
   - TCP，特定本地端口：`443`
   - 允许连接
   - 应用到所有配置文件
   - 名称：`Proxy Port 443`

---

### 5.2 方案B：VPS中转方案（无公网IP）

#### 第1步：购买并配置VPS

1. **购买VPS**（推荐RackNerd、Vultr等）

2. **SSH连接VPS**
   ```bash
   ssh root@VPS的IP地址
   ```

3. **更新系统**
   ```bash
   # Ubuntu/Debian
   apt update && apt upgrade -y
   
   # CentOS
   yum update -y
   ```

4. **安装3x-ui**
   ```bash
   bash <(curl -Ls https://raw.githubusercontent.com/mhsanaei/3x-ui/master/install.sh)
   ```

5. **按提示完成安装**
   - 数据库类型：SQLite（推荐）
   - 修改面板设置：y
   - 面板端口：自定义（如 54321）
   - SSL证书：跳过（或选择IP证书）

6. **记录面板信息**
   ```
   面板地址：http://VPS的IP:54321
   用户名：admin
   密码：随机生成
   ```

#### 第2步：配置VPS的3x-ui面板

同方案A的第2步，在VPS的面板中创建VLESS Reality节点。

#### 第3步：亲友电脑安装frp客户端

frp是一个内网穿透工具，可以把亲友电脑的端口映射到VPS上。

1. **下载frp**
   ```
   访问：https://github.com/fatedier/frp/releases
   下载：frp_版本_windows_amd64.zip
   ```

2. **解压到 `C:\frp`**

3. **编辑配置文件 `frpc.ini`**
   ```ini
   [common]
   server_addr = VPS的IP地址
   server_port = 7000
   
   [proxy_443]
   type = tcp
   local_ip = 127.0.0.1
   local_port = 443
   remote_port = 443
   ```

4. **运行frp客户端**
   ```powershell
   cd C:\frp
   .\frpc.exe -c frpc.ini
   ```

5. **设置开机自启**
   创建批处理文件 `start-frp.bat`：
   ```batch
   @echo off
   cd /d C:\frp
   frpc.exe -c frpc.ini
   ```
   放入启动文件夹。

#### 第4步：VPS端配置frp服务端

1. **下载frp**（如果VPS是Linux）
   ```bash
   wget https://github.com/fatedier/frp/releases/download/v0.58.0/frp_0.58.0_linux_amd64.tar.gz
   tar -xzf frp_0.58.0_linux_amd64.tar.gz
   cd frp_0.58.0_linux_amd64
   ```

2. **编辑配置文件 `frps.ini`**
   ```ini
   [common]
   bind_port = 7000
   ```

3. **运行frp服务端**
   ```bash
   ./frps -c frps.ini
   ```

4. **设置systemd服务**（可选，开机自启）
   ```bash
   cat > /etc/systemd/system/frps.service << 'EOF'
   [Unit]
   Description=frps service
   After=network.target
   
   [Service]
   Type=simple
   ExecStart=/path/to/frps -c /path/to/frps.ini
   Restart=on-failure
   
   [Install]
   WantedBy=multi-user.target
   EOF
   
   systemctl enable frps
   systemctl start frps
   ```

#### 第5步：开放VPS防火墙端口

```bash
# 如果使用ufw
ufw allow 443/tcp
ufw allow 7000/tcp
ufw reload

# 如果使用firewalld
firewall-cmd --permanent --add-port=443/tcp
firewall-cmd --permanent --add-port=7000/tcp
firewall-cmd --reload
```

---

### 5.3 方案C：Cloudflare Tunnel（免费中转）

如果不想花钱买VPS，可以使用Cloudflare Tunnel免费方案。

#### 第1步：注册Cloudflare账号

1. 访问 https://www.cloudflare.com/
2. 注册账号
3. 添加一个域名（可以用免费域名）

#### 第2步：亲友电脑安装cloudflared

1. **下载cloudflared**
   ```
   访问：https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/downloads/
   下载Windows版本
   ```

2. **登录Cloudflare**
   ```powershell
   cloudflared tunnel login
   ```
   浏览器会打开，选择你的域名授权。

3. **创建隧道**
   ```powershell
   cloudflared tunnel create home-proxy
   ```

4. **配置隧道**
   创建文件 `config.yml`：
   ```yaml
   tunnel: 隧道ID
   credentials-file: C:\Users\用户名\.cloudflared\隧道ID.json
   
   ingress:
     - hostname: proxy.你的域名.com
       service: https://localhost:443
       originRequest:
         noTLSVerify: true
     - service: http_status:404
   ```

5. **添加DNS记录**
   ```powershell
   cloudflared tunnel route dns home-proxy proxy.你的域名.com
   ```

6. **运行隧道**
   ```powershell
   cloudflared tunnel run home-proxy
   ```

7. **设置开机自启**
   ```powershell
   cloudflared service install
   ```

#### 第3步：配置3x-ui面板

同方案A的第2步，但监听地址改为 `127.0.0.1:443`。

#### 第4步：连接

使用 `proxy.你的域名.com` 作为服务器地址连接。

---

## 六、客户端配置

### 6.1 Windows客户端

#### 推荐客户端

| 客户端 | 特点 | 下载地址 |
|--------|------|---------|
| **v2rayN** | 功能全，推荐首选 | https://github.com/2dust/v2rayN/releases |
| **Clash Verge** | 界面美观，规则强大 | https://github.com/clash-verge-rev/clash-verge-rev/releases |
| **Hiddify** | 简单易用 | https://github.com/hiddify/hiddify-app/releases |

#### v2rayN配置步骤

1. **下载并解压**
   - 下载最新版v2rayN
   - 解压到任意文件夹
   - 运行 `v2rayN.exe`

2. **导入节点**
   - 复制亲友发来的vless链接
   - 右键托盘图标 → 服务器 → 从剪贴板导入
   - 或者按 `Ctrl+V`

3. **设为活动服务器**
   - 右键刚导入的节点
   - 选择 **"设为活动服务器"**

4. **开启系统代理**
   - 右键托盘图标
   - 系统代理 → **"自动配置系统代理"**

5. **测试连接**
   - 访问 https://www.google.com/
   - 或访问 https://ipinfo.io/ 查看出口IP

#### Clash Verge配置步骤

1. **下载并安装**
   - 下载最新版Clash Verge
   - 安装运行

2. **导入配置**
   - 点击 **"配置"** 标签
   - 点击 **"新建"** → **"从URL导入"**
   - 粘贴订阅链接（如果有的话）

3. **手动添加节点**
   - 点击 **"代理"** 标签
   - 点击 **"+"** 添加代理
   - 类型：vless
   - 填写服务器信息

4. **开启系统代理**
   - 点击 **"设置"** 标签
   - 开启 **"系统代理"**

### 6.2 Android客户端

#### 推荐客户端

| 客户端 | 特点 | 下载方式 |
|--------|------|---------|
| **v2rayNG** | 稳定可靠 | Google Play / GitHub |
| **NekoBox** | 界面美观 | Google Play / GitHub |
| **ClashMeta for Android** | 规则强大 | GitHub |

#### v2rayNG配置步骤

1. **下载安装**
   - Google Play搜索 "v2rayNG"
   - 或从GitHub下载APK

2. **导入节点**
   - 点击右下角 **"+"** 图标
   - 选择 **"从剪贴板导入"**
   - 粘贴vless链接

3. **启动连接**
   - 点击右下角 **"V"** 图标
   - 首次使用需要授权VPN权限

4. **测试连接**
   - 浏览器访问 https://www.google.com/

### 6.3 iOS客户端

#### 推荐客户端

| 客户端 | 价格 | 特点 |
|--------|------|------|
| **Shadowrocket** | $2.99 | 功能最全，推荐 |
| **Quantumult X** | $7.99 | 高级功能多 |
| **Loon** | $5.99 | 界面简洁 |
| **FoXray** | 免费 | 功能够用 |

**注意**：需要外区Apple ID（美区、港区等）

#### Shadowrocket配置步骤

1. **获取外区Apple ID**
   - 注册美区/港区Apple ID
   - 或购买现成的外区账号

2. **下载Shadowrocket**
   - App Store搜索 "Shadowrocket"
   - 购买并下载

3. **导入节点**
   - 点击右上角 **"+"**
   - 选择 **"从链接导入"**
   - 粘贴vless链接

4. **启动连接**
   - 点击刚添加的节点
   - 点击顶部开关
   - 首次使用需要添加VPN配置

5. **测试连接**
   - Safari访问 https://www.google.com/

### 6.4 macOS客户端

#### 推荐客户端

| 客户端 | 特点 |
|--------|------|
| **ClashX Pro** | 功能全，推荐 |
| **V2rayXS** | 轻量级 |
| **Surge** | 高级功能多（付费） |

#### ClashX Pro配置步骤

1. **下载安装**
   - GitHub下载ClashX Pro
   - 拖入Applications文件夹

2. **导入配置**
   - 菜单栏图标 → 配置 → 托管配置 → 管理
   - 添加订阅链接

3. **开启系统代理**
   - 菜单栏图标 → 设置为系统代理

---

## 七、稳定性优化

### 7.1 防止电脑休眠

#### Windows

1. **电源设置**
   ```
   设置 → 系统 → 电源和睡眠
   屏幕关闭：从不
   睡眠：从不
   ```

2. **命令行设置**
   ```powershell
   # 交流电状态下不休眠
   powercfg -change -standby-timeout-ac 0
   powercfg -change -monitor-timeout-ac 0
   
   # 查看当前设置
   powercfg -query
   ```

3. **使用Caffeine工具**
   - 下载：https://www.zhornsoftware.co.uk/caffeine/
   - 运行后会模拟键盘活动，防止休眠

#### macOS

```
系统偏好设置 → 节能
取消勾选 "自动休眠"
拖动 "关闭显示器" 到 "永不"
```

或命令行：
```bash
# 阻止休眠
caffeinate -d -i -s

# 后台运行
nohup caffeinate -d -i -s &
```

### 7.2 动态DNS（DDNS）

大多数家庭宽带IP是动态的，会定期变化。使用DDNS服务可以绑定一个固定域名。

#### 方案一：No-IP（免费）

1. **注册账号**
   - 访问 https://www.noip.com/
   - 注册免费账号

2. **创建主机名**
   - 登录后点击 "Create a Hostname"
   - 输入想要的主机名（如 `myhome.ddns.net`）
   - 选择免费域名后缀

3. **下载客户端**
   - 下载 No-IP Dynamic Update Client (DUC)
   - 安装并登录
   - 客户端会自动更新IP

4. **修改代理配置**
   - 将代理地址从IP改为域名

#### 方案二：DuckDNS（完全免费）

1. **注册**
   - 访问 https://www.duckdns.org/
   - 用Google/GitHub账号登录

2. **创建域名**
   - 输入子域名
   - 记录token

3. **设置自动更新**

   **Windows**（计划任务）：
   ```powershell
   # 创建更新脚本 update-duckdns.ps1
   $domain = "你的域名"
   $token = "你的token"
   $ip = (Invoke-WebRequest -Uri "https://api.ipify.org").Content
   Invoke-WebRequest -Uri "https://www.duckdns.org/update?domains=$domain&token=$token&ip=$ip"
   ```

   添加到计划任务，每5分钟执行一次。

   **Linux**（cron）：
   ```bash
   */5 * * * * curl -s "https://www.duckdns.org/update?domains=你的域名&token=你的token&ip=" > /dev/null
   ```

#### 方案三：Cloudflare DDNS

如果有Cloudflare管理的域名，可以使用其API自动更新。

### 7.3 网络优化

#### 开启BBR加速（Linux VPS）

```bash
# 检查是否已启用
sysctl net.ipv4.tcp_congestion_control

# 启用BBR
echo "net.core.default_qdisc=fq" >> /etc/sysctl.conf
echo "net.ipv4.tcp_congestion_control=bbr" >> /etc/sysctl.conf
sysctl -p

# 验证
sysctl net.ipv4.tcp_congestion_control
# 应该显示：net.ipv4.tcp_congestion_control = bbr
```

#### 调整TCP参数

```bash
cat >> /etc/sysctl.conf << 'EOF'
# TCP优化
net.ipv4.tcp_fastopen = 3
net.ipv4.tcp_slow_start_after_idle = 0
net.ipv4.tcp_mtu_probing = 1
net.core.rmem_max = 16777216
net.core.wmem_max = 16777216
EOF

sysctl -p
```

### 7.4 监控与告警

#### 简单监控脚本

```bash
#!/bin/bash
# monitor.sh - 检查代理服务是否正常

PROXY_IP="亲友IP或域名"
PROXY_PORT="443"
LOG_FILE="/var/log/proxy-monitor.log"

# 检查端口是否可达
if nc -z -w5 $PROXY_IP $PROXY_PORT; then
    echo "$(date): OK" >> $LOG_FILE
else
    echo "$(date): FAILED - $PROXY_IP:$PROXY_PORT 不可达" >> $LOG_FILE
    # 这里可以添加告警逻辑，如发送邮件、Telegram通知等
fi
```

添加到crontab，每5分钟检查一次：
```bash
*/5 * * * * /path/to/monitor.sh
```

---

## 八、安全加固

### 8.1 面板安全

#### 修改默认端口

登录3x-ui面板后，立即修改面板端口：

1. 左侧菜单 → **"面板设置"**
2. 修改 **"面板端口"** 为非标准端口（如 61234）
3. 保存并重启面板

#### 修改用户名密码

1. 面板设置 → **"用户名设置"**
2. 输入新的用户名
3. 面板设置 → **"密码设置"**
4. 输入新的强密码

**密码要求**：
- 长度12位以上
- 包含大小写字母、数字、特殊字符
- 不要使用常见密码

#### 开启两步验证

1. 面板设置 → **"两步验证"**
2. 使用Google Authenticator扫描二维码
3. 输入验证码确认

### 8.2 系统安全

#### 配置防火墙

**Windows**：
```powershell
# 只允许必要端口
New-NetFirewallRule -DisplayName "Proxy Port" -Direction Inbound -Protocol TCP -LocalPort 443 -Action Allow
New-NetFirewallRule -DisplayName "Remote Desktop" -Direction Inbound -Protocol TCP -LocalPort 3389 -Action Allow

# 禁止其他入站
Set-NetFirewallProfile -Profile Domain,Public,Private -DefaultInboundAction Block
```

**Linux**：
```bash
# 使用ufw
ufw default deny incoming
ufw default allow outgoing
ufw allow 22/tcp    # SSH
ufw allow 443/tcp   # 代理端口
ufw enable
```

#### 限制面板访问IP

在3x-ui面板设置中，可以限制只有特定IP可以访问管理页面。

或者使用SSH隧道访问面板：
```bash
# 本地执行，将远程面板端口映射到本地
ssh -L 54321:localhost:54321 user@亲友电脑IP

# 然后浏览器访问 http://localhost:54321
```

### 8.3 代理安全

#### 使用强UUID

UUID是代理的"密码"，务必使用强随机UUID：

```bash
# 生成UUID
cat /proc/sys/kernel/random/uuid
# 或使用在线工具：https://www.uuidgenerator.net/
```

#### 定期更换密钥

建议每3-6个月更换一次：
- UUID
- Reality密钥对
- Short ID

#### 限制连接数

在3x-ui面板中，可以为每个客户端设置：
- 最大同时连接IP数
- 流量限制
- 到期时间

### 8.4 日志与审计

#### 开启访问日志

在3x-ui面板中，查看入站的访问日志，监控异常连接。

#### 定期检查

- 检查是否有未知IP连接
- 检查流量使用是否异常
- 检查系统是否有异常进程

---

## 九、故障排查

### 9.1 连接问题

#### 问题：连接超时

**可能原因**：
- 端口未开放
- 防火墙阻止
- 路由器端口转发未配置

**排查步骤**：

1. **检查端口是否开放**
   ```powershell
   # Windows
   Test-NetConnection -ComputerName 亲友IP -Port 443
   
   # 或使用telnet
   telnet 亲友IP 443
   ```

2. **检查路由器端口转发**
   - 登录路由器
   - 确认443端口已转发到正确内网IP

3. **检查Windows防火墙**
   - 控制面板 → Windows Defender 防火墙
   - 入站规则 → 确认443端口规则已启用

4. **检查3x-ui是否运行**
   - 查看任务管理器是否有x-ui进程
   - 或查看面板是否能正常打开

#### 问题：TLS握手失败

**可能原因**：
- Reality参数不匹配
- 时间不同步

**排查步骤**：

1. **核对参数**
   - UUID是否完全一致
   - 公钥(pbk)是否正确
   - Short ID(sid)是否正确
   - SNI是否正确

2. **检查时间同步**
   ```powershell
   # Windows
   w32tm /query /status
   
   # 同步时间
   w32tm /resync
   ```

3. **重新生成Reality参数**
   - 在面板中删除旧入站
   - 重新创建，生成新的密钥对

#### 问题：连接后无法访问网站

**可能原因**：
- DNS问题
- 路由规则问题

**排查步骤**：

1. **检查DNS**
   - 客户端设置中指定DNS：`8.8.8.8` 或 `1.1.1.1`

2. **检查代理模式**
   - 确认客户端设置为 **"全局代理"** 模式
   - 或确认规则中包含要访问的网站

### 9.2 速度问题

#### 问题：速度慢

**可能原因**：
- 亲友带宽小
- 线路绕路
- 服务器性能不足

**排查步骤**：

1. **测试亲友带宽**
   - 让亲友访问 https://www.speedtest.net/
   - 记录上行/下行带宽

2. **测试线路质量**
   ```powershell
   # 测试延迟
   ping 亲友IP
   
   # 测试路由
   tracert 亲友IP
   ```

3. **优化建议**
   - 更换端口（避开443，试试8443、2053等）
   - 更换时间段（避开高峰）
   - 更换协议（试试Hysteria2，UDP协议更快）

#### 问题：晚高峰卡顿

**可能原因**：
- 国际出口拥堵
- ISP限速

**优化建议**：
- 使用优化线路的VPS（CN2 GIA等）
- 使用拥塞控制算法（BBR）
- 调整使用时间

### 9.3 稳定性问题

#### 问题：频繁断线

**可能原因**：
- 电脑休眠
- 网络不稳定
- IP变化

**排查步骤**：

1. **检查电源设置**
   - 确认电脑不会自动休眠

2. **检查网络稳定性**
   ```powershell
   # 持续ping测试
   ping -t 亲友IP
   ```

3. **检查IP是否变化**
   - 对比当前IP和之前的IP
   - 配置DDNS

#### 问题：面板无法访问

**可能原因**：
- 面板服务停止
- 端口被占用
- 配置文件损坏

**排查步骤**：

1. **检查面板进程**
   ```powershell
   # Windows
   tasklist | findstr x-ui
   
   # Linux
   ps aux | grep x-ui
   ```

2. **检查端口占用**
   ```powershell
   # Windows
   netstat -ano | findstr :54321
   
   # Linux
   netstat -tlnp | grep 54321
   ```

3. **重启面板**
   ```powershell
   # Windows
   # 关闭x-ui进程，重新运行x-ui.exe
   
   # Linux
   systemctl restart x-ui
   ```

### 9.4 常见错误代码

| 错误代码 | 含义 | 解决方案 |
|---------|------|---------|
| `connection refused` | 连接被拒绝 | 检查端口是否开放、服务是否运行 |
| `connection timeout` | 连接超时 | 检查网络、防火墙、端口转发 |
| `TLS handshake error` | TLS握手失败 | 检查Reality参数、时间同步 |
| `EOF` | 连接意外关闭 | 检查UUID、协议配置 |
| `403 Forbidden` | 访问被拒绝 | 检查IP是否被封、更换IP |

---

## 十、成本估算

### 10.1 方案A：直连方案（有公网IP）

| 项目 | 成本 | 备注 |
|------|------|------|
| 硬件 | 0元 | 使用亲友现有电脑 |
| 软件 | 0元 | 全部开源免费 |
| 网络 | 0元 | 使用亲友现有宽带 |
| **总计** | **0元** | |

### 10.2 方案B：VPS中转方案（无公网IP）

| 项目 | 成本 | 备注 |
|------|------|------|
| 硬件 | 0元 | 使用亲友现有电脑 |
| VPS | $3-5/月 | RackNerd等便宜商家 |
| 软件 | 0元 | 全部开源免费 |
| **总计** | **$3-5/月** | 约¥20-35/月 |

### 10.3 方案C：Cloudflare Tunnel（无公网IP）

| 项目 | 成本 | 备注 |
|------|------|------|
| 硬件 | 0元 | 使用亲友现有电脑 |
| 域名 | 0-10美元/年 | 可用免费域名 |
| Cloudflare | 0元 | 免费套餐够用 |
| 软件 | 0元 | 全部开源免费 |
| **总计** | **0-10美元/年** | |

### 10.4 专用设备方案

| 设备 | 成本 | 备注 |
|------|------|------|
| 树莓派4B 2GB套装 | ¥400-600 | 含SD卡、电源、外壳 |
| 迷你PC | ¥600-1500 | 性能更强 |
| VPS（如需要） | $3-5/月 | 无公网IP时需要 |

---

## 附录A：协议对比

### A.1 常见协议对比

| 协议 | 安全性 | 速度 | 伪装性 | 部署难度 | 推荐度 |
|------|--------|------|--------|---------|--------|
| **VLESS+Reality** | ★★★★★ | ★★★★ | ★★★★★ | 低 | 首选 |
| **VLESS+XTLS-Vision** | ★★★★★ | ★★★★★ | ★★★★ | 中 | 次选 |
| **VMess+WS+TLS** | ★★★★ | ★★★ | ★★★★ | 高 | 备选 |
| **Trojan** | ★★★★ | ★★★★ | ★★★ | 中 | 可用 |
| **Hysteria2** | ★★★★ | ★★★★★ | ★★★★ | 中 | 推荐 |
| **Shadowsocks** | ★★★ | ★★★★ | ★★ | 低 | 不推荐 |

### A.2 Reality协议详解

**优势**：
- 不需要域名
- 不需要TLS证书
- 伪装成正常HTTPS流量
- 部署简单

**原理**：
- 使用x25519密钥对进行身份验证
- 借用真实网站的TLS指纹
- 非授权请求会被转发到伪装网站

**推荐伪装目标**：
- `www.microsoft.com:443`
- `www.apple.com:443`
- `www.cloudflare.com:443`
- `learn.microsoft.com:443`

**不推荐**：
- 中文网站
- 有地域限制的域名
- 个人博客

### A.3 Hysteria2协议

**优势**：
- 基于QUIC（UDP），速度更快
- 适合高延迟网络
- 抗丢包能力强

**劣势**：
- 需要域名和证书（或自签证书）
- 部分网络环境可能封锁UDP

**适用场景**：
- 对速度要求高
- 网络延迟大
- 丢包率高

---

## 附录B：常见问题FAQ

### B.1 基础问题

**Q1：为什么不用机场？**

A：机场的优点是简单，但有几个问题：
- IP共享，容易被封
- 节点质量不可控
- 晚高峰拥堵
- 可能跑路

自建节点的好处是：
- 独享IP，更干净
- 完全可控
- 长期稳定
- 成本更低

**Q2：需要编程基础吗？**

A：不需要。按照本指南操作，只需要会：
- 复制粘贴命令
- 浏览器操作
- 基本的文件管理

**Q3：会影响亲友的正常上网吗？**

A：影响很小：
- 代理服务占用资源很少
- 不会影响亲友的正常网络使用
- 可以设置流量限制

**Q4：亲友需要懂技术吗？**

A：不需要。你需要：
- 远程指导亲友安装软件
- 帮助配置路由器
- 之后亲友只需要保持电脑开机

### B.2 技术问题

**Q5：为什么不直接用VPN？**

A：
- VPN通常使用数据中心IP，容易被识别
- 自建代理使用住宅IP，更隐蔽
- 协议更灵活，伪装性更好

**Q6：端口443被占用怎么办？**

A：
```powershell
# 检查谁在占用443端口
netstat -ano | findstr :443

# 常见占用者：
# - IIS：停止World Wide Web Publishing Service
# - Nginx：停止Nginx服务
# - Skype：在设置中关闭使用443端口

# 或者换用其他端口：8443、2053、2083、2096
```

**Q7：没有公网IP怎么办？**

A：三种方案：
1. 联系ISP申请公网IP（有些免费）
2. 使用VPS中转（方案B）
3. 使用Cloudflare Tunnel（方案C）

**Q8：IP被封了怎么办？**

A：
- 重启路由器（如果是动态IP）
- 联系ISP更换IP
- 更换代理端口
- 更换伪装目标网站

**Q9：如何测试代理是否正常？**

A：
```powershell
# 1. 查看出口IP
curl https://ipinfo.io

# 2. 测试延迟
ping -n 10 亲友IP

# 3. 测试速度
# 使用speedtest.net或fast.com
```

### B.3 进阶问题

**Q10：如何实现分流（国内直连，国外走代理）？**

A：使用支持规则的客户端：
- Clash Verge（Windows/macOS）
- Surge（macOS/iOS）
- Shadowrocket（iOS）

配置规则集：
- 国内IP直连
- 国外IP走代理
- 常见被墙域名走代理

**Q11：如何多设备同时使用？**

A：
- 在3x-ui面板中添加多个客户端
- 每个设备使用不同的UUID
- 可以设置每个客户端的流量限制

**Q12：如何备份配置？**

A：
```powershell
# 备份3x-ui数据库
copy C:\x-ui\x-ui.db C:\backup\x-ui-backup.db

# 备份frp配置
copy C:\frp\frpc.ini C:\backup\frpc-backup.ini

# 导出节点链接
# 在面板中复制节点链接，保存到文本文件
```

---

## 附录C：参考资源

### C.1 官方资源

| 资源 | 链接 |
|------|------|
| 3x-ui GitHub | https://github.com/MHSanaei/3x-ui |
| Xray-core GitHub | https://github.com/XTLS/Xray-core |
| v2rayN GitHub | https://github.com/2dust/v2rayN |
| Clash Verge GitHub | https://github.com/clash-verge-rev/clash-verge-rev |
| frp GitHub | https://github.com/fatedier/frp |

### C.2 学习资源

| 资源 | 链接 |
|------|------|
| Xray 官方文档 | https://xtls.github.io/ |
| VLESS Reality 详解 | https://github.com/XTLS/Xray-core/discussions/1292 |
| Clash 配置文档 | https://wiki.metacubex.one/ |

### C.3 客户端下载

| 客户端 | 平台 | 下载地址 |
|--------|------|---------|
| v2rayN | Windows | https://github.com/2dust/v2rayN/releases |
| v2rayNG | Android | https://github.com/2dust/v2rayNG/releases |
| Clash Verge | Windows/macOS/Linux | https://github.com/clash-verge-rev/clash-verge-rev/releases |
| Shadowrocket | iOS | App Store（需外区账号） |
| Hiddify | 全平台 | https://github.com/hiddify/hiddify-app/releases |

### C.4 免费DDNS服务

| 服务 | 链接 | 特点 |
|------|------|------|
| No-IP | https://www.noip.com/ | 免费，需每月确认 |
| DuckDNS | https://www.duckdns.org/ | 完全免费 |
| Dynu | https://www.dynu.com/ | 免费，功能丰富 |
| Cloudflare | https://www.cloudflare.com/ | 需要域名 |

### C.5 VPS商家

| 商家 | 地区 | 价格 | 特点 |
|------|------|------|------|
| RackNerd | 美国 | $10-20/年 | 便宜，黑五促销 |
| Bandwagon Host | 美国 | $50-100/年 | CN2 GIA优化 |
| DMIT | 美国/香港 | $40-80/年 | 优化线路 |
| Vultr | 全球 | $5/月起 | 按小时计费 |
| Hetzner | 欧洲 | €3-5/月 | 性价比高 |
| Conoha | 日本 | ¥900/月起 | 日本优化 |

---

## 附录D：快速参考卡片

### D.1 搭建流程速查

```
1. 评估亲友网络环境
   ↓
2. 确认是否有公网IP
   ↓
3. 选择方案（A/B/C）
   ↓
4. 亲友端安装3x-ui
   ↓
5. 配置VLESS Reality节点
   ↓
6. 配置路由器端口转发（方案A）
   或配置frp（方案B）
   或配置Cloudflare Tunnel（方案C）
   ↓
7. 获取节点链接
   ↓
8. 本地客户端配置
   ↓
9. 测试连接
   ↓
10. 优化稳定性（DDNS、防休眠等）
```

### D.2 常用命令速查

**Windows**：
```powershell
# 查看IP
ipconfig
curl ifconfig.me

# 测试端口
Test-NetConnection -ComputerName IP -Port 443

# 查看端口占用
netstat -ano | findstr :443

# 电源设置
powercfg -change -standby-timeout-ac 0
```

**Linux**：
```bash
# 查看IP
ip addr
curl ifconfig.me

# 测试端口
nc -zv IP 443

# 查看端口占用
netstat -tlnp | grep 443
ss -tlnp | grep 443

# 防火墙
ufw status
ufw allow 443/tcp
```

### D.3 故障排查速查

| 问题 | 第一步检查 |
|------|-----------|
| 连接超时 | 端口是否开放？防火墙？ |
| TLS握手失败 | 参数是否一致？时间同步？ |
| 速度慢 | 带宽够吗？线路绕路？ |
| 频繁断线 | 电脑休眠？网络稳定？IP变化？ |
| 面板打不开 | 服务运行？端口被占？ |

---

> **文档完成**  
> 如有问题，请参考故障排查章节或查阅参考资源。  
> 祝搭建顺利！
