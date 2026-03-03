
## 问题描述

**症状：** 在 Slack 中发送消息给 OpenClaw 机器人，没有任何回复，也没有错误提示。

**发生时间：** 2026-02-25

---

## 诊断过程

### 1. 检查 Gateway 状态

```bash
openclaw status
```

确认：
- Gateway 运行正常（reachable）
- Slack 频道显示 `OK` 状态
- tokens 配置正确

### 2. 检查日志

```bash
openclaw logs
openclaw channels logs --channel slack
```

发现：**没有任何 Slack 消息处理相关的日志**

### 3. 运行诊断命令

```bash
openclaw doctor
```

### 4. 检查 Slack 配置

```bash
openclaw config get channels.slack
```

输出：
```json
{
  "mode": "socket",
  "webhookPath": "/slack/events",
  "enabled": true,
  "botToken": "__OPENCLAW_REDACTED__",
  "appToken": "__OPENCLAW_REDACTED__",
  "userTokenReadOnly": true,
  "groupPolicy": "allowlist",  // <-- 问题所在！
  "streaming": "partial",
  "nativeStreaming": true
}
```

---

## 根本原因

**`groupPolicy` 设置为 `"allowlist"` 但没有配置任何允许的频道/群组 ID。**

这导致所有 Slack 消息被静默过滤，机器人不会响应任何消息。

### 配置文件位置

```
~/.openclaw/openclaw.json
```

问题配置片段：
```json
{
  "channels": {
    "slack": {
      "mode": "socket",
      "enabled": true,
      "groupPolicy": "allowlist",
      // 缺少 allowlist 配置！
    }
  }
}
```

---

## 解决方案

### 方案一：开放所有频道（适合测试/个人使用）

修改 `~/.openclaw/openclaw.json`：

```json
{
  "channels": {
    "slack": {
      "groupPolicy": "open"
    }
  }
}
```

**优点：** 简单快速，所有频道都能使用机器人
**缺点：** 安全风险较高，任何频道都能触发机器人

### 方案二：配置允许列表（推荐生产环境）

修改 `~/.openclaw/openclaw.json`：

```json
{
  "channels": {
    "slack": {
      "groupPolicy": "allowlist",
      "allowlist": [
        "CXXXXXXXX",  // 频道 ID
        "DXXXXXXXX",  // 私聊 ID
        "GXXXXXXXX"   // 群组 ID
      ]
    }
  }
}
```

**获取频道 ID 的方法：**
1. 在 Slack 中右键点击频道 → 复制链接
2. 链接格式为 `https://xxx.slack.com/archives/CXXXXXXXX`
3. 最后一段就是频道 ID

### 应用配置更改

```bash
# 重启 Gateway 使配置生效
openclaw gateway stop
openclaw gateway
```

或者如果使用后台服务：
```bash
openclaw gateway restart
```

---

## 验证修复

1. 检查配置是否生效：
   ```bash
   openclaw config get channels.slack
   ```

2. 在 Slack 中 @机器人 发送测试消息

3. 查看日志确认消息被处理：
   ```bash
   openclaw logs --follow
   ```

---

## groupPolicy 选项说明

| 值 | 说明 |
|---|---|
| `open` | 允许所有频道/群组 |
| `allowlist` | 只允许配置的频道/群组 |
| `disabled` | 禁用 Slack 频道 |

---

## 相关命令速查

```bash
# 查看状态
openclaw status

# 查看配置
openclaw config get channels.slack

# 修改配置
openclaw config set channels.slack.groupPolicy "open"

# 查看日志
openclaw logs
openclaw logs --follow

# 运行诊断
openclaw doctor

# 重启 Gateway
openclaw gateway stop
openclaw gateway
```

---

## 问题二：机器人响应但返回 HTTP 404

### 症状

修复 `groupPolicy` 问题后，机器人开始响应，但返回 **HTTP 404: 404 page not found** 错误。

日志显示：
```
embedded run agent end: runId=xxx isError=true error=HTTP 404: 404 page not found
```

### 诊断

```bash
openclaw logs | grep -i "404\|error"
```

输出关键信息：
```
warn agent/embedded embedded run agent end: runId=xxx isError=true error=HTTP 404: 404 page not found
```

### 根本原因

**MiniMax API baseUrl 配置错误**，缺少 `/anthropic` 路径前缀。

#### 错误配置
```json
{
  "models": {
    "providers": {
      "minimax": {
        "baseUrl": "https://api.minimaxi.com",  // ❌ 缺少 /anthropic
        "api": "anthropic-messages"
      }
    }
  }
}
```

#### 正确配置
```json
{
  "models": {
    "providers": {
      "minimax": {
        "baseUrl": "https://api.minimaxi.com/anthropic",  // ✅ 需要加 /anthropic
        "api": "anthropic-messages"
      }
    }
  }
}
```

### MiniMax API 端点说明

| 用户类型 | Base URL | 域名特点 |
|---------|----------|----------|
| **国内用户** | `https://api.minimaxi.com/anthropic` | `minimaxi.com` (多一个 i) |
| **国际用户** | `https://api.minimax.io/anthropic` | `minimax.io` |

> ⚠️ **注意：** 两个域名的 API Key **不互通**！
> - 如果你的 API Key 以 `sk-api-` 开头，需要根据账号注册地区选择对应域名
> - 国内版 Key 用国内域名，国际版 Key 用国际域名
> - 用错域名会返回 404 错误

完整的 Anthropic 兼容 API 路径：
- 国内：`https://api.minimaxi.com/anthropic/v1/messages`
- 国际：`https://api.minimax.io/anthropic/v1/messages`

### 解决方案

1. 编辑配置文件 `~/.openclaw/openclaw.json`

2. 找到 `models.providers.minimax.baseUrl`，修改为：
   ```json
   "baseUrl": "https://api.minimaxi.com/anthropic"
   ```

3. 重启 Gateway：
   ```bash
   openclaw gateway stop
   openclaw gateway
   ```

### 验证修复

```bash
# 查看日志确认没有 404 错误
openclaw logs --follow
```

在 Slack 中发送测试消息，应该能正常收到 MiniMax 的回复。

---

## 其他可能原因

如果 `groupPolicy` 配置正确但仍无响应，检查：

1. **Slack App 权限** - 确保 Slack App 有正确的 OAuth scopes
2. **Socket Mode** - 确保 Socket Mode 已启用
3. **Bot Token** - 确认 bot token 有效且未过期
4. **网络连接** - 检查网络是否能连接到 Slack API

---

## 问题排查流程图

```
Slack 消息无响应
       │
       ▼
┌──────────────────┐
│ 检查 Gateway 状态 │──── 异常 ───→ 修复 Gateway
└────────┬─────────┘
         │ 正常
         ▼
┌──────────────────┐
│ 检查 Slack 配置   │──── tokens 无效 ───→ 重新配置 Slack App
│ groupPolicy      │
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│ groupPolicy =    │──── 是 ───→ 改为 "open" 或配置 allowlist
│ "allowlist"      │
│ 且无 allowlist?  │
└────────┬─────────┘
         │ 否
         ▼
┌──────────────────┐
│ 检查日志是否有    │──── 是 ───→ 检查 API baseUrl 配置
│ 404 错误         │
└────────┬─────────┘
         │ 否
         ▼
┌──────────────────┐
│ 检查 API 密钥     │──── 无效 ───→ 更新 API 密钥
│ 和模型配置        │
└────────┬─────────┘
         │
         ▼
     问题解决 ✅
```

---

*文档创建时间：2026-02-25*
*最后更新：2026-02-25 - 添加 HTTP 404 问题排查*
