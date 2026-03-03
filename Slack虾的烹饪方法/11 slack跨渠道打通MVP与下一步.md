

## MVP 当前状态

### 已完成
- `router.py`：消息队列 + 上下文注入
- `slack_adapter.py`：多频道监听 + 消息模拟
- `run.py`：启动脚本
- 文件轮询机制（MVP 临时方案）

### 代码位置
`~/.openclaw/workspace/unified_session/`

## 测试方法

### 1. 模拟消息测试
```bash
cd ~/.openclaw/workspace/unified_session
python -c "
from slack_adapter import SlackUnifiedAdapter
a = SlackUnifiedAdapter()
a.simulate_message('slack:C0ADDSBNC2E', '@ryshi', 'test')
"
```

### 2. 检查输出
- 输入文件：`slack_input/msg_*.json`
- 输出文件：`slack_output_*.txt`
- 日志：`message_log.jsonl`

## 下一步计划

```mermaid
graph LR
    A[MVP 文件轮询] --> B[接入 Slack Events API]
    B --> C[接入 OpenClaw API]
    C --> D[生产部署]
    
    style A fill:#9f9
```

| 步骤 | 工作 | 预计时间 |
|------|------|---------|
| 1 | 申请 Slack Bot Token | 10 min |
| 2 | 接入 Slack Events API | 2 h |
| 3 | 接入 OpenClaw ACP | 2 h |
| 4 | 部署运行 | 1 h |

## 关键依赖
- Slack Bot Token（需申请）
- OpenClaw ACP 接口（需确认支持）

## 时间
2026-02-28
