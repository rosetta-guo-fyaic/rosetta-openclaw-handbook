
[阿里云一键部署Moltbot教程及使用指南 - 知乎](https://zhuanlan.zhihu.com/p/2000291353691722805)

### 步骤一：购买Moltbot套餐

> **提醒：已经购买[轻量应用服务器](https://zhida.zhihu.com/search?content_id=269740496&content_type=Article&match_order=1&q=%E8%BD%BB%E9%87%8F%E5%BA%94%E7%94%A8%E6%9C%8D%E5%8A%A1%E5%99%A8&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3Njk5MjI1ODQsInEiOiLovbvph4_lupTnlKjmnI3liqHlmagiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyNjk3NDA0OTYsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.USMn21f-FU6cEhdvffWgWfsyCrDQY7IFqyIbsDam5dY&zhida_source=entity)，可以跳过此步骤，以重置系统的方式部署Moltbot（重置系统时选择应用镜像下的Moltbot镜像），但重置系统会清除轻量应用服务器上的系统盘数据，请您根据需要做好数据备份。具体操作，请参见[重置系统](https://link.zhihu.com/?target=https%3A//help.aliyun.com/zh/simple-application-server/user-guide/reset-a-simple-application-server%3Fspm%3Da2c4g.11186623.0.0.735e1f69cTU0dH)。**

1、访问阿里云Moltbot一键部署页面：[https://www.aliyun.com/activity/ecs/clawdbot](https://link.zhihu.com/?target=https%3A//www.aliyun.com/activity/ecs/clawdbot%3FuserCode%3D8bdx39ur)

2、镜像点击「应用镜像」，选择「Moltbot」

![[v2-00801921b2c578531a59b214731f50fc_1440w.jpg]]

3、系统预置了资源配置，如要更改配置项，请参考下面内容：

- 实例：内存必须2GiB及以上，可以根据自己的需求切换套餐。
- 地域：默认美国（弗吉尼亚）（目前国内地域（除香港）的轻量应用服务器，联网搜索功能受限）
- 购买配置：默认12个月，可以根据自己的需求切换时长。

### 步骤二：配置Moltbot

1、前往阿里云[百炼大模型服务平台](https://zhida.zhihu.com/search?content_id=269740496&content_type=Article&match_order=1&q=%E7%99%BE%E7%82%BC%E5%A4%A7%E6%A8%A1%E5%9E%8B%E6%9C%8D%E5%8A%A1%E5%B9%B3%E5%8F%B0&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3Njk5MjI1ODQsInEiOiLnmb7ngrzlpKfmqKHlnovmnI3liqHlubPlj7AiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyNjk3NDA0OTYsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.KhXfkwNSPjnryJDHo8hriQJTa-F_2B2UaqcKN1qa3Nc&zhida_source=entity)前往密钥管理页面，单击创建[API-Key](https://zhida.zhihu.com/search?content_id=269740496&content_type=Article&match_order=1&q=API-Key&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3Njk5MjI1ODQsInEiOiJBUEktS2V5IiwiemhpZGFfc291cmNlIjoiZW50aXR5IiwiY29udGVudF9pZCI6MjY5NzQwNDk2LCJjb250ZW50X3R5cGUiOiJBcnRpY2xlIiwibWF0Y2hfb3JkZXIiOjEsInpkX3Rva2VuIjpudWxsfQ.amIqkYaJ_nkgiTWkLex8ZuYUf88FmT-1hkFv4n3D5C8&zhida_source=entity)。

> **警告：请妥善保管百炼 API-Key。若发生泄露，第三方将有机会冒用您的身份进行恶意使用，产生超出预期的token费用。**

2、在服务器页面，单击服务器卡片中的实例ID，进入服务器概览页面。

3、单击应用详情页签，配置Moltbot。

![[v2-bbc6c767cf8985a7960858a269a080b0_1440w.jpg]]

a、端口放通：需要放通对应端口的防火墙，单击一键放通即可。

b、配置Moltbot：单击执行命令，输入百炼的API-Key，单击下一步。

c、访问控制页面：单击执行命令可获取Clawdbot对话的地址。

4、查看Token。在帮助 > Token配置中单击执行命令，获取Token。

> **警告：请勿泄露包含 Token 的完整 URL。该链接包含您的身份验证凭据，任何持有此链接的人都能直接绕过登录验证，获得您 Moltbot 控制台的管理员权限。**

5、开启[ResponseAPI](https://zhida.zhihu.com/search?content_id=269740496&content_type=Article&match_order=1&q=ResponseAPI&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3Njk5MjI1ODQsInEiOiJSZXNwb25zZUFQSSIsInpoaWRhX3NvdXJjZSI6ImVudGl0eSIsImNvbnRlbnRfaWQiOjI2OTc0MDQ5NiwiY29udGVudF90eXBlIjoiQXJ0aWNsZSIsIm1hdGNoX29yZGVyIjoxLCJ6ZF90b2tlbiI6bnVsbH0.RxJdFFRwGmCrh1Tx__bKArJk0AUD3Z42bzSUzJIKsYQ&zhida_source=entity)访问，后续AppFlow会通过API访问Moltbot。

a、在Clawdbot页面左侧导航栏，单击Setting > Config。

b、在Config页面左侧导航栏单击Gateway，切换至Http页签，在Responses区域将Enabled切换至开启，单击Save。

![[v2-dbb84d2f036c52f72c8353b5a29f8ffe_1440w.jpg]]

## Moltbot使用指南：

**1、邮件处理&回复建议（60秒内即可完成）**

指令：检查我最近的10封邮件，告诉我哪些邮件需要回复

它的行动：扫描你的收件箱，分析每封邮件的重要性，然后给你一个清单：哪些需要重点关注，哪些可以忽略，哪些是垃圾邮件。

**2、内容选题助理（根据它的总结决定你今天写什么）**

指令：每天检查社交媒体上的热门话题，总结最重要的趋势，发给我

它的行动：每天帮你筛选内容。

**3、智能同步（再也不用担心丢失文件）**

指令：监控我的项目文件夹，每当有新文件添加，就自动备份到云端，并发送通知

它的行动：每一次都完美执行。

**4、工作助理（在你睡觉的时候它做完了这些）**

指令：每天早上7点给我发送一份报告：昨天的邮件摘要、今天的日程安排、需要跟进的用户

它的行动：7点准时发给你。

**5、口语“陪练员”（你的 24 小时随叫随到的专属私教）**

指令：“你现在是雅思口语考官，请针对‘寒假旅行’话题对我进行 面试，并给出修改建议

它的行动：可以随时随地进行口语对话。

**6、全平台知识点总结（30 分钟的视频，你 30 秒就能看完它的精华版内容，直接复制进你的寒假复习计划）**

指令：发送 B 站 账号或知乎链接，提取该视频的核心知识点，整理成 Markdown 格式的思维导图大纲

它的行动：输出整理好的新文档。

通过阿里云一键部署方案，大家可快速启用Moltbot并实现多平台无缝对接，探索AI技术的无限可能。无论是个人开发者还是企业团队，都能借此构建高效、稳定的智能化应用，开启AI助手新时代！



---

## 三、无影云电脑部署 Moltbot：更适合多软件协同场景

除轻量应用服务器外，阿里云无影云电脑也支持 Moltbot 部署，且预装了 VS Code、TMUX、钉钉、WPS 等工具，适合需要 AI 助手与办公软件协同的场景，部署步骤更简单，全程无需配置 API-Key 与端口。

### 3.1 无影云电脑镜像导入

1. 登录阿里云无影云电脑控制台，点击 “创建云电脑”，在 “镜像选择” 中找到 “Moltbot 专属镜像”（该镜像已内置 Moltbot 与常用软件）；
2. 选择配置，基础场景选 2 核 8G、100GiB 存储即可，若需同时运行 VS Code 与 Moltbot，建议选 4 核 16G；
3. 完成创建后，点击 “连接” 按钮，通过无影客户端或网页端进入云电脑桌面，桌面会显示 Moltbot 快捷图标，双击即可启动。

### 3.2 消息通道唤醒与使用

无影云电脑的 Moltbot 支持钉钉、QQ 等 IM 软件唤醒，无需手动打开 Moltbot 窗口：

1. 打开云电脑中的钉钉客户端，登录个人账号，在 “工作台” 找到 “Moltbot” 应用（若未显示，需在阿里云计算巢中开通 “钉钉消息集成” 功能）；
2. 在钉钉中发送指令，比如 “用 VS Code 打开文档”，Moltbot 会自动在云电脑中启动 VS Code 并打开指定文件；
3. 若需调用模型，直接在钉钉发送 “分析这份 Excel 数据”，Moltbot 会自动调用百炼模型，生成分析结果后通过钉钉反馈，整个过程无需切换窗口。

无影云电脑方案的优势在于 “即开即用”，无需关注底层配置，适合非技术用户；但相比轻量应用服务器，云电脑按使用时长计费，长期使用成本略高，建议根据使用频率选择：每日使用超 4 小时，轻量服务器更划算；短期临时使用，无影云电脑更灵活。

## 四、消息通道集成：钉钉与 iMessage 互动配置

Moltbot 云服务的核心亮点之一是支持多消息通道互动，用户无需打开对话页面，通过常用通讯软件就能发送指令，以下详细说明钉钉与 iMessage 的集成步骤。

### 4.1 钉钉消息集成（基于计算巢）

1. 登录阿里云计算巢控制台，搜索 “Moltbot 钉钉集成”，点击 “立即部署”；
2. 在部署页面选择已创建的 Moltbot 轻量服务器实例，系统会自动关联实例；
3. 配置钉钉应用信息：需要在钉钉开放平台创建 “企业内部应用”，获取 “AppKey” 与 “AppSecret”，按页面提示填入，完成后点击 “部署”；
4. 部署完成后，在钉钉 “工作台” 找到已添加的 Moltbot 应用，发送 “绑定实例”，按提示输入轻量服务器的 IP 地址（在实例详情页面查看），绑定成功后即可正常使用。

集成后支持的功能包括：发送文本指令获取 AI 回复、指令执行结果推送（如 “文件处理完成” 会推送通知）、任务状态查询（发送 “查看待办任务” 获取列表）。若遇到 “绑定失败”，可检查钉钉应用权限是否开启 “消息推送”，或实例 IP 是否正确（确保为公网 IP，不是内网 IP）。

### 4.2 iMessage 消息集成

iMessage 集成适合苹果用户，步骤如下：

1. 进入轻量应用服务器 “应用详情” 页面，找到 “iMessage 集成” 模块，点击 “生成配置二维码”；
2. 用 iPhone 扫描二维码，跳转至 “Moltbot 配置” 页面，点击 “允许访问 iMessage”；
3. 配置完成后，在 iPhone 的 iMessage 中新建对话，收件人输入 “Moltbot”（系统会自动识别为云服务账号），发送指令即可获取回复。

需要注意：iMessage 集成仅支持文本指令，不支持文件传输；若 iPhone 与服务器地域不同（如服务器在国内，iPhone 在海外），可能存在消息延迟，建议选择与 iPhone 所在地域一致的服务器节点。

## 五、常见问题排查与使用技巧

在使用 Moltbot 云服务过程中，用户可能遇到功能异常或效率问题，以下整理高频问题的解决方案与实用技巧，帮助提升使用体验。

### 5.1 高频问题排查

1. **Moltbot 对话页面无法打开**：

- 原因 1：18789 端口未放通，进入轻量服务器 “防火墙” 页面，手动添加 “入方向” 规则，端口 18789，协议 TCP，来源 0.0.0.0/0；
- 原因 2：Token 错误，进入 “应用详情” 页面重新生成 Token，用新 Token 登录；
- 原因 3：实例已停止，在实例列表中点击 “启动”，等待 2-3 分钟后再尝试访问。

- **模型调用无响应**：

- 原因 1：API-Key 额度耗尽，进入百炼 “费用中心” 查看剩余额度，充值后重启 Moltbot；
- 原因 2：网络波动，在轻量服务器 “监控” 页面查看带宽使用率，若峰值超过 200Mbps，需升级带宽规格；
- 原因 3：模型维护，百炼平台部分模型会定期维护，可在 “百炼公告” 中查看维护时间，选择其他可用模型。

- **钉钉消息无反馈**：

- 原因 1：计算巢部署失败，进入计算巢控制台查看部署日志，若提示 “权限不足”，需给账号添加 “计算巢管理员” 权限；
- 原因 2：钉钉应用未启用，在钉钉开放平台 “应用管理” 中确认应用状态为 “已启用”；
- 原因 3：实例与钉钉未绑定，重新在钉钉发送 “绑定实例”，确保 IP 地址正确。

### 5.2 使用技巧

1. **模型选择策略**：日常对话选 “千问 - 基础版”（调用成本低，响应快）；专业数据分析选 “千问 - 专业版”（支持复杂公式与图表生成）；长文本处理选 “千问 - 长文本版”（最大支持 10 万字输入）；
2. **成本控制**：新用户可领取百炼平台免费额度（通常为 100 万 token），额度耗尽后开启 “用量提醒”（在百炼 “费用中心” 设置），避免超额消费；轻量服务器选择 “包年包月”，新用户年付低至 68 元，比按量付费省 50%；
3. **数据安全**：若处理敏感数据，建议选择国内地域服务器（符合数据本地化要求），并在 Moltbot “设置” 中开启 “数据加密” 功能，避免指令与结果泄露；
4. **多任务优化**：同时运行多个任务时，在轻量服务器 “进程管理” 中关闭未使用的模型进程（如 “qianwen-plus.exe”），释放 CPU 与内存资源。

## 六、总结：Moltbot 云服务的适用场景与未来展望

阿里云 Moltbot 云服务的推出，降低了 AI 助手的使用门槛，不同用户群体可根据需求选择部署方式：个人用户用轻量应用服务器，成本低且操作简单；企业用户用无影云电脑，适合多软件协同；海外用户选择就近节点，提升模型调用速度。

从功能扩展来看，阿里云计划继续打通更多应用工具，未来 Moltbot 可能支持与阿里云 OSS 存储、RDS 数据库联动，比如自动从 OSS 读取文件进行分析，或向 RDS 写入任务结果。对于用户而言，当前最核心的是掌握基础部署与排查方法，根据实际需求选择模型与消息通道，让 Moltbot 真正成为提升工作效率的助手，而非复杂的技术负担。

若在使用过程中遇到未覆盖的问题，可访问阿里云 Moltbot 官方文档，或在 “阿里云开发者社区” 提问，官方技术团队通常会在 24 小时内回复。随着开源社区的贡献，Moltbot 的功能还会持续迭代，建议定期更新镜像版本，获取最新功能与安全补丁。