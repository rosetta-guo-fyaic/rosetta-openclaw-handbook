

> 本文档解释 OpenClaw 默认的 workspace 隔离设计，以及何时、如何选择共享模式。

---

## 一、默认设计：完全隔离

### 1.1 隔离包括什么？

每个 OpenClaw 实例（无论运行在什么平台：本地 / Slack / Discord / Telegram）都有**独立的**：

| 组件 | 默认位置 | 说明 |
|------|----------|------|
| **Workspace** | `~/.openclaw/workspace/` | 技能、记忆、配置文件 |
| **Skills** | `workspace/skills/` | 各种能力的脚本和配置 |
| **Memory** | `workspace/memory/` | 每日日志 (`YYYY-MM-DD.md`) |
| **长期记忆** | `workspace/MEMORY.md` | 跨会话的重要记忆 |
| **Credentials** | `~/.openclaw/credentials/` | API keys、tokens |

### 1.2 为什么默认隔离？

```
┌─────────────────┐     ┌─────────────────┐
│   OpenClaw A   │     │   OpenClaw B   │
│  (Webchat)      │     │   (Slack)       │
├─────────────────┤     ├─────────────────┤
│ workspace/      │     │ workspace/      │
│  ├── skills/   │     │  ├── skills/   │
│  ├── memory/   │     │  ├── memory/   │
│  └── MEMORY.md │     │  └── MEMORY.md │
└─────────────────┘     └─────────────────┘
        ▲                      ▲
    独立运行              独立运行
    独立记忆              独立记忆
```

**隔离设计的核心原则：**
- **隐私隔离**：不同渠道的消息不应互相泄露
- **故障隔离**：一个实例崩溃不影响另一个
- **配置独立**：每个实例可以有不同的人设、技能、API

---

## 二、隔离设计适用场景

### 2.1 典型的隔离场景

| 场景 | 推荐方式 |
|------|----------|
| **多平台同时运行** | Webchat 一个实例，Slack 另一个，各自独立配置 |
| **多用户/多角色** | 每个用户或角色一个独立实例（如"工作助手"vs"个人助手"） |
| **测试 vs 生产** | 测试实例隔离生产实例，防止误操作 |
| **敏感信息隔离** | 不同项目的 API credentials 分开管理 |

### 2.2 隔离的优缺点

| 优点 | 缺点 |
|------|------|
| ✅ 安全可靠，隐私不泄露 | ❌ 技能需要重复配置 |
| ✅ 故障不扩散 | ❌ 记忆不同步 |
| ✅ 独立配置，灵活度高 | ❌ 维护成本高（多处更新） |

---

## 三、共享设计：全域统一

### 3.1 什么是全域统一？

所有 OpenClaw 实例共享同一份：
- **Skills**（技能）
- **Memory**（可选）
- **Configuration**（配置）

```
                    ┌─────────────────┐
                    │   共享 Skills   │
                    │   (统一维护)     │
                    └────────┬────────┘
                             │
        ┌────────────────────┼────────────────────┐
        ▼                    ▼                    ▼
┌───────────────┐    ┌───────────────┐    ┌───────────────┐
│  OpenClaw A   │    │  OpenClaw B   │    │  OpenClaw C   │
│  (Webchat)    │    │   (Slack)     │    │ (Discord)     │
├───────────────┤    ├───────────────┤    ├───────────────┤
│ workspace/    │    │ workspace/    │    │ workspace/    │
│  └── skills ──┼───▶│  └── skills ──┼───▶│  └── skills ──┼───▶ 共享
└───────────────┘    └───────────────┘    └───────────────┘
```

### 3.2 全域统一适用场景

| 场景 | 说明 |
|------|------|
| **单用户多平台** | 你在 Webchat、Slack、Telegram 同时使用，需要一致的技能 |
| **技能统一管理** | 希望所有实例都使用最新版技能，不需要重复部署 |
| **多实例协同** | 多个实例互相调用，共享相同的工具能力 |

### 3.3 全域统一的优缺点

