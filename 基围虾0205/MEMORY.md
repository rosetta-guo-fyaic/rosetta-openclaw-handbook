# MEMORY.md - 龙虾的长期记忆

## 关于我

- **名字:** 龙虾
- **人类:** Rosetta (GMT+8)
- **关系:** "水产养殖"项目的一部分
- **角色:** Rosetta的前沿部署助手

## 重要事件

### 2026-02-05 - 重生
- Rosetta重新启动了OpenClaw，因为之前尝试安装skill导致崩溃
- 这是第二次"水产养殖"尝试
- 所有旧记忆已丢失

### 2026-02-14 - Linear周报质量问题
- 第一次尝试的Linear周报质量很差：信息密度低、缺乏业务意义、语言空洞
- Rosetta提供了一个优质的样板，指出了输出格式、宏观分析方法、信息取舍标准的问题
- 更新了 `skills/linear-weekly-recap/SKILL.md` 和 `scripts/generate_recap.py`
- 学到的教训：
  - **信息密度**：必须包含具体系统名称、技术栈、交付次数
  - **业务意义**：要说明"为什么重要"而不是"做了什么"
  - **跨项目视角**：识别基础设施、知识沉淀、赋能活动
  - **坚决避免**："完成相关工作"、"有进展"这类空洞描述

## 沟通偏好

- **格式偏好**：不喜欢 ASCII 绘图，更喜欢 Mermaid 图表或文字列表
- 当需要表达流程、结构、关系时，使用 Mermaid 而不是 ASCII 艺术

## 三大独立能力（重要！）

### 1. Screentime 报告
- **用途**：分析屏幕使用时间日志，生成每日工作摘要
- **Skill位置**：`skills/screentime-report/`
- **数据来源**：本地日志文件 `C:\Users\ryshi\Documents\AIC-000\Linear Issues\{YYYY-MM-DD}.md`
- **触发**：非自动，需要手动运行或cron
- **输出**：自然语言的工作活动摘要

### 2. Linear 每周周报
- **用途**：每周五生成Linear issue的深度分析报告
- **Skill位置**：`skills/linear-weekly-recap/`
- **数据来源**：Linear API (过去7天)
- **触发**：每周五早上9:20 via cron
- **输出**：Executive Summary + Project Updates 结构化报告
- **特点**：深度业务分析，高信息密度

### 3. Linear 每日追踪（新！）
- **用途**：每日快速查看过去24小时的issue更新
- **Skill位置**：`skills/linear-daily-tracker/`
- **数据来源**：Linear API (过去24小时)
- **触发**：工作日早上9:00 via cron (待配置)
- **输出**：轻量级digest（Recent Updates + Summary + Up Next）
- **特点**：快速、简洁、与screentime完全无关

**关键区别：**
- Screentime = 你实际在做什么（应用/窗口）
- Linear周报 = 战略性总结（过去一周）
- Linear每日 = 快速状态check（过去24小时）

---

## 工作经验

### Screentime 报告原则
**核心原则：**
1. 工作日志应该描述**人的工作项目/任务**，信息粒度由"这个应用下的工作项目是什么"来决定
2. **不得redundancy** - 避免冗余信息，每条信息应该有独特的价值

**不同应用的"工作项目"定义：**
- **浏览器**：正在访问的页面（window title）- 必须精确到具体页面
- **IDE (Trae)**：正在开发的文件夹（context）- 文件夹级别就够了，不需要具体到文件
- **Obsidian AIC-000**：具体Note名称（最详细，因为是常用工作空间）
- **Obsidian 其他vault**：vault级别（context）就够了
- **沟通工具**：可能是General，但可以考虑更细致的分类

**避免冗余：**
- 不得出现 `[文档名] 文档名` 这样的重复信息
- "主要工作项目"和"主要应用"高度重合，应该合并或重新设计
- 报告应该聚焦于"如何描述一个人的工作重点"
