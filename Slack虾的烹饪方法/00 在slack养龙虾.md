

## Slack 配置步骤

### 1. 创建 Slack 应用

- 访问 [Slack API](https://api.slack.com/apps)
- 点击 **Create New App** → **From Scratch**
- 填写 App 名称和选择你的 Workspace

### 2. 启用 Socket Mode（推荐，不需要公网IP）

- 在 **Basic Information** → **Socket Mode** → 打开开关
- 创建 **App-Level Token**：
    - 去 **App-Level Tokens** → **Generate Token and Scopes**
    - Scope 选择 `connections:write`
    - 复制 **App Token**（格式：`xapp-...`）

### 3. 配置 OAuth 权限

- 去 **OAuth & Permissions**
- **Bot Token Scopes** 添加这些权限（复制文档里的 manifest 最快）：
    - `chat:write`, `im:write`
    - `channels:history`, `channels:read`
    - `groups:history`, `groups:read`
    - `im:history`, `im:read`
    - `users:read`
    - `reactions:read`, `reactions:write`
    - `pins:read`, `pins:write`
    - `emoji:read`
    - `files:read`, `files:write`
- 点击 **Install to Workspace**
- 复制 **Bot User OAuth Token**（格式：`xoxb-...`）

### 4. 配置事件订阅

- 去 **Event Subscriptions**
- **Enable Events** 打开
- **Subscribe to bot events** 添加：
    - `message.*`（消息）
    - `app_mention`（@提及）
    - `reaction_added`, `reaction_removed`（表情反应）
- 去 **App Home** → 启用 **Messages Tab**

### 5. 在 OpenClaw 中配置

**方式一：使用向导（推荐）**

```bash
	openclaw channels add
```

选择 **Slack**，然后输入：

- App Token (`xapp-...`)
- Bot Token (`xoxb-...`)

**方式二：环境变量**

```bash
export SLACK_APP_TOKEN="xapp-YOUR-APP-TOKEN-HERE"
export SLACK_BOT_TOKEN="xoxb-YOUR-BOT-TOKEN-HERE"
```

### 6. 启动并测试

```bash
openclaw gateway --port 18789 --verbose
```

在 Slack 里：

- 给机器人发私信 → 会收到 pairing code
- 运行 `openclaw pairing approve slack <CODE>` 批准
- 把机器人邀请到频道，@提及它即可使用

---

## Slack vs 飞书

|特性|Slack|飞书|
|---|---|---|
|**模式**|Socket Mode（无需公网IP）|长连接|
|**配置难度**|中等（需要2个token）|中等（需要App ID+Secret）|
|**权限**|需要手动添加 scopes|有JSON批量导入|
|**命令支持**|原生 `/openclaw` 命令|文本命令|

---

