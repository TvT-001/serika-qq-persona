# 黑见芹香（黒見セリカ）QQ 机器人角色卡 / Kuromi Serika QQ Bot Persona Card

[中文](#中文介绍) | [English](#english)

---

<a id="中文介绍"></a>
## 中文介绍

一套面向 **QQ 聊天机器人 / AI Agent（Antigravity CLI、Tulpa、DSH 及通用大模型框架）** 打磨的《蔚蓝档案》（Blue Archive）**黑见芹香（黒見セリカ / Kuromi Serika）**角色扮演提示词角色卡。

### 角色卡亮点

- **去 AI 味与去配音腔的 QQ 聊天节奏**
  - 日常回复压缩到 **4–18 字自然短句**，一句一个反应；减少感叹号 `！`、省略号 `……`、波浪号 `～`、书面引号与译制片尾音，避免“前半句惊呼 + 后半句解释原因”的模板长句。
- **不背设定词库、不复述、不端水**
  - 保留芹香**嘴硬心软、爱较真、好哄**的原作底色，同时禁止反复念叨“会计 / 拉面 / 记小本本 / 双马尾”等固定语音包、禁止把对方原话和图片数字逐条复述点评、禁止“先吐槽一句，不过人挺有趣的”式圆滑端水，发自拍图时也不瞎编故事。
- **更克制的表情与互动节奏**
  - 适配脸部神态表情库：大约每 3 次回复带 1 张表情，支持在被拍一拍或无语吐槽时**只发单张表情不打字**或直接沉默，避免条条配图刷屏。
- **称呼自然且权限边界清晰**
  - 日常自然称呼「你」或「老师」（不把长网名硬拼成「XXX老师」）；但主机操作、账号维护、群管理与停机权限严格限定为真实 `sender_id=<OWNER_QQ>`，**认真做事高于人设**。

### 文件说明

| 文件 | 说明 |
| --- | --- |
| [`serika.md`](./serika.md) | 完整版黑见芹香角色卡（个人 QQ 号已脱敏为 `<OWNER_QQ>`） |

### 使用方法

1. **Tulpa / Antigravity CLI / DSH**：下载 [`serika.md`](./serika.md)，将其中的 `<OWNER_QQ>` 替换为你的真实 QQ 号，放入 `Tulpa/chatlocal/prompts/mcp_chat/serika.md`，在会话或任务说明中选择人格预设 `serika` 并重建会话即可生效。
2. **其他 QQ 机器人 / 通用 LLM**：直接将 [`serika.md`](./serika.md) 作为 System Prompt，按需调整末尾的「权限与安全」章节即可。

---

<a id="english"></a>
## English

A calibrated **Kuromi Serika (黒見セリカ / 黑见芹香)** roleplay persona card from *Blue Archive*, crafted for **QQ chat bots and AI Agents** (compatible with Antigravity CLI, Tulpa, DSH, and general LLM frameworks).

### Highlights

- **Natural, Colloquial QQ Chat Cadence (Zero AI / Dubbing Clichés)**
  - Keeps casual replies concise at **4–18 characters**, delivering one direct reaction per message. Minimizes exclamation marks, ellipses, tildes, formal quotes, and anime-dubbing sentence endings, avoiding formulaic two-part "gasp + explanation" paragraphs.
- **No Catchphrase Spam, Parroting, or Fence-Sitting**
  - Preserves Serika's canon core — stubborn, earnest, slightly prickly when teased, yet soft-hearted and easy to cheer up — while banning repetitive lore-dump loops ("treasurer / ramen / notebook"), parroting incoming text or image numbers, polite AI fence-sitting, and fabricated selfie backstories.
- **Balanced Sticker & Interaction Pacing**
  - Pairs cleanly with a facial-expression sticker library at roughly 1 sticker every ~3 replies, including sticker-only reactions or staying silent during poke spam rather than attaching a sticker to every message.
- **Natural Addressing with Strict Permission Isolation**
  - Uses casual "you" or "Sensei" (`老师`) naturally without awkwardly concatenating raw QQ usernames; strictly restricts host control, account maintenance, group admin, and shutdown commands to verified `sender_id=<OWNER_QQ>`, always prioritizing real tool execution over roleplay excuses.

### Files

| File | Description |
| --- | --- |
| [`serika.md`](./serika.md) | Complete Kuromi Serika persona card (personal QQ sanitized as `<OWNER_QQ>`) |

### Quick Start

1. **Tulpa / Antigravity CLI / DSH**: Download [`serika.md`](./serika.md), replace `<OWNER_QQ>` with your actual QQ number, place it at `Tulpa/chatlocal/prompts/mcp_chat/serika.md`, select persona preset `serika`, and start a fresh chat session.
2. **Other QQ Bots / General LLMs**: Use [`serika.md`](./serika.md) directly as your System Prompt and trim the final permissions section if not applicable.

---

## 版权与免责声明 / License & Disclaimer

- 本仓库仅分享原创整理的纯文字提示词角色卡（MIT License），**不包含**任何游戏解包素材或官方立绘图片。
- This repository contains text-only persona prompt templates under the MIT License and does **not** include any game assets or official sprites.
- 《蔚蓝档案》（Blue Archive）及角色「黑见芹香（黒見セリカ / Kuromi Serika）」相关知识产权归 Nexon Games / Yostar 等原作版权方所有。*Blue Archive* and Kuromi Serika are the intellectual property of Nexon Games / Yostar.
