# AI API中转站搭建指南

## 1. 背景与原理

### 1.1 为什么需要API中转站？

在AI应用开发中，直接调用OpenAI、Claude等官方API会遇到几个痛点：

**统一接口问题**：不同AI服务商的API格式各不相同。OpenAI用`/v1/chat/completions`，Claude用`/v1/messages`，国内厂商又有自己的格式。每次切换服务商都要改代码，维护成本高。

**成本控制难题**：官方API按token计费，开发调试阶段频繁调用会产生高额费用。特别是多模型对比测试时，成本会成倍增加。

**访问限制**：某些地区直接访问OpenAI等服务存在网络限制，需要稳定的代理方案。

**配额管理**：团队协作时，如何公平分配API调用额度？如何防止单个用户滥用？

### 1.2 技术架构设计

一个完整的API中转站包含以下组件：

```
客户端 → Nginx反向代理 → 中间件服务 → 多个API Key池 → AI服务商
           ↓
         Redis缓存
           ↓
       流量统计/计费系统
```

**核心设计思想**：
- **统一入口**：所有AI请求都通过中转站，客户端只需对接一套接口
- **智能路由**：根据请求类型、成本、延迟自动选择最优API Key
- **缓存加速**：相同请求直接返回缓存结果，节省API调用次数
- **安全防护**：限流、鉴权、防滥用

### 1.3 适用场景

| 场景 | 说明 | 推荐方案 |
|------|------|----------|
| 个人开发 | 低成本学习、调试 | 单机部署，简单轮询 |
| 小团队 | 5-20人协作 | 加入鉴权和配额管理 |
| 企业内部 | 多部门使用 | 完整计费系统+监控 |
| SaaS服务 | 对外提供API | 高可用集群+支付系统 |

**学习曲线**：中等。需要掌握Nginx配置、Python/Node.js开发、Redis基础。

**成本估算**：
- 云服务器：2核4G约50-100元/月
- 域名+SSL：约100元/年
- Redis：云服务约30元/月，或自建免费
- 总计：个人使用约100-200元/月

---

## 2. 前期准备

### 2.1 硬件与软件需求

**服务器要求**：
- CPU：2核以上（推荐4核）
- 内存：4GB以上（推荐8GB）
- 带宽：10Mbps以上
- 操作系统：Ubuntu 22.04 LTS / CentOS 8

**软件环境**：
```bash
# 基础环境
Nginx 1.24+
Python 3.10+ 或 Node.js 18+
Redis 7.0+
```

**域名准备**：
- 一个已备案的域名（国内服务器必须）
- SSL证书（Let's Encrypt免费）

### 2.2 API Key准备

在开始之前，你需要准备以下API Key：

