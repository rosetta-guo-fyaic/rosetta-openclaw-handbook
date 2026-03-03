

**日期**: 2026-02-27
**问题**: Slack 里无法 DM（私信）龙虾，只能在频道里 
**解决方案**: 修改 OpenClaw 的 `session.dmScope` 配置

---


## 根本原因

OpenClaw 的 `session.dmScope` 配置控制了 DM 的 session 隔离策略：

| 配置值                | 行为                    | 问题                    |
| ------------------ | --------------------- | --------------------- |
| `per-channel-peer` | 每个 DM 有独立的 session    | 无法读取 auth 文件，API 认证失败 |
| `main`             | 所有 DM 共享 main session | ✅ 能读取 auth，正常工作       |

默认配置是 `per-channel-peer`，导致 Slack DM 的 session 无法访问 API key。

---

## 解决方案

### 修改配置

**文件**: `~/.openclaw/openclaw.json`

```json
"session": {
  "dmScope": "main"
}
```

### 完整配置示例

```json
{
  "session": {
    "dmScope": "main",
    "sendPolicy": {
      "default": "allow",
      "rules": [
        { "action": "allow", "match": { "chatType": "direct" } },
        { "action": "allow", "match": { "chatType": "group", "channel": "slack" } }
      ]
    }
  }
}
```

---

## 效果

修改后：
- ✅ Slack DM 可以正常对话
- ✅ DM 和 WebUI 共享同一个 session（记忆互通）
- ✅ 能正确读取 MiniMax/Zai 的 API key

---

## 参考

- [OpenClaw Session Management](https://docs.openclaw.ai/concepts/session)
