# ai-model-prices

[![npm](https://img.shields.io/npm/v/ai-model-prices)](https://www.npmjs.com/package/ai-model-prices)
[![npm downloads](https://img.shields.io/npm/dm/ai-model-prices)](https://www.npmjs.com/package/ai-model-prices)

Pricing data for AI models, typed and kept up to date daily from [models.dev](https://models.dev).

<!-- STATS:START -->
**311 providers · 9237 models · Updated 2026-12-01**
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
| Bee by HEOSSI | `bee` |
| Xiaomi Token Plan (Singapore) | `xiaomi-token-plan-sgp` |
| Prime Inference | `prime` |
| Munito AI (EU) | `munito-eu` |
| Mistral | `mistral` |
| Databricks | `databricks` |
| evroc | `evroc` |
| Tokenify | `tokenify` |
| EmpirioLabs AI | `empiriolabs` |
| Poe | `poe` |
| Opper | `opper` |
| LithosAI | `lithosai` |
| Adzuki AI | `adzuki` |
| Xiaomi Token Plan (China) | `xiaomi-token-plan-cn` |
| RuAPI | `ruapi` |
| STACKIT | `stackit` |
| Hopper | `hopper` |
| Vercel AI Gateway | `vercel` |
| PrimaLabs | `primalabs` |
| Melious | `melious` |
| CrossModel | `crossmodel` |
| NEAR AI Cloud | `nearai` |
| Nebius Token Factory | `nebius` |
| Regolo AI | `regolo-ai` |
| Runcrate | `runcrate` |
| Zeldoc | `zeldoc` |
| Tinfoil | `tinfoil` |
| Verda | `verda` |
| Aixy | `aixy` |
| Concentrate | `concentrate` |
| Hubris | `hubris` |
| Rayline | `rayline` |
| AIHubMix | `aihubmix` |
| LucidQuery | `lucidquery` |
| Obscurify.ai | `obscurify` |
| abliteration.ai | `abliteration-ai` |
| Tencent Coding Plan (China) | `tencent-coding-plan` |
| Sarvam AI | `sarvam` |
| OpenCode | `opencode` |
| InferX | `inferx` |
| Mixlayer | `mixlayer` |
| Oathbreaker AI | `oathbreaker` |
| NanoGPT | `nano-gpt` |
| MiniMax (minimax.cn) | `minimax-cn` |
| Kimi For Coding (kimi.com) | `kimi-code-plan-cn` |
| HUMAIN | `humain` |
| Amazon Bedrock | `amazon-bedrock` |
| Baseten | `baseten` |
| QiHang | `qihang-ai` |
| Isoquant | `isoquant` |
| CoreWeave | `wandb` |
| ZenMux | `zenmux` |
| LMStudio | `lmstudio` |
| Hetzner | `hetzner` |
| StepFun (Global) | `stepfun-ai` |
| Kosmik Compute | `kosmik` |
| Alibaba Coding Plan | `alibaba-coding-plan` |
| ProxyStacks Relay | `proxystacks` |
| Pioneer | `pioneer` |
| SCNet Token Plan | `scnet-token-plan` |
| Fortytwo | `fortytwo` |
| LongCat | `longcat` |
| Inference | `inference` |
| AMD | `amd` |
| Mallard AI | `mallard` |
| AI Power Grid | `aipg` |
| Morph | `morph` |
| KoRouter | `korouter` |
| Alibaba | `alibaba` |
| TheRouter | `therouter` |
| InferAll | `inferall` |
| Charm Hyper | `hyper` |
| Vivgrid | `vivgrid` |
| Fireworks AI | `fireworks-ai` |
| RunInfra | `runinfra` |
| Synthetic | `synthetic` |
| Groq | `groq` |
| Nvidia | `nvidia` |
| Arcee | `arcee` |
| Inco | `inco` |
| Pendra | `pendra` |
| Bothub | `bothub` |
| TeamoRouter | `teamorouter` |
| Modular | `modular` |
| Entrim | `entrim` |
| Synthorai | `synthorai` |
| watsonx.ai | `watsonx` |
| Tencent Token Plan | `tencent-token-plan` |
| UplinkSwitch | `uplinkswitch` |
| Umans AI Coding Plan | `umans-ai-coding-plan` |
| Vancine | `vancine` |
| Vertex (Anthropic) | `google-vertex-anthropic` |
| Zhipu AI | `zhipuai` |
| Xiaomi Token Plan (Europe) | `xiaomi-token-plan-ams` |
| Munito AI | `munito` |
| JZSTOKEN | `jzstoken` |
| FreeModel | `freemodel` |
| AI-ROUTER | `ai-router` |
| Pareto Inference | `pareto` |
| FastRouter | `fastrouter` |
| AnonRouter | `anonrouter` |
| Venice AI | `venice` |
| TokenWatt | `tokenwatt` |
| DevPass (LLM Gateway) | `llmgateway` |
| Google | `google` |
| Z.AI | `zai` |
| AbliteratedLLM | `abliteratedllm` |
| Phala | `phala` |
| nokeep | `nokeep` |
| Azure | `azure` |
| Vertex | `google-vertex` |
| Unrestricted | `unrestricted` |
| OrcaRouter | `orcarouter` |
| UncensuredAI | `uncensuredai` |
| Augure | `augure` |
| Wafer | `wafer.ai` |
| above.dev | `above` |
| OCI Generative AI | `oci` |
| Lynkr | `lynkr` |
| Moneo | `moneo` |
| CloudCode.ONE | `cloudcode` |
| EBCloud | `ebcloud` |
| Doubleword | `doubleword` |
| Cohere | `cohere` |
| Qiniu | `qiniu-ai` |
| QVAC | `qvac` |
| GitHub Copilot | `github-copilot` |
| DaoXE | `daoxe` |
| Teapot Router | `teapot-router` |
| routing.run | `routing-run` |
| Cloudflare AI Gateway | `cloudflare-ai-gateway` |
| CedarLLM | `cedarllm` |
| SiliconFlow (China) | `siliconflow-cn` |
| ModelScope | `modelscope` |
| klokintegration.se | `klokintegration` |
| LowRouter | `lowrouter` |
| Bumo Router | `bumo` |
| OpenCode Go | `opencode-go` |
| MiniMax Token Plan (minimax.io) | `minimax-coding-plan` |
| SambaNova | `sambanova` |
| Gisoo | `gisoo` |
| Volcengine Ark Coding Plan | `volcengine-coding-plan` |
| Bailing | `bailing` |
| SenseNova (China) | `sensenova` |
| SOKKAN Router | `sokkan` |
| Pareto by Unbiased | `unbiased` |
| Friendli | `friendli` |
| Abacus | `abacus` |
| GreenPT | `greenpt` |
| Helicone | `helicone` |
| Alibaba Token Plan (China) | `alibaba-token-plan-cn` |
| NeoSmith | `neosmith` |
| LLMTR | `llmtr` |
| ainetcafe | `ainetcafe` |
| CoralBricks | `coralbricks` |
| Inference APIs | `inferenceapis` |
| CommandCode | `commandcode` |
| SparrowCodes | `sparrowcodes` |
| Wallaby | `wallaby` |
| xxapi | `xxapi` |
| ai& | `aiand` |
| Z.AI Coding Plan | `zai-coding-plan` |
| GraphN | `graphn` |
| NaN | `nan` |
| Infer by Flow7 | `infer` |
| UnoRouter | `unorouter` |
| JoinGonka | `joingonka` |
| cheapllm.shop | `cheapllm` |
| Autarcho | `autarcho` |
| Umans AI | `umans-ai` |
| CheapestToken | `cheapest-token` |
| Poolside | `poolside` |
| Ollama Cloud | `ollama-cloud` |
| Infomaniak | `infomaniak` |
| cheapaimodel | `cheapaimodel` |
| Kenari | `kenari` |
| D.Run (China) | `drun` |
| Cloudflare Workers AI | `cloudflare-workers-ai` |
| TokenRouter | `tokenrouter` |
| Ezkielyna | `ezkielyna` |
| Boundless | `boundless` |
| superbot | `superbot-gg` |
| Hugging Face | `huggingface` |
| Jiekou.AI | `jiekou` |
| Keln | `keln` |
| Kitani | `kitani` |
| IteraCompute | `iteracompute` |
| Novita AI | `novita-ai` |
| Thinking Machines | `thinkingmachines` |
| DInference | `dinference` |
| Klavo AI | `klavo` |
| xAI | `xai` |
| Ambient | `ambient` |
| Moark | `moark` |
| Requesty | `requesty` |
| AI/ML API | `aimlapi` |
| OpenReason | `openreason` |
| Meta | `meta` |
| Modal | `modal` |
| Hostinger Router | `hostinger-router` |
| Neuralwatt | `neuralwatt` |
| Adaption | `adaption` |
| Infersia | `infersia` |
| LLM Gateway | `llmgateway-providers` |
| Merge Gateway | `merge-gateway` |
| GitLab Duo | `gitlab` |
| Kilo Gateway | `kilo` |
| MiniMax Token Plan (minimax.cn) | `minimax-cn-coding-plan` |
| Perplexity | `perplexity` |
| Sakana AI | `sakana` |
| submodel | `submodel` |
| KUAE Cloud Coding Plan | `kuae-cloud-coding-plan` |
| IO.NET | `io-net` |
| AIGROW | `aigrow` |
| Meganova | `meganova` |
| SaladCloud AI Gateway | `salad-cloud` |
| OVHcloud AI Endpoints | `ovhcloud` |
| Xpersona | `xpersona` |
| Refuseless | `refuseless` |
| Huawei Cloud MAAS | `huawei-maas` |
| Wally | `wally` |
| Privatemode AI | `privatemode-ai` |
| Modelis | `modelis` |
| Alibaba Coding Plan (China) | `alibaba-coding-plan-cn` |
| Vultr | `vultr` |
| Zhipu AI Coding Plan | `zhipuai-coding-plan` |
| Watt Cloud | `watt` |
| Powerspring | `powerspring` |
| SCX.ai | `scx-ai` |
| Alibaba Token Plan | `alibaba-token-plan` |
| Auriko | `auriko` |
| 50X | `fiftyx` |
| Zenifra | `zenifra` |
| Scaleway | `scaleway` |
| AMD Token Lab | `amd-tokenlab` |
| Together AI | `togetherai` |
| Claudinio | `claudinio` |
| Tenstorrent | `tenstorrent` |
| AKI.IO | `aki-io` |
| Moonshot AI | `moonshotai` |
| TokenLab | `tokenlab` |
| GMI Cloud | `gmicloud` |
| SiliconFlow | `siliconflow` |
| Liquid Inference | `liquid` |
| BytePlus ModelArk | `byteplus` |
| TokenGo | `tokengo` |
| Nodecode | `nodecode` |
| Phase Router | `phase` |
| Eden AI | `edenai` |
| Jalapeno Cloud | `jalapeno` |
| Impossibl | `impossibl` |
| MiniMax (minimax.io) | `minimax` |
| Cerebras | `cerebras` |
| ZeroGPU | `zerogpu` |
| Deep Infra | `deepinfra` |
| Kunavo | `kunavo` |
| Standard Compute | `standardcompute` |
| Alibaba (China) | `alibaba-cn` |
| Confidential AI | `confidential-ai` |
| Logits | `logits` |
| OpenAI | `openai` |
| OpenRouter | `openrouter` |
| Chutes | `chutes` |
| Lyceum | `lyceum` |
| DotHoosh | `dothoosh` |
| Inceptron | `inceptron` |
| Moonshot AI (China) | `moonshotai-cn` |
| Azure Cognitive Services | `azure-cognitive-services` |
| Inception | `inception` |
| SandBase | `sandbase` |
| Kimi For Coding (kimi.ai) | `kimi-code-plan-global` |
| APIKO | `apiko` |
| Anthropic | `anthropic` |
| Inferris | `inferris` |
| 302.AI | `302ai` |
| Volcengine Ark | `volcengine` |
| Outer Labs | `outerlabs` |
| engy | `engy` |
| FrogBot | `frogbot` |
| Perplexity Agent | `perplexity-agent` |
| meraGPT | `meragpt` |
| Inference Cooperative | `inference-coop` |
| CloudFerro Sherlock | `cloudferro-sherlock` |
| Xiaomi | `xiaomi` |
| Frequency | `frequency` |
| StepFun (China) | `stepfun` |
| Crusoe | `crusoe` |
| Atomic Chat | `atomic-chat` |
| stepping stone AG | `stepping-stone` |
| SAGG | `sagg` |
| Reflection | `reflection` |
| Vispark | `vispark` |
| Ofox | `ofox` |
| ClinePass | `cline-pass` |
| Nova | `nova` |
| Agnes AI | `agnes` |
| Zro | `zro` |
| Snowflake Cortex | `snowflake-cortex` |
| ParalonCloud | `paraloncloud` |
| Cortecs | `cortecs` |
| DigitalOcean | `digitalocean` |
| DeepSeek | `deepseek` |
| Echo | `echo` |
| Upstage | `upstage` |
| HPC-AI | `hpc-ai` |
| TensorX | `tensorx` |
| Neon | `neon` |
| Subconscious | `subconscious` |
| SAP AI Core | `sap-ai-core` |
| Tencent TokenHub | `tencent-tokenhub` |
| Berget.AI | `berget` |
<!-- PROVIDERS:END -->

## License

MIT
