---
date: 2026-03-02
type: 机制说明
topic: Skill 同步机制
---


# 关键结论：不需要手动同步！

现在三个客户端已经通过 **Junction（目录连接）** 指向同一个物理目录，修改一处，三处自动生效。

## 机制图解

```mermaid
flowchart LR
    subgraph "物理存储（只有一个）"
        A[".shared/skills/"]
    end
    
    subgraph "三个入口（都是同一个东西）"
        B[".kimi/skills/"] --> A
        C[".claude/skills/"] --> A
        D[".openclaw/workspace/skills/"] --> A
    end
    
    style A fill:#90EE90
    style B fill:#87CEEB
    style C fill:#87CEEB
    style D fill:#87CEEB
```

## 实际效果

| 操作 | 效果 |
|------|------|
| 在 Kimi 中修改 `md-note-while-chat/SKILL.md` | Claude 和 OpenClaw **立即**看到修改 |
| 在 Claude 中创建新 skill | Kimi 和 OpenClaw **立即**可以使用 |
| 在 OpenClaw 中更新 `linear-daily-tracker` | Kimi 和 Claude **立即**看到更新 |

## 需要手动做的事情

只有以下几种情况需要手动操作：

1. **首次设置**（已完成 ✅）
   - 创建 `.shared/skills/`
   - 建立 Junction 链接

2. **新增客户端**（未来如果加入 Trae/Cursor 等）
   - 需要为新客户端创建 Junction 链接

3. **撤销统一**（如果某天想分开）
   - 删除 Junction 链接
   - 从备份恢复各客户端自己的 skills

## 常见误解

❌ **误解**："每次修改 skill 都要告诉 Kimi 去同步"

✅ **实际**：Junction 是系统级的链接，修改自动生效，**不需要**告诉任何客户端去同步

## 验证方法

你可以测试一下：

1. 在任意位置打开 `.shared/skills/md-note-while-chat/SKILL.md`
2. 修改一行内容并保存
3. 去 `.kimi/skills/md-note-while-chat/SKILL.md` 查看
4. 内容已经一样（因为是同一个文件！）

---
