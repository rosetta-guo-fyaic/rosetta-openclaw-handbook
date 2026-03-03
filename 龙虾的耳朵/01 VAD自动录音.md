# VAD 自动录音

让麦克风自动检测人声并录制，无需手动操作。

## 原理

```
麦克风持续监听 → VAD 检测到人声 → 开始录音 → 静音超过 N 秒 → 停止录音 → 保存文件
```

**VAD（Voice Activity Detection）**：语音活动检测，用于判断音频中是否包含人声。

---

## 方案一：WebRTC VAD

经典方案，轻量、响应快，适合实时场景。

### 安装

```bash
pip install webrtcvad pyaudio
```

### 完整代码

```python
# vad_recorder.py

import webrtcvad
import pyaudio
import collections
import wave
import os
from datetime import datetime

class VADRecorder:
    def __init__(
        self,
        output_dir: str = "./recordings",
        aggressiveness: int = 3,
        frame_duration_ms: int = 30,
        padding_ms: int = 300,
        silence_threshold_ms: int = 1000,
        min_utterance_ms: int = 500,
    ):
        """
        参数说明：
        - output_dir: 录音保存目录
        - aggressiveness: VAD 灵敏度 (0-3)，越高越严格过滤非人声
        - frame_duration_ms: 每帧时长 (ms)
        - padding_ms: 说话前后的缓冲 (ms)
        - silence_threshold_ms: 静音多久算结束 (ms)
        - min_utterance_ms: 最短有效语音长度 (ms)
        """
        self.output_dir = output_dir
        os.makedirs(output_dir, exist_ok=True)

        self.vad = webrtcvad.Vad(aggressiveness)
        self.frame_duration_ms = frame_duration_ms
        self.padding_ms = padding_ms
        self.silence_threshold_ms = silence_threshold_ms
        self.min_utterance_ms = min_utterance_ms

        self.sample_rate = 16000
        self.channels = 1
        self.frame_size = int(self.sample_rate * frame_duration_ms / 1000)

        self.audio = pyaudio.PyAudio()

    def is_speech(self, frame: bytes) -> bool:
        return self.vad.is_speech(frame, self.sample_rate)

    def record_utterance(self) -> str:
        stream = self.audio.open(
            format=pyaudio.paInt16,
            channels=self.channels,
            rate=self.sample_rate,
            input=True,
            frames_per_buffer=self.frame_size
        )

        print("[Listening] 等待语音...")

        frames = collections.deque()
        triggered = False
        num_unvoiced = 0

        padding_frames = int(self.padding_ms / self.frame_duration_ms)
        silence_frames = int(self.silence_threshold_ms / self.frame_duration_ms)
        min_frames = int(self.min_utterance_ms / self.frame_duration_ms)

        ring_buffer = collections.deque(maxlen=padding_frames)

        while True:
            frame = stream.read(self.frame_size, exception_on_overflow=False)
            is_speech = self.is_speech(frame)

            if not triggered:
                ring_buffer.append((frame, is_speech))
                num_voiced = sum(1 for _, speech in ring_buffer if speech)

                if num_voiced > 0.5 * ring_buffer.maxlen:
                    triggered = True
                    print("[Recording] 检测到语音...")
                    for f, _ in ring_buffer:
                        frames.append(f)
                    ring_buffer.clear()

            else:
                frames.append(frame)
                num_unvoiced = 0 if is_speech else num_unvoiced + 1

                if num_unvoiced > silence_frames:
                    print("[Stopping] 结束录制...")
                    break

        stream.stop_stream()
        stream.close()

        if len(frames) < min_frames:
            print("[Discarded] 语音太短，忽略")
            return None

        timestamp = datetime.now().strftime("%Y%m%d_%H%M%S")
        filename = f"{timestamp}.wav"
        filepath = os.path.join(self.output_dir, filename)

        with wave.open(filepath, 'wb') as wf:
            wf.setnchannels(self.channels)
            wf.setsampwidth(self.audio.get_sample_size(pyaudio.paInt16))
            wf.setframerate(self.sample_rate)
            wf.writeframes(b''.join(frames))

        duration = len(frames) * self.frame_duration_ms / 1000
        print(f"[Saved] {filepath} ({duration:.1f}s)")
        return filepath

    def run(self):
        print("=" * 50)
        print("VAD 自动录音已启动")
        print(f"灵敏度级别: {self.vad.mode} (0-3)")
        print(f"静音阈值: {self.silence_threshold_ms}ms")
        print("按 Ctrl+C 停止")
        print("=" * 50)

        try:
            while True:
                filepath = self.record_utterance()
                if filepath:
                    # 可在此调用转写
                    pass
        except KeyboardInterrupt:
            print("\n[Stopped]")
        finally:
            self.audio.terminate()


if __name__ == "__main__":
    recorder = VADRecorder(
        output_dir="./recordings",
        aggressiveness=3,
        silence_threshold_ms=1500,
    )
    recorder.run()
```

