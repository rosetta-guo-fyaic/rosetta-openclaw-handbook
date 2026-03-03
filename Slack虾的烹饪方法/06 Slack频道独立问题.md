

> OpenClaw 跨 Slack 频道协作场景指南

---

## 核心概念

OpenClaw 在 Slack 中是 **每个频道独立的会话**：
- 每个频道有自己的 `sessionId`
- 每个频道有自己的上下文/记忆
- 频道之间默认隔离

但通过 OpenClaw Gateway 和 Slack API，可以实现跨频道协作。

---

## 场景一：单向消息投递（最简单）

### 描述
频道 A 的 OpenClaw 直接向频道 B 发送消息。

### 原理
OpenClaw 调用 Slack API，以机器人身份发到任意频道。

### 示例对话

**在 #2基围虾0206 频道：**
```
用户: @OpenClaw 去 #all-in-aic 发消息说：周报已生成

OpenClaw: ✅ 已发送消息到 #all-in-aic
```

**在 #all-in-aic 频道：**
```
OpenClaw: 📢 来自 #2基围虾0206 的消息：周报已生成
```

### 技术实现
```python
# OpenClaw 内部调用 Slack API
slack.post_message(
    channel="#all-in-aic",  # 或频道ID C0xxxxxxxxx
    text="来自 #2基围虾0206 的消息：周报已生成"
)
```

### 适用场景
- 周报/日报分发到多个频道
- 重要通知广播
- 跨频道信息同步

---

## 场景二：跨频道任务触发

### 描述
在频道 A 发出指令，让频道 B 的 OpenClaw 执行特定任务。

### 原理
通过 OpenClaw Gateway 的事件系统或共享状态，触发 B 频道的 agent。

### 示例对话

**在 #2基围虾0206 频道：**
```
用户: @OpenClaw 让 #all-in-aic 的龙虾生成周报

OpenClaw: 🔄 正在通知 #all-in-aic 生成周报...
```

**在 #all-in-aic 频道：**
```
OpenClaw: 📊 收到来自 #2基围虾0206 的指令，开始生成周报...
[生成过程...]
OpenClaw: ✅ 周报生成完成！
```

### 技术实现
```python
# 方案A：通过 Gateway 内部路由
gateway.send_to_channel(
    target_channel="C0ALLINAIC",
    message="/generate_weekly_report triggered_from=#2基围虾0206"
)

# 方案B：在 B 频道发布消息，B 的 OpenClaw 识别指令
slack.post_message(
    channel="#all-in-aic",
    text="@OpenClaw /generate_weekly_report --source=#2基围虾0206"
)
```

### 适用场景
- 主频道控制多个子频道
- 跨频道协作工作流
- 分布式任务调度

---

## 场景三：双向应答（A → B → A）

### 描述
A 频道请求 B 频道执行任务，B 完成后回复 A。

### 原理
B 频道 OpenClaw 通过 DM 或 @mention 回复 A 频道。

### 示例对话

**在 #2基围虾0206 频道：**
```
用户: @OpenClaw 查询 #all-in-aic 今天的活跃issue数量

OpenClaw: 🔄 正在查询 #all-in-aic...
```

**在 #all-in-aic 频道（OpenClaw 内部执行）：**
```
[OpenClaw 查询 Linear API，获取issue数量]
```

**在 #2基围虾0206 频道（DM 或回复）：**
```
OpenClaw: 📊 #all-in-aic 今日活跃issue：12个
          其中已完成：5个 | 进行中：7个
```

### 技术实现
```python
# B 频道完成任务后，通过 Gateway 回复 A
slack.post_message(
    channel="#2基围虾0206",  # 回到源频道
    thread_ts=original_message_ts,  # 可以创建线程回复
    text="📊 #all-in-aic 查询结果：..."
)
```

### 适用场景
- 跨频道数据查询
- 分布式状态汇总
- 主控面板模式

---

## 场景四：共享记忆/上下文（有限实现）

### 描述
多个频道的 OpenClaw 共享某些信息（如周报内容）。

