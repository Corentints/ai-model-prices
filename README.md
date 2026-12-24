# ai-model-prices

[![npm](https://img.shields.io/npm/v/ai-model-prices)](https://www.npmjs.com/package/ai-model-prices)
[![npm downloads](https://img.shields.io/npm/dm/ai-model-prices)](https://www.npmjs.com/package/ai-model-prices)

Pricing data for AI models, typed and kept up to date daily from [models.dev](https://models.dev).

<!-- STATS:START -->
**318 providers · 10336 models · Updated 2026-12-24**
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
| engy | `engy` |
| Inco | `inco` |
| Regolo AI | `regolo-ai` |
| LithosAI | `lithosai` |
| Umans AI | `umans-ai` |
| TrustedRouter | `trustedrouter` |
| Logits | `logits` |
| OrcaRouter | `orcarouter` |
| Kenari | `kenari` |
| LucidQuery | `lucidquery` |
| IO.NET | `io-net` |
| Helicone | `helicone` |
| NanoGPT | `nano-gpt` |
| Thinking Machines | `thinkingmachines` |
| SAGG | `sagg` |
| DigitalOcean | `digitalocean` |
| Jalapeno Cloud | `jalapeno` |
| Xiaomi Token Plan (Singapore) | `xiaomi-token-plan-sgp` |
| Zenifra | `zenifra` |
| Ollama Cloud | `ollama-cloud` |
| LowRouter | `lowrouter` |
| Berget.AI | `berget` |
| Vispark | `vispark` |
| Hostinger Router | `hostinger-router` |
| OpenAI | `openai` |
| Inceptron | `inceptron` |
| Entrim | `entrim` |
| OpenRouter | `openrouter` |
| SAP AI Core | `sap-ai-core` |
| Bumo Router | `bumo` |
| Oathbreaker AI | `oathbreaker` |
| Kitani | `kitani` |
| Volcengine Ark Coding Plan | `volcengine-coding-plan` |
| Subconscious | `subconscious` |
| Tokenify | `tokenify` |
| Infer by Flow7 | `infer` |
| AnonRouter | `anonrouter` |
| CheapestToken | `cheapest-token` |
| Neuralwatt | `neuralwatt` |
| Umans AI Coding Plan | `umans-ai-coding-plan` |
| Z.AI Coding Plan | `zai-coding-plan` |
| Synthetic | `synthetic` |
| InferAll | `inferall` |
| Groq | `groq` |
| Vancine | `vancine` |
| Fireworks AI | `fireworks-ai` |
| TensorX | `tensorx` |
| Neon | `neon` |
| TokenLab | `tokenlab` |
| Xiaomi Token Plan (China) | `xiaomi-token-plan-cn` |
| Merge Gateway | `merge-gateway` |
| cheapllm.shop | `cheapllm` |
| Synthorai | `synthorai` |
| SCX.ai | `scx-ai` |
| DotHoosh | `dothoosh` |
| Charm Hyper | `hyper` |
| Token Harbor | `tokenharbor` |
| TeamoRouter | `teamorouter` |
| Teapot Router | `teapot-router` |
| MiniMax Token Plan (minimax.cn) | `minimax-cn-coding-plan` |
| SOKKAN Router | `sokkan` |
| Isoquant | `isoquant` |
| Poe | `poe` |
| ParalonCloud | `paraloncloud` |
| Opper | `opper` |
| Auriko | `auriko` |
| Phase Router | `phase` |
| NaN | `nan` |
| SiliconFlow | `siliconflow` |
| Morph | `morph` |
| Perplexity Agent | `perplexity-agent` |
| Vertex (Anthropic) | `google-vertex-anthropic` |
| EmpirioLabs AI | `empiriolabs` |
| Moark | `moark` |
| SCNet Token Plan | `scnet-token-plan` |
| SpaceXSI | `xai` |
| ProxyStacks Relay | `proxystacks` |
| Unrestricted | `unrestricted` |
| OpenReason | `openreason` |
| Pareto Inference | `pareto` |
| Xpersona | `xpersona` |
| Jiekou.AI | `jiekou` |
| Verda | `verda` |
| GraphN | `graphn` |
| Nova | `nova` |
| Adaption | `adaption` |
| Privatemode | `privatemode-ai` |
| Pendra | `pendra` |
| CoreWeave | `wandb` |
| Nebius Token Factory | `nebius` |
| Crusoe | `crusoe` |
| cheapaimodel | `cheapaimodel` |
| CedarLLM | `cedarllm` |
| Hopper | `hopper` |
| watsonx.ai | `watsonx` |
| Novita AI | `novita-ai` |
| Zhipu AI Coding Plan | `zhipuai-coding-plan` |
| OpenCode | `opencode` |
| Inferris | `inferris` |
| GitHub Copilot | `github-copilot` |
| OCI Generative AI | `oci` |
| Cortecs | `cortecs` |
| UplinkSwitch | `uplinkswitch` |
| Inference APIs | `inferenceapis` |
| Vertex | `google-vertex` |
| Keln | `keln` |
| Tencent TokenHub | `tencent-tokenhub` |
| nokeep | `nokeep` |
| SambaNova | `sambanova` |
| Snowflake Cortex | `snowflake-cortex` |
| Obscurify.ai | `obscurify` |
| Vercel AI Gateway | `vercel` |
| AIHubMix | `aihubmix` |
| LLM Gateway | `llmgateway-providers` |
| JoinGonka | `joingonka` |
| Nvidia | `nvidia` |
| Deep Infra | `deepinfra` |
| AI-ROUTER | `ai-router` |
| AI Power Grid | `aipg` |
| Chutes | `chutes` |
| ainetcafe | `ainetcafe` |
| Ezkielyna | `ezkielyna` |
| GMI Cloud | `gmicloud` |
| GitLab Duo | `gitlab` |
| FastRouter | `fastrouter` |
| Scaleway | `scaleway` |
| HUMAIN | `humain` |
| Claudinio | `claudinio` |
| Infersia | `infersia` |
| Wally | `wally` |
| LLMTR | `llmtr` |
| above.dev | `above` |
| Alibaba Coding Plan | `alibaba-coding-plan` |
| Respan | `respan` |
| Pareto by Unbiased | `unbiased` |
| UncensuredAI | `uncensuredai` |
| Hugging Face | `huggingface` |
| PrimaLabs | `primalabs` |
| LMStudio | `lmstudio` |
| MiniMax (minimax.cn) | `minimax-cn` |
| CrossModel | `crossmodel` |
| Inference Cooperative | `inference-coop` |
| Prime Inference | `prime` |
| GreenPT | `greenpt` |
| MiniMax Token Plan (minimax.io) | `minimax-coding-plan` |
| Modal | `modal` |
| Friendli | `friendli` |
| SubQ | `subq` |
| AIGROW | `aigrow` |
| DevPass (LLM Gateway) | `llmgateway` |
| meraGPT | `meragpt` |
| Gisoo | `gisoo` |
| Munito AI | `munito` |
| Wafer | `wafer.ai` |
| Tenstorrent | `tenstorrent` |
| Hetzner | `hetzner` |
| Munito AI (EU) | `munito-eu` |
| TheRouter | `therouter` |
| TokenGo | `tokengo` |
| Mistral | `mistral` |
| StepFun (China) | `stepfun` |
| Poolside | `poolside` |
| ClinePass | `cline-pass` |
| OpenCode Go | `opencode-go` |
| Runcrate | `runcrate` |
| abliteration.ai | `abliteration-ai` |
| HPC-AI | `hpc-ai` |
| FrogBot | `frogbot` |
| APIKO | `apiko` |
| SaladCloud AI Gateway | `salad-cloud` |
| Mallard AI | `mallard` |
| Doubleword | `doubleword` |
| Meta | `meta` |
| Augure | `augure` |
| Alibaba Token Plan | `alibaba-token-plan` |
| Alibaba Coding Plan (China) | `alibaba-coding-plan-cn` |
| Architect Inference | `liquid` |
| Concentrate | `concentrate` |
| DaoXE | `daoxe` |
| Xiaomi | `xiaomi` |
| Sakana AI | `sakana` |
| Powerspring | `powerspring` |
| Standard Compute | `standardcompute` |
| xxapi | `xxapi` |
| AKI.IO | `aki-io` |
| SparrowCodes | `sparrowcodes` |
| RunInfra | `runinfra` |
| Requesty | `requesty` |
| QiHang | `qihang-ai` |
| Modelis | `modelis` |
| Together AI | `togetherai` |
| SayGM | `saygm` |
| NEAR AI Cloud | `nearai` |
| Kunavo | `kunavo` |
| Xiaomi Token Plan (Europe) | `xiaomi-token-plan-ams` |
| AI/ML API | `aimlapi` |
| Qiniu | `qiniu-ai` |
| Abacus | `abacus` |
| 50X | `fiftyx` |
| Zhipu AI | `zhipuai` |
| Inference | `inference` |
| MiniMax (minimax.io) | `minimax` |
| stepping stone AG | `stepping-stone` |
| klokintegration.se | `klokintegration` |
| Outer Labs | `outerlabs` |
| Cohere | `cohere` |
| Watt Cloud | `watt` |
| Frequency | `frequency` |
| Infomaniak | `infomaniak` |
| Ambient | `ambient` |
| Kimchi Inference | `kimchi` |
| Modular | `modular` |
| Huawei Cloud MAAS | `huawei-maas` |
| SiliconFlow (China) | `siliconflow-cn` |
| Tencent Coding Plan (China) | `tencent-coding-plan` |
| Eden AI | `edenai` |
| EBCloud | `ebcloud` |
| Rayline | `rayline` |
| Mixlayer | `mixlayer` |
| Bee by HEOSSI | `bee` |
| Phala | `phala` |
| DeepSeek | `deepseek` |
| Confidential AI | `confidential-ai` |
| Lyceum | `lyceum` |
| Bothub | `bothub` |
| Cerebras | `cerebras` |
| Klavo AI | `klavo` |
| OVHcloud AI Endpoints | `ovhcloud` |
| CoralBricks | `coralbricks` |
| superbot | `superbot-gg` |
| ai& | `aiand` |
| ModelScope | `modelscope` |
| Zeldoc | `zeldoc` |
| Anthropic | `anthropic` |
| SandBase | `sandbase` |
| submodel | `submodel` |
| Baseten | `baseten` |
| DInference | `dinference` |
| Bailing | `bailing` |
| StepFun (Global) | `stepfun-ai` |
| Sarvam AI | `sarvam` |
| ZeroGPU | `zerogpu` |
| Alibaba Token Plan (China) | `alibaba-token-plan-cn` |
| AbliteratedLLM | `abliteratedllm` |
| Lynkr | `lynkr` |
| Cloudflare Workers AI | `cloudflare-workers-ai` |
| Cloudflare AI Gateway | `cloudflare-ai-gateway` |
| Impossibl | `impossibl` |
| Moonshot AI (China) | `moonshotai-cn` |
| evroc | `evroc` |
| Azure Cognitive Services | `azure-cognitive-services` |
| Perplexity | `perplexity` |
| FreeModel | `freemodel` |
| Azure | `azure` |
| Refuseless | `refuseless` |
| Nodecode | `nodecode` |
| InferX | `inferx` |
| Vultr | `vultr` |
| Atomic Chat | `atomic-chat` |
| TokenRouter | `tokenrouter` |
| SenseNova (China) | `sensenova` |
| Volcengine Ark | `volcengine` |
| Melious | `melious` |
| TokenWatt | `tokenwatt` |
| CloudCode.ONE | `cloudcode` |
| Kosmik Compute | `kosmik` |
| D.Run (China) | `drun` |
| IteraCompute | `iteracompute` |
| Arcee | `arcee` |
| NeoSmith | `neosmith` |
| Kimi For Coding (kimi.com) | `kimi-code-plan-cn` |
| Moneo | `moneo` |
| JZSTOKEN | `jzstoken` |
| Venice AI | `venice` |
| Z.AI | `zai` |
| Fortytwo | `fortytwo` |
| STACKIT | `stackit` |
| Kimi For Coding (kimi.ai) | `kimi-code-plan-global` |
| Moonshot AI | `moonshotai` |
| Amazon Bedrock | `amazon-bedrock` |
| AMD Token Lab (Global) | `amd-tokenlab` |
| LongCat | `longcat` |
| 302.AI | `302ai` |
| ZenMux | `zenmux` |
| Kilo Gateway | `kilo` |
| KUAE Cloud Coding Plan | `kuae-cloud-coding-plan` |
| KoRouter | `korouter` |
| UnoRouter | `unorouter` |
| Echo | `echo` |
| Tencent Token Plan | `tencent-token-plan` |
| Zro | `zro` |
| AMD Token Factory (China) | `amd` |
| Reflection | `reflection` |
| routing.run | `routing-run` |
| Hubris | `hubris` |
| Upstage | `upstage` |
| Adzuki AI | `adzuki` |
| RuAPI | `ruapi` |
| Databricks | `databricks` |
| Inception | `inception` |
| Autarcho | `autarcho` |
| Wallaby | `wallaby` |
| CommandCode | `commandcode` |
| Aixy | `aixy` |
| Gnani AI | `gnani` |
| Boundless | `boundless` |
| BytePlus ModelArk | `byteplus` |
| Alibaba | `alibaba` |
| Agnes AI | `agnes` |
| Pioneer | `pioneer` |
| Meganova | `meganova` |
| QVAC | `qvac` |
| CloudFerro Sherlock | `cloudferro-sherlock` |
| Ofox | `ofox` |
| Tinfoil | `tinfoil` |
| Google | `google` |
| Alibaba (China) | `alibaba-cn` |
| Vivgrid | `vivgrid` |
<!-- PROVIDERS:END -->

## License

MIT
