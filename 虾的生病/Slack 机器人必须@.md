
## 原因分析

OpenClaw 默认配置下，在 Slack **频道/群组** 中需要 **@ 提及** 机器人才会触发响应。

### 触发规则

| 场景 | 默认行为 | 说明 |
|-----|---------|------|
| **频道/群组** | 需要 `@机器人名` | 避免机器人响应所有消息造成干扰 |
| **私聊 (DM)** | 直接发消息即可 | 私聊默认响应所有消息 |

### 配置项说明

**`messages.ackReactionScope`** 控制触发行为：

| 值 | 行为 | 适用场景 |
|---|------|---------|
| `"group-mentions"` | 频道需要 @，私聊不需要 | **默认值**，适合公开频道 |
| `"all"` | 所有消息都响应 | 私有频道/小团队 |
| `"mentions-only"` | 任何地方都需要 @ | 严格控制 |

---

## 解决方案

### 方案一：正确触发（不改配置）

在频道中使用 `@机器人名`：
```
@OpenClaw 帮我查一下今天的日程
```

或者直接私聊机器人。

### 方案二：修改为自动响应所有消息

编辑 `~/.openclaw/openclaw.json`：

```json
{
  "messages": {
    "ackReactionScope": "all"
  }
}
```

修改后重启 Gateway：
```bash
openclaw gateway stop
openclaw gateway
```

---

## 注意事项

### ⚠️ 安全提醒

将 `ackReactionScope` 设为 `"all"` 时：
- 机器人会响应频道内 **所有消息**
- 在公开频道可能造成消息刷屏
- 建议配合 `groupPolicy: "allowlist"` 限制允许的频道

### 推荐配置组合

| 场景 | groupPolicy | ackReactionScope |
|-----|-------------|------------------|
| 公开社区 | `allowlist` | `group-mentions` |
| 私有团队 | `open` | `all` |
| 测试环境 | `open` | `all` |

---

## 快速诊断

```bash
# 检查当前配置
openclaw config get messages

# 检查 Slack 状态
openclaw status | grep -A 5 "Channels"
```

---

## 相关配置文件

- 主配置：`~/.openclaw/openclaw.json`
- 认证配置：`~/.openclaw/agents/main/agent/auth-profiles.json`

---

*文档创建时间：2026-02-25*
