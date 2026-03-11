---
layout: center
class: text-center
---

# 第一章

## OpenClaw 核心架构解析

构建企业级自主智能体 (Autonomous Agents) 🦞

---
layout: presenter
presenterImage: './images/favicon.svg'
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
layout: default
---

# 系统架构

<div class="grid grid-cols-2 gap-8 mt-8">
<div>

OpenClaw 采用**分层架构**设计，兼顾极简理念与扩展性。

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

</div>
<div class="flex justify-center items-center">

```mermaid {scale: 0.65}
graph TD
  User["👤 用户"] -->|消息| Channel["💬 消息频道"]
  Channel --> Gateway["🔀 Gateway 网关"]
  Gateway --> Agent["🤖 Agent Runtime"]
  Agent --> LLM["🧠 LLM 大模型"]
  Agent --> Tools["🛠 Skills 技能"]
  Agent --> Memory["💾 Memory 记忆"]
```

</div>
</div>

---

# 核心模块 1 · Gateway 网关

<div class="flex gap-16 mt-8">
<div class="w-[55%]">

<div class="font-bold text-lg mb-4">核心功能</div>
<v-clicks>

- **🔄 协议转换**：IM 平台私有协议实时转为标准指令。
- **📦 状态维护**：管理 Session 确保交互持久连续。
- **🔌 插件驱动**：支持自定义 Adapter 适配各种通讯协议。

</v-clicks>

<v-click>

<div class="mt-12">

<div class="font-bold text-lg mb-4">全渠道生态</div>
<div class="text-xs opacity-80 mt-2">

| 适配渠道 | 支持平台 |
|:---|:---|
| **企业协同** | **飞书 (Feishu / Lark)** · Slack · Teams · Google Chat |
| **即时通讯** | Telegram · Discord · WhatsApp · Signal · LINE |
| **更多支持** | Matrix · Mattermost · IRC · Nostr · WebChat |

</div>
</div>

</v-click>

</div>
<div class="w-[45%] flex flex-col gap-6">

<v-click>

<div>
  <div class="text-sm font-bold mb-1 opacity-50">架构价值</div>
  <div class="text-lg font-bold leading-tight">“一次编写，多端分发”</div>
  <div class="text-sm opacity-70 mt-2">
  屏蔽底层协议差异，让 Agent 逻辑与通讯平台深度解耦。
  </div>
</div>

</v-click>

<v-click>

<div>
  <div class="text-sm font-bold mb-2 opacity-50">配置示例 (~/.openclaw/openclaw.json)</div>

```json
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
</div>

</v-click>

</div>
</div>

---

# 核心模块 2 · Agent Runtime 执行引擎

<div class="text-sm mb-4 opacity-70">基于 ReAct（Reasoning + Acting）架构，驱动 AI 自主决策</div>

<div class="flex gap-12 mt-4">
<div class="w-[62%] flex justify-center items-center overflow-hidden">

```mermaid {scale: 0.50}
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

</div>
<div class="w-[38%] flex flex-col gap-3 justify-center">

<v-clicks>

<div class="bg-blue-500/15 border border-blue-500/20 rounded-xl p-3 flex items-center gap-4">
  <div class="text-3xl">🧠</div>
  <div>
    <div class="font-bold text-sm">Reasoning</div>
    <div class="text-[10px] leading-tight opacity-80 mt-1">分析用户意图，拆解执行步骤。</div>
  </div>
</div>

<div class="bg-green-500/15 border border-green-500/20 rounded-xl p-3 flex items-center gap-4">
  <div class="text-3xl">⚡</div>
  <div>
    <div class="font-bold text-sm">Acting</div>
    <div class="text-[10px] leading-tight opacity-80 mt-1">根据决策，准确调用技能。</div>
  </div>
</div>

<div class="bg-orange-500/15 border border-orange-500/20 rounded-xl p-3 flex items-center gap-4">
  <div class="text-3xl">👁</div>
  <div>
    <div class="font-bold text-sm">Observing</div>
    <div class="text-[10px] leading-tight opacity-80 mt-1">分析产出结果，更新认知。</div>
  </div>
</div>

</v-clicks>

<div class="mt-4 text-center text-[10px] italic opacity-30">
  "Think before you act, and learn from what you see."
</div>

</div>
</div>

---
layout: default
---

# 核心模块 3 · Skills 技能系统

<div class="flex gap-16 mt-8">
<div class="w-1/2">

Skills 是 OpenClaw 能力的核心扩展点。

<v-clicks>

- 📁 **文件系统** — 读写、搜索、批量操作
- 💻 **代码执行** — Python / JS / Bash，沙箱隔离
- 🌐 **浏览器控制** — 网页浏览、表单填写、截图
- 🔌 **API 调用** — HTTP 请求、SQL/NoSQL、邮件日历
- 🧩 **插件扩展** — 插件市场，AI 自主编写新技能
- ⏰ **定时任务** — 心跳触发，支持设置定时器

</v-clicks>

</div>
<div class="w-1/2">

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

<div class="mt-4 text-[10px] opacity-40">
  💡 OpenClaw 技能采用 <b>SKILL.md</b> 格式，<br>将 YAML 元数据与自然语言指令结合，赋予 AI 执行特定任务的能力。
</div>

</div>
</div>

---
layout: default
---

# 核心模块 4 · Memory 持久记忆

<div class="flex gap-10 mt-8 flex-row-reverse">
<div class="w-1/2">

记忆系统让 OpenClaw 真正「认识」你。

**三层记忆架构：**

<v-clicks>

**🗨 Session Memory** — 对话上下文 + 长期偏好

**📚 Knowledge Base** — 向量搜索，支持导入文档/笔记

**📝 File Memory** — 结构化持久化，每日日记与待办

</v-clicks>

<v-click>

> 💡 只需说「按之前的风格写」，OpenClaw 会自动调取你的偏好，无需重复说明。

</v-click>

</div>
<div class="w-1/2">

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

<div class="mt-4 text-[10px] opacity-40">
  💡 OpenClaw 会自动将对话精华沉淀为 Markdown 文件，<br>并通过向量搜索实现长期记忆。
</div>

</div>
</div>
