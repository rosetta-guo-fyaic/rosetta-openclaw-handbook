

> 记录当前活跃技能的 name 和 description，便于统一管理触发策略

## Linear 相关技能

| Skill Name           | Description                                                                                                                                                                                                             |
| -------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| linear-issue-creator | 自动记录工作：自动生成 Linear issue。触发时机：(1) 用户说"好了"、"完成"、"记一下"、"OK"、"done"等结束语，(2) 完成有意义的任务后自动记录，(3) Session结束前检查未记录工作                                                                                                            |
| linear-daily-recap   | 日报：基于 Linear issues 生成结构化日报 - 三层逻辑梳理（完整性→项目进度→综合分析）                                                                                                                                                                     |
| linear-weekly-recap  | Generate weekly Linear issue recaps with structured format. Use when creating weekly Friday summaries of Linear activity. Supports a two-phase workflow: auto-generate draft → AI review and refinement → final output. |

## 文档化技能

| Skill Name | Description | 触发策略 |
|-----------|-------------|---------|
| md-note-while-chat | 强制技术方案文档化 - 每轮技术讨论必须写 Obsidian md，包含完整的文档管理规范 | **强制**：每次技术讨论自动触发 |
| obsidian-file-opener | 正确打开 Obsidian 文件的操作规范。关键要点：使用 PowerShell 执行 obsidian:// URI 协议或 obsidian CLI 命令，路径需要 URL 编码（空格→%20），绝对禁止用 `explorer` 打开 md 文件（会走默认程序而非 Obsidian） | 用户要求"用 Obsidian 打开文件"、"帮我打开 md 文件" |

## 上下文管理技能

| Skill Name | Description | 触发策略 |
|-----------|-------------|---------|
| fuyo-axia-context | 弗忧阿呷(Fuyo-Axia)AI总助产品第一阶段上下文 | 涉及弗忧阿呷产品讨论时 |
| my-memory | 用户级共享记忆 - 跨会话、跨客户端的持久化上下文 | 需要读取/写入用户记忆时 |

## 通信技能

| Skill Name | Description | 触发策略 |
|-----------|-------------|---------|
| openclaw-comm | Bidirectional communication with OpenClaw AI assistant. Send messages, view replies, and check conversation history. Trigger scenarios: "send message to openclaw", "talk to openclaw", "ask openclaw", "给openclaw发消息", "view openclaw chat history", "openclaw conversation", "openclaw聊天记录", "check openclaw status", "is openclaw online", "openclaw在吗", Also triggers for user's custom AI assistant name (e.g., "lobster", "龙虾" if configured) | 用户提到与 OpenClaw/龙虾 通信时 |

## 其他技能

| Skill Name | Description | 触发策略 |
|-----------|-------------|---------|
| skill-creator | Guide for creating effective skills. This skill should be used when users want to create a new skill (or update an existing skill) that extends Kimi's capabilities with specialized knowledge, workflows, or tool integrations. | 用户要创建或更新 skill 时 |
| obsidian-kanban | Manage Obsidian Kanban boards via notesmd-cli | 用户要求管理 Kanban 时 |
| ob-skill-sync | Obsidian文档与Kimi Skill同步工作流 | 需要同步 skill 和文档时 |

---

## 触发策略优化记录

### 2026-03-03: linear-issue-creator 高敏感化

**改动**:
- 原: `description: 自动记录工作到 Linear issue`
- 新: `description: 自动记录工作到 Linear issue。触发时机：(1) 用户说"好了"、"完成"、"记一下"、"OK"、"done"等结束语，(2) 完成有意义的任务后自动记录，(3) Session结束前检查未记录工作，(4) 任何涉及"记录"、"linear"、"issue"、"创建"的词汇`

**目的**: 实现"相对无感"的自动记录，扩大触发词覆盖范围