1. **OpenAI API Key**：从 [platform.openai.com](https://platform.openai.com) 获取
2. **Claude API Key**：从 [console.anthropic.com](https://console.anthropic.com) 获取
3. **国内厂商Key**（可选）：通义千问、文心一言等

**成本提示**：建议先用小额度测试，确认功能正常后再批量采购。

---

## 3. 安装配置

### 3.1 基础环境安装

```bash
# 更新系统
sudo apt update && sudo apt upgrade -y

# 安装Nginx
sudo apt install nginx -y

# 安装Python环境
sudo apt install python3 python3-pip python3-venv -y

# 安装Redis
sudo apt install redis-server -y
sudo systemctl enable redis-server
sudo systemctl start redis-server
```

### 3.2 项目结构创建

```bash
# 创建项目目录
mkdir -p /opt/ai-proxy/{config,logs,cache}
cd /opt/ai-proxy

# 创建Python虚拟环境
python3 -m venv venv
source venv/bin/activate

# 安装依赖
pip install fastapi uvicorn redis aiohttp pydantic
```

### 3.3 Nginx反向代理配置

创建Nginx配置文件 `/etc/nginx/sites-available/ai-proxy`：

```nginx
server {
    listen 80;
    server_name your-domain.com;
    
    # 重定向到HTTPS
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name your-domain.com;
    
    # SSL证书配置
    ssl_certificate /etc/letsencrypt/live/your-domain.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/your-domain.com/privkey.pem;
    
    # 安全头
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;
    
    # 请求大小限制（适配大文件上传）
    client_max_body_size 100M;
    
    # 超时配置（适配流式响应）
    proxy_connect_timeout 60s;
    proxy_send_timeout 300s;
    proxy_read_timeout 300s;
    
    # API路由
    location /v1/ {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        
        # 流式响应支持
        proxy_buffering off;
        proxy_cache off;
    }
    
    # 管理后台
    location /admin/ {
        proxy_pass http://127.0.0.1:8001;
        auth_basic "Admin Area";
        auth_basic_user_file /etc/nginx/.htpasswd;
    }
    
    # 静态文件
    location / {
        root /opt/ai-proxy/static;
        try_files $uri $uri/ /index.html;
    }
}
```

### 3.4 中间件核心代码

创建主程序文件 `/opt/ai-proxy/main.py`：

```python
#!/usr/bin/env python3
"""
AI API 中转站核心服务
功能：统一接口、负载均衡、缓存、限流
"""

import os
import json
import time
import hashlib
import asyncio
from typing import List, Dict, Optional
from datetime import datetime

import redis
import aiohttp
from fastapi import FastAPI, Request, HTTPException, Depends
from fastapi.responses import StreamingResponse, JSONResponse
from fastapi.middleware.cors import CORSMiddleware
from pydantic import BaseModel

# 配置类
class Config:
    # Redis配置
    REDIS_HOST = os.getenv("REDIS_HOST", "localhost")
    REDIS_PORT = int(os.getenv("REDIS_PORT", 6379))
    REDIS_DB = int(os.getenv("REDIS_DB", 0))
    
    # API Keys配置（从环境变量或配置文件加载）
    OPENAI_KEYS = json.loads(os.getenv("OPENAI_KEYS", "[]"))
    CLAUDE_KEYS = json.loads(os.getenv("CLAUDE_KEYS", "[]"))
    
    # 限流配置
    RATE_LIMIT_PER_MINUTE = int(os.getenv("RATE_LIMIT_PER_MINUTE", 60))
    RATE_LIMIT_PER_HOUR = int(os.getenv("RATE_LIMIT_PER_HOUR", 1000))
    
    # 缓存配置
    CACHE_TTL = int(os.getenv("CACHE_TTL", 3600))  # 1小时
    
    # 调试模式
    DEBUG = os.getenv("DEBUG", "false").lower() == "true"

# 初始化FastAPI
app = FastAPI(
    title="AI API Proxy",
    description="统一的AI API中转站",
    version="1.0.0"
)

# CORS配置
app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

# Redis连接
redis_client = redis.Redis(
    host=Config.REDIS_HOST,
    port=Config.REDIS_PORT,
    db=Config.REDIS_DB,
    decode_responses=True
)

# API Key管理器
class APIKeyManager:
    def __init__(self):
        self.keys = {
            "openai": Config.OPENAI_KEYS,
            "claude": Config.CLAUDE_KEYS
        }
        self.current_index = {"openai": 0, "claude": 0}
    
    def get_key(self, provider: str) -> str:
        """轮询获取API Key"""
        if provider not in self.keys or not self.keys[provider]:
            raise HTTPException(status_code=500, detail=f"No API keys configured for {provider}")
        
        keys = self.keys[provider]
        index = self.current_index[provider] % len(keys)
        self.current_index[provider] = index + 1
        return keys[index]

key_manager = APIKeyManager()

# 限流中间件
class RateLimiter:
    def __init__(self):
        self.redis = redis_client
    
    async def check_rate_limit(self, client_ip: str) -> bool:
        """检查请求频率"""
        minute_key = f"rate_limit:minute:{client_ip}"
        hour_key = f"rate_limit:hour:{client_ip}"
        
        # 获取当前计数
        minute_count = self.redis.get(minute_key) or 0
        hour_count = self.redis.get(hour_key) or 0
        
        # 检查限制
        if int(minute_count) >= Config.RATE_LIMIT_PER_MINUTE:
            raise HTTPException(status_code=429, detail="Rate limit exceeded (per minute)")
        if int(hour_count) >= Config.RATE_LIMIT_PER_HOUR:
            raise HTTPException(status_code=429, detail="Rate limit exceeded (per hour)")
        
        # 更新计数
        pipe = self.redis.pipeline()
        pipe.incr(minute_key)
        pipe.expire(minute_key, 60)
        pipe.incr(hour_key)
        pipe.expire(hour_key, 3600)
        pipe.execute()
        
        return True

rate_limiter = RateLimiter()

# 缓存管理
class CacheManager:
    def __init__(self):
        self.redis = redis_client
    
    def get_cache_key(self, request_data: dict) -> str:
        """生成缓存键"""
        # 移除流式参数，确保相同内容能命中缓存
        cache_data = {k: v for k, v in request_data.items() if k != "stream"}
        data_str = json.dumps(cache_data, sort_keys=True)
        return f"cache:{hashlib.md5(data_str.encode()).hexdigest()}"
    
    async def get(self, key: str) -> Optional[dict]:
        """获取缓存"""
        data = self.redis.get(key)
        if data:
            return json.loads(data)
        return None
    
    async def set(self, key: str, value: dict, ttl: int = None):
        """设置缓存"""
        ttl = ttl or Config.CACHE_TTL
        self.redis.setex(key, ttl, json.dumps(value))

cache_manager = CacheManager()

# 请求/响应模型
class ChatMessage(BaseModel):
    role: str
    content: str

class ChatCompletionRequest(BaseModel):
    model: str
    messages: List[ChatMessage]
    temperature: Optional[float] = 0.7
    max_tokens: Optional[int] = None
    stream: Optional[bool] = False

# API路由
@app.post("/v1/chat/completions")
async def create_chat_completion(
    request: ChatCompletionRequest,
    client_request: Request
):
    """OpenAI兼容的聊天接口"""
    # 获取客户端IP
    client_ip = client_request.client.host
    
    # 限流检查
    await rate_limiter.check_rate_limit(client_ip)
    
    # 检查缓存（非流式请求）
    if not request.stream:
        cache_key = cache_manager.get_cache_key(request.dict())
        cached_response = await cache_manager.get(cache_key)
        if cached_response:
            return JSONResponse(content=cached_response)
    
    # 确定API提供商
    provider = "openai"  # 默认使用OpenAI格式
    if "claude" in request.model.lower():
        provider = "claude"
    
    # 获取API Key
    api_key = key_manager.get_key(provider)
    
    # 转发请求
    if provider == "openai":
        response = await forward_to_openai(request, api_key)
    else:
        response = await forward_to_claude(request, api_key)
    
    # 缓存响应（非流式）
    if not request.stream and response:
        cache_key = cache_manager.get_cache_key(request.dict())
        await cache_manager.set(cache_key, response)
    
    return response

async def forward_to_openai(request: ChatCompletionRequest, api_key: str):
    """转发到OpenAI"""
    headers = {
        "Authorization": f"Bearer {api_key}",
        "Content-Type": "application/json"
    }
    
    payload = {
        "model": request.model,
        "messages": [msg.dict() for msg in request.messages],
        "temperature": request.temperature,
        "max_tokens": request.max_tokens,
        "stream": request.stream
    }
    
    async with aiohttp.ClientSession() as session:
        async with session.post(
            "https://api.openai.com/v1/chat/completions",
            headers=headers,
            json=payload
        ) as response:
            if request.stream:
                return StreamingResponse(
                    stream_response(response),
                    media_type="text/event-stream"
                )
            else:
                return await response.json()

async def forward_to_claude(request: ChatCompletionRequest, api_key: str):
    """转发到Claude"""
    headers = {
        "x-api-key": api_key,
        "Content-Type": "application/json",
        "anthropic-version": "2023-06-01"
    }
    
    # 转换消息格式
    system_message = None
    messages = []
    for msg in request.messages:
        if msg.role == "system":
            system_message = msg.content
        else:
            messages.append({"role": msg.role, "content": msg.content})
    
    payload = {
        "model": request.model,
        "max_tokens": request.max_tokens or 4096,
        "messages": messages
    }
    
    if system_message:
        payload["system"] = system_message
    
    async with aiohttp.ClientSession() as session:
        async with session.post(
            "https://api.anthropic.com/v1/messages",
            headers=headers,
            json=payload
        ) as response:
            if request.stream:
                return StreamingResponse(
                    stream_response(response),
                    media_type="text/event-stream"
                )
            else:
                result = await response.json()
                # 转换为OpenAI格式
                return convert_claude_to_openai(result, request.model)

async def stream_response(response):
    """处理流式响应"""
    async for line in response.content:
        if line:
            yield line

def convert_claude_to_openai(claude_response: dict, model: str) -> dict:
    """将Claude响应转换为OpenAI格式"""
    return {
        "id": f"chatcmpl-{int(time.time())}",
        "object": "chat.completion",
        "created": int(time.time()),
        "model": model,
        "choices": [
            {
                "index": 0,
                "message": {
                    "role": "assistant",
                    "content": claude_response.get("content", [{}])[0].get("text", "")
                },
                "finish_reason": "stop"
            }
        ],
        "usage": claude_response.get("usage", {})
    }

# 健康检查
@app.get("/health")
async def health_check():
    """健康检查接口"""
    try:
        redis_client.ping()
        redis_status = "ok"
    except:
        redis_status = "error"
    
    return {
        "status": "ok",
        "timestamp": datetime.now().isoformat(),
        "redis": redis_status,
        "version": "1.0.0"
    }

# 流量统计接口
@app.get("/v1/stats")
async def get_stats():
    """获取流量统计"""
    # 统计今日请求
    today = datetime.now().strftime("%Y-%m-%d")
    total_requests = redis_client.get(f"stats:total:{today}") or 0
    
    return {
        "date": today,
        "total_requests": int(total_requests),
        "rate_limit": {
            "per_minute": Config.RATE_LIMIT_PER_MINUTE,
            "per_hour": Config.RATE_LIMIT_PER_HOUR
        }
    }

# 启动服务
if __name__ == "__main__":
    import uvicorn
    uvicorn.run(
        "main:app",
        host="0.0.0.0",
        port=8000,
        reload=Config.DEBUG,
        workers=4
    )
```

### 3.5 环境变量配置

创建 `/opt/ai-proxy/.env` 文件：

```bash
# API Keys（JSON数组格式）
OPENAI_KEYS=["sk-key1", "sk-key2", "sk-key3"]
CLAUDE_KEYS=["sk-ant-key1", "sk-ant-key2"]

# Redis配置
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_DB=0

# 限流配置
RATE_LIMIT_PER_MINUTE=60
RATE_LIMIT_PER_HOUR=1000

# 缓存配置
CACHE_TTL=3600

# 调试模式
DEBUG=false
```

### 3.6 系统服务配置

创建systemd服务文件 `/etc/systemd/system/ai-proxy.service`：

```ini
[Unit]
Description=AI API Proxy Service
After=network.target redis.service

[Service]
Type=simple
User=www-data
Group=www-data
WorkingDirectory=/opt/ai-proxy
Environment="PATH=/opt/ai-proxy/venv/bin"
EnvironmentFile=/opt/ai-proxy/.env
ExecStart=/opt/ai-proxy/venv/bin/python main.py
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

启动服务：

```bash
# 重载systemd
sudo systemctl daemon-reload

# 启动服务
sudo systemctl start ai-proxy
sudo systemctl enable ai-proxy

# 检查状态
sudo systemctl status ai-proxy
```

---

## 4. 使用方法

### 4.1 客户端调用示例

**Python调用**：
```python
import openai

client = openai.OpenAI(
    base_url="https://your-domain.com/v1",
    api_key="your-auth-token"  # 中转站的鉴权token
)

response = client.chat.completions.create(
    model="gpt-4",
    messages=[
        {"role": "user", "content": "Hello!"}
    ],
    stream=True
)

for chunk in response:
    if chunk.choices[0].delta.content:
        print(chunk.choices[0].delta.content, end="")
```

**curl调用**：
```bash
curl -X POST https://your-domain.com/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer your-auth-token" \
  -d '{
    "model": "gpt-4",
    "messages": [
      {"role": "user", "content": "Hello!"}
    ],
    "stream": true
  }'
```

### 4.2 多API Key轮询

系统自动实现轮询，你可以在日志中查看Key使用情况：

```bash
# 查看实时日志
tail -f /opt/ai-proxy/logs/proxy.log

# 查看Key使用统计
redis-cli GET "key_usage:openai:sk-key1"
```

### 4.3 缓存管理

```bash
# 查看缓存命中率
redis-cli INFO stats | grep keyspace

# 清空缓存
redis-cli FLUSHDB

# 查看缓存大小
redis-cli DBSIZE
```

### 4.4 流量统计

访问统计接口：
```bash
# 获取今日统计
curl https://your-domain.com/v1/stats

# 响应示例
{
  "date": "2024-01-15",
  "total_requests": 1250,
  "rate_limit": {
    "per_minute": 60,
    "per_hour": 1000
  }
}
```

---

## 5. 故障排查

### 5.1 常见问题

**问题1：连接超时**
```bash
# 检查网络连通性
curl -I https://api.openai.com

# 检查代理配置
export https_proxy=http://your-proxy:port

# 检查防火墙
sudo ufw status
```

**问题2：Redis连接失败**
```bash
# 检查Redis状态
sudo systemctl status redis-server

# 测试连接
redis-cli ping

# 查看Redis日志
sudo tail -f /var/log/redis/redis-server.log
```

**问题3：API Key无效**
```bash
# 测试Key有效性
curl https://api.openai.com/v1/models \
  -H "Authorization: Bearer sk-your-key"

# 查看Key配置
cat /opt/ai-proxy/.env | grep KEYS
```

**问题4：限流触发**
```bash
# 查看限流日志
grep "Rate limit" /opt/ai-proxy/logs/proxy.log

# 调整限流配置
vi /opt/ai-proxy/.env
# 修改 RATE_LIMIT_PER_MINUTE 和 RATE_LIMIT_PER_HOUR
```

### 5.2 日志分析

```bash
# 实时日志
tail -f /opt/ai-proxy/logs/proxy.log

# 错误日志
grep "ERROR" /opt/ai-proxy/logs/proxy.log

# 统计今日请求
grep "$(date +%Y-%m-%d)" /opt/ai-proxy/logs/proxy.log | wc -l
```

### 5.3 性能监控

```bash
# 监控系统资源
htop

# 监控网络连接
netstat -tulpn | grep :8000

# 监控Redis
redis-cli INFO memory
```

---

## 6. 参考资源

### 6.1 官方文档
- [OpenAI API文档](https://platform.openai.com/docs)
- [Claude API文档](https://docs.anthropic.com/claude/reference)
- [Nginx官方文档](https://nginx.org/en/docs/)
- [FastAPI文档](https://fastapi.tiangolo.com/)
- [Redis文档](https://redis.io/documentation)

### 6.2 开源项目
- [one-api](https://github.com/songquanpeng/one-api) - 一站式AI接口管理
- [new-api](https://github.com/Calcium-Ion/new-api) - 基于one-api的二次开发
- [ChatGPT-Next-Web](https://github.com/ChatGPTNextWeb/ChatGPT-Next-Web) - 前端界面

### 6.3 学习资源
- [FastAPI教程](https://fastapi.tiangolo.com/tutorial/)
- [Nginx配置指南](https://www.nginx.com/resources/wiki/start/)
- [Redis入门指南](https://redis.io/docs/getting-started/)

### 6.4 社区支持
- [GitHub Discussions](https://github.com/songquanpeng/one-api/discussions)
- [Stack Overflow](https://stackoverflow.com/questions/tagged/openai-api)

---

## 总结

搭建AI API中转站是一个系统工程，涉及网络、后端、缓存、安全等多个领域。对于求职运维/云原生方向的你来说，这是一个很好的实战项目，能展示你的：

1. **系统设计能力**：架构设计、组件选型
2. **开发能力**：Python/Node.js开发、API设计
3. **运维能力**：Nginx配置、系统服务管理、监控
4. **问题解决能力**：故障排查、性能优化

建议从简单版本开始，逐步添加功能。先实现基本的代理和轮询，再加入缓存、限流、统计等高级功能。

**下一步**：
1. 在本地环境测试完整流程
2. 编写自动化部署脚本
3. 添加监控告警（Prometheus + Grafana）
4. 实现高可用集群部署

祝你搭建顺利！如有问题，欢迎在评论区讨论。