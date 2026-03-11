---
layout: section
---

# 第一章

## OpenClaw 核心架构解析

构建企业级自主智能体

---
layout: center
---

# 什么是 OpenClaw？

OpenClaw 是一个**开源、自托管**的 AI Agent 框架，能够通过各类消息应用执行真实世界的任务。

<v-clicks>

- 🌟 **GitHub 29.7 万+ Star**（2026年3月初）
- 🏠 **本地优先** — 数据不离开你的设备
- 🔓 **模型无关** — GPT、Claude、Gemini、Ollama……
- 💬 **多频道** — WhatsApp、Telegram、飞书、Discord……
- 🛠 **100+ 内置技能** — 文件、代码、浏览器……

</v-clicks>

---
layout: two-cols-header
---

# 系统架构

::left::

**OpenClaw 采用「分层架构」设计，兼顾极简理念与扩展性**

<v-clicks>

- **👤 连接层 (Connection Layer)**
  全渠道原生接入，将 AI 能力无缝嵌入现有办公协同软件。
- **🔀 统一网关 (Gateway)**
  核心中枢：负责协议转换、任务路由与多层级安全审计。
- **🤖 执行引擎 (Runtime)**
  逻辑核心：基于 ReAct 范式，协调模型推理与工具调用。
- **🏗 基础设施 (Infra)**
  能力支撑：提供即插即用的 Skills 插件库和持久化记忆。

</v-clicks>

::right::

```mermaid {scale: 0.70}
graph TD
  User["👤 用户"] -->|消息| Channel["💬 消息频道"]
  Channel --> Gateway["🔀 Gateway 网关"]
  Gateway --> Agent["🤖 Agent Runtime"]
  Agent --> LLM["🧠 LLM 大模型"]
  Agent --> Tools["🛠 Skills 技能"]
  Agent --> Memory["💾 Memory 记忆"]
```

<style>
.two-cols-header {
  column-gap: 2rem;
}
</style>


---
layout: two-cols-header
---

# 核心模块 1 · Gateway 网关

::left::

**核心功能**

<v-clicks>

- **🔄 协议转换**：IM 平台私有协议实时转为标准指令。
- **📦 状态维护**：管理 Session 确保交互持久连续。
- **🔌 插件驱动**：支持自定义 Adapter 适配各种通讯协议。

</v-clicks>

<v-click>

**全渠道生态**

| 适配渠道 | 支持平台 |
|:---|:---|
| **企业协同** | **飞书 (Feishu / Lark)** · Slack · Teams · Google Chat |
| **即时通讯** | Telegram · Discord · WhatsApp · Signal · LINE |
| **更多支持** | Matrix · Mattermost · IRC · Nostr · WebChat |

</v-click>

::right::

<v-click>

**架构价值**

> “一次编写，多端分发” 屏蔽底层协议差异，让 Agent 逻辑与通讯平台深度解耦。

</v-click>

<v-click>

```json
// 配置示例 (~/.openclaw/openclaw.json)
{
  "channels": {
    "feishu": {
      "accounts": {
        "main": {
          "appId": "cli_xxx",
          "appSecret": "xxx",
          "botName": "我的AI助手"
        }
      },
      "dmPolicy": "pairing",
      "enabled": true
    }
  }
}
```

</v-click>

<style>
.two-cols-header {
  column-gap: 2rem;
}
.slidev-font-mono {
  font-size: 0.85em !important;
}
td, th {
  padding: 0.5rem 0.2rem !important;
  font-size: 0.9rem;
}
</style>

---
layout: two-cols-header
---

# 核心模块 2 · Agent Runtime 执行引擎

基于 ReAct（Reasoning + Acting）架构，驱动 AI 自主决策

::left::

```mermaid {scale: 0.48}
sequenceDiagram
  participant U as 用户
  participant G as Gateway
  participant A as Agent Runtime
  participant L as LLM
  participant T as 技能工具
  U->>G: 发送消息
  G->>A: 路由请求
  A->>L: 逻辑推理
  L->>A: 决定调用工具
  A->>T: 执行工具
  T->>A: 返回结果
  A->>L: 继续推理 (循环)
  L->>A: 最终回答
  A->>G: 返回响应
  G->>U: 发送消息
```

