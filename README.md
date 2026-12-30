# ai-model-prices

[![npm](https://img.shields.io/npm/v/ai-model-prices)](https://www.npmjs.com/package/ai-model-prices)
[![npm downloads](https://img.shields.io/npm/dm/ai-model-prices)](https://www.npmjs.com/package/ai-model-prices)

Pricing data for AI models, typed and kept up to date daily from [models.dev](https://models.dev).

<!-- STATS:START -->
**318 providers · 10436 models · Updated 2026-12-30**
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
| Hetzner | `hetzner` |
| MiniMax Token Plan (minimax.cn) | `minimax-cn-coding-plan` |
| Bee by HEOSSI | `bee` |
| Boundless | `boundless` |
| Cohere | `cohere` |
| Xiaomi Token Plan (Singapore) | `xiaomi-token-plan-sgp` |
| Tencent TokenHub | `tencent-tokenhub` |
| Poe | `poe` |
| Meganova | `meganova` |
| Kimi For Coding (kimi.com) | `kimi-code-plan-cn` |
| Vertex (Anthropic) | `google-vertex-anthropic` |
| TheRouter | `therouter` |
| TokenLab | `tokenlab` |
| Umans AI | `umans-ai` |
| Synthorai | `synthorai` |
| Tencent Token Plan | `tencent-token-plan` |
| Moark | `moark` |
| Nodecode | `nodecode` |
| ProxyStacks Relay | `proxystacks` |
| Anthropic | `anthropic` |
| Helicone | `helicone` |
| xxapi | `xxapi` |
| Subconscious | `subconscious` |
| Friendli | `friendli` |
| Eden AI | `edenai` |
| Ollama Cloud | `ollama-cloud` |
| Mistral | `mistral` |
| ModelScope | `modelscope` |
| Alibaba | `alibaba` |
| PrimaLabs | `primalabs` |
| Zhipu AI Coding Plan | `zhipuai-coding-plan` |
| AMD Token Lab (Global) | `amd-tokenlab` |
| Google | `google` |
| Kunavo | `kunavo` |
| ParalonCloud | `paraloncloud` |
| Watt Cloud | `watt` |
| Bumo Router | `bumo` |
| Wally | `wally` |
| Venice AI | `venice` |
| MiniMax (minimax.cn) | `minimax-cn` |
| DigitalOcean | `digitalocean` |
| Alibaba Coding Plan (China) | `alibaba-coding-plan-cn` |
| Xiaomi Token Plan (China) | `xiaomi-token-plan-cn` |
| Infomaniak | `infomaniak` |
| Alibaba Token Plan (China) | `alibaba-token-plan-cn` |
| Bailing | `bailing` |
| LowRouter | `lowrouter` |
| routing.run | `routing-run` |
| JoinGonka | `joingonka` |
| Adzuki AI | `adzuki` |
| Inceptron | `inceptron` |
| AbliteratedLLM | `abliteratedllm` |
| stepping stone AG | `stepping-stone` |
| SaladCloud AI Gateway | `salad-cloud` |
| Upstage | `upstage` |
| superbot | `superbot-gg` |
| Prime Inference | `prime` |
| QVAC | `qvac` |
| Cloudflare Workers AI | `cloudflare-workers-ai` |
| IteraCompute | `iteracompute` |
| TensorX | `tensorx` |
| LLMTR | `llmtr` |
| Perplexity | `perplexity` |
| GitLab Duo | `gitlab` |
| IO.NET | `io-net` |
| NeoSmith | `neosmith` |
| Respan | `respan` |
| Autarcho | `autarcho` |
| Vercel AI Gateway | `vercel` |
| Tencent Coding Plan (China) | `tencent-coding-plan` |
| OpenAI | `openai` |
| Reflection | `reflection` |
| Wallaby | `wallaby` |
| Thinking Machines | `thinkingmachines` |
| AMD Token Factory (China) | `amd` |
| Jalapeno Cloud | `jalapeno` |
| Nova | `nova` |
| Azure Cognitive Services | `azure-cognitive-services` |
| OpenReason | `openreason` |
| DevPass (LLM Gateway) | `llmgateway` |
| GraphN | `graphn` |
| Ofox | `ofox` |
| HPC-AI | `hpc-ai` |
| AI-ROUTER | `ai-router` |
| SandBase | `sandbase` |
| Volcengine Ark | `volcengine` |
| AKI.IO | `aki-io` |
| Unrestricted | `unrestricted` |
| CoralBricks | `coralbricks` |
| TokenGo | `tokengo` |
| Berget.AI | `berget` |
| Keln | `keln` |
| Sakana AI | `sakana` |
| Infer by Flow7 | `infer` |
| Alibaba Token Plan | `alibaba-token-plan` |
| Amazon Bedrock | `amazon-bedrock` |
| LLM Gateway | `llmgateway-providers` |
| Regolo AI | `regolo-ai` |
| Opper | `opper` |
| Charm Hyper | `hyper` |
| UplinkSwitch | `uplinkswitch` |
| ZenMux | `zenmux` |
| SiliconFlow (China) | `siliconflow-cn` |
| SCNet Token Plan | `scnet-token-plan` |
| RunInfra | `runinfra` |
| SubQ | `subq` |
| Xpersona | `xpersona` |
| BytePlus ModelArk | `byteplus` |
| Bothub | `bothub` |
| 302.AI | `302ai` |
| Zhipu AI | `zhipuai` |
| Frequency | `frequency` |
| Munito AI | `munito` |
| Moonshot AI | `moonshotai` |
| Doubleword | `doubleword` |
| SiliconFlow | `siliconflow` |
| abliteration.ai | `abliteration-ai` |
| Inference Cooperative | `inference-coop` |
| Kenari | `kenari` |
| EBCloud | `ebcloud` |
| Novita AI | `novita-ai` |
| Claudinio | `claudinio` |
| Inference | `inference` |
| Alibaba (China) | `alibaba-cn` |
| Poolside | `poolside` |
| NanoGPT | `nano-gpt` |
| RuAPI | `ruapi` |
| Fortytwo | `fortytwo` |
| Crusoe | `crusoe` |
| klokintegration.se | `klokintegration` |
| Inferris | `inferris` |
| Kilo Gateway | `kilo` |
| KoRouter | `korouter` |
| Vancine | `vancine` |
| Ambient | `ambient` |
| Umans AI Coding Plan | `umans-ai-coding-plan` |
| Melious | `melious` |
| SenseNova (China) | `sensenova` |
| Hostinger Router | `hostinger-router` |
| Powerspring | `powerspring` |
| AIHubMix | `aihubmix` |
| DaoXE | `daoxe` |
| FreeModel | `freemodel` |
| Architect Inference | `liquid` |
| InferAll | `inferall` |
| GreenPT | `greenpt` |
| evroc | `evroc` |
| Azure | `azure` |
| LucidQuery | `lucidquery` |
| Z.AI | `zai` |
| Pareto Inference | `pareto` |
| CoreWeave | `wandb` |
| AI Power Grid | `aipg` |
| SpaceXSI | `xai` |
| Baseten | `baseten` |
| Sarvam AI | `sarvam` |
| APIKO | `apiko` |
| Requesty | `requesty` |
| Gnani AI | `gnani` |
| Augure | `augure` |
| SparrowCodes | `sparrowcodes` |
| FrogBot | `frogbot` |
| LithosAI | `lithosai` |
| Mixlayer | `mixlayer` |
| STACKIT | `stackit` |
| Verda | `verda` |
| ai& | `aiand` |
| ZeroGPU | `zerogpu` |
| OpenCode Go | `opencode-go` |
| Scaleway | `scaleway` |
| Entrim | `entrim` |
| OpenRouter | `openrouter` |
| Runcrate | `runcrate` |
| UnoRouter | `unorouter` |
| AI/ML API | `aimlapi` |
| Inference APIs | `inferenceapis` |
| AnonRouter | `anonrouter` |
| Obscurify.ai | `obscurify` |
| DotHoosh | `dothoosh` |
| CloudCode.ONE | `cloudcode` |
| Jiekou.AI | `jiekou` |
| QiHang | `qihang-ai` |
| Wafer | `wafer.ai` |
| SAP AI Core | `sap-ai-core` |
| Auriko | `auriko` |
| Volcengine Ark Coding Plan | `volcengine-coding-plan` |
| Pendra | `pendra` |
| Token Harbor | `tokenharbor` |
| Pioneer | `pioneer` |
| Abacus | `abacus` |
| MiniMax (minimax.io) | `minimax` |
| Echo | `echo` |
| Kimi For Coding (kimi.ai) | `kimi-code-plan-global` |
| Synthetic | `synthetic` |
| Qiniu | `qiniu-ai` |
| Phase Router | `phase` |
| Hubris | `hubris` |
| Logits | `logits` |
| Morph | `morph` |
| Huawei Cloud MAAS | `huawei-maas` |
| nokeep | `nokeep` |
| HUMAIN | `humain` |
| JZSTOKEN | `jzstoken` |
| Inco | `inco` |
| OrcaRouter | `orcarouter` |
| Nebius Token Factory | `nebius` |
| Moneo | `moneo` |
| StepFun (Global) | `stepfun-ai` |
| Atomic Chat | `atomic-chat` |
| cheapaimodel | `cheapaimodel` |
| Klavo AI | `klavo` |
| Tenstorrent | `tenstorrent` |
| SambaNova | `sambanova` |
| CedarLLM | `cedarllm` |
| Snowflake Cortex | `snowflake-cortex` |
| Ezkielyna | `ezkielyna` |
| Deep Infra | `deepinfra` |
| Neuralwatt | `neuralwatt` |
| ainetcafe | `ainetcafe` |
| engy | `engy` |
| CloudFerro Sherlock | `cloudferro-sherlock` |
| Kitani | `kitani` |
| meraGPT | `meragpt` |
| Groq | `groq` |
| NEAR AI Cloud | `nearai` |
| Mallard AI | `mallard` |
| Aixy | `aixy` |
| Oathbreaker AI | `oathbreaker` |
| Hopper | `hopper` |
| DInference | `dinference` |
| Lyceum | `lyceum` |
| OVHcloud AI Endpoints | `ovhcloud` |
| Munito AI (EU) | `munito-eu` |
| Merge Gateway | `merge-gateway` |
| above.dev | `above` |
| GitHub Copilot | `github-copilot` |
| Perplexity Agent | `perplexity-agent` |
| Nvidia | `nvidia` |
| SAGG | `sagg` |
| KUAE Cloud Coding Plan | `kuae-cloud-coding-plan` |
| Databricks | `databricks` |
| DeepSeek | `deepseek` |
| Concentrate | `concentrate` |
| Neon | `neon` |
| NaN | `nan` |
| Gisoo | `gisoo` |
| Modular | `modular` |
| Together AI | `togetherai` |
| Chutes | `chutes` |
| OCI Generative AI | `oci` |
| CheapestToken | `cheapest-token` |
| Privatemode | `privatemode-ai` |
| Moonshot AI (China) | `moonshotai-cn` |
| Xiaomi Token Plan (Europe) | `xiaomi-token-plan-ams` |
| Lynkr | `lynkr` |
| Kosmik Compute | `kosmik` |
| GMI Cloud | `gmicloud` |
| OpenCode | `opencode` |
| Confidential AI | `confidential-ai` |
| Xiaomi | `xiaomi` |
| Zenifra | `zenifra` |
| InferX | `inferx` |
| Pareto by Unbiased | `unbiased` |
| Teapot Router | `teapot-router` |
| Fireworks AI | `fireworks-ai` |
| Arcee | `arcee` |
| MiniMax Token Plan (minimax.io) | `minimax-coding-plan` |
| Rayline | `rayline` |
| Cloudflare AI Gateway | `cloudflare-ai-gateway` |
| submodel | `submodel` |
| Modelis | `modelis` |
| Z.AI Coding Plan | `zai-coding-plan` |
| Zro | `zro` |
| cheapllm.shop | `cheapllm` |
| CommandCode | `commandcode` |
| FastRouter | `fastrouter` |
| D.Run (China) | `drun` |
| Adaption | `adaption` |
| Tokenify | `tokenify` |
| TrustedRouter | `trustedrouter` |
| Agnes AI | `agnes` |
| Vertex | `google-vertex` |
| Vivgrid | `vivgrid` |
| SOKKAN Router | `sokkan` |
| Vispark | `vispark` |
| Impossibl | `impossibl` |
| Standard Compute | `standardcompute` |
| Isoquant | `isoquant` |
| watsonx.ai | `watsonx` |
| UncensuredAI | `uncensuredai` |
| Phala | `phala` |
| AIGROW | `aigrow` |
| 50X | `fiftyx` |
| Tinfoil | `tinfoil` |
| TokenWatt | `tokenwatt` |
| TeamoRouter | `teamorouter` |
| Cerebras | `cerebras` |
| LongCat | `longcat` |
| StepFun (China) | `stepfun` |
| LMStudio | `lmstudio` |
| Meta | `meta` |
| Inception | `inception` |
| Alibaba Coding Plan | `alibaba-coding-plan` |
| CrossModel | `crossmodel` |
| Cortecs | `cortecs` |
| Zeldoc | `zeldoc` |
| TokenRouter | `tokenrouter` |
| SayGM | `saygm` |
| Outer Labs | `outerlabs` |
| Modal | `modal` |
| Refuseless | `refuseless` |
| SCX.ai | `scx-ai` |
| Infersia | `infersia` |
| ClinePass | `cline-pass` |
| Kimchi Inference | `kimchi` |
| Vultr | `vultr` |
| Hugging Face | `huggingface` |
| EmpirioLabs AI | `empiriolabs` |
<!-- PROVIDERS:END -->

## License

MIT
