# iOS Voice Memos → Obsidian + AI 自动化方案

## 概述

利用 iOS 自带 Voice Memos 应用 + Apple Shortcuts + macOS Automator，实现：

> 手机录音 → 自动同步到电脑 → AI 转写总结 → 生成 Obsidian 笔记

**核心优势**：
- ✅ 零额外成本（用自带应用）
- ✅ 原生体验（Voice Memos 录音质量高）
- ✅ 完全自动化（无需手动操作）

---

## 架构图

```
[iPhone Voice Memos] 
       ↓ iCloud 同步
[Mac Voice Memos 文件夹]
       ↓ Automator Folder Action 触发
[处理脚本]
       ↓ AI API 调用
[Obsidian 笔记库]
```

---

## 方案一：基于 macOS Automator（推荐）

参考：https://drew.tech/posts/ios-memos-obsidian-claude

### 步骤 1：找到 Voice Memos 文件位置

iCloud 同步的录音文件藏在：

```
~/Library/Group Containers/group.com.apple.VoiceMemos.shared/Recordings/
```

文件名格式：`20260228 143052-B6C42C301.m4a`

### 步骤 2：创建 Automator Folder Action

1. 打开 **Automator** → 新建 → **Folder Action**
2. 选择文件夹：`~/Library/Group Containers/.../Recordings/`
3. 添加 **Run Shell Script** 动作
4. 设置 **Pass input as arguments**
5. 脚本指向你的处理脚本

```bash
# 给 Automator 授权
# System Preferences → Privacy & Security → Full Disk Access → 添加 Automator
```

### 步骤 3：处理脚本（Python/Bash）

```python
#!/usr/bin/env python3
"""
Voice Memo 处理脚本
- 接收 m4a 文件路径
- 转码为 MP3
- 调用 AI API 转写
- 生成 Obsidian 笔记
"""

import os
import sys
import subprocess
from pathlib import Path
from datetime import datetime
import requests

# 配置
OBSIDIAN_FOLDER = Path.home() / "Documents/Obsidian/Voice Memos"
GEMINI_API_KEY = "your-api-key-here"  # 或其他 AI 服务

def process_voice_memo(m4a_path: str):
    m4a_file = Path(m4a_path)
    if not m4a_file.exists():
        print(f"File not found: {m4a_path}")
        return
    
    # 生成时间戳
    timestamp = datetime.now().strftime("%Y%m%d_%H%M%S")
    mp3_path = OBSIDIAN_FOLDER / f"voice_{timestamp}.mp3"
    
    # 1. 转码 m4a → mp3
    print("Converting to MP3...")
    subprocess.run([
        "ffmpeg", "-i", str(m4a_file), "-q:a", "2", str(mp3_path)
    ], check=True)
    
    # 2. 上传到 Gemini 并转写
    print("Transcribing with AI...")
    transcript = transcribe_with_gemini(mp3_path)
    
    # 3. AI 分析生成摘要和标签
    print("Analyzing content...")
    analysis = analyze_with_gemini(transcript)
    
    # 4. 生成 Obsidian 笔记
    note_path = OBSIDIAN_FOLDER / f"{timestamp}_voice_memo.md"
    create_obsidian_note(note_path, transcript, analysis, mp3_path.name)
    
    # 5. 添加到 Daily Note
    append_to_daily_note(note_path, analysis['title'])
    
    print(f"✅ Done: {note_path}")

def transcribe_with_gemini(audio_path: Path) -> str:
    # Gemini API 上传+转写
    # 详细实现参考下方链接
    pass

def analyze_with_gemini(transcript: str) -> dict:
    # 提取标题、标签、摘要
    pass

def create_obsidian_note(path: Path, transcript: str, analysis: dict, audio_name: str):
    content = f"""---
date: {datetime.now().isoformat()}
title: "{analysis['title']}"
tags: {analysis['tags']}
audio: "{audio_name}"
---

# {analysis['title']}

## 摘要
{analysis['summary']}

## 转写原文
{transcript}

## 行动项
{analysis.get('action_items', '- None')}

## 原始音频
![[{audio_name}]]
"""
    path.write_text(content, encoding='utf-8')

def append_to_daily_note(note_path: Path, title: str):
    # 追加链接到当天的 Daily Note
    pass

if __name__ == '__main__':
    if len(sys.argv) > 1:
        process_voice_memo(sys.argv[1])
```

### 步骤 4：安装依赖

```bash
# 安装 FFmpeg
brew install ffmpeg

# 安装 jq
brew install jq

# Python 依赖
pip install requests
```

---

## 方案二：基于 iOS Shortcuts（无需 Mac）