### 原理
**不能共享 session 记忆**，但可以共享：
- 文件系统（同一台机器上的文件）
- 数据库/缓存
- Linear/GitHub 等外部状态

### 示例

**文件共享方案：**
```
#2基围虾0206 生成周报 → 保存到 shared_weekly.md
#all-in-aic 读取 shared_weekly.md → 展示/评论
```

**外部状态共享：**
```
#2基围虾0206 更新 Linear Issue #123
#all-in-aic 读取 Linear Issue #123（看到的是最新状态）
```

### 技术实现
```python
# 保存到共享位置
with open("/shared/weekly_report.md", "w") as f:
    f.write(report_content)

# 另一个频道读取
with open("/shared/weekly_report.md", "r") as f:
    content = f.read()
```

---

## 配置方法

### 1. 获取频道 ID

在 Slack 中：
- 右键频道名 → "查看频道详情" → 底部找到频道ID
- 或使用命令：`/invite @OpenClaw` 看日志输出

### 2. 配置 OpenClaw Cron Job

```json
{
  "name": "Weekly Linear Recap - Multi-Channel",
  "schedule": "20 9 * * 5",
  "payload": {
    "kind": "agentTurn",
    "message": "生成周报并发送到多个频道"
  },
  "delivery": {
    "mode": "announce",
    "channels": ["C0ADDSBNC2E", "C0ALLINAIC"]  // 多频道投递
  }
}
```

### 3. 配置跨频道指令

在 `~/.openclaw/config.json` 中添加频道映射：
```json
{
  "slack": {
    "channel_aliases": {
      "lobster": "C0ADDSBNC2E",
      "all": "C0ALLINAIC"
    }
  }
}
```

---

## 限制与注意事项

| 限制 | 说明 |  workaround |
|------|------|-------------|
| Session 隔离 | 每个频道记忆独立 | 使用文件/数据库共享 |
| 权限问题 | OpenClaw 需要加入目标频道 | 先用 `/invite @OpenClaw` |
| 消息延迟 | 跨频道调用可能有延迟 | 异步处理，不阻塞 |
| 循环风险 | A→B→A→B 可能无限循环 | 添加 source 标记去重 |

---

## 实际配置示例

### 周报自动分发到两个频道

```json
// ~/.openclaw/cron/jobs.json
{
  "id": "weekly-recap-multi",
  "name": "Weekly Recap - Multi Channel",
  "schedule": "20 9 * * 5",
  "payload": {
    "kind": "agentTurn",
    "message": "生成周报并分发到 #2基围虾0206 和 #all-in-aic"
  },
  "action": {
    "steps": [
      {
        "type": "generate_report",
        "output": "weekly_report.md"
      },
      {
        "type": "slack_post",
        "channel": "C0ADDSBNC2E",
        "message": "📊 本周报已生成\n{report_content}"
      },
      {
        "type": "slack_post", 
        "channel": "C0ALLINAIC",
        "message": "📊 本周报已生成（来自#2基围虾0206）\n{report_content}"
      }
    ]
  }
}
```

### 自然语言触发跨频道指令

用户可以在任意频道说：
- `"@OpenClaw 广播到所有频道：会议改期到3点"`
- `"@OpenClaw 让 #all-in-aic 的龙虾查一下issue状态"`
- `"@OpenClaw 在 #2基围虾0206 生成周报，然后发到 #all-in-aic"`

---

## 总结

| 场景 | 复杂度 | 是否需要配置 |
|------|--------|-------------|
| 单向消息投递 | ⭐ 简单 | 否，直接可用 |
| 跨频道任务触发 | ⭐⭐ 中等 | 是，需配置路由 |
| 双向应答 | ⭐⭐ 中等 | 是，需记录源频道 |
| 共享记忆 | ⭐⭐⭐ 复杂 | 是，需外部存储 |

**推荐做法：**
1. 先用 **场景一（单向投递）** 满足周报分发需求
2. 如需更复杂协作，再配置 **场景二（任务触发）**
3. 避免让两个频道的 OpenClaw 互相调用形成循环
