---
layout: section
---

# 第二章

## 安装部署与配置指南

建立本地运行环境与飞书通道接入 🍎

---
layout: two-cols-header
---

# 环境准备

::left::

在 macOS 上快速部署 OpenClaw 的首选方式是官方一键脚本。

**系统要求**

<v-clicks>

- Node.js v22+（运行 `node --version` 确认）
- 4GB+ RAM / 2GB+ 存储空间

</v-clicks>

<v-click>

> 💡 **小贴士：** 推荐使用 `nvm` 管理 Node 版本，避免全局包权限问题。

</v-click>

::right::

<v-click>

```bash
# 1. 一键安装 OpenClaw
curl -fsSL https://openclaw.ai/install.sh | bash

# 2. 运行入门向导
openclaw onboard --install-daemon

# 3. 检查网关
openclaw gateway status

# 4. 打开控制台 UI
openclaw dashboard
```

</v-click>

<style>
.two-cols-header {
  column-gap: 2rem;
}
</style>

---
layout: two-cols-header
---

# 配置 1：接入大语言模型 (LLM)

::left::

<v-clicks>

```bash
# CLI 配置
openclaw onboard --auth-choice zai-api-key
```

```json
// ~/.openclaw/openclaw.json
{
  "env": {
    "ZAI_API_KEY": "your-zai-api-key"
  },
  "agents": {
    "defaults": {
      "model": {
        "primary": "zai/glm-4.7-flash"
      }
    }
  }
}
```

</v-clicks>

::right::

<v-click>

为什么选择智谱 GLM-4.7-Flash？

- 🇨🇳 国内直连，无需代理
- 💰 按量计费，个人使用成本极低
- ⚡ 部署流程指令明确，无需复杂推理，Flash 速度更快、更够用

</v-click>

<v-click>

