# ai-model-prices

[![npm](https://img.shields.io/npm/v/ai-model-prices)](https://www.npmjs.com/package/ai-model-prices)
[![npm downloads](https://img.shields.io/npm/dm/ai-model-prices)](https://www.npmjs.com/package/ai-model-prices)

Pricing data for AI models, typed and kept up to date daily from [models.dev](https://models.dev).

<!-- STATS:START -->
**314 providers · 9656 models · Updated 2026-11-30**
<!-- STATS:END -->

## Installation

```bash
npm install ai-model-prices
```

## Usage

### Main package

```ts
import { getPrice, findModel, findProvider, getModels } from 'ai-model-prices';

// By provider ID + model ID
getPrice('openai/gpt-4.1-mini', { noCacheInput: 1000, noCacheOutput: 500 });

// Two call signatures
getPrice('openai', 'gpt-4.1-mini', { noCacheInput: 1000, noCacheOutput: 500 });
getPrice('amazon-bedrock', 'claude-3-5-sonnet-20241022-v2:0', { noCacheInput: 500, noCacheOutput: 200 });

// Get a model
const model = getModel('openai', 'gpt-4.1-mini');

// Get a provider
const provider = getProvider('amazon-bedrock');
```

### Provider adapters

Each provider has a lightweight adapter. Types are scoped to that provider's models only:

```ts
import { getPrice, getModel, getProvider, getModels } from 'ai-model-prices/openai';
import { getPrice as bedrockPrice } from 'ai-model-prices/amazon-bedrock';

// provider is pre-bound
const price = getPrice('gpt-4.1-mini', { noCacheInput: 1000, noCacheOutput: 500 });
const model = getModel('gpt-4.1-mini'); // typed to OpenAI models only
```

### Async (lazy-loaded)

If bundle size matters, provider data is loaded on demand:

```ts
import { getPrice, getModels, filterModels } from 'ai-model-prices/async';

const models = await filterModels({ maxInputCost: 1, tool_call: true });
```

## API

### `getPrice(model, tokens)`

Returns a `PriceBreakdown`, or `null` if the model has no pricing data.

```ts
// Three call signatures:
getPrice(model: Model, tokens: TokenUsage): PriceBreakdown | null
getPrice('providerId/modelId', tokens: TokenUsage): PriceBreakdown | null
getPrice('providerId', 'modelId', tokens: TokenUsage): PriceBreakdown | null
```

```ts
interface TokenUsage {
  noCacheInput?: number;   // regular input tokens
  noCacheOutput?: number;  // output tokens
  cacheInput?: number;     // cache read tokens
  cacheWrite?: number;     // cache write tokens
  reasoning?: number;      // reasoning tokens (o1, etc.)
  inputAudio?: number;
  outputAudio?: number;
}

interface PriceBreakdown {
  noCacheInput: number;
  noCacheOutput: number;
  cacheInput: number;
  cacheWrite: number;
  reasoning: number;
  audio: number;
  total: number;           // USD
}
```

### `getModel(providerId, modelId)`

Both arguments are typed to known IDs.

### `getProvider(id)`

Look up a provider by ID.

### `getModels()` / `getProviders()` / `getModelsByProvider(providerId)`

Return everything from the bundled data.

### `filterModels(filter)`

```ts
filterModels({
  provider: 'openai',           // one or more provider IDs
  tool_call: true,
  reasoning: false,
  maxInputCost: 5,              // USD per 1M tokens
  maxOutputCost: 20,
  minContextWindow: 128_000,
  inputModalities: ['image'],
})
```

## Supported Providers

<!-- PROVIDERS:START -->
| Provider | ID |
|---|---|
| xAI | `xai` |
| AKI.IO | `aki-io` |
| CoralBricks | `coralbricks` |
| IO.NET | `io-net` |
| SaladCloud AI Gateway | `salad-cloud` |
| JZSTOKEN | `jzstoken` |
| Xiaomi Token Plan (China) | `xiaomi-token-plan-cn` |
| Melious | `melious` |
| Friendli | `friendli` |
| OpenCode Go | `opencode-go` |
| Runcrate | `runcrate` |
| Mallard AI | `mallard` |
| Alibaba (China) | `alibaba-cn` |
| Inferris | `inferris` |
| Perplexity Agent | `perplexity-agent` |
| Vertex | `google-vertex` |
| Inco | `inco` |
| Impossibl | `impossibl` |
| Ezkielyna | `ezkielyna` |
| Pareto Inference | `pareto` |
| HUMAIN | `humain` |
| Doubleword | `doubleword` |
| CoreWeave | `wandb` |
| Boundless | `boundless` |
| SparrowCodes | `sparrowcodes` |
| Outer Labs | `outerlabs` |
| Zhipu AI Coding Plan | `zhipuai-coding-plan` |
| Databricks | `databricks` |
| Isoquant | `isoquant` |
| Nebius Token Factory | `nebius` |
| Fortytwo | `fortytwo` |
| FrogBot | `frogbot` |
| Mixlayer | `mixlayer` |
| EmpirioLabs AI | `empiriolabs` |
| RuAPI | `ruapi` |
| Vertex (Anthropic) | `google-vertex-anthropic` |
| Zenifra | `zenifra` |
| ai& | `aiand` |
| Reflection | `reflection` |
| klokintegration.se | `klokintegration` |
| Cortecs | `cortecs` |
| Cerebras | `cerebras` |
| Huawei Cloud MAAS | `huawei-maas` |
| Xpersona | `xpersona` |
| cheapaimodel | `cheapaimodel` |
| submodel | `submodel` |
| TokenGo | `tokengo` |
| Vancine | `vancine` |
| Morph | `morph` |
| xxapi | `xxapi` |
| SCNet Token Plan | `scnet-token-plan` |
| cheapllm.shop | `cheapllm` |
| NeoSmith | `neosmith` |
| Abacus | `abacus` |
| Pareto by Unbiased | `unbiased` |
| Together AI | `togetherai` |
| Baseten | `baseten` |
| Crusoe | `crusoe` |
| Watt Cloud | `watt` |
| Wally | `wally` |
| Ollama Cloud | `ollama-cloud` |
| engy | `engy` |
| Arcee | `arcee` |
| abliteration.ai | `abliteration-ai` |
| Eden AI | `edenai` |
| Novita AI | `novita-ai` |
| SAGG | `sagg` |
| Entrim | `entrim` |
| Amazon Bedrock | `amazon-bedrock` |
| Unrestricted | `unrestricted` |
| Clarifai | `clarifai` |
| LLM Gateway | `llmgateway-providers` |
| Pioneer | `pioneer` |
| Claudinio | `claudinio` |
| Upstage | `upstage` |
| Logits | `logits` |
| QVAC | `qvac` |
| Hopper | `hopper` |
| DevPass (LLM Gateway) | `llmgateway` |
| MiniMax (minimax.io) | `minimax` |
| ProxyStacks Relay | `proxystacks` |
| Vivgrid | `vivgrid` |
| Alibaba Coding Plan (China) | `alibaba-coding-plan-cn` |
| LongCat | `longcat` |
| Hostinger Router | `hostinger-router` |
| Privatemode AI | `privatemode-ai` |
| 302.AI | `302ai` |
| LLM Tech | `llmtech` |
| OpenRouter | `openrouter` |
| Chutes | `chutes` |
| Qiniu | `qiniu-ai` |
| routing.run | `routing-run` |
| Ambient | `ambient` |
| Kimi For Coding (kimi.ai) | `kimi-code-plan-global` |
| Verda | `verda` |
| InferX | `inferx` |
| LowRouter | `lowrouter` |
| Tinfoil | `tinfoil` |
| Phala | `phala` |
| SCX.ai | `scx-ai` |
| AI/ML API | `aimlapi` |
| Aixy | `aixy` |
| Cohere | `cohere` |
| Jad AI | `jad-ai` |
| Hugging Face | `huggingface` |
| ZenMux | `zenmux` |
| Kimi For Coding (kimi.com) | `kimi-code-plan-cn` |
| GitLab Duo | `gitlab` |
| Infomaniak | `infomaniak` |
| GraphN | `graphn` |
| FreeModel | `freemodel` |
| Scaleway | `scaleway` |
| Hubris | `hubris` |
| nokeep | `nokeep` |
| Phase Router | `phase` |
| Agnes AI | `agnes` |
| Concentrate | `concentrate` |
| CommandCode | `commandcode` |
| 50X | `fiftyx` |
| Bee by HEOSSI | `bee` |
| GMI Cloud | `gmicloud` |
| Poe | `poe` |
| Xiaomi | `xiaomi` |
| AI-ROUTER | `ai-router` |
| CedarLLM | `cedarllm` |
| NEAR AI Cloud | `nearai` |
| Standard Compute | `standardcompute` |
| UplinkSwitch | `uplinkswitch` |
| HPC-AI | `hpc-ai` |
| QiHang | `qihang-ai` |
| Groq | `groq` |
| meraGPT | `meragpt` |
| MiniMax (minimax.cn) | `minimax-cn` |
| Synthorai | `synthorai` |
| OVHcloud AI Endpoints | `ovhcloud` |
| SenseNova (China) | `sensenova` |
| NaN | `nan` |
| Neon | `neon` |
| Keln | `keln` |
| PrimaLabs | `primalabs` |
| STACKIT | `stackit` |
| Alibaba Token Plan (China) | `alibaba-token-plan-cn` |
| Sakana AI | `sakana` |
| Auriko | `auriko` |
| Augure | `augure` |
| Umans AI | `umans-ai` |
| Lyceum | `lyceum` |
| Nodecode | `nodecode` |
| Tencent Coding Plan (China) | `tencent-coding-plan` |
| RunInfra | `runinfra` |
| SAP AI Core | `sap-ai-core` |
| Moneo | `moneo` |
| Refuseless | `refuseless` |
| Tencent TokenHub | `tencent-tokenhub` |
| AIGROW | `aigrow` |
| AMD | `amd` |
| LMStudio | `lmstudio` |
| OpenReason | `openreason` |
| JoinGonka | `joingonka` |
| Klavo AI | `klavo` |
| Obscurify.ai | `obscurify` |
| Charm Hyper | `hyper` |
| Adzuki AI | `adzuki` |
| Requesty | `requesty` |
| Zhipu AI | `zhipuai` |
| UncensuredAI | `uncensuredai` |
| Opper | `opper` |
| Venice AI | `venice` |
| AI Power Grid | `aipg` |
| Oathbreaker AI | `oathbreaker` |
| Xiaomi Token Plan (Europe) | `xiaomi-token-plan-ams` |
| Anthropic | `anthropic` |
| Alibaba Token Plan | `alibaba-token-plan` |
| Ofox | `ofox` |
| Helicone | `helicone` |
| Snowflake Cortex | `snowflake-cortex` |
| InferAll | `inferall` |
| Atomic Chat | `atomic-chat` |
| Subconscious | `subconscious` |
| Jiekou.AI | `jiekou` |
| Infersia | `infersia` |
| DotHoosh | `dothoosh` |
| Bumo Router | `bumo` |
| IteraCompute | `iteracompute` |
| Frequency | `frequency` |
| Moark | `moark` |
| TokenLab | `tokenlab` |
| Meganova | `meganova` |
| Pendra | `pendra` |
| Powerspring | `powerspring` |
| Adaption | `adaption` |
| ZeroGPU | `zerogpu` |
| Tencent Token Plan | `tencent-token-plan` |
| Inception | `inception` |
| DigitalOcean | `digitalocean` |
| Merge Gateway | `merge-gateway` |
| Modal | `modal` |
| Autarcho | `autarcho` |
| Teapot Router | `teapot-router` |
| Tokenify | `tokenify` |
| Inference | `inference` |
| Munito AI | `munito` |
| Meta | `meta` |
| Wafer | `wafer.ai` |
| Tenstorrent | `tenstorrent` |
| Kitani | `kitani` |
| Volcengine Ark | `volcengine` |
| Kenari | `kenari` |
| GreenPT | `greenpt` |
| D.Run (China) | `drun` |
| CheapestToken | `cheapest-token` |
| Moonshot AI (China) | `moonshotai-cn` |
| Kunavo | `kunavo` |
| Regolo AI | `regolo-ai` |
| Modelis | `modelis` |
| Alibaba Coding Plan | `alibaba-coding-plan` |
| watsonx.ai | `watsonx` |
| Cloudflare Workers AI | `cloudflare-workers-ai` |
| MiniMax Token Plan (minimax.cn) | `minimax-cn-coding-plan` |
| AIHubMix | `aihubmix` |
| BytePlus ModelArk | `byteplus` |
| evroc | `evroc` |
| Inference APIs | `inferenceapis` |
| OCI Generative AI | `oci` |
| Vercel AI Gateway | `vercel` |
| CloudFerro Sherlock | `cloudferro-sherlock` |
| Neuralwatt | `neuralwatt` |
| Nova | `nova` |
| Azure | `azure` |
| Umans AI Coding Plan | `umans-ai-coding-plan` |
| Rayline | `rayline` |
| Modular | `modular` |
| DeepSeek | `deepseek` |
| OpenCode | `opencode` |
| Munito AI (EU) | `munito-eu` |
| LithosAI | `lithosai` |
| SOKKAN Router | `sokkan` |
| EBCloud | `ebcloud` |
| AI21 Labs | `ai21` |
| CloudCode.ONE | `cloudcode` |
| Synthetic | `synthetic` |
| Cloudflare AI Gateway | `cloudflare-ai-gateway` |
| Mistral | `mistral` |
| Zro | `zro` |
| Prime Inference | `prime` |
| ClinePass | `cline-pass` |
| LucidQuery | `lucidquery` |
| Thinking Machines | `thinkingmachines` |
| Perplexity | `perplexity` |
| OpenAI | `openai` |
| Deep Infra | `deepinfra` |
| DaoXE | `daoxe` |
| Vultr | `vultr` |
| MiniMax Token Plan (minimax.io) | `minimax-coding-plan` |
| Nvidia | `nvidia` |
| Zeldoc | `zeldoc` |
| Gisoo | `gisoo` |
| SiliconFlow (China) | `siliconflow-cn` |
| Inference Cooperative | `inference-coop` |
| Wallaby | `wallaby` |
| TensorX | `tensorx` |
| Google | `google` |
| SandBase | `sandbase` |
| Sarvam AI | `sarvam` |
| Infer by Flow7 | `infer` |
| Liquid Inference | `liquid` |
| FastRouter | `fastrouter` |
| TheRouter | `therouter` |
| Xiaomi Token Plan (Singapore) | `xiaomi-token-plan-sgp` |
| DInference | `dinference` |
| Jalapeno Cloud | `jalapeno` |
| Kosmik Compute | `kosmik` |
| CrossModel | `crossmodel` |
| KUAE Cloud Coding Plan | `kuae-cloud-coding-plan` |
| AbliteratedLLM | `abliteratedllm` |
| SiliconFlow | `siliconflow` |
| Confidential AI | `confidential-ai` |
| APIKO | `apiko` |
| Poolside | `poolside` |
| Bothub | `bothub` |
| Alibaba | `alibaba` |
| Lynkr | `lynkr` |
| GitHub Copilot | `github-copilot` |
| Fireworks AI | `fireworks-ai` |
| Bailing | `bailing` |
| TeamoRouter | `teamorouter` |
| ParalonCloud | `paraloncloud` |
| Volcengine Ark Coding Plan | `volcengine-coding-plan` |
| superbot | `superbot-gg` |
| TokenWatt | `tokenwatt` |
| Azure Cognitive Services | `azure-cognitive-services` |
| above.dev | `above` |
| ModelScope | `modelscope` |
| Z.AI Coding Plan | `zai-coding-plan` |
| UnoRouter | `unorouter` |
| Moonshot AI | `moonshotai` |
| OrcaRouter | `orcarouter` |
| LLMTR | `llmtr` |
| StepFun (Global) | `stepfun-ai` |
| Z.AI | `zai` |
| Echo | `echo` |
| NanoGPT | `nano-gpt` |
| SambaNova | `sambanova` |
| Vispark | `vispark` |
| AnonRouter | `anonrouter` |
| KoRouter | `korouter` |
| stepping stone AG | `stepping-stone` |
| ainetcafe | `ainetcafe` |
| Inceptron | `inceptron` |
| TokenRouter | `tokenrouter` |
| Berget.AI | `berget` |
| Kilo Gateway | `kilo` |
| StepFun (China) | `stepfun` |
| Hetzner | `hetzner` |
<!-- PROVIDERS:END -->

## License

MIT
