# OpenClaw 项目架构详细分析

## 一、项目概述

OpenClaw 是一个多平台个人 AI 助理平台（当前版本 2026.1.30），核心功能是将多种即时通讯渠道（WhatsApp、Telegram、Discord、iMessage、Signal、Slack 等 22+ 渠道）与 AI Agent 进行桥接。用户可以通过任意消息渠道与 AI 助理进行交互，系统负责消息路由、会话管理、工具调用和多模态处理。

**技术栈：**
- 语言：TypeScript（ESM，严格模式）
- 运行时：Node.js 22+，Bun（开发/测试）
- 包管理：pnpm 10.23.0（Monorepo 工作区）
- 构建：TypeScript Compiler + Rolldown
- 测试：Vitest 4+（V8 覆盖率）
- 代码规范：Oxlint + Oxfmt（Rust 实现的高性能工具）
- 原生应用：Swift（iOS/macOS）、Kotlin（Android）

---

## 二、仓库顶层结构

```
openclaw/
├── src/                    # 核心源码（44 个模块，~305K 行 TypeScript）
├── extensions/             # 30 个渠道/功能扩展插件
├── apps/                   # 原生客户端（iOS、Android、macOS）
│   ├── ios/                #   Swift + XcodeGen
│   ├── android/            #   Kotlin + Gradle
│   ├── macos/              #   Swift Package Manager
│   └── shared/             #   跨平台共享代码（OpenClawKit）
├── docs/                   # Mintlify 文档站（docs.openclaw.ai）
├── skills/                 # 54 个可安装的技能插件
├── scripts/                # 80+ 构建/测试/运维脚本
├── packages/               # 工作区子包（clawdbot、moltbot）
├── ui/                     # Web 控制台（Vite + Lit Web Components）
├── Swabble/                # macOS 语音守护进程（Speech.framework）
├── vendor/                 # 第三方内嵌库（A2UI 规范）
├── test/                   # 集成/E2E 测试基础设施
├── .github/                # GitHub Actions CI/CD
├── patches/                # pnpm 补丁文件
└── git-hooks/              # Git 钩子脚本
```

---

## 三、核心架构设计

### 3.1 整体架构模式：Gateway-Centric（网关中心化）

OpenClaw 采用**网关中心化架构**，整个系统围绕一个长期运行的 Gateway 进程构建：

```
┌─────────────┐  ┌─────────────┐  ┌─────────────┐
│  Telegram    │  │  Discord     │  │  WhatsApp    │  ...（22+ 渠道）
│  Bot/Client  │  │  Bot/Client  │  │  Web Client  │
└──────┬───────┘  └──────┬───────┘  └──────┬───────┘
       │                 │                 │
       └─────────────────┼─────────────────┘
                         │  消息入站
                    ┌────▼────┐
                    │ Routing │  消息路由层
                    │  Layer  │  （渠道 → Agent 映射）
                    └────┬────┘
                         │
                    ┌────▼─────────────┐
                    │    Gateway       │  核心网关
                    │  (WebSocket +    │  - 会话管理
                    │   HTTP Server)   │  - Agent 调度
                    │  :18789          │  - 客户端认证
                    └────┬─────────────┘  - Hook 执行
                         │                - 配置热重载
              ┌──────────┼──────────┐
              │          │          │
         ┌────▼───┐ ┌───▼────┐ ┌──▼───────┐
         │ Agent  │ │ Agent  │ │  Canvas   │
         │Runtime │ │Runtime │ │  Host     │
         │(Pi)    │ │(Pi)    │ │  :18793   │
         └────────┘ └────────┘ └──────────┘
              │          │
         ┌────▼───┐ ┌───▼────┐
         │ Tools  │ │ Tools  │  Bash、浏览器、
         │ Skills │ │ Skills │  文件操作、MCP...
         └────────┘ └────────┘
```

**网关核心职责：**
- 统一管理所有 Agent 实例和会话
- WebSocket/HTTP 协议处理客户端连接（iOS/Android/macOS/Web UI）
- Token 认证（非 loopback 连接）
- 设备配对与审批
- 配置热重载
- 定时任务（Cron）调度
- OpenAI 兼容 API 层

### 3.2 消息流转路径

