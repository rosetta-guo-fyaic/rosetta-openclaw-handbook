
## 📋 问题描述

OpenClaw WebUI ==突然==无响应，用户在与系统正常交互过程中遇到服务中断。

---

## 故障诊断

### 日志分析

检查日志文件：`C:\tmp\openclaw\openclaw-2026-02-24.log`（文件大小 5.1MB）

#### 发现的主要错误

**1. 配置文件错误（根本原因）**
```
Invalid config at C:\Users\ryshi\.openclaw\openclaw.json:
- channels.slack: Unrecognized key: "dmPolicy"
```

**问题详情：**
- 配置文件中 `channels.slack` 部分==包含一个不被当前版本识别的 `dmPolicy` 字段==
- 这导致配置验证失败，服务启动异常
- 错误发生时间：2026-02-24T05:48:37.090Z

**2. API 密钥错误（次要问题）**
```
No API key found for provider "anthropic"
Auth store: C:\Users\ryshi\.openclaw\agents\main\agent\auth-profiles.json
```

**分析：**
- 这是一个误导性错误信息
- 实际配置使用的是 `zai/glm-4.7` 模型，而非 `anthropic`
- 可能是配置无效时的默认回退行为导致的错误提示

---

## 🔧 解决方案

### 执行步骤

```bash
# 运行自动诊断和修复工具
openclaw doctor --fix
```

### 修复结果

**Doctor 工具执行的操作：**

1. ✅ **移除无效配置项**
   - 删除 `channels.slack.dmPolicy` 字段
   - 创建备份文件：`openclaw.json.bak`

2. ✅ **配置验证通过**
   - Slack 频道已配置但未启用（正常状态）

3. ✅ **服务状态检查**
   - 加载插件：2 个
   - 禁用插件：29 个
   - 技能状态：7 个可用，45 个缺少依赖

4. ✅ **网关服务更新**
   - 修复了入口点路径格式问题

---

## 📊 系统配置确认

### Agent 配置
```
Agent: main (default)
Model: zai/glm-4.7
Workspace: C:\Users\ryshi\.openclaw\workspace
Agent dir: C:\Users\ryshi\.openclaw\agents\main\agent
```

### 认证状态
```json
{
  "profiles": {
    "zai:default": {
      "type": "api_key",
      "provider": "zai",
      "key": "3822929a...r91YEbTouE6a75kI"
    }
  }
}
```

---

## 🤔 为什么会突然出现这个问题？

### 可能的原因分析

1. **自动更新导致的兼容性问题**
   - OpenClaw 可能在后台自动更新
   - 新版本移除了对 `dmPolicy` 字段的支持
   - 旧配置文件与新版本不兼容

2. **配置文件被意外修改**
   - 某个操作可能触发了配置重写
   - 添加了已弃用或未发布的配置项

3. **配置验证变得更严格**
   - 新版本可能增强了配置验证
   - 之前被忽略的字段现在导致错误

### 时间线分析

- **正常运行期间：** 配置文件中的 `dmPolicy` 字段可能被忽略或未被验证
- **触发点：** 服务重启或配置重载时，新的验证逻辑检测到无效字段
- **结果：** 配置加载失败 → Agent 无法启动 → WebUI 无响应

---

## ✅ 验证与确认

### 修复后状态

检查最新日志：
```json
{
  "subsystem": "gateway/ws",
  "event": "node.list",
  "status": "✓",
  "latency": "1-3ms"
}
```

**指标正常：**
- ✅ WebSocket 连接正常
- ✅ 心跳检测正常（30分钟间隔）
- ✅ 客户端连接数：1
- ✅ 无 ERROR 级别日志

---

## 💡 预防措施

### 建议的最佳实践

1. **定期备份配置**
   ```bash
   # 手动备份配置
   cp ~/.openclaw/openclaw.json ~/.openclaw/openclaw.json.backup
   ```

2. **更新后检查**
   ```bash
   # 更新后运行诊断
   openclaw doctor
   ```

3. **监控日志**
   ```bash
   # 查看实时日志
   tail -f /tmp/openclaw/openclaw-$(date +%Y-%m-%d).log
   ```

4. **配置版本控制**
   - 将配置文件纳入 Git 管理
   - 记录每次配置变更

---

## 📝 技术细节

### 配置文件结构（修复后）

```json
{
  "channels": {
    "slack": {
      // dmPolicy 字段已被移除
      "enabled": false,
      "configured": true
    }
  }
}
```

### 错误代码参考

| 错误类型 | 含义 | 解决方法 |
|---------|------|---------|
| `Unrecognized key` | 配置包含未知字段 | 运行 `doctor --fix` |
| `No API key found` | 认证配置缺失 | 检查 `auth-profiles.json` |
| `Config invalid` | 配置验证失败 | 查看详细错误信息 |

---

## 🎯 总结

**问题：** OpenClaw WebUI 因配置文件包含不被识别的字段而停止响应

**根本原因：** `channels.slack.dmPolicy` 配置项不被当前版本支持

**解决方案：** 运行 `openclaw doctor --fix` 自动移除无效配置

**预防措施：** 定期备份配置、更新后运行诊断、监控日志

**状态：** ✅ 问题已解决，服务恢复正常

---

**报告生成时间：** 2026-02-24 14:12 CST
**修复用时：** ~5 分钟
**日志文件：** `C:\tmp\openclaw\openclaw-2026-02-24.log`