如果你没有 Mac，可以纯用 iPhone 完成：

### 设置 Shortcut

1. 打开 **Shortcuts** 应用
2. 创建新 Shortcut
3. 添加动作：

```
[获取文件] → [编码媒体] → [获取文本内容] → 
[调用 API] → [获取词典值] → [追加到文件]
```

### 详细步骤

**动作 1: 获取文件**
- 选择 Voice Memo 文件

**动作 2: 编码媒体**
- 选择 "仅音频"
- 格式：M4A

**动作 3: Base64 编码**
- 将音频转为 Base64（如果 API 需要）

**动作 4: URL 内容获取**
- URL: `https://api.openai.com/v1/audio/transcriptions`
- 方法: POST
- Headers: `Authorization: Bearer YOUR_API_KEY`
- 请求体: multipart/form-data

**动作 5: 获取词典值**
- 获取 `text` 字段（转写结果）

**动作 6: 追加到文件**
- 保存到 iCloud Drive/Obsidian 文件夹

---

## 方案三：n8n 自动化工作流

参考：https://n8n.io/workflows/10482

### 架构

```
[iOS Shortcuts] → [n8n Webhook] → [转写] → [生成 Markdown] → [Google Drive] → [Obsidian 同步]
```

### 特点

- 支持本地 AI 模型（完全隐私）
- 可扩展性强
- 需要自托管 n8n 服务器

---

## 优缺点对比

| 方案 | 优点 | 缺点 | 适合 |
|------|------|------|------|
| **macOS Automator** | 全自动，无感体验 | 必须有 Mac | Mac 用户 |
| **iOS Shortcuts** | 纯手机完成 | 每次需手动触发 | 无 Mac 用户 |
| **n8n 工作流** | 可本地 AI，扩展性强 | 需自建服务器 | 技术用户 |

---

## AI 服务选择

| 服务 | 价格 | 中文 | 速度 | 隐私 |
|------|------|------|------|------|
| **Gemini Flash** | 免费额度 | ✅ | 快 | 云端 |
| **OpenAI Whisper** | $0.006/分钟 | ✅ | 快 | 云端 |
| **本地 Whisper** | 免费 | ✅ | 慢 | 本地 |
| **Groq Whisper** | 免费额度 | ✅ | 极快 | 云端 |

---

## 文件命名建议

原始文件名太乱，建议重命名：

```python
# 从时间戳解析
old_name = "20260228 143052-B6C42C301.m4a"
# → voice_2026-02-28_14-30-52.m4a

# 或基于内容 AI 命名
title = "产品会议讨论"
# → 2026-02-28_产品会议讨论.m4a
```

---

## 输出笔记模板

```markdown
---
date: 2026-02-28T14:30:52
title: "产品会议讨论"
tags: [voice-memo, meeting, product]
audio: "2026-02-28_产品会议讨论.m4a"
duration: "12:34"
---

# 产品会议讨论

> 录音时间: 2026-02-28 14:30  
> 时长: 12分34秒

## AI 摘要
讨论了 Q2 产品路线图，主要结论：
1. 优先开发移动端功能
2. 延后 Web 端改版
3. 增加用户反馈入口

## 完整转写
[转写内容...]

## 关键信息
- **决策**: 移动端优先
- **负责人**: @张三
- **截止日期**: 3月15日

## 行动项
- [ ] 完成 PRD 文档
- [ ] 安排技术评审
- [ ] 更新项目看板

---

## 原始音频
![[2026-02-28_产品会议讨论.m4a]]
```

---

## 快速开始清单

- [ ] 确保 Voice Memos 开启 iCloud 同步
- [ ] 安装 FFmpeg 和依赖工具
- [ ] 获取 AI API Key（Gemini/OpenAI）
- [ ] 选择方案并配置
- [ ] 测试一个录音文件
- [ ] 调整模板和提示词

---

## 参考资源

- Drew's Blog: https://drew.tech/posts/ios-memos-obsidian-claude
- n8n Workflow: https://n8n.io/workflows/10482
- RoutineHub Shortcut: https://routinehub.co/shortcut/18505/
- Obsidian Forum: https://forum.obsidian.md/t/iphone-voice-memo-obsidian/63540

---

## 常见问题

**Q: 录音太长会不会失败？**  
A: 超过1小时的录音可能不稳定，建议分段。

**Q: 可以离线运行吗？**  
A: 用本地 Whisper 模型可以实现完全离线。

**Q: 中文识别准确吗？**  
A: Gemini 和 Whisper 的中文都还不错，但专有名词可能需要校对。

---

*创建时间: 2026-02-28*