```
用户消息 → 渠道适配器（入站） → 消息规范化
    → 路由解析（确定 Agent + 会话）
    → 触发检测（是否满足自动回复条件）
    → Agent 执行（AI 推理 + 工具调用）
    → 回复生成（分块、模板、媒体处理）
    → 渠道适配器（出站） → 用户收到回复
```

---

## 四、源码模块详解（`src/`）

### 4.1 入口与 CLI 系统

| 文件/目录 | 用途 |
|-----------|------|
| `entry.ts` | Node.js 入口：环境初始化、argv 规范化、Profile 加载 |
| `index.ts` | 主模块导出 |
| `cli/` | CLI 框架（Commander.js） |
| `cli/program/` | 命令注册中心 |
| `cli/deps.ts` | 依赖注入容器（`CliDeps`：各渠道 send 函数） |
| `commands/` | 命令业务逻辑实现 |

**CLI 命令分组：**
- `agent` — Agent 创建、运行、列表、身份管理
- `message` — 消息发送、广播、线程、反应、置顶
- `configure` — 交互式配置向导
- `onboard` — 初始化引导流程
- `status` / `health` — 状态查询与健康检查
- `doctor` — 全面诊断（配置、认证、沙箱、工作区、迁移）
- `gateway` — 网关启动/停止/状态
- `channels` — 渠道枚举与状态
- `models` — 模型列表与选择
- `sessions` — 会话管理
- `sandbox` — 沙箱控制
- `browser` — 浏览器自动化
- `nodes` — 节点执行（Canvas、相机等）
- `plugins` — 插件安装/更新/列表
- `daemon` — 守护进程管理
- `tui` — 终端交互界面

### 4.2 Agent 系统（`src/agents/`）

这是系统最核心的模块（~1500+ 文件），负责 AI Agent 的运行时管理。

**Agent 执行引擎：**
- `pi-embedded-runner.ts` — 主要的 PI Agent 嵌入式运行器
- `pi-embedded-subscribe.ts` — 会话订阅与流式输出
- `cli-runner.ts` — CLI 后端执行

**工具系统：**
- `pi-tools*.ts` — Bash 执行、文件操作、进程管理
- `bash-tools*.ts` — Bash 进程控制、PTY 管理
- `openclaw-tools*.ts` — 渠道消息发送、会话状态查询

**模型与认证：**
- `model-auth.ts` — 多提供商认证（Anthropic、OpenAI、Google、Bedrock 等）
- `model-selection.ts` — 模型选择逻辑
- `model-fallback.ts` — 降级策略
- `auth-profiles*.ts` — 认证配置管理
- `model-catalog.ts` — 模型目录

**系统提示词：**
- `system-prompt.ts` — 系统提示词构建器
- `system-prompt-params.ts` — 参数化提示词

**子 Agent：**
- `subagent-*.ts` — 子 Agent 的生成、注册、公告

**会话管理：**
- `session-write-lock.ts` — 会话写锁
- `compaction.ts` — 会话压缩（上下文窗口管理）
- `context-window-guard.ts` — 上下文限制保护

**沙箱：**
- `sandbox*.ts` — 沙箱配置（Docker 隔离或子进程隔离）

### 4.3 渠道系统

#### 4.3.1 核心渠道实现（每渠道独立目录）

| 渠道 | 目录 | 底层库 | 关键文件 |
|------|------|--------|----------|
| Telegram | `src/telegram/` | grammy | `bot.ts`, `send.ts`, `monitor.ts` |
| Discord | `src/discord/` | discord-api-types | `send.ts`, `monitor.ts`, `targets.ts` |
| Slack | `src/slack/` | @slack/bolt | `send.ts`, `monitor/`, `http/` |
| Signal | `src/signal/` | signal-cli wrapper | `client.ts`, `monitor.ts`, `daemon.ts` |
| iMessage | `src/imessage/` | BlueBubbles | `client.ts`, `send.ts`, `monitor.ts` |
| WhatsApp | `src/web/` | @whiskeysockets/baileys | `session.ts`, `auto-reply/`, `login-qr.ts` |
| LINE | `src/line/` | @line/bot-sdk | 消息收发 |

每个渠道实现遵循统一的适配器模式：
- **入站（Monitor）**：监听平台消息 → 规范化 → 转发到路由层
- **出站（Send）**：接收 Agent 回复 → 平台格式化 → 发送

#### 4.3.2 共享渠道基础设施（`src/channels/`）

