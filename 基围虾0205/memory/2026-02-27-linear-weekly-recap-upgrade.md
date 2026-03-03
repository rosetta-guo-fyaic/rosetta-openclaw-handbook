# Session: 2026-02-27 18:26 GMT+8

## 任务：升级 linear-weekly-recap Skill

### 背景
用户希望 OpenClaw 的 linear-weekly-recap 技能能生成与 Trae 版本模板一致的周报格式。

### 关键决策：两阶段工作流

**问题**：AI 一次性生成完美内容很难，整合 issue、分析趋势、精简表达难以一步到位。

**解决方案**：采用"生成初版 → AI 优化 → 最终版"的两阶段流程

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│  1. 生成初版草稿  │ ──→ │  2. AI 审核优化  │ ──→ │  3. 输出最终版  │
│  (脚本自动完成)   │     │  (用户说"润色")  │     │  (符合模板标准) │
└─────────────────┘     └─────────────────┘     └─────────────────┘
```

### 文件变更

#### 新增/修改文件

| 文件 | 变更 | 说明 |
|------|------|------|
| `OPTIMIZE.md` | 🆕 新增 | AI 优化指令文档，包含触发关键词、执行流程、整合规则、格式要求 |
| `scripts/generate_recap.py` | 📝 重写 | 两阶段流程：生成草稿 + 分析建议 + 保存中间文件 |
| `SKILL.md` | 📝 更新 | 说明两阶段工作流程，指向 OPTIMIZE.md |
| `README.md` | 📝 更新 | 添加快速使用指南和更新日志 |

#### 生成的中间文件（每次运行脚本时）

| 文件 | 用途 |
|------|------|
| `linear_raw_data_MMDD.json` | 原始 API 数据，供核查遗漏 |
| `linear_draft_v1_MMDD.md` | 初版草稿 |
| `linear_optimization_prompt_MMDD.md` | 优化提示和检查清单 |
| `linear_weekly_final_MMDD.md` | 最终版（AI 优化后生成） |

### 核心技术点

#### 1. 项目标签自动映射
```python
def get_project_label(project_name: str) -> str:
    if any(kw in name_lower for kw in ["需求", "客户", "商机"]):
        return "📋 T-A"
    if any(kw in name_lower for kw in ["ai总助", "龙虾", "bot", "技能"]):
        return "🦞 T-B"
    # ... 其他规则
```

#### 2. 标题简化
```python
def simplify_title(title: str) -> str:
    prefixes = ["完成", "推进", "进行", "开展", "落实"]
    # 去掉冗余动词，保留核心内容