::right::

<div class="flex flex-col gap-4 mt-8 ml-4">
<v-clicks>

<FeatureCard color="blue" icon="🧠" title="Reasoning">
  分析用户意图，拆解执行步骤。
</FeatureCard>

<FeatureCard color="green" icon="⚡" title="Acting">
  根据决策，准确调用技能。
</FeatureCard>

<FeatureCard color="orange" icon="👁" title="Observing">
  分析产出结果，更新认知。
</FeatureCard>

</v-clicks>
</div>

> *"Think before you act, and learn from what you see."*

<style>
blockquote {
  margin-top: 2rem;
  text-align: center;
  font-size: 0.875rem;
  font-family: serif;
  opacity: 0.4;
  border-left: none;
  background: transparent;
}
.two-cols-header {
  column-gap: 2rem;
}
</style>

---
layout: two-cols-header
---

# 核心模块 3 · Skills 技能系统

Skills 是 OpenClaw 能力的核心扩展点。

::left::

<v-clicks>

- 📁 **文件系统** — 读写、搜索、批量操作
- 💻 **代码执行** — Python / JS / Bash，沙箱隔离
- 🌐 **浏览器控制** — 网页浏览、表单填写、截图
- 🔌 **API 调用** — HTTP 请求、SQL/NoSQL、邮件日历
- 🧩 **插件扩展** — 插件市场，AI 自主编写新技能
- ⏰ **定时任务** — 心跳触发，支持设置定时器

</v-clicks>

::right::

<v-click>

```markdown
---
name: hello_world
description: A simple skill that says hello.
---
# Hello World Skill
When the user asks for a greeting, use the `echo` tool to say 
"Hello from your custom skill!".

# 运行指令
1. 监听用户打招呼的意图
2. 结合 echo 工具输出欢迎语
```

<Callout>
  💡 OpenClaw 技能采用 SKILL.md 格式，将 YAML 元数据与自然语言指令结合，赋予 AI 执行特定任务的能力。
</Callout>

</v-click>

<style>
.two-cols-header {
  column-gap: 2rem;
}
</style>

---
layout: two-cols-header
---

# 核心模块 4 · Memory 持久记忆

记忆系统让 OpenClaw 真正「认识」你。

::left::

<div class="w-full max-w-[420px] overflow-hidden">

```json
// 自动化记忆沉淀配置
"agents": {
  "defaults": {
    "compaction": {
      "memoryFlush": {
        "enabled": true,
        "softThresholdTokens": 4000,
        "systemPrompt": "Session nearing compaction. Store durable memories now.",
        "prompt": "Write any lasting notes to memory/YYYY-MM-DD.md; reply with NO_REPLY if nothing to store."
      }
    },
    "memorySearch": {
      "provider": "openai",
      "model": "text-embedding-3-small"
    }
  }
}
```

</div>

<Callout>
  💡 OpenClaw 会自动将对话精华沉淀为 Markdown 文件，并通过向量搜索实现长期记忆。
</Callout>

::right::

**三层记忆架构：**

<v-clicks>

**🗨 Session Memory** — 对话上下文 + 长期偏好

**📚 Knowledge Base** — 向量搜索，支持导入文档/笔记

**📝 File Memory** — 结构化持久化，每日日记与待办

</v-clicks>

<v-click>

<Callout type="success" mt="8">
💡 只需说「按之前的风格写」，OpenClaw 会自动调取你的偏好，无需重复说明。
</Callout>

</v-click>

<style>
.two-cols-header {
  column-gap: 2rem;
}
.col-right {
  min-width: 0;
  max-width: 100%;
  overflow-x: hidden;
}
.col-right pre {
  overflow-x: auto;
  max-width: 100%;
  box-sizing: border-box;
}
</style>