```
channels/
├── plugins/           # 渠道插件架构
│   ├── types.ts       #   ChannelPlugin 接口定义
│   ├── types.adapters.ts  # ChannelMessagingAdapter 等适配器类型
│   ├── catalog.ts     #   插件目录
│   ├── load.ts        #   插件加载器
│   ├── onboarding/    #   渠道引导流程
│   ├── status-issues/ #   健康检查
│   └── normalize/     #   目标/用户规范化
├── allowlists/        # 白名单机制（谁可以使用机器人）
├── registry.ts        # 渠道元数据注册表
├── dock.ts            # 渠道能力声明（功能、默认值、群组提及模式）
├── mention-gating.ts  # 群组中要求 @提及
├── command-gating.ts  # 命令授权
├── typing.ts          # 输入指示器
├── ack-reactions.ts   # 确认反应
└── sender-identity.ts # 发送者身份识别
```

### 4.4 路由系统（`src/routing/`）

将入站消息映射到正确的 Agent 和会话：

- `resolve-route.ts` — 核心路由逻辑
  - 匹配维度：peer（DM/群组）、guild（Discord）、team（Slack）、account、channel、默认
- `session-key.ts` — 会话 Key 生成（持久化会话标识）
- `bindings.ts` — 路由绑定配置

### 4.5 网关（`src/gateway/`）

中央服务器，管理所有 Agent、渠道和客户端连接。

```
gateway/
├── server.impl.ts       # 主服务器实现
├── server.ts            # 服务器导出
├── protocol/            # WebSocket/HTTP 协议定义
├── server-methods/      # 方法处理器
├── server-chat.ts       # 聊天操作
├── server-channels.ts   # 渠道状态/控制
├── server-sessions.ts   # 会话 CRUD
├── server-agents.ts     # Agent 列表/生成
├── server-cron.ts       # 定时任务
├── server-reload.ts     # 配置热重载
├── client.ts            # 客户端连接管理
├── auth.ts              # 认证/授权
├── hooks.ts             # Hook 执行引擎
├── broadcast.ts         # 广播消息到客户端
├── node-registry.ts     # 设备节点注册
├── control-ui.ts        # 控制台 WebSocket
├── openai-http.ts       # OpenAI 兼容 API 层
└── openresponses-http.ts # OpenResponses 兼容层
```

### 4.6 配置系统（`src/config/`）

基于 Zod 的类型安全配置管理：

```
config/
├── config.ts              # 主配置加载器
├── io.ts                  # 文件 I/O
├── paths.ts               # 配置文件路径
├── validation.ts          # Zod 校验
├── defaults.ts            # 默认值
├── env-substitution.ts    # ${ENV} 变量替换
├── includes.ts            # 配置合并/引入
├── legacy.migrations.*.ts # 历史配置迁移
├── types.base.ts          # 基础配置结构
├── types.agents.ts        # Agent 配置定义
├── types.channels.ts      # 渠道配置
├── types.gateway.ts       # 网关配置
├── types.hooks.ts         # Hook 定义
├── types.models.ts        # 模型/认证配置
├── types.sandbox.ts       # 沙箱配置
├── types.tools.ts         # 工具策略
├── zod-schema.core.ts     # 核心校验规则
├── zod-schema.providers-*.ts  # 各提供商 Schema
└── zod-schema.agent-runtime.ts # Agent 运行时规则
```

**配置特性：**
- Zod Schema 校验，确保类型安全
- 支持 `${ENV_VAR}` 环境变量替换
- 支持配置文件合并（includes）
- 历史版本迁移（legacy migrations）
- 运行时热重载

### 4.7 自动回复系统（`src/auto-reply/`）

处理入站消息触发和回复生成的完整流水线：

```
auto-reply/
├── reply.ts              # 主回复调度器
├── inbound.ts            # 入站消息处理
├── envelope.ts           # 消息信封封装
├── dispatch.ts           # 分发到 Agent
├── reply/
│   ├── history.ts        #   会话历史
│   ├── triggers.ts       #   回复触发检测
│   ├── directive.ts      #   内联指令（#model、#elevated 等）
│   └── queue.ts          #   消息排队
├── command-control.ts    # 内联命令解析
├── command-detection.ts  # 命令检测
├── media-note.ts         # 媒体消息注解
├── chunk.ts              # 消息分块/拆分
└── model.ts              # 模型选择
```

