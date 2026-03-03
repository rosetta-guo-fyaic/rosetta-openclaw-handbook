## 原理与实现

> 自动检测 OpenClaw 错误并尝试修复的监控系统

## 背景

OpenClaw（小龙虾）有时会因为各种原因挂掉：
- API key 失效
- 配置错误
- 代码 bug
- 网络问题

需要一套监控系统，在出问题的时候自动检测并尝试修复。

---

## 方案对比

| 方案 | 原理 | 优点 | 缺点 |
|------|------|------|------|
| **Cron 定时巡逻** | 每隔 N 分钟检查进程/日志 | 简单稳定 | 浪费资源，可能错过故障瞬间 |
| **日志 Hook** | 实时 tail 日志，发现 ERROR 才行动 | 事件驱动，资源占用低 | 需要解析日志格式 |

**选择：日志 Hook** - 事件驱动，更及时，更优雅。

---

## 系统架构

```mermaid
flowchart LR
    A[OpenClaw<br/>运行中] -->|写入日志| B[日志文件<br/>openclaw-YYYY-MM-DD.log]
    B -->|Get-Content -Wait| C[救护车脚本<br/>lobster-ambulance.ps1]
    C -->|检测错误| D{匹配错误模式?}
    D -->|是| E[触发报警]
    D -->|否| C
    E --> F[通知用户]
    E --> G[可选: Claude Code 诊断]
```

---

## 核心实现

### 1. 日志监控

```powershell
# 实时 tail 日志文件
Get-Content $LogFile -Wait -Tail 0 -Encoding UTF8
```

- `-Wait`: 阻塞等待新内容（类似 `tail -f`）
- `-Tail 0`: 从文件末尾开始读（不读旧内容）

### 2. 错误检测

```powershell
$ErrorPatterns = @("ERROR", "FATAL", "crash", "panic", "401", "403", "500")

foreach ($pattern in $ErrorPatterns) {
    if ($line -imatch $pattern) {
        Invoke-Doctor  # 触发处理
    }
}
```

### 3. 防抖机制

同一错误可能在日志里重复出现多次，需要避免重复报警：

```powershell
# 时间防抖：10 秒内同一错误不重复触发
if (($now - $lastTriggerTime).TotalSeconds -lt $DebounceSeconds) {
    return
}

# 行防抖：同一行日志不重复处理
if ($line -eq $lastErrorLine) {
    return
}
```

---

## 文件结构

```
C:\Users\ryshi\.openclaw\workspace\
└── scripts\
    └── lobster-ambulance.ps1    # 救护车主脚本
```

---

## 使用方法

### 手动运行

```powershell
powershell -ExecutionPolicy Bypass -File C:\Users\ryshi\.openclaw\workspace\scripts\lobster-ambulance.ps1
```

### 后台运行（无黑窗口）

```powershell
Start-Process -FilePath "powershell" -ArgumentList "-ExecutionPolicy Bypass -File C:\Users\ryshi\.openclaw\workspace\scripts\lobster-ambulance.ps1" -WindowStyle Hidden
```

### 作为 Windows Service（进阶）

使用 NSSM 或 PowerShell Service 包装，实现开机自启和完全无头运行。

---

## 配置项

| 参数 | 默认值 | 说明 |
|------|--------|------|
| `$LogFile` | `C:\tmp\openclaw\openclaw-YYYY-MM-DD.log` | 日志路径 |
| `$ErrorPatterns` | `ERROR, FATAL, crash, panic, 401, 403, 500` | 检测的错误模式 |
| `$DebounceSeconds` | `10` | 防抖间隔（秒） |

---

## 下一步：自动诊断

当前版本只做到**通知**，下一步是接入 Claude Code 自动诊断：

```mermaid
flowchart LR
    A[检测到错误] --> B[提取错误上下文<br/>前后10行日志]
    B --> C[启动 Claude Code]
    C --> D[分析错误原因]
    D --> E{能否自动修复?}
    E -->|是| F[执行修复]
    E -->|否| G[通知用户确认]
    F --> H[记录修复日志]
    G --> I[用户确认后修复]
```

### 难点

1. **CLI 调用方式** - Claude Code 的参数和交互模式
2. **上下文传递** - 需要把错误前后几行日志传给它
3. **权限控制** - 自动修复 vs 需确认修复

---

## 相关文档

- [OpenClaw Workspace 隔离与共享](./T-B%20Moltbot🦞/虾的烹饪方法/OpenClaw-Workspace-隔离与共享.md)

---

*🦞 虾的愿景：自愈的 OpenClaw*
