
Sending messages to this app has been turned off.

![[Pasted image 20260224154917.png]]


这个问题是因为 Slack 应用的 **App Home Messages Tab** 没有启用。需要你去 Slack 开放平台开启。

## 🔧 解决步骤

### 1. 打开 Slack 应用设置

访问：[https://api.slack.com/apps](https://api.slack.com/apps)

找到你创建的应用，点击进入。

### 2. 启用 App Home Messages Tab

1. 左侧菜单点击 **App Home**
2. 找到 **Messages Tab**
3. 勾选 **Enable Messages Tab**
4. 点击 **Save Changes**

### 3. 重新安装应用（如果需要）

如果修改后还没生效，可能需要重新安装：

1. 去 **OAuth & Permissions** 页面
2. 滚动到底部，点击 **Reinstall to Workspace**
3. 授权后，机器人应该就能收发消息了

---

## ✅ 验证

启用后，回到 Slack：

1. 找到你的机器人应用（在左侧 Apps 列表）
2. 点击进入
3. 应该能看到消息输入框
4. 发送测试消息



