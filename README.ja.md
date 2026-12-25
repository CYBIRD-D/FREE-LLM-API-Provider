# 無料で使える LLM API・クラウドモデル一覧

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](./LICENSE)

[English](./readme.md) | [简体中文](./README.zh-CN.md) | [**日本語**](./README.ja.md) | [Português (Brasil)](./README.pt-BR.md)

> **情報の基準日：2026年12月10日。** 英語版 README の内容を日本語で整理したものです。モデルの提供状況・無料枠・キャンペーンは変更されるため、利用時には各サービスの公式サイトとアカウント画面を確認してください。

LLM をクラウド経由で試せるサービスをまとめました。**無料で何度も使えるAPI、毎日補充される枠、初回だけのトライアル、月額0ドルでも従量課金のサービス**は別物です。登録条件、利用回数、モデル、APIエンドポイントを比較できます。

**中国本土向けサービスの一覧は掲載していませんが、AMD Radeon Cloud Token FactoryとIndex-Translateは例外として収録しています。** その他の中国向けサービスは[中国語版](./README.zh-CN.md)または[英語版](./readme.md)を参照してください。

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

**関連プロジェクト：** [翻訳向けLLMの選び方](https://github.com/CYBIRD-D/How-to-Choose-your-LLM-Model-for-translation/tree/main) · [ローカル翻訳モデル集](https://github.com/CYBIRD-D/Local-LLMs-Collection-For-Translation) · [LLMリリース年表](https://github.com/CYBIRD-D/AI-Model-LLM-Timeline) · [公式API料金トラッカー](https://github.com/CYBIRD-D/LLM-API-Price-Tracker)

**使い方の基本：** 使いたいサービスに登録してAPIキーと接続先URLを取得し、対応するアプリに設定します。無料枠の期限・本人確認・課金への自動移行には注意してください。

## 目次

- [AMD Radeon Cloud Token Factory（中国向け）](#amd-radeon-cloud-token-factory中国向け)
- [Index-Translate（bilibili）](#index-translatebilibili)
- [AMD AI Developer Program](#amd-ai-developer-program)
- [Google Gemini / Gemma 4](#google-gemini--gemma-4)
- [NVIDIA NIM](#nvidia-nim)
- [~~Ollama~~](#ollama)
- [Groq](#groq)
- [~~Cerebras（無料利用の実用性が低い）~~](#cerebras無料利用の実用性が低い)
- [OpenRouter](#openrouter)
- [Cloudflare Workers AI](#cloudflare-workers-ai)
- [Cohere](#cohere)
- [Z.ai](#zai)
- [GitHub Models（サービス終了）](#github-modelsサービス終了)
- [~~Mistral~~](#mistral)
- [SambaNova](#sambanova)
- [AionLabs](#aionlabs)
- [SKT](#skt)
- [IBM watsonx.ai](#ibm-watsonxai)
- [Scaleway](#scaleway)
- [Together AI（無料枠終了）](#together-ai無料枠終了)
- [LLM API料金比較表](#llm-api料金比較表)

---

## 海外・国際向けサービス

### AMD Radeon Cloud Token Factory（中国向け）

> **参照情報：2026年12月10日。** 中国本土と海外の双方で利用できるサービスとして掲載しています。実際の登録条件や接続状況は利用者によって異なります。

**無料枠：** 共有モデルAPIの使用量が**毎日補充されるポイント（pts）制**。初回だけのトライアルではありません。

**公式情報：** [Token Factory](https://developer.amd.com.cn/radeon/tokenfactory) · [モデル一覧と単価](https://amd-aim.github.io/radeon-cloud-docs/models/overview/) · [利用量と無料枠](https://amd-aim.github.io/radeon-cloud-docs/api/usage/) · [レート制限](https://amd-aim.github.io/radeon-cloud-docs/api/rate-limits/) · [利用規約](https://amd-aim.github.io/radeon-cloud-docs/api/terms/)

**OpenAI互換API：** `https://developer.amd.com.cn/radeon/api/v1`。Anthropic Messages形式にも対応します。自分でGPUサーバーを起動する必要はありません。

- **更新時刻：** 毎日**北京時間00:00（UTC+8）**。1日あたりのポイント付与数はアカウントによって異なり、変更される場合もあります。公式ドキュメントの「10 pts/日」は例示であり、全アカウント共通の保証ではありません。
- **ptsとは：** トークン利用量に対する独自の計量単位で、現金やGPUクレジットとは別です。モデルごとに入力・出力の料金が異なります。最新の値はモデルカードで確認してください。
- **レート制限の目安：** ゲートウェイで**20 RPM/アカウント**、受付側で**30 RPM/APIキー**、**同時実行はAPIキーあたり最大8件**。共有バックエンド側の状況により実際の上限は変わります。
- **モデルID：** 一覧の表記をそのまま `model` に指定してください。例：`DeepSeek-V4.1-Flash`（モデルカード上の名称には `-1017` が付く場合があります）。現在公開中のモデルは `GET /v1/models` で確認できます。

<details>
<summary>モデル別のポイント消費と、1 ptで使えるトークン数を表示</summary>

| モデル | 入力（pts/100万トークン） | 出力（pts/100万トークン） | 1 ptあたりの合計トークン数（入力:出力＝1:1） |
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

料金は[公式モデル一覧](https://amd-aim.github.io/radeon-cloud-docs/models/overview/)（2026年12月6日更新）に基づきます。終了済みの DeepSeek-V4-Flash-Vision-Exp は除外しています。実際の提供モデルは `GET /v1/models` で確認してください。キャッシュ割引は試算に含めていません。

この表は元の中国語READMEに掲載されたモデル・単価を引き継いだものです。右端は入力と出力を同量使った場合の**合計トークン数の概算**です。最新の単価や利用可能モデルは公式サイトで確認してください。

</details>

---


### Index-Translate（bilibili）

> **更新日：2026年11月13日**

**公式リンク：** [GitHubリポジトリ](https://github.com/bilibili/Index-Translate) · [無料APIの使い方](https://github.com/bilibili/Index-Translate#option-1-free-online-api-zero-gpu-setup) · [公式Pythonスクリプト](https://github.com/bilibili/Index-Translate/blob/main/inference/llm/call_api.py) · [オンラインデモ](https://index-translate.bilibili.com/)

**APIエンドポイント（OpenAI互換）：** `https://index-translate.bilibili.com/v1`

- **モデル：** 無料APIの標準モデルは `Index-Translate-35B-A3B`。公式スクリプトには `Index-Translate-2B` と `Index-Translate-9B` を使った画像翻訳の例もあります。実際に利用できるかはAPI側で確認してください。
- **APIキー：** 公式の呼び出し例では本物のAPIキーは不要です。アプリで入力を求められる場合は、ダミーの文字列を設定できます。
- **レート制限：** 通常は**約30 RPM（1分あたり約30リクエスト）**が目安です。**実利用に基づく参考値であり、公式に保証された上限ではありません。**
- **できること：** 約**150言語**のテキスト翻訳、画像翻訳、用語集の指定、書式や翻訳ルールの指定に対応。**翻訳に特化したモデルで、汎用チャット向けではありません。**
- **API形式：** OpenAI互換のChat Completions（`/v1/chat/completions`）とResponses（`/v1/responses`）。画像翻訳では `image_url` 形式を使います。
- **ほかのアプリとの連携：** ブラウザー拡張から直接呼ぶと、CORSやWAFに阻まれる場合があります。公式の `python inference/llm/call_api.py --serve` でローカル中継サーバーを立ち上げ、`http://127.0.0.1:8080/v1` を使えばImmersive Translateなどと連携できます。直接呼ぶ際は、公式の画像翻訳ガイドで推奨されている `User-Agent: Index-Translate-Client/1.0` ヘッダーも参照してください。
- **長文の注意点：** 公開35B APIへの長い入力で、訳文の繰り返し・途中終了・切り捨てが報告されています（[報告](https://github.com/bilibili/Index-Translate/issues/20)）。長文は分割して翻訳するのが無難です。個別テストで観測された上限を公式共通の制限とは扱わないでください。

---

### AMD AI Developer Program

> 確認日：**2026年11月2日**。**一度限りの開発者向け特典であり、毎日補充される無料LLM APIではありません。**

**公式情報：** [プログラムへの参加](https://developer.amd.com/ai-developer-program/) · [特典・申請条件](https://developer.amd.com/resources/)

- 承認された開発者は無料で参加できます。特典の申請では、以下の**どちらか一つを選ぶ**形式です。両方もらえるとは限りません。
- **AMD Developer Cloud：100米ドル分**。AMDのクラウドGPU計算資源に利用でき、モデルを自分で展開・実行できます。交換リンクから有効化した後、**30日で失効**します。
- **Fireworks AI：50米ドル分**。外部サービスのFireworks AIで利用できる特典です。コードは発行から**90日以内**に引き換える必要があり、引換後は原則として使い切るまで有効です（Fireworks側の規約が適用されます）。
- **注意：** GPU利用クレジットはホスト済みLLMのAPI無料枠とは異なります。中国向けの **AMD Radeon Cloud Token Factory** の日次ptsとも別制度です。

---

### Google Gemini / Gemma 4

> 確認日：**2026年12月10日**

**公式情報：** [モデル別料金・無料枠](https://ai.google.dev/gemini-api/docs/pricing) · [レート制限](https://ai.google.dev/gemini-api/docs/rate-limits) · [AI Studioで利用枠を確認](https://aistudio.google.com/rate-limit)

**エンドポイント：** `https://generativelanguage.googleapis.com`

- 元の料金表で無料枠が確認できた例は、**Gemini 4 Hydrogen、Gemini 3.8 Flash、Gemini 3.5 Flash-Lite、Gemma 4**です。他のモデルは公式ページの「Free Tier」欄を確認してください。
- [Gemini Helium](https://ai.google.dev/gemini-api/docs/pricing#gemini-helium) (`gemini-helium`) — 無料枠あり。プロジェクトの上限は次のページで確認できます。 [Google AI Studio](https://aistudio.google.com/rate-limit)
- **Gemini 4 Argon と Gemini 3.1 Pro Preview** は無料枠対象外です。その他のProモデルも個別に確認が必要です。
- 無料アカウントすべてに共通する確定的なRPM・TPM・RPDはありません。実際の上限は**モデル・プロジェクト・アカウントの利用レベル**で変わります。
- 上限はAPIキー単位ではなく**プロジェクト単位**。1日のリクエスト枠は**米国太平洋時間の午前0時**にリセットされます。
- 無料枠で入力したデータは、Google製品の改善に利用される可能性があります。
- **非公式の方法：** [AI Studio to API Adapter](https://github.com/iBUHub/AIStudioToAPI/blob/main/README_EN.md)。利用前にセキュリティと利用規約を確認してください。

<details>
<summary>過去の上限値の例（現在の全ユーザー共通枠ではありません）</summary>

| モデル | RPM | TPM | RPD |
|---|---:|---:|---:|
| Gemini 2.5～3.8 Flash / 4 Hydrogen | 5 | 250K | 20 |
| Gemini 2.5 Flash-Lite | 10 | 250K | 20 |
| Gemini 3.1/3.5 Flash-Lite | 15 | 250K | 500 |
| Gemma 4 26B/31B | 30 | 16K | 14,400 |

上記は旧READMEに載っていた参考値で、現在のアカウントに保証された上限ではありません。

</details>

---

### NVIDIA NIM

> 確認日：**2026年10月30日**

**モデル一覧：** https://build.nvidia.com/models

**OpenAI互換エンドポイント：** `https://integrate.api.nvidia.com/v1`

- 無料試用エンドポイントは一般的に**最大約40 RPM**ですが、モデルや利用者の集中によって制限されることがあります。
- 試用・検証用の共有サービスです。安定した商用運用には、専用環境へのNIMの展開を検討してください。
- 以下は**一部のモデルを挙げた参考一覧**です。現在無料で試せるかどうかは、公式カタログの **Free Endpoint** 表示で確認してください。
- 機密情報を送る前にデータの取扱条件も確認してください。

Free Endpointと表示されてもAPIが公開されているとは限りません。各モデルのAPI Referenceで実際の呼び出し例を確認してください。Playground限定のモデルもあり、以下は全モデルの稼働を実測した一覧ではありません。

<details>
<summary>モデル一覧を開く</summary>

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

#### Moonshot AI / Kimi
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

#### Z.ai / GLM
z-ai/glm4.7  
z-ai/glm5.1  
z-ai/glm-5.2  
z-ai/glm-5.3  
z-ai/glm-5.3-flash

</details>

---

### ~~Ollama~~

> 確認日：**2026年10月30日**。**Ollama Cloudの利用料金はトークン従量制です。「月額0ドル」は「推論が無料」という意味ではありません。**

**公式情報：** [料金とプラン](https://ollama.com/pricing) · [クラウドモデル](https://ollama.com/search?c=cloud) · [2026年8月31日の料金制度変更](https://ollama.com/blog/transparent-pricing)

- **Pay as you go（月額0ドル）**では、クラウドの推論利用量に応じて購入済みクレジットが消費されます。従来の「無料モデル一覧」「3時間ごとの枠リセット」を現行の共通特典として扱わないでください。


<details>
<summary>Ollama Cloudのモデル別料金（米ドル／100万トークン）</summary>

合計は**入力100万＋出力100万トークン**の費用です。

| モデル | 入力 | 出力 | 合計 |
|---|---:|---:|---:|
| deepseek-v4.1-flash （オフピーク） | $0.15 | $0.60 | $0.75 |
| deepseek-v4.1-flash （通常） | $0.30 | $1.20 | $1.50 |
| deepseek-v4-pro （オフピーク） | $0.66 | $1.98 | $2.64 |
| deepseek-v4-pro （通常） | $1.32 | $3.96 | $5.28 |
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

対象モデルのオフピーク料金は、平日**UTC 12:00～18:00以外**および週末全体に適用されます。キャッシュ入力の料金は[公式表](https://ollama.com/pricing)を参照してください。**ここにあるのは有料クラウドの料金です。**

</details>

---

### Groq

> 確認日：**2026年10月30日**

**公式制限：** https://console.groq.com/docs/rate-limits

**OpenAI互換エンドポイント：** `https://api.groq.com/openai/v1`

無料プランの公開された制限表には、**GPT-OSS 20B／120B、Qwen3.8 27B**などが掲載されています。組織ごとに上限が変わることがあります。

<details>
<summary>無料モデルと制限を表示</summary>

| モデル | リクエスト/分 | リクエスト/日 | トークン/分 | トークン/日 |
| --- | ---: | ---: | ---: | ---: |
| openai/gpt-oss-120b | 30 | 1K | 8K | 200K |
| openai/gpt-oss-20b | 30 | 1K | 8K | 200K |
| qwen/qwen3.8-27b | 30 | 1K | 8K | 200K |

</details>

---

### ~~Cerebras（無料利用の実用性が低い）~~

> 確認日：**2026年12月10日**

**継続的な無料枠ではなく一度限りの試用です。** 有効な支払い方法を登録すると5米ドル分のクレジットが付与され、有効化から30日で失効します。使い切るか失効すると、別途購入しない限りAPIとPlaygroundは停止し、自動課金はありません。

API: `https://api.cerebras.ai` · [料金](https://www.cerebras.ai/pricing) · [試用時の制限](https://inference-docs.cerebras.ai/support/rate-limits)

---

### OpenRouter

> 確認日：**2026年12月10日**

**公式情報：** [無料モデル一覧](https://openrouter.ai/collections/free-models) · [料金](https://openrouter.ai/pricing) · [制限](https://openrouter.ai/docs/api-reference/limits)

**OpenAI互換エンドポイント：** `https://openrouter.ai/api/v1`

- 無料モデルの顔ぶれは変わります。`openrouter/free` を指定すると、対応する無料モデルに自動で振り分けられます。
- IDが `:free` で終わるモデルは一般的に**20 RPM**まで。
- 購入済みクレジットが**10米ドル未満**のアカウントは**1日50リクエスト**、累計**10米ドル以上**で**1日1,000リクエスト**が目安です。
- **失敗したリクエストもカウント対象**です。料金表示が $0 でも `:free` が付かないモデルには、別途支払い条件がある場合があります。

公式の無料モデル一覧によると、10米ドル購入という名目上の条件には手数料を考慮した例外があり、上位枠は9米ドルから適用されます。残高がマイナスになると無料モデルも利用できず、入金が必要です。 [公式無料モデル一覧](https://openrouter.ai/collections/free-models)

| モデルの種類（ID） | 購入済みクレジット | リクエスト/分 | リクエスト/日 |
| --- | ---: | ---: | ---: |
| *:free | < $10 相当の購入済みクレジット | 20 | 50 |
| *:free | ≥ $10 相当の購入済みクレジット | 20 | 1000 |

---

### Cloudflare Workers AI

> 確認日：**2026年12月10日**

**公式情報：** [モデル別料金](https://developers.cloudflare.com/workers-ai/platform/pricing/#llm-model-pricing) · [レート制限](https://developers.cloudflare.com/workers-ai/platform/limits/) · [モデル一覧](https://developers.cloudflare.com/workers-ai/models/) · [11月20日の提供終了](https://developers.cloudflare.com/changelog/post/2026-11-05-planned-model-deprecations/) · [AI Gatewayの課金](https://developers.cloudflare.com/ai-gateway/features/unified-billing/)

- **Workers Free：毎日10,000 Neurons**。UTC 00:00にリセットされ、使い切ると呼び出しが止まります。Workers Paid（月額5米ドルから）も同じ無料枠を含み、超過分は1,000 Neuronsあたり $0.011 です。
- **有料設定が必要なモデル：** GLM-5.3、DeepSeek V4.1 Flash 1017、Inkling 2 Small。無料枠が残っていてもWorkers PaidまたはAI Gatewayの前払いクレジットが必要です。通常のテキスト生成は300 RPM、有料対象は標準課金で20 RPM、AI Gateway前払いで50 RPMが既定値です。前払い利用で無料Neuronが先に消費されるとは限りません。
- 2026年11月20日に提供終了と告知されたモデルは、古い料金表に残っている場合も除外しています。実際の提供状況は公式モデル一覧で確認してください。

<details>
<summary>モデル料金と1日あたりのトークン数の概算</summary>

単位は米ドル／100万トークン、合計は入力＋出力です。公式Neuron消費率と入力:出力＝1:1.3から算出し、キャッシュ割引は含めません。**有料設定が必須のモデルの数値は比較用であり、無料アカウントの利用枠ではありません。** 料金・条件が同じモデルはまとめています。

| 順位 | 提供元 | モデル | 入力 | 出力 | 合計 | 1万 Neurons で使える推定トークン数/日（入力:出力＝1:1.3） | 備考 |
|---:|---|---|---:|---:|---:|---:|---|
| 1 | IBM | `@cf/ibm-granite/granite-4.0-h-micro` | $0.017 | $0.112 | **$0.129** | **~1.560M** | — |
| 2 | Daily | `@cf/daily-co/phonellm-mini-alpha-2` | $0.060 | $0.240 | **$0.300** | **~680K** | 電話エージェント向け |
| 3 | Mistral | `@cf/mistral/mistral-7b-instruct-v0.1` | $0.110 | $0.190 | **$0.300** | **~708K** | — |
| 4 | Meta | `@cf/meta/llama-3.1-8b-instruct-awq`<br>`@cf/meta/llama-3-8b-instruct-awq` | $0.123 | $0.266 | **$0.389** | **~539K** | 同一料金のため統合 |
| 5 | Google | `@cf/google/gemma-4-26b-a4b-it` | $0.100 | $0.300 | **$0.400** | **~516K** | — |
| 6 | Meta | `@cf/meta/llama-3.1-8b-instruct-fp8-fast` | $0.045 | $0.384 | **$0.429** | **~465K** | — |
| 7 | Z.ai | `@cf/zai-org/glm-4.7-flash` | $0.060 | $0.400 | **$0.460** | **~435K** | — |
| 8 | OpenAI | `@cf/openai/gpt-oss-20b` | $0.200 | $0.300 | **$0.500** | **~429K** | — |
| 9 | Meta | `@cf/meta/llama-guard-3-8b` | $0.484 | $0.030 | **$0.514** | **~484K** | 安全性判定モデル |
| 10 | Meta | `@cf/meta/llama-3.2-11b-vision-instruct` | $0.049 | $0.676 | **$0.725** | **~273K** | 画像入力に対応 |
| 11 | Google | `@cf/google/gemma-3-12b-it` | $0.345 | $0.556 | **$0.901** | **~237K** | — |
| 12 | AI Singapore | `@cf/aisingapore/gemma-sea-lion-v4-27b-it` | $0.351 | $0.555 | **$0.906** | **~236K** | — |
| 13 | Mistral | `@cf/mistralai/mistral-small-3.1-24b-instruct` | $0.351 | $0.555 | **$0.906** | **~236K** | — |
| 14 | OpenAI | `@cf/openai/gpt-oss-120b` | $0.350 | $0.750 | **$1.100** | **~191K** | — |
| 15 | Meta | `@cf/meta/llama-3.1-8b-instruct`<br>`@cf/meta/llama-3-8b-instruct` | $0.282 | $0.827 | **$1.109** | **~187K** | 同一料金のため統合 |
| 16 | Meta | `@cf/meta/llama-4-scout-17b-16e-instruct` | $0.270 | $0.850 | **$1.120** | **~184K** | — |
| 17 | Thinking Machines | `@cf/thinkingmachines/inkling-2-small` | $0.300 | $1.000 | **$1.300** | **~158K** | キャッシュ入力 $0.100; 有料設定が必要 |
| 18 | DeepSeek | `@cf/deepseek-ai/deepseek-v4.1-flash-1017` | $0.300 | $1.200 | **$1.500** | **~136K** | キャッシュ入力 $0.006; 有料設定が必要 |
| 19 | Qwen | `@cf/qwen/qwen2.5-coder-32b-instruct` | $0.660 | $1.000 | **$1.660** | **~129K** | — |
| 20 | Meta | `@cf/meta/llama-3.1-70b-instruct-fp8-fast`<br>`@cf/meta/llama-3.3-70b-instruct-fp8-fast` | $0.293 | $2.253 | **$2.546** | **~78.5K** | 同一料金のため統合 |
| 21 | Moonshot AI | `@cf/moonshotai/kimi-k2.5` | $0.600 | $3.000 | **$3.600** | **~56.2K** | キャッシュ入力 $0.100 |
| 22 | Qwen | `@cf/qwen/qwen3.8-27b` | $0.450 | $3.200 | **$3.650** | **~54.9K** | — |
| 23 | Z.ai | `@cf/zai-org/glm-5.3` | $1.400 | $4.400 | **$5.800** | **~35.5K** | キャッシュ入力 $0.260; 有料設定が必要 |
| 24 | Meta | `@cf/meta/llama-2-7b-chat-fp16` | $0.556 | $6.667 | **$7.223** | **~27.4K** | — |

</details>

**情報抽出専用モデル（入力のみ課金）：** Clairicは2026年12月1日以降、100万入力トークンあたり $0.240（21,818 Neurons、1万 Neurons で約458K入力トークン）。Clairic Flashは $0.100（9,091 Neurons、約1.10M入力トークン）。汎用チャットモデルではないため、1:1.3の試算は適用しません。

---

### Cohere

> 確認日：**2026年10月30日**

**公式情報：** https://docs.cohere.com/docs/rate-limits

**API：** `https://api.cohere.ai/compatibility`

試用キーのChat APIは**モデルあたり20リクエスト/分、全エンドポイント合計で月1,000回**が目安です。対象の例：Command A+、Command A Reasoning、Command A Translate、Command A Vision、Command A、Command R+、Command R、Command R7B、North Mini Code。実際の利用可否は管理画面で確認してください。

| API | 試用時の上限（リクエスト/分） | 月間上限（リクエスト/月） |
|---------------------|----------------------------------|----------------------------------|
| チャット API            | 20/min （モデルごと）               | 1000/month                       |

---

### Z.ai

> 確認日：**2026年10月30日**

**公式料金：** https://docs.z.ai/guides/overview/pricing

**API：** `https://api.z.ai/api/paas/v4`

元の料金表で無料と掲載されていたモデル：

- GLM-4.5-Flash
- GLM-4.7-Flash
- GLM-4.6V-Flash

**全アカウントに共通する公式のRPM・TPM上限は確認できません。** 実際の利用制限はアカウントで確認してください。

---

### GitHub Models（サービス終了）

**GitHub Modelsは2026年7月30日に終了**しました。Playground、モデル一覧、推論API、持ち込みAPIキー機能（BYOK）は利用できません。GitHub Copilotとは別のサービスです。

**参考：** https://docs.github.com/en/github-models/use-github-models/prototyping-with-ai-models#rate-limits

---

### ~~Mistral~~

> 確認日：**2026年12月10日**

**通常の無料モデルAPIは提供されていません。** Free modeはVibeとStudioの試用枠のみで、一般的なモデルAPI利用は含まれません。API対応プランまたは従量課金を有効にしていない場合、モデルへのリクエストはHTTP 402（コード2314）になります。前払いの従量課金か、API利用を含むプランが必要です。旧無料APIの上限値は現行制度には適用されません。

API: `https://api.mistral.ai` · [使用状況と制限](https://docs.mistral.ai/admin/billing-usage/usage-limits) · [エラーコード](https://docs.mistral.ai/resources/error-glossary)

---

### SambaNova

> 確認日：**2026年12月10日**

**公式の無料プラン制限：** https://docs.sambanova.ai/docs/en/models/rate-limits#free-tier

現在の公式無料プランに掲載されているのは以下の2モデルです。

| モデル | リクエスト/分 | リクエスト/日 | トークン/日 |
| --- | ---: | ---: | ---: |
| gpt-oss-120b | 20 | 20 | 200k |
| gemma-4-31B-it | 20 | 20 | 200k |

---

### AionLabs

> 確認日：**2026年12月10日**

**公式情報：** [制限](https://www.aionlabs.ai/docs/rate-limits/) · [モデル一覧](https://www.aionlabs.ai/docs/models/)

**API：** `https://api.aionlabs.ai/v1`

無料枠は全モデルで共有され、**15 RPM、20,000 TPM、1日20,000トークン**が上限です。モデルごとに別々の1日枠が配られるわけではありません。

**新規アカウントの有効化：** Stripeでカード認証（請求なし、カード1枚につき無料アカウント1件）を行うか、入金が必要です。有効化前は `403 permission_error` が返ります。認証必須化前のアカウントはカードなしで引き続き利用できます。

| モデル | リクエスト/分 | トークン/日 |
| --- | ---: | ---: |
| Aion-2.0 (DeepSeek V3.2 微調整版) | 15 | 20k |
| Aion-2.5 (改良版 Aion-2.0) | 15 | 20k |
| Aion-3.0 (GLM) | 15 | 20k |
| Aion-3.0 Mini (Deepseek) | 15 | 20k |
| Aion-3.5 (GLM) | 15 | 20k |
| Aion-3.5 Mini (GLM) | 15 | 20k |
| Aion-RP 1.0 (8B) (llama-3.1-8b 微調整済み・重み公開) | 15 | 20k |

---

### SKT

**無料API：** A.X 4.0（Qwen2.5ベースの7B／72B）。主に**韓国語と英語**の処理・翻訳向けです。

**公式案内：** https://github.com/SKT-AI/A.X-4.0/blob/main/apis/README.md


公式公開テストAPIの接続先は `https://guest-api.sktax.chat/v1`、モデルIDは `ax4` です。公開ゲストキーは[公式の認証説明](https://github.com/SKT-AI/A.X-4.0/blob/main/apis/README.md#authentication)に記載されています。実際の呼び出しは今回テストしていません。

---

### IBM watsonx.ai

> 確認日：**2026年10月8日**

**公式料金：** https://www.ibm.com/products/watsonx-ai/pricing

基盤モデルの無料枠の参考値は**2 RPS、月30万トークン**です。アカウントに付与された最新の条件を確認してください。

| プラン | リクエスト/秒（RPS） | 月間トークン |
| --- | ---: | ---: |
| watsonx.ai 無料プラン（基盤モデル） | 2/sec | 300k |

---

### Scaleway

**無料枠：** アカウントあたり**初回100万トークン**。使い切っても自動補充されません。

**公式案内：** https://www.scaleway.com/en/docs/generative-apis/faq/#how-does-the-free-tier-work


新規利用者は最初の100万トークンを無料で利用でき、100万1トークン目から従量課金となります。一度限りの試用枠です。[公式サービス案内](https://www.scaleway.com/en/generative-apis/)を参照してください。

---

### Together AI（無料枠終了）

**現在の状態：** 以前の無料LLM推論プランは終了しています。Llama 3.3 70BやDeepSeek R1 Distill Llama 70Bの旧無料エンドポイントは、現行の無料サービスとして扱えません。

**公式告知：** https://support.together.ai/articles/1862638756-changes-to-free-tier-and-billing-july-2025

---

## LLM API料金比較表

> **データ更新日：2026年12月26日。** [LLM API Official Pricing Tracker](https://github.com/CYBIRD-D/LLM-API-Price-Tracker)から同期した参考情報であり、リアルタイム価格ではありません。利用前に各行の出典から最新料金を確認してください。

料金単位は**米ドル／100万トークン**です。**合計＝入力100万トークンの料金＋出力100万トークンの料金**で、合計100万トークンを使った費用ではありません。キャッシュ入力が `—` の場合は**料金不明または記載なし**で、無料を意味しません。

合計料金の安い順に並べ、同額の場合は比較できるキャッシュ入力料金が安いモデルを優先しています。プロモーションと通常料金、ピークとオフピーク、別料金の高速プランは個別の行です。コンテキスト長によって料金が変わるモデルは最安・基本の区間を採用しています。QwenはAlibaba Cloud Model Studioのシンガポール／国際版料金です。開放ウェイトの有無やパラメータ数は[元の料金トラッカー](https://github.com/CYBIRD-D/LLM-API-Price-Tracker#price-leaderboard)を参照してください。

> Kimi K3.2 Flash は発表済みの料金で、セルフサービス API はまだ利用できません。Hy4.1 Flash は割引前の定価で掲載しています。

| 順位 | プロバイダー | モデル | 入力 | キャッシュ入力 | 出力 | 合計 | 料金の出典 |
|---:|---|---|---:|---:|---:|---:|---|
| 1 | Qwen | Qwen3.7 Flash | $0.03 | — | $0.13 | **$0.16** | [出典](https://www.alibabacloud.com/help/en/model-studio/model-pricing) |
| 2 | Meta / OpenRouter | Muse Spark 1.2/1.3 Contributor | $0.10 | $0.002 | $0.20 | **$0.30** | [出典](https://openrouter.ai/meta/muse-spark-1.3-contributor) |
| 3 | Tencent / OpenRouter | Hy4 Flash | $0.07 | $0.003 | $0.281 | **$0.351** | [出典](https://cloud.tencent.com/tokenhub/hy4-flash-en) |
| 4 | Tencent / OpenRouter | Hy4.1 Flash | $0.07 | $0.003 | $0.281 | **$0.351** | [出典](https://openrouter.ai/tencent/hy4.1-flash) |
| 5 | Mistral | Mistral 5 Nano | $0.105 | $0.0125 | $0.30 | **$0.405** | [出典](https://docs.mistral.ai/inference/pricing?currency=usd) |
| 6 | Meta | Muse Ember 1.1 | $0.07 | $0.002 | $0.35 | **$0.42** | [出典](https://dev.meta.ai/docs/pricing-rate-limits) |
| 7 | Qwen | Qwen4-35B-A3B | $0.06 | $0.003 | $0.36 | **$0.42** | [出典](https://www.alibabacloud.com/help/en/model-studio/qwen4-35b-a3b) |
| 8 | Qwen | Qwen3.5 Flash | $0.10 | — | $0.40 | **$0.50** | [出典](https://www.alibabacloud.com/help/en/model-studio/model-pricing) |
| 9 | Meta | Muse Ember 1.0 | $0.10 | $0.004 | $0.50 | **$0.60** | [出典](https://dev.meta.ai/docs/pricing-rate-limits) |
| 10 | Anthropic | Claude Haiku 5.5 | $0.10 | $0.01 | $0.50 | **$0.60** | [出典](https://platform.claude.com/docs/en/models/haiku-5-5/overview) |
| 11 | OpenAI | GPT-6 Luna | $0.10 | $0.01 | $0.50 | **$0.60** | [出典](https://developers.openai.com/api/docs/pricing) |
| 12 | Qwen | Qwen3.8 Flash | $0.15 | — | $0.47 | **$0.62** | [出典](https://www.alibabacloud.com/help/en/model-studio/model-pricing) |
| 13 | GLM / Z.AI | GLM-5.3-Flash | $0.15 | $0.03 | $0.50 | **$0.65** | [出典](https://docs.z.ai/guides/overview/pricing) |
| 14 | DeepSeek | DeepSeek V4.1 Flash 1214 — Off-peak | $0.15 | $0.003 | $0.60 | **$0.75** | [出典](https://api-docs.deepseek.com/quick_start/pricing/) |
| 15 | MiniMax | MiniMax M3.1 Flash | $0.15 | $0.015 | $0.60 | **$0.75** | [出典](https://www.minimax.io/blog/minimax-m31f) |
| 16 | Mistral | Mistral Small 4 | $0.15 | $0.015 | $0.60 | **$0.75** | [出典](https://docs.mistral.ai/models/mistral-small-4-0-26-03) |
| 17 | Mistral | Mistral 5 Flash | $0.21 | $0.025 | $0.60 | **$0.81** | [出典](https://docs.mistral.ai/inference/pricing?currency=usd) |
| 18 | OpenAI | GPT-5.6 Luna | $0.20 | $0.02 | $1.20 | **$1.40** | [出典](https://developers.openai.com/api/docs/pricing) |
| 19 | Meta / OpenRouter | Muse Glimmer 30B | $0.30 | $0.04 | $1.10 | **$1.40** | [出典](https://openrouter.ai/meta/muse-glimmer-30b) |
| 20 | OpenAI | GPT-5.4 nano | $0.20 | $0.02 | $1.25 | **$1.45** | [出典](https://developers.openai.com/api/docs/pricing) |
| 21 | DeepSeek | DeepSeek V4.1 Flash 1214 — Peak | $0.30 | $0.006 | $1.20 | **$1.50** | [出典](https://api-docs.deepseek.com/quick_start/pricing/) |
| 22 | Kimi | Kimi K3.2 Flash | $0.30 | $0.006 | $1.20 | **$1.50** | [出典](https://www.kimi.com/en/blog/kimi-k3-2-flash) |
| 23 | Meta / OpenRouter | Muse Glimmer 1.5 | $0.30 | $0.04 | $1.20 | **$1.50** | [出典](https://openrouter.ai/meta/muse-glimmer-1.5) |
| 24 | MiniMax | MiniMax M2.7 | $0.30 | $0.06 | $1.20 | **$1.50** | [出典](https://platform.minimax.io/docs/guides/pricing-paygo) |
| 25 | MiniMax | MiniMax M3 | $0.30 | $0.06 | $1.20 | **$1.50** | [出典](https://platform.minimax.io/docs/guides/pricing-paygo) |
| 26 | Qwen | Qwen3.7 Plus (Promo) | $0.32 | — | $1.28 | **$1.60** | [出典](https://www.alibabacloud.com/help/en/model-studio/model-pricing) |
| 27 | Google | Gemini 3.1 Flash-Lite | $0.25 | $0.025 | $1.50 | **$1.75** | [出典](https://ai.google.dev/gemini-api/docs/pricing) |
| 28 | Qwen | Qwen3.6 Flash | $0.25 | — | $1.50 | **$1.75** | [出典](https://www.alibabacloud.com/help/en/model-studio/model-pricing) |
| 29 | Qwen | Qwen3.7 Plus (Regular Price) | $0.40 | — | $1.60 | **$2.00** | [出典](https://www.alibabacloud.com/help/en/model-studio/model-pricing) |
| 30 | MiniMax | MiniMax M3 — Priority | $0.45 | $0.09 | $1.80 | **$2.25** | [出典](https://platform.minimax.io/docs/guides/pricing-paygo) |
| 31 | DeepSeek | DeepSeek V4 Pro — Off-peak | $0.66 | $0.022 | $1.98 | **$2.64** | [出典](https://api-docs.deepseek.com/quick_start/pricing/) |
| 32 | Google | Gemini 3.5 Flash-Lite | $0.30 | $0.03 | $2.50 | **$2.80** | [出典](https://ai.google.dev/gemini-api/docs/pricing) |
| 33 | Mistral | Mistral Large 4 | $0.70 | $0.07 | $2.10 | **$2.80** | [出典](https://docs.mistral.ai/models/mistral-large-4-0) |
| 34 | Qwen | Qwen3.5 Plus | $0.40 | — | $2.40 | **$2.80** | [出典](https://www.alibabacloud.com/help/en/model-studio/model-pricing) |
| 35 | MiniMax | MiniMax M2.7 Highspeed | $0.60 | $0.06 | $2.40 | **$3.00** | [出典](https://platform.minimax.io/docs/guides/pricing-paygo) |
| 36 | xAI | Grok Build 0.1 | $1.00 | $0.20 | $2.00 | **$3.00** | [出典](https://docs.x.ai/developers/pricing) |
| 37 | Tencent / OpenRouter | Hy4 | $0.834 | $0.042 | $2.501 | **$3.335** | [出典](https://openrouter.ai/tencent/hy4) |
| 38 | Qwen | Qwen3.6 Plus | $0.50 | — | $3.00 | **$3.50** | [出典](https://www.alibabacloud.com/help/en/model-studio/model-pricing) |
| 39 | xAI | Grok 4.20/4.3 | $1.25 | $0.20 | $2.50 | **$3.75** | [出典](https://docs.x.ai/developers/pricing) |
| 40 | MiniMax | MiniMax M4 | $0.80 | $0.05 | $3.10 | **$3.90** | [出典](https://platform.minimax.io/docs/guides/pricing-paygo) |
| 41 | GLM / Z.AI | GLM-5 | $1.00 | $0.20 | $3.20 | **$4.20** | [出典](https://docs.z.ai/guides/overview/pricing) |
| 42 | Google | Gemini 3.6/3.8 Flash (Promo) | $0.75 | $0.075 | $3.75 | **$4.50** | [出典](https://ai.google.dev/gemini-api/docs/pricing) |
| 43 | Kimi | Kimi K2.6 | $0.95 | $0.16 | $4.00 | **$4.95** | [出典](https://www.kimi.com/) |
| 44 | Kimi | Kimi K2.7 Code | $0.95 | $0.19 | $4.00 | **$4.95** | [出典](https://www.kimi.com/) |
| 45 | GLM / Z.AI | GLM-5-Turbo | $1.20 | $0.24 | $4.00 | **$5.20** | [出典](https://docs.z.ai/guides/overview/pricing) |
| 46 | OpenAI | GPT-5.4 mini | $0.75 | $0.075 | $4.50 | **$5.25** | [出典](https://developers.openai.com/api/docs/pricing) |
| 47 | DeepSeek | DeepSeek V4 Pro — Peak | $1.32 | $0.044 | $3.96 | **$5.28** | [出典](https://api-docs.deepseek.com/quick_start/pricing/) |
| 48 | Meta / OpenRouter | Muse Spark 1.1/1.2/1.3 | $1.25 | $0.15 | $4.25 | **$5.50** | [出典](https://openrouter.ai/meta/muse-spark-1.3) |
| 49 | Meta / OpenRouter | Muse Spark Open | $1.25 | $0.15 | $4.25 | **$5.50** | [出典](https://openrouter.ai/meta/muse-spark-open) |
| 50 | GLM / Z.AI | GLM-5.1 | $1.40 | $0.26 | $4.40 | **$5.80** | [出典](https://docs.z.ai/guides/overview/pricing) |
| 51 | GLM / Z.AI | GLM-5.2/5.3 | $1.40 | $0.26 | $4.40 | **$5.80** | [出典](https://docs.z.ai/guides/overview/pricing) |
| 52 | GLM / Z.AI | GLM-5.4 | $1.40 | $0.26 | $4.40 | **$5.80** | [出典](https://docs.z.ai/guides/overview/pricing) |
| 53 | OpenAI | GPT-6.1 Terra | $1.00 | $0.05 | $5.00 | **$6.00** | [出典](https://developers.openai.com/api/docs/models/gpt-6.1-terra) |
| 54 | Qwen | Qwen4-Max | $1.50 | — | $4.50 | **$6.00** | [出典](https://www.alibabacloud.com/help/en/model-studio/model-pricing) |
| 55 | xAI | Grok 4.5 | $2.00 | $0.30 | $6.00 | **$8.00** | [出典](https://docs.x.ai/developers/pricing) |
| 56 | xAI | Grok 4.6 | $2.00 | $0.50 | $6.00 | **$8.00** | [出典](https://docs.x.ai/developers/pricing) |
| 57 | xAI | Grok 4.7 | $2.00 | $0.50 | $6.00 | **$8.00** | [出典](https://docs.x.ai/developers/pricing) |
| 58 | Qwen | Qwen3.8 Max | $2.00 | — | $6.00 | **$8.00** | [出典](https://www.alibabacloud.com/help/en/model-studio/model-pricing) |
| 59 | Google | Gemini 4 Hydrogen | $1.50 | $0.075 | $7.50 | **$9.00** | [出典](https://ai.google.dev/gemini-api/docs/pricing#gemini-4-hydrogen) |
| 60 | Google | Gemini Helium | $1.50 | $0.075 | $7.50 | **$9.00** | [出典](https://ai.google.dev/gemini-api/docs/pricing#gemini-helium) |
| 61 | Google | Gemini 3.6/3.8 Flash (Regular Price) | $1.50 | $0.15 | $7.50 | **$9.00** | [出典](https://ai.google.dev/gemini-api/docs/pricing) |
| 62 | Mistral | Mistral Medium 3.5 | $1.50 | $0.15 | $7.50 | **$9.00** | [出典](https://docs.mistral.ai/models/) |
| 63 | Kimi | Kimi K2.7 Code Highspeed | $1.90 | $0.38 | $8.00 | **$9.90** | [出典](https://www.kimi.com/) |
| 64 | Qwen | Qwen3.7 Max | $2.50 | — | $7.50 | **$10.00** | [出典](https://www.alibabacloud.com/help/en/model-studio/model-pricing) |
| 65 | Anthropic | Claude Sonnet 5.5 | $2.00 | $0.10 | $10.00 | **$12.00** | [出典](https://platform.claude.com/docs/en/about-claude/pricing) |
| 66 | Anthropic | Claude Sonnet 5.6 | $2.00 | $0.10 | $10.00 | **$12.00** | [出典](https://platform.claude.com/docs/en/models/sonnet-5-6/overview) |
| 67 | OpenAI | GPT-6.1 Sol | $2.00 | $0.10 | $10.00 | **$12.00** | [出典](https://developers.openai.com/api/docs/pricing) |
| 68 | OpenAI | GPT-6.2 Sol | $2.00 | $0.10 | $10.00 | **$12.00** | [出典](https://developers.openai.com/api/docs/models/gpt-6.2-sol) |
| 69 | Anthropic | Claude Sonnet 5 | $2.00 | $0.20 | $10.00 | **$12.00** | [出典](https://platform.claude.com/docs/en/about-claude/pricing) |
| 70 | OpenAI | GPT-6 Sol | $2.00 | $0.20 | $10.00 | **$12.00** | [出典](https://developers.openai.com/api/docs/pricing) |
| 71 | Kimi | Kimi K3.1 Pro | $2.00 | $0.20 | $10.00 | **$12.00** | [出典](https://platform.kimi.ai/) |
| 72 | Google | Gemini 3.1 Pro Preview | $2.00 | $0.20 | $12.00 | **$14.00** | [出典](https://ai.google.dev/gemini-api/docs/pricing) |
| 73 | OpenAI | GPT-5.6 Terra | $2.00 | $0.20 | $12.00 | **$14.00** | [出典](https://developers.openai.com/api/docs/pricing) |
| 74 | OpenAI | GPT-5.4 | $2.50 | $0.25 | $15.00 | **$17.50** | [出典](https://developers.openai.com/api/docs/pricing) |
| 75 | Google | Gemini 4 Neon | $3.00 | $0.15 | $15.00 | **$18.00** | [出典](https://ai.google.dev/gemini-api/docs/pricing#gemini-4-neon) |
| 76 | Anthropic | Claude Sonnet 4.6 | $3.00 | $0.30 | $15.00 | **$18.00** | [出典](https://platform.claude.com/docs/en/about-claude/pricing) |
| 77 | Kimi | Kimi K3 | $3.00 | $0.30 | $15.00 | **$18.00** | [出典](https://www.kimi.com/) |
| 78 | Anthropic | Claude Opus 5.5 | $4.00 | $0.20 | $20.00 | **$24.00** | [出典](https://platform.claude.com/docs/en/about-claude/pricing) |
| 79 | Anthropic | Claude Opus 5.6 | $4.00 | $0.20 | $20.00 | **$24.00** | [出典](https://platform.claude.com/docs/en/models/opus-5-6/overview) |
| 80 | Google | Gemini 4 Carbon | $4.00 | $0.20 | $20.00 | **$24.00** | [出典](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-carbon-now-available/) |
| 81 | Kimi | Kimi K3.1 Pro Highspeed | $4.00 | $0.20 | $20.00 | **$24.00** | [出典](https://platform.kimi.ai/) |
| 82 | Meta | Muse Wonder | $4.00 | $0.20 | $20.00 | **$24.00** | [出典](https://dev.meta.ai/models/muse-wonder) |
| 83 | OpenAI | GPT-5.6 Sol (Promo) | $4.00 | $0.40 | $20.00 | **$24.00** | [出典](https://developers.openai.com/api/docs/pricing) |
| 84 | Anthropic | Claude Opus 4.7/4.8/5 | $5.00 | $0.50 | $25.00 | **$30.00** | [出典](https://platform.claude.com/docs/en/about-claude/pricing) |
| 85 | OpenAI | GPT-5.5 | $5.00 | $0.50 | $30.00 | **$35.00** | [出典](https://developers.openai.com/api/docs/pricing) |
| 86 | OpenAI | GPT-5.6 Sol (Regular Price) | $5.00 | $0.50 | $30.00 | **$35.00** | [出典](https://developers.openai.com/api/docs/pricing) |
| 87 | Anthropic | Claude Fable 5.2 | $8.00 | $0.20 | $40.00 | **$48.00** | [出典](https://platform.claude.com/docs/en/models/fable-5-2/whats-new-fable-5-2) |
| 88 | OpenAI | GPT-6.2 Astra | $8.00 | $0.40 | $40.00 | **$48.00** | [出典](https://developers.openai.com/api/docs/models/gpt-6.2-astra) |
| 89 | OpenAI | GPT-6.3 Astra | $8.00 | $0.40 | $40.00 | **$48.00** | [出典](https://developers.openai.com/api/docs/models/gpt-6.3-astra) |
| 90 | Anthropic | Claude Fable 5.1 | $10.00 | $0.25 | $50.00 | **$60.00** | [出典](https://platform.claude.com/docs/en/about-claude/pricing) |
| 91 | Anthropic | Claude Fable 5 | $10.00 | $1.00 | $50.00 | **$60.00** | [出典](https://platform.claude.com/docs/en/about-claude/pricing) |
| 92 | OpenAI | GPT-6 Astra | $10.00 | $1.00 | $50.00 | **$60.00** | [出典](https://developers.openai.com/api/docs/pricing) |
| 93 | OpenAI | GPT-5.4/5.5 Pro | $30.00 | — | $180.00 | **$210.00** | [出典](https://developers.openai.com/api/docs/pricing) |

> **DeepSeekの時間帯別料金：** ピークは月～金曜日（中国の法定祝日を除く）のUTC **01:00～04:00、06:00～10:00**、それ以外はオフピークです。V4.1 Flash 1214のオフピーク料金は入力 **$0.15／キャッシュ入力 $0.003／出力 $0.60**、ピーク料金は **$0.30／$0.006／$1.20**（いずれも100万トークン当たり）。V4 Proの料金は上表を参照してください。

---

[ページ先頭へ](#無料で使える-llm-apiクラウドモデル一覧) · [English](./readme.md) · [简体中文](./README.zh-CN.md) · [Português](./README.pt-BR.md)

CYBIRD-D のオリジナルコンテンツには [MITNC-1.0](./LICENSE) が適用されます。第三者のコンテンツには元の利用条件が適用されます。
