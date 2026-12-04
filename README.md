# ai-model-prices

[![npm](https://img.shields.io/npm/v/ai-model-prices)](https://www.npmjs.com/package/ai-model-prices)
[![npm downloads](https://img.shields.io/npm/dm/ai-model-prices)](https://www.npmjs.com/package/ai-model-prices)

Pricing data for AI models, typed and kept up to date daily from [models.dev](https://models.dev).

<!-- STATS:START -->
**313 providers · 9402 models · Updated 2026-12-04**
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
| Umans AI Coding Plan | `umans-ai-coding-plan` |
| Xiaomi Token Plan (Europe) | `xiaomi-token-plan-ams` |
| Hostinger Router | `hostinger-router` |
| AMD Token Lab | `amd-tokenlab` |
| Verda | `verda` |
| Inference APIs | `inferenceapis` |
| Autarcho | `autarcho` |
| IO.NET | `io-net` |
| AI/ML API | `aimlapi` |
| ai& | `aiand` |
| Kilo Gateway | `kilo` |
| Arcee | `arcee` |
| Sarvam AI | `sarvam` |
| Phala | `phala` |
| SiliconFlow (China) | `siliconflow-cn` |
| Cortecs | `cortecs` |
| Prime Inference | `prime` |
| LLMTR | `llmtr` |
| BytePlus ModelArk | `byteplus` |
| Azure Cognitive Services | `azure-cognitive-services` |
| Alibaba Coding Plan | `alibaba-coding-plan` |
| Moark | `moark` |
| Logits | `logits` |
| TensorX | `tensorx` |
| UplinkSwitch | `uplinkswitch` |
| Zeldoc | `zeldoc` |
| Kimi For Coding (kimi.com) | `kimi-code-plan-cn` |
| GreenPT | `greenpt` |
| CoreWeave | `wandb` |
| TokenLab | `tokenlab` |
| Ezkielyna | `ezkielyna` |
| CheapestToken | `cheapest-token` |
| Nodecode | `nodecode` |
| Tokenify | `tokenify` |
| DInference | `dinference` |
| Inference | `inference` |
| Scaleway | `scaleway` |
| TheRouter | `therouter` |
| Xiaomi | `xiaomi` |
| Databricks | `databricks` |
| superbot | `superbot-gg` |
| EBCloud | `ebcloud` |
| Tencent Coding Plan (China) | `tencent-coding-plan` |
| Mallard AI | `mallard` |
| OpenRouter | `openrouter` |
| Infomaniak | `infomaniak` |
| Ollama Cloud | `ollama-cloud` |
| Pareto Inference | `pareto` |
| NanoGPT | `nano-gpt` |
| Xpersona | `xpersona` |
| AnonRouter | `anonrouter` |
| OpenReason | `openreason` |
| Chutes | `chutes` |
| Bothub | `bothub` |
| NEAR AI Cloud | `nearai` |
| Hopper | `hopper` |
| Inferris | `inferris` |
| Auriko | `auriko` |
| Hetzner | `hetzner` |
| Helicone | `helicone` |
| TokenGo | `tokengo` |
| InferX | `inferx` |
| SAGG | `sagg` |
| Merge Gateway | `merge-gateway` |
| Reflection | `reflection` |
| Ofox | `ofox` |
| Vercel AI Gateway | `vercel` |
| Vertex (Anthropic) | `google-vertex-anthropic` |
| Moonshot AI (China) | `moonshotai-cn` |
| Cloudflare AI Gateway | `cloudflare-ai-gateway` |
| EmpirioLabs AI | `empiriolabs` |
| AMD | `amd` |
| Amazon Bedrock | `amazon-bedrock` |
| Bumo Router | `bumo` |
| RuAPI | `ruapi` |
| SCX.ai | `scx-ai` |
| Neon | `neon` |
| Crusoe | `crusoe` |
| Alibaba Coding Plan (China) | `alibaba-coding-plan-cn` |
| OCI Generative AI | `oci` |
| Alibaba | `alibaba` |
| Vultr | `vultr` |
| Frequency | `frequency` |
| Adaption | `adaption` |
| OrcaRouter | `orcarouter` |
| GitLab Duo | `gitlab` |
| Phase Router | `phase` |
| SiliconFlow | `siliconflow` |
| Pioneer | `pioneer` |
| AI-ROUTER | `ai-router` |
| Powerspring | `powerspring` |
| DaoXE | `daoxe` |
| OVHcloud AI Endpoints | `ovhcloud` |
| Standard Compute | `standardcompute` |
| Gisoo | `gisoo` |
| Nebius Token Factory | `nebius` |
| KUAE Cloud Coding Plan | `kuae-cloud-coding-plan` |
| SambaNova | `sambanova` |
| FastRouter | `fastrouter` |
| CoralBricks | `coralbricks` |
| RunInfra | `runinfra` |
| Aixy | `aixy` |
| Moonshot AI | `moonshotai` |
| Munito AI | `munito` |
| JZSTOKEN | `jzstoken` |
| watsonx.ai | `watsonx` |
| Abacus | `abacus` |
| Ambient | `ambient` |
| UncensuredAI | `uncensuredai` |
| MiniMax (minimax.cn) | `minimax-cn` |
| TokenRouter | `tokenrouter` |
| Echo | `echo` |
| Modal | `modal` |
| Zhipu AI | `zhipuai` |
| KoRouter | `korouter` |
| Lynkr | `lynkr` |
| Sakana AI | `sakana` |
| Synthetic | `synthetic` |
| Venice AI | `venice` |
| Kosmik Compute | `kosmik` |
| Kitani | `kitani` |
| ZenMux | `zenmux` |
| Z.AI | `zai` |
| Fireworks AI | `fireworks-ai` |
| abliteration.ai | `abliteration-ai` |
| Refuseless | `refuseless` |
| AI Power Grid | `aipg` |
| Jiekou.AI | `jiekou` |
| Nova | `nova` |
| Watt Cloud | `watt` |
| Kenari | `kenari` |
| ClinePass | `cline-pass` |
| Agnes AI | `agnes` |
| Z.AI Coding Plan | `zai-coding-plan` |
| GitHub Copilot | `github-copilot` |
| GMI Cloud | `gmicloud` |
| MiniMax (minimax.io) | `minimax` |
| Inception | `inception` |
| DotHoosh | `dothoosh` |
| Regolo AI | `regolo-ai` |
| UnoRouter | `unorouter` |
| Friendli | `friendli` |
| Klavo AI | `klavo` |
| CloudCode.ONE | `cloudcode` |
| Inference Cooperative | `inference-coop` |
| FrogBot | `frogbot` |
| xAI | `xai` |
| Runcrate | `runcrate` |
| Bee by HEOSSI | `bee` |
| LongCat | `longcat` |
| OpenAI | `openai` |
| HPC-AI | `hpc-ai` |
| Anthropic | `anthropic` |
| Zenifra | `zenifra` |
| Meganova | `meganova` |
| Cloudflare Workers AI | `cloudflare-workers-ai` |
| Jalapeno Cloud | `jalapeno` |
| Tencent TokenHub | `tencent-tokenhub` |
| Alibaba (China) | `alibaba-cn` |
| Synthorai | `synthorai` |
| Kunavo | `kunavo` |
| Rayline | `rayline` |
| Oathbreaker AI | `oathbreaker` |
| Morph | `morph` |
| InferAll | `inferall` |
| CommandCode | `commandcode` |
| LucidQuery | `lucidquery` |
| TeamoRouter | `teamorouter` |
| HUMAIN | `humain` |
| Modelis | `modelis` |
| LMStudio | `lmstudio` |
| Volcengine Ark | `volcengine` |
| Hugging Face | `huggingface` |
| FreeModel | `freemodel` |
| JoinGonka | `joingonka` |
| Volcengine Ark Coding Plan | `volcengine-coding-plan` |
| Tencent Token Plan | `tencent-token-plan` |
| Vertex | `google-vertex` |
| Wafer | `wafer.ai` |
| Eden AI | `edenai` |
| Wallaby | `wallaby` |
| Fortytwo | `fortytwo` |
| Obscurify.ai | `obscurify` |
| Alibaba Token Plan (China) | `alibaba-token-plan-cn` |
| QVAC | `qvac` |
| Cohere | `cohere` |
| SandBase | `sandbase` |
| Infer by Flow7 | `infer` |
| ZeroGPU | `zerogpu` |
| Modular | `modular` |
| Unrestricted | `unrestricted` |
| Boundless | `boundless` |
| Impossibl | `impossibl` |
| MiniMax Token Plan (minimax.io) | `minimax-coding-plan` |
| Teapot Router | `teapot-router` |
| Groq | `groq` |
| CloudFerro Sherlock | `cloudferro-sherlock` |
| Doubleword | `doubleword` |
| Snowflake Cortex | `snowflake-cortex` |
| Subconscious | `subconscious` |
| Charm Hyper | `hyper` |
| GraphN | `graphn` |
| Tenstorrent | `tenstorrent` |
| Atomic Chat | `atomic-chat` |
| Xiaomi Token Plan (China) | `xiaomi-token-plan-cn` |
| STACKIT | `stackit` |
| Umans AI | `umans-ai` |
| ParalonCloud | `paraloncloud` |
| Vancine | `vancine` |
| Infersia | `infersia` |
| Requesty | `requesty` |
| Qiniu | `qiniu-ai` |
| OpenCode | `opencode` |
| Poe | `poe` |
| LLM Gateway | `llmgateway-providers` |
| ProxyStacks Relay | `proxystacks` |
| AIHubMix | `aihubmix` |
| nokeep | `nokeep` |
| ModelScope | `modelscope` |
| AIGROW | `aigrow` |
| Upstage | `upstage` |
| APIKO | `apiko` |
| Munito AI (EU) | `munito-eu` |
| Token Harbor | `tokenharbor` |
| Berget.AI | `berget` |
| engy | `engy` |
| above.dev | `above` |
| Claudinio | `claudinio` |
| StepFun (China) | `stepfun` |
| LithosAI | `lithosai` |
| NaN | `nan` |
| Concentrate | `concentrate` |
| Opper | `opper` |
| SparrowCodes | `sparrowcodes` |
| IteraCompute | `iteracompute` |
| ainetcafe | `ainetcafe` |
| meraGPT | `meragpt` |
| Nvidia | `nvidia` |
| DeepSeek | `deepseek` |
| SaladCloud AI Gateway | `salad-cloud` |
| DevPass (LLM Gateway) | `llmgateway` |
| CedarLLM | `cedarllm` |
| Perplexity Agent | `perplexity-agent` |
| Thinking Machines | `thinkingmachines` |
| 50X | `fiftyx` |
| Lyceum | `lyceum` |
| Azure | `azure` |
| Alibaba Token Plan | `alibaba-token-plan` |
| LowRouter | `lowrouter` |
| SAP AI Core | `sap-ai-core` |
| Kimchi Inference | `kimchi` |
| Bailing | `bailing` |
| Zro | `zro` |
| Huawei Cloud MAAS | `huawei-maas` |
| Baseten | `baseten` |
| Isoquant | `isoquant` |
| Together AI | `togetherai` |
| Keln | `keln` |
| Mistral | `mistral` |
| PrimaLabs | `primalabs` |
| Meta | `meta` |
| QiHang | `qihang-ai` |
| Tinfoil | `tinfoil` |
| SCNet Token Plan | `scnet-token-plan` |
| Inceptron | `inceptron` |
| OpenCode Go | `opencode-go` |
| DigitalOcean | `digitalocean` |
| D.Run (China) | `drun` |
| routing.run | `routing-run` |
| CrossModel | `crossmodel` |
| AKI.IO | `aki-io` |
| TokenWatt | `tokenwatt` |
| Wally | `wally` |
| MiniMax Token Plan (minimax.cn) | `minimax-cn-coding-plan` |
| xxapi | `xxapi` |
| stepping stone AG | `stepping-stone` |
| cheapaimodel | `cheapaimodel` |
| Poolside | `poolside` |
| Vivgrid | `vivgrid` |
| Confidential AI | `confidential-ai` |
| Mixlayer | `mixlayer` |
| evroc | `evroc` |
| StepFun (Global) | `stepfun-ai` |
| Kimi For Coding (kimi.ai) | `kimi-code-plan-global` |
| Moneo | `moneo` |
| Perplexity | `perplexity` |
| cheapllm.shop | `cheapllm` |
| Privatemode | `privatemode-ai` |
| submodel | `submodel` |
| Augure | `augure` |
| Google | `google` |
| Liquid Inference | `liquid` |
| Adzuki AI | `adzuki` |
| AbliteratedLLM | `abliteratedllm` |
| Cerebras | `cerebras` |
| Deep Infra | `deepinfra` |
| Neuralwatt | `neuralwatt` |
| NeoSmith | `neosmith` |
| 302.AI | `302ai` |
| Pareto by Unbiased | `unbiased` |
| Inco | `inco` |
| Pendra | `pendra` |
| Zhipu AI Coding Plan | `zhipuai-coding-plan` |
| Xiaomi Token Plan (Singapore) | `xiaomi-token-plan-sgp` |
| Hubris | `hubris` |
| Vispark | `vispark` |
| klokintegration.se | `klokintegration` |
| Entrim | `entrim` |
| SenseNova (China) | `sensenova` |
| Outer Labs | `outerlabs` |
| Melious | `melious` |
| SOKKAN Router | `sokkan` |
| Novita AI | `novita-ai` |
<!-- PROVIDERS:END -->

## License

MIT