### 4.8 插件系统（`src/plugins/` + `src/plugin-sdk/`）

**插件 SDK（`src/plugin-sdk/index.ts`）导出约 80 个类型和工具函数：**
- 渠道适配器：认证、配置、消息收发、流式传输、线程、安全
- 网关类型：请求处理器、协议
- 插件运行时：HTTP 路由、配置 Schema

**插件管理：**
- `loader.ts` — 从 `extensions/` 加载插件
- `registry.ts` — 插件注册表
- `install.ts` / `update.ts` — 插件生命周期
- `discovery.ts` — 插件发现
- `runtime/` — 运行时执行环境

**插件开发模式：**
1. 创建 `openclaw.plugin.json` + `package.json`（含 `openclaw.extensions` 元数据）
2. 入口文件导出 `ChannelPlugin` 或工具配置
3. 运行时通过 `jiti` 别名解析 `openclaw/plugin-sdk`
4. 依赖独立管理，不使用 `workspace:*`

### 4.9 其他核心模块

| 模块 | 路径 | 用途 |
|------|------|------|
| 媒体处理 | `src/media/` | 文件下载、MIME 检测、图像变换、音频处理 |
| 媒体理解 | `src/media-understanding/` | 图像/视频 AI 分析 |
| 浏览器自动化 | `src/browser/` | Playwright 集成、CDP 协议、可访问性快照 |
| 记忆系统 | `src/memory/` | 向量嵌入（Gemini、OpenAI、sqlite-vec、LanceDB） |
| 终端 UI | `src/tui/` | 交互式终端界面（组件、主题、命令） |
| 终端工具 | `src/terminal/` | ANSI 调色板、表格、进度条 |
| 文本转语音 | `src/tts/` | TTS 集成 |
| 定时任务 | `src/cron/` | Cron 调度 |
| 安全 | `src/security/` | 审批、门控逻辑 |
| 基础设施 | `src/infra/` | 环境、网络端口、进程执行、Tailscale/SSH 隧道、mDNS |
| 配对 | `src/pairing/` | 设备配对机制 |
| 日志 | `src/logging/` | 结构化日志传输 |
| Canvas | `src/canvas-host/` | A2UI 渲染宿主 |

---

## 五、扩展插件系统（`extensions/`）

### 5.1 渠道扩展（17 个）

| 扩展 | 说明 |
|------|------|
| discord, telegram, slack, signal, whatsapp, imessage, line | 核心渠道对应的扩展包 |
| msteams | Microsoft Teams |
| matrix | Matrix 协议 |
| mattermost | Mattermost |
| googlechat | Google Chat |
| nextcloud-talk | Nextcloud Talk |
| zalo, zalouser | Zalo 越南即时通讯 |
| bluebubbles | BlueBubbles iMessage 桥接 |
| nostr | NOSTR 去中心化协议 |
| tlon | Tlon（Urbit 社区） |
| twitch | Twitch 直播平台 |

### 5.2 功能扩展（13 个）

| 扩展 | 说明 |
|------|------|
| voice-call | 语音通话 |
| memory-core, memory-lancedb | 记忆后端 |
| lobster | 安全代码执行 |
| llm-task | LLM 任务执行 |
| open-prose | 文本分析 |
| diagnostics-otel | OpenTelemetry 诊断 |
| copilot-proxy | GitHub Copilot 代理 |
| google-antigravity-auth | Google 认证 |
| google-gemini-cli-auth | Gemini CLI 认证 |
| minimax-portal-auth | MiniMax 认证 |
| qwen-portal-auth | 通义千问认证 |

---

## 六、原生客户端（`apps/`）

### 6.1 macOS 应用

- **技术栈：** Swift 6.2 + SwiftUI + Swift Package Manager
- **形态：** 菜单栏应用（Menubar App）
- **功能：** 内嵌 Gateway、设备配对、Canvas WebView 渲染
- **协议：** 从 TypeScript 自动生成 Swift 协议模型

### 6.2 iOS 应用

- **技术栈：** Swift + SwiftUI + XcodeGen
- **构建：** `project.yml` 生成 Xcode 项目
- **功能：** 网关 WebSocket 客户端、设备配对、Canvas 渲染
- **CI：** Fastlane 自动化

### 6.3 Android 应用

- **技术栈：** Kotlin + Jetpack Compose + Gradle
- **功能：** 网关 WebSocket 客户端

