# ai-model-prices

[![npm](https://img.shields.io/npm/v/ai-model-prices)](https://www.npmjs.com/package/ai-model-prices)
[![npm downloads](https://img.shields.io/npm/dm/ai-model-prices)](https://www.npmjs.com/package/ai-model-prices)

Pricing data for AI models, typed and kept up to date daily from [models.dev](https://models.dev).

<!-- STATS:START -->
**313 providers · 9382 models · Updated 2026-12-03**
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
| Pioneer | `pioneer` |
| Atomic Chat | `atomic-chat` |
| Kitani | `kitani` |
| Opper | `opper` |
| OpenAI | `openai` |
| Vertex | `google-vertex` |
| Isoquant | `isoquant` |
| AI Power Grid | `aipg` |
| HUMAIN | `humain` |
| KoRouter | `korouter` |
| Inceptron | `inceptron` |
| Inference APIs | `inferenceapis` |
| Alibaba (China) | `alibaba-cn` |
| StepFun (China) | `stepfun` |
| Watt Cloud | `watt` |
| Requesty | `requesty` |
| Runcrate | `runcrate` |
| Ambient | `ambient` |
| Amazon Bedrock | `amazon-bedrock` |
| Klavo AI | `klavo` |
| JoinGonka | `joingonka` |
| D.Run (China) | `drun` |
| Sarvam AI | `sarvam` |
| OrcaRouter | `orcarouter` |
| KUAE Cloud Coding Plan | `kuae-cloud-coding-plan` |
| Logits | `logits` |
| SiliconFlow | `siliconflow` |
| ClinePass | `cline-pass` |
| Kenari | `kenari` |
| Gisoo | `gisoo` |
| Z.AI Coding Plan | `zai-coding-plan` |
| meraGPT | `meragpt` |
| Mallard AI | `mallard` |
| GitLab Duo | `gitlab` |
| Munito AI | `munito` |
| Pendra | `pendra` |
| EBCloud | `ebcloud` |
| SandBase | `sandbase` |
| Doubleword | `doubleword` |
| InferAll | `inferall` |
| Inference Cooperative | `inference-coop` |
| Augure | `augure` |
| Z.AI | `zai` |
| Aixy | `aixy` |
| Infomaniak | `infomaniak` |
| Poolside | `poolside` |
| Tencent Token Plan | `tencent-token-plan` |
| Upstage | `upstage` |
| Prime Inference | `prime` |
| STACKIT | `stackit` |
| OpenCode | `opencode` |
| Umans AI Coding Plan | `umans-ai-coding-plan` |
| cheapllm.shop | `cheapllm` |
| NEAR AI Cloud | `nearai` |
| Perplexity | `perplexity` |
| Alibaba Coding Plan (China) | `alibaba-coding-plan-cn` |
| CoralBricks | `coralbricks` |
| Frequency | `frequency` |
| TeamoRouter | `teamorouter` |
| Autarcho | `autarcho` |
| TokenGo | `tokengo` |
| FrogBot | `frogbot` |
| Neon | `neon` |
| FastRouter | `fastrouter` |
| Token Harbor | `tokenharbor` |
| DigitalOcean | `digitalocean` |
| ainetcafe | `ainetcafe` |
| TheRouter | `therouter` |
| Alibaba Coding Plan | `alibaba-coding-plan` |
| Alibaba | `alibaba` |
| Pareto Inference | `pareto` |
| GitHub Copilot | `github-copilot` |
| Cloudflare AI Gateway | `cloudflare-ai-gateway` |
| klokintegration.se | `klokintegration` |
| Xiaomi | `xiaomi` |
| Venice AI | `venice` |
| JZSTOKEN | `jzstoken` |
| Pareto by Unbiased | `unbiased` |
| PrimaLabs | `primalabs` |
| AbliteratedLLM | `abliteratedllm` |
| Impossibl | `impossibl` |
| HPC-AI | `hpc-ai` |
| Arcee | `arcee` |
| SOKKAN Router | `sokkan` |
| Volcengine Ark Coding Plan | `volcengine-coding-plan` |
| Friendli | `friendli` |
| Kimi For Coding (kimi.ai) | `kimi-code-plan-global` |
| Xiaomi Token Plan (China) | `xiaomi-token-plan-cn` |
| NanoGPT | `nano-gpt` |
| Tenstorrent | `tenstorrent` |
| Verda | `verda` |
| evroc | `evroc` |
| Confidential AI | `confidential-ai` |
| Xiaomi Token Plan (Europe) | `xiaomi-token-plan-ams` |
| Inference | `inference` |
| Charm Hyper | `hyper` |
| Neuralwatt | `neuralwatt` |
| Bothub | `bothub` |
| Outer Labs | `outerlabs` |
| CloudCode.ONE | `cloudcode` |
| ai& | `aiand` |
| Zenifra | `zenifra` |
| ProxyStacks Relay | `proxystacks` |
| Meta | `meta` |
| SenseNova (China) | `sensenova` |
| Baseten | `baseten` |
| SCX.ai | `scx-ai` |
| Teapot Router | `teapot-router` |
| LithosAI | `lithosai` |
| MiniMax (minimax.io) | `minimax` |
| Alibaba Token Plan | `alibaba-token-plan` |
| SAGG | `sagg` |
| Huawei Cloud MAAS | `huawei-maas` |
| AMD | `amd` |
| Regolo AI | `regolo-ai` |
| Ollama Cloud | `ollama-cloud` |
| Tencent TokenHub | `tencent-tokenhub` |
| UncensuredAI | `uncensuredai` |
| InferX | `inferx` |
| LucidQuery | `lucidquery` |
| Wafer | `wafer.ai` |
| Vivgrid | `vivgrid` |
| Zhipu AI Coding Plan | `zhipuai-coding-plan` |
| Obscurify.ai | `obscurify` |
| Kimchi Inference | `kimchi` |
| FreeModel | `freemodel` |
| OVHcloud AI Endpoints | `ovhcloud` |
| Meganova | `meganova` |
| StepFun (Global) | `stepfun-ai` |
| AI/ML API | `aimlapi` |
| Jalapeno Cloud | `jalapeno` |
| Synthorai | `synthorai` |
| LongCat | `longcat` |
| Vercel AI Gateway | `vercel` |
| Infersia | `infersia` |
| Privatemode | `privatemode-ai` |
| Tokenify | `tokenify` |
| Inco | `inco` |
| LLMTR | `llmtr` |
| Qiniu | `qiniu-ai` |
| Melious | `melious` |
| Morph | `morph` |
| Moonshot AI (China) | `moonshotai-cn` |
| TokenLab | `tokenlab` |
| Berget.AI | `berget` |
| Inferris | `inferris` |
| Modal | `modal` |
| xAI | `xai` |
| superbot | `superbot-gg` |
| Nvidia | `nvidia` |
| LowRouter | `lowrouter` |
| ZeroGPU | `zerogpu` |
| Moneo | `moneo` |
| NeoSmith | `neosmith` |
| Kimi For Coding (kimi.com) | `kimi-code-plan-cn` |
| Volcengine Ark | `volcengine` |
| CheapestToken | `cheapest-token` |
| TokenWatt | `tokenwatt` |
| Claudinio | `claudinio` |
| Xiaomi Token Plan (Singapore) | `xiaomi-token-plan-sgp` |
| Snowflake Cortex | `snowflake-cortex` |
| Vultr | `vultr` |
| Crusoe | `crusoe` |
| Sakana AI | `sakana` |
| Abacus | `abacus` |
| Hubris | `hubris` |
| RuAPI | `ruapi` |
| engy | `engy` |
| SCNet Token Plan | `scnet-token-plan` |
| SparrowCodes | `sparrowcodes` |
| Eden AI | `edenai` |
| Liquid Inference | `liquid` |
| Agnes AI | `agnes` |
| Hopper | `hopper` |
| DevPass (LLM Gateway) | `llmgateway` |
| Entrim | `entrim` |
| Nebius Token Factory | `nebius` |
| Phase Router | `phase` |
| Novita AI | `novita-ai` |
| Mistral | `mistral` |
| Keln | `keln` |
| Anthropic | `anthropic` |
| Bee by HEOSSI | `bee` |
| Concentrate | `concentrate` |
| Rayline | `rayline` |
| GMI Cloud | `gmicloud` |
| Modelis | `modelis` |
| MiniMax Token Plan (minimax.io) | `minimax-coding-plan` |
| BytePlus ModelArk | `byteplus` |
| Thinking Machines | `thinkingmachines` |
| Moonshot AI | `moonshotai` |
| Alibaba Token Plan (China) | `alibaba-token-plan-cn` |
| Ofox | `ofox` |
| Fortytwo | `fortytwo` |
| AKI.IO | `aki-io` |
| Phala | `phala` |
| CoreWeave | `wandb` |
| AMD Token Lab | `amd-tokenlab` |
| above.dev | `above` |
| NaN | `nan` |
| OCI Generative AI | `oci` |
| DaoXE | `daoxe` |
| TokenRouter | `tokenrouter` |
| Kilo Gateway | `kilo` |
| OpenRouter | `openrouter` |
| Databricks | `databricks` |
| EmpirioLabs AI | `empiriolabs` |
| Fireworks AI | `fireworks-ai` |
| DotHoosh | `dothoosh` |
| Powerspring | `powerspring` |
| Adzuki AI | `adzuki` |
| Auriko | `auriko` |
| CrossModel | `crossmodel` |
| Hugging Face | `huggingface` |
| Together AI | `togetherai` |
| Refuseless | `refuseless` |
| Echo | `echo` |
| DeepSeek | `deepseek` |
| abliteration.ai | `abliteration-ai` |
| Modular | `modular` |
| Moark | `moark` |
| AIGROW | `aigrow` |
| Scaleway | `scaleway` |
| Cortecs | `cortecs` |
| Nova | `nova` |
| SiliconFlow (China) | `siliconflow-cn` |
| stepping stone AG | `stepping-stone` |
| Bumo Router | `bumo` |
| cheapaimodel | `cheapaimodel` |
| Ezkielyna | `ezkielyna` |
| Tinfoil | `tinfoil` |
| Synthetic | `synthetic` |
| 50X | `fiftyx` |
| Vispark | `vispark` |
| ZenMux | `zenmux` |
| OpenReason | `openreason` |
| SambaNova | `sambanova` |
| Hostinger Router | `hostinger-router` |
| Azure | `azure` |
| MiniMax (minimax.cn) | `minimax-cn` |
| QiHang | `qihang-ai` |
| Munito AI (EU) | `munito-eu` |
| Oathbreaker AI | `oathbreaker` |
| TensorX | `tensorx` |
| IO.NET | `io-net` |
| Hetzner | `hetzner` |
| GreenPT | `greenpt` |
| Adaption | `adaption` |
| DInference | `dinference` |
| LMStudio | `lmstudio` |
| Umans AI | `umans-ai` |
| Cohere | `cohere` |
| OpenCode Go | `opencode-go` |
| Zhipu AI | `zhipuai` |
| QVAC | `qvac` |
| xxapi | `xxapi` |
| ParalonCloud | `paraloncloud` |
| AnonRouter | `anonrouter` |
| Google | `google` |
| nokeep | `nokeep` |
| submodel | `submodel` |
| CedarLLM | `cedarllm` |
| Groq | `groq` |
| AI-ROUTER | `ai-router` |
| Standard Compute | `standardcompute` |
| Vertex (Anthropic) | `google-vertex-anthropic` |
| Vancine | `vancine` |
| Tencent Coding Plan (China) | `tencent-coding-plan` |
| UplinkSwitch | `uplinkswitch` |
| Deep Infra | `deepinfra` |
| MiniMax Token Plan (minimax.cn) | `minimax-cn-coding-plan` |
| SaladCloud AI Gateway | `salad-cloud` |
| APIKO | `apiko` |
| Kunavo | `kunavo` |
| AIHubMix | `aihubmix` |
| Wally | `wally` |
| Lynkr | `lynkr` |
| GraphN | `graphn` |
| Helicone | `helicone` |
| Xpersona | `xpersona` |
| Jiekou.AI | `jiekou` |
| Infer by Flow7 | `infer` |
| CommandCode | `commandcode` |
| Bailing | `bailing` |
| UnoRouter | `unorouter` |
| Lyceum | `lyceum` |
| Kosmik Compute | `kosmik` |
| SAP AI Core | `sap-ai-core` |
| 302.AI | `302ai` |
| Zro | `zro` |
| Nodecode | `nodecode` |
| Perplexity Agent | `perplexity-agent` |
| Poe | `poe` |
| Zeldoc | `zeldoc` |
| Cerebras | `cerebras` |
| routing.run | `routing-run` |
| Boundless | `boundless` |
| Inception | `inception` |
| Mixlayer | `mixlayer` |
| watsonx.ai | `watsonx` |
| Cloudflare Workers AI | `cloudflare-workers-ai` |
| Reflection | `reflection` |
| CloudFerro Sherlock | `cloudferro-sherlock` |
| Unrestricted | `unrestricted` |
| Merge Gateway | `merge-gateway` |
| Azure Cognitive Services | `azure-cognitive-services` |
| LLM Gateway | `llmgateway-providers` |
| RunInfra | `runinfra` |
| Wallaby | `wallaby` |
| ModelScope | `modelscope` |
| Subconscious | `subconscious` |
| IteraCompute | `iteracompute` |
| Chutes | `chutes` |
<!-- PROVIDERS:END -->

## License

MIT
