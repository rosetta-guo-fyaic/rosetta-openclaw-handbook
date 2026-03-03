
## 目录

1. [快速开始](#1-快速开始)
2. [系统要求](#2-系统要求)
3. [安装方式](#3-安装方式)
4. [配置指南](#4-配置指南)
5. [启动方式](#5-启动方式)
6. [守护进程设置](#6-守护进程设置)
7. [Docker部署](#7-docker部署)
8. [云平台部署](#8-云平台部署)
9. [反向代理与HTTPS](#9-反向代理与https)
10. [监控与日志](#10-监控与日志)
11. [故障排查](#11-故障排查)
12. [生产环境最佳实践](#12-生产环境最佳实践)

---

## 1. 快速开始

### 1.1 5分钟快速部署

```bash
# 1. 全局安装Clawdbot
npm install -g clawdbot@latest

# 2. 运行配置向导
clawdbot onboard

# 3. 启动Gateway
clawdbot gateway

# 4. 验证运行状态
clawdbot status
```

### 1.2 从源码部署

```bash
# 1. 克隆仓库
git clone https://github.com/clawdbot/clawdbot.git
cd clawdbot

# 2. 安装依赖
pnpm install

# 3. 构建
pnpm build
pnpm ui:build

# 4. 运行
pnpm clawdbot gateway
```

---

## 2. 系统要求

### 2.1 最低系统要求

| 组件 | 最低要求 | 推荐配置 |
|------|---------|---------|
| **操作系统** | | |
| Linux | Ubuntu 20.04+ | Ubuntu 22.04 LTS |
| macOS | macOS 12+ | macOS 14+ |
| Windows | WSL2 | Windows 11 + WSL2 |
| **CPU** | 2核 | 4核+ |
| **内存** | 2GB RAM | 4GB+ RAM |
| **存储** | 500MB 可用空间 | 2GB+ SSD |
| **网络** | 稳定的互联网连接 | 宽带连接 |

### 2.2 软件依赖

| 软件 | 版本要求 | 必需/可选 |
|------|---------|----------|
| Node.js | ≥22.12.0 | 必需 |
| pnpm | ≥10.23.0 | 推荐（源码部署） |
| Git | ≥2.0 | 必需（源码部署） |
| Docker | ≥20.10 | 可选（Docker部署） |
| FFmpeg | ≥4.0 | 可选（媒体处理） |

### 2.3 端口要求

| 端口 | 用途 | 必需 |
|------|------|------|
| 18789 | Gateway WebSocket/HTTP | 必需 |
| 18790 | Canvas渲染服务 | 可选 |
| 80/443 | HTTP/HTTPS（反向代理） | 可选 |

---

## 3. 安装方式

### 3.1 方式一：NPM全局安装（推荐）

#### 3.1.1 使用npm安装

```bash
# 安装最新稳定版
npm install -g clawdbot@latest

# 或安装特定版本
npm install -g clawdbot@2026.1.25

# 验证安装
clawdbot --version
```

#### 3.1.2 使用pnpm安装

```bash
# 安装pnpm（如果未安装）
npm install -g pnpm

# 安装Clawdbot
pnpm add -g clawdbot

# 验证安装
clawdbot --version
```

#### 3.1.3 配置环境

```bash
# 初始化配置
clawdbot doctor

# 运行配置向导
clawdbot onboard

# 启动服务
clawdbot gateway
```

### 3.2 方式二：源码安装

#### 3.2.1 克隆仓库

```bash
# 克隆主仓库
git clone https://github.com/clawdbot/clawdbot.git
cd clawdbot

# 或克隆fork
git clone https://github.com/YOUR_USERNAME/clawdbot.git
cd clawdbot
```

#### 3.2.2 安装依赖

```bash
# 安装pnpm（如果未安装）
npm install -g pnpm

# 安装项目依赖
pnpm install

# 如果遇到问题，尝试清理缓存
pnpm store prune
pnpm install --force
```

#### 3.2.3 构建项目

```bash
# 构建TypeScript
pnpm build

# 构建UI资源
pnpm ui:build

# 验证构建
pnpm check:loc  # 检查代码行数
```

#### 3.2.4 创建启动脚本

```bash
# 创建软链接（可选）
sudo ln -s $(pwd)/dist/entry.js /usr/local/bin/clawdbot
sudo chmod +x /usr/local/bin/clawdbot

# 或直接使用pnpm运行
pnpm clawdbot gateway
```

### 3.3 方式三：Docker安装

#### 3.3.1 使用Dockerfile

```bash
# 构建镜像
docker build -t clawdbot:latest .

# 运行容器
docker run -d \
  --name clawdbot \
  -p 18789:18789 \
  -v ~/.clawdbot:/app/.clawdbot \
  -v ~/clawd:/app/clawd \
  clawdbot:latest
```

#### 3.3.2 使用Docker Compose

```bash
# 启动服务
docker-compose up -d

# 查看日志
docker-compose logs -f

# 停止服务
docker-compose down
```

---

## 4. 配置指南

### 4.1 配置文件位置

Clawdbot按以下优先级查找配置文件：

1. **当前目录**: `./clawdbot.json`
2. **用户目录**: `~/.clawdbot/clawdbot.json`
3. **XDG配置目录**: `$XDG_CONFIG_HOME/clawdbot/clawdbot.json`

### 4.2 初始化配置

```bash
# 运行配置向导
clawdbot onboard

# 向导会引导你完成：
# - AI模型选择和配置
# - 消息渠道设置（WhatsApp、Telegram等）
# - 安全策略配置
# - 远程访问设置
```

### 4.3 基础配置示例

```json
{
  "$schema": "https://cdn.clawdbot.com/schemas/v1/config.json",
  "gateway": {
    "bind": "loopback",
    "port": 18789,
    "auth": {
      "mode": "token",
      "token": "your-secure-token-here"
    }
  },
  "agents": {
    "defaults": {
      "model": "anthropic/claude-sonnet-4-20250514",
      "systemPrompt": "You are a helpful AI assistant."
    }
  },
  "models": {
    "providers": {
      "anthropic": {
        "apiKey": "sk-ant-your-key-here"
      }
    }
  },
  "channels": {
    "whatsapp": {
      "enabled": false
    }
  },
  "logging": {
    "level": "info"
  }
}
```

### 4.4 AI模型配置

#### 4.4.1 Anthropic Claude

```json
{
  "models": {
    "providers": {
      "anthropic": {
        "apiKey": "sk-ant-xxxxx",
        "baseUrl": "https://api.anthropic.com"
      }
    },
    "entries": [
      {
        "id": "anthropic/claude-sonnet-4-20250514",
        "provider": "anthropic"
      }
    ]
  }
}
```

#### 4.4.2 OpenAI

```json
{
  "models": {
    "providers": {
      "openai": {
        "apiKey": "sk-xxxxx",
        "baseUrl": "https://api.openai.com/v1"
      }
    },
    "entries": [
      {
        "id": "openai/gpt-4o",
        "provider": "openai"
      }
    ]
  }
}
```

#### 4.4.3 本地模型（Ollama）

```json
{
  "models": {
    "providers": {
      "ollama": {
        "baseUrl": "http://localhost:11434"
      }
    },
    "entries": [
      {
        "id": "ollama/llama3.2",
        "provider": "ollama"
      }
    ]
  }
}
```

### 4.5 消息渠道配置

#### 4.5.1 WhatsApp

```json
{
  "channels": {
    "whatsapp": {
      "enabled": true,
      "accounts": {
        "default": {
          "enabled": true,
          "dmPolicy": "pairing",
          "allowFrom": ["*"]
        }
      }
    }
  }
}
```

#### 4.5.2 Telegram

```json
{
  "channels": {
    "telegram": {
      "enabled": true,
      "accounts": {
        "default": {
          "botToken": "123456789:ABCdefGHIjklMNOpqrsTUVwxyz",
          "enabled": true
        }
      }
    }
  }
}
```

#### 4.5.3 Discord

```json
{
  "channels": {
    "discord": {
      "enabled": true,
      "accounts": {
        "default": {
          "botToken": "your-discord-bot-token",
          "enabled": true
        }
      }
    }
  }
}
```

### 4.6 安全配置

#### 4.6.1 认证设置

```json
{
  "gateway": {
    "auth": {
      "mode": "token",
      "token": "your-secure-random-token-min-32-chars"
    }
  }
}
```

#### 4.6.2 CORS配置

```json
{
  "gateway": {
    "http": {
      "cors": {
        "enabled": true,
        "origins": ["https://yourdomain.com"]
      }
    }
  }
}
```

#### 4.6.3 速率限制

```json
{
  "gateway": {
    "rateLimit": {
      "enabled": true,
      "maxRequests": 100,
      "windowMs": 60000
    }
  }
}
```

### 4.7 高级配置

#### 4.7.1 会话管理

```json
{
  "sessions": {
    "compaction": {
      "enabled": true,
      "maxTurns": 50
    },
    "historyLimit": {
      "dm": 100,
      "group": 50
    }
  }
}
```

#### 4.7.2 工具策略

```json
{
  "agents": {
    "toolPolicy": {
      "sandbox": {
        "mode": "nonMain",
        "docker": {
          "enabled": true
        }
      }
    }
  }
}
```

---

## 5. 启动方式

### 5.1 前台启动

#### 5.1.1 基础启动

```bash
# 使用默认配置启动
clawdbot gateway

# 指定配置文件
clawdbot gateway --config /path/to/config.json

# 指定端口
clawdbot gateway --port 18889

# 详细日志
clawdbot gateway --verbose
```

#### 5.1.2 开发模式

```bash
# 开发模式（热重载）
pnpm gateway:watch

# 跳过渠道启动
CLAWDBOT_SKIP_CHANNELS=1 clawdbot gateway --dev

# 重置会话
clawdbot gateway --reset
```

### 5.2 后台启动

#### 5.2.1 使用nohup

```bash
# 后台启动
nohup clawdbot gateway > ~/.clawdbot/gateway.log 2>&1 &

# 保存进程ID
echo $! > ~/.clawdbot/gateway.pid

# 停止服务
kill $(cat ~/.clawdbot/gateway.pid)
```

#### 5.2.2 使用screen

```bash
# 创建screen会话
screen -S clawdbot

# 在screen中启动
clawdbot gateway

# 分离会话: Ctrl+A, D
# 重新连接: screen -r clawdbot
# 列出会话: screen -ls
```

#### 5.2.3 使用tmux

```bash
# 创建tmux会话
tmux new-session -d -s clawdbot 'clawdbot gateway'

# 附加到会话
tmux attach-session -t clawdbot

# 分离会话: Ctrl+B, D
# 列出会话: tmux ls
```

### 5.3 多实例启动

```bash
# 启动多个实例（不同端口）
clawdbot gateway --port 18789 --config config1.json &
clawdbot gateway --port 18790 --config config2.json &
clawdbot gateway --port 18791 --config config3.json &
```

---

## 6. 守护进程设置

### 6.1 systemd（Linux）

#### 6.1.1 创建服务文件

创建 `/etc/systemd/user/clawdbot.service`:

```ini
[Unit]
Description=Clawdbot Gateway
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
ExecStart=/usr/bin/clawdbot gateway
WorkingDirectory=%h/.clawdbot
Restart=always
RestartSec=10
Environment="NODE_ENV=production"

# 日志
StandardOutput=journal
StandardError=journal

# 资源限制
MemoryMax=2G
CPUQuota=200%

[Install]
WantedBy=default.target
```

#### 6.1.2 管理服务

```bash
# 重新加载systemd配置
systemctl --user daemon-reload

# 启用服务（开机自启）
systemctl --user enable clawdbot

# 启动服务
systemctl --user start clawdbot

# 查看状态
systemctl --user status clawdbot

# 查看日志
journalctl --user -u clawdbot -f

# 停止服务
systemctl --user stop clawdbot

# 重启服务
systemctl --user restart clawdbot
```

### 6.2 launchd（macOS）

#### 6.2.1 创建plist文件

创建 `~/Library/LaunchAgents/com.clawdbot.gateway.plist`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.clawdbot.gateway</string>

    <key>ProgramArguments</key>
    <array>
        <string>/usr/local/bin/clawdbot</string>
        <string>gateway</string>
    </array>

    <key>RunAtLoad</key>
    <true/>

    <key>KeepAlive</key>
    <true/>

    <key>WorkingDirectory</key>
    <string>/Users/YOUR_USERNAME/.clawdbot</string>

    <key>StandardOutPath</key>
    <string>/Users/YOUR_USERNAME/.clawdbot/logs/gateway.log</string>

    <key>StandardErrorPath</key>
    <string>/Users/YOUR_USERNAME/.clawdbot/logs/gateway.error.log</string>

    <key>EnvironmentVariables</key>
    <dict>
        <key>NODE_ENV</key>
        <string>production</string>
    </dict>
</dict>
</plist>
```

#### 6.2.2 管理服务

```bash
# 加载服务
launchctl load ~/Library/LaunchAgents/com.clawdbot.gateway.plist

# 启动服务
launchctl start com.clawdbot.gateway

# 查看状态
launchctl list | grep clawdbot

# 查看日志
tail -f ~/.clawdbot/logs/gateway.log

# 停止服务
launchctl stop com.clawdbot.gateway

# 卸载服务
launchctl unload ~/Library/LaunchAgents/com.clawdbot.gateway.plist
```

### 6.3 Windows服务

#### 6.3.1 使用NSSM

```powershell
# 下载NSSM: https://nssm.cc/download

# 安装服务
nssm install ClawdbotGateway "C:\Program Files\nodejs\node.exe" "C:\Users\YourName\AppData\Roaming\npm\clawdbot.cmd" gateway

# 配置服务
nssm set ClawdbotGateway AppDirectory C:\Users\YourName\.clawdbot
nssm set ClawdbotGateway AppEnvironmentExtra "NODE_ENV=production"
nssm set ClawdbotGateway AppStdout C:\Users\YourName\.clawdbot\logs\gateway.log
nssm set ClawdbotGateway AppStderr C:\Users\YourName\.clawdbot\logs\gateway.error.log

# 启动服务
nssm start ClawdbotGateway

# 停止服务
nssm stop ClawdbotGateway

# 重启服务
nssm restart ClawdbotGateway

# 删除服务
nssm remove ClawdbotGateway confirm
```

---

## 7. Docker部署

### 7.1 Dockerfile部署

#### 7.1.1 创建Dockerfile

```dockerfile
# 使用官方Node.js镜像作为基础镜像
FROM node:22-alpine

# 设置工作目录
WORKDIR /app

# 安装系统依赖
RUN apk add --no-cache \
    ffmpeg \
    graphicsmagick \
    && rm -rf /var/cache/apk/*

# 复制package.json和lock文件
COPY package.json pnpm-lock.yaml ./

# 安装pnpm
RUN npm install -g pnpm@latest

# 安装依赖
RUN pnpm install --frozen-lockfile

# 复制项目文件
COPY . .

# 构建项目
RUN pnpm build
RUN pnpm ui:build

# 创建数据目录
RUN mkdir -p /app/.clawdbot /app/clawd

# 暴露端口
EXPOSE 18789

# 设置环境变量
ENV NODE_ENV=production

# 健康检查
HEALTHCHECK --interval=30s --timeout=10s --start-period=5s --retries=3 \
  CMD node -e "require('http').get('http://localhost:18789/health', (r) => process.exit(r.statusCode === 200 ? 0 : 1))"

# 启动命令
CMD ["pnpm", "clawdbot", "gateway"]
```

#### 7.1.2 构建和运行

```bash
# 构建镜像
docker build -t clawdbot:latest .

# 运行容器
docker run -d \
  --name clawdbot \
  --restart unless-stopped \
  -p 18789:18789 \
  -v clawdbot-data:/app/.clawdbot \
  -v clawdbot-sessions:/app/clawd \
  -e TZ=Asia/Shanghai \
  clawdbot:latest

# 查看日志
docker logs -f clawdbot

# 进入容器
docker exec -it clawdbot sh

# 停止容器
docker stop clawdbot

# 启动容器
docker start clawdbot

# 删除容器
docker rm clawdbot
```

### 7.2 Docker Compose部署

#### 7.2.1 创建docker-compose.yml

```yaml
version: '3.8'

services:
  clawdbot:
    build: .
    container_name: clawdbot
    restart: unless-stopped
    ports:
      - "18789:18789"
    volumes:
      - clawdbot-data:/app/.clawdbot
      - clawdbot-sessions:/app/clawd
      - ./config:/app/config:ro
    environment:
      - NODE_ENV=production
      - TZ=Asia/Shanghai
      - CLAWDBOT_LOG_LEVEL=info
    networks:
      - clawdbot-network
    healthcheck:
      test: ["CMD", "wget", "--quiet", "--tries=1", "--spider", "http://localhost:18789/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 40s

  # 可选：反向代理
  nginx:
    image: nginx:alpine
    container_name: clawdbot-nginx
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
      - ./ssl:/etc/nginx/ssl:ro
    depends_on:
      - clawdbot
    networks:
      - clawdbot-network

volumes:
  clawdbot-data:
    driver: local
  clawdbot-sessions:
    driver: local

networks:
  clawdbot-network:
    driver: bridge
```

#### 7.2.2 管理服务

```bash
# 启动所有服务
docker-compose up -d

# 查看服务状态
docker-compose ps

# 查看日志
docker-compose logs -f clawdbot

# 重启服务
docker-compose restart clawdbot

# 停止所有服务
docker-compose down

# 停止并删除数据卷
docker-compose down -v

# 扩展服务
docker-compose up -d --scale clawdbot=3
```

### 7.3 多架构构建

```bash
# 使用buildx构建多架构镜像
docker buildx create --use
docker buildx build --platform linux/amd64,linux/arm64 -t clawdbot:latest .
```

---

## 8. 云平台部署

### 8.1 Railway部署

#### 8.1.1 准备部署

```bash
# 安装Railway CLI
npm install -g @railway/cli

# 登录
railway login

# 初始化项目
railway init

# 创建配置变量
railway variables set NODE_ENV=production
railway variables set PORT=18789
railway variables set CLAWDBOT_CONFIG=...
```

#### 8.1.2 创建railway.json

```json
{
  "$schema": "https://railway.app/railway.schema.json",
  "build": {
    "builder": "NIXPACKS"
  },
  "deploy": {
    "startCommand": "pnpm clawdbot gateway",
    "healthcheckPath": "/health",
    "healthcheckTimeout": 300,
    "restartPolicyType": "ON_FAILURE",
    "restartPolicyMaxRetries": 10
  }
}
```

#### 8.1.3 部署

```bash
# 部署到Railway
railway up

# 打开部署URL
railway domain
```

### 8.2 Render部署

#### 8.2.1 创建render.yaml

```yaml
services:
  - type: web
    name: clawdbot
    env: node
    buildCommand: pnpm build && pnpm ui:build
    startCommand: pnpm clawdbot gateway
    envVars:
      - key: NODE_ENV
        value: production
      - key: PORT
        value: 18789
    healthCheckPath: /health
```

#### 8.2.2 部署步骤

1. 将代码推送到GitHub
2. 在Render创建新Web Service
3. 连接GitHub仓库
4. Render会自动检测`render.yaml`并部署

### 8.3 Fly.io部署

#### 8.3.1 准备fly.toml

```toml
app = "your-clawdbot-app"
primary_region = "sjc"

[build]
  builder = "heroku/buildpacks:20"

[env]
  PORT = "8080"
  NODE_ENV = "production"

[http_service]
  internal_port = 8080
  force_https = true
  auto_stop_machines = true
  auto_start_machines = true
  min_machines_running = 0
  processes = ["app"]

[[http_service.checks]]
  interval = "30s"
  timeout = "10s"
  grace_period = "10s"
  method = "GET"
  path = "/health"

[[vm]]
  cpu_kind = "shared"
  cpus = 1
  memory_mb = 1024
```

#### 8.3.2 部署

```bash
# 安装Fly CLI
curl -L https://fly.io/install.sh | sh

# 登录
flyctl auth login

# 创建应用
flyctl apps create your-clawdbot-app

# 部署
flyctl deploy

# 查看日志
flyctl logs

# 打开应用
flyctl open
```

### 8.4 VPS部署

#### 8.4.1 服务器准备

```bash
# 更新系统
sudo apt update && sudo apt upgrade -y

# 安装Node.js
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash -
sudo apt install -y nodejs

# 安装pnpm
npm install -g pnpm

# 安装Clawdbot
npm install -g clawdbot

# 安装Nginx（反向代理）
sudo apt install -y nginx

# 安装证书工具
sudo apt install -y certbot python3-certbot-nginx
```

#### 8.4.2 配置防火墙

```bash
# 配置UFW防火墙
sudo ufw allow 22/tcp    # SSH
sudo ufw allow 80/tcp    # HTTP
sudo ufw allow 443/tcp   # HTTPS
sudo ufw enable
sudo ufw status
```

#### 8.4.3 设置systemd服务

参见[6.1 systemd（Linux）](#61-systemdlinux)章节。

---

## 9. 反向代理与HTTPS

### 9.1 Nginx配置

#### 9.1.1 基础配置

创建 `/etc/nginx/sites-available/clawdbot`:

```nginx
upstream clawdbot_backend {
    server 127.0.0.1:18789;
    keepalive 64;
}

server {
    listen 80;
    server_name your-domain.com;

    # 重定向到HTTPS
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name your-domain.com;

    # SSL证书
    ssl_certificate /etc/letsencrypt/live/your-domain.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/your-domain.com/privkey.pem;

    # SSL配置
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_prefer_server_ciphers on;
    ssl_ciphers 'ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256...';

    # 日志
    access_log /var/log/nginx/clawdbot-access.log;
    error_log /var/log/nginx/clawdbot-error.log;

    # WebSocket升级
    location / {
        proxy_pass http://clawdbot_backend;
        proxy_http_version 1.1;

        # WebSocket头部
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";

        # 代理头部
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # 超时设置
        proxy_connect_timeout 60s;
        proxy_send_timeout 60s;
        proxy_read_timeout 60s;
    }

    # 健康检查端点
    location /health {
        proxy_pass http://clawdbot_backend/health;
        access_log off;
    }
}
```

#### 9.1.2 启用配置

```bash
# 创建符号链接
sudo ln -s /etc/nginx/sites-available/clawdbot /etc/nginx/sites-enabled/

# 测试配置
sudo nginx -t

# 重载Nginx
sudo systemctl reload nginx
```

### 9.2 获取SSL证书

#### 9.2.1 使用Let's Encrypt

```bash
# 安装Certbot
sudo apt install certbot python3-certbot-nginx

# 获取证书（自动配置Nginx）
sudo certbot --nginx -d your-domain.com

# 测试自动续期
sudo certbot renew --dry-run
```

#### 9.2.2 手动续期

```bash
# 手动续期
sudo certbot renew

# 重载Nginx
sudo systemctl reload nginx
```

### 9.3 Cloudflare配置

#### 9.3.1 DNS设置

1. 在Cloudflare添加域名
2. 设置A记录指向服务器IP
3. 启用代理（橙色云朵）

#### 9.3.2 WebSocket支持

在Cloudflare设置中：
- Network → WebSocket → 启用
- SSL/TLS → Full模式

---

## 10. 监控与日志

### 10.1 日志配置

#### 10.1.1 日志级别

```json
{
  "logging": {
    "level": "info",
    "file": {
      "enabled": true,
      "path": "/var/log/clawdbot/gateway.log",
      "maxSize": "100M",
      "maxFiles": 10
    }
  }
}
```

#### 10.1.2 查看日志

```bash
# 查看实时日志
tail -f ~/.clawdbot/logs/gateway.log

# 查看错误日志
grep ERROR ~/.clawdbot/logs/gateway.log

# 查看最近100行
tail -n 100 ~/.clawdbot/logs/gateway.log

# systemd服务日志
journalctl -u clawdbot -f
```

### 10.2 健康检查

#### 10.2.1 HTTP健康检查

```bash
# 基础健康检查
curl http://localhost:18789/health

# 带认证的健康检查
curl -H "Authorization: Bearer your-token" \
  http://localhost:18789/health

# JSON输出
curl -s http://localhost:18789/health | jq
```

#### 10.2.2 创建监控脚本

```bash
#!/bin/bash
# monitor.sh

HEALTH_URL="http://localhost:18789/health"
TOKEN="your-token"

while true; do
  STATUS=$(curl -s -o /dev/null -w "%{http_code}" \
    -H "Authorization: Bearer $TOKEN" \
    $HEALTH_URL)

  if [ $STATUS -eq 200 ]; then
    echo "$(date): Service is healthy"
  else
    echo "$(date): Service is unhealthy (HTTP $STATUS)"
    # 发送告警
    # notify-admin "Clawdbot is down!"
  fi

  sleep 60
done
```

### 10.3 Prometheus集成

#### 10.3.1 启用指标端点

```json
{
  "gateway": {
    "metrics": {
      "enabled": true,
      "path": "/metrics"
    }
  }
}
```

#### 10.3.2 Prometheus配置

```yaml
# prometheus.yml
scrape_configs:
  - job_name: 'clawdbot'
    scrape_interval: 15s
    static_configs:
      - targets: ['localhost:18789']
    metrics_path: /metrics
```

### 10.4 Grafana仪表板

导入预配置的仪表板JSON或创建自定义仪表板监控：
- 请求数
- 响应时间
- 错误率
- 内存使用
- CPU使用

---

## 11. 故障排查

### 11.1 常见问题

#### 问题1: 端口已被占用

**错误信息**: `Error: listen EADDRINUSE: address already in use :::18789`

**解决方案**:

```bash
# 查找占用端口的进程
lsof -i :18789
# 或
netstat -tulpn | grep 18789

# 杀死进程
kill -9 <PID>

# 或使用其他端口
clawdbot gateway --port 18889
```

#### 问题2: 配置文件无效

**错误信息**: `Invalid config at ~/.clawdbot/clawdbot.json`

**解决方案**:

```bash
# 验证配置
clawdbot doctor

# 重新运行向导
clawdbot onboard

# 检查JSON语法
cat ~/.clawdbot/clawdbot.json | jq
```

#### 问题3: AI模型认证失败

**错误信息**: `Authentication failed for provider: anthropic`

**解决方案**:

```bash
# 检查API密钥
clawdbot models auth list

# 重新配置
clawdbot models auth login --provider anthropic

# 验证密钥
curl https://api.anthropic.com/v1/messages \
  -H "x-api-key: sk-ant-..." \
  -H "anthropic-version: 2023-06-01"
```

#### 问题4: 内存不足

**错误信息**: `JavaScript heap out of memory`

**解决方案**:

```bash
# 增加Node.js内存限制
export NODE_OPTIONS="--max-old-space-size=4096"
clawdbot gateway

# 或在systemd服务中设置
[Service]
Environment="NODE_OPTIONS=--max-old-space-size=4096"
```

### 11.2 调试模式

```bash
# 启用详细日志
CLAWDBOT_LOG_LEVEL=debug clawdbot gateway

# 启用原始流日志
CLAWDBOT_RAW_STREAM=1 clawdbot gateway

# 保存原始流到文件
CLAWDBOT_RAW_STREAM_PATH=/tmp/stream.log clawdbot gateway
```

### 11.3 获取诊断信息

```bash
# 运行诊断
clawdbot doctor

# 查看系统信息
clawdbot --version
node --version
npm --version

# 检查配置
clawdbot config validate

# 列出插件
clawdbot plugins list

# 检查渠道状态
clawdbot channels status
```

### 11.4 日志分析

```bash
# 查看最近的错误
grep ERROR ~/.clawdbot/logs/gateway.log | tail -20

# 查看特定时间的日志
grep "2024-01-27 10:" ~/.clawdbot/logs/gateway.log

# 统计错误类型
grep ERROR ~/.clawdbot/logs/gateway.log | awk '{print $5}' | sort | uniq -c
```

---

## 12. 生产环境最佳实践

### 12.1 安全建议

#### 12.1.1 认证和授权

```json
{
  "gateway": {
    "auth": {
      "mode": "token",
      "token": "生成一个强随机令牌（至少32字符）"
    }
  },
  "channels": {
    "whatsapp": {
      "accounts": {
        "default": {
          "dmPolicy": "pairing",
          "allowFrom": ["+8613800138000"] // 白名单
        }
      }
    }
  }
}
```

#### 12.1.2 网络安全

- 使用HTTPS（TLS 1.2+）
- 配置防火墙规则
- 限制Gateway只监听本地
- 使用反向代理处理外部请求

#### 12.1.3 密钥管理

```bash
# 使用环境变量存储敏感信息
export ANTHROPIC_API_KEY="sk-ant-..."
export OPENAI_API_KEY="sk-..."

# 或使用密钥管理服务
# - AWS Secrets Manager
# - HashiCorp Vault
# - Azure Key Vault
```

### 12.2 性能优化

#### 12.2.1 会话压缩

```json
{
  "sessions": {
    "compaction": {
      "enabled": true,
      "maxTurns": 50,
      "targetTokens": 8000
    }
  }
}
```

#### 12.2.2 连接池

```json
{
  "gateway": {
    "http": {
      "connectionPool": {
        "enabled": true,
        "maxConnections": 100
      }
    }
  }
}
```

#### 12.2.3 缓存配置

```json
{
  "cache": {
    "enabled": true,
    "ttl": 3600,
    "maxSize": 1000
  }
}
```

### 12.3 备份策略

#### 12.3.1 配置备份

```bash
#!/bin/bash
# backup.sh

DATE=$(date +%Y%m%d_%H%M%S)
BACKUP_DIR="/backup/clawdbot"

# 备份配置
mkdir -p $BACKUP_DIR
cp ~/.clawdbot/clawdbot.json $BACKUP_DIR/config_$DATE.json

# 备份会话数据
tar -czf $BACKUP_DIR/sessions_$DATE.tar.gz ~/.clawdbot/sessions

# 保留最近30天的备份
find $BACKUP_DIR -name "*.json" -mtime +30 -delete
find $BACKUP_DIR -name "*.tar.gz" -mtime +30 -delete
```

#### 12.3.2 自动化备份

```bash
# 添加到crontab
crontab -e

# 每天凌晨2点备份
0 2 * * * /path/to/backup.sh
```

### 12.4 更新和维护

#### 12.4.1 更新流程

```bash
# 1. 备份当前配置
cp ~/.clawdbot/clawdbot.json ~/.clawdbot/clawdbot.json.bak

# 2. 检查新版本
npm view clawdbot versions --json

# 3. 更新
npm update -g clawdbot@latest

# 4. 验证配置
clawdbot doctor

# 5. 重启服务
systemctl --user restart clawdbot
```

#### 12.4.2 回滚

```bash
# 回滚到旧版本
npm install -g clawdbot@previous-version

# 恢复配置
cp ~/.clawdbot/clawdbot.json.bak ~/.clawdbot/clawdbot.json

# 重启服务
systemctl --user restart clawdbot
```

### 12.5 监控告警

#### 12.5.1 设置告警

```bash
#!/bin/bash
# alert.sh

# 检查服务状态
if ! systemctl --user is-active --quiet clawdbot; then
  echo "Clawdbot service is down!" | mail -s "Alert: Clawdbot Down" admin@example.com
fi

# 检查磁盘空间
DISK_USAGE=$(df / | awk 'NR==2 {print $5}' | sed 's/%//')
if [ $DISK_USAGE -gt 80 ]; then
  echo "Disk usage is at ${DISK_USAGE}%" | mail -s "Alert: Disk Space" admin@example.com
fi
```

#### 12.5.2 集成告警服务

- PagerDuty
- Slack通知
- Telegram Bot
- Email通知

### 12.6 扩展性

#### 12.6.1 负载均衡

```nginx
upstream clawdbot_cluster {
    server 127.0.0.1:18789;
    server 127.0.0.1:18790;
    server 127.0.0.1:18791;
}
```

#### 12.6.2 分布式部署

- 使用Redis共享会话状态
- 配置多个Gateway实例
- 使用负载均衡器分发请求

---

## 附录

### A. 环境变量参考

| 变量 | 描述 | 默认值 |
|------|------|--------|
| `NODE_ENV` | 运行环境 | `production` |
| `CLAWDBOT_PORT` | Gateway端口 | `18789` |
| `CLAWDBOT_LOG_LEVEL` | 日志级别 | `info` |
| `CLAWDBOT_CONFIG_PATH` | 配置文件路径 | - |
| `CLAWDBOT_DATA_DIR` | 数据目录 | `~/.clawdbot` |
| `CLAWDBOT_RAW_STREAM` | 启用原始流日志 | `0` |
| `CLAWDBOT_SKIP_CHANNELS` | 跳过渠道加载 | `0` |

### B. 常用命令速查

```bash
# 启动和停止
clawdbot gateway              # 启动Gateway
clawdbot status               # 查看状态
clawdbot doctor               # 诊断检查

# 配置管理
clawdbot config validate      # 验证配置
clawdbot config show          # 显示配置
clawdbot onboard              # 配置向导

# 渠道管理
clawdbot channels status      # 渠道状态
clawdbot channels logout      # 登出渠道

# 模型管理
clawdbot models list          # 列出模型
clawdbot models auth list     # 列出认证
clawdbot models auth login    # 添加认证

# 插件管理
clawdbot plugins list         # 列出插件
clawdbot plugins info <id>    # 插件信息
clawdbot plugins install <pkg> # 安装插件

# 会话管理
clawdbot sessions list        # 列出会话
clawdbot sessions reset       # 重置会话
```

### C. 资源链接

- **官方文档**: https://docs.clawdbot.com
- **GitHub仓库**: https://github.com/clawdbot/clawdbot
- **Discord社区**: https://discord.gg/clawdbot
- **更新日志**: CHANGELOG.md
- **问题反馈**: https://github.com/clawdbot/clawdbot/issues

### D. 支持渠道

- **文档**: 查看项目README和docs目录
- **Discord**: 实时社区支持
- **GitHub Issues**: Bug报告和功能请求
- **邮件**: support@clawdbot.com（商业支持）

---

**版本**: v2026.1.25
**最后更新**: 2026-01-27
**维护者**: Clawdbot Team

祝你部署顺利！🚀
