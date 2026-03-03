## 与 401 问题分析

**日期**: 2026-02-27
**问题**: Slack 频道 401 认证错误
**核心矛盾**: 不同 session 类型对 auth 文件的访问权限不同

---

## Gateway 整体架构

```mermaid
flowchart TB
    subgraph User["用户层"]
        Rosetta["Rosetta"]
    end

    subgraph Channels["渠道层"]
        WebUI["WebUI<br/>(浏览器)"]
        SlackDM["Slack DM<br/>(私信)"]
        SlackChannel["Slack Channel<br/>(#基围虾0206)"]
    end

    subgraph Gateway["OpenClaw Gateway"]
        direction TB

        subgraph Sessions["Session 管理层"]
            direction LR
            MainSession["main session<br/>✅ 有 auth"]
            DMScope["dmScope: main<br/>(共享 main)"]
            ChannelSession["channel session<br/>❌ 无 auth"]
        end

        subgraph AuthStore["认证存储"]
            AuthProfiles["auth-profiles.json<br/>API Keys 存储"]
            Models["models 配置<br/>(provider + apiKey)"]
        end

        subgraph Agent["Agent 层"]
            AgentDefaults["agents.defaults<br/>默认配置"]
            Memory["MEMORY.md<br/>记忆文件"]
            Env[".env<br/>环境变量"]
        end
    end

    subgraph API["外部 API"]
        MiniMax["MiniMax API<br/>(需要 Authorization)"]
        Zai["Zai API"]
    end

    %% 连接关系
    Rosetta --> WebUI
    Rosetta --> SlackDM
    Rosetta --> SlackChannel

    WebUI --> MainSession
    SlackDM --> DMScope
    DMScope --> MainSession
    SlackChannel --> ChannelSession

    MainSession -.->|读取| AuthProfiles
    MainSession -.->|读取| AgentDefaults
    ChannelSession -.->|无法读取| AuthProfiles
    ChannelSession -.->|尝试读取| Models

    MainSession -->|带 Authorization| MiniMax
    ChannelSession -->|Authorization 缺失| MiniMax

    AgentDefaults -.-> Memory
    AgentDefaults -.-> Env
```

---

## Session 类型对比

```mermaid
flowchart LR
    subgraph Types["Session 类型"]
        direction TB

        subgraph Main["main session"]
            M1["WebUI"]
            M2["Slack DM<br/>(dmScope: main)"]
        end

        subgraph Isolated["独立 session"]
            C1["Slack Channel<br/>(#基围虾0206)"]
            C2["其他群聊"]
        end
    end

    subgraph AuthAccess["Auth 访问权限"]
        direction TB
        A1["✅ 读取 auth-profiles.json"]
        A2["✅ 读取 agents.defaults.auth"]
        A3["❌ 无法读取 auth"]
    end

    subgraph Result["结果"]
        direction TB
        R1["✅ 正常调用 API"]
        R2["❌ 401 错误"]
    end

    Main --> A1
    Main --> A2
    Isolated --> A3

    A1 --> R1
    A2 --> R1
    A3 --> R2
```

---

## 401 错误流程

```mermaid
sequenceDiagram
    participant User as 用户
    participant Slack as Slack #基围虾0206
    participant Channel as channel session
    participant Gateway as OpenClaw Gateway
    participant Auth as auth-profiles.json
    participant MiniMax as MiniMax API

    User->>Slack: 发送消息
    Slack->>Channel: 创建/复用 session

    Note over Channel: 独立 session<br/>无 auth 上下文

    Channel->>Gateway: 请求处理消息
    Gateway->>Channel: 需要调用 MiniMax

    Channel->>Auth: 尝试读取 API key
    Auth--xChannel: 403/无权限

    Note over Channel: 无法获取 key<br/>请求头无 Authorization

    Channel->>MiniMax: POST /anthropic<br/>Header: 无 Authorization
    MiniMax--xChannel: 401 Unauthorized

    Channel->>Gateway: 返回错误
    Gateway->>Slack: "401 authentication_error"
    Slack->>User: 显示错误
```

---

## 正常流程 (WebUI/DM)

```mermaid
sequenceDiagram
    participant User as 用户
    participant WebUI as WebUI / Slack DM
    participant Main as main session
    participant Gateway as OpenClaw Gateway
    participant Auth as auth-profiles.json
    participant MiniMax as MiniMax API

    User->>WebUI: 发送消息
    WebUI->>Main: 使用 main session

    Note over Main: dmScope: main<br/>共享 auth 上下文

    Main->>Gateway: 请求处理消息
    Gateway->>Main: 需要调用 MiniMax

    Main->>Auth: 读取 minimax:default key
    Auth-->>Main: sk-api-xxx

    Note over Main: 构造 Authorization header

    Main->>MiniMax: POST /anthropic<br/>Header: Authorization: Bearer sk-api-xxx
    MiniMax-->>Main: 200 OK + response

    Main->>Gateway: 返回结果
    Gateway->>WebUI: 显示回复
    WebUI->>User: 正常对话
```

---

## 配置层级关系

```mermaid
flowchart TB
    subgraph Config["openclaw.json 配置层级"]
        direction TB

        Root["根配置"]

        subgraph AuthConfig["auth 配置"]
            AuthProfiles["auth.profiles<br/>声明 provider + mode"]
            AuthFile["agents/main/agent/<br/>auth-profiles.json<br/>实际存储 API keys"]
        end

        subgraph ModelConfig["models 配置"]
            Providers["models.providers<br/>provider 详细配置"]
            ApiKey["models.providers.x.apiKey<br/>硬编码 API key"]
        end

        subgraph SessionConfig["session 配置"]
            DMScope["session.dmScope<br/>per-channel-peer / main"]
            SendPolicy["session.sendPolicy<br/>消息路由规则"]
        end

        subgraph AgentConfig["agents 配置"]
            Defaults["agents.defaults<br/>默认 agent 配置"]
            AuthInAgent["agents.defaults.auth<br/>⚠️ 无效配置"]
        end
    end

    Root --> AuthProfiles
    Root --> Providers
    Root --> DMScope
    Root --> Defaults

    AuthProfiles -.->|引用| AuthFile
    Providers --> ApiKey
    Defaults -.->|尝试添加| AuthInAgent

    DMScope -->|影响| SessionType

    subgraph SessionType["Session 类型"]
        Main["main session"]
        Channel["channel session"]
    end

    Main -.->|能读取| AuthFile
    Channel -.->|不能读取| AuthFile
```

---

## 关键发现

| 配置项 | 有效 | 影响范围 | 备注 |
|--------|------|---------|------|
| `session.dmScope: main` | ✅ | DM 会话 | 已修复 DM 问题 |
| `agents.defaults.auth` | ❌ | - | 无效配置键 |
| `models.providers.x.apiKey` | ✅ | 动态读取 | 之前配置可能未生效 |
| `auth.profiles` | ✅ | main session | channel session 无法读取 |

---

## 下一步思考方向

1. **为什么 `models.providers.minimax.apiKey` 没有生效？**
   - 配置格式是否正确？
   - 是否需要重启才能生效？
   - 是否被 `auth.profiles` 覆盖？

2. **如何让 channel session 读取 auth？**
   - 是否有 `session.auth` 配置？
   - 是否可以配置 `session.inheritAuth`？
   - 是否可以通过 hook 注入 auth？

3. **OpenClaw 的设计意图**
   - 为什么 channel session 隔离 auth？
   - 是否有安全考虑？
   - 官方推荐的做法是什么？
