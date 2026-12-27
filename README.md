# 酒馆接中转 API 完整指南（SillyTavern × OpenAI 兼容接口）

> SillyTavern（酒馆）接入第三方 LLM API 中转的完整配置指南：选哪个 API 类型、Base URL 填哪、Key 填哪、模型 ID 怎么抄、401/404/模型拉不到等常见报错逐个排查。附 NovelAI 出图接口（NAI V5 / V4.5）调用简述。
>
> 本指南的示例以 [Shaulaapi](https://shaulaapi.com) 为例（OpenAI 兼容接口，支付宝/微信充值）。换成任何一家 OpenAI 兼容中转同理，把地址、Key、模型 ID 换成你那家的即可。

[English version below](#english-sillytavern--third-party-openai-compatible-api-setup-guide) · 常见问题见 [docs/faq.md](docs/faq.md)

---

## 目录

- [先说清三个概念](#先说清三个概念)
- [准备：你需要先拿到三样东西](#准备你需要先拿到三样东西)
- [第一步：打开酒馆的 API 连接面板](#第一步打开酒馆的-api-连接面板)
- [第二步：API 类型选 Chat Completion](#第二步api-类型选-chat-completion)
- [第三步：来源选 Custom (OpenAI-compatible)](#第三步来源选-custom-openai-compatible)
- [第四步：填 Base URL（最容易填错的一步）](#第四步填-base-url最容易填错的一步)
- [第五步：填 API Key](#第五步填-api-key)
- [第六步：连接并选模型](#第六步连接并选模型)
- [第七步：发一条测试消息](#第七步发一条测试消息)
- [报错排查表](#报错排查表)
- [进阶：剧情总结 / 剧情规划 / 小白板预设里怎么填](#进阶剧情总结--剧情规划--小白板预设里怎么填)
- [省钱小提示](#省钱小提示)
- [附：NovelAI 出图接口简述](#附novelai-出图接口简述)

---

## 先说清三个概念

酒馆本身**不提供模型**。它是一个本地运行的前端：把你的人设卡、世界书、聊天记录整理好，发给你填的那个 API，模型回什么它显示什么。所以「酒馆卡了/没钱了/回得不好」十有八九不是酒馆的问题，是你接的那个接口的问题。

接第三方中转，本质上只需要对上三样东西：

| 要对上的 | 是什么 | 示例 |
|---|---|---|
| **Base URL（接口地址）** | 请求发到哪台服务器 | `https://api.shaulaapi.com/v1` |
| **API Key（密钥）** | 证明这笔钱从你账户扣 | 在中转站控制台「令牌/API Key」页创建，`sk-` 开头的一串 |
| **Model ID（模型名）** | 具体调哪个模型 | 从服务商的模型列表里**原样复制**，不要凭记忆手打 |

三样里任何一样错一位，表现都是「连不上/报错」，下面排查表就是按这三样逐个对的。

## 准备：你需要先拿到三样东西

1. 在中转站注册账号并充值（示例站 Shaulaapi 支持支付宝/微信，充 1 元 = 1 美元额度，不需要外币卡）。
2. 在控制台的令牌页**新建一个专门给酒馆用的 Key**（和别的用途分开，出问题好排查、好单独作废）。
3. 打开服务商的模型列表页，把你要用的模型 ID 复制下来备用。模型 ID 大小写、连字符、版本后缀都要和列表里**一模一样**。

> ⚠️ Key 不是网站登录密码。Key 泄露了别人能花你的余额，**不要把带 Key 的截图发到任何群里求助**——求助时把 Key 打码，只留报错信息和你填的地址（地址可以公开）。

## 第一步：打开酒馆的 API 连接面板

启动酒馆，打开它给的本地页面（通常是 `http://localhost:8000`），点顶部的**插头图标**，打开 **API Connections（API 连接）** 面板。后面所有设置都在这个面板里。

## 第二步：API 类型选 Chat Completion

面板最上方的 **API** 下拉选 **Chat Completion（聊天补全）**。

为什么不用 Text Completion：现在主流对话模型（GPT 系、Claude 系、Gemini 系……）都按「多轮聊天消息」的格式工作，第三方 OpenAI 兼容中转也是按这个协议给的。Text Completion 是老式补全接口的入口，接中转基本用不上，选错了会直接报错或回复格式全乱。

## 第三步：来源选 Custom (OpenAI-compatible)

**Chat Completion Source（聊天补全来源）** 下拉里有 OpenAI、Claude、Google 等官方选项——那是给对应官方接口预设的。接第三方中转，统一选：

```
Custom (OpenAI-compatible)
```

（部分中文界面显示为「自定义 / 与 OpenAI 兼容」，是同一个东西。）

选 Custom 之后，具体用哪个模型不再靠这个下拉区分，而是靠下一步填的**模型 ID**区分：同一个地址、同一个 Key，换模型 ID 就是换模型。

## 第四步：填 Base URL（最容易填错的一步）

在 **Custom Endpoint (Base URL)** 里填：

```
https://api.shaulaapi.com/v1
```

规则只有一条：**填到 `/v1` 为止，后面什么都不加。**

酒馆会在这个地址后面自动拼上 `/chat/completions`（聊天）和 `/models`（拉模型列表）。所以：

| 填法 | 结果 |
|---|---|
| `https://api.shaulaapi.com/v1` | ✅ 正确 |
| `https://api.shaulaapi.com`（漏了 `/v1`） | ❌ 404 或拉不到模型 |
| `https://api.shaulaapi.com/v1/chat/completions`（填了完整路径） | ❌ 会拼成 `.../v1/chat/completions/chat/completions`，404 |
| `https://api.shaulaapi.com/v1/v1` | ❌ 同上，路径重复 |
| 末尾多一个 `/` | ⚠️ 多数服务商能容忍，但排查时先去掉，保持干净 |

## 第五步：填 API Key

在 **Custom API Key** 里粘贴你在控制台创建的 Key。注意：

- **不要手动加 `Bearer ` 前缀**——酒馆发送请求时会自动带上，你再加一遍就变成双份，报 401。
- 粘贴完检查**首尾有没有空格**。从网页/聊天软件复制 Key 时混入空格是 401 的头号原因。
- Key 和地址要配套：A 站的 Key 填到 B 站的地址上，必然 401。

## 第六步：连接并选模型

1. 点 **Connect（连接）**。状态变绿/显示已连接，说明地址和 Key 这一关过了。
2. 选模型：如果接口支持 `/v1/models`，模型下拉会自动拉出列表，选你要的即可。
3. 下拉是空的或者没有你要的模型：在 **Enter a Model ID（输入模型 ID）** 的自定义输入框里，**粘贴**你在准备阶段从服务商模型列表复制的完整 ID，不要手打、不要改大小写、不要自己「简化」后缀。

> 模型上架和下线都很快，教程里不写死 LLM 模型 ID：以 Shaulaapi 控制台模型列表里当下能复制到的为准，复制到酒馆里就是对的。

## 第七步：发一条测试消息

随便打开一张角色卡，发一句短话（比如「你好」）。能正常流式出字，接入就完成了。先短后长：测试期别一上来就开超长上下文的卡，先确认通路，再慢慢加预设和世界书。

## 报错排查表

按这个顺序查，90% 的问题在前四行：

| 现象 | 最可能的原因 | 怎么改 |
|---|---|---|
| **401 Unauthorized** | Key 错、Key 前后有空格、手动加了 `Bearer `、Key 与地址不是同一家、Key 被删/额度用完 | 重新从控制台复制 Key 粘贴；检查首尾空格；去掉手动加的 Bearer；回控制台确认 Key 还在、余额还有 |
| **404 Not Found** | Base URL 路径错：漏 `/v1`、多拼了 `/chat/completions`、写了两遍 `/v1` | 地址改成只到 `/v1` 为止：`https://api.shaulaapi.com/v1` |
| **400 / model not found 类报错** | 模型 ID 和服务商列表对不上（手打错、大小写不对、后缀缺失） | 回模型列表**复制** ID 重新粘贴，不要手打 |
| **模型下拉是空的** | 接口没返回 `/models` 列表，或地址/Key 还没通过 | 先点 Connect 看状态；仍为空就走第六步的手动填 ID 流程 |
| **连得上但回复截断/乱码** | 上下文长度超了模型上限，或预设里的参数（如某些采样/惩罚项）与该模型不兼容 | 先关掉预设裸测一轮；把上下文条数调小；确认所选模型支持的长度 |
| **回复特别慢 / 中途断开** | 上下文太长（每轮都把整段历史发出去）、或服务商当时排队 | 缩短上下文、换响应更快的模型档位；高峰期重试 |
| **昨天还好好的，今天全 401** | Key 被重置/删除、余额耗尽、服务商换了地址 | 回控制台看 Key 状态和余额；看服务商公告有没有换域名/地址 |
| **酒馆里能聊，但总结/规划功能报错** | 那些功能用的是**独立预设**，没跟着主连接走 | 见下一节，在对应功能的预设编辑器里单独填一遍 |

## 进阶：剧情总结 / 剧情规划 / 小白板预设里怎么填

这三个功能**不完全跟随**主聊天连接：它们有自己的一套 API 预设（三个功能共用同一份预设列表，但各自选用哪一套是分开记的）。

1. 打开任意一个功能的设置 → 预设编辑器，新建预设（会复制当前选中的那套，改之前先看清）。
2. 渠道选 OpenAI 兼容类，**Base URL** 填 `https://api.shaulaapi.com/v1`、**API Key** 填同一个 Key、**Model** 填模型 ID。
3. 点「测试连接」，看到生成测试成功再保存。
4. 注意：这里填的是 Base URL 字段，和主面板的 Custom Endpoint 是**两套字段**，不要混着记；剧情规划的预设**不能**选「沿用酒馆」，必须是一套带 Key 的独立预设。

## 省钱小提示

- 酒馆每轮回复，都会把**人设+世界书命中条目+最近 N 条历史**一起发给模型计费。余额掉得快，通常不是单价贵，是每轮发出去的东西太多。
- 长卡先关掉不必要的世界书常驻条目；历史条数（上下文长度）按需要调，别默认拉满。
- 拿不准某个模型费不费，先用最短对话测一轮，去控制台看这轮实际扣了多少，再决定日常用哪个。

## 附：NovelAI 出图接口简述

同一家站上还有 NovelAI 出图（酒馆里给角色出立绘/配图时常用），走的是图片生成接口，和上面的聊天接口是两套：

- **端点**：`POST https://api.shaulaapi.com/v1/images/generations`，请求头同样是 `Authorization: Bearer <你的Key>`。
- **已确认可用的模型**（2026-12-26 实测 `/v1/models` 返回）：`nai-diffusion-5-full`（NAI V5）、`nai-diffusion-4-5-full`（NAI V4.5）。
- **最小请求体**：

```json
{
  "model": "nai-diffusion-5-full",
  "prompt": "1girl, silver hair, red eyes, school uniform, cherry blossoms, masterpiece",
  "size": "832x1216",
  "n": 1,
  "response_format": "b64_json"
}
```

- **参数要点**（站上实测口径）：
  - `size` 只支持三档：`832x1216`（竖）、`1216x832`（横）、`1024x1024`（方），传别的会报 `invalid_size`。
  - `n` 只能为 1，多图请分多次请求（传多了报 `n_not_supported`）。
  - `steps` 范围 1–28，默认 23；`scale` 默认 7；可选 `sampler`（如 `k_euler_ancestral`）、`noise_schedule`（如 `karras`）、`seed`、`negative_prompt`。
  - 多角色可用 `character_captions`（最多 6 个角色，每项含 `prompt` / `negative` / `x` / `y`）。
  - 返回是 WebP 字节（`b64_json` 解码后落文件即可）；高峰期可能返回 503 `queue_timeout`，别立刻重发，稍等用同一个 seed 重试。
- 酒馆本体不直接调这个接口，一般通过出图插件/外部工具调用；手动玩的话用 curl 或任何 HTTP 客户端按上面格式发即可。

---

## English: SillyTavern × Third-Party (OpenAI-Compatible) API Setup Guide

SillyTavern is just a front end — it sends your character card, lorebook and chat history to whatever API you point it at. To use a third-party OpenAI-compatible relay you only need three things to match: **Base URL**, **API Key**, and the exact **Model ID**.

Using [Shaulaapi](https://shaulaapi.com) as the example (OpenAI-compatible, top up with Alipay/WeChat; any other OpenAI-compatible relay works the same way):

1. Open SillyTavern → plug icon → **API Connections**.
2. **API** type: choose **Chat Completion** (not Text Completion — modern chat models and relays all speak chat format).
3. **Chat Completion Source**: choose **Custom (OpenAI-compatible)**. The OpenAI/Claude/Google presets are for those official endpoints only.
4. **Custom Endpoint (Base URL)**: enter `https://api.shaulaapi.com/v1` — **stop at `/v1`**. SillyTavern appends `/chat/completions` and `/models` itself. Adding the full path, or dropping `/v1`, is the #1 cause of 404s.
5. **Custom API Key**: paste the key you created in the provider's console. Do **not** add a `Bearer ` prefix yourself, and watch out for leading/trailing spaces when copying — both are top causes of 401s.
6. Click **Connect**, then pick a model from the dropdown, or paste the exact Model ID from the provider's model list into the custom model field. Never retype a model ID from memory — one wrong character = "model not found".
7. Send a short test message. If it streams, you're done.

**Quick troubleshooting**

| Symptom | Likely cause | Fix |
|---|---|---|
| 401 | Wrong key, spaces around key, manual `Bearer `, key from another provider, key deleted / out of balance | Re-copy the key from the console; check spaces; confirm balance |
| 404 | Base URL path wrong (missing `/v1`, or full `/chat/completions` pasted) | Use exactly `https://api.shaulaapi.com/v1` |
| Model not found (400) | Model ID doesn't match the provider's list | Copy-paste the ID from the model list |
| Empty model dropdown | Provider didn't return `/models`, or not connected yet | Connect first; otherwise enter the Model ID manually |
| Summary / planner features fail while chat works | Those features use **separate API presets** | Fill Base URL + Key + Model in that feature's preset editor and test there |

**NovelAI image generation (same provider, separate endpoint):** `POST https://api.shaulaapi.com/v1/images/generations` with the same Bearer key. Verified models: `nai-diffusion-5-full`, `nai-diffusion-4-5-full`. Sizes: `832x1216` / `1216x832` / `1024x1024` only; `n` must be 1; `steps` 1–28 (default 23). See the Chinese section above for a full sample payload.

More Q&A: [docs/faq.md](docs/faq.md)

---

## 相关项目

- [NAI 图片 EXIF 一键复现脚本生成器](https://github.com/123wammq-rgb/nai-exif-repro) —— 下载到的 NovelAI 图想自己复现？读出图里的全部参数，自动生成填个 Key 就能出图的脚本，和本指南配套使用。

---

*示例服务：Shaulaapi（https://shaulaapi.com）—— NovelAI + LLM API 中转，支付宝/微信充值。本仓库是接入教程，接口地址与模型以服务商控制台实时列表为准。*
