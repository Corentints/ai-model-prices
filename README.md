# ai-model-prices

[![npm](https://img.shields.io/npm/v/ai-model-prices)](https://www.npmjs.com/package/ai-model-prices)
[![npm downloads](https://img.shields.io/npm/dm/ai-model-prices)](https://www.npmjs.com/package/ai-model-prices)

Pricing data for AI models, typed and kept up to date daily from [models.dev](https://models.dev).

<!-- STATS:START -->
**314 providers · 9658 models · Updated 2026-11-29**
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
| Powerspring | `powerspring` |
| Kitani | `kitani` |
| Cloudflare Workers AI | `cloudflare-workers-ai` |
| HUMAIN | `humain` |
| Alibaba Token Plan | `alibaba-token-plan` |
| Confidential AI | `confidential-ai` |
| Zhipu AI | `zhipuai` |
| Eden AI | `edenai` |
| Sarvam AI | `sarvam` |
| Ofox | `ofox` |
| Pareto Inference | `pareto` |
| Tokenify | `tokenify` |
| Qiniu | `qiniu-ai` |
| Thinking Machines | `thinkingmachines` |
| MiniMax Token Plan (minimax.cn) | `minimax-cn-coding-plan` |
| HPC-AI | `hpc-ai` |
| Agnes AI | `agnes` |
| Ambient | `ambient` |
| Wallaby | `wallaby` |
| FrogBot | `frogbot` |
| Verda | `verda` |
| Scaleway | `scaleway` |
| OVHcloud AI Endpoints | `ovhcloud` |
| Xiaomi Token Plan (Europe) | `xiaomi-token-plan-ams` |
| 50X | `fiftyx` |
| Zhipu AI Coding Plan | `zhipuai-coding-plan` |
| Isoquant | `isoquant` |
| Umans AI Coding Plan | `umans-ai-coding-plan` |
| Vispark | `vispark` |
| CloudCode.ONE | `cloudcode` |
| Charm Hyper | `hyper` |
| Azure | `azure` |
| KUAE Cloud Coding Plan | `kuae-cloud-coding-plan` |
| watsonx.ai | `watsonx` |
| AKI.IO | `aki-io` |
| AI/ML API | `aimlapi` |
| Fortytwo | `fortytwo` |
| Jad AI | `jad-ai` |
| Neuralwatt | `neuralwatt` |
| Google | `google` |
| Morph | `morph` |
| UnoRouter | `unorouter` |
| CommandCode | `commandcode` |
| Cortecs | `cortecs` |
| Modal | `modal` |
| DigitalOcean | `digitalocean` |
| GreenPT | `greenpt` |
| Xpersona | `xpersona` |
| abliteration.ai | `abliteration-ai` |
| Infomaniak | `infomaniak` |
| GitLab Duo | `gitlab` |
| Klavo AI | `klavo` |
| Synthorai | `synthorai` |
| StepFun (China) | `stepfun` |
| Hostinger Router | `hostinger-router` |
| Logits | `logits` |
| Wally | `wally` |
| Teapot Router | `teapot-router` |
| Upstage | `upstage` |
| Merge Gateway | `merge-gateway` |
| Munito AI (EU) | `munito-eu` |
| Prime Inference | `prime` |
| Pareto by Unbiased | `unbiased` |
| OpenCode | `opencode` |
| Claudinio | `claudinio` |
| AbliteratedLLM | `abliteratedllm` |
| Sakana AI | `sakana` |
| LLMTR | `llmtr` |
| MiniMax (minimax.cn) | `minimax-cn` |
| Vancine | `vancine` |
| Obscurify.ai | `obscurify` |
| Tinfoil | `tinfoil` |
| Z.AI Coding Plan | `zai-coding-plan` |
| GitHub Copilot | `github-copilot` |
| CrossModel | `crossmodel` |
| Anthropic | `anthropic` |
| AI21 Labs | `ai21` |
| Autarcho | `autarcho` |
| ai& | `aiand` |
| nokeep | `nokeep` |
| NEAR AI Cloud | `nearai` |
| Infer by Flow7 | `infer` |
| Snowflake Cortex | `snowflake-cortex` |
| FreeModel | `freemodel` |
| Fireworks AI | `fireworks-ai` |
| Ezkielyna | `ezkielyna` |
| Doubleword | `doubleword` |
| SOKKAN Router | `sokkan` |
| Kilo Gateway | `kilo` |
| Baseten | `baseten` |
| Kimi For Coding (kimi.com) | `kimi-code-plan-cn` |
| JoinGonka | `joingonka` |
| AMD | `amd` |
| InferX | `inferx` |
| Xiaomi | `xiaomi` |
| Hugging Face | `huggingface` |
| CheapestToken | `cheapest-token` |
| Entrim | `entrim` |
| Bee by HEOSSI | `bee` |
| JZSTOKEN | `jzstoken` |
| CoreWeave | `wandb` |
| OrcaRouter | `orcarouter` |
| Vivgrid | `vivgrid` |
| Novita AI | `novita-ai` |
| Xiaomi Token Plan (Singapore) | `xiaomi-token-plan-sgp` |
| Z.AI | `zai` |
| submodel | `submodel` |
| Inception | `inception` |
| NeoSmith | `neosmith` |
| SAGG | `sagg` |
| Keln | `keln` |
| Neon | `neon` |
| Standard Compute | `standardcompute` |
| DInference | `dinference` |
| TeamoRouter | `teamorouter` |
| Nebius Token Factory | `nebius` |
| APIKO | `apiko` |
| Refuseless | `refuseless` |
| evroc | `evroc` |
| Xiaomi Token Plan (China) | `xiaomi-token-plan-cn` |
| meraGPT | `meragpt` |
| Vertex (Anthropic) | `google-vertex-anthropic` |
| Pioneer | `pioneer` |
| RuAPI | `ruapi` |
| Requesty | `requesty` |
| Privatemode AI | `privatemode-ai` |
| Inceptron | `inceptron` |
| superbot | `superbot-gg` |
| Bumo Router | `bumo` |
| Bothub | `bothub` |
| Zenifra | `zenifra` |
| LongCat | `longcat` |
| Perplexity | `perplexity` |
| Moonshot AI | `moonshotai` |
| FastRouter | `fastrouter` |
| Alibaba (China) | `alibaba-cn` |
| EBCloud | `ebcloud` |
| klokintegration.se | `klokintegration` |
| SenseNova (China) | `sensenova` |
| CloudFerro Sherlock | `cloudferro-sherlock` |
| StepFun (Global) | `stepfun-ai` |
| Inference | `inference` |
| above.dev | `above` |
| Liquid Inference | `liquid` |
| Meta | `meta` |
| Impossibl | `impossibl` |
| Vercel AI Gateway | `vercel` |
| Auriko | `auriko` |
| Regolo AI | `regolo-ai` |
| Zro | `zro` |
| ClinePass | `cline-pass` |
| EmpirioLabs AI | `empiriolabs` |
| Tenstorrent | `tenstorrent` |
| Tencent Token Plan | `tencent-token-plan` |
| xAI | `xai` |
| DaoXE | `daoxe` |
| ainetcafe | `ainetcafe` |
| Jiekou.AI | `jiekou` |
| TokenRouter | `tokenrouter` |
| Adaption | `adaption` |
| UncensuredAI | `uncensuredai` |
| Databricks | `databricks` |
| OpenAI | `openai` |
| Tencent TokenHub | `tencent-tokenhub` |
| GMI Cloud | `gmicloud` |
| LLM Gateway | `llmgateway-providers` |
| Melious | `melious` |
| CoralBricks | `coralbricks` |
| InferAll | `inferall` |
| PrimaLabs | `primalabs` |
| Friendli | `friendli` |
| Moonshot AI (China) | `moonshotai-cn` |
| Vertex | `google-vertex` |
| Phala | `phala` |
| Berget.AI | `berget` |
| GraphN | `graphn` |
| AI Power Grid | `aipg` |
| Pendra | `pendra` |
| OpenCode Go | `opencode-go` |
| KoRouter | `korouter` |
| ParalonCloud | `paraloncloud` |
| Cohere | `cohere` |
| QVAC | `qvac` |
| Opper | `opper` |
| OpenReason | `openreason` |
| Infersia | `infersia` |
| xxapi | `xxapi` |
| Hubris | `hubris` |
| stepping stone AG | `stepping-stone` |
| Outer Labs | `outerlabs` |
| Together AI | `togetherai` |
| TokenGo | `tokengo` |
| Oathbreaker AI | `oathbreaker` |
| Crusoe | `crusoe` |
| Mixlayer | `mixlayer` |
| Inference Cooperative | `inference-coop` |
| Kenari | `kenari` |
| Adzuki AI | `adzuki` |
| Nodecode | `nodecode` |
| SCX.ai | `scx-ai` |
| NanoGPT | `nano-gpt` |
| Abacus | `abacus` |
| Aixy | `aixy` |
| IO.NET | `io-net` |
| Modelis | `modelis` |
| engy | `engy` |
| Echo | `echo` |
| Venice AI | `venice` |
| Jalapeno Cloud | `jalapeno` |
| SiliconFlow (China) | `siliconflow-cn` |
| Meganova | `meganova` |
| Amazon Bedrock | `amazon-bedrock` |
| AnonRouter | `anonrouter` |
| Zeldoc | `zeldoc` |
| OCI Generative AI | `oci` |
| Watt Cloud | `watt` |
| SandBase | `sandbase` |
| Kunavo | `kunavo` |
| Arcee | `arcee` |
| AIGROW | `aigrow` |
| Lynkr | `lynkr` |
| MiniMax Token Plan (minimax.io) | `minimax-coding-plan` |
| Kosmik Compute | `kosmik` |
| Modular | `modular` |
| Cloudflare AI Gateway | `cloudflare-ai-gateway` |
| cheapaimodel | `cheapaimodel` |
| Alibaba Coding Plan (China) | `alibaba-coding-plan-cn` |
| Ollama Cloud | `ollama-cloud` |
| SparrowCodes | `sparrowcodes` |
| LucidQuery | `lucidquery` |
| Alibaba Coding Plan | `alibaba-coding-plan` |
| Poe | `poe` |
| Alibaba | `alibaba` |
| SambaNova | `sambanova` |
| ZenMux | `zenmux` |
| Inco | `inco` |
| Lyceum | `lyceum` |
| Frequency | `frequency` |
| Augure | `augure` |
| Nvidia | `nvidia` |
| BytePlus ModelArk | `byteplus` |
| Concentrate | `concentrate` |
| Helicone | `helicone` |
| Moark | `moark` |
| Subconscious | `subconscious` |
| CedarLLM | `cedarllm` |
| ZeroGPU | `zerogpu` |
| Gisoo | `gisoo` |
| D.Run (China) | `drun` |
| Vultr | `vultr` |
| Munito AI | `munito` |
| STACKIT | `stackit` |
| Inferris | `inferris` |
| SAP AI Core | `sap-ai-core` |
| DotHoosh | `dothoosh` |
| Atomic Chat | `atomic-chat` |
| cheapllm.shop | `cheapllm` |
| SiliconFlow | `siliconflow` |
| TokenWatt | `tokenwatt` |
| AIHubMix | `aihubmix` |
| Inference APIs | `inferenceapis` |
| Nova | `nova` |
| Phase Router | `phase` |
| Alibaba Token Plan (China) | `alibaba-token-plan-cn` |
| Huawei Cloud MAAS | `huawei-maas` |
| Rayline | `rayline` |
| LithosAI | `lithosai` |
| Hetzner | `hetzner` |
| Moneo | `moneo` |
| Bailing | `bailing` |
| Volcengine Ark Coding Plan | `volcengine-coding-plan` |
| AI-ROUTER | `ai-router` |
| RunInfra | `runinfra` |
| ModelScope | `modelscope` |
| NaN | `nan` |
| Runcrate | `runcrate` |
| Reflection | `reflection` |
| Volcengine Ark | `volcengine` |
| routing.run | `routing-run` |
| OpenRouter | `openrouter` |
| Chutes | `chutes` |
| Wafer | `wafer.ai` |
| 302.AI | `302ai` |
| Boundless | `boundless` |
| DeepSeek | `deepseek` |
| Cerebras | `cerebras` |
| LMStudio | `lmstudio` |
| TheRouter | `therouter` |
| LowRouter | `lowrouter` |
| QiHang | `qihang-ai` |
| SCNet Token Plan | `scnet-token-plan` |
| UplinkSwitch | `uplinkswitch` |
| IteraCompute | `iteracompute` |
| TensorX | `tensorx` |
| Mistral | `mistral` |
| Azure Cognitive Services | `azure-cognitive-services` |
| Umans AI | `umans-ai` |
| Clarifai | `clarifai` |
| SaladCloud AI Gateway | `salad-cloud` |
| Tencent Coding Plan (China) | `tencent-coding-plan` |
| Poolside | `poolside` |
| Perplexity Agent | `perplexity-agent` |
| MiniMax (minimax.io) | `minimax` |
| ProxyStacks Relay | `proxystacks` |
| Deep Infra | `deepinfra` |
| Kimi For Coding (kimi.ai) | `kimi-code-plan-global` |
| Groq | `groq` |
| DevPass (LLM Gateway) | `llmgateway` |
| Hopper | `hopper` |
| Mallard AI | `mallard` |
| Synthetic | `synthetic` |
| LLM Tech | `llmtech` |
| TokenLab | `tokenlab` |
| Unrestricted | `unrestricted` |
<!-- PROVIDERS:END -->

## License

MIT
