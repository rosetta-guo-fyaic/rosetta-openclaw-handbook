

日期: 2026-03-03

## 问题定义

**场景**: 3-4小时长录音
**需求**: ==手动Tag几次后，模型能记住并自动识别该说话人==
**核心**: Few-Shot Speaker Recognition

## 技术可行性

### 可行方案

| 方案类型  | 具体实现                      | 所需样本        | 准确率 |
| ----- | ------------------------- | ----------- | --- |
| 商业API | Azure Speaker Recognition | 20-30秒      | 高   |
| 开源微调  | ECAPA-TDNN + LoRA         | 3-5段(5-10秒) | 中高  |
| 原型网络  | Prototypical Networks     | 1-5 samples | 中   |

## 推荐架构

```mermaid
flowchart TD
    A[长录音输入] --> B[Diarization分离说话人]
    B --> C[说话人A片段]
    B --> D[说话人B片段]
    B --> E[说话人C片段]
    
    C --> F[用户Tag:这是张三]
    D --> G[用户Tag:这是李四]
    E --> H[未标记]
    
    F --> I[Enrollment/微调]
    G --> I
    
    I --> J[Speaker Profile库]
    J --> K[自动识别后续片段]
    K --> L[输出:张三/李四/未知]
    
```


`

## 问题

### **Azure Speaker Recognition ≠ Azure Speech Service Speaker Diarization**

这是两个不同的功能模块！


**限制**:
- Speaker Recognition API为Limited Access，需申请
- 不能与STT一次调用完成

### 方案2: 一般STT Speaker Diarization 

- 只能标记为GUEST1/GUEST2，不能识别具体身份、
- 但是==Assemly支持先录入 谁参会，然后搭配识别==

