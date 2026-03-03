# 

## 概述

Note Companion 是一个 AI 驱动的 Obsidian 插件，可以自动转录音频、整理笔记、生成摘要——完全集成在 Obsidian 内部。

**官网**: https://www.notecompanion.ai/  
**GitHub**: https://github.com/different-ai/note-companion

---

## 核心功能

| 功能 | 说明 |
|------|------|
| **AI 转写** | 自动转录音频文件为文字 |
| **智能整理** | 自动分类、打标签、重命名文件 |
| **YouTube 捕获** | 提取视频字幕并生成笔记 |
| **格式转换** | 支持多种格式导入整理 |

---

## 两种使用模式

### 模式一：Note Companion Cloud（推荐快速上手）

**特点**:
- 开箱即用，无需配置 AI 服务
- 在 notecompanion.ai 注册并获取 License Key
- 云端 AI 处理，质量稳定

**设置步骤**:
1. 访问 https://notecompanion.ai 注册账号
2. 购买 License（约 $10/月 或一次性买断）
3. 在 Obsidian 安装 Note Companion 插件
4. 进入 Settings → Note Companion
5. 选择 "Note Companion Cloud" 模式
6. 粘贴你的 License Key

### 模式二：Bring Your Own AI（隐私优先）

**特点**:
- 使用你自己的 OpenAI API Key
- 数据经过加密，但走你的账户
- 成本可能更低（按量付费）

**设置步骤**:
1. 在 OpenAI 平台获取 API Key
2. 安装 Note Companion 插件
3. 进入 Settings → Note Companion
4. 选择 "Bring Your Own AI" 模式
5. 粘贴 OpenAI API Key

---

## 录音工作流

```
[录音] → [保存到 Obsidian 附件文件夹] → [Note Companion 自动检测] → [AI 转写+整理] → [生成结构化笔记]
```

### 具体操作

**方式1：直接拖拽**
1. 手机录音后通过 iCloud/文件共享发送到电脑
2. 直接将音频文件拖入 Obsidian
3. Note Companion 自动触发处理

**方式2：快速捕获**
1. 使用 Obsidian Mobile 快速录音
2. 同步到桌面端
3. 插件自动处理

**方式3：文件夹监控**
1. 设置一个"待处理录音"文件夹
2. 所有放入该文件夹的音频自动触发 AI 处理
3. 处理完成后自动归档

---

## 输出格式示例

```markdown
---
title: "会议记录 - 产品评审"
date: 2026-02-28
tags: [voice-memo, meeting, product]
audio: "recording_20260228.m4a"
---

# 会议记录 - 产品评审

## 摘要
讨论了 Q2 产品路线图，确定了三个优先功能...

## 转写全文
[完整转写内容...]

## 行动项
- [ ] @张三 完成需求文档
- [ ] @李四 准备技术方案

## 原始音频
![[recording_20260228.m4a]]
```

---

## 优缺点分析

| 优点 | 缺点 |
|------|------|
| ✅ 完全集成在 Obsidian，无缝体验 | ❌ Cloud 模式需要付费订阅 |
| ✅ 自动整理，不只是转写 | ❌ 依赖第三方 AI 服务 |
| ✅ 支持 YouTube 等外部内容 | ❌ 不支持完全离线运行 |
| ✅ 社区活跃，持续更新 | ❌ 中文支持可能不如英文 |

---

## 相关插件对比

| 插件 | 转写 | 整理 | 价格 | 离线 |
|------|------|------|------|------|
| Note Companion | ✅ | ✅ | 付费 | ❌ |
| Vox | ✅ | ❌ | 免费(限100条/天) | ❌ |
| Audio Recorder | ✅ | ❌ | 免费 | 部分支持 |
| 本地 Whisper | ✅ | ❌ | 免费 | ✅ |

---

## 适用场景

- **会议记录**：自动转写+提取行动项
- **灵感捕获**：快速录音，自动整理成笔记
- **学习笔记**：课堂录音转结构化笔记
- **播客/Youtube**：导入音频/字幕自动总结

---

## 快速开始清单

- [ ] 在 Obsidian Community Plugins 搜索 "Note Companion" 安装
- [ ] 选择使用模式（Cloud 或 BYO AI）
- [ ] 完成认证/配置 API Key
- [ ] 测试：拖入一个音频文件
- [ ] 自定义输出模板（可选）

---

## 参考链接

- 官方文档：https://docs.notecompanion.ai/
- 论坛讨论：https://forum.obsidian.md/t/note-companion-ai-transcription-youtube-capture-and-smart-workflows-for-obsidian/108895
- GitHub：https://github.com/different-ai/note-companion

---

*创建时间: 2026-02-28*

# Note Companion (formerly File Organizer 2000)

Turn messy captures into clean, searchable notes — **transcribe audio/YouTube, chat with your vault, and auto-organize files** right inside Obsidian.  
Works with **Note Companion Cloud**, **your own AI API keys**, or **self-hosting**.

> ✅ Best for: researchers, students, meeting-heavy workflows, and anyone with an "Inbox" full of unprocessed notes.

---

## What you can do

