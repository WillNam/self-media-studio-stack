---
name: self-media-studio-stack
description: >-
  Routes self-media production across four third-party open-source tools:
  Beav (Xiaohongshu/ops), awesome-short-drama-skills (AI short/manju drama),
  OpenMotion (branded motion/CapCut-style edit), digital-human-koubo (one-photo
  talking-head). Use when the user asks to build a one-person media studio,
  choose among these four repos, install them, chain XHS图文→短剧→动效→数字人口播,
  or mentions Beav / OpenMotion / digital-human-koubo / awesome-short-drama-skills.
---

# 自媒体工作室编排（4 工具栈）

本 skill **不复制**第三方仓库代码，只做路由、安装指引与串联工作流。工具归属与许可见 [ATTRIBUTION.md](ATTRIBUTION.md)；细节安装见 [install.md](install.md)。

## 何时使用

- 用户要「一个人搭自媒体工作室」或在下列四选一
- 提到 Beav / 小红书 AI 工作台、短剧 skill 库、OpenMotion、数字人口播
- 需要把图文运营 → 短剧/漫剧 → 动效片 → 数字人口播串成一条产线

## 路由表（先问目标，再开工具）

| 用户目标 | 主工具 | 上游/下游 |
|---------|--------|-----------|
| 小红书图文全自动运营、采集、选题、写作编排 | **Beav** | 文案可喂给数字人或动效 |
| AI 短剧 / 漫剧（剧本、分镜、Seedance/可灵/MiniMax） | **awesome-short-drama-skills** | 出片后可用 OpenMotion 包装 |
| 科技/知识类高质感动效、参考视频转品牌片 | **OpenMotion** | 可接 Beav 选题或短剧分镜 |
| 不露脸、一张照片批量口播日更 | **digital-human-koubo** | 脚本可来自 Beav 或短剧 skill |

缺目标时最多问 1 句：`这次做小红书图文 / 短剧漫剧 / 动效片 / 数字人口播，哪一个？`

## 推荐搭配（固定话术）

```
做小红书图文全自动运营 → Beav
冲 AI 短剧和漫剧赛道 → awesome-short-drama-skills
做高质感科技动效视频 → OpenMotion
不露脸批量出数字人口播 → digital-human-koubo
```

## 调用路径（Agent 侧）

### 1) Beav｜小红书 / 多平台运营桌面端

- 仓库：https://github.com/Jamailar/Beav
- 许可：MIT-NC（个人免费可用；商用看其 LICENSE）
- **调用方式**：桌面 App，不是 Codex skill。引导用户从官网或 Releases 安装，在 App 内做采集/选题/写作/素材包。
- 下载：https://beav.pro/download · Releases：`gh release list -R Jamailar/Beav`
- Agent 职责：帮用户定账号定位、选题 brief、检查素材包字段；**不要**声称已内置 Beav 能力。

### 2) awesome-short-drama-skills｜短剧 / 漫剧 skill 索引

- 仓库：https://github.com/UnderleveledBuilder/awesome-short-drama-skills
- 许可：CC0-1.0
- **安装 finder skill**：
  ```bash
  npx skills add UnderleveledBuilder/awesome-short-drama-skills
  ```
- 装好后问 agent：`我用 Codex 做小说改编短剧，装哪个 skill？`
- 写剧本优先候选（清单实测前列，以 upstream README 为准）：
  - `zenstory-ai/drama-skills`
  - `Shanyin-ai/shanyin-screenwriting-master`
  - `jtydhr88/screenwriting-skills`
- Agent 职责：按阶段（选题→骨架→剧本→分镜→提示词）从清单挑 skill，再 `npx skills add <owner/repo>`；不要整库抄进本 skill。

### 3) OpenMotion｜动效剪辑 / 品牌片

- 仓库：https://github.com/nexu-io/openmotion
- 许可：Apache-2.0
- **推荐 Agent 安装**：
  ```bash
  npx skills add nexu-io/openmotion --skill openmotion
  ```
  然后说：`Use OpenMotion to connect Cloud MCP, then help me make a video.`
