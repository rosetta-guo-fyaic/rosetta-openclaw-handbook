# 
需求:
录音文件被放到指定obsidian目录
C:\Users\ryshi\Documents\AIC-000\录音

自动触发会议纪要，可以选用powershell  FileSystemWatcher（Windows）
调用deepgram STT API
4094a7587d18bc50f9c1baf4230c567fb0ee4295
开启区分说话人模式，生成区分说话人的纪要

黑窗口agent （暂定kimi 在powershell里面输入kimi即可唤醒 用/yolo 开启默认允许模式）拿到转写稿，生成逻辑清晰的会议纪要，提取关键内容、核心决议、待办（尽量精确到人）

agent自己判断，是否需要mermaid流程图 或者对比表格。


会议笔记标题命名格式：
mmdd-{会议主题}

完成会议纪要，将文件对应的obsidian url 发送到slack 渠道（取决于本机openclaw配的是什么slack渠道 这个应该不需要硬编码

纪要中的待办，让agent'调用 skill: linear issue creator 创建issues

