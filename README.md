# ai-model-prices

[![npm](https://img.shields.io/npm/v/ai-model-prices)](https://www.npmjs.com/package/ai-model-prices)
[![npm downloads](https://img.shields.io/npm/dm/ai-model-prices)](https://www.npmjs.com/package/ai-model-prices)

Pricing data for AI models, typed and kept up to date daily from [models.dev](https://models.dev).

<!-- STATS:START -->
**318 providers · 10290 models · Updated 2026-12-22**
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
| Adaption | `adaption` |
| Cohere | `cohere` |
| Modal | `modal` |
| CommandCode | `commandcode` |
| Modular | `modular` |
| Ambient | `ambient` |
| Regolo AI | `regolo-ai` |
| LithosAI | `lithosai` |
| Ofox | `ofox` |
| Moonshot AI (China) | `moonshotai-cn` |
| AI-ROUTER | `ai-router` |
| meraGPT | `meragpt` |
| Entrim | `entrim` |
| Upstage | `upstage` |
| Fireworks AI | `fireworks-ai` |
| MiniMax Token Plan (minimax.cn) | `minimax-cn-coding-plan` |
| klokintegration.se | `klokintegration` |
| OCI Generative AI | `oci` |
| Inference APIs | `inferenceapis` |
| submodel | `submodel` |
| Reflection | `reflection` |
| Autarcho | `autarcho` |
| Tencent TokenHub | `tencent-tokenhub` |
| NeoSmith | `neosmith` |
| Munito AI | `munito` |
| KoRouter | `korouter` |
| OpenReason | `openreason` |
| Pareto Inference | `pareto` |
| TokenLab | `tokenlab` |
| AI Power Grid | `aipg` |
| Impossibl | `impossibl` |
| Bee by HEOSSI | `bee` |
| Opper | `opper` |
| Fortytwo | `fortytwo` |
| Morph | `morph` |
| APIKO | `apiko` |
| Ollama Cloud | `ollama-cloud` |
| Qiniu | `qiniu-ai` |
| Pareto by Unbiased | `unbiased` |
| Bothub | `bothub` |
| Mallard AI | `mallard` |
| Perplexity Agent | `perplexity-agent` |
| NanoGPT | `nano-gpt` |
| Snowflake Cortex | `snowflake-cortex` |
| Ezkielyna | `ezkielyna` |
| Venice AI | `venice` |
| Keln | `keln` |
| Confidential AI | `confidential-ai` |
| Xiaomi Token Plan (China) | `xiaomi-token-plan-cn` |
| Meta | `meta` |
| Perplexity | `perplexity` |
| cheapllm.shop | `cheapllm` |
| Nova | `nova` |
| IteraCompute | `iteracompute` |
| Unrestricted | `unrestricted` |
| Tenstorrent | `tenstorrent` |
| Zhipu AI Coding Plan | `zhipuai-coding-plan` |
| LowRouter | `lowrouter` |
| Outer Labs | `outerlabs` |
| DeepSeek | `deepseek` |
| Aixy | `aixy` |
| HPC-AI | `hpc-ai` |
| AMD Token Lab (Global) | `amd-tokenlab` |
| Scaleway | `scaleway` |
| Wallaby | `wallaby` |
| 50X | `fiftyx` |
| stepping stone AG | `stepping-stone` |
| LLMTR | `llmtr` |
| Eden AI | `edenai` |
| Synthetic | `synthetic` |
| Umans AI Coding Plan | `umans-ai-coding-plan` |
| Hugging Face | `huggingface` |
| StepFun (China) | `stepfun` |
| SenseNova (China) | `sensenova` |
| InferX | `inferx` |
| Xiaomi Token Plan (Singapore) | `xiaomi-token-plan-sgp` |
| above.dev | `above` |
| TheRouter | `therouter` |
| FreeModel | `freemodel` |
| Zro | `zro` |
| Inferris | `inferris` |
| AKI.IO | `aki-io` |
| Adzuki AI | `adzuki` |
| ZeroGPU | `zerogpu` |
| NaN | `nan` |
| Sarvam AI | `sarvam` |
| evroc | `evroc` |
| Poolside | `poolside` |
| Crusoe | `crusoe` |
| Privatemode | `privatemode-ai` |
| Groq | `groq` |
| SCX.ai | `scx-ai` |
| Phase Router | `phase` |
| Vercel AI Gateway | `vercel` |
| Melious | `melious` |
| Inference Cooperative | `inference-coop` |
| Agnes AI | `agnes` |
| DevPass (LLM Gateway) | `llmgateway` |
| Azure | `azure` |
| Rayline | `rayline` |
| Cerebras | `cerebras` |
| Kitani | `kitani` |
| LucidQuery | `lucidquery` |
| Moark | `moark` |
| Umans AI | `umans-ai` |
| Obscurify.ai | `obscurify` |
| OpenRouter | `openrouter` |
| Moonshot AI | `moonshotai` |
| Merge Gateway | `merge-gateway` |
| engy | `engy` |
| GitLab Duo | `gitlab` |
| IO.NET | `io-net` |
| LLM Gateway | `llmgateway-providers` |
| Gnani AI | `gnani` |
| CoreWeave | `wandb` |
| Subconscious | `subconscious` |
| Jiekou.AI | `jiekou` |
| Berget.AI | `berget` |
| Token Harbor | `tokenharbor` |
| Kimi For Coding (kimi.ai) | `kimi-code-plan-global` |
| STACKIT | `stackit` |
| Kosmik Compute | `kosmik` |
| Alibaba (China) | `alibaba-cn` |
| Huawei Cloud MAAS | `huawei-maas` |
| TensorX | `tensorx` |
| Nodecode | `nodecode` |
| Echo | `echo` |
| Isoquant | `isoquant` |
| Neon | `neon` |
| UplinkSwitch | `uplinkswitch` |
| Alibaba Token Plan (China) | `alibaba-token-plan-cn` |
| Boundless | `boundless` |
| Zhipu AI | `zhipuai` |
| DotHoosh | `dothoosh` |
| Tencent Coding Plan (China) | `tencent-coding-plan` |
| AI/ML API | `aimlapi` |
| Deep Infra | `deepinfra` |
| AbliteratedLLM | `abliteratedllm` |
| Alibaba Token Plan | `alibaba-token-plan` |
| SandBase | `sandbase` |
| ClinePass | `cline-pass` |
| Teapot Router | `teapot-router` |
| Pioneer | `pioneer` |
| NEAR AI Cloud | `nearai` |
| Modelis | `modelis` |
| SambaNova | `sambanova` |
| ainetcafe | `ainetcafe` |
| Nebius Token Factory | `nebius` |
| Synthorai | `synthorai` |
| PrimaLabs | `primalabs` |
| Gisoo | `gisoo` |
| InferAll | `inferall` |
| Charm Hyper | `hyper` |
| GitHub Copilot | `github-copilot` |
| Wally | `wally` |
| Anthropic | `anthropic` |
| Z.AI Coding Plan | `zai-coding-plan` |
| Tokenify | `tokenify` |
| Phala | `phala` |
| Frequency | `frequency` |
| Munito AI (EU) | `munito-eu` |
| Hopper | `hopper` |
| RuAPI | `ruapi` |
| Inference | `inference` |
| Claudinio | `claudinio` |
| SAGG | `sagg` |
| SiliconFlow | `siliconflow` |
| Chutes | `chutes` |
| Arcee | `arcee` |
| Hostinger Router | `hostinger-router` |
| FrogBot | `frogbot` |
| 302.AI | `302ai` |
| Alibaba Coding Plan | `alibaba-coding-plan` |
| Xiaomi Token Plan (Europe) | `xiaomi-token-plan-ams` |
| UncensuredAI | `uncensuredai` |
| Thinking Machines | `thinkingmachines` |
| Alibaba | `alibaba` |
| Prime Inference | `prime` |
| DInference | `dinference` |
| Kunavo | `kunavo` |
| Powerspring | `powerspring` |
| SubQ | `subq` |
| StepFun (Global) | `stepfun-ai` |
| Concentrate | `concentrate` |
| QiHang | `qihang-ai` |
| ai& | `aiand` |
| Vivgrid | `vivgrid` |
| GraphN | `graphn` |
| Zeldoc | `zeldoc` |
| MiniMax Token Plan (minimax.io) | `minimax-coding-plan` |
| Doubleword | `doubleword` |
| OrcaRouter | `orcarouter` |
| CedarLLM | `cedarllm` |
| Cortecs | `cortecs` |
| RunInfra | `runinfra` |
| Abacus | `abacus` |
| TokenGo | `tokengo` |
| Google | `google` |
| EBCloud | `ebcloud` |
| nokeep | `nokeep` |
| Standard Compute | `standardcompute` |
| SparrowCodes | `sparrowcodes` |
| CloudFerro Sherlock | `cloudferro-sherlock` |
| Logits | `logits` |
| Volcengine Ark | `volcengine` |
| Cloudflare Workers AI | `cloudflare-workers-ai` |
| BytePlus ModelArk | `byteplus` |
| CloudCode.ONE | `cloudcode` |
| LMStudio | `lmstudio` |
| routing.run | `routing-run` |
| Lynkr | `lynkr` |
| KUAE Cloud Coding Plan | `kuae-cloud-coding-plan` |
| Alibaba Coding Plan (China) | `alibaba-coding-plan-cn` |
| Databricks | `databricks` |
| UnoRouter | `unorouter` |
| Lyceum | `lyceum` |
| Wafer | `wafer.ai` |
| EmpirioLabs AI | `empiriolabs` |
| Watt Cloud | `watt` |
| Volcengine Ark Coding Plan | `volcengine-coding-plan` |
| Tinfoil | `tinfoil` |
| Pendra | `pendra` |
| QVAC | `qvac` |
| OpenAI | `openai` |
| Respan | `respan` |
| GreenPT | `greenpt` |
| SaladCloud AI Gateway | `salad-cloud` |
| SCNet Token Plan | `scnet-token-plan` |
| Refuseless | `refuseless` |
| Verda | `verda` |
| Vispark | `vispark` |
| CoralBricks | `coralbricks` |
| GMI Cloud | `gmicloud` |
| SiliconFlow (China) | `siliconflow-cn` |
| Jalapeno Cloud | `jalapeno` |
| Bumo Router | `bumo` |
| Azure Cognitive Services | `azure-cognitive-services` |
| FastRouter | `fastrouter` |
| Augure | `augure` |
| Klavo AI | `klavo` |
| cheapaimodel | `cheapaimodel` |
| JZSTOKEN | `jzstoken` |
| TokenWatt | `tokenwatt` |
| D.Run (China) | `drun` |
| MiniMax (minimax.io) | `minimax` |
| Meganova | `meganova` |
| Kenari | `kenari` |
| Atomic Chat | `atomic-chat` |
| Kilo Gateway | `kilo` |
| TeamoRouter | `teamorouter` |
| AMD Token Factory (China) | `amd` |
| ZenMux | `zenmux` |
| MiniMax (minimax.cn) | `minimax-cn` |
| Oathbreaker AI | `oathbreaker` |
| Vancine | `vancine` |
| CrossModel | `crossmodel` |
| Vultr | `vultr` |
| Amazon Bedrock | `amazon-bedrock` |
| TokenRouter | `tokenrouter` |
| Inception | `inception` |
| Novita AI | `novita-ai` |
| xxapi | `xxapi` |
| Xiaomi | `xiaomi` |
| AnonRouter | `anonrouter` |
| LongCat | `longcat` |
| Z.AI | `zai` |
| Infersia | `infersia` |
| Moneo | `moneo` |
| Cloudflare AI Gateway | `cloudflare-ai-gateway` |
| Hubris | `hubris` |
| JoinGonka | `joingonka` |
| Bailing | `bailing` |
| Kimi For Coding (kimi.com) | `kimi-code-plan-cn` |
| Requesty | `requesty` |
| Helicone | `helicone` |
| Nvidia | `nvidia` |
| Runcrate | `runcrate` |
| Together AI | `togetherai` |
| Friendli | `friendli` |
| OpenCode | `opencode` |
| Mistral | `mistral` |
| SAP AI Core | `sap-ai-core` |
| Neuralwatt | `neuralwatt` |
| Baseten | `baseten` |
| watsonx.ai | `watsonx` |
| abliteration.ai | `abliteration-ai` |
| superbot | `superbot-gg` |
| OVHcloud AI Endpoints | `ovhcloud` |
| DaoXE | `daoxe` |
| Kimchi Inference | `kimchi` |
| TrustedRouter | `trustedrouter` |
| SayGM | `saygm` |
| Infer by Flow7 | `infer` |
| Zenifra | `zenifra` |
| Vertex | `google-vertex` |
| Sakana AI | `sakana` |
| SpaceXSI | `xai` |
| Poe | `poe` |
| SOKKAN Router | `sokkan` |
| Vertex (Anthropic) | `google-vertex-anthropic` |
| Tencent Token Plan | `tencent-token-plan` |
| CheapestToken | `cheapest-token` |
| DigitalOcean | `digitalocean` |
| OpenCode Go | `opencode-go` |
| AIGROW | `aigrow` |
| Auriko | `auriko` |
| Architect Inference | `liquid` |
| HUMAIN | `humain` |
| Inceptron | `inceptron` |
| ModelScope | `modelscope` |
| ParalonCloud | `paraloncloud` |
| AIHubMix | `aihubmix` |
| Mixlayer | `mixlayer` |
| Hetzner | `hetzner` |
| Xpersona | `xpersona` |
| ProxyStacks Relay | `proxystacks` |
| Infomaniak | `infomaniak` |
| Inco | `inco` |
<!-- PROVIDERS:END -->

## License

MIT