**获取 API Key：**
1. 访问 [z.ai](https://z.ai/manage-apikey/apikey-list) 控制台
2. 注册 → 创建 API Key → 记录为 `ZAI_API_KEY`

</v-click>


<style>
.two-cols-header {
  column-gap: 2rem;
}
</style>

---
layout: two-cols-header
---

# 配置 2：接入飞书频道 · 概览

飞书（大陆版）通过 **WebSocket 长连接**接收消息，无需公网地址。

::left::

**接入分为四个阶段：**

<v-clicks>

- **① 安装插件** — 飞书是独立插件，需单独安装
- **② 创建飞书应用** — 在飞书开放平台配置机器人
- **③ 配置 OpenClaw** — 填写凭证，写入配置文件
- **④ 配对审批** — 首次对话需通过安全确认

</v-clicks>

::right::

<v-click>

```bash
# 第一步：安装飞书插件
openclaw plugins install @openclaw/feishu

# 第二步：添加飞书频道（向导引导输入凭证）
# ⚠️ 须在创建飞书应用并记录凭证后执行
openclaw channels add

# 确认插件已加载
openclaw gateway status
```

</v-click>

<v-click>

<Callout type="warning">
💡 运行 <code>openclaw channels add</code> 时选择 <b>Feishu</b>，按提示粘贴 App ID 和 App Secret 即可完成注册。
</Callout>

</v-click>

<style>
.two-cols-header {
  column-gap: 2rem;
}
</style>

---
layout: two-cols-header
class: grid-cols-[45fr_55fr]
---

# 配置 2-①：创建飞书应用 · 凭证与权限

::left::

在 [open.feishu.cn/app](https://open.feishu.cn/app) 完成以下操作：

<v-clicks>

**1. 创建应用**
点击「创建企业自建应用」，填写名称与描述。

**2. 复制凭证**
在「凭证与基础信息」中复制：
- **App ID**（格式：`cli_xxx`）
- **App Secret** ❗妥善保管，勿外泄

**3. 批量导入权限**
「权限管理」→「批量导入」，粘贴右侧 JSON 后提交。

**4. 开启机器人能力**
「应用能力」→「机器人」→ 开启，并设置机器人名称。

</v-clicks>

::right::

<v-click>

<div class="h-[50vh] overflow-y-auto">

```json
// 批量导入权限 JSON（官方完整列表）
{
  "scopes": {
    "tenant": [
      "aily:file:read",
      "aily:file:write",
      "application:application.app_message_stats.overview:readonly",
      "application:application:self_manage",
      "application:bot.menu:write",
      "cardkit:card:read",
      "cardkit:card:write",
      "contact:user.employee_id:readonly",
      "corehr:file:download",
      "event:ip_list",
      "im:chat.access_event.bot_p2p_chat:read",
      "im:chat.members:bot_access",
      "im:message",
      "im:message.group_at_msg:readonly",
      "im:message.p2p_msg:readonly",
      "im:message:readonly",
      "im:message:send_as_bot",
      "im:resource"
    ],
    "user": [
      "aily:file:read",
      "aily:file:write",
      "im:chat.access_event.bot_p2p_chat:read"
    ]
  }
}
```

</div>

</v-click>

<style>
.two-cols-header {
  column-gap: 2rem;
}
.col-right {
  height: 60vh;
  overflow-y: auto;
}
</style>

---
layout: two-cols-header
---

# 配置 2-②：配置事件订阅

::left::

**5. 配置事件订阅**

<v-clicks>

⚠️ **执行顺序至关重要，须先完成：**

```bash
openclaw channels add   # 选 Feishu，输入凭证
openclaw gateway status # 确认网关在线
```

再回到飞书开放平台：

1. 进入「开发配置」→「事件与回调」→「事件配置」
2. 选择「**使用长连接接收事件**」
3. 点击「添加事件」→ 搜索并添加：
   - `im.message.receive_v1`

> ⚠️ 若网关未运行，长连接配置将无法保存。

</v-clicks>

::right::

<v-click>

**为什么用长连接而非 Webhook？**

<div class="mt-4 text-sm">

| | 长连接（推荐） | Webhook |
|:---|:---|:---|
| 公网地址 | ❌ 不需要 | ✅ 必须 |
| 本地部署 | ✅ 直接可用 | ⚠️ 需内网穿透 |
| 配置复杂度 | 低 | 高 |

</div>

> 💡 本地 macOS 部署选长连接即可，
> OpenClaw 主动连接飞书服务器，消息实时推送。

</v-click>

<style>
.two-cols-header {
  column-gap: 2rem;
}
</style>

---
layout: two-cols-header
---

# 配置 2-③：写入配置与发布应用

::left::

**6. 写入 OpenClaw 配置**

编辑 `~/.openclaw/openclaw.json`，填入应用凭证：

<v-click>

```json
// 通过引导完成时无需手动编辑
{
  "channels": {
    "feishu": {
      "enabled": true,
      "dmPolicy": "pairing",
      "accounts": {
        "main": {
          "appId": "cli_xxxxxxxx",
          "appSecret": "xxxxxxxxxx",
          "botName": "我的AI助手"
        }
      }
    }
  }
}
```

</v-click>

::right::

<v-click>

**7. 发布飞书应用**

「版本管理与发布」→ 创建版本 → 提交发布
（企业自建应用通常自动审批）

</v-click>

<v-click>

<div class="mt-6 text-sm opacity-70">

| 配置项 | 说明 | 默认值 |
|:---|:---|:---|
| `dmPolicy` | 私信策略 | `pairing`（需配对） |
| `connectionMode` | 连接方式 | `websocket` |
| `streaming` | 流式卡片输出 | `true` |

</div>

</v-click>

<style>
.two-cols-header {
  column-gap: 2rem;
}
</style>

---
layout: two-cols-header
---

# 配置 2-④：启动网关与配对审批

::left::

<v-clicks>

**启动网关**

```bash
openclaw gateway restart
openclaw logs --follow
```

**首次对话触发配对**

在飞书中向机器人发送任意消息，
机器人会回复一个**配稳码**。

在终端审批：

```bash
# 查看待审批列表
openclaw pairing list feishu

# 审批通过
openclaw pairing approve feishu <CODE>
```

</v-clicks>

::right::

<v-click>

**配对成功后即可正常对话 🎉**

```bash
$ openclaw gateway status
- Runtime: running (pid xxxxx)
-  RPC probe: ok
- Listening: 127.0.0.1:18789

$ openclaw channels status
- Feishu main: enabled, configured, running
```

</v-click>

<v-click>

在飞书中向你的新「员工」打招呼：
> 「你好，请介绍一下你自己」

> 你好！我是你的 AI 助手，基于 **智谱 GLM-4.7-Flash**。
> 我可以帮你管理代码、执行命令……有什么需要帮忙的吗？

</v-click>

<style>
.two-cols-header {
  column-gap: 2rem;
}
</style>