```

#### 3. 自动分析建议
脚本自动检测：
- issue 数量过多的项目（建议整合）
- 跨项目的共同主题（建议提取趋势）
- 无完成项的项目（建议关注卡点）

### 使用方式

**第一步**：运行脚本生成初版
```bash
python scripts/generate_recap.py
```

**第二步**：对 AI 说一句话触发优化
- `"润色周报"`
- `"优化一下"`
- `"生成最终版"`
- `"按模板整理"`

AI 会自动读取 `OPTIMIZE.md` 执行完整优化流程。

### 与 Trae 版本的对比

| 维度 | Trae 版本 | OpenClaw 版本（升级后） |
|------|-----------|------------------------|
| 数据流 | 两步：fetch → generate | 一步：直接生成 |
| 项目处理 | 硬编码项目特定逻辑 | 通用标签映射 + AI 优化 |
| 输出质量 | 高（预设规则） | 高（AI 动态优化） |
| 维护成本 | 高（新增项目需改代码） | 低（规则驱动） |
| 自动化程度 | 需人工 review | 两阶段，AI 参与优化 |

### 重要备注

**文档规范（每次必须遵守）:**

| 类型 | 存放位置 | 触发条件 | 长度 |
|------|---------|---------|------|
| 工作日志 | `.openclaw/workspace/memory/` | 每轮自动 | 简短 |
| **技术方案** | `Documents/AIC-000/` | **仅技术讨论时** | 简短 |

- 技术方案讨论：每轮必写 Obsidian md（除非完全废话/被打断）
- 架构图只用 mermaid，禁止 ascii 图
- **路径中的 `??`:**
- `??` 在文件系统中通常表示 **emoji 字符**（如 🦞🦐）
- 遇到时需使用通配符匹配（`*keyword*`）而非精确路径
- Python/Shell 输出可能显示为 `?` 但实际是有效字符
- 推荐：使用 URL 编码（如 `%F0%9F%A6%9E`）或通配符匹配

### 已完成 ✅

- [x] 测试完整流程：运行脚本 → 说"润色" → 确认输出格式
- [x] 配置 OpenClaw Cron Job 自动执行完整流程（周五 9:20）
- [x] **实现统一记忆架构 - 全三级**
  - [x] Level 1: `UnifiedMemory` 管理类（Skill 数据共享）
  - [x] Level 2: `ContextBuilder` 启动背景注入
  - [x] Level 3: `ConversationMemory` 跨渠道对话历史
  - [x] 修改周报 skill 集成所有记忆功能
  - [x] 更新 OPTIMIZE.md
- [x] 验证 Slack 频道投递（配置为 C0ADDSBNC2E）

### 自动执行说明

所有记忆功能已自动集成：
- 周报生成时自动保存到统一记忆
- 每次对话自动记录到跨渠道历史
- 启动时自动加载背景上下文（需技能显式调用）

**文档位置**：`C:\Users\ryshi\Documents\AIC-000\T-B Moltbot\虾的烹饪方法\`
- `记忆共享分级.md` - 三级架构说明
- `统一记忆架构方案.md` - 详细设计方案
- `Slack虾的烹饪方法.md` - 跨频道场景

### Cron Job 配置更新

**任务**: Weekly Linear Recap  
**时间**: 每周五 09:20 (Asia/Shanghai)  
**状态**: ✅ 已更新配置

**更新内容**:
1. **delivery.to**: 添加 `#2基围虾0206` 作为 Slack 投递目标
2. **message**: 更新为完整的两阶段流程指令（生成草稿 → AI优化 → 保存最终版）
3. **timeout**: 设置为 300 秒（5分钟）确保有足够时间执行

**输出位置**:
- 文件: `~/.openclaw/workspace/linear_weekly_final_YYYYMMDD.md`
- Slack: `C0ADDSBNC2E` (#2基围虾0206) 频道

### 使用方式总结

| 场景 | 操作 | 输出位置 |
|------|------|---------|
| **定时自动** | 每周五 9:20 自动运行 | Slack #2基围虾0206 + 本地文件 |
| **自然语言触发** | 说"润色周报"或"生成最终版" | AI 读取 OPTIMIZE.md 后输出 |
| **手动运行** | `python scripts/generate_recap.py` | 生成本地草稿文件，等待优化 |

### 参考文件

- 模板标准：`C:\Users\ryshi\.trae\Linear-Weekly-Recap\周报.md`
- 技能位置：`C:\Users\ryshi\.openclaw\workspace\skills\linear-weekly-recap\`


---

## 🚨 重要：统一 Session MVP 待续（下周继续）

**状态：** 基础框架已完成，等待下周继续  
**代码位置：** `~/.openclaw/workspace/unified_session/`

### 已完成
- `router.py`：消息队列 + 上下文注入
- `slack_adapter.py`：多频道监听（文件轮询模式）
- `run.py`：启动脚本

### 待办（下周继续）
- [ ] 接入 Slack Events API（需 Token）
- [ ] 接入 OpenClaw ACP/HTTP API
- [ ] 部署生产环境

### 测试命令
```bash
cd ~/.openclaw/workspace/unified_session
python -c "from slack_adapter import SlackUnifiedAdapter; a=SlackUnifiedAdapter(); a.simulate_message('slack:C0ADDSBNC2E', '@ryshi', 'test')"
```

**用户提醒：** 明天（下周）记得继续做这个，MVP 框架已好，只差接 API。
