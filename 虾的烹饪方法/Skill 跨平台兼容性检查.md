

## 问题
skill-reload 需要同时工作在 Kimi 和 Claude (Anthropic) 环境，格式是否兼容？

## 当前格式

```yaml
---
name: skill-reload
description: Skill 修改后的重载确认机制
---

# Skill 重载确认机制
...
```

## 平台兼容性

| 平台 | 格式要求 | 兼容性 |
|------|----------|--------|
| **Kimi** | YAML frontmatter + Markdown | ✅ 标准格式 |
| **Claude Code** | YAML frontmatter + Markdown | ✅ 兼容 |

## Anthropic/Claude Code Skill 规范

参考 Claude Code 官方文档：
- 文件名：`SKILL.md`
- 元数据：YAML frontmatter（name, description）
- 内容：Markdown

## 可能的差异点

### 1. 元数据字段
- Kimi 和 Claude 都支持 `name` 和 `description`
- Claude 可能额外支持 `version`, `author` 等（可选）

### 2. Mermaid 图表
- Kimi: 原生支持 mermaid 渲染
- Claude: 也支持 mermaid，但可能渲染方式不同

### 3. 链接格式
- Obsidian 链接 `[[...]]` 在两者都不直接支持
- 建议用标准 Markdown 链接

## 建议

当前格式 **应该兼容** Claude Code。但建议：

1. **检查现有 Claude skill**：对比 `.claude/skills/` 中已有文件的格式
2. **测试验证**：在 Claude Code 中实际加载测试
3. **如有差异**：以 Junction 共享为前提，取两者交集格式

## 待确认
- [ ] Claude Code skill 是否支持 mermaid?
- [ ] Claude Code 是否有特定的 YAML 字段要求？
- [ ] 现有 `.claude/skills/` 中的文件格式参考
