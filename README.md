# DeepSeek Harness 好用的插件清单

> 整理日期：2026-12-12 ｜ 按 GitHub Stars + npm 30 天下载的综合热度排序
> ✅ = 你本机已安装 ｜ ⭐ = 推荐优先装 ｜ ⚠️ = 有风险/需注意

---

## 一、怎么安装

三种方式，任选其一：

| 方式 | 命令 / 入口 |
| --- | --- |
| 命令行 | `dsh plugin --profile web add <包名>` |
| 插件市场 GUI | 你已装 `dshmarket`，在 **设置 → 插件 → 插件市场** 里搜、点安装 |
| 官网目录 | 去 [dsh-ai.org](https://dsh-ai.org) 按能力搜索，看安装计划和信号对比 |

> 注意：DSH 第三方插件版本与宿主版本强耦合，**装得上 ≠ 挂得上**。装完若静默不生效，用 `dsh plugin list` 看有没有 `incompatible with`。

---

## 二、你本机已经装的（11 个）

| 插件 | 挂载 id | 作用 |
| --- | --- | --- |
| DSH-better-sidebar | better-sidebar | 增强侧边栏（文件/终端/Git/子代理） |
| dshmarket | dsh-market | 插件市场 GUI |
| dsh-context | dsh-context | 上下文占用面板 + `/context` |
| dsh-cost-meter | cost-meter | 成本/余额统计面板 |
| billion-context | bili-native 等 | 上下文管理与压缩 |
| @liustack/modlens | — | 图片视觉桥梁（OCR/版面/语义） |
| dsh-hindsight-gui | — | 长期记忆 GUI |
| @xmanrui/dsh-im | — | IM 机器人接入（飞书/微信/钉钉…） |
| dsh-mobile-plugin | — | 手机远程访问（AI-HUB） |
| dsh-whale-widget | dsh-whale-widget | 余额小鲸鱼挂件 |
| @model-go/dsh-modelgo-provider | — | 模型接入 |

---

## 三、推荐优先装（Top 精选）

### ⭐ 记忆类（最值得补）

| 插件 | ⭐ | ↓30d | 简介 |
| --- | --- | --- | --- |
| ⭐ [hindsight](https://github.com/vectorize-io/hindsight) | 20.7k | 12.4k | 会学习的 Agent 长期记忆：自动召回/保存、知识页、按仓库隔离记忆银行（你已装 GUI，可补齐完整版） |
| [OpenViking](https://github.com/volcengine/OpenViking) | 31.1k | — | 字节跳动开源，pre-step 自动召回与画像注入 |
| [dsh-mnemon](https://github.com/omdsh-dev/dsh-mnemon) | 142 | 8.6k | 跨 Agent、本地优先的持久记忆 |
| [dsh-noema](https://github.com/ZSeven-W/dsh-noema) | 119 | 726 | 可检索/可检视长期记忆 + 知识图谱，支持从 10 个 AI 编码工具导入 |

### ⭐ 视觉与多模态（解决你看图问题）

| 插件 | ⭐ | ↓30d | 简介 |
| --- | --- | --- | --- |
| ✅ [modlens](https://github.com/liustack/modlens) | 3427 | 75.8k | 视觉桥梁（你已装，缺 provider key，配个 Gemini key 即可用） |
| ⭐ [dsh-vision-router](https://github.com/ysr666/dsh-vision-router) | 910 | 26.4k | **内置免 Key 视觉链** + 像素级工具（看图问答/OCR/取色/抠图/截图）——想免费看图优先装这个 |
| [dsh-vision-toolkit](https://github.com/Anionex/dsh-vision-toolkit) | 793 | 21.0k | 图片问答、多图比较、长截图 OCR、截图还原前端 UI |

### ⭐ 浏览器与网页

| 插件 | ⭐ | ↓30d | 简介 |
| --- | --- | --- | --- |
| ⭐ [BrowserSkill](https://github.com/Tencent/BrowserSkill) | 1243 | 770 | 腾讯开源，控制可见的 Chrome/Edge 做浏览器自动化 |
| [modsearch](https://github.com/liustack/modsearch) | 196 | 10.2k | 纯文本 agent 的联网搜索桥（search/fetch/引用） |

### 文档与渲染

| 插件 | ⭐ | ↓30d | 简介 |
| --- | --- | --- | --- |
| [archify](https://github.com/tt-a1i/archify) | 14.8k | 4630 | 从仓库/描述生成架构图、流程图、时序图 |

### UI 增强（你已经有不少，这里补几个）

| 插件 | ⭐ | ↓30d | 简介 |
| --- | --- | --- | --- |
| [dsh-web-ui](https://github.com/zhu1090093659/dsh-web-ui) | 5206 | 78.3k | Web UI 合集：任务看板、git 图、远程移动端 UI、桌宠、token 统计、皮肤中心 |
| [dsh-TUI](https://github.com/ccch1mneyyy/dsh-TUI) | 2195 | 21.6k | Claude Code 风格全屏终端 UI |
| [dsh-auto-continue](https://github.com/HsiangNianian/dsh-auto-continue) | 34 | 4722 | 网络/超时/崩溃后自动续跑「继续」 |

### 工作流与自动化

| 插件 | ⭐ | ↓30d | 简介 |
| --- | --- | --- | --- |
| [ouroboros](https://github.com/Q00/ouroboros) | 5594 | — | 36 个工具覆盖需求访谈→执行→评估→演化 |
| [dsh-agent-teams](https://github.com/NanmiCoder/dsh-agent-teams) | 699 | 12.8k | 多智能体团队 |
| [dsh-image-gen](https://github.com/shanliuling/dsh-image-gen) | 104 | 904 | 对话内原生生图 |

### 通知与集成

| 插件 | ⭐ | ↓30d | 简介 |
| --- | --- | --- | --- |
| [dsh-pocket](https://github.com/shaobeichen/dsh-pocket) | 276 | 12.3k | 手机扫码远程访问 DSH Web（局域网或 cloudflared 公网） |
| [dsh-notifier](https://github.com/THEWOLFWALKER/dsh-notifier) | 55 | 6888 | 一个 `notify()` API 打通 25+ 渠道推送 |

### 模型与账号接入

| 插件 | ⭐ | ↓30d | 简介 |
| --- | --- | --- | --- |
| [dsh-plugin-subscriptions](https://github.com/V1ki/dsh-plugin-subscriptions) | 216 | 1819 | 把 ChatGPT(Codex)/Claude/Grok 订阅当作 DSH 模型提供方 |

### 工具与能力

| 插件 | ⭐ | ↓30d | 简介 |
| --- | --- | --- | --- |
| [WeKnora](https://github.com/Tencent/WeKnora) | 20.3k | — | 腾讯开源知识库接入（检索原文片段） |
| [dsh-data-agent](https://github.com/omdsh-dev/dsh-data-agent) | 102 | 2136 | 让 AI 连数据库、写 SQL |

### 会话与消息

| 插件 | ⭐ | ↓30d | 简介 |
| --- | --- | --- | --- |
| [dsh-chat-import](https://github.com/Nwflower/dsh-chat-import) | 86 | 5330 | 把 13 家 coding agent 的会话导入 DSH |
| [dsh-turn-rewind](https://github.com/Anionex/dsh-turn-rewind) | 93 | 2744 | 对话回退（回滚会话与工作区状态） |

---

## 四、⚠️ 不要装 / 风险提醒

- **宿主自带 7 个 bundle**（`@deepseek-ai/dsh-base`、`@deepseek-ai/dsh-web-app`、5 个 `@deepseek-ai/dsh-experimental-*`）：不要用 npm 命令行装，npm 的 `latest` 标签停在上一代，会拉旧代核心包；要装走插件管理器。
- **`dsh-purge-community`（高风险）**：会改写宿主指令层、不在 npm、每次宿主升级要重装、卸载有残留。非必要不装，装前逐项确认。
- **第三方插件跑在你的账号下**：安装即从 npm/GitHub 取包，插件能读 profile 配置、会话与工作区文件。装不信任的插件等于交出那部分权限。

---

## 五、数据来源

- [dsh-ai.org/top-dsh-plugins](https://github.com/dsh-ai-org/top-dsh-plugins) —— 每日自动更新的综合热度榜单（1837 个插件全量收录，中英双语）
- [dsh-plugin-manifest](https://github.com/xuanbaochen796-cmyk/dsh-plugin-manifest) —— Windows 11 实测 19 个插件清单（含安装/验收脚本与踩坑记录）
- [jqueryscript/awesome-dsh-plugins](https://github.com/jqueryscript/awesome-dsh-plugins) —— 890 个经核验、按 star 排序的插件
- [vicfei/dsh-plugin-atlas](https://github.com/vicfei/dsh-plugin-atlas) —— 每日刷新的生态地图（13170 条）
- [awesome-dsh-plugin](https://github.com/awesome-dsh-plugin/awesome-dsh-plugin) —— 中文精选上游列表

---

*榜单数据会每日变动，星数与下载量为整理时快照（2026-12-12）。*