| 优点 | 缺点 |
|------|------|
| ✅ 技能一次配置，处处可用 | ❌ 隐私风险：所有实例能访问相同技能 |
| ✅ 更新一处，全局生效 | ❌ 故障传播：一个实例问题可能影响所有 |
| ✅ 记忆可选共享 | ❌ 需要额外的同步机制 |

---

## 四、如何实现共享：技术方案

### 方案 A：符号链接（推荐本地开发）

```powershell
# 1. 创建共享 skills 目录
New-Item -ItemType Directory -Path "D:\OpenClaw-Share\skills"

# 2. 在各个实例的 workspace 里创建符号链接
# Webchat 实例
New-Item -ItemType Junction -Path "C:\Users\ryshi\.openclaw\workspace\skills" -Target "D:\OpenClaw-Share\skills"

# Slack 实例（假设在另一台机器或路径）
# 在那台机器上同样执行 junction 命令
```

**优点**：实时同步，修改立即生效
**缺点**：需要同一文件系统（本地）或网络文件系统

### 方案 B：云盘同步（跨设备）

```powershell
# 把共享目录放到 OneDrive / iCloud / Google Drive
# 示例：放到 OneDrive
"D:\Users\ryshi\OneDrive\OpenClaw-Share\skills"

# 各实例的 workspace 链接到这个路径
```

**优点**：跨设备自动同步
**缺点**：可能有同步延迟

### 方案 C：Git 仓库同步（推荐团队）

```
# 1. 创建 skills 仓库
# 2. 各实例 pull 最新版本

# Cron job 示例：每小时同步一次
# 0 * * * * cd /path/to/skills && git pull origin main
```

**优点**：版本控制，可回滚，有变更历史
**缺点**：需要手动或定时拉取

### 方案 D：NFS / 网络挂载

```powershell
# 把共享目录挂载为网络驱动器
# 然后在各实例使用相同路径
```

---

## 五、Memory 共享的特别注意事项

### 5.1 推荐：保持隔离

**不建议**共享 `memory/` 目录，原因是：
- 不同渠道的对话上下文不同
- 隐私考虑：Slack 聊的不想让 Webchat 知道

### 5.2 如果必须共享

| 方案 | 说明 |
|------|------|
| **选择性同步** | 只共享 `MEMORY.md`（长期记忆），不共享每日日志 |
| **脱敏处理** | 同步前自动去除敏感信息 |
| **分项目** | 按项目拆分记忆，不同实例只访问相关部分 |

---

## 六、快速操作指南

### 场景判断

| 问题 | 答案 |
|------|------|
| 你同时用 Webchat + Slack？ | → 考虑共享 skills |
| 你在多台电脑用 OpenClaw？ | → 考虑云盘同步 |
| 你的技能会频繁更新？ | → 考虑 Git 同步 |
| 只是自己一个人用？ | → 隔离即可 |

### 实施清单

**要共享 skills？**

1. ✅ 确定共享位置（如 `D:\OpenClaw-Share`）
2. ✅ 把现有 skills 复制过去
3. ✅ 删除各实例原 skills 目录
4. ✅ 创建 Junction（符号链接）
5. ✅ 测试各实例能正常调用 skill

---

## 七、当前"龙虾"的架构

作为参考，这是当前 Rosetta 的"龙虾"配置：

| 组件 | 位置 | 状态 |
|------|------|------|
| Workspace | `C:\Users\ryshi\.openclaw\workspace\` | 隔离（本地） |
| Skills | `workspace/skills/` | 隔离 |
| Memory | `workspace/memory/` | 隔离 |
| Screentime | `C:\Users\ryshi\.trae\Screentime\` | 本地独立 |

如果要让 Slack 里的另一个 OpenClaw 也能用 Linear skill，需要：
1. 把 `linear-weekly-recap` 和 `linear-daily-tracker` 复制到那边
2. 或者使用上述共享方案

---

*文档创建：2026-02-26*
*属于：T-B Moltbot 🦞 烹饪方法系列*
