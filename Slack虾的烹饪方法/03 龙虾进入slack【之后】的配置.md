You have installed RoseClaw, which has an AI Assistant or Agent, on 弗忧 AIC. Manage the assistant experience for this workspace in the workspace settings page.


![[Pasted image 20260224155305.png]]


这是 Slack 的新 AI Assistant 配置页面，用于管理 AI 机器人的行为。你需要配置以下内容：

## 🔧 需要配置的设置

### 1. **Assistant capabilities**（机器人能力）

确保勾选：

- ✅ **Reply to messages**（回复消息）- 必须
- ✅ **Respond to mentions**（响应 @ 提及）- 必须
- ✅ **Participate in conversations**（参与对话）- 推荐

---

### 2. **Allowed channels**（允许的频道）

设置机器人可以在哪些频道使用：

**选项**：

- **All channels** - 所有频道（开发/测试期间推荐）
- **Specific channels** - 特定频道（生产环境推荐）

如果你刚开始测试，选择 **All channels** 比较方便。

---

### 3. **Other settings**（其他设置）

**建议设置**：

- ❌ **Allow message edits** - 不需要让用户编辑机器人消息
- ✅ **Allow mentions** - 允许 @ 提及机器人
- ✅ **Show when typing** - 显示"正在输入"（更自然）

---

## 🎯 推荐配置（开发/测试阶段）

```yaml
	Assistant capabilities:
	  - ✅ Reply to messages
	  - ✅ Respond to mentions
	  - ✅ Participate in conversations
	
	Allowed channels: All channels
	
	Other settings:
	  - ❌ Allow message edits
	  - ✅ Allow mentions
	  - ✅ Show when typing
```

---

## ✅ 完成后

点击 **Save Changes** 或 **Update Settings**。

然后回到 Slack，应该就可以正常给机器人发消息了！

配置完成后告诉我，我们继续测试！🦞