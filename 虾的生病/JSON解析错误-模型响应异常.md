![[Pasted image 20260226110245.png]]

## 症状

龙虾在处理消息时报错：

```
Unexpected non-whitespace character after JSON at position 9 (line 1 column 10)
```

## 日志记录

```
embedded run agent end: runId=5274e585... isError=true
error=Unexpected non-whitespace character after JSON at position 9 (line 1 column 10)
session=slack:channel:c0addsbnc2e
```

时间：2026-02-26 10:57:26 (GMT+8)

## 原因分析

**MiniMax-M2.5 模型偶发性返回格式不正确的 JSON 响应**

当前配置：
- 模型：`minimax/MiniMax-M2.5`
- API：`https://api.minimaxi.com/anthropic` (Anthropic 兼容层)

可能原因：
1. MiniMax 模型在工具调用时返回格式不正确
2. 第三方 API 兼容层解析问题

## 解决方案

### 当前状态
- 偶发问题，暂不需修改
- 龙虾会自动恢复

### 如果频繁出现

**方案 1：切换模型**

```json
{
  "agents": {
    "defaults": {
      "model": {
        "primary": "zai/glm-4.7"
      }
    }
  }
}
```

**方案 2：配置重试（OpenClaw 可能已内置）**

## 监控建议

观察日志中 `non-whitespace character` 错误出现频率：
- 偶发（< 1/天）：可忽略
- 频繁（> 3/天）：考虑切换模型

---

- **发现日期**: 2026-02-26
- **状态**: 偶发，暂不处理
- **适用版本**: OpenClaw 2026.2.24
