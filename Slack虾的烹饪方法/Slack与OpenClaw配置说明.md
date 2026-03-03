

## 概述

Slack App 和 OpenClaw 是两个不同的配置层面，需要分别设置：

```
┌─────────────────────────────────────────────────────────────┐
│  1. Slack App Config (api.slack.com/apps)                   │
│     └── 定义 App 有什么权限 (scopes)                        │
│     └── 不存储 Token，只定义能力                            │
└─────────────────────────────────────────────────────────────┘
                              ↓ 安装后生成 Token
┌─────────────────────────────────────────────────────────────┐
│  2. OpenClaw Config (~/.openclaw/openclaw.json)             │
│     └── 存储实际的 Token 值                                 │
│     └── OpenClaw 用这些 Token 调用 Slack API                │
└─────────────────────────────────────────────────────────────┘
```

---

## 第一步：Slack App Config

**访问**: https://api.slack.com/apps

### 1.1 创建/编辑 App

1. 找到你的 App（如 RoseClaw）
2. 进入 **App Manifest** 页面
3. 粘贴 YAML 配置（定义权限）

### 1.2 关键权限配置

```yaml
oauth_config:
  scopes:
    bot:
      - chat:write           # 发送消息
      - channels:history     # 读取频道消息
      - canvases:write       # 创建 Canvas（需要 User Token 配合）
      # ... 其他权限
    user:
      - canvases:write       # 创建 Canvas（必需）
      - canvases:read        # 读取 Canvas
      # ... 其他权限
```

### 1.3 安装到 Workspace

1. 进入 **OAuth & Permissions**
2. 点击 **Install to Workspace**
3. 授权后，页面会显示：
   - **Bot User OAuth Token** (`xoxb-...`)
   - **User OAuth Token** (`xoxp-...`)
   - **App-Level Token** (`xapp-...`，在 Basic Information 页面生成)

**注意**: 这些 Token 只显示一次，务必复制保存！

---

## 第二步：OpenClaw Config

**文件位置**: `C:\Users\ryshi\.openclaw\openclaw.json`

### 2.1 配置结构

```json
{
  "channels": {
    "slack": {
      "enabled": true,
      "mode": "socket",
      "botToken": "xoxb-你的BotToken",
      "userToken": "xoxp-你的UserToken",
      "appToken": "xapp-你的AppToken",
      "userTokenReadOnly": false,
      "requireMention": false,
      "groupPolicy": "open",
      "ackReaction": "eyes"
    }
  }
}
```

### 2.2 Token 说明

| Token | 格式 | 用途 | 获取位置 |
|-------|------|------|----------|
| **Bot Token** | `xoxb-...` | 机器人身份，发送消息、读取频道 | OAuth & Permissions → Bot User OAuth Token |
| **User Token** | `xoxp-...` | 用户身份，创建 Canvas、访问用户数据 | OAuth & Permissions → User OAuth Token |
| **App Token** | `xapp-...` | Socket Mode 连接 | Basic Information → App-Level Tokens |

### 2.3 关键配置项

| 配置项 | 说明 | 推荐值 |
|--------|------|--------|
| `userTokenReadOnly` | User Token 是否只读 | `false`（需要创建 Canvas 时必须） |
| `requireMention` | 是否需要 @机器人 才响应 | `false`（监听所有消息） |
| `groupPolicy` | 群组策略 | `open`（允许所有频道） |
| `ackReaction` | 收到消息时的反应 | `eyes`（显示 👀） |

---

## 第三步：配置示例

### 3.1 完整 Slack 配置示例

```json
{
  "channels": {
    "slack": {
      "mode": "socket",
      "webhookPath": "/slack/events",
      "enabled": true,
      "botToken": "xoxb-YOUR-BOT-TOKEN-HERE",
      "userToken": "xoxp-10455379778882-xxxxxxxxxxxxxxxxxxxxxxxx",
      "appToken": "xapp-1-xxxxxxxxxx-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
      "userTokenReadOnly": false,
      "requireMention": false,
      "groupPolicy": "open",
      "streaming": "off",
      "nativeStreaming": false,
      "ackReaction": "eyes"
    }
  }
}
```

### 3.2 创建 Canvas 的权限要求

**Slack App Config 需要:**
- `canvases:write` (user scope)
- `canvases:read` (user scope)

**OpenClaw Config 需要:**
- `userToken`: `xoxp-...`
- `userTokenReadOnly`: `false`

---

## 第四步：重启生效

修改 `openclaw.json` 后，需要重启 OpenClaw：

```powershell
# 停止
powershell -File kill_oc.ps1

# 启动
powershell -File start_openclaw.ps1
```

---

## 常见问题

### Q: 为什么 Slack App Config 里没有 Token 配置项？
**A**: Slack App Config 只定义权限和能力，Token 是在安装后生成的，需要手动复制到 OpenClaw 配置中。

### Q: 为什么需要 User Token？Bot Token 不够吗？
**A**: 某些操作（如创建 Canvas）需要用户身份，Bot Token 无法完成。User Token 代表你的用户身份执行操作。

### Q: `userTokenReadOnly: true` 为什么不能创建 Canvas？
**A**: 只读模式下，User Token 只能读取不能写入。创建 Canvas 是写入操作，必须设为 `false`。

### Q: Token 泄露了怎么办？
**A**: 立即到 Slack App Config → OAuth & Permissions → Revoke 相关 Token，然后重新安装生成新的 Token。

---

## 参考文档

- [Slack App Manifest 文档](https://docs.slack.dev/app-manifests/)
- [OpenClaw Slack 配置文档](https://docs.openclaw.dev/channels/slack)
- [Slack Canvas API](https://api.slack.com/reference/canvas)

---

*更新时间: 2026-02-27*
