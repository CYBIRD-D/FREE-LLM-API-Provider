# Provedores de API de LLM grátis

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](./LICENSE)

[English](./readme.md) | [简体中文](./README.zh-CN.md) | [日本語](./README.ja.md) | [**Português (Brasil)**](./README.pt-BR.md)

> **Referência dos dados: 10 de dezembro de 2026.** Esta versão traduz e organiza as informações do README em inglês. Modelos, cotas e campanhas podem mudar; consulte sempre a documentação oficial e os limites exibidos na sua conta.

Este repositório reúne serviços que oferecem **inferência de modelos de linguagem por API sem custo, cotas gratuitas ou créditos de teste**. Há uma diferença importante entre **modelos realmente gratuitos**, **cotas renovadas todos os dias**, **créditos oferecidos uma única vez** e **planos sem mensalidade que cobram por token**.

**Esta edição não reproduz a seção completa de provedores da China continental; as exceções são AMD Radeon Cloud Token Factory e Index-Translate.** Para conhecer os demais serviços chineses, consulte a [versão em chinês](./README.zh-CN.md) ou a [versão em inglês](./readme.md).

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

**Outros projetos:** [Como escolher um LLM para tradução](https://github.com/CYBIRD-D/How-to-Choose-your-LLM-Model-for-translation/tree/main) · [Coleção de LLMs locais para tradução](https://github.com/CYBIRD-D/Local-LLMs-Collection-For-Translation) · [Linha do tempo de lançamentos](https://github.com/CYBIRD-D/AI-Model-LLM-Timeline) · [Comparação de preços oficiais de API](https://github.com/CYBIRD-D/LLM-API-Price-Tracker)

**Como começar:** cadastre-se na plataforma, gere sua chave de API, copie o endereço do endpoint e configure ambos no aplicativo compatível. Confira a validade dos créditos e se a cobrança começa automaticamente quando a cota terminar.

## Índice

- [AMD Radeon Cloud Token Factory (China)](#amd-radeon-cloud-token-factory-china)
- [Index-Translate (bilibili)](#index-translate-bilibili)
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
- [GitHub Models (encerrado)](#github-models-encerrado)
- [~~Mistral~~](#mistral)
- [SambaNova](#sambanova)
- [AionLabs](#aionlabs)
- [SKT](#skt)
- [IBM watsonx.ai](#ibm-watsonxai)
- [Scaleway](#scaleway)
- [Together AI (sem plano gratuito)](#together-ai-sem-plano-gratuito)
- [Comparação de preços de API](#comparação-de-preços-de-api)

---

## Plataformas internacionais

### AMD Radeon Cloud Token Factory (China)

> **Dados de referência: 10 de dezembro de 2026.** Serviço incluído por atender usuários na China continental e no exterior. As condições de cadastro e conectividade podem variar.

**Acesso gratuito:** API de modelos compartilhados com **cota diária renovável, medida em pontos (pts)**. Não é apenas um bônus de cadastro.

**Fontes oficiais:** [Token Factory](https://developer.amd.com.cn/radeon/tokenfactory) · [Modelos e tarifas](https://amd-aim.github.io/radeon-cloud-docs/models/overview/) · [Uso e cotas](https://amd-aim.github.io/radeon-cloud-docs/api/usage/) · [Limites de requisições](https://amd-aim.github.io/radeon-cloud-docs/api/rate-limits/) · [Termos de uso](https://amd-aim.github.io/radeon-cloud-docs/api/terms/)

**Endpoint compatível com OpenAI:** `https://developer.amd.com.cn/radeon/api/v1`. Também aceita o formato Anthropic Messages. Não é necessário criar ou hospedar uma instância de GPU.

- **Renovação:** todos os dias à **00h de Pequim (UTC+8)**. A quantidade de pontos recebida pode variar entre contas e mudar ao longo do tempo. O exemplo de **10 pts/dia** na documentação **não representa uma cota garantida** para todos.
- **O que são pts:** unidade própria de consumo da API, diferente de dinheiro e de créditos para computação em GPU. Cada modelo cobra taxas distintas por tokens de entrada e de saída. Consulte o cartão do modelo para ver a tarifa vigente.
- **Limites típicos, não garantidos:** **20 requisições/min por conta** no gateway, **30 requisições/min por chave de API** na camada de admissão e **até 8 requisições simultâneas por chave**. A capacidade compartilhada pode impor restrições adicionais.
- **IDs de modelo:** envie o identificador exato no campo `model`. Exemplo: `DeepSeek-V4.1-Flash` (o cartão pode mencionar a versão `-1017`). A lista de modelos publicados está disponível em `GET /v1/models`.

<details>
<summary>Ver modelos, tarifas em pts e estimativa de tokens por ponto</summary>

| ID do modelo | Entrada (pts/1M tokens) | Saída (pts/1M tokens) | Total de tokens por 1 pt (entrada:saída = 1:1) |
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

Tarifas do [catálogo oficial](https://amd-aim.github.io/radeon-cloud-docs/models/overview/), atualizado em 6 de dezembro de 2026. O DeepSeek-V4-Flash-Vision-Exp foi retirado. Consulte `GET /v1/models` para saber quais modelos estão disponíveis. A estimativa não inclui descontos de cache.

Tabela baseada na versão chinesa do README. A última coluna estima o **total de tokens de entrada e saída** com volumes iguais. Confira no catálogo oficial os modelos disponíveis e as tarifas atualizadas.

</details>

---


### Index-Translate (bilibili)

> **Atualizado em 13 de novembro de 2026**

**Links oficiais:** [Repositório no GitHub](https://github.com/bilibili/Index-Translate) · [Como usar a API gratuita](https://github.com/bilibili/Index-Translate#option-1-free-online-api-zero-gpu-setup) · [Script oficial em Python](https://github.com/bilibili/Index-Translate/blob/main/inference/llm/call_api.py) · [Demo online](https://index-translate.bilibili.com/)

**Endereço da API (compatível com OpenAI):** `https://index-translate.bilibili.com/v1`

- **Modelos:** `Index-Translate-35B-A3B` é o modelo padrão da API gratuita. O script oficial também traz exemplos de tradução de imagens com `Index-Translate-2B` e `Index-Translate-9B`; confirme a disponibilidade no endpoint.
- **Chave de API:** Os exemplos oficiais não exigem uma chave real. Se o aplicativo pedir uma, basta usar um valor fictício.
- **Limite de chamadas:** Normalmente cerca de **30 RPM** (30 requisições por minuto). É uma **referência prática, não um limite garantido oficialmente**.
- **O que oferece:** Tradução de textos em aproximadamente **150 idiomas**, tradução de imagens, glossários e instruções para preservar formatação e seguir regras de tradução. **É um modelo especializado em tradução, não em conversas gerais.**
- **Formatos de API:** Chat Completions (`/v1/chat/completions`) e Responses (`/v1/responses`), compatíveis com OpenAI. Para imagens, usa o formato `image_url`.
- **Integração com outros aplicativos:** Extensões de navegador podem enfrentar bloqueios de CORS ou WAF. O comando oficial `python inference/llm/call_api.py --serve` inicia uma ponte local em `http://127.0.0.1:8080/v1`, útil para aplicativos como o Immersive Translate. Para chamadas diretas, o guia de tradução de imagens recomenda o cabeçalho `User-Agent: Index-Translate-Client/1.0`.
- **Textos longos:** Há relatos de repetição de trechos, respostas interrompidas e cortes em traduções extensas pela API pública de 35B ([relato no GitHub](https://github.com/bilibili/Index-Translate/issues/20)). É melhor traduzir documentos longos em partes. Limites observados em testes isolados não são necessariamente os limites oficiais.

---

### AMD AI Developer Program

> Verificado em **2 de novembro de 2026**. São **créditos promocionais concedidos uma única vez**, não uma cota gratuita recorrente de API.

**Fontes oficiais:** [Programa para desenvolvedores](https://developer.amd.com/ai-developer-program/) · [Benefícios e requisitos](https://developer.amd.com/resources/)

- Desenvolvedores aprovados podem participar gratuitamente. Os benefícios são apresentados como uma **escolha entre duas opções**; não presuma que ambas possam ser acumuladas.
- **AMD Developer Cloud: US$ 100** para computação em GPUs da AMD. Pode servir para instalar e executar modelos próprios. Os créditos expiram **30 dias após a ativação** pelo link de resgate.
- **Fireworks AI: US$ 50** na plataforma de terceiros Fireworks AI. O código precisa ser resgatado **em até 90 dias após a emissão**; depois, normalmente o saldo pode ser utilizado até acabar, sujeito aos termos da Fireworks.
- **Atenção:** créditos de infraestrutura GPU não equivalem a acesso gratuito a uma API de LLM já hospedada. Também não são a cota diária em pontos do Radeon Cloud Token Factory, na China.

---

### Google Gemini / Gemma 4

> Verificado em **10 de dezembro de 2026**

**Fontes oficiais:** [Preços e cota gratuita por modelo](https://ai.google.dev/gemini-api/docs/pricing) · [Limites de uso](https://ai.google.dev/gemini-api/docs/rate-limits) · [Cota real da sua conta no AI Studio](https://aistudio.google.com/rate-limit)

**Endpoint:** `https://generativelanguage.googleapis.com`

- Entre os modelos com nível gratuito documentado na data de referência estão **Gemini 4 Hydrogen, Gemini 3.8 Flash, Gemini 3.5 Flash-Lite e Gemma 4**. Para outros, confira a coluna **Free Tier** na página oficial.
- [Gemini Helium](https://ai.google.dev/gemini-api/docs/pricing#gemini-helium) (`gemini-helium`) — Nível gratuito disponível. Consulte os limites do projeto no [Google AI Studio](https://aistudio.google.com/rate-limit).
- **Gemini 4 Argon e Gemini 3.1 Pro Preview não estão incluídos no nível gratuito**. Outros modelos Pro precisam ser avaliados separadamente.
- Não existe uma tabela única de RPM, TPM e RPD garantida a todos os usuários: os limites dependem do **projeto, do modelo e do nível da conta**.
- O limite é aplicado por **projeto**, não por chave de API. As cotas diárias são redefinidas à **meia-noite do horário do Pacífico**.
- Dados enviados pelo nível gratuito podem ser usados para melhorar produtos do Google.
- **Alternativa não oficial:** [AI Studio to API Adapter](https://github.com/iBUHub/AIStudioToAPI/blob/main/README_EN.md). Avalie os riscos de segurança e os termos de uso antes de utilizar.

<details>
<summary>Valores históricos de referência (não são cotas garantidas atualmente)</summary>

| Modelo | Requisições/min (RPM) | Tokens/min (TPM) | Requisições/dia (RPD) |
|---|---:|---:|---:|
| Gemini 2.5–3.8 Flash / 4 Hydrogen | 5 | 250K | 20 |
| Gemini 2.5 Flash-Lite | 10 | 250K | 20 |
| Gemini 3.1/3.5 Flash-Lite | 15 | 250K | 500 |
| Gemma 4 26B/31B | 30 | 16K | 14.400 |

Esses números foram registrados em versões anteriores do README e **não substituem a consulta à cota atual da sua conta**.

</details>

---

### NVIDIA NIM

> Verificado em **30 de outubro de 2026**

**Catálogo oficial:** https://build.nvidia.com/models

**Endpoint compatível com OpenAI:** `https://integrate.api.nvidia.com/v1`

- Os endpoints gratuitos de avaliação costumam permitir **até cerca de 40 RPM**, mas limites por modelo e congestionamento podem reduzir essa taxa.
- A hospedagem compartilhada destina-se a **testes e avaliação**, não a disponibilidade garantida em produção. Para uso dedicado, considere uma instalação própria do NVIDIA NIM.
- A lista abaixo é uma **amostra do catálogo**, não uma relação fixa ou completa. Confirme se o modelo ainda apresenta o selo **Free Endpoint** no site oficial.
- Consulte as condições de privacidade antes de enviar dados confidenciais.

O selo Free Endpoint por si só não garante acesso programático. Confira se a API Reference inclui um exemplo real de chamada; alguns modelos estão disponíveis apenas no Playground. Esta é uma lista de referência, não um teste de disponibilidade de cada modelo.

<details>
<summary>Mostrar lista de modelos</summary>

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

> Verificado em **30 de outubro de 2026**. **O Ollama Cloud cobra pelos tokens consumidos. Mensalidade de US$ 0 não significa inferência grátis.**

**Fontes oficiais:** [Planos e preços](https://ollama.com/pricing) · [Modelos em nuvem](https://ollama.com/search?c=cloud) · [Mudança de cobrança em 31/08/2026](https://ollama.com/blog/transparent-pricing)

- No plano **Pay as you go**, não há assinatura mensal, mas a inferência na nuvem consome créditos comprados. A lista antiga de modelos gratuitos e o suposto reset a cada 3 horas não representam as regras atuais para todos.


<details>
<summary>Preços de modelos do Ollama Cloud (US$/1 milhão de tokens)</summary>

O total corresponde ao custo de **1 milhão de tokens de entrada + 1 milhão de saída**.

| Modelo | Entrada | Saída | Total |
|---|---:|---:|---:|
| deepseek-v4.1-flash (fora do pico) | $0.15 | $0.60 | $0.75 |
| deepseek-v4.1-flash (normal) | $0.30 | $1.20 | $1.50 |
| deepseek-v4-pro (fora do pico) | $0.66 | $1.98 | $2.64 |
| deepseek-v4-pro (normal) | $1.32 | $3.96 | $5.28 |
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

Os preços fora de pico para modelos elegíveis são aplicados **fora das 12h–18h UTC nos dias úteis e durante todo o fim de semana**. Consulte o preço separado de entrada em cache no site oficial. **Esta é uma tabela de preços pagos, não uma lista de modelos gratuitos.**

</details>

---

### Groq

> Verificado em **30 de outubro de 2026**

**Limites oficiais:** https://console.groq.com/docs/rate-limits

**Endpoint compatível com OpenAI:** `https://api.groq.com/openai/v1`

A tabela pública do plano gratuito inclui **GPT-OSS 20B/120B e Qwen3.8 27B**. Os limites da sua organização podem ser diferentes.

<details>
<summary>Ver modelos e limites gratuitos</summary>

| Modelo | Requisições/min | Requisições/dia | Tokens/min | Tokens/dia |
| --- | ---: | ---: | ---: | ---: |
| openai/gpt-oss-120b | 30 | 1K | 8K | 200K |
| openai/gpt-oss-20b | 30 | 1K | 8K | 200K |
| qwen/qwen3.8-27b | 30 | 1K | 8K | 200K |

</details>

---

### ~~Cerebras~~

> Verificado em **10 de dezembro de 2026**

**Crédito de teste único, não uma cota renovável:** cadastre uma forma de pagamento válida para receber US$ 5 em créditos promocionais, que expiram 30 dias após a ativação. Quando o crédito acabar ou expirar, a API e o Playground são pausados, a menos que você compre créditos. Não há adesão automática a um plano pago.

API: `https://api.cerebras.ai` · [Preços](https://www.cerebras.ai/pricing) · [Limites de teste](https://inference-docs.cerebras.ai/support/rate-limits)

---

### OpenRouter

> Verificado em **10 de dezembro de 2026**

**Fontes oficiais:** [Modelos gratuitos](https://openrouter.ai/collections/free-models) · [Preços](https://openrouter.ai/pricing) · [Limites de API](https://openrouter.ai/docs/api-reference/limits)

**Endpoint compatível com OpenAI:** `https://openrouter.ai/api/v1`

- A lista de modelos gratuitos muda com frequência. O identificador `openrouter/free` encaminha a requisição para uma opção gratuita compatível.
- Os modelos cujo ID termina em **`:free`** normalmente têm limite de **20 requisições/min**.
- Contas com menos de **US$ 10 em créditos comprados** geralmente têm direito a **50 requisições gratuitas/dia**; com pelo menos **US$ 10 comprados**, o limite sobe para **1.000/dia**.
- **Tentativas com erro também podem consumir a cota.** Modelos com preço US$ 0, mas sem o sufixo `:free`, podem exigir condições de faturamento diferentes.

A lista oficial de modelos gratuitos esclarece que, para compensar as taxas de recarga, o limite maior começa a partir de US$ 9, embora a condição anunciada seja a compra de US$ 10 em créditos. Saldo negativo bloqueia até os modelos gratuitos, até que sejam adicionados créditos. [Lista oficial](https://openrouter.ai/collections/free-models)

| Tipo de modelo (ID) | Créditos comprados | Limite/min | Limite/dia |
| --- | ---: | ---: | ---: |
| *:free | < $10 em créditos | 20 | 50 |
| *:free | ≥ $10 em créditos | 20 | 1000 |

---

### Cloudflare Workers AI

> Verificado em **10 de dezembro de 2026**

**Fontes oficiais:** [Preços dos modelos](https://developers.cloudflare.com/workers-ai/platform/pricing/#llm-model-pricing) · [Limites](https://developers.cloudflare.com/workers-ai/platform/limits/) · [Catálogo](https://developers.cloudflare.com/workers-ai/models/) · [Modelos descontinuados em 20/11](https://developers.cloudflare.com/changelog/post/2026-11-05-planned-model-deprecations/) · [Faturamento do AI Gateway](https://developers.cloudflare.com/ai-gateway/features/unified-billing/)

- **Workers Free: 10.000 Neurons por dia**, renovados à 00h UTC. Ao esgotar a cota, as chamadas são interrompidas. O Workers Paid (a partir de US$ 5/mês) mantém a mesma cota e cobra US$ 0,011 por 1.000 Neurons excedentes.
- **Modelos com faturamento obrigatório:** GLM-5.3, DeepSeek V4.1 Flash 1017 e Inkling 2 Small exigem Workers Paid ou créditos pré-pagos do AI Gateway, mesmo com Neurons gratuitos disponíveis. O limite padrão de geração de texto é 300 RPM; para os modelos pagos, 20 RPM no faturamento comum ou 50 RPM via pré-pagamento. Não presuma que as chamadas pré-pagas usem primeiro a cota gratuita.
- Os endpoints descontinuados em 20/11/2026 foram excluídos, mesmo que ainda apareçam em tabelas de preços antigas. Confira a disponibilidade no catálogo oficial.

<details>
<summary>Ver preços e estimativas diárias de tokens</summary>

Valores em dólares por milhão de tokens; total = entrada + saída. As estimativas usam as tarifas oficiais de Neurons, com entrada:saída = 1:1,3 e sem descontos de cache. **Para modelos com faturamento obrigatório, a estimativa serve apenas para comparação, não é uma cota de contas gratuitas.** Variantes com preços e condições idênticos são agrupadas.

| Posição | Provedor | Modelo | Entrada | Saída | Total | Tokens/dia estimados para 10K Neurons (E:S = 1:1,3) | Observações |
|---:|---|---|---:|---:|---:|---:|---|
| 1 | IBM | `@cf/ibm-granite/granite-4.0-h-micro` | $0.017 | $0.112 | **$0.129** | **~1.560M** | — |
| 2 | Daily | `@cf/daily-co/phonellm-mini-alpha-2` | $0.060 | $0.240 | **$0.300** | **~680K** | Modelo para agentes telefônicos |
| 3 | Mistral | `@cf/mistral/mistral-7b-instruct-v0.1` | $0.110 | $0.190 | **$0.300** | **~708K** | — |
| 4 | Meta | `@cf/meta/llama-3.1-8b-instruct-awq`<br>`@cf/meta/llama-3-8b-instruct-awq` | $0.123 | $0.266 | **$0.389** | **~539K** | Preços idênticos; agrupados |
| 5 | Google | `@cf/google/gemma-4-26b-a4b-it` | $0.100 | $0.300 | **$0.400** | **~516K** | — |
| 6 | Meta | `@cf/meta/llama-3.1-8b-instruct-fp8-fast` | $0.045 | $0.384 | **$0.429** | **~465K** | — |
| 7 | Z.ai | `@cf/zai-org/glm-4.7-flash` | $0.060 | $0.400 | **$0.460** | **~435K** | — |
| 8 | OpenAI | `@cf/openai/gpt-oss-20b` | $0.200 | $0.300 | **$0.500** | **~429K** | — |
| 9 | Meta | `@cf/meta/llama-guard-3-8b` | $0.484 | $0.030 | **$0.514** | **~484K** | Classificador de segurança |
| 10 | Meta | `@cf/meta/llama-3.2-11b-vision-instruct` | $0.049 | $0.676 | **$0.725** | **~273K** | Aceita imagens |
| 11 | Google | `@cf/google/gemma-3-12b-it` | $0.345 | $0.556 | **$0.901** | **~237K** | — |
| 12 | AI Singapore | `@cf/aisingapore/gemma-sea-lion-v4-27b-it` | $0.351 | $0.555 | **$0.906** | **~236K** | — |
| 13 | Mistral | `@cf/mistralai/mistral-small-3.1-24b-instruct` | $0.351 | $0.555 | **$0.906** | **~236K** | — |
| 14 | OpenAI | `@cf/openai/gpt-oss-120b` | $0.350 | $0.750 | **$1.100** | **~191K** | — |
| 15 | Meta | `@cf/meta/llama-3.1-8b-instruct`<br>`@cf/meta/llama-3-8b-instruct` | $0.282 | $0.827 | **$1.109** | **~187K** | Preços idênticos; agrupados |
| 16 | Meta | `@cf/meta/llama-4-scout-17b-16e-instruct` | $0.270 | $0.850 | **$1.120** | **~184K** | — |
| 17 | Thinking Machines | `@cf/thinkingmachines/inkling-2-small` | $0.300 | $1.000 | **$1.300** | **~158K** | Entrada em cache $0.100; Exige faturamento pago |
| 18 | DeepSeek | `@cf/deepseek-ai/deepseek-v4.1-flash-1017` | $0.300 | $1.200 | **$1.500** | **~136K** | Entrada em cache $0.006; Exige faturamento pago |
| 19 | Qwen | `@cf/qwen/qwen2.5-coder-32b-instruct` | $0.660 | $1.000 | **$1.660** | **~129K** | — |
| 20 | Meta | `@cf/meta/llama-3.1-70b-instruct-fp8-fast`<br>`@cf/meta/llama-3.3-70b-instruct-fp8-fast` | $0.293 | $2.253 | **$2.546** | **~78.5K** | Preços idênticos; agrupados |
| 21 | Moonshot AI | `@cf/moonshotai/kimi-k2.5` | $0.600 | $3.000 | **$3.600** | **~56.2K** | Entrada em cache $0.100 |
| 22 | Qwen | `@cf/qwen/qwen3.8-27b` | $0.450 | $3.200 | **$3.650** | **~54.9K** | — |
| 23 | Z.ai | `@cf/zai-org/glm-5.3` | $1.400 | $4.400 | **$5.800** | **~35.5K** | Entrada em cache $0.260; Exige faturamento pago |
| 24 | Meta | `@cf/meta/llama-2-7b-chat-fp16` | $0.556 | $6.667 | **$7.223** | **~27.4K** | — |

</details>

**Modelos especializados em extração (cobrança apenas pela entrada):** desde 1º de dezembro de 2026, Clairic custa US$ 0,240 por milhão de tokens de entrada (21.818 Neurons, cerca de 458 mil tokens por 10 mil Neurons). Clairic Flash custa US$ 0,100 (9.091 Neurons, cerca de 1,10 milhão de tokens). Não são modelos de chat geral; a proporção 1:1,3 não se aplica.

---

### Cohere

> Verificado em **30 de outubro de 2026**

**Limites oficiais:** https://docs.cohere.com/docs/rate-limits

**Endpoint:** `https://api.cohere.ai/compatibility`

A chave de teste do Chat API possui limite de aproximadamente **20 requisições por minuto por modelo e 1.000 requisições por mês no total**. Entre os modelos documentados estão Command A+, Command A Reasoning, Command A Translate, Command A Vision, Command A, Command R+, Command R, Command R7B e North Mini Code. Verifique a disponibilidade na sua conta.

| Endpoint | Limite de teste (req/min) | Limite de teste mensal |
|---------------------|----------------------------------|----------------------------------|
| Chat API            | 20/min (por modelo)               | 1.000/mês                       |

---

### Z.ai

> Verificado em **30 de outubro de 2026**

**Preços oficiais:** https://docs.z.ai/guides/overview/pricing

**Endpoint:** `https://api.z.ai/api/paas/v4`

Modelos marcados como gratuitos na tabela da época:

- GLM-4.5-Flash
- GLM-4.7-Flash
- GLM-4.6V-Flash

**Não foi identificado um limite oficial único de RPM/TPM válido para todas as contas.** Consulte sua cota individual.

---

### GitHub Models (encerrado)

**Serviço encerrado em 30 de julho de 2026.** O Playground, o catálogo, a API de inferência e o uso de chaves próprias (BYOK) deixaram de funcionar. Isso **não é o mesmo que GitHub Copilot**, que é um produto separado.

**Referência histórica:** https://docs.github.com/en/github-models/use-github-models/prototyping-with-ai-models#rate-limits

---

### ~~Mistral~~

> Verificado em **10 de dezembro de 2026**

**Não há mais uma API de modelos gratuita convencional.** O modo Free inclui cotas de teste do Vibe e do Studio, mas não chamadas à API geral de modelos. Sem um plano que inclua API ou pagamento por consumo, as chamadas retornam HTTP 402 (código 2314). É necessário habilitar o pré-pagamento por consumo ou contratar um plano com uso de API. Os antigos limites gratuitos não refletem a política atual.

API: `https://api.mistral.ai` · [Uso e limites](https://docs.mistral.ai/admin/billing-usage/usage-limits) · [Códigos de erro](https://docs.mistral.ai/resources/error-glossary)

---

### SambaNova

> Verificado em **10 de dezembro de 2026**

**Limites oficiais do plano gratuito:** https://docs.sambanova.ai/docs/en/models/rate-limits#free-tier

A tabela gratuita oficial lista atualmente apenas os dois modelos abaixo.

| Modelo | Requisições/min | Requisições/dia | Tokens/dia |
| --- | ---: | ---: | ---: |
| gpt-oss-120b | 20 | 20 | 200k |
| gemma-4-31B-it | 20 | 20 | 200k |

---

### AionLabs

> Verificado em **10 de dezembro de 2026**

**Fontes oficiais:** [Limites](https://www.aionlabs.ai/docs/rate-limits/) · [Modelos](https://www.aionlabs.ai/docs/models/)

**Endpoint:** `https://api.aionlabs.ai/v1`

O plano gratuito tem uma cota **compartilhada de 15 RPM, 20.000 TPM e 20.000 tokens/dia**. Não são 20.000 tokens separados para cada modelo.

**Ativação de novas contas:** verifique um cartão pelo Stripe (sem cobrança; um cartão por conta gratuita) ou faça uma recarga. Até a ativação, a API retorna `403 permission_error`. Contas anteriores à exigência de verificação continuam funcionando sem cartão.

| Modelo | Requisições/min | Tokens/dia |
| --- | ---: | ---: |
| Aion-2.0 (DeepSeek V3.2 com ajuste fino) | 15 | 20k |
| Aion-2.5 (versão melhorada de Aion-2.0) | 15 | 20k |
| Aion-3.0 (GLM) | 15 | 20k |
| Aion-3.0 Mini (Deepseek) | 15 | 20k |
| Aion-3.5 (GLM) | 15 | 20k |
| Aion-3.5 Mini (GLM) | 15 | 20k |
| Aion-RP 1.0 (8B) (llama-3.1-8b ajuste fino, pesos abertos) | 15 | 20k |

---

### SKT

**API gratuita:** A.X 4.0 (7B/72B, baseada na Qwen2.5), voltada principalmente ao processamento e à tradução entre **coreano e inglês**.

**Projeto oficial:** https://github.com/SKT-AI/A.X-4.0/blob/main/apis/README.md


O endpoint público de teste é `https://guest-api.sktax.chat/v1`, com ID de modelo `ax4`. A chave pública para convidados está nas [instruções oficiais de autenticação](https://github.com/SKT-AI/A.X-4.0/blob/main/apis/README.md#authentication). A disponibilidade não foi testada por uma chamada real nesta revisão.

---

### IBM watsonx.ai

> Verificado em **8 de outubro de 2026**

**Preços oficiais:** https://www.ibm.com/products/watsonx-ai/pricing

O nível gratuito para modelos de base tinha como referência **2 requisições/segundo e 300 mil tokens/mês**. Confirme os limites atuais no painel da conta.

| Plano | Requisições/seg (RPS) | Tokens/mês |
| --- | ---: | ---: |
| watsonx.ai gratuito (modelos de base) | 2/sec | 300k |

---

### Scaleway

**Cota gratuita:** **1 milhão de tokens por conta, concedidos uma única vez**. O saldo não é renovado depois de usado.

**Informações oficiais:** https://www.scaleway.com/en/docs/generative-apis/faq/#how-does-the-free-tier-work


Novos clientes recebem o primeiro milhão de tokens gratuitamente; a cobrança começa no token 1.000.001. É uma cota inicial, não renovável. Consulte a [página oficial do serviço](https://www.scaleway.com/en/generative-apis/).

---

### Together AI (sem plano gratuito)

**Situação atual:** o antigo plano de inferência gratuita foi descontinuado. Endpoints gratuitos antigos para Llama 3.3 70B e DeepSeek R1 Distill Llama 70B não devem ser tratados como opções gratuitas atuais.

**Comunicado oficial:** https://support.together.ai/articles/1862638756-changes-to-free-tier-and-billing-july-2025

---

## Comparação de preços de API

> **Tabela atualizada em 26 de dezembro de 2026.** Dados sincronizados com o [LLM API Official Pricing Tracker](https://github.com/CYBIRD-D/LLM-API-Price-Tracker). Não é uma cotação em tempo real: consulte a fonte de cada linha antes de tomar decisões.

**Unidade:** dólares americanos por **1 milhão de tokens**. O campo **Combinado = preço de 1M tokens de entrada + preço de 1M tokens de saída** — e **não** o custo de apenas 1 milhão de tokens no total. Um traço (`—`) na entrada em cache significa **valor não informado ou indisponível**, não preço zero.

A classificação é pelo menor valor combinado; em caso de empate, favorece a menor tarifa confirmada de entrada em cache. Preços promocionais, regulares, de pico e fora de pico, além de variantes de velocidade com preços separados, aparecem em linhas próprias. Para modelos com preços por faixa de contexto, utiliza-se a faixa padrão mais barata. Os valores da Qwen referem-se ao Alibaba Cloud Model Studio na região internacional/Singapura. Informações de pesos abertos e parâmetros ficam no [rastreador principal](https://github.com/CYBIRD-D/LLM-API-Price-Tracker#price-leaderboard).

> A Kimi anunciou os preços do K3.2 Flash. O acesso à API por autoatendimento ainda não está disponível. O Hy4.1 Flash usa o preço de tabela sem desconto.

| Posição | Provedor | Modelo | Entrada | Entrada em cache | Saída | Total | Fonte do preço |
|---:|---|---|---:|---:|---:|---:|---|
| 1 | Qwen | Qwen3.7 Flash | $0.03 | — | $0.13 | **$0.16** | [Fonte](https://www.alibabacloud.com/help/en/model-studio/model-pricing) |
| 2 | Meta / OpenRouter | Muse Spark 1.2/1.3 Contributor | $0.10 | $0.002 | $0.20 | **$0.30** | [Fonte](https://openrouter.ai/meta/muse-spark-1.3-contributor) |
| 3 | Tencent / OpenRouter | Hy4 Flash | $0.07 | $0.003 | $0.281 | **$0.351** | [Fonte](https://cloud.tencent.com/tokenhub/hy4-flash-en) |
| 4 | Tencent / OpenRouter | Hy4.1 Flash | $0.07 | $0.003 | $0.281 | **$0.351** | [Fonte](https://openrouter.ai/tencent/hy4.1-flash) |
| 5 | Mistral | Mistral 5 Nano | $0.105 | $0.0125 | $0.30 | **$0.405** | [Fonte](https://docs.mistral.ai/inference/pricing?currency=usd) |
| 6 | Meta | Muse Ember 1.1 | $0.07 | $0.002 | $0.35 | **$0.42** | [Fonte](https://dev.meta.ai/docs/pricing-rate-limits) |
| 7 | Qwen | Qwen4-35B-A3B | $0.06 | $0.003 | $0.36 | **$0.42** | [Fonte](https://www.alibabacloud.com/help/en/model-studio/qwen4-35b-a3b) |
| 8 | Qwen | Qwen3.5 Flash | $0.10 | — | $0.40 | **$0.50** | [Fonte](https://www.alibabacloud.com/help/en/model-studio/model-pricing) |
| 9 | Meta | Muse Ember 1.0 | $0.10 | $0.004 | $0.50 | **$0.60** | [Fonte](https://dev.meta.ai/docs/pricing-rate-limits) |
| 10 | Anthropic | Claude Haiku 5.5 | $0.10 | $0.01 | $0.50 | **$0.60** | [Fonte](https://platform.claude.com/docs/en/models/haiku-5-5/overview) |
| 11 | OpenAI | GPT-6 Luna | $0.10 | $0.01 | $0.50 | **$0.60** | [Fonte](https://developers.openai.com/api/docs/pricing) |
| 12 | Qwen | Qwen3.8 Flash | $0.15 | — | $0.47 | **$0.62** | [Fonte](https://www.alibabacloud.com/help/en/model-studio/model-pricing) |
| 13 | GLM / Z.AI | GLM-5.3-Flash | $0.15 | $0.03 | $0.50 | **$0.65** | [Fonte](https://docs.z.ai/guides/overview/pricing) |
| 14 | DeepSeek | DeepSeek V4.1 Flash 1214 — Off-peak | $0.15 | $0.003 | $0.60 | **$0.75** | [Fonte](https://api-docs.deepseek.com/quick_start/pricing/) |
| 15 | MiniMax | MiniMax M3.1 Flash | $0.15 | $0.015 | $0.60 | **$0.75** | [Fonte](https://www.minimax.io/blog/minimax-m31f) |
| 16 | Mistral | Mistral Small 4 | $0.15 | $0.015 | $0.60 | **$0.75** | [Fonte](https://docs.mistral.ai/models/mistral-small-4-0-26-03) |
| 17 | Mistral | Mistral 5 Flash | $0.21 | $0.025 | $0.60 | **$0.81** | [Fonte](https://docs.mistral.ai/inference/pricing?currency=usd) |
| 18 | OpenAI | GPT-5.6 Luna | $0.20 | $0.02 | $1.20 | **$1.40** | [Fonte](https://developers.openai.com/api/docs/pricing) |
| 19 | Meta / OpenRouter | Muse Glimmer 30B | $0.30 | $0.04 | $1.10 | **$1.40** | [Fonte](https://openrouter.ai/meta/muse-glimmer-30b) |
| 20 | OpenAI | GPT-5.4 nano | $0.20 | $0.02 | $1.25 | **$1.45** | [Fonte](https://developers.openai.com/api/docs/pricing) |
| 21 | DeepSeek | DeepSeek V4.1 Flash 1214 — Peak | $0.30 | $0.006 | $1.20 | **$1.50** | [Fonte](https://api-docs.deepseek.com/quick_start/pricing/) |
| 22 | Kimi | Kimi K3.2 Flash | $0.30 | $0.006 | $1.20 | **$1.50** | [Fonte](https://www.kimi.com/en/blog/kimi-k3-2-flash) |
| 23 | Meta / OpenRouter | Muse Glimmer 1.5 | $0.30 | $0.04 | $1.20 | **$1.50** | [Fonte](https://openrouter.ai/meta/muse-glimmer-1.5) |
| 24 | MiniMax | MiniMax M2.7 | $0.30 | $0.06 | $1.20 | **$1.50** | [Fonte](https://platform.minimax.io/docs/guides/pricing-paygo) |
| 25 | MiniMax | MiniMax M3 | $0.30 | $0.06 | $1.20 | **$1.50** | [Fonte](https://platform.minimax.io/docs/guides/pricing-paygo) |
| 26 | Qwen | Qwen3.7 Plus (Promo) | $0.32 | — | $1.28 | **$1.60** | [Fonte](https://www.alibabacloud.com/help/en/model-studio/model-pricing) |
| 27 | Google | Gemini 3.1 Flash-Lite | $0.25 | $0.025 | $1.50 | **$1.75** | [Fonte](https://ai.google.dev/gemini-api/docs/pricing) |
| 28 | Qwen | Qwen3.6 Flash | $0.25 | — | $1.50 | **$1.75** | [Fonte](https://www.alibabacloud.com/help/en/model-studio/model-pricing) |
| 29 | Qwen | Qwen3.7 Plus (Regular Price) | $0.40 | — | $1.60 | **$2.00** | [Fonte](https://www.alibabacloud.com/help/en/model-studio/model-pricing) |
| 30 | MiniMax | MiniMax M3 — Priority | $0.45 | $0.09 | $1.80 | **$2.25** | [Fonte](https://platform.minimax.io/docs/guides/pricing-paygo) |
| 31 | DeepSeek | DeepSeek V4 Pro — Off-peak | $0.66 | $0.022 | $1.98 | **$2.64** | [Fonte](https://api-docs.deepseek.com/quick_start/pricing/) |
| 32 | Google | Gemini 3.5 Flash-Lite | $0.30 | $0.03 | $2.50 | **$2.80** | [Fonte](https://ai.google.dev/gemini-api/docs/pricing) |
| 33 | Mistral | Mistral Large 4 | $0.70 | $0.07 | $2.10 | **$2.80** | [Fonte](https://docs.mistral.ai/models/mistral-large-4-0) |
| 34 | Qwen | Qwen3.5 Plus | $0.40 | — | $2.40 | **$2.80** | [Fonte](https://www.alibabacloud.com/help/en/model-studio/model-pricing) |
| 35 | MiniMax | MiniMax M2.7 Highspeed | $0.60 | $0.06 | $2.40 | **$3.00** | [Fonte](https://platform.minimax.io/docs/guides/pricing-paygo) |
| 36 | xAI | Grok Build 0.1 | $1.00 | $0.20 | $2.00 | **$3.00** | [Fonte](https://docs.x.ai/developers/pricing) |
| 37 | Tencent / OpenRouter | Hy4 | $0.834 | $0.042 | $2.501 | **$3.335** | [Fonte](https://openrouter.ai/tencent/hy4) |
| 38 | Qwen | Qwen3.6 Plus | $0.50 | — | $3.00 | **$3.50** | [Fonte](https://www.alibabacloud.com/help/en/model-studio/model-pricing) |
| 39 | xAI | Grok 4.20/4.3 | $1.25 | $0.20 | $2.50 | **$3.75** | [Fonte](https://docs.x.ai/developers/pricing) |
| 40 | MiniMax | MiniMax M4 | $0.80 | $0.05 | $3.10 | **$3.90** | [Fonte](https://platform.minimax.io/docs/guides/pricing-paygo) |
| 41 | GLM / Z.AI | GLM-5 | $1.00 | $0.20 | $3.20 | **$4.20** | [Fonte](https://docs.z.ai/guides/overview/pricing) |
| 42 | Google | Gemini 3.6/3.8 Flash (Promo) | $0.75 | $0.075 | $3.75 | **$4.50** | [Fonte](https://ai.google.dev/gemini-api/docs/pricing) |
| 43 | Kimi | Kimi K2.6 | $0.95 | $0.16 | $4.00 | **$4.95** | [Fonte](https://www.kimi.com/) |
| 44 | Kimi | Kimi K2.7 Code | $0.95 | $0.19 | $4.00 | **$4.95** | [Fonte](https://www.kimi.com/) |
| 45 | GLM / Z.AI | GLM-5-Turbo | $1.20 | $0.24 | $4.00 | **$5.20** | [Fonte](https://docs.z.ai/guides/overview/pricing) |
| 46 | OpenAI | GPT-5.4 mini | $0.75 | $0.075 | $4.50 | **$5.25** | [Fonte](https://developers.openai.com/api/docs/pricing) |
| 47 | DeepSeek | DeepSeek V4 Pro — Peak | $1.32 | $0.044 | $3.96 | **$5.28** | [Fonte](https://api-docs.deepseek.com/quick_start/pricing/) |
| 48 | Meta / OpenRouter | Muse Spark 1.1/1.2/1.3 | $1.25 | $0.15 | $4.25 | **$5.50** | [Fonte](https://openrouter.ai/meta/muse-spark-1.3) |
| 49 | Meta / OpenRouter | Muse Spark Open | $1.25 | $0.15 | $4.25 | **$5.50** | [Fonte](https://openrouter.ai/meta/muse-spark-open) |
| 50 | GLM / Z.AI | GLM-5.1 | $1.40 | $0.26 | $4.40 | **$5.80** | [Fonte](https://docs.z.ai/guides/overview/pricing) |
| 51 | GLM / Z.AI | GLM-5.2/5.3 | $1.40 | $0.26 | $4.40 | **$5.80** | [Fonte](https://docs.z.ai/guides/overview/pricing) |
| 52 | GLM / Z.AI | GLM-5.4 | $1.40 | $0.26 | $4.40 | **$5.80** | [Fonte](https://docs.z.ai/guides/overview/pricing) |
| 53 | OpenAI | GPT-6.1 Terra | $1.00 | $0.05 | $5.00 | **$6.00** | [Fonte](https://developers.openai.com/api/docs/models/gpt-6.1-terra) |
| 54 | Qwen | Qwen4-Max | $1.50 | — | $4.50 | **$6.00** | [Fonte](https://www.alibabacloud.com/help/en/model-studio/model-pricing) |
| 55 | xAI | Grok 4.5 | $2.00 | $0.30 | $6.00 | **$8.00** | [Fonte](https://docs.x.ai/developers/pricing) |
| 56 | xAI | Grok 4.6 | $2.00 | $0.50 | $6.00 | **$8.00** | [Fonte](https://docs.x.ai/developers/pricing) |
| 57 | xAI | Grok 4.7 | $2.00 | $0.50 | $6.00 | **$8.00** | [Fonte](https://docs.x.ai/developers/pricing) |
| 58 | Qwen | Qwen3.8 Max | $2.00 | — | $6.00 | **$8.00** | [Fonte](https://www.alibabacloud.com/help/en/model-studio/model-pricing) |
| 59 | Google | Gemini 4 Hydrogen | $1.50 | $0.075 | $7.50 | **$9.00** | [Fonte](https://ai.google.dev/gemini-api/docs/pricing#gemini-4-hydrogen) |
| 60 | Google | Gemini Helium | $1.50 | $0.075 | $7.50 | **$9.00** | [Fonte](https://ai.google.dev/gemini-api/docs/pricing#gemini-helium) |
| 61 | Google | Gemini 3.6/3.8 Flash (Regular Price) | $1.50 | $0.15 | $7.50 | **$9.00** | [Fonte](https://ai.google.dev/gemini-api/docs/pricing) |
| 62 | Mistral | Mistral Medium 3.5 | $1.50 | $0.15 | $7.50 | **$9.00** | [Fonte](https://docs.mistral.ai/models/) |
| 63 | Kimi | Kimi K2.7 Code Highspeed | $1.90 | $0.38 | $8.00 | **$9.90** | [Fonte](https://www.kimi.com/) |
| 64 | Qwen | Qwen3.7 Max | $2.50 | — | $7.50 | **$10.00** | [Fonte](https://www.alibabacloud.com/help/en/model-studio/model-pricing) |
| 65 | Anthropic | Claude Sonnet 5.5 | $2.00 | $0.10 | $10.00 | **$12.00** | [Fonte](https://platform.claude.com/docs/en/about-claude/pricing) |
| 66 | Anthropic | Claude Sonnet 5.6 | $2.00 | $0.10 | $10.00 | **$12.00** | [Fonte](https://platform.claude.com/docs/en/models/sonnet-5-6/overview) |
| 67 | OpenAI | GPT-6.1 Sol | $2.00 | $0.10 | $10.00 | **$12.00** | [Fonte](https://developers.openai.com/api/docs/pricing) |
| 68 | OpenAI | GPT-6.2 Sol | $2.00 | $0.10 | $10.00 | **$12.00** | [Fonte](https://developers.openai.com/api/docs/models/gpt-6.2-sol) |
| 69 | Anthropic | Claude Sonnet 5 | $2.00 | $0.20 | $10.00 | **$12.00** | [Fonte](https://platform.claude.com/docs/en/about-claude/pricing) |
| 70 | OpenAI | GPT-6 Sol | $2.00 | $0.20 | $10.00 | **$12.00** | [Fonte](https://developers.openai.com/api/docs/pricing) |
| 71 | Kimi | Kimi K3.1 Pro | $2.00 | $0.20 | $10.00 | **$12.00** | [Fonte](https://platform.kimi.ai/) |
| 72 | Google | Gemini 3.1 Pro Preview | $2.00 | $0.20 | $12.00 | **$14.00** | [Fonte](https://ai.google.dev/gemini-api/docs/pricing) |
| 73 | OpenAI | GPT-5.6 Terra | $2.00 | $0.20 | $12.00 | **$14.00** | [Fonte](https://developers.openai.com/api/docs/pricing) |
| 74 | OpenAI | GPT-5.4 | $2.50 | $0.25 | $15.00 | **$17.50** | [Fonte](https://developers.openai.com/api/docs/pricing) |
| 75 | Google | Gemini 4 Neon | $3.00 | $0.15 | $15.00 | **$18.00** | [Fonte](https://ai.google.dev/gemini-api/docs/pricing#gemini-4-neon) |
| 76 | Anthropic | Claude Sonnet 4.6 | $3.00 | $0.30 | $15.00 | **$18.00** | [Fonte](https://platform.claude.com/docs/en/about-claude/pricing) |
| 77 | Kimi | Kimi K3 | $3.00 | $0.30 | $15.00 | **$18.00** | [Fonte](https://www.kimi.com/) |
| 78 | Anthropic | Claude Opus 5.5 | $4.00 | $0.20 | $20.00 | **$24.00** | [Fonte](https://platform.claude.com/docs/en/about-claude/pricing) |
| 79 | Anthropic | Claude Opus 5.6 | $4.00 | $0.20 | $20.00 | **$24.00** | [Fonte](https://platform.claude.com/docs/en/models/opus-5-6/overview) |
| 80 | Google | Gemini 4 Carbon | $4.00 | $0.20 | $20.00 | **$24.00** | [Fonte](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-carbon-now-available/) |
| 81 | Kimi | Kimi K3.1 Pro Highspeed | $4.00 | $0.20 | $20.00 | **$24.00** | [Fonte](https://platform.kimi.ai/) |
| 82 | Meta | Muse Wonder | $4.00 | $0.20 | $20.00 | **$24.00** | [Fonte](https://dev.meta.ai/models/muse-wonder) |
| 83 | OpenAI | GPT-5.6 Sol (Promo) | $4.00 | $0.40 | $20.00 | **$24.00** | [Fonte](https://developers.openai.com/api/docs/pricing) |
| 84 | Anthropic | Claude Opus 4.7/4.8/5 | $5.00 | $0.50 | $25.00 | **$30.00** | [Fonte](https://platform.claude.com/docs/en/about-claude/pricing) |
| 85 | OpenAI | GPT-5.5 | $5.00 | $0.50 | $30.00 | **$35.00** | [Fonte](https://developers.openai.com/api/docs/pricing) |
| 86 | OpenAI | GPT-5.6 Sol (Regular Price) | $5.00 | $0.50 | $30.00 | **$35.00** | [Fonte](https://developers.openai.com/api/docs/pricing) |
| 87 | Anthropic | Claude Fable 5.2 | $8.00 | $0.20 | $40.00 | **$48.00** | [Fonte](https://platform.claude.com/docs/en/models/fable-5-2/whats-new-fable-5-2) |
| 88 | OpenAI | GPT-6.2 Astra | $8.00 | $0.40 | $40.00 | **$48.00** | [Fonte](https://developers.openai.com/api/docs/models/gpt-6.2-astra) |
| 89 | OpenAI | GPT-6.3 Astra | $8.00 | $0.40 | $40.00 | **$48.00** | [Fonte](https://developers.openai.com/api/docs/models/gpt-6.3-astra) |
| 90 | Anthropic | Claude Fable 5.1 | $10.00 | $0.25 | $50.00 | **$60.00** | [Fonte](https://platform.claude.com/docs/en/about-claude/pricing) |
| 91 | Anthropic | Claude Fable 5 | $10.00 | $1.00 | $50.00 | **$60.00** | [Fonte](https://platform.claude.com/docs/en/about-claude/pricing) |
| 92 | OpenAI | GPT-6 Astra | $10.00 | $1.00 | $50.00 | **$60.00** | [Fonte](https://developers.openai.com/api/docs/pricing) |
| 93 | OpenAI | GPT-5.4/5.5 Pro | $30.00 | — | $180.00 | **$210.00** | [Fonte](https://developers.openai.com/api/docs/pricing) |

> **Preços DeepSeek por horário:** pico entre **01h–04h UTC** e **06h–10h UTC**, de segunda a sexta, exceto feriados nacionais chineses; nos demais horários, vale o preço fora de pico. Para DeepSeek V4.1 Flash 1214, o preço fora do pico é **$0.15 entrada / $0.003 cache / $0.60 saída**, e no pico é **$0.30 / $0.006 / $1.20** por 1M tokens. Os preços do V4 Pro constam na tabela.

---

[Voltar ao início](#provedores-de-api-de-llm-grátis) · [English](./readme.md) · [简体中文](./README.zh-CN.md) · [日本語](./README.ja.md)

O conteúdo original de CYBIRD-D está sob a licença [MITNC-1.0](./LICENSE). Materiais de terceiros mantêm seus termos originais.
