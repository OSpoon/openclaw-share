---
layout: center
class: text-center
---

# 第三章

## 实战演示：自动化部署前端项目

通过飞书对话，让 AI 一键部署 Slidev PPT 到本地容器 🚀

---
layout: default
---

# 架构设计


<div class="flex justify-center items-center">

```mermaid {scale: 0.6}
sequenceDiagram
  participant Dev as 开发者(飞书)
  participant OC as OpenClaw
  participant Git as GitHub
  participant B as builder 容器
  participant V as shared-dist 卷
  participant N as nginx 容器

  Dev->>OC: 「部署 openclaw-share main 分支」
  OC->>B: docker compose exec builder
  B->>Git: git pull origin main
  Git-->>B: 最新代码
  B->>B: npm run build
  B->>V: 写入 dist/
  V-->>N: 卷挂载自动生效
  OC->>Dev: ✅ 飞书报告
```

</div>

---
layout: default
---

# 环境准备：Docker Compose 配置

在项目根目录创建以下文件：

<div class="flex gap-8 mt-4">
<div class="w-1/2 h-[50vh] overflow-auto">

```yaml
# docker-compose.yml
services:
  builder:
    image: node:22-alpine
    working_dir: /app
    volumes:
      - ./dist:/app/dist
    command: >
      sh -c "apk add --no-cache git && npm install -g pnpm && tail -f /dev/null"
    restart: unless-stopped

  nginx:
    image: nginx:alpine
    ports:
      - "8080:80"
    volumes:
      - ./dist:/usr/share/nginx/html:ro
    depends_on:
      - builder
    restart: unless-stopped
```

</div>
<div class="w-1/2">

<v-clicks>

**目录结构：**

```
~/projects/openclaw-share/
├── docker-compose.yml
└── dist/          ← builder 构建产物
```

**启动容器（一次性）：**

```bash
cd ~/projects/openclaw-share
docker compose up -d
```

</v-clicks>

</div>
</div>

---
layout: default
---

# 编写「发布」技能

### `~/.openclaw/workspace/skills/deploy-frontend/SKILL.md`

<div class="flex gap-12 mt-4">
<div class="w-[38%]">

<v-clicks>

- **Skill 目录**放入 `SKILL.md`，自动发现，无需注册
- **启用 `exec` 工具**，赋予 `docker compose exec` 执行能力
- **全程在容器内**完成拉取与构建，宿主机环境零污染

</v-clicks>

<v-click>

```json
// ~/.openclaw/openclaw.json
{
  "tools": {
    "exec": {
      "security": "allowlist",
      "ask": "on-miss"
    }
  }
}
```

</v-click>

</div>
<div class="w-[62%] h-[48vh] overflow-auto">

```markdown
---
name: deploy-frontend
description: 深度容器化部署：在 builder 容器内完成 Git 拉取与 pnpm 构建，通过 Bind Mount 实现 Nginx 秒级同步。
parameters:
  type: object
  properties:
    project:
      type: string
      description: "项目标识符（需对应宿主机 ~/projects/ 下的目录名）"
    repo_url:
      type: string
      description: "GitHub 仓库地址"
      default: "https://github.com/OSpoon/openclaw-share"
    branch:
      type: string
      description: "部署分支"
      default: "main"
  required:
    - project
requirements:
  binaries:
    - docker
---

# 极致容器化部署 SOP (架构对齐版)

你是一个自动化运维专家。请严格在容器内部执行所有操作，不经手宿主机环境。

## 阶段一：源码初始化与获取
1. **策略**：由于 `/app/dist` 已挂载，直接 `git clone` 会报错。必须使用 `init` 模式。
2. **执行指令**：
   `docker compose -f ~/projects/{{project}}/docker-compose.yml exec -T builder sh -c "git init . && git remote add origin {{repo_url}} && git fetch --depth 1 origin {{branch}} && git checkout {{branch}}"`

## 阶段二：依赖安装与 pnpm 构建
1. **执行逻辑**：在 `builder` 容器内安装依赖并编译。编译产物将自动写入宿主机的 `./dist` 目录。
2. **执行指令**：
   `docker compose -f ~/projects/{{project}}/docker-compose.yml exec -T builder sh -c "pnpm install && pnpm run build"`
   *(注：如果 builder 容器提示找不到 pnpm，请先执行 npm install -g pnpm)*

## 阶段三：同步验证 (Nginx 端)
1. **执行逻辑**：穿透至 `nginx` 容器，确认静态资源是否已通过绑定挂载实时生效。
2. **验证指令**：
   `docker compose -f ~/projects/{{project}}/docker-compose.yml exec -T nginx ls -F /usr/share/nginx/html`

## 阶段四：反馈部署报告
反馈给开发者以下信息：
- **项目**：{{project}} ({{branch}})
- **模式**：Container-Only Git & Build
- **状态**：✅ 部署成功
- **同步验证**：assets 目录已就绪
- **访问地址**：http://localhost:8080
```