- 备选：读 `https://github.com/nexu-io/openmotion/blob/main/docs/install.md` 做 Cloud MCP / OAuth
- 本地源码（可选）：见 [install.md](install.md)
- Agent 职责：接 MCP → 选模板/参考片 → 改品牌色与文案 → 导出 MP4；遵守其 materials 政策。

### 4) digital-human-koubo｜一张照片数字人口播

- 仓库：https://github.com/andyhuo520/digital-human-koubo
- 许可：MIT
- **安装到本机 skills**：
  ```bash
  git clone https://github.com/andyhuo520/digital-human-koubo.git
  mkdir -p ~/.codex/skills ~/.claude/skills
  cp -R digital-human-koubo/skills/digital-human-koubo digital-human-koubo/skills/finance-explainer ~/.codex/skills/
  cp -R digital-human-koubo/skills/digital-human-koubo digital-human-koubo/skills/finance-explainer ~/.claude/skills/
  ```
- Renoise MCP（Codex）：
  ```bash
  codex mcp add renoise --url https://renoise.ai/api/public/mcp
  codex mcp login renoise
  ```
- 自检：`bash ~/.codex/skills/digital-human-koubo/scripts/doctor.sh`（路径以实际安装为准）
- Agent 职责：读其 `SKILL.md` 全流程；先报价 credits → 用户确认 → 生成；仅用用户有权的人像/声音。

## 串联工作流

复制并跟踪：

```
- [ ] A. 定赛道（图文 / 短剧 / 动效 / 口播）
- [ ] B. 按路由表安装对应工具（见 install.md）
- [ ] C. 产出中间件（选题卡 / 脚本 / 分镜 / 参考片）
- [ ] D. 需要时跨工具交接（下方）
- [ ] E. 导出平台规格 + 发布检查
```

### 交接约定

| 从 → 到 | 交接物 |
|--------|--------|
| Beav → digital-human-koubo | 口播稿（≤15s 分段）、标题钩子、封面文案 |
| Beav → OpenMotion | 账号品牌色、Logo、参考爆款视频 URL、字幕文案 |
| 短剧 skill → OpenMotion | 分镜表、关键帧描述、片头片尾包装需求 |
| 短剧 skill → digital-human-koubo | 旁白/解说稿（非对口型剧情成片） |
| OpenMotion / 口播 → Beav | 成片路径 + 发布文案，进 Beav 素材包/日历 |

### 一人工作室默认日更线（口播号）

1. Beav（或本机已有选题）出今日钩子 + 60–90s 口播稿  
2. digital-human-koubo 出数字人成片（先 1 段验收再批量）  
3. 需要片头动效时用 OpenMotion 包 3–5s 开场  
4. 回 Beav 打包小红书/抖音素材包发布  

### 短剧产线默认线

1. `npx skills add` finder → 选剧本/骨架 skill  
2. 分镜 + Seedance/可灵/MiniMax 提示词出片  
3. OpenMotion 做片头/字幕包装（可选）  
4. 发布文案可用 Beav 多平台格式  

## 合规与边界

- **署名**：对外介绍须写清工具原作者与仓库链接；禁止改成「自研同款」误导。
- **许可**：Beav 为 MIT-NC；OpenMotion 保留 NOTICE；口播仅用自有或授权人像/声音。
- **不替代**：本 skill 不内嵌上游 SKILL 全文；具体步骤以各仓库当前 README / SKILL.md 为准。
- **已有本地 skill**：若用户已装 `seedance`、`self-media-short-video`、`space-xhs-*` 等，可与本栈并行；冲突时以用户指定主工具为准。

## 输出模板

向用户回复时用：

```markdown
## 推荐工具
- 主：<name> — <一句话原因>
- 可选下游：<name>

## 安装（复制即用）
\`\`\`bash
<commands>
\`\`\`

## 下一步对 agent 说
> <一句触发语>

## 交接物
- ...
```