### 参数调优

| 参数 | 范围 | 建议值 | 说明 |
|-----|------|-------|------|
| `aggressiveness` | 0-3 | 2-3 | 3 最严格，过滤背景噪音 |
| `silence_threshold_ms` | 500-3000 | 1000-1500 | 句子间的自然停顿 |
| `min_utterance_ms` | 200-1000 | 500 | 过滤咳嗽、叹气等短音 |

---

## 方案二：Silero VAD

基于深度学习，更精准，能区分人声和噪音。

### 安装

```bash
pip install torch torchaudio pyaudio numpy
```

### 完整代码

```python
# silero_vad_recorder.py

import torch
import pyaudio
import numpy as np
from datetime import datetime
import wave
import os

class SileroVADRecorder:
    def __init__(self, output_dir: str = "./recordings"):
        self.output_dir = output_dir
        os.makedirs(output_dir, exist_ok=True)

        # 加载模型（首次会下载，约 1MB）
        self.model, _ = torch.hub.load(
            repo_or_dir='snakers4/silero-vad',
            model='silero_vad',
            force_reload=False
        )
        self.model.eval()

        self.sample_rate = 16000
        self.chunk_size = 512

        self.audio = pyaudio.PyAudio()

    def get_speech_prob(self, audio_chunk: np.ndarray) -> float:
        """返回语音概率 (0-1)"""
        audio_tensor = torch.from_numpy(audio_chunk).float()
        with torch.no_grad():
            speech_prob = self.model(audio_tensor, self.sample_rate).item()
        return speech_prob

    def run(self, threshold: float = 0.5, silence_ms: int = 1500):
        """
        threshold: 语音概率阈值
        silence_ms: 静音多久结束录音
        """
        stream = self.audio.open(
            format=pyaudio.paInt16,
            channels=1,
            rate=self.sample_rate,
            input=True,
            frames_per_buffer=self.chunk_size
        )

        print("=" * 50)
        print("Silero VAD 已启动")
        print(f"语音阈值: {threshold}")
        print(f"静音阈值: {silence_ms}ms")
        print("按 Ctrl+C 停止")
        print("=" * 50)

        frames = []
        is_recording = False
        silence_count = 0
        silence_threshold = int(silence_ms / (self.chunk_size / self.sample_rate * 1000))

        try:
            while True:
                data = stream.read(self.chunk_size, exception_on_overflow=False)
                audio_chunk = np.frombuffer(data, dtype=np.int16)

                speech_prob = self.get_speech_prob(audio_chunk)

                if speech_prob > threshold:
                    if not is_recording:
                        print("[Recording] 检测到语音...")
                        is_recording = True
                    frames.append(data)
                    silence_count = 0
                elif is_recording:
                    frames.append(data)
                    silence_count += 1

                    if silence_count > silence_threshold:
                        self._save_recording(frames)
                        frames = []
                        is_recording = False
                        silence_count = 0

        except KeyboardInterrupt:
            print("\n[Stopped]")
        finally:
            stream.stop_stream()
            stream.close()
            self.audio.terminate()

    def _save_recording(self, frames: list):
        if len(frames) < 16:  # 太短忽略
            print("[Discarded] 语音太短")
            return

        timestamp = datetime.now().strftime("%Y%m%d_%H%M%S")
        filepath = os.path.join(self.output_dir, f"{timestamp}.wav")

        with wave.open(filepath, 'wb') as wf:
            wf.setnchannels(1)
            wf.setsampwidth(2)
            wf.setframerate(self.sample_rate)
            wf.writeframes(b''.join(frames))

        duration = len(frames) * self.chunk_size / self.sample_rate
        print(f"[Saved] {filepath} ({duration:.1f}s)")


if __name__ == "__main__":
    recorder = SileroVADRecorder(output_dir="./recordings")
    recorder.run(threshold=0.5, silence_ms=1500)
```

