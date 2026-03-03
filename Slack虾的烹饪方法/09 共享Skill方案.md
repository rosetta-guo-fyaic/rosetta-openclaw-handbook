

## 已自动集成的功能

### 周报生成（定时/手动）
- 自动生成周报
- 自动保存到统一记忆
- 所有渠道可见最新周报

### 自然语言调用
对 AI 说：
- `"润色周报"` → AI 读取统一记忆优化
- `"上周做了什么"` → AI 回忆周报内容

## 开发使用

```python
# Level 1: 数据共享
from skills.unified_memory import UnifiedMemory
mem = UnifiedMemory()
mem.remember('key', 'value')

# Level 2: 启动上下文
from skills.unified_memory import get_startup_context
context = get_startup_context('channel_id')

# Level 3: 对话历史
from skills.unified_memory import remember_conversation, get_conversation_context
remember_conversation('slack:xxx', 'user', '消息')
history = get_conversation_context(hours=24)
```

## 文件位置
- 记忆存储: `~/.openclaw/workspace/shared_memory/`
- 代码: `~/.openclaw/workspace/skills/unified_memory/`
