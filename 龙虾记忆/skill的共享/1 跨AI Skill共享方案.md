


## 现状

当前三个客户端的 Skill 目录：

```
	.kimi/skills/          ← Kimi CLI
	.claude/skills/        ← Claude Code
	.openclaw/             ← OpenClaw (无 skills 目录，使用 agents)
```

## 方案对比

| 方案                  | 难度  | 可靠性 | 推荐度 |
| ------------------- | --- | --- | --- |
| **符号链接 (Symlink)**  | 低   | 高   | ⭐⭐⭐ |
| **PowerShell 同步脚本** | 中   | 中   | ⭐⭐  |
| **Git 子模块**         | 高   | 高   | ⭐   |
| **手动复制**            | 低   | 低   | ❌   |

## 推荐方案：符号链接 (Symbolic Link)

### 思路
创建一个**统一的 Skill 仓库**，然后用符号链接让各客户端"看到"同样的内容。

```mermaid
flowchart LR
    A[统一仓库<br/>.shared/skills/] -->|符号链接| B[.kimi/skills/]
    A -->|符号链接| C[.claude/skills/]
    A -.->|未来支持| D[.openclaw/skills/]
```

### 实施步骤

#### 1. 创建统一仓库

```powershell
	# 创建统一 skills 目录
	mkdir C:\Users\ryshi\.shared\skills
	
	# 把现有的 skill 复制过去（以 Kimi 为基准）
	Copy-Item C:\Users\ryshi\.kimi\skills\* C:\Users\ryshi\.shared\skills\ -Recurse
```

#### 2. 备份原有目录

```powershell
	# 备份 Kimi 原 skills
	Rename-Item .kimi\skills .kimi\skills.backup
	
	# 备份 Claude 原 skills
	Rename-Item .claude\skills .claude\skills.backup
```

#### 3. 创建符号链接

```powershell
	# 需要管理员权限运行 PowerShell
	
	# Kimi
	New-Item -ItemType SymbolicLink -Path C:\Users\ryshi\.kimi\skills -Target C:\Users\ryshi\.shared\skills
	
	# Claude  
	New-Item -ItemType SymbolicLink -Path C:\Users\ryshi\.claude\skills -Target C:\Users\ryshi\.shared\skills
	
	# 未来 OpenClaw 支持 skills 后
	# New-Item -ItemType SymbolicLink -Path C:\Users\ryshi\.openclaw\skills -Target C:\Users\ryshi\.shared\skills
```

### 优点
- 改一处，三处同步
- 无额外脚本开销
- 实时生效

### 缺点
- 创建符号链接需要管理员权限
- 某些旧版 Windows 工具可能不支持符号链接

---

## 备选方案：PowerShell 同步脚本

如果符号链接有问题，可以用脚本定期同步：

```powershell
	# sync-skills.ps1
	$source = "C:\Users\ryshi\.shared\skills"
	$targets = @(
	    "C:\Users\ryshi\.kimi\skills",
	    "C:\Users\ryshi\.claude\skills"
	)
	
	foreach ($target in $targets) {
	    if (Test-Path $target) {
	        Remove-Item $target\* -Recurse -Force
	        Copy-Item $source\* $target -Recurse -Force
	        Write-Host "已同步到: $target"
	    }
	}
```

然后设置定时任务或手动运行。

---

## OpenClaw 的特殊情况

OpenClaw 目前没有 `skills` 目录结构，它使用 `agents` 目录管理配置。

**临时方案**：
- 在 `.openclaw/workspace/` 下创建 `shared-skills` 目录
- 或者等待 OpenClaw 官方支持 Skill 规范

---

## 下一步行动

1. ✅ 选择一个方案（推荐符号链接）
2. ⬜ 备份现有 skills
3. ⬜ 执行迁移
4. ⬜ 测试各客户端是否正常读取

---
*文档已创建: 2026-03-02*