### 6.4 共享代码（`apps/shared/`）

- **OpenClawKit：** 跨 iOS/macOS 的共享框架（类型、协议模型、配置）
- **MoltbotKit：** 共享 Agent 运行逻辑

---

## 七、技能系统（`skills/`）

54 个可安装的 Agent 技能，按领域分类：

| 分类 | 技能示例 |
|------|----------|
| 生产力 | 1password, apple-notes, apple-reminders, bear-notes, notion, obsidian |
| 开发 | coding-agent, github |
| 媒体 | camsnap, gifgrep, openai-image-gen, openai-whisper |
| 集成 | discord, himalaya (email), imsg |
| 工具 | tmux, local-places, video-frames, clawhub |

---

## 八、测试体系

### 8.1 测试框架与配置

- **框架：** Vitest 4+，V8 覆盖率
- **覆盖率阈值：** 行覆盖 70%、函数覆盖 70%、分支覆盖 55%、语句覆盖 70%
- **并行度：** 最多 16 个 Worker（CI 中 2-3 个）
- **超时：** 120 秒（Windows 180 秒）

### 8.2 测试层级

| 配置文件 | 用途 | 运行方式 |
|----------|------|----------|
| `vitest.config.ts` | 单元 + 集成测试 | `pnpm test` |
| `vitest.e2e.config.ts` | E2E 测试 | `pnpm test:e2e` |
| `vitest.live.config.ts` | 实际 API 测试 | `OPENCLAW_LIVE_TEST=1 pnpm test:live` |
| `vitest.extensions.config.ts` | 扩展测试 | 自动包含 |
| `vitest.gateway.config.ts` | 网关测试 | 自动包含 |

### 8.3 Docker 测试

- `pnpm test:docker:live-models` — 模型提供商实际调用
- `pnpm test:docker:live-gateway` — 网关实际运行
- `pnpm test:docker:onboard` — 完整引导流程
- `pnpm test:docker:plugins` — 插件系统

---

## 九、CI/CD 与构建系统

### 9.1 GitHub Actions 工作流

| 工作流 | 用途 |
|--------|------|
| `ci.yml` | 主流水线：安装检查、lint、构建、测试、格式化 |
| `formal-conformance.yml` | TLA+ 形式模型一致性检查（信息性） |
| `docker-release.yml` | Docker 镜像发布 |
| `install-smoke.yml` | 安装冒烟测试 |
| `auto-response.yml` | PR/Issue 自动回复 |
| `workflow-sanity.yml` | 工作流自检 |

### 9.2 构建命令

```bash
pnpm install          # 安装依赖
pnpm build            # TypeScript 编译 + Canvas 打包 + Hook 元数据
pnpm lint             # Oxlint 检查
pnpm format           # Oxfmt 格式化
pnpm test             # Vitest 单元测试
pnpm test:coverage    # 覆盖率报告
pnpm test:e2e         # E2E 测试
```

### 9.3 发布渠道

| 渠道 | 说明 |
|------|------|
| stable | 标签发布（`vYYYY.M.D`），npm dist-tag `latest` |
| beta | 预发布标签（`vYYYY.M.D-beta.N`），npm dist-tag `beta` |
| dev | `main` 分支最新（无标签，git checkout） |

---

## 十、安全架构

### 10.1 形式化验证

- 使用 **TLA+** 形式化模型验证安全策略
- 外部仓库：`vignesh07/openclaw-formal-models`
- CI 中进行一致性检查（信息性，非阻塞）

### 10.2 运行时安全

- **白名单机制：** 控制谁可以使用机器人
- **命令门控：** 命令级别的授权控制
- **审批流程：** 高风险操作（如 `nodes.run`）需要审批
- **沙箱隔离：** Docker 容器或子进程隔离
- **工具策略：** 可配置的工具访问权限

### 10.3 认证体系

- Gateway Token 认证（非 loopback 连接）
- 设备配对与审批存储
- 多提供商 OAuth（Anthropic、OpenAI、Google、GitHub Copilot 等）
- 凭证存储：`~/.openclaw/credentials/`

---

## 十一、关键设计模式

### 11.1 依赖注入

通过 `createDefaultDeps()` 提供渠道 send 函数等运行时依赖：

