

## 症状

龙虾在 Slack 频道中回复时，同一条消息会发送两次：

```
[10:36 AM] 早上好！🦞 新的一天有啥需要的？
[10:36 AM] 早上好！🦞 新的一天有啥需要的？
```

## 原因

**Streaming 模式冲突**：`streaming: "partial"` + `nativeStreaming: true` 组合导致消息被发送两次：
1. 第一次：流式预览消息
2. 第二次：最终完成消息

## 解决方案

关闭流式预览功能：

```json
{
  "channels": {
    "slack": {
      "streaming": "off",
      "nativeStreaming": false
    }
  }
}
```

## 配置说明

| streaming 值 | 效果 |
|--------------|------|
| `"off"` | 关闭流式预览，消息完成后一次性发送 |
| `"partial"` | 实时更新预览消息 |
| `"block"` | 分块追加更新 |
| `"progress"` | 显示进度状态 |

| nativeStreaming | 效果 |
|-----------------|------|
| `true` | 使用 Slack 原生 `chat.startStream` API |
| `false` | 不使用原生流式 API |

## 备注

如果需要流式打字机效果，可以尝试以下组合（需测试）：
- `streaming: "partial"` + `nativeStreaming: false`
- `streaming: "off"` + `nativeStreaming: true`

---

- **解决日期**: 2026-02-26
- **适用版本**: OpenClaw 2026.2.24
