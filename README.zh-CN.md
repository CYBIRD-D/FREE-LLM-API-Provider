# 免费 LLM API 平台汇总

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](./LICENSE)

[English](./readme.md) | [**简体中文**](./README.zh-CN.md) | [日本語](./README.ja.md) | [Português (Brasil)](./README.pt-BR.md)

> **资料最后整理：2026 年 12 月 10 日**。
>
> 额度、模型列表及活动可能随时变化；请以各平台官方页面或账号控制台为准。

这个仓库收集可以免费体验或获得一定免费额度的 **LLM API / 云端模型服务**，包括中国大陆和国际平台，并整理调用限制、可选模型、API 地址和相关资料。

**先分清几个概念：**「模型免费调用」「每天发放免费额度」「注册后一次性赠送体验金」「免订阅费但按 Token 收费」并不是一回事。部分平台虽然有免费额度，但仍可能要求实名认证、绑定付款方式或满足活动条件。

<table align="center">
  <tr>
    <td align="center"><img src="./logo/gemini-color.png" alt="Google" height="50" /></td>
    <td align="center"><img src="./logo/nvidia-logo-vert-blk.png" alt="NVIDIA NIM" height="50" /></td>
    <td align="center"><img src="./logo/ollama.png" alt="Ollama" height="50" /></td>
    <td align="center"><img src="./logo/groq.png" alt="Groq" height="50" /></td>
    <td align="center"><img src="./logo/cerebras-color.png" alt="Cerebras" height="50" /></td>
    <td align="center"><img src="./logo/openrouter.png" alt="OpenRouter" height="50" /></td>
  </tr>
  <tr>
    <td align="center"><img src="./logo/cloudflarecolor.png" alt="Cloudflare" height="50" /></td>
    <td align="center"><img src="./logo/zai.webp" alt="Z.ai" height="50" /></td>
    <td align="center"><img src="./logo/github.png" alt="GitHub" height="50" /></td>
    <td align="center"><img src="./logo/mistral-color.png" alt="Mistral" height="50" /></td>
    <td align="center"><img src="./logo/modelscope-color.png" alt="ModelScope" height="50" /></td>
    <td align="center"><img src="./logo/volcengine-color.png" alt="Volcengine" height="50" /></td>
  </tr>
</table>