</div>
</div>

---
layout: default
---

# 实际对话演示

<div class="flex gap-12 mt-8 flex-row-reverse">
<div class="w-1/2">

你只需要扮演一个发号施令的架构师 😎

🙋 **用户：** 使用 deploy-frontend 技能部署 openclaw-share 项目

🤖 **AI：** 部署计划
> - 学习技能：我先查看一下技能详情，了解部署流程。
> - 检查配置：让我检查一下项目是否存在且具备所需的配置。
> - 确认计划：让我使用 deploy-frontend 技能来部署它。
> - 发布验证：安装和构建已成功完成。让我验证部署情况。

</div>
<div class="w-1/2 overflow-hidden">

```markdown
🎉 部署成功！
- 项目: openclaw-share (main)
- 模式: Container-Only Git & Build
- 状态: ✅ 部署成功
👌 同步验证: assets 目录已就绪
🔗 访问地址: http://localhost:8080

已完成的步骤：
- 源码获取 ✅ - 成功从 GitHub - OSpoon/openclaw-share 克隆 main 分支
- 依赖安装与构建 ✅ - pnpm install 和 pnpm run build 成功完成
- 同步验证 ✅ - Nginx 容器中已确认静态资源同步完成

项目现在可以通过 http://localhost:8080 访问。所有静态资源都已通过 bind mount 实时同步到 Nginx 容器中
```

</div>
</div>

---
layout: default
---

# 进阶：CI/CD 深度集成

将 OpenClaw 带入现代研发工作流：

<div class="grid grid-cols-3 gap-6 mt-10">

<v-click>
<div class="bg-gradient-to-br from-blue-500/20 to-blue-700/10 rounded-xl p-5 border border-blue-500/30">
<div class="text-3xl mb-3">🔀</div>
<div class="text-lg font-title font-bold mb-2">GitHub Webhook</div>

Push 代码后通过 GitHub Actions 自动调用 OpenClaw API，免去手动飞书消息。
**触发器：推送代码立即响应。**

</div>
</v-click>

<v-click>
<div class="bg-gradient-to-br from-green-500/20 to-green-700/10 rounded-xl p-5 border border-green-500/30">
<div class="text-3xl mb-3">🧪</div>
<div class="text-lg font-title font-bold mb-2">构建防线</div>

在 Skill 步骤中加入 `npm run lint`。
**质量门禁：构建失败立刻飞书报错，nginx 保持上次成功版本不变。**

</div>
</v-click>

<v-click>
<div class="bg-gradient-to-br from-purple-500/20 to-purple-700/10 rounded-xl p-5 border border-purple-500/30">
<div class="text-3xl mb-3">🔄</div>
<div class="text-lg font-title font-bold mb-2">自然语言回滚</div>

「刚部署的版本有问题，帮我回滚！」
**灾难恢复：exec builder git checkout 上一个 tag，重新 build。**

</div>
</v-click>

</div>