- 🎬 **Transcribe YouTube videos** (multi-language, works even when captions aren't available in the usual way)
- 🎙️ **Transcribe audio & video files** (handles large files reliably)
- 🧠 **Chat with your notes** using vault context (mention files/folders/tags)
- 🗂️ **Auto-organize & format notes** (folder/tag/title/template suggestions; optional "Inbox" automation)
- 🧾 **Meeting recorder → Enhance note** (transcript, discussion points, action items, embedded audio)
- 🔌 **Multiple AI providers**: OpenAI, Claude, Gemini, Groq, Ollama/local models, and custom base URLs
- 🏠 **Self-hosting supported** (Docker + service examples)

---

## Screenshots

![[organizer-demo.gif|File Organization Interface]]

_AI-powered tags, folders, and formatting suggestions_

![[youtube-demo.gif|YouTube Transcription Workflow]]

_YouTube link → Transcript + Summary + Structured Notes_

![[chat-demo.gif|AI Chat with Vault Context]]

_Chat with your notes using @mentions for files, folders, and tags_

![[meeting-demo.gif|Meeting Recorder & Note Enhancement]]

_Record meetings, then enhance notes with transcript, discussion points, and action items_

![[Recording 20260302132438.m4a]]

![[Recording 20260302132505.m4a]]

---

## 60-second setup

1. Open **Settings → Note Companion**
2. Choose your mode:
    - **Note Companion Cloud** (sign in at [notecompanion.ai](https://notecompanion.ai/) and enter your license key)
    - **Bring your own keys** (OpenAI / Claude / Gemini / etc. — paste your API key)
    - **Self-hosted backend** (paste your Base URL + key if needed)
3. Test it:
    - Open Command Palette → **Note Companion: Open Chat**
    - Ask: "Summarize this note and suggest tags"

---

## Quick workflows

### 1) YouTube → Note

1. Copy a YouTube link
2. In **Note Companion Chat**, paste the link
3. Get transcript + summary + optional structured notes

### 2) Audio recording → Meeting note (best demo)

1. Open **Meetings** tab → Start Recording
2. Stop Recording → select a note → **Enhance Note**
3. You'll get:
    - embedded audio
    - transcript
    - discussion points + action items

### 3) Inbox auto-organization

1. Create an Inbox folder (configured in settings)
2. Drop raw notes / links inside
3. Note Companion suggests (or auto-applies) folder + tags + title + formatting

---

## Providers & privacy

Note Companion can run using:

- **Note Companion Cloud**, or
- **Your own API keys** (OpenAI/Claude/Gemini/etc.), or
- **Local/self-hosted models** (e.g., Ollama + custom base URL)

Your data handling depends on the provider you choose.  
View our full privacy policy at [notecompanion.ai/privacy](https://notecompanion.ai/privacy)

**Cloud Service:**

- Files are processed through our secure API for AI analysis
- Usage statistics collected for billing and rate limits
- Your vault content remains private and is only processed when you explicitly use plugin features

**Self-hosted / Your API Keys:**

- All processing happens on your own infrastructure
- Data never leaves your control
- No usage tracking

---

## Self-hosting

Want full control and local infrastructure?

➡️ See **[SELF-HOSTING.md](app://obsidian.md/SELF-HOSTING.md)** for Docker + service setups and security notes.

---

## Troubleshooting

**If transcription fails:**

- Check provider key, model availability, and file size limits
- Verify API key is valid and has sufficient credits
- For large files (>25MB), consider splitting or compressing

**If YouTube import fails:**

- Try a different fallback method
- Ensure the video is accessible and not private/restricted
- Check network connectivity

**If local model doesn't respond:**

- Verify Base URL and CORS/network settings
- Ensure the local server (e.g., Ollama) is running
- Check firewall settings

**If plugin can't connect to server:**

- Verify server URL in settings (check for typos)
- Test connection using "Test Connection" button
- Check firewall/network settings

**If chat doesn't work:**

- Verify API key is set correctly
- Check model availability for your provider
- Review error messages in plugin console (Settings → Note Companion → Advanced → Open Console)

---

## Support / feedback

- **GitHub Issues**: [Report bugs or request features](https://github.com/Nexus-JPF/note-companion/issues)
- **Documentation**: [notecompanion.ai/docs](https://notecompanion.ai/docs)
- **Website**: [notecompanion.ai](https://notecompanion.ai/)
- **Obsidian Forum**: [Share feedback and discuss](https://forum.obsidian.md/) _(add forum thread link when available)_

---

## For developers

If you want to build or contribute, start here: **[CONTRIBUTING.md](app://obsidian.md/CONTRIBUTING.md)**

---

## Important Disclosures

### Account & Payment Requirements

- **Payment required for cloud service**: The plugin requires a paid subscription to use the cloud-hosted service
- **7-day free trial**: New subscriptions include a 7-day trial period
- **Self-hosting option available**: You can run your own instance for free (see [Self-Hosting](app://obsidian.md/index.html#self-hosting) above)
- **Account creation**: Using the cloud service requires creating an account at [notecompanion.ai](https://notecompanion.ai/)

### Network Usage

This plugin communicates with the following remote services:

- **Note Companion API Server** (cloud service): For AI-powered features including file classification, formatting, transcription, and chat
- **YouTube API**: For fetching video transcripts when processing YouTube links
- **AI Provider APIs**: When self-hosting or using your own keys, you'll connect directly to your chosen AI provider (OpenAI, Anthropic, Google, etc.)

---

## License

This project is licensed under the MIT License - see the [LICENSE](app://obsidian.md/LICENSE) file for details.