### 参数调优

| 参数 | 范围 | 建议值 | 说明 |
|-----|------|-------|------|
| `threshold` | 0.3-0.7 | 0.5 | 越高越严格 |
| `silence_ms` | 500-3000 | 1500 | 句间停顿容忍度 |

---

## 方案对比

| 特性 | WebRTC VAD | Silero VAD |
|-----|------------|------------|
| 准确度 | 良好 | 优秀 |
| 噪音抑制 | 一般 | 优秀 |
| CPU 占用 | 低 | 中等 |
| 依赖 | 轻量 | 需要 PyTorch |
| 响应速度 | 快 | 稍慢 |
| 适用场景 | 安静环境 | 嘈杂环境 |

---

## 完整自动化流程

将 VAD 录音与转写串联：

```python
# auto_transcribe.py

import os
import sys

# 假设已有这两个模块
from vad_recorder import VADRecorder
from whisper import load_model

def transcribe_and_save(audio_path: str, model, memory_file: str):
    """转写并存入记忆库"""
    import json
    from datetime import datetime

    result = model.transcribe(audio_path, language="zh")
    text = result["text"]

    if len(text.strip()) < 5:  # 太短忽略
        return

    entry = {
        "id": datetime.now().strftime("%Y%m%d%H%M%S"),
        "type": "voice_note",
        "content": text,
        "audio_path": audio_path,
        "timestamp": datetime.now().isoformat(),
    }

    with open(memory_file, 'a', encoding='utf-8') as f:
        f.write(json.dumps(entry, ensure_ascii=False) + '\n')

    print(f"[Transcribed] {text[:50]}...")


class AutoTranscribeRecorder(VADRecorder):
    """带自动转写的录音器"""

    def __init__(self, *args, **kwargs):
        super().__init__(*args, **kwargs)
        print("Loading Whisper model...")
        self.whisper_model = load_model("base")
        self.memory_file = "./memories/voice.jsonl"
        os.makedirs(os.path.dirname(self.memory_file), exist_ok=True)

    def run(self):
        print("=" * 50)
        print("VAD 自动录音 + 实时转写")
        print("按 Ctrl+C 停止")
        print("=" * 50)

        try:
            while True:
                filepath = self.record_utterance()
                if filepath:
                    transcribe_and_save(
                        filepath,
                        self.whisper_model,
                        self.memory_file
                    )
        except KeyboardInterrupt:
            print("\n[Stopped]")


if __name__ == "__main__":
    recorder = AutoTranscribeRecorder(
        output_dir="./recordings",
        aggressiveness=3,
        silence_threshold_ms=1500,
    )
    recorder.run()
```

---

## 硬件注意事项

### 麦克风选择

| 类型 | 优点 | 缺点 | 适用 |
|-----|------|------|------|
| 笔记本内置 | 无需额外设备 | 易收噪音 | 安静环境 |
| USB 麦克风 | 音质好 | 占用空间 | 固定办公 |
| 领夹麦 | 隐蔽 | 线材限制 | 会议 |
| 耳机麦 | 便携 | 音质一般 | 日常 |

### Windows 麦克风权限

如果遇到麦克风无法使用：

1. 设置 → 隐私 → 麦克风
2. 允许应用访问麦克风
3. 允许桌面应用访问麦克风

---

## 后续扩展

- **说话人识别**：区分不同说话人
- **关键词触发**：只有说特定词才开始录音
- **音量过滤**：只录一定音量以上的声音
- **多语言检测**：自动识别语言并选择对应模型
