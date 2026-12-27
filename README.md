# ai-model-prices

[![npm](https://img.shields.io/npm/v/ai-model-prices)](https://www.npmjs.com/package/ai-model-prices)
[![npm downloads](https://img.shields.io/npm/dm/ai-model-prices)](https://www.npmjs.com/package/ai-model-prices)

Pricing data for AI models, typed and kept up to date daily from [models.dev](https://models.dev).

<!-- STATS:START -->
**318 providers · 10421 models · Updated 2026-12-27**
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
| evroc | `evroc` |
| DeepSeek | `deepseek` |
| ClinePass | `cline-pass` |
| ParalonCloud | `paraloncloud` |
| Hostinger Router | `hostinger-router` |
| InferAll | `inferall` |
| Qiniu | `qiniu-ai` |
| Munito AI | `munito` |
| Kimi For Coding (kimi.ai) | `kimi-code-plan-global` |
| above.dev | `above` |
| Z.AI Coding Plan | `zai-coding-plan` |
| Gisoo | `gisoo` |
| MiniMax Token Plan (minimax.cn) | `minimax-cn-coding-plan` |
| ZenMux | `zenmux` |
| Zhipu AI Coding Plan | `zhipuai-coding-plan` |
| AI Power Grid | `aipg` |
| Nova | `nova` |
| Modelis | `modelis` |
| Powerspring | `powerspring` |
| DevPass (LLM Gateway) | `llmgateway` |
| Isoquant | `isoquant` |
| Gnani AI | `gnani` |
| Jalapeno Cloud | `jalapeno` |
| GraphN | `graphn` |
| Hubris | `hubris` |
| ZeroGPU | `zerogpu` |
| SayGM | `saygm` |
| AnonRouter | `anonrouter` |
| UplinkSwitch | `uplinkswitch` |
| Nvidia | `nvidia` |
| Lyceum | `lyceum` |
| TrustedRouter | `trustedrouter` |
| Arcee | `arcee` |
| Fireworks AI | `fireworks-ai` |
| Ofox | `ofox` |
| Vultr | `vultr` |
| Upstage | `upstage` |
| Inference Cooperative | `inference-coop` |
| FastRouter | `fastrouter` |
| Tencent Coding Plan (China) | `tencent-coding-plan` |
| Infer by Flow7 | `infer` |
| Xiaomi | `xiaomi` |
| HUMAIN | `humain` |
| Outer Labs | `outerlabs` |
| Azure Cognitive Services | `azure-cognitive-services` |
| ai& | `aiand` |
| NaN | `nan` |
| Abacus | `abacus` |
| CloudFerro Sherlock | `cloudferro-sherlock` |
| D.Run (China) | `drun` |
| LucidQuery | `lucidquery` |
| OpenReason | `openreason` |
| GMI Cloud | `gmicloud` |
| TensorX | `tensorx` |
| Opper | `opper` |
| TeamoRouter | `teamorouter` |
| OVHcloud AI Endpoints | `ovhcloud` |
| Scaleway | `scaleway` |
| Aixy | `aixy` |
| LMStudio | `lmstudio` |
| Azure | `azure` |
| Moonshot AI (China) | `moonshotai-cn` |
| Requesty | `requesty` |
| Wafer | `wafer.ai` |
| LLMTR | `llmtr` |
| CrossModel | `crossmodel` |
| Boundless | `boundless` |
| TokenLab | `tokenlab` |
| GreenPT | `greenpt` |
| Bailing | `bailing` |
| meraGPT | `meragpt` |
| TokenWatt | `tokenwatt` |
| Phase Router | `phase` |
| OrcaRouter | `orcarouter` |
| Moneo | `moneo` |
| Cerebras | `cerebras` |
| Friendli | `friendli` |
| Ezkielyna | `ezkielyna` |
| IteraCompute | `iteracompute` |
| Morph | `morph` |
| Helicone | `helicone` |
| AIHubMix | `aihubmix` |
| Rayline | `rayline` |
| GitLab Duo | `gitlab` |
| Augure | `augure` |
| Vispark | `vispark` |
| Wallaby | `wallaby` |
| Cohere | `cohere` |
| nokeep | `nokeep` |
| Kitani | `kitani` |
| Xiaomi Token Plan (Singapore) | `xiaomi-token-plan-sgp` |
| LLM Gateway | `llmgateway-providers` |
| stepping stone AG | `stepping-stone` |
| Privatemode | `privatemode-ai` |
| Synthorai | `synthorai` |
| Perplexity Agent | `perplexity-agent` |
| Pendra | `pendra` |
| Merge Gateway | `merge-gateway` |
| KUAE Cloud Coding Plan | `kuae-cloud-coding-plan` |
| Umans AI Coding Plan | `umans-ai-coding-plan` |
| Google | `google` |
| Echo | `echo` |
| Together AI | `togetherai` |
| CommandCode | `commandcode` |
| QVAC | `qvac` |
| SubQ | `subq` |
| Adaption | `adaption` |
| Deep Infra | `deepinfra` |
| OCI Generative AI | `oci` |
| MiniMax (minimax.cn) | `minimax-cn` |
| routing.run | `routing-run` |
| Auriko | `auriko` |
| Watt Cloud | `watt` |
| ainetcafe | `ainetcafe` |
| Kilo Gateway | `kilo` |
| AKI.IO | `aki-io` |
| Volcengine Ark | `volcengine` |
| Vertex | `google-vertex` |
| 50X | `fiftyx` |
| Adzuki AI | `adzuki` |
| AI/ML API | `aimlapi` |
| Moonshot AI | `moonshotai` |
| xxapi | `xxapi` |
| PrimaLabs | `primalabs` |
| Reflection | `reflection` |
| SAP AI Core | `sap-ai-core` |
| Nebius Token Factory | `nebius` |
| Claudinio | `claudinio` |
| Teapot Router | `teapot-router` |
| OpenCode Go | `opencode-go` |
| ProxyStacks Relay | `proxystacks` |
| engy | `engy` |
| MiniMax Token Plan (minimax.io) | `minimax-coding-plan` |
| Infersia | `infersia` |
| Verda | `verda` |
| cheapllm.shop | `cheapllm` |
| Mallard AI | `mallard` |
| RunInfra | `runinfra` |
| Alibaba Coding Plan (China) | `alibaba-coding-plan-cn` |
| Modular | `modular` |
| NeoSmith | `neosmith` |
| SandBase | `sandbase` |
| Subconscious | `subconscious` |
| Poolside | `poolside` |
| NanoGPT | `nano-gpt` |
| Entrim | `entrim` |
| CedarLLM | `cedarllm` |
| Token Harbor | `tokenharbor` |
| SaladCloud AI Gateway | `salad-cloud` |
| Xiaomi Token Plan (Europe) | `xiaomi-token-plan-ams` |
| watsonx.ai | `watsonx` |
| Alibaba | `alibaba` |
| Xpersona | `xpersona` |
| Vercel AI Gateway | `vercel` |
| LowRouter | `lowrouter` |
| CoralBricks | `coralbricks` |
| FrogBot | `frogbot` |
| Alibaba Token Plan (China) | `alibaba-token-plan-cn` |
| SAGG | `sagg` |
| SiliconFlow | `siliconflow` |
| SiliconFlow (China) | `siliconflow-cn` |
| Vancine | `vancine` |
| Unrestricted | `unrestricted` |
| Mixlayer | `mixlayer` |
| Cloudflare AI Gateway | `cloudflare-ai-gateway` |
| TokenRouter | `tokenrouter` |
| Berget.AI | `berget` |
| Cortecs | `cortecs` |
| SCX.ai | `scx-ai` |
| abliteration.ai | `abliteration-ai` |
| KoRouter | `korouter` |
| superbot | `superbot-gg` |
| EBCloud | `ebcloud` |
| UnoRouter | `unorouter` |
| Inception | `inception` |
| StepFun (Global) | `stepfun-ai` |
| Kimchi Inference | `kimchi` |
| Alibaba (China) | `alibaba-cn` |
| Melious | `melious` |
| Inco | `inco` |
| Kunavo | `kunavo` |
| Bothub | `bothub` |
| OpenAI | `openai` |
| Ollama Cloud | `ollama-cloud` |
| Huawei Cloud MAAS | `huawei-maas` |
| Impossibl | `impossibl` |
| Hetzner | `hetzner` |
| Pareto Inference | `pareto` |
| BytePlus ModelArk | `byteplus` |
| Autarcho | `autarcho` |
| LithosAI | `lithosai` |
| Frequency | `frequency` |
| Inferris | `inferris` |
| AI-ROUTER | `ai-router` |
| OpenRouter | `openrouter` |
| Infomaniak | `infomaniak` |
| Hugging Face | `huggingface` |
| Sakana AI | `sakana` |
| Nodecode | `nodecode` |
| Eden AI | `edenai` |
| Regolo AI | `regolo-ai` |
| SpaceXSI | `xai` |
| Venice AI | `venice` |
| Pioneer | `pioneer` |
| Moark | `moark` |
| Standard Compute | `standardcompute` |
| Keln | `keln` |
| OpenCode | `opencode` |
| SCNet Token Plan | `scnet-token-plan` |
| Zhipu AI | `zhipuai` |
| Novita AI | `novita-ai` |
| Zeldoc | `zeldoc` |
| SOKKAN Router | `sokkan` |
| CheapestToken | `cheapest-token` |
| JZSTOKEN | `jzstoken` |
| Refuseless | `refuseless` |
| Z.AI | `zai` |
| SparrowCodes | `sparrowcodes` |
| Phala | `phala` |
| Zenifra | `zenifra` |
| StepFun (China) | `stepfun` |
| CoreWeave | `wandb` |
| InferX | `inferx` |
| Sarvam AI | `sarvam` |
| Oathbreaker AI | `oathbreaker` |
| DaoXE | `daoxe` |
| Fortytwo | `fortytwo` |
| Jiekou.AI | `jiekou` |
| Wally | `wally` |
| Agnes AI | `agnes` |
| Runcrate | `runcrate` |
| STACKIT | `stackit` |
| DInference | `dinference` |
| Zro | `zro` |
| Tencent Token Plan | `tencent-token-plan` |
| Xiaomi Token Plan (China) | `xiaomi-token-plan-cn` |
| Chutes | `chutes` |
| Snowflake Cortex | `snowflake-cortex` |
| AIGROW | `aigrow` |
| TheRouter | `therouter` |
| Prime Inference | `prime` |
| Kimi For Coding (kimi.com) | `kimi-code-plan-cn` |
| Neuralwatt | `neuralwatt` |
| SenseNova (China) | `sensenova` |
| Ambient | `ambient` |
| TokenGo | `tokengo` |
| Obscurify.ai | `obscurify` |
| Inference APIs | `inferenceapis` |
| APIKO | `apiko` |
| Tenstorrent | `tenstorrent` |
| Tinfoil | `tinfoil` |
| Pareto by Unbiased | `unbiased` |
| Doubleword | `doubleword` |
| Kosmik Compute | `kosmik` |
| Groq | `groq` |
| DigitalOcean | `digitalocean` |
| Vertex (Anthropic) | `google-vertex-anthropic` |
| JoinGonka | `joingonka` |
| Volcengine Ark Coding Plan | `volcengine-coding-plan` |
| Perplexity | `perplexity` |
| Charm Hyper | `hyper` |
| UncensuredAI | `uncensuredai` |
| Munito AI (EU) | `munito-eu` |
| Mistral | `mistral` |
| AbliteratedLLM | `abliteratedllm` |
| Cloudflare Workers AI | `cloudflare-workers-ai` |
| Vivgrid | `vivgrid` |
| RuAPI | `ruapi` |
| Hopper | `hopper` |
| GitHub Copilot | `github-copilot` |
| Amazon Bedrock | `amazon-bedrock` |
| Crusoe | `crusoe` |
| Meta | `meta` |
| Inceptron | `inceptron` |
| EmpirioLabs AI | `empiriolabs` |
| Atomic Chat | `atomic-chat` |
| Anthropic | `anthropic` |
| AMD Token Factory (China) | `amd` |
| Concentrate | `concentrate` |
| Databricks | `databricks` |
| AMD Token Lab (Global) | `amd-tokenlab` |
| DotHoosh | `dothoosh` |
| Bumo Router | `bumo` |
| FreeModel | `freemodel` |
| Tokenify | `tokenify` |
| 302.AI | `302ai` |
| Synthetic | `synthetic` |
| HPC-AI | `hpc-ai` |
| Neon | `neon` |
| ModelScope | `modelscope` |
| Bee by HEOSSI | `bee` |
| Poe | `poe` |
| SambaNova | `sambanova` |
| cheapaimodel | `cheapaimodel` |
| Baseten | `baseten` |
| Klavo AI | `klavo` |
| Inference | `inference` |
| NEAR AI Cloud | `nearai` |
| Logits | `logits` |
| Alibaba Token Plan | `alibaba-token-plan` |
| QiHang | `qihang-ai` |
| Modal | `modal` |
| Respan | `respan` |
| MiniMax (minimax.io) | `minimax` |
| Alibaba Coding Plan | `alibaba-coding-plan` |
| Architect Inference | `liquid` |
| Meganova | `meganova` |
| Kenari | `kenari` |
| Umans AI | `umans-ai` |
| LongCat | `longcat` |
| submodel | `submodel` |
| klokintegration.se | `klokintegration` |
| CloudCode.ONE | `cloudcode` |
| Tencent TokenHub | `tencent-tokenhub` |
| Lynkr | `lynkr` |
| Confidential AI | `confidential-ai` |
| Thinking Machines | `thinkingmachines` |
| IO.NET | `io-net` |
<!-- PROVIDERS:END -->

## License

MIT