你可能也会用到这些项目：[翻译用 LLM 怎么选？](https://github.com/CYBIRD-D/How-to-Choose-your-LLM-Model-for-translation/tree/main) · [本地翻译模型合集](https://github.com/CYBIRD-D/Local-LLMs-Collection-For-Translation) · [LLM 发布时间线](https://github.com/CYBIRD-D/AI-Model-LLM-Timeline) · [官方 API 价格对比](https://github.com/CYBIRD-D/LLM-API-Price-Tracker)

**API 基本使用方法：** 在平台注册并开通对应服务，获取 API Key 和接口地址，然后在支持该接口的软件中填入相关信息。使用前注意密钥有效期、免费额度和是否会自动转为付费调用。

## 目录

**中国大陆平台**
- [AMD Radeon Cloud Token Factory（中国站）](#amd-radeon-cloud-token-factory中国站)
- [Index-Translate（哔哩哔哩）](#index-translate哔哩哔哩)
- [魔搭社区（ModelScope）](#魔搭社区modelscope)
- [硅基流动（SiliconFlow）](#硅基流动siliconflow)
- [腾讯云 TokenHub](#腾讯云-tokenhub)
- [火山方舟（Volcengine Ark）](#火山方舟volcengine-ark)
- [扣子（Coze）](#扣子coze)
- [快手万擎（StreamLake Vanchin）](#快手万擎streamlake-vanchin)
- [讯飞星火（iFLYTEK Spark）](#讯飞星火iflytek-spark)
- [心流（iFlow，已停止服务）](#心流iflow已停止服务)

**国际平台**
- [AMD AI Developer Program](#amd-ai-developer-program)
- [Google Gemini / Gemma 4](#google-gemini--gemma-4)
- [NVIDIA NIM](#nvidia-nim)
- [~~Ollama~~](#ollama)
- [Groq](#groq)
- [~~Cerebras~~](#cerebras)
- [OpenRouter](#openrouter)
- [Cloudflare Workers AI](#cloudflare-workers-ai)
- [Cohere](#cohere)
- [Z.ai](#zai)
- [GitHub Models（已停止服务）](#github-models已停止服务)
- [~~Mistral~~](#mistral)
- [SambaNova](#sambanova)
- [AionLabs](#aionlabs)
- [SKT](#skt)
- [IBM watsonx.ai](#ibm-watsonxai)
- [Scaleway](#scaleway)
- [Together AI（已取消免费层）](#together-ai已取消免费层)
- [LLM API 价格表](#llm-api-价格表)

---

## 中国大陆平台

> 本节包含真正的免费推理服务，也包含**有次数或有效期限制的试用额度**。注意活动政策会变动；

### AMD Radeon Cloud Token Factory（中国站）
> 最后核查：**2026 年 12 月 10 日**

**免费方式：** 每日重置的共享模型推理 API 额度，以 **pts** 计量；**不是一次性体验金**

**官方资料：** [Token Factory 控制台](https://developer.amd.com.cn/radeon/tokenfactory) · [中文使用文档](https://amd-aim.github.io/radeon-cloud-docs/zh-cn/guides/shared-models/) · [用量及额度](https://amd-aim.github.io/radeon-cloud-docs/api/usage/) · [限流规则](https://amd-aim.github.io/radeon-cloud-docs/api/rate-limits/) · [API 使用条款](https://amd-aim.github.io/radeon-cloud-docs/zh-cn/api/terms/)

**API 地址（兼容 OpenAI）：** `https://developer.amd.com.cn/radeon/api/v1`；亦支持兼容 Anthropic Messages 的接口，无需自行创建 GPU 云实例。

- **每天多少额度：** 每日北京时间 **00:00（UTC+8）** 重置。**不同账号的 pts/天额度可能不同，也可能调整**；
- 官方文档中的 **10 pts/天只是示例**，不能当作统一赠送额度。（实际使用中常见为 1 pt，非统一保证）
- **pts 代表什么：** 是模型调用的**用量计算单位**，不是现金、开发者积分、GPU 算力券，也不等于固定数量的 tokens；具体模型按每百万输入/输出 tokens 等分别计量，以模型卡显示的 pts 单价为准。
- **限流参考：** 网关通常 **20 RPM/账号**，接入层通常 **30 RPM/API Key**，每个 API Key 通常最多 **8 个并发请求**；实际还受模型后端共享容量限制。
<details>
  <summary>模型及额度换算（展开查看）</summary>

| 模型 | 输入（pts/百万 Token） | 输出（pts/百万 Token） | 1 pt 可用总 Token（输入:输出＝1:1） |
|---|---:|---:|---:|
| DeepSeek-V4-Flash | 0.14 | 0.28 | **4.76M** |
| DeepSeek-V4.1-Flash | 0.28 | 0.56 | **2.38M** |
| Qwen3.8-27B | 0.035 | 0.07 | **19.05M** |
| Qwen4-35B-A3B | 0.035 | 0.07 | **19.05M** |
| Qwen3.8-Flash-Next | 0.03666 | 0.07333 | **18.18M** |
| Inkling-2-Mini | 0.035 | 0.07 | **19.05M** |
| GLM-5.3-Flash | 0.14 | 0.28 | **4.76M** |
| MiMo-V2.6-Flash | 0.14 | 0.28 | **4.76M** |
| MiniCPM5-2B | 0.035 | 0.07 | **19.05M** |
| MiniCPM-V-4.7-1B | 0.035 | 0.07 | **19.05M** |
| MiniCPM-V-4.7-35B-A3B | 0.035 | 0.07 | **19.05M** |
| Gemma-4-31B-IT | 0.035 | 0.07 | **19.05M** |
| Hy4-flash | 0.14 | 0.28 | **4.76M** |

单价来自[官方模型目录](https://amd-aim.github.io/radeon-cloud-docs/models/overview/)（2026 年 12 月 6 日更新）。已退役的 DeepSeek-V4-Flash-Vision-Exp 不再列入。实际在线模型以 `GET /v1/models` 为准；换算不计缓存输入优惠。


</details>


---

### Index-Translate（哔哩哔哩）

> **资料核查：2026 年 11 月 13 日**

**官方资料：** [项目仓库](https://github.com/bilibili/Index-Translate) · [免费 API 使用说明](https://github.com/bilibili/Index-Translate#option-1-free-online-api-zero-gpu-setup) · [官方调用脚本](https://github.com/bilibili/Index-Translate/blob/main/inference/llm/call_api.py) · [在线体验](https://index-translate.bilibili.com/)

**API 地址（兼容 OpenAI）：** `https://index-translate.bilibili.com/v1`

- **模型：** `Index-Translate-35B-A3B`（官方免费 API 默认模型）。官方脚本另提供 `Index-Translate-2B`、`Index-Translate-9B` 的图片翻译调用示例；可用性以实际接口为准。
- **API Key：** 官方调用示例无需申请真实密钥；如果第三方客户端强制要求填写 API Key，可以使用占位字符串。
- **调用限制：** 通常约 **30 RPM**（每分钟 30 次请求，**经验参考值，并非官方公布的保证额度**）。官方尚未明确公开统一的每日 Token、每日请求次数及 TPM 限制。
- **支持功能：** 面向约 **150 种语言**的文本翻译，并支持图片翻译、术语表、翻译格式和指令约束。**这是翻译专用模型，不是通用聊天模型。**
- **接口格式：** 提供 OpenAI 兼容的 Chat Completions（`/v1/chat/completions`）及 Responses（`/v1/responses`）。图片翻译采用 `image_url` 格式。
- **第三方软件：** 浏览器扩展可能遇到 CORS 或 WAF 限制。项目提供 `python inference/llm/call_api.py --serve` 本地代理，可通过 `http://127.0.0.1:8080/v1` 接入沉浸式翻译等工具。自行直接调用时，官方图片翻译文档建议添加请求头 `User-Agent: Index-Translate-Client/1.0`。
- **长文本注意：** 有用户实测公共 35B API 处理较长文本时发生重复生成、提前停止或截断（[问题报告](https://github.com/bilibili/Index-Translate/issues/20)）。建议分段翻译；个别测试中的上下文/输出上限不应视为官方统一限制。

---

### 魔搭社区（ModelScope）

**免费方式：** 每日魔粒积分，可用于模型推理；并非无限次免费 API。

**官方资料：** [API-Inference 调用限制](https://modelscope.cn/docs/model-service/API-Inference/limits) · [魔粒体系公告（2026-08-10）](https://www.modelscope.cn/posts/435591) · [魔粒使用说明](https://www.modelscope.cn/magicube/usage)

**API 地址（兼容 OpenAI）：** `https://api-inference.modelscope.cn/v1`

- 使用 API-Inference 需要绑定**已完成实名认证的阿里云账号**。
- 根据现行魔粒体系，每日登录可领取 **200 魔粒**，绑定阿里云账号可额外获得 **50 魔粒/天**；参与社区活动还可能获得额外积分。
- 模型推理消耗参考：轻量模型约 **0.5 魔粒/次**，主流模型约 **1 魔粒/次**，旗舰模型约 **2 魔粒/次**。实际以具体模型的计费规则为准。
- 旧版规则列有**所有模型合计 2,000 次/天、单模型最多 500 次/天**，部分大型模型限制更严格。这些数字不能直接当作当前账号每天可获得的免费调用次数；还需考虑魔粒余额、模型限额及并发限制。
- 免费共享推理资源主要用于体验和开发测试，不保证生产环境服务等级；使用前请查看账号剩余积分及模型限制。

---

### 硅基流动（SiliconFlow）

**免费方式：** 部分模型长期标价为 0 元；另有活动代金券，两者应分开计算。

**官方资料：** [免费模型及限流规则](https://docs.siliconflow.cn/docs/userguide/faqs/rate-limit-and-upgradation) · [免费与 Pro 模型说明](https://docs.siliconflow.cn/docs/userguide/faqs/misc) · [2026 年代金券活动公告](https://www.siliconflow.cn/developer-talk/od7wj9rr23p95uhihmhrombp)

**API 地址（兼容 OpenAI）：** `https://api.siliconflow.cn/v1`

- 完成**实名认证**后，可调用模型列表中当前明确标注为**免费**的模型，相关推理费用为 **0 元**。
- 免费模型有**按模型区分的调用速率限制**。部分付费版本带有 `Pro/` 前缀，但不能仅凭模型大小或是否带有该前缀判断是否免费，应以模型详情页的实际价格为准。
- **活动代金券：** 官方 2026 年「推荐官」活动（**2026-01-15 至 2026-12-31**）提供实名认证后领取的 **16 元通用代金券**，须在活动中心**主动领取**，领取后 **180 天内有效**；邀请奖励另行计算。
- 仓库此前所写「中国手机号新用户注册即送 **2,000 万 tokens**」未能确认仍为当前普遍适用的注册权益，因此不再作为确定额度展示。

---

### 腾讯云 TokenHub

**免费方式：** 新用户一次性试用 Token；**不属于持续免费的模型 API**。

**官方资料：** [TokenHub 中国站新用户免费体验](https://cloud.tencent.com/document/product/1823/130053) · [TokenHub API 快速入门](https://cloud.tencent.com/document/product/1823/130058) · [旧混元平台停服公告](https://cloud.tencent.com/announce/detail/2287)

- **腾讯混元旧 API 平台已停止服务：** 旧平台于 **2026-06-30** 停止新购和创建密钥，于 **2026-09-30** 关闭原控制台及 API 服务。新的模型接入应使用 **TokenHub**，其提供混元及第三方模型。
- **中国大陆站：** 官方新用户活动说明列出语言模型 **100 万 tokens** 的试用额度，**领取后一年内有效**；活动公布的结束日期为 **2026-12-31**。这属于**一次性试用权益**，部分模型或账号可能有单独限制。
- 需要完成腾讯云**实名认证**。免费资源包可通过模型列表或开通页面领取，部分权益可能在首次调用时自动发放；最终以控制台显示为准。
- **避免意外扣费：** 如不希望试用额度耗尽后产生费用，请关闭后付费模式。未开启后付费时，免费额度用尽后调用将停止。
- **中国站与国际站不可混用：** 腾讯云国际站 TokenHub 的试用有效期为 **90 天**，部分模型开通还可能要求 **1 美元余额预授权**，与中国站的规则不同。
- 此前的旧版「Hunyuan-lite 免费」和旧混元平台 **100 万 tokens / 一年**资源包属于历史权益，不能作为已经停服的旧 API 仍可使用的依据。

---

### 火山方舟（Volcengine Ark）

**免费方式：** 模型推理 API 一次性体验额度；与扣子的积分体系不同。

**官方资料：** [安心体验模式](https://docs.volcengine.com/docs/ark/free-tokens-only-mode?lang=zh) · [模型开通与免费额度管理](https://docs.volcengine.com/docs/ark/activation-management?lang=zh)

- **安心体验模式：** 符合条件的**新用户**可通过该模式使用 **50 万 tokens** 模型推理体验额度；额度用尽后，符合条件的推理服务会**暂停而不是继续扣费**。
- 该模式须在**首次开通模型推理服务时**选择。已通过其他模式开通服务的账号可能不再符合条件；**关闭安心体验模式后不能重新开启**。
- 此模式的免费额度仅覆盖适用范围内的**模型推理 Token**。工具、插件、知识库等其他功能可能单独计费。
- 平台还可能提供其他按模型、活动或账号发放的免费资源包，具体数量与适用条件请查看控制台。
- 旧版「**500 资源点/天**」及豆包模型资源点消耗表属于**扣子（Coze）**的计费体系，**不是火山方舟 API 的免费额度或定价**，因此已从本节移除。

---

### 扣子（Coze）

**免费方式：** AI 应用与智能体平台积分；**不等同于通用模型推理 API 免费额度**。

**官方资料：** [2026 年订阅体系升级公告](https://docs.volcengine.com/docs/coze/button-subscription-package-upgrade?lang=zh) · [现行订阅套餐](https://docs.volcengine.com/docs/coze/Subscriptionpackage?lang=zh) · [积分规则](https://docs.volcengine.com/docs/coze/integral?lang=zh)

- **2026-01-18** 的套餐升级将「资源点」更名为「积分」。升级公告提出个人免费版**每日签到领取 1,500 积分**（**当天有效**），取代此前的 500 资源点/天。
- **现行资料存在口径差异：** 当前套餐表未将每月订阅积分列入个人免费版；积分规则又明确列出**新用户一次性获得 1,500 积分**（**30 天有效**），相关常见问题仍提及每日签到奖励。因此，不能在未查看账号活动页面的情况下保证所有用户每天都能固定领取 1,500 积分。
- 扣子积分主要用于平台产品和功能，**不能直接换算成火山方舟 API 的免费 Token 数量**。
- 原仓库中按旧版扣子资源点计算的豆包、DeepSeek、Kimi 模型消耗表已移除，以免把过期计费规则当作现行价格。

---

### 快手万擎（StreamLake Vanchin）

**免费方式：** 新用户或活动提供的模型在线推理试用资源包。

**官方资料：** [免费推理额度说明（2025-12-12 更新）](https://streamlake.com/document/WANQING/mdsor5767ob7s796sp6) · [模型计费说明](https://streamlake.com/document/WANQING/mdsorb4ejjptsmfyrn)

- 需要完成**注册、认证和服务开通**，方可使用符合条件的免费推理资源包。
- 免费资源包通常按**具体模型**发放，同一主账号下共享；未确认所有新用户均能领取相同数量的 Token，因此不填写统一免费额度。实际余额请在**费用中心 → 资源包**中查看。
- 资源包可抵扣符合条件的**在线推理输入、输出及缓存命中 Token**，但**不能抵扣批量推理**。
- **注意超额费用：** 免费额度过期或用尽后继续调用，可能产生按量计费账单。建议及时查看用量，并在支持的情况下限制或关闭后付费调用。

---

### 讯飞星火（iFLYTEK Spark）

**免费方式：** 部分模型标价为 0 元，另有独立的活动赠送额度。

**官方资料：** [Spark Lite HTTP API 文档](https://www.xfyun.cn/doc/spark/HTTP%E8%B0%83%E7%94%A8%E6%96%87%E6%A1%A3.html) · [Spark-X2.5 模型说明](https://www.xfyun.cn/doc/spark/Spark-X2.5%E6%A8%A1%E5%9E%8B%E4%BB%8B%E7%BB%8D.html) · [星火模型与价格页面](https://spark.xfyun.cn/sparkapi)

- **Spark Lite：** 官方 HTTP API 文档标注支持**免费使用**。
- **Spark Lite 经典 API 地址（兼容 OpenAI）：** `https://spark-api-open.xf-yun.com/v1/`。
- **Spark-X2.5-1.7B**（模型 ID：`spark-x2.5-1.7b`）：现行模型列表标价为 **0 元/百万 tokens**。
- **Spark-X2.5-4B**（模型 ID：`spark-x2.5-4b`）：模型列表出现 **0 元/百万 tokens / 限时免费**标注。X2.5 系列属于星火模型平台，调用前需另行确认适用的 API 地址及鉴权方式。
- 旧版「首次开通后，所有模型共享 **20 万免费 tokens，有效期一年**」未能找到明确的现行依据，故不再将其列为确定权益。

---

### 心流（iFlow，已停止服务）

**状态：原免费 LLM API 与托管模型库已于 2026 年 4 月 17 日停止服务，不再属于当前可用的免费模型 API 平台。**

**官方资料：** [2026-03-20 停服公告](https://vibex.iflow.cn/t/topic/4819) · [2026-04-17 停服通知](https://vibex.iflow.cn/t/topic/5753)

- 原有 **iFlow API 服务及托管模型库**于 **2026-04-17** 关闭，相关 iFlow CLI 内置模型访问也随之停止。
- iFlow CLI 仍可配置**其他平台的兼容 API**，但这不代表原心流托管模型服务恢复。
- 本条仅作**历史记录**，不应再列为可用免费 API 推荐项。

---

## 国际平台

### AMD AI Developer Program

> 最近核查：**2026 年 11 月 13 日**。
>
> **这是一次性开发者福利，不是每天续送的免费 LLM API。**

**官方资料：** [加入开发者计划](https://developer.amd.com/ai-developer-program/) · [申请要求及福利说明](https://developer.amd.com/resources/)

- 通过审核的开发者可以免费加入 AMD AI Developer Program，并在会员福利中申请以下优惠；按官方说明需在相关权益中**二选一**，不要默认两项都能领取。
- **AMD Developer Cloud：100 美元额度。** 这笔钱用于 AMD 云端 GPU 算力，可自行部署或运行模型；通过兑换链接激活后 **30 天内有效**。
- **Fireworks AI：50 美元额度。** 用于第三方 Fireworks AI 平台的相关服务，兑换码须在发放后 **90 天内使用**；兑换成功后，额度一般可持续使用到耗尽，仍受 Fireworks 条款约束。
- **注意区别：** AMD Developer Cloud 的 GPU 算力券并不是可以直接调用的托管模型 API 额度，也不能与 **AMD Radeon Cloud Token Factory 中国站**每天发放的 pts 混为一谈。

---

### Google Gemini / Gemma 4

> 最近核查：**2026 年 12 月 10 日**

**官方资料：** [各模型免费层与价格](https://ai.google.dev/gemini-api/docs/pricing) · [调用限制](https://ai.google.dev/gemini-api/docs/rate-limits) · [在 AI Studio 查看自己项目的额度](https://aistudio.google.com/rate-limit)

**接口地址：** `https://generativelanguage.googleapis.com`

- 根据英文版整理时的官方价格表，提供免费层的模型包括 **Gemini 4 Hydrogen、Gemini 3.8 Flash、Gemini 3.5 Flash-Lite 和 Gemma 4**。其他型号请查看价格页的 **Free Tier** 一栏。
- [Gemini Helium](https://ai.google.dev/gemini-api/docs/pricing#gemini-helium) (`gemini-helium`) — 提供免费层，项目限额请查看 [Google AI Studio](https://aistudio.google.com/rate-limit)。
  - **Gemini 4 Argon、Gemini 3.1 Pro Preview** 等不在免费层中
- Google **没有对所有免费账号统一保证的 RPM、TPM、RPD 数字**。额度会因项目、账号等级和模型而变化，最可靠的办法是直接查看自己的 AI Studio。
- 限额按**项目**计算，不是每把 API Key 独立计算。每日请求次数在**太平洋时间午夜**重置。
- 免费层提交的内容可能用于改进 Google 产品
- **非官方替代方案：** [AI Studio to API Adapter](https://github.com/iBUHub/AIStudioToAPI/blob/main/README_EN.md)。使用第三方适配器前需自行评估安全性和服务条款。

<details>
<summary>英文 README 中保留的旧版额度参考（并非当前统一保证）</summary>

| 模型 | 每分钟请求数（RPM） | 每分钟 Token（TPM） | 每天请求数（RPD） |
|---|---:|---:|---:|
| Gemini 2.5～3.8 Flash / 4 Hydrogen | 5 | 250K | 20 |
| Gemini 2.5 Flash-Lite | 10 | 250K | 20 |
| Gemini 3.1/3.5 Flash-Lite | 15 | 250K | 500 |
| Gemma 4 26B/31B | 30 | 16K | 14,400 |
| Antigravity(agent) | 60 | 100k | 100 | 

上述数值只用于理解曾出现过的额度水平，**不要据此判断你的账号现在能调用多少次**。Gemma 3、Gemini 2 Flash 等历史型号也已从旧表中划除。

</details>

---

### NVIDIA NIM

> 最近核查：**2026 年 10 月 30 日**

**官方模型目录：** https://build.nvidia.com/models

**API 地址（兼容 OpenAI）：** `https://integrate.api.nvidia.com/v1`

- 免费体验端点一般允许**最多约 40 RPM**（每分钟请求数），但不同模型、地区和共享负载可能使实际限制不同。
- 免费端点主要用于**试用和评估**；生产部署如需稳定的专用资源，应考虑部署自己的 NVIDIA NIM 实例。
- 下方是英文 README 收录的**部分示例模型**，并非固定、完整的模型总数。是否仍提供免费调用，要以 [NVIDIA 实时目录](https://build.nvidia.com/models) 中的 **Free Endpoint** 标记为准。
- 使用前请查看 NVIDIA 试用条款，避免直接输入机密数据。

Free Endpoint 标签不一定代表已开放程序化调用；请检查对应模型的 API Reference 是否提供实际调用示例，部分模型仅开放 Playground。本清单为参考，并非逐个实测在线的名单。

<details>
<summary>展开 NVIDIA 模型列表</summary>

#### DeepSeek
deepseek-ai/deepseek-v4-flash  
deepseek-ai/deepseek-v4-flash-0731  
deepseek-ai/deepseek-v4-pro  
deepseek-ai/deepseek-v4.1-flash  

#### Google
google/codegemma-7b  
google/gemma-7b  
google/gemma-4-31b-it  

#### Meta
meta/llama2-70b  
meta/llama-3.1-8b-instruct  
meta/llama-3.1-70b-instruct  
meta/llama-3.2-1b-instruct  
meta/llama-3.2-3b-instruct  
meta/llama-3.3-70b-instruct  
meta/muse-glimmer-30b  

#### Microsoft
microsoft/phi-4-mini-instruct  
microsoft/phi-4-mini-flash-reasoning  

#### MiniMax
minimaxai/minimax-m2.5  
minimaxai/minimax-m2.7  
minimaxai/minimax-m3.1-flash  

#### Mistral
mistralai/mistral-nemotron  
mistralai/mixtral-8x7b-instruct  
mistralai/mixtral-8x22b-instruct  
mistralai/mistral-large-4-1t-a52b  

#### 月之暗面 / Kimi
moonshotai/kimi-k2-instruct  
moonshotai/kimi-k2-thinking  
moonshotai/kimi-k3  

#### NVIDIA
nvidia/gliner-pii  
nvidia/llama-3.1-nemoguard-8b-content-safety  
nvidia/llama-3.1-nemoguard-8b-topic-control  
nvidia/llama-3.1-nemotron-safety-guard-8b-v3  
nvidia/llama-3.3-nemotron-super-49b-v1  
nvidia/llama-3.3-nemotron-super-49b-v1.5  
nvidia/llama-3.1-nemotron-ultra-253b-v1  
nvidia/nemotron-3-ultra-550b-a55b  
nvidia/nemotron-3.5-lightning-30b-a3b  
nvidia/nemotron-3.5-super-vl-120b-a12b  
nvidia/nemoguard-jailbreak-detect  
nvidia/nemotron-3-nano-30b-a3b  
nvidia/nemotron-3-super-120b-a12b  
nvidia/nemotron-content-safety-reasoning-4b  
nvidia/nvidia-nemotron-nano-9b-v2  
nvidia/riva-translate-4b-instruct-v1.1  
nvidia/riva-translate-4b-instruct-v2  
nvidia/usdcode  

#### OpenAI
openai/gpt-oss-20b  
openai/gpt-oss-120b  

#### Poolside
poolside/laguna-xs-2-1  

#### Qwen
qwen/qwen2.5-coder-32b-instruct  
qwen/qwen3-next-80b-a3b-instruct  
qwen/qwen3-next-80b-a3b-thinking  
qwen/qwq-32b  

#### Sarvam AI
sarvamai/sarvam-m  

#### StepFun
stepfun-ai/step-3.5-flash  
stepfun-ai/step-5-preview  

#### Stockmark
stockmark/stockmark-2-100b-instruct  

#### Thinking Machines
thinking-machines/inkling  

#### Upstage
upstage/solar-10.7b-instruct  

#### 智谱 / GLM
z-ai/glm4.7  
z-ai/glm5.1  
z-ai/glm-5.2  
z-ai/glm-5.3  
z-ai/glm-5.3-flash

</details>

---

### ~~Ollama~~

> 最近核查：**2026 年 11 月 13 日**。**目前的 Ollama 云端推理是按 Token 付费，无免费的云端模型 API。**

**官方资料：** [云端套餐与价格](https://ollama.com/pricing) · [云端模型列表](https://ollama.com/search?c=cloud) · [2026 年 8 月 31 日计费变更说明](https://ollama.com/blog/transparent-pricing)

- Ollama 已将原来的 Free 套餐替换为 Pay as you go （11 月 9 日）


<details>
<summary>展开 Ollama 云端模型价格（美元/百万 Token）</summary>

价格按 **100 万输入 Token + 100 万输出 Token**计算合计，不是每 100 万总 Token 的价格。

| 模型 | 输入 | 输出 | 合计 |
|---|---:|---:|---:|
| deepseek-v4.1-flash （低峰） | $0.15 | $0.60 | $0.75 |
| deepseek-v4.1-flash （标准） | $0.30 | $1.20 | $1.50 |
| deepseek-v4-pro （低峰） | $0.66 | $1.98 | $2.64 |
| deepseek-v4-pro （标准） | $1.32 | $3.96 | $5.28 |
| gemma4 | $0.14 | $0.40 | $0.54 |
| glm-5.3 / glm-5.2 | $1.40 | $4.40 | $5.80 |
| glm-5.3-flash | $0.15 | $0.50 | $0.65 |
| gpt-oss:120b | $0.15 | $0.60 | $0.75 |
| gpt-oss:20b | $0.07 | $0.30 | $0.37 |
| kimi-k3 | $3.00 | $15.00 | $18.00 |
| kimi-k2.7-code / kimi-k2.6 | $0.95 | $4.00 | $4.95 |
| minimax-m3.1-flash | $0.15 | $0.60 | $0.75 |
| minimax-m3 | $0.60 | $2.40 | $3.00 |
| minimax-m2.7 | $0.30 | $1.20 | $1.50 |
| mistral-large-4 | $0.70 | $2.10 | $2.80 |
| mistral-large-3 | $0.50 | $1.50 | $2.00 |
| muse-spark-open | $1.25 | $4.25 | $5.50 |
| nemotron-3-nano | $0.06 | $0.24 | $0.30 |
| nemotron-3-super | $0.015 | $0.60 | $0.615 |
| nemotron-3-ultra | $0.10 | $3.00 | $3.10 |

适用模型在**工作日 UTC 12:00–18:00 之外及整个周末**可使用低峰价。缓存输入如有单独报价，请以官方价格表为准。**以上都是付费云端价格，不是免费模型名单。**

</details>

---

### Groq

> 最近核查：**2026 年 11 月 13 日**

**官方限制：** https://console.groq.com/docs/rate-limits

**API 地址（兼容 OpenAI）：** `https://api.groq.com/openai/v1`

Groq 的免费层速率表中包含 **GPT-OSS 20B/120B、Qwen3.8 27B**。不同组织的真实限额可能不同；以下数字仅代表英文 README 当时记录的官方公开额度。

<details>
<summary>展开免费模型及限额</summary>

| 模型 | 每分钟请求数 | 每天请求数 | 每分钟 Token | 每天 Token |
| --- | ---: | ---: | ---: | ---: |
| openai/gpt-oss-120b | 30 | 1K | 8K | 200K |
| openai/gpt-oss-20b | 30 | 1K | 8K | 200K |
| qwen/qwen3.8-27b | 30 | 1K | 8K | 200K |

</details>

---

### ~~Cerebras~~

> 最近核查：**2026 年 12 月 10 日**

**一次性试用，而非循环免费额度：** 添加有效付款方式后获得 $5 体验金，激活后 30 天过期。额度耗尽或过期后，API 和 Playground 暂停，除非另行购买额度；不会自动转入付费。

API: `https://api.cerebras.ai` · [定价](https://www.cerebras.ai/pricing) · [试用限流](https://inference-docs.cerebras.ai/support/rate-limits)

---

### OpenRouter

> 最近核查：**2026 年 12 月 10 日**

**官方资料：** [免费模型列表](https://openrouter.ai/collections/free-models) · [定价](https://openrouter.ai/pricing) · [用量限制](https://openrouter.ai/docs/api-reference/limits)

**API 地址（兼容 OpenAI）：** `https://openrouter.ai/api/v1`

- 免费模型会随时变化，使用前应查看实时列表。可以通过 `openrouter/free` 自动路由到可用免费模型。
- **模型 ID 以 `:free` 结尾**的免费模型通常最多 **20 RPM**。
- 已购买额度少于 **10 美元**的账号，一般每天最多调用 **50 次**免费模型；累计购买至少 **10 美元**后通常提高到每天 **1,000 次**。
- **失败请求也可能占用免费调用次数**。价格虽然为 0、但 ID 不以 `:free` 结尾的模型，可能另有付款方式要求。

官方免费模型页说明，为兼容充值手续费，名义上购买 $10 额度的高限额实际从 $9 起生效。余额为负时，免费模型也会被禁止调用，需补充余额。 [官方免费模型页](https://openrouter.ai/collections/free-models)

| 模型版本（ID） | 已购买额度 | 每分钟请求上限 | 每天请求上限 |
| --- | ---: | ---: | ---: |
| *:free | < $10 已购额度 | 20 | 50 |
| *:free | ≥ $10 已购额度 | 20 | 1000 |

---

### Cloudflare Workers AI

> 最近核查：**2026 年 12 月 10 日**

**官方资料：** [模型价格](https://developers.cloudflare.com/workers-ai/platform/pricing/#llm-model-pricing) · [限流规则](https://developers.cloudflare.com/workers-ai/platform/limits/) · [模型目录](https://developers.cloudflare.com/workers-ai/models/) · [11 月 20 日下线公告](https://developers.cloudflare.com/changelog/post/2026-11-05-planned-model-deprecations/) · [AI Gateway 计费](https://developers.cloudflare.com/ai-gateway/features/unified-billing/)

- **Workers Free：每天 10,000 Neurons**，UTC 00:00 重置，用完后停止调用。Workers Paid 每月 $5 起，同样包含每日免费额度，超额部分每 1,000 Neurons 收费 $0.011。
- **需付费资格的模型：** GLM-5.3、DeepSeek V4.1 Flash 1017、Inkling 2 Small，即使还有免费 Neurons，也必须开通 Workers Paid 或使用 AI Gateway 预付费。普通文本生成默认 300 RPM；需付费模型在普通计费下为 20 RPM，AI Gateway 预付费下为 50 RPM。不要假设预付费调用优先扣除免费 Neurons。
- 已排除 2026 年 11 月 20 日公告下线的端点，即使旧价格仍出现在官方文档中。实际可用性以实时模型目录为准。

<details>
<summary>展开模型价格及每日 Token 换算</summary>

单位为美元/百万 Token，合计＝输入价＋输出价。按官方 Neuron 消耗、输入:输出＝1:1.3 计算，不计缓存优惠。**需付费资格的模型所列 Token 数仅供比较，并非免费账号可用额度。** 定价及使用条件相同的型号合并显示。

| 排名 | 提供商 | 模型 | 输入 | 输出 | 合计 | 每日 1 万 Neurons 约可用 Token（输入:输出＝1:1.3） | 备注 |
|---:|---|---|---:|---:|---:|---:|---|
| 1 | IBM | `@cf/ibm-granite/granite-4.0-h-micro` | $0.017 | $0.112 | **$0.129** | **~1.560M** | — |
| 2 | Daily | `@cf/daily-co/phonellm-mini-alpha-2` | $0.060 | $0.240 | **$0.300** | **~680K** | 电话智能体专项模型 |
| 3 | Mistral | `@cf/mistral/mistral-7b-instruct-v0.1` | $0.110 | $0.190 | **$0.300** | **~708K** | — |
| 4 | Meta | `@cf/meta/llama-3.1-8b-instruct-awq`<br>`@cf/meta/llama-3-8b-instruct-awq` | $0.123 | $0.266 | **$0.389** | **~539K** | 相同单价，合并显示 |
| 5 | Google | `@cf/google/gemma-4-26b-a4b-it` | $0.100 | $0.300 | **$0.400** | **~516K** | — |
| 6 | Meta | `@cf/meta/llama-3.1-8b-instruct-fp8-fast` | $0.045 | $0.384 | **$0.429** | **~465K** | — |
| 7 | Z.ai | `@cf/zai-org/glm-4.7-flash` | $0.060 | $0.400 | **$0.460** | **~435K** | — |
| 8 | OpenAI | `@cf/openai/gpt-oss-20b` | $0.200 | $0.300 | **$0.500** | **~429K** | — |
| 9 | Meta | `@cf/meta/llama-guard-3-8b` | $0.484 | $0.030 | **$0.514** | **~484K** | 安全分类模型 |
| 10 | Meta | `@cf/meta/llama-3.2-11b-vision-instruct` | $0.049 | $0.676 | **$0.725** | **~273K** | 支持视觉输入 |
| 11 | Google | `@cf/google/gemma-3-12b-it` | $0.345 | $0.556 | **$0.901** | **~237K** | — |
| 12 | AI Singapore | `@cf/aisingapore/gemma-sea-lion-v4-27b-it` | $0.351 | $0.555 | **$0.906** | **~236K** | — |
| 13 | Mistral | `@cf/mistralai/mistral-small-3.1-24b-instruct` | $0.351 | $0.555 | **$0.906** | **~236K** | — |
| 14 | OpenAI | `@cf/openai/gpt-oss-120b` | $0.350 | $0.750 | **$1.100** | **~191K** | — |
| 15 | Meta | `@cf/meta/llama-3.1-8b-instruct`<br>`@cf/meta/llama-3-8b-instruct` | $0.282 | $0.827 | **$1.109** | **~187K** | 相同单价，合并显示 |
| 16 | Meta | `@cf/meta/llama-4-scout-17b-16e-instruct` | $0.270 | $0.850 | **$1.120** | **~184K** | — |
| 17 | Thinking Machines | `@cf/thinkingmachines/inkling-2-small` | $0.300 | $1.000 | **$1.300** | **~158K** | 缓存输入 $0.100; 需付费结算 |
| 18 | DeepSeek | `@cf/deepseek-ai/deepseek-v4.1-flash-1017` | $0.300 | $1.200 | **$1.500** | **~136K** | 缓存输入 $0.006; 需付费结算 |
| 19 | Qwen | `@cf/qwen/qwen2.5-coder-32b-instruct` | $0.660 | $1.000 | **$1.660** | **~129K** | — |
| 20 | Meta | `@cf/meta/llama-3.1-70b-instruct-fp8-fast`<br>`@cf/meta/llama-3.3-70b-instruct-fp8-fast` | $0.293 | $2.253 | **$2.546** | **~78.5K** | 相同单价，合并显示 |
| 21 | Moonshot AI | `@cf/moonshotai/kimi-k2.5` | $0.600 | $3.000 | **$3.600** | **~56.2K** | 缓存输入 $0.100 |
| 22 | Qwen | `@cf/qwen/qwen3.8-27b` | $0.450 | $3.200 | **$3.650** | **~54.9K** | — |
| 23 | Z.ai | `@cf/zai-org/glm-5.3` | $1.400 | $4.400 | **$5.800** | **~35.5K** | 缓存输入 $0.260; 需付费结算 |
| 24 | Meta | `@cf/meta/llama-2-7b-chat-fp16` | $0.556 | $6.667 | **$7.223** | **~27.4K** | — |

</details>

**专项信息提取模型（仅按输入计费）：** Clairic 自 2026 年 12 月 1 日起为 $0.240/百万输入 Token（21,818 Neurons/百万，1 万 Neurons 约 458K 输入 Token）；Clairic Flash 为 $0.100（9,091 Neurons/百万，约 1.10M 输入 Token）。两者并非通用聊天模型，不适用 1:1.3 换算。

---

### Cohere

> 最近核查：**2026 年 10 月 30 日**

**官方限制：** https://docs.cohere.com/docs/rate-limits

**API 地址：** `https://api.cohere.ai/compatibility`

试用 Key 的聊天 API 限制为**每个模型约 20 次/分钟、所有接口合计每月 1,000 次调用**，适用于其提供的 Command A+、Command A Reasoning、Command A Translate、Command A Vision、Command A、Command R+、Command R、Command R7B、North Mini Code 等型号（实际可选型号以控制台为准）。

| 接口 | 试用速率限制（请求/分钟） | 试用上限（请求/月） |
|---------------------|----------------------------------|----------------------------------|
| 聊天 API            | 20/min （每个模型）               | 1000/month                       |

---

### Z.ai

> 最近核查：**2026 年 10 月 30 日**

**官方价格页：** https://docs.z.ai/guides/overview/pricing

**API 地址：** `https://api.z.ai/api/paas/v4`

当时在官方价格页面列为**免费**的模型：

- GLM-4.5-Flash
- GLM-4.7-Flash
- GLM-4.6V-Flash

**官方未公开适用于所有账号的统一限速数字**，请在控制台查看实际使用情况。

---

### GitHub Models（已停止服务）

**服务状态：** GitHub Models 已于 **2026 年 7 月 30 日**全面停止服务，原 Playground、模型目录、推理 API 和 BYOK 都不再可用。

此服务与 GitHub Copilot 是两回事，**GitHub Models 停服不代表 Copilot 停服**。

**历史资料：** https://docs.github.com/en/github-models/use-github-models/prototyping-with-ai-models#rate-limits

---

### ~~Mistral~~

> 最近核查：**2026 年 12 月 10 日**

**不再提供常规免费模型 API。** 免费模式仅包含 Vibe、Studio 的体验额度，不包含通用模型 API 用量。没有开通相应 API 套餐或按量付费时，模型请求返回 HTTP 402（错误码 2314）。需要预充值开通按量付费，或选择包含 API 用量的套餐。旧版免费限额不再适用。

API: `https://api.mistral.ai` · [用量与限额](https://docs.mistral.ai/admin/billing-usage/usage-limits) · [错误代码](https://docs.mistral.ai/resources/error-glossary)

---

### SambaNova

> 最近核查：**2026 年 12 月 10 日**

**官方免费层限制：** https://docs.sambanova.ai/docs/en/models/rate-limits#free-tier

当前官方免费层仅列出下方两个模型。

| 模型 | 每分钟请求数 | 每天请求数 | 每天 Token |
| --- | ---: | ---: | ---: |
| gpt-oss-120b | 20 | 20 | 200k |
| gemma-4-31B-it | 20 | 20 | 200k |

---

### AionLabs

> 最近核查：**2026 年 12 月 10 日**

**官方资料：** [调用限制](https://www.aionlabs.ai/docs/rate-limits/) · [模型目录](https://www.aionlabs.ai/docs/models/)

**API 地址：** `https://api.aionlabs.ai/v1`

免费层的共享限额为 **15 RPM、20,000 TPM、20,000 Token/天**。不同模型共享每日配额，而非每个模型独立赠送。

**新账号激活条件：** 需通过 Stripe 验证银行卡（不扣款，一张卡只能激活一个免费账号），或充值。激活前 API 返回 `403 permission_error`；强制验证政策实施前的旧账号仍可不绑卡使用。

| 模型 | 每分钟请求数 | 每天 Token |
| --- | ---: | ---: |
| Aion-2.0 (DeepSeek V3.2 微调版) | 15 | 20k |
| Aion-2.5 (改进自 Aion-2.0) | 15 | 20k |
| Aion-3.0 (GLM) | 15 | 20k |
| Aion-3.0 Mini (Deepseek) | 15 | 20k |
| Aion-3.5 (GLM) | 15 | 20k |
| Aion-3.5 Mini (GLM) | 15 | 20k |
| Aion-RP 1.0 (8B) (llama-3.1-8b 微调、开放权重) | 15 | 20k |

---

### SKT

**免费模型：** A.X 4.0（7B、72B，基于 Qwen2.5），主要面向**韩语与英语互译**。

**官方项目说明：** https://github.com/SKT-AI/A.X-4.0/blob/main/apis/README.md


官方公开测试 API 地址为 `https://guest-api.sktax.chat/v1`，模型 ID 为 `ax4`。匿名测试密钥见[官方鉴权说明](https://github.com/SKT-AI/A.X-4.0/blob/main/apis/README.md#authentication)。本次未进行实际接口调用。

---

### IBM watsonx.ai

> 最近核查：**2026 年 10 月 8 日**

**官方价格说明：** https://www.ibm.com/products/watsonx-ai/pricing

watsonx.ai 基础模型免费层的参考限额为 **2 RPS，每月 300,000 Token**。以账号控制台当前权益为准。

| 套餐 | 每秒请求数（RPS） | 每月 Token |
| --- | ---: | ---: |
| watsonx.ai 免费版（基础模型） | 2/sec | 300k |

---

### Scaleway

**免费方式：** 新账号提供**一次性 100 万 Token**免费体验，用完不自动续送。

**官方说明：** https://www.scaleway.com/en/docs/generative-apis/faq/#how-does-the-free-tier-work


新用户前 100 万 Token 免费，从第 1,000,001 个 Token 起按量收费；属于一次性体验，不自动续送。参见[官方产品页](https://www.scaleway.com/en/generative-apis/)。

---

### Together AI（已取消免费层）

**状态：** 不再提供原有的免费模型 API 层。旧的 Llama 3.3 70B 和 DeepSeek R1 Distill Llama 70B 免费端点不能作为现行可用选项。

**官方通知：** https://support.together.ai/articles/1862638756-changes-to-free-tier-and-billing-july-2025

---

## LLM API 价格表

> **数据日期：2026 年 12 月 26 日。** 本节同步自 [LLM API Official Pricing Tracker](https://github.com/CYBIRD-D/LLM-API-Price-Tracker)，不是实时价格接口。使用前请查看每行的「价格来源」，确认优惠是否仍然有效。

**怎么看价格：** 单位为 **美元/百万 Token**。输入价指 100 万输入 Token 的价格，输出价指 100 万输出 Token 的价格；**合计 = 输入价 + 输出价**，也就是「100 万输入 + 100 万输出」的总费用，并不是每 100 万总 Token 的费用。

缓存输入价格显示为 `—` 代表**未知或未单列**，不代表免费。表格按合计从低到高排序；相同合计时，优先排缓存输入确认更便宜的模型。不同的促销价/原价、高峰/低峰价格，以及来源仓库独立列出的加速档位，分别列示。

对分段计价的模型，排名使用最低或默认上下文区间；其他区间的价格见完整价格仓库。Qwen 采用阿里云百炼国际站（新加坡）价格。此处仅保留**八列价格信息**；需要开源情况、参数规模等信息可查看[完整价格仓库](https://github.com/CYBIRD-D/LLM-API-Price-Tracker#price-leaderboard)。

> Kimi K3.2 Flash 已公布价格，自助 API 尚未上线。Hy4.1 Flash 按折扣前的标价排名。

| 排名 | 提供商 | 模型 | 输入 | 缓存输入 | 输出 | 合计 | 价格来源 |
|---:|---|---|---:|---:|---:|---:|---|
| 1 | Qwen | Qwen3.7 Flash | $0.03 | — | $0.13 | **$0.16** | [来源](https://www.alibabacloud.com/help/en/model-studio/model-pricing) |
| 2 | Meta / OpenRouter | Muse Spark 1.2/1.3 Contributor | $0.10 | $0.002 | $0.20 | **$0.30** | [来源](https://openrouter.ai/meta/muse-spark-1.3-contributor) |
| 3 | Tencent / OpenRouter | Hy4 Flash | $0.07 | $0.003 | $0.281 | **$0.351** | [来源](https://cloud.tencent.com/tokenhub/hy4-flash-en) |
| 4 | Tencent / OpenRouter | Hy4.1 Flash | $0.07 | $0.003 | $0.281 | **$0.351** | [来源](https://openrouter.ai/tencent/hy4.1-flash) |
| 5 | Mistral | Mistral 5 Nano | $0.105 | $0.0125 | $0.30 | **$0.405** | [来源](https://docs.mistral.ai/inference/pricing?currency=usd) |
| 6 | Meta | Muse Ember 1.1 | $0.07 | $0.002 | $0.35 | **$0.42** | [来源](https://dev.meta.ai/docs/pricing-rate-limits) |
| 7 | Qwen | Qwen4-35B-A3B | $0.06 | $0.003 | $0.36 | **$0.42** | [来源](https://www.alibabacloud.com/help/en/model-studio/qwen4-35b-a3b) |
| 8 | Qwen | Qwen3.5 Flash | $0.10 | — | $0.40 | **$0.50** | [来源](https://www.alibabacloud.com/help/en/model-studio/model-pricing) |
| 9 | Meta | Muse Ember 1.0 | $0.10 | $0.004 | $0.50 | **$0.60** | [来源](https://dev.meta.ai/docs/pricing-rate-limits) |
| 10 | Anthropic | Claude Haiku 5.5 | $0.10 | $0.01 | $0.50 | **$0.60** | [来源](https://platform.claude.com/docs/en/models/haiku-5-5/overview) |
| 11 | OpenAI | GPT-6 Luna | $0.10 | $0.01 | $0.50 | **$0.60** | [来源](https://developers.openai.com/api/docs/pricing) |
| 12 | Qwen | Qwen3.8 Flash | $0.15 | — | $0.47 | **$0.62** | [来源](https://www.alibabacloud.com/help/en/model-studio/model-pricing) |
| 13 | GLM / Z.AI | GLM-5.3-Flash | $0.15 | $0.03 | $0.50 | **$0.65** | [来源](https://docs.z.ai/guides/overview/pricing) |
| 14 | DeepSeek | DeepSeek V4.1 Flash 1214 — Off-peak | $0.15 | $0.003 | $0.60 | **$0.75** | [来源](https://api-docs.deepseek.com/quick_start/pricing/) |
| 15 | MiniMax | MiniMax M3.1 Flash | $0.15 | $0.015 | $0.60 | **$0.75** | [来源](https://www.minimax.io/blog/minimax-m31f) |
| 16 | Mistral | Mistral Small 4 | $0.15 | $0.015 | $0.60 | **$0.75** | [来源](https://docs.mistral.ai/models/mistral-small-4-0-26-03) |
| 17 | Mistral | Mistral 5 Flash | $0.21 | $0.025 | $0.60 | **$0.81** | [来源](https://docs.mistral.ai/inference/pricing?currency=usd) |
| 18 | OpenAI | GPT-5.6 Luna | $0.20 | $0.02 | $1.20 | **$1.40** | [来源](https://developers.openai.com/api/docs/pricing) |
| 19 | Meta / OpenRouter | Muse Glimmer 30B | $0.30 | $0.04 | $1.10 | **$1.40** | [来源](https://openrouter.ai/meta/muse-glimmer-30b) |
| 20 | OpenAI | GPT-5.4 nano | $0.20 | $0.02 | $1.25 | **$1.45** | [来源](https://developers.openai.com/api/docs/pricing) |
| 21 | DeepSeek | DeepSeek V4.1 Flash 1214 — Peak | $0.30 | $0.006 | $1.20 | **$1.50** | [来源](https://api-docs.deepseek.com/quick_start/pricing/) |
| 22 | Kimi | Kimi K3.2 Flash | $0.30 | $0.006 | $1.20 | **$1.50** | [来源](https://www.kimi.com/en/blog/kimi-k3-2-flash) |
| 23 | Meta / OpenRouter | Muse Glimmer 1.5 | $0.30 | $0.04 | $1.20 | **$1.50** | [来源](https://openrouter.ai/meta/muse-glimmer-1.5) |
| 24 | MiniMax | MiniMax M2.7 | $0.30 | $0.06 | $1.20 | **$1.50** | [来源](https://platform.minimax.io/docs/guides/pricing-paygo) |
| 25 | MiniMax | MiniMax M3 | $0.30 | $0.06 | $1.20 | **$1.50** | [来源](https://platform.minimax.io/docs/guides/pricing-paygo) |
| 26 | Qwen | Qwen3.7 Plus (Promo) | $0.32 | — | $1.28 | **$1.60** | [来源](https://www.alibabacloud.com/help/en/model-studio/model-pricing) |
| 27 | Google | Gemini 3.1 Flash-Lite | $0.25 | $0.025 | $1.50 | **$1.75** | [来源](https://ai.google.dev/gemini-api/docs/pricing) |
| 28 | Qwen | Qwen3.6 Flash | $0.25 | — | $1.50 | **$1.75** | [来源](https://www.alibabacloud.com/help/en/model-studio/model-pricing) |
| 29 | Qwen | Qwen3.7 Plus (Regular Price) | $0.40 | — | $1.60 | **$2.00** | [来源](https://www.alibabacloud.com/help/en/model-studio/model-pricing) |
| 30 | MiniMax | MiniMax M3 — Priority | $0.45 | $0.09 | $1.80 | **$2.25** | [来源](https://platform.minimax.io/docs/guides/pricing-paygo) |
| 31 | DeepSeek | DeepSeek V4 Pro — Off-peak | $0.66 | $0.022 | $1.98 | **$2.64** | [来源](https://api-docs.deepseek.com/quick_start/pricing/) |
| 32 | Google | Gemini 3.5 Flash-Lite | $0.30 | $0.03 | $2.50 | **$2.80** | [来源](https://ai.google.dev/gemini-api/docs/pricing) |
| 33 | Mistral | Mistral Large 4 | $0.70 | $0.07 | $2.10 | **$2.80** | [来源](https://docs.mistral.ai/models/mistral-large-4-0) |
| 34 | Qwen | Qwen3.5 Plus | $0.40 | — | $2.40 | **$2.80** | [来源](https://www.alibabacloud.com/help/en/model-studio/model-pricing) |
| 35 | MiniMax | MiniMax M2.7 Highspeed | $0.60 | $0.06 | $2.40 | **$3.00** | [来源](https://platform.minimax.io/docs/guides/pricing-paygo) |
| 36 | xAI | Grok Build 0.1 | $1.00 | $0.20 | $2.00 | **$3.00** | [来源](https://docs.x.ai/developers/pricing) |
| 37 | Tencent / OpenRouter | Hy4 | $0.834 | $0.042 | $2.501 | **$3.335** | [来源](https://openrouter.ai/tencent/hy4) |
| 38 | Qwen | Qwen3.6 Plus | $0.50 | — | $3.00 | **$3.50** | [来源](https://www.alibabacloud.com/help/en/model-studio/model-pricing) |
| 39 | xAI | Grok 4.20/4.3 | $1.25 | $0.20 | $2.50 | **$3.75** | [来源](https://docs.x.ai/developers/pricing) |
| 40 | MiniMax | MiniMax M4 | $0.80 | $0.05 | $3.10 | **$3.90** | [来源](https://platform.minimax.io/docs/guides/pricing-paygo) |
| 41 | GLM / Z.AI | GLM-5 | $1.00 | $0.20 | $3.20 | **$4.20** | [来源](https://docs.z.ai/guides/overview/pricing) |
| 42 | Google | Gemini 3.6/3.8 Flash (Promo) | $0.75 | $0.075 | $3.75 | **$4.50** | [来源](https://ai.google.dev/gemini-api/docs/pricing) |
| 43 | Kimi | Kimi K2.6 | $0.95 | $0.16 | $4.00 | **$4.95** | [来源](https://www.kimi.com/) |
| 44 | Kimi | Kimi K2.7 Code | $0.95 | $0.19 | $4.00 | **$4.95** | [来源](https://www.kimi.com/) |
| 45 | GLM / Z.AI | GLM-5-Turbo | $1.20 | $0.24 | $4.00 | **$5.20** | [来源](https://docs.z.ai/guides/overview/pricing) |
| 46 | OpenAI | GPT-5.4 mini | $0.75 | $0.075 | $4.50 | **$5.25** | [来源](https://developers.openai.com/api/docs/pricing) |
| 47 | DeepSeek | DeepSeek V4 Pro — Peak | $1.32 | $0.044 | $3.96 | **$5.28** | [来源](https://api-docs.deepseek.com/quick_start/pricing/) |
| 48 | Meta / OpenRouter | Muse Spark 1.1/1.2/1.3 | $1.25 | $0.15 | $4.25 | **$5.50** | [来源](https://openrouter.ai/meta/muse-spark-1.3) |
| 49 | Meta / OpenRouter | Muse Spark Open | $1.25 | $0.15 | $4.25 | **$5.50** | [来源](https://openrouter.ai/meta/muse-spark-open) |
| 50 | GLM / Z.AI | GLM-5.1 | $1.40 | $0.26 | $4.40 | **$5.80** | [来源](https://docs.z.ai/guides/overview/pricing) |
| 51 | GLM / Z.AI | GLM-5.2/5.3 | $1.40 | $0.26 | $4.40 | **$5.80** | [来源](https://docs.z.ai/guides/overview/pricing) |
| 52 | GLM / Z.AI | GLM-5.4 | $1.40 | $0.26 | $4.40 | **$5.80** | [来源](https://docs.z.ai/guides/overview/pricing) |
| 53 | OpenAI | GPT-6.1 Terra | $1.00 | $0.05 | $5.00 | **$6.00** | [来源](https://developers.openai.com/api/docs/models/gpt-6.1-terra) |
| 54 | Qwen | Qwen4-Max | $1.50 | — | $4.50 | **$6.00** | [来源](https://www.alibabacloud.com/help/en/model-studio/model-pricing) |
| 55 | xAI | Grok 4.5 | $2.00 | $0.30 | $6.00 | **$8.00** | [来源](https://docs.x.ai/developers/pricing) |
| 56 | xAI | Grok 4.6 | $2.00 | $0.50 | $6.00 | **$8.00** | [来源](https://docs.x.ai/developers/pricing) |
| 57 | xAI | Grok 4.7 | $2.00 | $0.50 | $6.00 | **$8.00** | [来源](https://docs.x.ai/developers/pricing) |
| 58 | Qwen | Qwen3.8 Max | $2.00 | — | $6.00 | **$8.00** | [来源](https://www.alibabacloud.com/help/en/model-studio/model-pricing) |
| 59 | Google | Gemini 4 Hydrogen | $1.50 | $0.075 | $7.50 | **$9.00** | [来源](https://ai.google.dev/gemini-api/docs/pricing#gemini-4-hydrogen) |
| 60 | Google | Gemini Helium | $1.50 | $0.075 | $7.50 | **$9.00** | [来源](https://ai.google.dev/gemini-api/docs/pricing#gemini-helium) |
| 61 | Google | Gemini 3.6/3.8 Flash (Regular Price) | $1.50 | $0.15 | $7.50 | **$9.00** | [来源](https://ai.google.dev/gemini-api/docs/pricing) |
| 62 | Mistral | Mistral Medium 3.5 | $1.50 | $0.15 | $7.50 | **$9.00** | [来源](https://docs.mistral.ai/models/) |
| 63 | Kimi | Kimi K2.7 Code Highspeed | $1.90 | $0.38 | $8.00 | **$9.90** | [来源](https://www.kimi.com/) |
| 64 | Qwen | Qwen3.7 Max | $2.50 | — | $7.50 | **$10.00** | [来源](https://www.alibabacloud.com/help/en/model-studio/model-pricing) |
| 65 | Anthropic | Claude Sonnet 5.5 | $2.00 | $0.10 | $10.00 | **$12.00** | [来源](https://platform.claude.com/docs/en/about-claude/pricing) |
| 66 | Anthropic | Claude Sonnet 5.6 | $2.00 | $0.10 | $10.00 | **$12.00** | [来源](https://platform.claude.com/docs/en/models/sonnet-5-6/overview) |
| 67 | OpenAI | GPT-6.1 Sol | $2.00 | $0.10 | $10.00 | **$12.00** | [来源](https://developers.openai.com/api/docs/pricing) |
| 68 | OpenAI | GPT-6.2 Sol | $2.00 | $0.10 | $10.00 | **$12.00** | [来源](https://developers.openai.com/api/docs/models/gpt-6.2-sol) |
| 69 | Anthropic | Claude Sonnet 5 | $2.00 | $0.20 | $10.00 | **$12.00** | [来源](https://platform.claude.com/docs/en/about-claude/pricing) |
| 70 | OpenAI | GPT-6 Sol | $2.00 | $0.20 | $10.00 | **$12.00** | [来源](https://developers.openai.com/api/docs/pricing) |
| 71 | Kimi | Kimi K3.1 Pro | $2.00 | $0.20 | $10.00 | **$12.00** | [来源](https://platform.kimi.ai/) |
| 72 | Google | Gemini 3.1 Pro Preview | $2.00 | $0.20 | $12.00 | **$14.00** | [来源](https://ai.google.dev/gemini-api/docs/pricing) |
| 73 | OpenAI | GPT-5.6 Terra | $2.00 | $0.20 | $12.00 | **$14.00** | [来源](https://developers.openai.com/api/docs/pricing) |
| 74 | OpenAI | GPT-5.4 | $2.50 | $0.25 | $15.00 | **$17.50** | [来源](https://developers.openai.com/api/docs/pricing) |
| 75 | Google | Gemini 4 Neon | $3.00 | $0.15 | $15.00 | **$18.00** | [来源](https://ai.google.dev/gemini-api/docs/pricing#gemini-4-neon) |
| 76 | Anthropic | Claude Sonnet 4.6 | $3.00 | $0.30 | $15.00 | **$18.00** | [来源](https://platform.claude.com/docs/en/about-claude/pricing) |
| 77 | Kimi | Kimi K3 | $3.00 | $0.30 | $15.00 | **$18.00** | [来源](https://www.kimi.com/) |
| 78 | Anthropic | Claude Opus 5.5 | $4.00 | $0.20 | $20.00 | **$24.00** | [来源](https://platform.claude.com/docs/en/about-claude/pricing) |
| 79 | Anthropic | Claude Opus 5.6 | $4.00 | $0.20 | $20.00 | **$24.00** | [来源](https://platform.claude.com/docs/en/models/opus-5-6/overview) |
| 80 | Google | Gemini 4 Carbon | $4.00 | $0.20 | $20.00 | **$24.00** | [来源](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-carbon-now-available/) |
| 81 | Kimi | Kimi K3.1 Pro Highspeed | $4.00 | $0.20 | $20.00 | **$24.00** | [来源](https://platform.kimi.ai/) |
| 82 | Meta | Muse Wonder | $4.00 | $0.20 | $20.00 | **$24.00** | [来源](https://dev.meta.ai/models/muse-wonder) |
| 83 | OpenAI | GPT-5.6 Sol (Promo) | $4.00 | $0.40 | $20.00 | **$24.00** | [来源](https://developers.openai.com/api/docs/pricing) |
| 84 | Anthropic | Claude Opus 4.7/4.8/5 | $5.00 | $0.50 | $25.00 | **$30.00** | [来源](https://platform.claude.com/docs/en/about-claude/pricing) |
| 85 | OpenAI | GPT-5.5 | $5.00 | $0.50 | $30.00 | **$35.00** | [来源](https://developers.openai.com/api/docs/pricing) |
| 86 | OpenAI | GPT-5.6 Sol (Regular Price) | $5.00 | $0.50 | $30.00 | **$35.00** | [来源](https://developers.openai.com/api/docs/pricing) |
| 87 | Anthropic | Claude Fable 5.2 | $8.00 | $0.20 | $40.00 | **$48.00** | [来源](https://platform.claude.com/docs/en/models/fable-5-2/whats-new-fable-5-2) |
| 88 | OpenAI | GPT-6.2 Astra | $8.00 | $0.40 | $40.00 | **$48.00** | [来源](https://developers.openai.com/api/docs/models/gpt-6.2-astra) |
| 89 | OpenAI | GPT-6.3 Astra | $8.00 | $0.40 | $40.00 | **$48.00** | [来源](https://developers.openai.com/api/docs/models/gpt-6.3-astra) |
| 90 | Anthropic | Claude Fable 5.1 | $10.00 | $0.25 | $50.00 | **$60.00** | [来源](https://platform.claude.com/docs/en/about-claude/pricing) |
| 91 | Anthropic | Claude Fable 5 | $10.00 | $1.00 | $50.00 | **$60.00** | [来源](https://platform.claude.com/docs/en/about-claude/pricing) |
| 92 | OpenAI | GPT-6 Astra | $10.00 | $1.00 | $50.00 | **$60.00** | [来源](https://developers.openai.com/api/docs/pricing) |
| 93 | OpenAI | GPT-5.4/5.5 Pro | $30.00 | — | $180.00 | **$210.00** | [来源](https://developers.openai.com/api/docs/pricing) |

> **DeepSeek 峰谷价格：** 高峰时段为中国工作日（周一至周五，中国法定节假日除外）UTC **01:00–04:00** 和 **06:00–10:00**，其他时段为低峰。DeepSeek V4.1 Flash 1214 的低峰价为输入 **$0.15** / 缓存输入 **$0.003** / 输出 **$0.60**；高峰价分别为 **$0.30 / $0.006 / $1.20**（单位均为美元/百万 Token）。V4 Pro 的峰谷价格见上表。

---

[返回顶部](#免费-llm-api-平台汇总) · [English README](./readme.md)

CYBIRD-D 的原创内容采用 [MITNC-1.0](./LICENSE) 许可。第三方内容保留其原有许可条款。
