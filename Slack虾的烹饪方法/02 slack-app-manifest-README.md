## RoseClaw Slack Bot 配置说明

使用 Slack App Manifest 快速配置 OpenClaw 机器人。

---

## 快速开始

### 步骤 1：创建 Slack App

1. 访问 https://api.slack.com/apps
2. 点击 **Create New App**
3. 选择 **From an app manifest**
4. 选择你的 Workspace
5. 复制 [`slack-app-manifest.yaml`](T-B%20Moltbot🦞/slack-app-manifest.yaml) 的内容粘贴进去
6. 点击 **Create**

### 步骤 2：安装并获取 Token

1. 左侧菜单 → **Install to Workspace** → 允许授权
2. 复制 **Bot User OAuth Token** (`xoxb-...`)
3. 生成 App-Level Token：
   - 左侧 **Basic Information** → **App-Level Tokens** → **Generate Token and Scopes**
   - 名称填 `socket-mode`
   - 添加 scope: `connections:write`
   - 复制生成的 Token (`xapp-...`)

### 步骤 3：配置 OpenClaw

编辑 `~/.openclaw/openclaw.json`：

```json
{
  "channels": {
    "slack": {
      "mode": "socket",
      "enabled": true,
      "botToken": "xoxb-你的bot-token",
      "appToken": "xapp-你的app-token",
      "groupPolicy": "open",
      "requireMention": false,
      "ackReaction": "eyes"
    }
  }
}
```

### 步骤 4：重启 OpenClaw

```bash
openclaw gateway restart
```

---

## Manifest 功能说明

### OAuth 权限 (Scopes)

| 权限 | 用途 |
|------|------|
| `channels:history` | 读取公共频道消息 |
| `groups:history` | 读取私有频道消息 |
| `im:history` | 读取 DM 消息 |
| `mpim:history` | 读取多人 DM 消息 |
| `chat:write` | 发送消息 |
| `chat:write.public` | 发送到任意频道 |
| `chat:write.customize` | 自定义消息样式 |
| `reactions:write` | 添加 emoji reaction |
| `reactions:read` | 读取 reaction |
| `users:read` | 读取用户信息 |
| `users:read.email` | 读取用户邮箱 |
| `channels:read` | 读取频道列表 |
| `groups:read` | 读取私有频道列表 |
| `team:read` | 读取团队信息 |
| `files:read` | 读取上传的文件 |
| `files:write` | 上传文件/图片 |
| `channels:manage` | 管理频道 |
| `groups:manage` | 管理私有频道 |

### 事件订阅 (Events)

| 事件 | 触发时机 |
|------|----------|
| `message.channels` | 公共频道有新消息 |
| `message.groups` | 私有频道有新消息 |
| `message.im` | 收到 DM |
| `message.mpim` | 收到多人 DM |
| `app_mention` | 机器人被 @提及 |

---

## OpenClaw 配置项

在 `openclaw.json` 的 `channels.slack` 中配置：

| 配置项 | 默认值 | 说明 |
|--------|--------|------|
| `requireMention` | `true` | `false` = 不需要 @ 也能响应 |
| `ackReaction` | `"👀"` | 收到消息时的 reaction（Slack 用 shortcode 如 `"eyes"`） |
| `groupPolicy` | `"open"` | `"open"` = 允许所有频道；`"disabled"` = 禁用频道消息 |
| `streaming` | `"partial"` | `"off"` = 关闭流式预览（避免消息重复） |
| `nativeStreaming` | `true` | Slack 原生流式 API |
| `historyLimit` | `100` | 频道历史消息数量 |
| `allowBots` | `false` | 是否响应其他机器人的消息 |

### 完整配置示例

```json
{
  "channels": {
    "slack": {
      "mode": "socket",
      "webhookPath": "/slack/events",
      "enabled": true,
      "botToken": "xoxb-...",
      "appToken": "xapp-...",
      "userTokenReadOnly": true,
      "groupPolicy": "open",
      "requireMention": false,
      "ackReaction": "eyes",
      "streaming": "off",
      "nativeStreaming": false,
      "historyLimit": 100,
      "allowBots": false
    }
  }
}
```

---

## 常见问题

### Q: 机器人不响应消息？

检查：
1. Token 是否正确填入 `openclaw.json`
2. `requireMention` 是否设为 `false`
3. 机器人是否已加入频道（`/invite @OpenClaw`）
4. Gateway 是否已重启

### Q: 消息发送两次？

关闭流式预览：
```json
"streaming": "off",
"nativeStreaming": false
```

### Q: Reaction 报错 `invalid_name`？

Slack 使用 shortcode 而非 emoji：
```json
"ackReaction": "eyes"  // 正确 ✅
"ackReaction": "👀"    // 错误 ❌
```

### Q: 如何限制机器人只在特定频道响应？

```json
"groupPolicy": "allowlist",
"channels": {
  "C0ADDSBNC2E": {
    "enabled": true
  }
}
```

---

## 文件列表

| 文件 | 说明 |
|------|------|
| `slack-app-manifest.yaml` | Slack App 配置文件 |
| `slack-app-manifest-README.md` | 本文档 |

---

*最后更新: 2026-02-26*
