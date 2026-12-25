# ai-model-prices

[![npm](https://img.shields.io/npm/v/ai-model-prices)](https://www.npmjs.com/package/ai-model-prices)
[![npm downloads](https://img.shields.io/npm/dm/ai-model-prices)](https://www.npmjs.com/package/ai-model-prices)

Pricing data for AI models, typed and kept up to date daily from [models.dev](https://models.dev).

<!-- STATS:START -->
**318 providers · 10362 models · Updated 2026-12-25**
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
| LucidQuery | `lucidquery` |
| Cloudflare Workers AI | `cloudflare-workers-ai` |
| MiniMax Token Plan (minimax.io) | `minimax-coding-plan` |
| AMD Token Factory (China) | `amd` |
| Kimi For Coding (kimi.com) | `kimi-code-plan-cn` |
| Tencent TokenHub | `tencent-tokenhub` |
| Moonshot AI (China) | `moonshotai-cn` |
| Vertex (Anthropic) | `google-vertex-anthropic` |
| DigitalOcean | `digitalocean` |
| Bee by HEOSSI | `bee` |
| Inference | `inference` |
| Z.AI Coding Plan | `zai-coding-plan` |
| SiliconFlow | `siliconflow` |
| Requesty | `requesty` |
| Mistral | `mistral` |
| Eden AI | `edenai` |
| Morph | `morph` |
| MiniMax (minimax.io) | `minimax` |
| Tencent Token Plan | `tencent-token-plan` |
| Snowflake Cortex | `snowflake-cortex` |
| Infersia | `infersia` |
| DaoXE | `daoxe` |
| Qiniu | `qiniu-ai` |
| Novita AI | `novita-ai` |
| Modelis | `modelis` |
| ainetcafe | `ainetcafe` |
| Melious | `melious` |
| Mallard AI | `mallard` |
| SambaNova | `sambanova` |
| Subconscious | `subconscious` |
| SAGG | `sagg` |
| ai& | `aiand` |
| DeepSeek | `deepseek` |
| Opper | `opper` |
| Volcengine Ark Coding Plan | `volcengine-coding-plan` |
| StepFun (Global) | `stepfun-ai` |
| QiHang | `qihang-ai` |
| Boundless | `boundless` |
| Alibaba Coding Plan | `alibaba-coding-plan` |
| AIHubMix | `aihubmix` |
| Logits | `logits` |
| Kimchi Inference | `kimchi` |
| Xpersona | `xpersona` |
| Sakana AI | `sakana` |
| JZSTOKEN | `jzstoken` |
| Nebius Token Factory | `nebius` |
| SOKKAN Router | `sokkan` |
| Zenifra | `zenifra` |
| CheapestToken | `cheapest-token` |
| SAP AI Core | `sap-ai-core` |
| Umans AI Coding Plan | `umans-ai-coding-plan` |
| EmpirioLabs AI | `empiriolabs` |
| Oathbreaker AI | `oathbreaker` |
| Concentrate | `concentrate` |
| UnoRouter | `unorouter` |
| FastRouter | `fastrouter` |
| LLM Gateway | `llmgateway-providers` |
| Xiaomi Token Plan (Europe) | `xiaomi-token-plan-ams` |
| Standard Compute | `standardcompute` |
| Jalapeno Cloud | `jalapeno` |
| Abacus | `abacus` |
| Cerebras | `cerebras` |
| Fireworks AI | `fireworks-ai` |
| Alibaba Coding Plan (China) | `alibaba-coding-plan-cn` |
| DotHoosh | `dothoosh` |
| SaladCloud AI Gateway | `salad-cloud` |
| Zeldoc | `zeldoc` |
| TeamoRouter | `teamorouter` |
| Poe | `poe` |
| Kitani | `kitani` |
| ProxyStacks Relay | `proxystacks` |
| Reflection | `reflection` |
| Rayline | `rayline` |
| Scaleway | `scaleway` |
| NeoSmith | `neosmith` |
| Adzuki AI | `adzuki` |
| Huawei Cloud MAAS | `huawei-maas` |
| LongCat | `longcat` |
| Nova | `nova` |
| Neuralwatt | `neuralwatt` |
| Venice AI | `venice` |
| QVAC | `qvac` |
| Moark | `moark` |
| Tokenify | `tokenify` |
| Munito AI (EU) | `munito-eu` |
| Munito AI | `munito` |
| TokenLab | `tokenlab` |
| STACKIT | `stackit` |
| TensorX | `tensorx` |
| 302.AI | `302ai` |
| Runcrate | `runcrate` |
| TheRouter | `therouter` |
| Unrestricted | `unrestricted` |
| AbliteratedLLM | `abliteratedllm` |
| OpenRouter | `openrouter` |
| Inference Cooperative | `inference-coop` |
| Crusoe | `crusoe` |
| Azure | `azure` |
| AMD Token Lab (Global) | `amd-tokenlab` |
| SparrowCodes | `sparrowcodes` |
| NEAR AI Cloud | `nearai` |
| meraGPT | `meragpt` |
| Ofox | `ofox` |
| Entrim | `entrim` |
| Fortytwo | `fortytwo` |
| Frequency | `frequency` |
| Pioneer | `pioneer` |
| Lynkr | `lynkr` |
| Klavo AI | `klavo` |
| Meganova | `meganova` |
| Moneo | `moneo` |
| Kenari | `kenari` |
| Ollama Cloud | `ollama-cloud` |
| InferAll | `inferall` |
| LLMTR | `llmtr` |
| CrossModel | `crossmodel` |
| Baseten | `baseten` |
| UplinkSwitch | `uplinkswitch` |
| UncensuredAI | `uncensuredai` |
| Confidential AI | `confidential-ai` |
| TokenRouter | `tokenrouter` |
| Hopper | `hopper` |
| IO.NET | `io-net` |
| Databricks | `databricks` |
| Tenstorrent | `tenstorrent` |
| Cortecs | `cortecs` |
| Chutes | `chutes` |
| Kimi For Coding (kimi.ai) | `kimi-code-plan-global` |
| Tinfoil | `tinfoil` |
| Azure Cognitive Services | `azure-cognitive-services` |
| Phase Router | `phase` |
| TrustedRouter | `trustedrouter` |
| FreeModel | `freemodel` |
| Agnes AI | `agnes` |
| Outer Labs | `outerlabs` |
| 50X | `fiftyx` |
| PrimaLabs | `primalabs` |
| Infer by Flow7 | `infer` |
| Atomic Chat | `atomic-chat` |
| Wally | `wally` |
| Pareto Inference | `pareto` |
| Modal | `modal` |
| Alibaba Token Plan | `alibaba-token-plan` |
| Alibaba (China) | `alibaba-cn` |
| MiniMax Token Plan (minimax.cn) | `minimax-cn-coding-plan` |
| OpenCode Go | `opencode-go` |
| Vercel AI Gateway | `vercel` |
| AI Power Grid | `aipg` |
| engy | `engy` |
| LMStudio | `lmstudio` |
| SandBase | `sandbase` |
| JoinGonka | `joingonka` |
| FrogBot | `frogbot` |
| APIKO | `apiko` |
| Impossibl | `impossibl` |
| Inference APIs | `inferenceapis` |
| GitHub Copilot | `github-copilot` |
| NanoGPT | `nano-gpt` |
| Architect Inference | `liquid` |
| GMI Cloud | `gmicloud` |
| CloudFerro Sherlock | `cloudferro-sherlock` |
| Regolo AI | `regolo-ai` |
| Cloudflare AI Gateway | `cloudflare-ai-gateway` |
| ZenMux | `zenmux` |
| Groq | `groq` |
| Augure | `augure` |
| Alibaba | `alibaba` |
| Inceptron | `inceptron` |
| Isoquant | `isoquant` |
| SCNet Token Plan | `scnet-token-plan` |
| Xiaomi Token Plan (China) | `xiaomi-token-plan-cn` |
| Together AI | `togetherai` |
| Auriko | `auriko` |
| Hetzner | `hetzner` |
| Gnani AI | `gnani` |
| Berget.AI | `berget` |
| Hugging Face | `huggingface` |
| Synthorai | `synthorai` |
| Claudinio | `claudinio` |
| Bothub | `bothub` |
| Amazon Bedrock | `amazon-bedrock` |
| Autarcho | `autarcho` |
| Tencent Coding Plan (China) | `tencent-coding-plan` |
| Perplexity Agent | `perplexity-agent` |
| xxapi | `xxapi` |
| nokeep | `nokeep` |
| KoRouter | `korouter` |
| OpenCode | `opencode` |
| InferX | `inferx` |
| Alibaba Token Plan (China) | `alibaba-token-plan-cn` |
| Kunavo | `kunavo` |
| evroc | `evroc` |
| GreenPT | `greenpt` |
| Wallaby | `wallaby` |
| Prime Inference | `prime` |
| Lyceum | `lyceum` |
| Merge Gateway | `merge-gateway` |
| TokenWatt | `tokenwatt` |
| Keln | `keln` |
| ClinePass | `cline-pass` |
| cheapaimodel | `cheapaimodel` |
| Vultr | `vultr` |
| OpenReason | `openreason` |
| abliteration.ai | `abliteration-ai` |
| DInference | `dinference` |
| Deep Infra | `deepinfra` |
| HUMAIN | `humain` |
| Zro | `zro` |
| Friendli | `friendli` |
| HPC-AI | `hpc-ai` |
| AnonRouter | `anonrouter` |
| Helicone | `helicone` |
| Charm Hyper | `hyper` |
| Arcee | `arcee` |
| Infomaniak | `infomaniak` |
| Teapot Router | `teapot-router` |
| Zhipu AI Coding Plan | `zhipuai-coding-plan` |
| SenseNova (China) | `sensenova` |
| Meta | `meta` |
| Cohere | `cohere` |
| Kilo Gateway | `kilo` |
| Bumo Router | `bumo` |
| Vancine | `vancine` |
| Vivgrid | `vivgrid` |
| Volcengine Ark | `volcengine` |
| Ambient | `ambient` |
| Obscurify.ai | `obscurify` |
| Synthetic | `synthetic` |
| RunInfra | `runinfra` |
| Ezkielyna | `ezkielyna` |
| Xiaomi | `xiaomi` |
| KUAE Cloud Coding Plan | `kuae-cloud-coding-plan` |
| AI-ROUTER | `ai-router` |
| OVHcloud AI Endpoints | `ovhcloud` |
| Inception | `inception` |
| Echo | `echo` |
| Wafer | `wafer.ai` |
| OrcaRouter | `orcarouter` |
| Nvidia | `nvidia` |
| SCX.ai | `scx-ai` |
| Nodecode | `nodecode` |
| Vispark | `vispark` |
| routing.run | `routing-run` |
| SubQ | `subq` |
| LithosAI | `lithosai` |
| BytePlus ModelArk | `byteplus` |
| RuAPI | `ruapi` |
| CoreWeave | `wandb` |
| IteraCompute | `iteracompute` |
| Vertex | `google-vertex` |
| ModelScope | `modelscope` |
| Z.AI | `zai` |
| TokenGo | `tokengo` |
| Zhipu AI | `zhipuai` |
| Google | `google` |
| Adaption | `adaption` |
| Phala | `phala` |
| klokintegration.se | `klokintegration` |
| Poolside | `poolside` |
| GitLab Duo | `gitlab` |
| AKI.IO | `aki-io` |
| Sarvam AI | `sarvam` |
| Refuseless | `refuseless` |
| stepping stone AG | `stepping-stone` |
| Pareto by Unbiased | `unbiased` |
| NaN | `nan` |
| Hostinger Router | `hostinger-router` |
| superbot | `superbot-gg` |
| AI/ML API | `aimlapi` |
| StepFun (China) | `stepfun` |
| Jiekou.AI | `jiekou` |
| Hubris | `hubris` |
| Inco | `inco` |
| Privatemode | `privatemode-ai` |
| CloudCode.ONE | `cloudcode` |
| watsonx.ai | `watsonx` |
| Thinking Machines | `thinkingmachines` |
| Xiaomi Token Plan (Singapore) | `xiaomi-token-plan-sgp` |
| Anthropic | `anthropic` |
| cheapllm.shop | `cheapllm` |
| Pendra | `pendra` |
| Gisoo | `gisoo` |
| OpenAI | `openai` |
| Neon | `neon` |
| Token Harbor | `tokenharbor` |
| Modular | `modular` |
| CedarLLM | `cedarllm` |
| D.Run (China) | `drun` |
| Kosmik Compute | `kosmik` |
| CoralBricks | `coralbricks` |
| ZeroGPU | `zerogpu` |
| DevPass (LLM Gateway) | `llmgateway` |
| above.dev | `above` |
| Powerspring | `powerspring` |
| Inferris | `inferris` |
| OCI Generative AI | `oci` |
| SayGM | `saygm` |
| Perplexity | `perplexity` |
| Mixlayer | `mixlayer` |
| Watt Cloud | `watt` |
| Respan | `respan` |
| CommandCode | `commandcode` |
| Doubleword | `doubleword` |
| Aixy | `aixy` |
| LowRouter | `lowrouter` |
| Upstage | `upstage` |
| submodel | `submodel` |
| MiniMax (minimax.cn) | `minimax-cn` |
| AIGROW | `aigrow` |
| Bailing | `bailing` |
| SiliconFlow (China) | `siliconflow-cn` |
| EBCloud | `ebcloud` |
| Moonshot AI | `moonshotai` |
| Verda | `verda` |
| Umans AI | `umans-ai` |
| ParalonCloud | `paraloncloud` |
| SpaceXSI | `xai` |
| GraphN | `graphn` |
<!-- PROVIDERS:END -->

## License

MIT
