---
date: 2026-03-02
type: 技术方案
topic: Obsidian 中查看 Skill 文件
---


## 需求

在 Obsidian 中方便地查看和管理所有 Skill 文件（`.shared/skills/`）。

## 方案

在 Obsidian Vault 根目录创建 **Junction 链接**，指向统一 Skill 目录。

```
Documents/AIC-000/
├── skills/  ←── Junction 链接到 .shared/skills/
│   ├── linear-daily-tracker/
│   │   └── SKILL.md
│   ├── md-note-while-chat/
│   │   └── SKILL.md
│   └── ...
├── T-B Moltbot🦞/
└── ...其他文件夹
```

## 为什么不用 `.skill` 文件夹？

| 选项 | 优缺点 |
|------|--------|
| `skills/` | ✅ 直观可见 ✅ Obsidian 正常索引 ✅ 符合命名习惯 |
| `.skills/` | ❌ 隐藏文件夹 ❌ 需要显示隐藏文件才能看到 ❌ 不必要的麻烦 |

## 实施步骤

```powershell
# 在 Obsidian Vault 根目录创建 Junction
cmd /c mklink /J "C:\Users\ryshi\Documents\AIC-000\skills" "C:\Users\ryshi\.shared\skills"
```

## 效果

- Obsidian 中直接看到 `skills` 文件夹
- 点击任意 `SKILL.md` 即可查看/编辑
- 修改自动同步到所有客户端（Kimi/Claude/OpenClaw）

## 注意事项

- 不要在 Obsidian 中直接删除 skill 文件夹（会同步删除源文件）
- 可以安全地编辑 SKILL.md 内容

# Skill 重载机制（非同步）

## 关键理解

Junction 已经解决了**文件层面**的同步：
```
.shared/skills/  ←── Junction ──→  .kimi/skills/
     ↑                                     ↑
  物理存储                            虚拟入口（同一个文件）
```

**但问题在内存层面**：
- Kimi 在**对话开始时**将 skill 加载到内存
- 对话过程中，skill 内容**不会**自动刷新
- 即使 `.kimi/skills/` 里的文件变了，当前对话仍用旧版本

## 真正需要解决的问题

### 场景
1. 用户在 Obsidian 修改 skill（通过 Junction 自动到 `.shared/skills/`）
2. 用户想让**当前对话**中的 Kimi 使用新版本 skill
3. 或者用户想确认"我改好了，下轮对话会生效"

### 方案对比

| 方案 | 描述 | 复杂度 |
|------|------|--------|
| A | 告诉用户"重启对话即可" | 低 |
| B | 提供 `/reload-skills` 命令重新加载 | 中 |
| C | 自动检测文件变更并提示 | 高 |

## 推荐：方案A + 确认机制

```
用户：我改好 skill 了

Kimi：收到。由于 Junction 机制：
  ✅ 文件已同步到 .kimi/skills/（同一物理文件）
  ⏳ 新内容将在【下轮对话】生效
  
  现在需要我做什么吗？
  [1] 结束当前对话，立即开始新对话
  [2] 继续当前对话（下轮自动用新版）
  [3] 展示变更摘要（我读取新版对比）
```

## Skill 设计修正

名称：`skill-reload`（而非 sync）

功能：
1. 确认 Junction 文件已更新
2. 告知用户下轮对话生效
3. 可选：读取新旧版本生成 diff
4. 可选：主动结束对话提示重启

## 触发词

- "我改好 skill 了"
- "skill 更新了"
- "重新加载 skill"
- "/reload"