```typescript
// src/cli/deps.ts
interface CliDeps {
  sendTelegram: SendFunction
  sendDiscord: SendFunction
  sendSlack: SendFunction
  // ...所有渠道
}
```

### 11.2 渠道适配器模式

所有渠道实现统一的 `ChannelPlugin` / `ChannelMessagingAdapter` 接口：

```typescript
interface ChannelPlugin {
  // 渠道元数据
  dock: ChannelDock
  // 入站消息监听
  monitor(): AsyncIterable<InboundMessage>
  // 出站消息发送
  send(message: OutboundMessage): Promise<void>
  // 健康检查
  status(): Promise<ChannelStatus>
}
```

### 11.3 配置驱动

系统行为高度可配置，采用 Zod Schema 驱动的类型安全配置：
- Agent 定义与行为
- 渠道连接参数
- 路由绑定规则
- 工具与技能策略
- Hook 定义
- 沙箱策略

### 11.4 Hook 系统

可扩展的生命周期钩子，用于自定义行为：
- 消息前/后处理
- Agent 启动/停止
- 配置变更
- 内置 Hook（如 Gmail 监听）

### 11.5 会话路由

基于多维度的消息路由，确定消息归属的 Agent 和会话：
- Peer（DM/群组）
- Guild（Discord 服务器）
- Team（Slack 工作区）
- Account（账户）
- Channel（渠道）
- 默认路由

---

## 十二、A2UI（Agent-to-User Interface）

`vendor/a2ui/` 中包含 Agent 对用户界面的声明式规范：

- **版本：** 0.8（当前）和 0.9（开发中）
- **特性：** 安全优先、LLM 友好、框架无关
- **渲染器：** Angular 和 Lit（Web Components）
- **用途：** Agent 可以声明式地渲染丰富的 UI 界面

---

## 十三、Web 控制台（`ui/`）

- **技术栈：** Vite + Lit（Web Components）
- **功能：** 聊天、配置、节点管理、会话查看
- **端口：** 默认 `localhost:18789`
- **构建：** `pnpm ui:build`（独立于主构建）

---

## 十四、协议生成

TypeScript 定义 → Swift/Kotlin 模型的自动生成流程：

```bash
pnpm protocol:gen        # 生成协议 Schema
pnpm protocol:gen:swift  # 生成 Swift 协议模型
pnpm protocol:check      # 检查协议一致性
```

确保 Gateway WebSocket 协议在所有平台客户端之间保持一致。

---

## 十五、关键数据流总结

### 消息处理流

```
1. 用户在 Telegram/Discord/... 发送消息
2. 对应渠道的 Monitor 捕获消息
3. 消息经过规范化处理（sender、target、media）
4. Routing 层解析路由（peer → agent + session）
5. Allowlist 检查（是否有权限）
6. 触发检测（mention-gating、command-detection）
7. Auto-reply 系统接管：
   a. 构建 Envelope（消息信封）
   b. 加载会话历史
   c. 检查内联指令（#model、#elevated）
   d. 调度到 Agent Runtime
8. Agent（Pi 嵌入式运行器）执行：
   a. 加载系统提示词
   b. AI 推理（调用模型 API）
   c. 工具调用（Bash、文件、浏览器、技能...）
   d. 生成回复
9. 回复后处理：
   a. 消息分块（chunk）
   b. 模板替换
   c. 媒体附件处理
10. 通过渠道 Send 函数发出回复
11. 会话状态持久化
```

### 网关连接流

```
1. 客户端（iOS/Android/macOS/Web UI）连接 WebSocket
2. Token 认证（非 loopback 需要）
3. 设备配对审批
4. 建立双向通信通道
5. 客户端可以：
   - 发送/接收聊天消息
   - 查看/管理会话
   - 配置 Agent
   - 查看渠道状态
   - 执行管理命令
```

---

## 十六、项目统计

| 指标 | 数值 |
|------|------|
| TypeScript 源码行数 | ~305,000 |
| 核心模块数 | 44 |
| 扩展插件 | 30 |
| 技能插件 | 54 |
| 支持渠道 | 22+ |
| 脚本 | 80+ |
| 测试覆盖率要求 | 70% (行/函数/语句), 55% (分支) |
| Node.js 要求 | >= 22.12.0 |
| 主要依赖 | 51 生产依赖 + 20 开发依赖 |
| 原生客户端 | 3（iOS、Android、macOS） |
