# ai-model-prices

[![npm](https://img.shields.io/npm/v/ai-model-prices)](https://www.npmjs.com/package/ai-model-prices)
[![npm downloads](https://img.shields.io/npm/dm/ai-model-prices)](https://www.npmjs.com/package/ai-model-prices)

Pricing data for AI models, typed and kept up to date daily from [models.dev](https://models.dev).

<!-- STATS:START -->
**318 providers · 10473 models · Updated 2026-12-31**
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
| Meta | `meta` |
| Moark | `moark` |
| Z.AI | `zai` |
| Reflection | `reflection` |
| Infer by Flow7 | `infer` |
| Inco | `inco` |
| DInference | `dinference` |
| Kimi For Coding (kimi.com) | `kimi-code-plan-cn` |
| ZeroGPU | `zerogpu` |
| Phase Router | `phase` |
| Neuralwatt | `neuralwatt` |
| Zenifra | `zenifra` |
| FastRouter | `fastrouter` |
| DeepSeek | `deepseek` |
| KUAE Cloud Coding Plan | `kuae-cloud-coding-plan` |
| Verda | `verda` |
| Azure | `azure` |
| Runcrate | `runcrate` |
| Adaption | `adaption` |
| Nvidia | `nvidia` |
| UncensuredAI | `uncensuredai` |
| EmpirioLabs AI | `empiriolabs` |
| Poolside | `poolside` |
| Mallard AI | `mallard` |
| Qiniu | `qiniu-ai` |
| Mistral | `mistral` |
| SayGM | `saygm` |
| Infomaniak | `infomaniak` |
| Pioneer | `pioneer` |
| Tencent Token Plan | `tencent-token-plan` |
| AbliteratedLLM | `abliteratedllm` |
| Ezkielyna | `ezkielyna` |
| Cloudflare AI Gateway | `cloudflare-ai-gateway` |
| Moonshot AI | `moonshotai` |
| AIGROW | `aigrow` |
| Huawei Cloud MAAS | `huawei-maas` |
| Vultr | `vultr` |
| AMD Token Factory (China) | `amd` |
| Friendli | `friendli` |
| CedarLLM | `cedarllm` |
| Meganova | `meganova` |
| UplinkSwitch | `uplinkswitch` |
| Autarcho | `autarcho` |
| Kenari | `kenari` |
| Frequency | `frequency` |
| Agnes AI | `agnes` |
| 50X | `fiftyx` |
| Obscurify.ai | `obscurify` |
| ClinePass | `cline-pass` |
| Synthetic | `synthetic` |
| CommandCode | `commandcode` |
| above.dev | `above` |
| Modal | `modal` |
| StepFun (China) | `stepfun` |
| Xiaomi Token Plan (Singapore) | `xiaomi-token-plan-sgp` |
| Pendra | `pendra` |
| GMI Cloud | `gmicloud` |
| SiliconFlow | `siliconflow` |
| SiliconFlow (China) | `siliconflow-cn` |
| Ofox | `ofox` |
| klokintegration.se | `klokintegration` |
| Vercel AI Gateway | `vercel` |
| Inference APIs | `inferenceapis` |
| LongCat | `longcat` |
| RunInfra | `runinfra` |
| CoreWeave | `wandb` |
| Regolo AI | `regolo-ai` |
| Kimi For Coding (kimi.ai) | `kimi-code-plan-global` |
| Umans AI | `umans-ai` |
| Vancine | `vancine` |
| Zro | `zro` |
| Respan | `respan` |
| Helicone | `helicone` |
| xxapi | `xxapi` |
| Unrestricted | `unrestricted` |
| Zhipu AI | `zhipuai` |
| cheapllm.shop | `cheapllm` |
| ModelScope | `modelscope` |
| Lyceum | `lyceum` |
| Mixlayer | `mixlayer` |
| Refuseless | `refuseless` |
| Alibaba | `alibaba` |
| Berget.AI | `berget` |
| Hostinger Router | `hostinger-router` |
| TokenRouter | `tokenrouter` |
| JoinGonka | `joingonka` |
| Impossibl | `impossibl` |
| GitLab Duo | `gitlab` |
| Cortecs | `cortecs` |
| SaladCloud AI Gateway | `salad-cloud` |
| NaN | `nan` |
| GitHub Copilot | `github-copilot` |
| Tencent TokenHub | `tencent-tokenhub` |
| Wallaby | `wallaby` |
| Modular | `modular` |
| HUMAIN | `humain` |
| Morph | `morph` |
| Subconscious | `subconscious` |
| Wafer | `wafer.ai` |
| Bothub | `bothub` |
| Hubris | `hubris` |
| Tenstorrent | `tenstorrent` |
| NeoSmith | `neosmith` |
| Oathbreaker AI | `oathbreaker` |
| Aixy | `aixy` |
| Volcengine Ark Coding Plan | `volcengine-coding-plan` |
| AnonRouter | `anonrouter` |
| CrossModel | `crossmodel` |
| OVHcloud AI Endpoints | `ovhcloud` |
| Alibaba (China) | `alibaba-cn` |
| Sarvam AI | `sarvam` |
| Gisoo | `gisoo` |
| EBCloud | `ebcloud` |
| InferAll | `inferall` |
| Scaleway | `scaleway` |
| Cerebras | `cerebras` |
| OrcaRouter | `orcarouter` |
| AI Power Grid | `aipg` |
| Claudinio | `claudinio` |
| Z.AI Coding Plan | `zai-coding-plan` |
| Inception | `inception` |
| Volcengine Ark | `volcengine` |
| Nebius Token Factory | `nebius` |
| Chutes | `chutes` |
| Xiaomi Token Plan (China) | `xiaomi-token-plan-cn` |
| TrustedRouter | `trustedrouter` |
| LowRouter | `lowrouter` |
| Eden AI | `edenai` |
| Kitani | `kitani` |
| Tokenify | `tokenify` |
| Google | `google` |
| abliteration.ai | `abliteration-ai` |
| AI-ROUTER | `ai-router` |
| GreenPT | `greenpt` |
| Vertex (Anthropic) | `google-vertex-anthropic` |
| Jalapeno Cloud | `jalapeno` |
| RuAPI | `ruapi` |
| TeamoRouter | `teamorouter` |
| 302.AI | `302ai` |
| SubQ | `subq` |
| stepping stone AG | `stepping-stone` |
| SOKKAN Router | `sokkan` |
| SCX.ai | `scx-ai` |
| superbot | `superbot-gg` |
| Kunavo | `kunavo` |
| Anthropic | `anthropic` |
| Inceptron | `inceptron` |
| Alibaba Token Plan (China) | `alibaba-token-plan-cn` |
| Infersia | `infersia` |
| Arcee | `arcee` |
| Teapot Router | `teapot-router` |
| Groq | `groq` |
| Jiekou.AI | `jiekou` |
| Zeldoc | `zeldoc` |
| LithosAI | `lithosai` |
| Echo | `echo` |
| Melious | `melious` |
| DevPass (LLM Gateway) | `llmgateway` |
| SAGG | `sagg` |
| OCI Generative AI | `oci` |
| AIHubMix | `aihubmix` |
| Vispark | `vispark` |
| TokenWatt | `tokenwatt` |
| Token Harbor | `tokenharbor` |
| FrogBot | `frogbot` |
| Vivgrid | `vivgrid` |
| SpaceXSI | `xai` |
| Ollama Cloud | `ollama-cloud` |
| DaoXE | `daoxe` |
| MiniMax Token Plan (minimax.cn) | `minimax-cn-coding-plan` |
| CloudCode.ONE | `cloudcode` |
| Ambient | `ambient` |
| Xiaomi Token Plan (Europe) | `xiaomi-token-plan-ams` |
| DigitalOcean | `digitalocean` |
| Hugging Face | `huggingface` |
| LucidQuery | `lucidquery` |
| ProxyStacks Relay | `proxystacks` |
| engy | `engy` |
| MiniMax (minimax.cn) | `minimax-cn` |
| Moonshot AI (China) | `moonshotai-cn` |
| Tinfoil | `tinfoil` |
| Perplexity Agent | `perplexity-agent` |
| TokenGo | `tokengo` |
| CoralBricks | `coralbricks` |
| Nova | `nova` |
| Merge Gateway | `merge-gateway` |
| Modelis | `modelis` |
| Thinking Machines | `thinkingmachines` |
| Kimchi Inference | `kimchi` |
| Nodecode | `nodecode` |
| Munito AI | `munito` |
| Rayline | `rayline` |
| TensorX | `tensorx` |
| TokenLab | `tokenlab` |
| Tencent Coding Plan (China) | `tencent-coding-plan` |
| STACKIT | `stackit` |
| CloudFerro Sherlock | `cloudferro-sherlock` |
| Bee by HEOSSI | `bee` |
| Amazon Bedrock | `amazon-bedrock` |
| Pareto Inference | `pareto` |
| ai& | `aiand` |
| Venice AI | `venice` |
| Abacus | `abacus` |
| Cloudflare Workers AI | `cloudflare-workers-ai` |
| IO.NET | `io-net` |
| APIKO | `apiko` |
| AI/ML API | `aimlapi` |
| QiHang | `qihang-ai` |
| Upstage | `upstage` |
| SandBase | `sandbase` |
| Synthorai | `synthorai` |
| Zhipu AI Coding Plan | `zhipuai-coding-plan` |
| JZSTOKEN | `jzstoken` |
| Gnani AI | `gnani` |
| Atomic Chat | `atomic-chat` |
| Logits | `logits` |
| BytePlus ModelArk | `byteplus` |
| Umans AI Coding Plan | `umans-ai-coding-plan` |
| CheapestToken | `cheapest-token` |
| Sakana AI | `sakana` |
| Databricks | `databricks` |
| ZenMux | `zenmux` |
| Kilo Gateway | `kilo` |
| OpenRouter | `openrouter` |
| FreeModel | `freemodel` |
| Isoquant | `isoquant` |
| ParalonCloud | `paraloncloud` |
| Hopper | `hopper` |
| Neon | `neon` |
| GraphN | `graphn` |
| Phala | `phala` |
| HPC-AI | `hpc-ai` |
| Snowflake Cortex | `snowflake-cortex` |
| Xiaomi | `xiaomi` |
| Prime Inference | `prime` |
| SCNet Token Plan | `scnet-token-plan` |
| Poe | `poe` |
| LLMTR | `llmtr` |
| Standard Compute | `standardcompute` |
| PrimaLabs | `primalabs` |
| Perplexity | `perplexity` |
| Requesty | `requesty` |
| AKI.IO | `aki-io` |
| Architect Inference | `liquid` |
| SambaNova | `sambanova` |
| D.Run (China) | `drun` |
| Bumo Router | `bumo` |
| Alibaba Token Plan | `alibaba-token-plan` |
| Pareto by Unbiased | `unbiased` |
| Inference Cooperative | `inference-coop` |
| Augure | `augure` |
| Concentrate | `concentrate` |
| UnoRouter | `unorouter` |
| Auriko | `auriko` |
| submodel | `submodel` |
| SparrowCodes | `sparrowcodes` |
| QVAC | `qvac` |
| routing.run | `routing-run` |
| Inferris | `inferris` |
| Novita AI | `novita-ai` |
| LMStudio | `lmstudio` |
| Fortytwo | `fortytwo` |
| Doubleword | `doubleword` |
| Alibaba Coding Plan (China) | `alibaba-coding-plan-cn` |
| cheapaimodel | `cheapaimodel` |
| Charm Hyper | `hyper` |
| ainetcafe | `ainetcafe` |
| Lynkr | `lynkr` |
| Opper | `opper` |
| Deep Infra | `deepinfra` |
| Vertex | `google-vertex` |
| Kosmik Compute | `kosmik` |
| Crusoe | `crusoe` |
| Klavo AI | `klavo` |
| AMD Token Lab (Global) | `amd-tokenlab` |
| Adzuki AI | `adzuki` |
| Outer Labs | `outerlabs` |
| SAP AI Core | `sap-ai-core` |
| Inference | `inference` |
| OpenReason | `openreason` |
| InferX | `inferx` |
| Watt Cloud | `watt` |
| OpenCode Go | `opencode-go` |
| TheRouter | `therouter` |
| KoRouter | `korouter` |
| NanoGPT | `nano-gpt` |
| SenseNova (China) | `sensenova` |
| Confidential AI | `confidential-ai` |
| Entrim | `entrim` |
| MiniMax (minimax.io) | `minimax` |
| Baseten | `baseten` |
| Together AI | `togetherai` |
| Moneo | `moneo` |
| Keln | `keln` |
| Alibaba Coding Plan | `alibaba-coding-plan` |
| IteraCompute | `iteracompute` |
| Cohere | `cohere` |
| evroc | `evroc` |
| nokeep | `nokeep` |
| Privatemode | `privatemode-ai` |
| LLM Gateway | `llmgateway-providers` |
| Azure Cognitive Services | `azure-cognitive-services` |
| NEAR AI Cloud | `nearai` |
| Powerspring | `powerspring` |
| OpenAI | `openai` |
| Hetzner | `hetzner` |
| Munito AI (EU) | `munito-eu` |
| Xpersona | `xpersona` |
| OpenCode | `opencode` |
| MiniMax Token Plan (minimax.io) | `minimax-coding-plan` |
| Boundless | `boundless` |
| Bailing | `bailing` |
| StepFun (Global) | `stepfun-ai` |
| watsonx.ai | `watsonx` |
| Fireworks AI | `fireworks-ai` |
| DotHoosh | `dothoosh` |
| Wally | `wally` |
| meraGPT | `meragpt` |
<!-- PROVIDERS:END -->

## License

MIT
