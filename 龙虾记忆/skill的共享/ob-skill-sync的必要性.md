

## 问题背景

- Skill 文件是**静态加载**的，对话开始后不感知 Obsidian 修改
- 需要人工触发同步，流程易遗漏

## 解决方案

将同步工作流固化为独立 skill，标准化触发方式和更新流程。

## 触发条件

```mermaid
flowchart LR
    A[用户修改Obsidian] --> B{是否关键变更?}
    B -->|是| C[触发同步]
    B -->|否| D[下次再说]
    
    C --> E[关键词触发]
    E --> E1["同步 xxx skill"]
    E --> E2["ob-sync xxx"]
    E --> E3["skill 更新"]
```

### 关键变更定义
- 里程碑/阶段变更
- 验收标准调整
- 新增/删除核心职责
- 技术栈变更

### 非关键变更
- 措辞优化
- 格式调整
- 补充示例

## 同步流程

```mermaid
sequenceDiagram
    participant U as 用户
    participant K as Kimi
    participant O as Obsidian
    participant S as Skill File
    
    U->>K: "同步 fuyo-axia skill"
    K->>O: 读取最新PRD/验收文档
    K->>K: 对比当前skill内容
    K->>U: 展示diff/变更摘要
    U->>K: "确认更新"
    K->>S: 写入更新后内容
    K->>U: "已同步，请验证"
```

## 使用示例

```
用户: 我把龙虾的Phase 2标准改了，同步一下

Kimi: 检测到变更：
  - Phase 2 准入门槛: 80分 → 85分
  - 新增交付物: 会议纪要模板
  
  确认更新 fuyo-axia-context skill? [Y/n]

用户: Y

Kimi: ✅ 已同步。变更已写入 .kimi/skills/fuyo-axia-context/SKILL.md
```

## Skill 设计

### 功能
1. 识别同步意图（关键词匹配）
2. 定位目标 skill 和对应 Obsidian 文档
3. 读取对比，生成变更摘要
4. 用户确认后执行更新
5. 可选：自动打开 Obsidian 验证

### 交互方式
- 被动：用户明确说"同步 xxx"
- 主动：对话中检测到"我刚改了..."类表述，询问是否同步

## 待决策
- [ ] 是否保留 skill 历史版本？
- [ ] 冲突处理策略（Obsidian vs Skill 都改了）
- [ ] 是否自动 commit 到 git？
