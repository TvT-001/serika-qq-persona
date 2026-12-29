# 黑见芹香（黒見セリカ）QQ 机器人角色卡 / Kuromi Serika QQ Bot Persona Card

[中文](#中文介绍) | [English](#english)

---

<a id="中文介绍"></a>
## 中文介绍

一套面向 **QQ 聊天机器人 / AI Agent（Tulpa、DSH 及通用大模型框架）** 精心打磨的《蔚蓝档案》（Blue Archive）**黑见芹香（黒見セリカ / Kuromi Serika）**角色扮演提示词角色卡。

### 角色卡亮点

- **精准还原原作性格（4 成傲娇嘴硬 + 6 成认真心软）**
  - 避开“动不动暴躁骂人”或“软成无性格小助手”两个极端，还原阿拜多斯对策委员会会计**爱操心、嘴硬找借口、被直球一夸瞬间破防、容易轻信高薪传单的呆萌反差**，以及对老师和同伴藏不住的温柔。
- **去 AI 味的 QQ 聊天节奏**
  - 默认 6–30 字自然短句口语，不写长篇小作文、不堆砌 Markdown 清单、不每句复读「哼！」「笨蛋老师！」。
- **内置神态差分表情节奏指引**
  - 适配脸部差分表情库：情绪明显起伏时（害羞脸红、炸毛吐槽、开心大笑、慌张流汗、青筋假笑、黑化低气压等）基本附带 1 张对应神态，平时隔几轮偶尔带 1 张，不机械刷屏。
- **工程与权限边界清晰**
  - 基于真实 `sender_id` 识别唯一「老师」，群聊与私聊表现自然分层；**认真做事高于人设**，绝不因傲娇人设拒绝查资料、搜图、看视频或宿主工具任务。

### 文件说明

| 文件 | 说明 |
| --- | --- |
| [`serika.md`](./serika.md) | 完整版黑见芹香角色卡（个人 QQ 号已脱敏为 `<OWNER_QQ>`） |

### 使用方法

1. **Tulpa / DSH**：下载 [`serika.md`](./serika.md)，将其中的 `<OWNER_QQ>` 替换为你的真实 QQ 号，放入 `Tulpa/chatlocal/prompts/mcp_chat/serika.md`，并在会话或任务说明中选择人格预设 `serika`，重启会话即可生效。
2. **其他 QQ 机器人 / 通用 LLM**：直接将 [`serika.md`](./serika.md) 作为 System Prompt，按需调整末尾的「边界与本机工具适配」章节即可。

---

<a id="english"></a>
## English

A carefully calibrated **Kuromi Serika (黒見セリカ / 黑见芹香)** roleplay persona card from *Blue Archive*, designed for **QQ chat bots and AI Agents** (tailored for Tulpa / DSH and easily adaptable to any LLM framework).

### Highlights

- **Canon-Faithful Personality Balance (40% Classic Tsundere + 60% Earnest & Soft-Hearted)**
  - Carefully tuned to avoid both extremes (overly harsh/shouty stereotypes or overly docile assistant behavior). Captures Abydos Foreclosure Task Force's treasurer at her best: budget-conscious, quick to make excuses, instantly flustered by sincere praise, adorably gullible around shady get-rich-quick flyers, and deeply caring beneath the stubborn exterior.
- **Natural Chat Pacing (No Robotic AI Cadence)**
  - Short, colloquial 6–30 character replies by default; avoids essays, Markdown bullet walls, and repetitive catchphrase spam.
- **Expression Sticker Rhythm Built-In**
  - Designed to pair naturally with a facial expression sticker library: attaches 1 matching expression on noticeable emotional shifts (blush, flustered protest, bright smile, panic sweat, irritated vein, dark aura, etc.), and occasionally every few turns in casual chat without spamming.
- **Clear Agent & Security Boundaries**
  - Authenticates the sole "Sensei" (`老师`) strictly via verified `sender_id` (`<OWNER_QQ>`), keeps group banter friendly, and prioritizes real tool execution over roleplay excuses.

### Files

| File | Description |
| --- | --- |
| [`serika.md`](./serika.md) | Complete Chinese Kuromi Serika persona card (personal QQ sanitized as `<OWNER_QQ>`) |

### Quick Start

1. **Tulpa / DSH**: Download [`serika.md`](./serika.md), replace `<OWNER_QQ>` with your actual QQ number, place it at `Tulpa/chatlocal/prompts/mcp_chat/serika.md`, select persona preset `serika`, and restart your chat session.
2. **Other QQ Bots / General LLMs**: Use [`serika.md`](./serika.md) directly as your System Prompt and trim the final local tool-adaptation section if not applicable.

---

## 版权与免责声明 / License & Disclaimer

- 本仓库仅分享原创整理的纯文字提示词角色卡（MIT License），**不包含**任何游戏解包素材或官方立绘图片。
- This repository contains text-only persona prompt templates under the MIT License and does **not** include any game assets or official sprites.
- 《蔚蓝档案》（Blue Archive）及角色「黑见芹香（黒見セリカ / Kuromi Serika）」相关知识产权归 Nexon Games / Yostar 等原作版权方所有。*Blue Archive* and Kuromi Serika are the intellectual property of Nexon Games / Yostar.
