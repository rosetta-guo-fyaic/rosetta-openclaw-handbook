

## 概述

OpenClaw 的定时任务（Cron Jobs）支持主动推送消息到 Slack/Discord 等频道，但**只有特定类型的任务支持此功能**。

---

## 任务类型对比

| sessionTarget | payload.kind | 支持 Delivery | 说明 |
|---------------|--------------|---------------|------|
| `main` | `systemEvent` | ❌ 不支持 | 在主会话中执行，用于系统级操作 |
| `isolated` | `agentTurn` | ✅ 支持 | 独立会话，结果可推送到频道 |

---

## 配置示例

### ✅ 支持推送的任务（isolated + agentTurn）

```json
{
  "id": "example-job",
  "name": "daily-report",
  "enabled": true,
  "schedule": {
    "kind": "cron",
    "expr": "0 9 * * *",
    "tz": "Asia/Shanghai"
  },
  "sessionTarget": "isolated",
  "wakeMode": "next-heartbeat",
  "payload": {
    "kind": "agentTurn",
    "message": "生成今日工作报告..."
  },
  "delivery": {
    "mode": "announce",
    "channel": "C0ADDSBNC2E"
  }
}
```

### ❌ 不支持推送的任务（main + systemEvent）

```json
{
  "id": "example-system-job",
  "name": "start-tracker",
  "enabled": true,
  "schedule": {
    "kind": "cron",
    "expr": "10 9 * * *",
    "tz": "Asia/Shanghai"
  },
  "sessionTarget": "main",
  "wakeMode": "next-heartbeat",
  "payload": {
    "kind": "systemEvent",
    "text": "启动后台进程..."
  }
  // 注意：即使添加 delivery 字段也不会生效
}
```

---

## Delivery 配置字段

| 字段 | 必填 | 说明 |
|------|------|------|
| `mode` | ✅ | `"announce"` 推送结果，`"none"` 不推送 |
| `channel` | ⭕ | Slack 频道 ID（如 `C0ADDSBNC2E`），不填则使用 `defaultTo` |
| `to` | ⭕ | 指定发送目标（格式：`slack:C0ADDSBNC2E`） |

---

## CLI 命令

### 创建支持推送的任务

```bash
openclaw cron add \
  --name "daily-greeting" \
  --schedule "0 9 * * *" \
  --tz "Asia/Shanghai" \
  --session isolated \
  --message "大家早上好！" \
  --announce \
  --channel "C0ADDSBNC2E"
```

### 修改现有任务添加推送

```bash
openclaw cron edit <job-id> \
  --announce \
  --channel "C0ADDSBNC2E"
```

---

## 常见问题

### Q: 为什么我的任务 `lastDeliveryStatus` 是 `not-requested`？

A: 检查以下几点：
1. `sessionTarget` 是否为 `"isolated"`
2. `payload.kind` 是否为 `"agentTurn"`
3. 是否配置了 `delivery` 字段

### Q: 如何获取 Slack 频道 ID？

A:
1. 在 Slack 中右键频道 → 复制链接
2. 链接格式为 `https://xxx.slack.com/archives/C0ADDSBNC2E`
3. 最后一段就是频道 ID

### Q: `main` 类型的任务如何实现推送？

A: 目前不支持。替代方案：
1. 将任务改为 `isolated` 类型
2. 在任务消息中明确指示龙虾执行完操作后主动发送消息

---

## 文档信息

- **创建日期**: 2026-02-26
- **适用版本**: OpenClaw 2026.2.24
