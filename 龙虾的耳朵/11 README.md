# AI 随身录音笔记方案

一键录音 → 自动上传 → AI 处理 → Obsidian 笔记

---

## 快速选择

| 方案 | 成本 | 难度 | 适用场景 |
|------|------|------|----------|
| [方案A: ESP32 DIY](#方案a-esp32-diy-硬件方案) | ~¥70 | ⭐⭐⭐ | 想要完全可控的无线录音器 |
| [方案B: Note Companion](#方案b-note-companion-插件) | ~$10/月 | ⭐ | 不想折腾，开箱即用 |
| [方案C: iOS 自动化](#方案c-ios-voice-memos-自动化) | 免费 | ⭐⭐ | 已有 iPhone，纯软件方案 |

---

## 方案A: ESP32 DIY 硬件方案

### 你需要什么
- ESP32-S3 开发板 (¥25)
- INMP441 I2S 麦克风 (¥15)
- 按键 + LED + 电阻 (¥5)
- 3.7V 锂电池 + TP4056 充电模块 (¥18)
- 外壳 (¥10)

**总计: ~¥70**

### 快速开始

#### 1. 硬件组装
```
ESP32-S3    INMP441
3.3V    →   VDD
GND     →   GND
GPIO4   →   SD (DATA)
GPIO5   →   WS (LRCK)
GPIO6   →   SCK (BCLK)

ESP32-S3    按键/LED
GPIO7   →   按钮 → GND
GPIO8   →   蓝灯 (录音中)
GPIO9   →   绿灯 (上传中)
```

#### 2. 上传固件
1. 安装 Arduino IDE
2. 添加 ESP32 开发板支持
3. 打开 `esp32_recorder.ino`
4. 修改 WiFi 配置:
   ```cpp
   const char* ssid = "你的WiFi名";
   const char* password = "你的WiFi密码";
   const char* serverUrl = "http://你的电脑IP:5000/upload";
   ```
5. 上传代码

#### 3. 启动电脑接收端
```bash
# 安装依赖
pip install flask flask-cors

# 运行接收服务器
python receive_server.py
```

#### 4. 使用
1. 上电 ESP32，等待连接 WiFi
2. **短按按钮** → 蓝灯亮 → 开始录音
3. **再短按** → 绿灯亮 → 停止并上传
4. 音频自动保存到 Obsidian 文件夹

---

## 方案B: Note Companion 插件

### 你需要什么
- Obsidian 桌面版/移动端
- Note Companion 插件
- AI 服务 (Cloud 订阅或 OpenAI API Key)

### 快速开始

#### 1. 安装插件
1. Obsidian → 设置 → 社区插件 → 浏览
2. 搜索 "Note Companion"
3. 安装并启用

#### 2. 配置模式
**方式一: Cloud 模式 (推荐)**
1. 访问 https://notecompanion.ai 注册
2. 获取 License Key
3. 插件设置 → Note Companion Cloud → 粘贴 Key

**方式二: BYO AI 模式**
1. 获取 OpenAI API Key
2. 插件设置 → Bring Your Own AI → 粘贴 Key

#### 3. 使用
1. **拖拽**: 直接把音频文件拖进 Obsidian
2. **自动处理**: Note Companion 自动转写 + 整理
3. **查看**: 生成带摘要、标签的结构化笔记

---

## 方案C: iOS Voice Memos 自动化

### 你需要什么
- iPhone (iOS 快捷指令)
- Mac (Automator) 或 n8n 服务器
- AI API Key (Gemini/OpenAI)

### 快速开始 (macOS Automator 方案)

#### 1. 确认 iCloud 同步
- iPhone: 设置 → Apple ID → iCloud → Voice Memos 开启
- Mac: 确保登录同一 Apple ID

#### 2. 找到录音文件夹
```
~/Library/Group Containers/group.com.apple.VoiceMemos.shared/Recordings/
```

#### 3. 创建 Automator Folder Action
1. 打开 Automator → 新建 → Folder Action
2. 选择文件夹: Voice Memos Recordings 路径
3. 添加 "Run Shell Script"
4. 粘贴处理脚本路径

#### 4. 安装依赖
```bash
brew install ffmpeg jq
pip install requests
```

#### 5. 配置脚本
编辑处理脚本，填入:
- Obsidian 文件夹路径
- AI API Key

#### 6. 使用
1. iPhone 正常录音
2. 录音自动同步到 Mac
3. Automator 自动触发处理
4. 转写 + 总结后生成 Obsidian 笔记

---

## 三种方案对比

| 维度 | ESP32 DIY | Note Companion | iOS 自动化 |
|------|-----------|----------------|------------|
| **成本** | ¥70 | $10/月 | 免费 |
| **上手难度** | 高 | 低 | 中 |
| **隐私性** | 极高 (全本地) | 中 (云端AI) | 可调 (可选本地AI) |
| **便携性** | 极高 (钥匙扣) | 依赖手机 | 依赖手机 |
| **自动化程度** | 完全自动 | 半自动 | 完全自动 |
| **最佳场景** | 硬件爱好者 | 快速上手 | 已有 iPhone |

---

## 常见问题

### Q: 录音质量怎么样？
**A**: 
- ESP32: 16kHz/16bit，语音清晰够用
- Note Companion: 取决于源文件
- iOS: 原生高质量

### Q: 可以离线使用吗？
**A**:
- ESP32: 可以 (有网才上传，没网存本地)
- Note Companion: 不可以 (必须联网)
- iOS: 可以 (如果用本地 Whisper 模型)

### Q: 中文识别准确吗？
**A**: Gemini 和 Whisper 中文都不错，但专业术语建议校对。

### Q: 支持多长的录音？
**A**: 
- ESP32: 受限于内存 (~5分钟)
- Note Companion: 无限制
- iOS: 一般无限制，但 1 小时以上可能不稳定

---

## 下一步

1. **选择方案**: 根据你的预算和技术能力选择
2. **采购/安装**: 准备所需硬件或软件
3. **测试运行**: 先跑通最小可行流程
4. **自定义**: 调整提示词、模板、文件夹结构

---

## 相关文档

| 文档 | 路径 |
|------|------|
| 总览 + ESP32 详细代码 | `录音方案.md` |
| Note Companion 详情 | `Note Companion Plugin 方案.md` |
| iOS 自动化详情 | `iOS Voice Memos 自动化方案.md` |
| Session 索引 | `K-N CodeAgent助手/KimiCode/Session 索引.md` |

---

## 帮助 & 反馈

如有问题，可以：
1. 查看各方案的详细文档
2. 检查代码注释
3. 调整日志级别排查

---

*最后更新: 2026-02-28*
