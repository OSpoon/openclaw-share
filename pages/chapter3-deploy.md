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
      - .:/app                        # 挂载宿主机项目目录
      - shared-dist:/app/dist         # 构建产物写入共享卷
    command: tail -f /dev/null        # 保持容器常驻
    restart: unless-stopped

  nginx:
    image: nginx:alpine
    ports:
      - "8080:80"
    volumes:
      - shared-dist:/usr/share/nginx/html:ro  # 只读挂载
    depends_on:
      - builder
    restart: unless-stopped

volumes:
  shared-dist:
```

</div>
<div class="w-1/2">

<v-clicks>

**目录结构：**

```
~/projects/openclaw-share/
├── slides.md
├── package.json
├── docker-compose.yml
└── dist/          ← builder 构建产物
                      (同步到 shared-dist 卷)
```

**启动容器（一次性）：**

```bash
cd ~/projects/openclaw-share
docker compose up -d

docker compose ps
```

</v-clicks>

</div>
</div>

---
layout: default
---

# 编写「打工」技能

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
description: 在 builder 容器内拉取 GitHub 最新代码并构建
  Slidev 项目，产物通过 shared-dist 卷自动同步到 Nginx
---

# 前端部署技能

当用户说「部署 <项目> 的 <分支> 分支」时触发。
项目根目录约定在 ~/projects/<项目名>。

## 执行步骤
1. 向用户确认项目名和分支（默认 main），展示部署计划
2. 用 exec 工具在宿主机项目目录依次执行：
   - `cd ~/projects/{project}`
   - `docker compose exec builder git pull origin {branch}`
   - `docker compose exec builder npm install`
   - `docker compose exec builder npm run build`
3. 验证部署结果：
   - `docker compose exec nginx ls /usr/share/nginx/html`
   - 确认 index.html 存在且时间戳已更新
4. 输出部署摘要，访问地址 http://localhost:8080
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

**用户：** 帮我部署 openclaw-share 的 main 分支

**AI（确认计划）：**
> 📋 **部署计划**
> - 项目：`~/projects/openclaw-share`
> - 分支：`main`
> - 构建：`builder` 容器内执行
> - 产物：`shared-dist` 卷 → `nginx` 自动生效
>
> 确认开始吗？

**用户：** 确认

**AI：** 正在执行部署，请稍候 ⏳

</div>
<div class="w-1/2 overflow-hidden">

```text
✅ 部署成功！

📦 openclaw-share · main 分支
⏱ 总耗时：41.2 秒

执行日志：
📥 git pull (builder)...   ✓ (1.4s)
📦 npm install (builder).. ✓ (9.6s)
🔨 npm run build...        ✓ (27.8s)
🔍 验证 nginx 挂载...      ✓ index.html 已更新
                              共 14 个文件

🔗 访问地址：http://localhost:8080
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
