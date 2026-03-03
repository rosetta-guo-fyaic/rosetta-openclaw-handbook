

> **结论先行：这是 OpenClaw 框架的已知功能缺失，非用户配置问题。**

---

## 问题现象

Slack 虾反馈："message 工具目前支持的操作（send/react/read 等）里没有读取 Canvas 的能力，Slack Canvas 可能需要专门的 API 调用"

用户已配置：
- `userToken`: 已配置有效的 Slack User Token (xoxp-...)
- `userTokenReadOnly`: 设置为 `false`，允许写入操作

---

## 根因分析

### 1. OpenClaw 代码层面确实没有实现 Canvas 操作

查阅 OpenClaw 源码（版本 2026.2.26）：

**文件**: `AppData/Roaming/npm/node_modules/openclaw/dist/plugin-sdk/index.js` (line 2127-2152)

```javascript
function listSlackMessageActions(cfg) {
    const accounts = listEnabledSlackAccounts(cfg).filter((account) => account.botTokenSource !== "none");
    if (accounts.length === 0) return [];
    const isActionEnabled = (key, defaultValue = true) => {
        for (const account of accounts) if (createActionGate(account.actions ?? cfg.channels?.slack?.actions)(key, defaultValue)) return true;
        return false;
    };
    const actions = new Set(["send"]);
    if (isActionEnabled("reactions")) {
        actions.add("react");
        actions.add("reactions");
    }
    if (isActionEnabled("messages")) {
        actions.add("read");
        actions.add("edit");
        actions.add("delete");
    }
    if (isActionEnabled("pins")) {
        actions.add("pin");
        actions.add("unpin");
        actions.add("list-pins");
    }
    if (isActionEnabled("memberInfo")) actions.add("member-info");
    if (isActionEnabled("emojiList")) actions.add("emoji-list");
    return Array.from(actions);
}
```

**当前支持的 Actions**: `send`, `react`, `reactions`, `read`, `edit`, `delete`, `pin`, `unpin`, `list-pins`, `member-info`, `emoji-list`

**缺失的 Canvas Actions**: ❌ 完全没有 canvas-read, canvas-create, canvas-edit, canvas-delete 等

---

### 2. handleSlackMessageAction 也没有 Canvas 处理逻辑

**文件**: `AppData/Roaming/npm/node_modules/openclaw/dist/plugin-sdk/index.js` (line 401-511)

函数处理了以下 action：
- `send` → sendMessage
- `react` → react
- `reactions` → reactions
- `read` → readMessages
- `edit` → editMessage
- `delete` → deleteMessage
- `pin/unpin/list-pins` → pinMessage/unpinMessage/listPins
- `member-info` → memberInfo
- `emoji-list` → emojiList

**没有任何 canvas 相关的 case 处理**。

---

### 3. Slack Web API 其实支持 Canvas

**文件**: `AppData/Roaming/npm/node_modules/openclaw/node_modules/@slack/web-api/dist/methods.js` (line 748-870)

Slack 官方 Web API 已提供 Canvas 相关接口：
- `canvases.access.delete`
- `canvases.access.set`
- `canvases.create`
- `canvases.delete`
- `canvases.edit`
- `canvases.sections.lookup`
- `conversations.canvases.create`

**证明**：Slack API 有能力，OpenClaw 没有封装暴露给 Agent。

---

## 责任判定

| 项目 | 状态 | 说明 |
|------|------|------|
| User Token 配置 | ✅ 正确 | 已配置 xoxp-... User Token |
| Token 权限 | ✅ 正确 | userTokenReadOnly: false 允许写入 |
| OpenClaw 实现 | ❌ 缺失 | 未实现 Canvas 相关 actions |

**结论**：这是 OpenClaw 框架的功能缺失，不是用户配置错误。

---

## 建议解决方案

### 方案 1：等待 OpenClaw 官方支持
向 OpenClaw 提交 Feature Request，要求在 `listSlackMessageActions` 和 `handleSlackMessageAction` 中添加 Canvas 支持。

### 方案 2：临时绕过（使用 Web API 直接调用）
让 Slack 虾直接使用 Slack Web API 调用 Canvas 接口，绕过 OpenClaw 的 message 工具限制。

示例：
```javascript
// 直接使用 Slack Web API
const { WebClient } = require('@slack/web-api');
const client = new WebClient(process.env.SLACK_USER_TOKEN);

// 读取/操作 Canvas
const result = await client.canvases.sections.lookup({
  canvas_id: '...',
  section_filters: [...]
});
```

---

## 信源引用

1. **OpenClaw 源码**: `AppData/Roaming/npm/node_modules/openclaw/dist/plugin-sdk/index.js` line 2127-2152 (listSlackMessageActions)
2. **OpenClaw 源码**: `AppData/Roaming/npm/node_modules/openclaw/dist/plugin-sdk/index.js` line 401-511 (handleSlackMessageAction)
3. **Slack Web API**: `AppData/Roaming/npm/node_modules/openclaw/node_modules/@slack/web-api/dist/methods.js` line 748-870 (Canvas API 定义)
4. **OpenClaw 版本**: 2026.2.26 (从 `.openclaw/openclaw.json` 确认)

---

*文档生成时间: 2026-03-02*
*调查人员: Kimi Code*
