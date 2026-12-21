# ai-model-prices

[![npm](https://img.shields.io/npm/v/ai-model-prices)](https://www.npmjs.com/package/ai-model-prices)
[![npm downloads](https://img.shields.io/npm/dm/ai-model-prices)](https://www.npmjs.com/package/ai-model-prices)

Pricing data for AI models, typed and kept up to date daily from [models.dev](https://models.dev).

<!-- STATS:START -->
**318 providers · 10180 models · Updated 2026-12-21**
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
| Tenstorrent | `tenstorrent` |
| Z.AI Coding Plan | `zai-coding-plan` |
| OpenReason | `openreason` |
| GreenPT | `greenpt` |
| Logits | `logits` |
| Lyceum | `lyceum` |
| Ezkielyna | `ezkielyna` |
| Cortecs | `cortecs` |
| Morph | `morph` |
| Privatemode | `privatemode-ai` |
| Alibaba (China) | `alibaba-cn` |
| NanoGPT | `nano-gpt` |
| RunInfra | `runinfra` |
| Xpersona | `xpersona` |
| Upstage | `upstage` |
| Friendli | `friendli` |
| Doubleword | `doubleword` |
| Kimi For Coding (kimi.com) | `kimi-code-plan-cn` |
| MiniMax Token Plan (minimax.io) | `minimax-coding-plan` |
| submodel | `submodel` |
| engy | `engy` |
| Powerspring | `powerspring` |
| UnoRouter | `unorouter` |
| SOKKAN Router | `sokkan` |
| OpenAI | `openai` |
| 302.AI | `302ai` |
| Lynkr | `lynkr` |
| Gnani AI | `gnani` |
| stepping stone AG | `stepping-stone` |
| SpaceXSI | `xai` |
| SCNet Token Plan | `scnet-token-plan` |
| Runcrate | `runcrate` |
| Mixlayer | `mixlayer` |
| Inference Cooperative | `inference-coop` |
| Moark | `moark` |
| GitLab Duo | `gitlab` |
| OrcaRouter | `orcarouter` |
| Bee by HEOSSI | `bee` |
| GMI Cloud | `gmicloud` |
| OCI Generative AI | `oci` |
| Xiaomi Token Plan (Europe) | `xiaomi-token-plan-ams` |
| LucidQuery | `lucidquery` |
| Databricks | `databricks` |
| Reflection | `reflection` |
| Anthropic | `anthropic` |
| Kimi For Coding (kimi.ai) | `kimi-code-plan-global` |
| Inceptron | `inceptron` |
| Munito AI (EU) | `munito-eu` |
| Jalapeno Cloud | `jalapeno` |
| CrossModel | `crossmodel` |
| Huawei Cloud MAAS | `huawei-maas` |
| SandBase | `sandbase` |
| AMD Token Factory (China) | `amd` |
| SiliconFlow (China) | `siliconflow-cn` |
| Bothub | `bothub` |
| LLM Gateway | `llmgateway-providers` |
| HPC-AI | `hpc-ai` |
| ainetcafe | `ainetcafe` |
| Abacus | `abacus` |
| Meganova | `meganova` |
| SayGM | `saygm` |
| TokenGo | `tokengo` |
| Volcengine Ark Coding Plan | `volcengine-coding-plan` |
| Groq | `groq` |
| LithosAI | `lithosai` |
| SAP AI Core | `sap-ai-core` |
| Tencent Coding Plan (China) | `tencent-coding-plan` |
| abliteration.ai | `abliteration-ai` |
| Infersia | `infersia` |
| Phala | `phala` |
| Bailing | `bailing` |
| AbliteratedLLM | `abliteratedllm` |
| InferX | `inferx` |
| Vercel AI Gateway | `vercel` |
| CedarLLM | `cedarllm` |
| SaladCloud AI Gateway | `salad-cloud` |
| Alibaba Coding Plan | `alibaba-coding-plan` |
| ZenMux | `zenmux` |
| D.Run (China) | `drun` |
| Meta | `meta` |
| TokenWatt | `tokenwatt` |
| Xiaomi | `xiaomi` |
| Umans AI Coding Plan | `umans-ai-coding-plan` |
| Hetzner | `hetzner` |
| CoreWeave | `wandb` |
| STACKIT | `stackit` |
| MiniMax (minimax.cn) | `minimax-cn` |
| Vispark | `vispark` |
| Berget.AI | `berget` |
| Hubris | `hubris` |
| Impossibl | `impossibl` |
| Pareto by Unbiased | `unbiased` |
| cheapllm.shop | `cheapllm` |
| Hostinger Router | `hostinger-router` |
| EBCloud | `ebcloud` |
| Pareto Inference | `pareto` |
| Standard Compute | `standardcompute` |
| Obscurify.ai | `obscurify` |
| TokenRouter | `tokenrouter` |
| Pendra | `pendra` |
| Zeldoc | `zeldoc` |
| Novita AI | `novita-ai` |
| ClinePass | `cline-pass` |
| TokenLab | `tokenlab` |
| Thinking Machines | `thinkingmachines` |
| LMStudio | `lmstudio` |
| Ollama Cloud | `ollama-cloud` |
| Entrim | `entrim` |
| Vivgrid | `vivgrid` |
| Google | `google` |
| OpenCode Go | `opencode-go` |
| ParalonCloud | `paraloncloud` |
| HUMAIN | `humain` |
| Rayline | `rayline` |
| Modular | `modular` |
| Merge Gateway | `merge-gateway` |
| DevPass (LLM Gateway) | `llmgateway` |
| Sakana AI | `sakana` |
| Kosmik Compute | `kosmik` |
| Adaption | `adaption` |
| Hopper | `hopper` |
| MiniMax Token Plan (minimax.cn) | `minimax-cn-coding-plan` |
| Inference APIs | `inferenceapis` |
| DigitalOcean | `digitalocean` |
| Moonshot AI | `moonshotai` |
| Zhipu AI Coding Plan | `zhipuai-coding-plan` |
| klokintegration.se | `klokintegration` |
| Xiaomi Token Plan (Singapore) | `xiaomi-token-plan-sgp` |
| Aixy | `aixy` |
| KUAE Cloud Coding Plan | `kuae-cloud-coding-plan` |
| AKI.IO | `aki-io` |
| Refuseless | `refuseless` |
| Xiaomi Token Plan (China) | `xiaomi-token-plan-cn` |
| FastRouter | `fastrouter` |
| SAGG | `sagg` |
| Poolside | `poolside` |
| 50X | `fiftyx` |
| Bumo Router | `bumo` |
| Moneo | `moneo` |
| Phase Router | `phase` |
| Tencent TokenHub | `tencent-tokenhub` |
| Tokenify | `tokenify` |
| CommandCode | `commandcode` |
| Sarvam AI | `sarvam` |
| Zhipu AI | `zhipuai` |
| Atomic Chat | `atomic-chat` |
| SubQ | `subq` |
| Teapot Router | `teapot-router` |
| Umans AI | `umans-ai` |
| Volcengine Ark | `volcengine` |
| NeoSmith | `neosmith` |
| meraGPT | `meragpt` |
| MiniMax (minimax.io) | `minimax` |
| Cerebras | `cerebras` |
| AIHubMix | `aihubmix` |
| Deep Infra | `deepinfra` |
| cheapaimodel | `cheapaimodel` |
| Modelis | `modelis` |
| SambaNova | `sambanova` |
| Zenifra | `zenifra` |
| JZSTOKEN | `jzstoken` |
| Baseten | `baseten` |
| Z.AI | `zai` |
| ai& | `aiand` |
| Alibaba Coding Plan (China) | `alibaba-coding-plan-cn` |
| Echo | `echo` |
| NEAR AI Cloud | `nearai` |
| KoRouter | `korouter` |
| Unrestricted | `unrestricted` |
| evroc | `evroc` |
| Kimchi Inference | `kimchi` |
| Cohere | `cohere` |
| Infomaniak | `infomaniak` |
| Vertex (Anthropic) | `google-vertex-anthropic` |
| Requesty | `requesty` |
| Hugging Face | `huggingface` |
| Vertex | `google-vertex` |
| LowRouter | `lowrouter` |
| StepFun (Global) | `stepfun-ai` |
| OVHcloud AI Endpoints | `ovhcloud` |
| Pioneer | `pioneer` |
| SiliconFlow | `siliconflow` |
| Moonshot AI (China) | `moonshotai-cn` |
| CloudFerro Sherlock | `cloudferro-sherlock` |
| UplinkSwitch | `uplinkswitch` |
| Verda | `verda` |
| CloudCode.ONE | `cloudcode` |
| LongCat | `longcat` |
| Scaleway | `scaleway` |
| superbot | `superbot-gg` |
| TrustedRouter | `trustedrouter` |
| Kitani | `kitani` |
| Nebius Token Factory | `nebius` |
| BytePlus ModelArk | `byteplus` |
| watsonx.ai | `watsonx` |
| Cloudflare AI Gateway | `cloudflare-ai-gateway` |
| AIGROW | `aigrow` |
| Alibaba Token Plan | `alibaba-token-plan` |
| Oathbreaker AI | `oathbreaker` |
| SparrowCodes | `sparrowcodes` |
| Wafer | `wafer.ai` |
| Ofox | `ofox` |
| SenseNova (China) | `sensenova` |
| Watt Cloud | `watt` |
| PrimaLabs | `primalabs` |
| UncensuredAI | `uncensuredai` |
| SCX.ai | `scx-ai` |
| Perplexity | `perplexity` |
| Neon | `neon` |
| DeepSeek | `deepseek` |
| Jiekou.AI | `jiekou` |
| Kilo Gateway | `kilo` |
| Kunavo | `kunavo` |
| Claudinio | `claudinio` |
| IteraCompute | `iteracompute` |
| Tinfoil | `tinfoil` |
| xxapi | `xxapi` |
| TensorX | `tensorx` |
| Venice AI | `venice` |
| nokeep | `nokeep` |
| Poe | `poe` |
| Outer Labs | `outerlabs` |
| Infer by Flow7 | `infer` |
| Inception | `inception` |
| CoralBricks | `coralbricks` |
| Arcee | `arcee` |
| Wally | `wally` |
| AI/ML API | `aimlapi` |
| Regolo AI | `regolo-ai` |
| Fortytwo | `fortytwo` |
| Confidential AI | `confidential-ai` |
| Modal | `modal` |
| Augure | `augure` |
| Eden AI | `edenai` |
| Isoquant | `isoquant` |
| Chutes | `chutes` |
| Adzuki AI | `adzuki` |
| Alibaba Token Plan (China) | `alibaba-token-plan-cn` |
| Prime Inference | `prime` |
| IO.NET | `io-net` |
| AI Power Grid | `aipg` |
| LLMTR | `llmtr` |
| Klavo AI | `klavo` |
| Synthorai | `synthorai` |
| ModelScope | `modelscope` |
| AnonRouter | `anonrouter` |
| NaN | `nan` |
| above.dev | `above` |
| OpenRouter | `openrouter` |
| Synthetic | `synthetic` |
| RuAPI | `ruapi` |
| Alibaba | `alibaba` |
| GitHub Copilot | `github-copilot` |
| Wallaby | `wallaby` |
| Mistral | `mistral` |
| routing.run | `routing-run` |
| GraphN | `graphn` |
| AI-ROUTER | `ai-router` |
| Helicone | `helicone` |
| Cloudflare Workers AI | `cloudflare-workers-ai` |
| OpenCode | `opencode` |
| Neuralwatt | `neuralwatt` |
| Auriko | `auriko` |
| Inferris | `inferris` |
| ZeroGPU | `zerogpu` |
| Vancine | `vancine` |
| Nodecode | `nodecode` |
| Keln | `keln` |
| Opper | `opper` |
| Azure | `azure` |
| Zro | `zro` |
| QiHang | `qihang-ai` |
| ProxyStacks Relay | `proxystacks` |
| Snowflake Cortex | `snowflake-cortex` |
| JoinGonka | `joingonka` |
| DInference | `dinference` |
| Inference | `inference` |
| FreeModel | `freemodel` |
| Melious | `melious` |
| AMD Token Lab (Global) | `amd-tokenlab` |
| TheRouter | `therouter` |
| Frequency | `frequency` |
| FrogBot | `frogbot` |
| StepFun (China) | `stepfun` |
| Subconscious | `subconscious` |
| Together AI | `togetherai` |
| Architect Inference | `liquid` |
| Agnes AI | `agnes` |
| Vultr | `vultr` |
| Nova | `nova` |
| Ambient | `ambient` |
| Kenari | `kenari` |
| Charm Hyper | `hyper` |
| Autarcho | `autarcho` |
| InferAll | `inferall` |
| Inco | `inco` |
| QVAC | `qvac` |
| Azure Cognitive Services | `azure-cognitive-services` |
| APIKO | `apiko` |
| Token Harbor | `tokenharbor` |
| Perplexity Agent | `perplexity-agent` |
| Respan | `respan` |
| DotHoosh | `dothoosh` |
| Gisoo | `gisoo` |
| Crusoe | `crusoe` |
| DaoXE | `daoxe` |
| Tencent Token Plan | `tencent-token-plan` |
| Qiniu | `qiniu-ai` |
| CheapestToken | `cheapest-token` |
| Amazon Bedrock | `amazon-bedrock` |
| TeamoRouter | `teamorouter` |
| Nvidia | `nvidia` |
| Fireworks AI | `fireworks-ai` |
| Concentrate | `concentrate` |
| Mallard AI | `mallard` |
| EmpirioLabs AI | `empiriolabs` |
| Boundless | `boundless` |
| Munito AI | `munito` |
<!-- PROVIDERS:END -->

## License

MIT
