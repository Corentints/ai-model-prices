# ai-model-prices

[![npm](https://img.shields.io/npm/v/ai-model-prices)](https://www.npmjs.com/package/ai-model-prices)
[![npm downloads](https://img.shields.io/npm/dm/ai-model-prices)](https://www.npmjs.com/package/ai-model-prices)

Pricing data for AI models, typed and kept up to date daily from [models.dev](https://models.dev).

<!-- STATS:START -->
**318 providers · 10316 models · Updated 2026-12-23**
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
| IteraCompute | `iteracompute` |
| Regolo AI | `regolo-ai` |
| Cohere | `cohere` |
| NanoGPT | `nano-gpt` |
| StepFun (China) | `stepfun` |
| Gnani AI | `gnani` |
| Umans AI | `umans-ai` |
| DeepSeek | `deepseek` |
| SCNet Token Plan | `scnet-token-plan` |
| AIHubMix | `aihubmix` |
| Sarvam AI | `sarvam` |
| Isoquant | `isoquant` |
| Amazon Bedrock | `amazon-bedrock` |
| AnonRouter | `anonrouter` |
| Scaleway | `scaleway` |
| MiniMax Token Plan (minimax.cn) | `minimax-cn-coding-plan` |
| Kimi For Coding (kimi.com) | `kimi-code-plan-cn` |
| SCX.ai | `scx-ai` |
| OrcaRouter | `orcarouter` |
| Helicone | `helicone` |
| Bee by HEOSSI | `bee` |
| Inception | `inception` |
| Poe | `poe` |
| 50X | `fiftyx` |
| Reflection | `reflection` |
| AIGROW | `aigrow` |
| Jalapeno Cloud | `jalapeno` |
| Azure | `azure` |
| Subconscious | `subconscious` |
| Bumo Router | `bumo` |
| Verda | `verda` |
| Inco | `inco` |
| Charm Hyper | `hyper` |
| Xiaomi | `xiaomi` |
| Eden AI | `edenai` |
| Vispark | `vispark` |
| superbot | `superbot-gg` |
| Bothub | `bothub` |
| ModelScope | `modelscope` |
| Outer Labs | `outerlabs` |
| Vertex | `google-vertex` |
| Nvidia | `nvidia` |
| Kimchi Inference | `kimchi` |
| Poolside | `poolside` |
| AMD Token Lab (Global) | `amd-tokenlab` |
| abliteration.ai | `abliteration-ai` |
| Mixlayer | `mixlayer` |
| SambaNova | `sambanova` |
| Respan | `respan` |
| Keln | `keln` |
| Modular | `modular` |
| Munito AI (EU) | `munito-eu` |
| Impossibl | `impossibl` |
| AbliteratedLLM | `abliteratedllm` |
| Neuralwatt | `neuralwatt` |
| DotHoosh | `dothoosh` |
| Requesty | `requesty` |
| Umans AI Coding Plan | `umans-ai-coding-plan` |
| RuAPI | `ruapi` |
| ZenMux | `zenmux` |
| JoinGonka | `joingonka` |
| Xiaomi Token Plan (Singapore) | `xiaomi-token-plan-sgp` |
| SandBase | `sandbase` |
| Alibaba (China) | `alibaba-cn` |
| Refuseless | `refuseless` |
| HUMAIN | `humain` |
| Inceptron | `inceptron` |
| Vultr | `vultr` |
| Pareto by Unbiased | `unbiased` |
| Entrim | `entrim` |
| Watt Cloud | `watt` |
| Tencent Token Plan | `tencent-token-plan` |
| Xiaomi Token Plan (Europe) | `xiaomi-token-plan-ams` |
| EBCloud | `ebcloud` |
| CedarLLM | `cedarllm` |
| AI Power Grid | `aipg` |
| Phase Router | `phase` |
| Neon | `neon` |
| Adzuki AI | `adzuki` |
| Mistral | `mistral` |
| Cerebras | `cerebras` |
| LongCat | `longcat` |
| Moneo | `moneo` |
| Azure Cognitive Services | `azure-cognitive-services` |
| Pendra | `pendra` |
| Zeldoc | `zeldoc` |
| UnoRouter | `unorouter` |
| Bailing | `bailing` |
| Lyceum | `lyceum` |
| Hostinger Router | `hostinger-router` |
| LLM Gateway | `llmgateway-providers` |
| Moonshot AI | `moonshotai` |
| klokintegration.se | `klokintegration` |
| LowRouter | `lowrouter` |
| Architect Inference | `liquid` |
| meraGPT | `meragpt` |
| nokeep | `nokeep` |
| AI-ROUTER | `ai-router` |
| stepping stone AG | `stepping-stone` |
| APIKO | `apiko` |
| Claudinio | `claudinio` |
| RunInfra | `runinfra` |
| GreenPT | `greenpt` |
| Ollama Cloud | `ollama-cloud` |
| InferX | `inferx` |
| NEAR AI Cloud | `nearai` |
| Adaption | `adaption` |
| watsonx.ai | `watsonx` |
| Gisoo | `gisoo` |
| GitLab Duo | `gitlab` |
| LMStudio | `lmstudio` |
| Moonshot AI (China) | `moonshotai-cn` |
| FastRouter | `fastrouter` |
| Pareto Inference | `pareto` |
| SiliconFlow | `siliconflow` |
| Qiniu | `qiniu-ai` |
| Inferris | `inferris` |
| QiHang | `qihang-ai` |
| Unrestricted | `unrestricted` |
| Synthetic | `synthetic` |
| CommandCode | `commandcode` |
| TokenGo | `tokengo` |
| Meta | `meta` |
| ai& | `aiand` |
| MiniMax (minimax.cn) | `minimax-cn` |
| Hetzner | `hetzner` |
| DInference | `dinference` |
| Venice AI | `venice` |
| TeamoRouter | `teamorouter` |
| ProxyStacks Relay | `proxystacks` |
| CoralBricks | `coralbricks` |
| IO.NET | `io-net` |
| Thinking Machines | `thinkingmachines` |
| Mallard AI | `mallard` |
| Zenifra | `zenifra` |
| OpenRouter | `openrouter` |
| Alibaba Coding Plan | `alibaba-coding-plan` |
| Modelis | `modelis` |
| TensorX | `tensorx` |
| CoreWeave | `wandb` |
| UplinkSwitch | `uplinkswitch` |
| OpenReason | `openreason` |
| Ofox | `ofox` |
| Token Harbor | `tokenharbor` |
| Jiekou.AI | `jiekou` |
| Tenstorrent | `tenstorrent` |
| MiniMax (minimax.io) | `minimax` |
| Logits | `logits` |
| Hugging Face | `huggingface` |
| AMD Token Factory (China) | `amd` |
| Xpersona | `xpersona` |
| Perplexity | `perplexity` |
| JZSTOKEN | `jzstoken` |
| Tencent Coding Plan (China) | `tencent-coding-plan` |
| GMI Cloud | `gmicloud` |
| Aixy | `aixy` |
| 302.AI | `302ai` |
| Crusoe | `crusoe` |
| D.Run (China) | `drun` |
| Google | `google` |
| Lynkr | `lynkr` |
| FrogBot | `frogbot` |
| SOKKAN Router | `sokkan` |
| Teapot Router | `teapot-router` |
| ainetcafe | `ainetcafe` |
| Autarcho | `autarcho` |
| NaN | `nan` |
| Hubris | `hubris` |
| OpenCode | `opencode` |
| Oathbreaker AI | `oathbreaker` |
| Kilo Gateway | `kilo` |
| Deep Infra | `deepinfra` |
| Munito AI | `munito` |
| Baseten | `baseten` |
| MiniMax Token Plan (minimax.io) | `minimax-coding-plan` |
| Augure | `augure` |
| Frequency | `frequency` |
| Inference Cooperative | `inference-coop` |
| Inference | `inference` |
| Boundless | `boundless` |
| Rayline | `rayline` |
| Anthropic | `anthropic` |
| SaladCloud AI Gateway | `salad-cloud` |
| TokenWatt | `tokenwatt` |
| Kimi For Coding (kimi.ai) | `kimi-code-plan-global` |
| Zro | `zro` |
| QVAC | `qvac` |
| Berget.AI | `berget` |
| CloudFerro Sherlock | `cloudferro-sherlock` |
| Confidential AI | `confidential-ai` |
| Meganova | `meganova` |
| Echo | `echo` |
| Infer by Flow7 | `infer` |
| Prime Inference | `prime` |
| TokenLab | `tokenlab` |
| KoRouter | `korouter` |
| Synthorai | `synthorai` |
| above.dev | `above` |
| Morph | `morph` |
| SAP AI Core | `sap-ai-core` |
| SubQ | `subq` |
| Auriko | `auriko` |
| CloudCode.ONE | `cloudcode` |
| Fireworks AI | `fireworks-ai` |
| Cloudflare AI Gateway | `cloudflare-ai-gateway` |
| Friendli | `friendli` |
| ClinePass | `cline-pass` |
| Infomaniak | `infomaniak` |
| DigitalOcean | `digitalocean` |
| Sakana AI | `sakana` |
| Cortecs | `cortecs` |
| ParalonCloud | `paraloncloud` |
| LithosAI | `lithosai` |
| DaoXE | `daoxe` |
| Phala | `phala` |
| Kunavo | `kunavo` |
| Fortytwo | `fortytwo` |
| HPC-AI | `hpc-ai` |
| FreeModel | `freemodel` |
| Databricks | `databricks` |
| SpaceXSI | `xai` |
| Moark | `moark` |
| Nebius Token Factory | `nebius` |
| Alibaba | `alibaba` |
| GraphN | `graphn` |
| TheRouter | `therouter` |
| Perplexity Agent | `perplexity-agent` |
| PrimaLabs | `primalabs` |
| cheapaimodel | `cheapaimodel` |
| Chutes | `chutes` |
| Tinfoil | `tinfoil` |
| KUAE Cloud Coding Plan | `kuae-cloud-coding-plan` |
| UncensuredAI | `uncensuredai` |
| Ezkielyna | `ezkielyna` |
| OpenCode Go | `opencode-go` |
| Vertex (Anthropic) | `google-vertex-anthropic` |
| Zhipu AI Coding Plan | `zhipuai-coding-plan` |
| AKI.IO | `aki-io` |
| Volcengine Ark Coding Plan | `volcengine-coding-plan` |
| Standard Compute | `standardcompute` |
| Cloudflare Workers AI | `cloudflare-workers-ai` |
| Infersia | `infersia` |
| Modal | `modal` |
| Wallaby | `wallaby` |
| Xiaomi Token Plan (China) | `xiaomi-token-plan-cn` |
| Wally | `wally` |
| Wafer | `wafer.ai` |
| STACKIT | `stackit` |
| TrustedRouter | `trustedrouter` |
| Upstage | `upstage` |
| Inference APIs | `inferenceapis` |
| Alibaba Token Plan (China) | `alibaba-token-plan-cn` |
| engy | `engy` |
| Melious | `melious` |
| Groq | `groq` |
| Vercel AI Gateway | `vercel` |
| Vivgrid | `vivgrid` |
| Kenari | `kenari` |
| Abacus | `abacus` |
| Z.AI Coding Plan | `zai-coding-plan` |
| AI/ML API | `aimlapi` |
| Arcee | `arcee` |
| Merge Gateway | `merge-gateway` |
| Pioneer | `pioneer` |
| xxapi | `xxapi` |
| Kitani | `kitani` |
| SiliconFlow (China) | `siliconflow-cn` |
| Tencent TokenHub | `tencent-tokenhub` |
| SayGM | `saygm` |
| Vancine | `vancine` |
| SenseNova (China) | `sensenova` |
| Z.AI | `zai` |
| Alibaba Coding Plan (China) | `alibaba-coding-plan-cn` |
| Nova | `nova` |
| ZeroGPU | `zerogpu` |
| InferAll | `inferall` |
| Snowflake Cortex | `snowflake-cortex` |
| Runcrate | `runcrate` |
| Alibaba Token Plan | `alibaba-token-plan` |
| SAGG | `sagg` |
| Volcengine Ark | `volcengine` |
| TokenRouter | `tokenrouter` |
| DevPass (LLM Gateway) | `llmgateway` |
| CrossModel | `crossmodel` |
| OVHcloud AI Endpoints | `ovhcloud` |
| Kosmik Compute | `kosmik` |
| Doubleword | `doubleword` |
| LLMTR | `llmtr` |
| Novita AI | `novita-ai` |
| Powerspring | `powerspring` |
| Privatemode | `privatemode-ai` |
| GitHub Copilot | `github-copilot` |
| Zhipu AI | `zhipuai` |
| Huawei Cloud MAAS | `huawei-maas` |
| EmpirioLabs AI | `empiriolabs` |
| routing.run | `routing-run` |
| Atomic Chat | `atomic-chat` |
| SparrowCodes | `sparrowcodes` |
| StepFun (Global) | `stepfun-ai` |
| cheapllm.shop | `cheapllm` |
| evroc | `evroc` |
| BytePlus ModelArk | `byteplus` |
| Concentrate | `concentrate` |
| Together AI | `togetherai` |
| OCI Generative AI | `oci` |
| Ambient | `ambient` |
| CheapestToken | `cheapest-token` |
| Opper | `opper` |
| Nodecode | `nodecode` |
| Obscurify.ai | `obscurify` |
| Tokenify | `tokenify` |
| OpenAI | `openai` |
| Agnes AI | `agnes` |
| LucidQuery | `lucidquery` |
| Hopper | `hopper` |
| Klavo AI | `klavo` |
| submodel | `submodel` |
| NeoSmith | `neosmith` |
<!-- PROVIDERS:END -->

## License

MIT
