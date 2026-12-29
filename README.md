# ai-model-prices

[![npm](https://img.shields.io/npm/v/ai-model-prices)](https://www.npmjs.com/package/ai-model-prices)
[![npm downloads](https://img.shields.io/npm/dm/ai-model-prices)](https://www.npmjs.com/package/ai-model-prices)

Pricing data for AI models, typed and kept up to date daily from [models.dev](https://models.dev).

<!-- STATS:START -->
**318 providers · 10431 models · Updated 2026-12-29**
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
| QVAC | `qvac` |
| OVHcloud AI Endpoints | `ovhcloud` |
| AI Power Grid | `aipg` |
| Bothub | `bothub` |
| Nodecode | `nodecode` |
| Moonshot AI | `moonshotai` |
| LowRouter | `lowrouter` |
| Zhipu AI Coding Plan | `zhipuai-coding-plan` |
| StepFun (Global) | `stepfun-ai` |
| Gisoo | `gisoo` |
| Synthorai | `synthorai` |
| Umans AI | `umans-ai` |
| STACKIT | `stackit` |
| GitHub Copilot | `github-copilot` |
| Helicone | `helicone` |
| TheRouter | `therouter` |
| Poe | `poe` |
| Rayline | `rayline` |
| Vertex (Anthropic) | `google-vertex-anthropic` |
| Abacus | `abacus` |
| LLM Gateway | `llmgateway-providers` |
| Keln | `keln` |
| Nova | `nova` |
| TokenWatt | `tokenwatt` |
| Infersia | `infersia` |
| Perplexity Agent | `perplexity-agent` |
| Bumo Router | `bumo` |
| Reflection | `reflection` |
| klokintegration.se | `klokintegration` |
| Upstage | `upstage` |
| 50X | `fiftyx` |
| Unrestricted | `unrestricted` |
| Crusoe | `crusoe` |
| Zro | `zro` |
| Kimi For Coding (kimi.ai) | `kimi-code-plan-global` |
| Google | `google` |
| Infer by Flow7 | `infer` |
| Hostinger Router | `hostinger-router` |
| LMStudio | `lmstudio` |
| Vercel AI Gateway | `vercel` |
| Umans AI Coding Plan | `umans-ai-coding-plan` |
| Refuseless | `refuseless` |
| Alibaba Token Plan (China) | `alibaba-token-plan-cn` |
| Tencent Token Plan | `tencent-token-plan` |
| DotHoosh | `dothoosh` |
| Adzuki AI | `adzuki` |
| Thinking Machines | `thinkingmachines` |
| Z.AI Coding Plan | `zai-coding-plan` |
| SiliconFlow (China) | `siliconflow-cn` |
| Alibaba (China) | `alibaba-cn` |
| Jiekou.AI | `jiekou` |
| NEAR AI Cloud | `nearai` |
| KUAE Cloud Coding Plan | `kuae-cloud-coding-plan` |
| Neon | `neon` |
| Kitani | `kitani` |
| LLMTR | `llmtr` |
| Hetzner | `hetzner` |
| Cortecs | `cortecs` |
| Wafer | `wafer.ai` |
| CheapestToken | `cheapest-token` |
| Meta | `meta` |
| Volcengine Ark | `volcengine` |
| Sarvam AI | `sarvam` |
| Alibaba Coding Plan | `alibaba-coding-plan` |
| abliteration.ai | `abliteration-ai` |
| ainetcafe | `ainetcafe` |
| CloudFerro Sherlock | `cloudferro-sherlock` |
| D.Run (China) | `drun` |
| Zenifra | `zenifra` |
| Munito AI (EU) | `munito-eu` |
| CedarLLM | `cedarllm` |
| UplinkSwitch | `uplinkswitch` |
| 302.AI | `302ai` |
| Inceptron | `inceptron` |
| CloudCode.ONE | `cloudcode` |
| Teapot Router | `teapot-router` |
| Fortytwo | `fortytwo` |
| Together AI | `togetherai` |
| Lynkr | `lynkr` |
| Inference | `inference` |
| Confidential AI | `confidential-ai` |
| Moark | `moark` |
| FreeModel | `freemodel` |
| TeamoRouter | `teamorouter` |
| Agnes AI | `agnes` |
| Ollama Cloud | `ollama-cloud` |
| ModelScope | `modelscope` |
| ZeroGPU | `zerogpu` |
| Adaption | `adaption` |
| Ambient | `ambient` |
| Architect Inference | `liquid` |
| TokenRouter | `tokenrouter` |
| SaladCloud AI Gateway | `salad-cloud` |
| SandBase | `sandbase` |
| SpaceXSI | `xai` |
| Concentrate | `concentrate` |
| SCX.ai | `scx-ai` |
| SparrowCodes | `sparrowcodes` |
| Azure | `azure` |
| Mixlayer | `mixlayer` |
| Lyceum | `lyceum` |
| Opper | `opper` |
| Volcengine Ark Coding Plan | `volcengine-coding-plan` |
| ParalonCloud | `paraloncloud` |
| Vultr | `vultr` |
| Vispark | `vispark` |
| Tencent Coding Plan (China) | `tencent-coding-plan` |
| Boundless | `boundless` |
| OpenCode | `opencode` |
| Gnani AI | `gnani` |
| Perplexity | `perplexity` |
| Logits | `logits` |
| Morph | `morph` |
| Cloudflare AI Gateway | `cloudflare-ai-gateway` |
| SOKKAN Router | `sokkan` |
| OCI Generative AI | `oci` |
| Pareto by Unbiased | `unbiased` |
| Phala | `phala` |
| Synthetic | `synthetic` |
| PrimaLabs | `primalabs` |
| JoinGonka | `joingonka` |
| EBCloud | `ebcloud` |
| engy | `engy` |
| SCNet Token Plan | `scnet-token-plan` |
| SayGM | `saygm` |
| SubQ | `subq` |
| CommandCode | `commandcode` |
| Zeldoc | `zeldoc` |
| Databricks | `databricks` |
| GreenPT | `greenpt` |
| Inferris | `inferris` |
| Kilo Gateway | `kilo` |
| OpenRouter | `openrouter` |
| SAP AI Core | `sap-ai-core` |
| Requesty | `requesty` |
| Xpersona | `xpersona` |
| routing.run | `routing-run` |
| submodel | `submodel` |
| Wally | `wally` |
| Pendra | `pendra` |
| Moneo | `moneo` |
| Huawei Cloud MAAS | `huawei-maas` |
| MiniMax Token Plan (minimax.cn) | `minimax-cn-coding-plan` |
| DInference | `dinference` |
| SambaNova | `sambanova` |
| RuAPI | `ruapi` |
| Qiniu | `qiniu-ai` |
| AI-ROUTER | `ai-router` |
| Inference Cooperative | `inference-coop` |
| OpenAI | `openai` |
| Runcrate | `runcrate` |
| Doubleword | `doubleword` |
| Arcee | `arcee` |
| AI/ML API | `aimlapi` |
| APIKO | `apiko` |
| Klavo AI | `klavo` |
| Hugging Face | `huggingface` |
| SAGG | `sagg` |
| Merge Gateway | `merge-gateway` |
| Poolside | `poolside` |
| Aixy | `aixy` |
| stepping stone AG | `stepping-stone` |
| DevPass (LLM Gateway) | `llmgateway` |
| Infomaniak | `infomaniak` |
| Berget.AI | `berget` |
| Kenari | `kenari` |
| Prime Inference | `prime` |
| Oathbreaker AI | `oathbreaker` |
| Verda | `verda` |
| Xiaomi Token Plan (Europe) | `xiaomi-token-plan-ams` |
| FrogBot | `frogbot` |
| Vancine | `vancine` |
| Sakana AI | `sakana` |
| RunInfra | `runinfra` |
| Obscurify.ai | `obscurify` |
| IteraCompute | `iteracompute` |
| Cerebras | `cerebras` |
| GraphN | `graphn` |
| Bee by HEOSSI | `bee` |
| Nvidia | `nvidia` |
| Meganova | `meganova` |
| Hopper | `hopper` |
| Jalapeno Cloud | `jalapeno` |
| TokenGo | `tokengo` |
| HUMAIN | `humain` |
| Modular | `modular` |
| InferX | `inferx` |
| Munito AI | `munito` |
| NanoGPT | `nano-gpt` |
| JZSTOKEN | `jzstoken` |
| ClinePass | `cline-pass` |
| Auriko | `auriko` |
| Baseten | `baseten` |
| Charm Hyper | `hyper` |
| Alibaba Token Plan | `alibaba-token-plan` |
| LithosAI | `lithosai` |
| Groq | `groq` |
| Scaleway | `scaleway` |
| cheapaimodel | `cheapaimodel` |
| Regolo AI | `regolo-ai` |
| SiliconFlow | `siliconflow` |
| Fireworks AI | `fireworks-ai` |
| GMI Cloud | `gmicloud` |
| LongCat | `longcat` |
| Kimi For Coding (kimi.com) | `kimi-code-plan-cn` |
| Tenstorrent | `tenstorrent` |
| AbliteratedLLM | `abliteratedllm` |
| Kimchi Inference | `kimchi` |
| UncensuredAI | `uncensuredai` |
| Atomic Chat | `atomic-chat` |
| Powerspring | `powerspring` |
| MiniMax (minimax.cn) | `minimax-cn` |
| TokenLab | `tokenlab` |
| Tencent TokenHub | `tencent-tokenhub` |
| AMD Token Factory (China) | `amd` |
| Alibaba | `alibaba` |
| Kunavo | `kunavo` |
| Frequency | `frequency` |
| Amazon Bedrock | `amazon-bedrock` |
| Augure | `augure` |
| Chutes | `chutes` |
| StepFun (China) | `stepfun` |
| Tinfoil | `tinfoil` |
| Token Harbor | `tokenharbor` |
| Impossibl | `impossibl` |
| evroc | `evroc` |
| Z.AI | `zai` |
| Inco | `inco` |
| Mistral | `mistral` |
| Privatemode | `privatemode-ai` |
| ai& | `aiand` |
| AIHubMix | `aihubmix` |
| Nebius Token Factory | `nebius` |
| TrustedRouter | `trustedrouter` |
| Mallard AI | `mallard` |
| Wallaby | `wallaby` |
| Venice AI | `venice` |
| Subconscious | `subconscious` |
| Vivgrid | `vivgrid` |
| Respan | `respan` |
| KoRouter | `korouter` |
| watsonx.ai | `watsonx` |
| Pareto Inference | `pareto` |
| Modelis | `modelis` |
| Alibaba Coding Plan (China) | `alibaba-coding-plan-cn` |
| Ezkielyna | `ezkielyna` |
| AKI.IO | `aki-io` |
| UnoRouter | `unorouter` |
| MiniMax (minimax.io) | `minimax` |
| DaoXE | `daoxe` |
| Ofox | `ofox` |
| Deep Infra | `deepinfra` |
| FastRouter | `fastrouter` |
| Eden AI | `edenai` |
| Inference APIs | `inferenceapis` |
| Autarcho | `autarcho` |
| ZenMux | `zenmux` |
| GitLab Duo | `gitlab` |
| Bailing | `bailing` |
| HPC-AI | `hpc-ai` |
| AnonRouter | `anonrouter` |
| LucidQuery | `lucidquery` |
| TensorX | `tensorx` |
| EmpirioLabs AI | `empiriolabs` |
| Hubris | `hubris` |
| Kosmik Compute | `kosmik` |
| cheapllm.shop | `cheapllm` |
| OpenCode Go | `opencode-go` |
| above.dev | `above` |
| DeepSeek | `deepseek` |
| Tokenify | `tokenify` |
| MiniMax Token Plan (minimax.io) | `minimax-coding-plan` |
| Claudinio | `claudinio` |
| Phase Router | `phase` |
| Entrim | `entrim` |
| superbot | `superbot-gg` |
| Vertex | `google-vertex` |
| CoreWeave | `wandb` |
| QiHang | `qihang-ai` |
| AIGROW | `aigrow` |
| Anthropic | `anthropic` |
| Xiaomi | `xiaomi` |
| meraGPT | `meragpt` |
| SenseNova (China) | `sensenova` |
| Snowflake Cortex | `snowflake-cortex` |
| Melious | `melious` |
| Watt Cloud | `watt` |
| Moonshot AI (China) | `moonshotai-cn` |
| nokeep | `nokeep` |
| Outer Labs | `outerlabs` |
| Xiaomi Token Plan (Singapore) | `xiaomi-token-plan-sgp` |
| Pioneer | `pioneer` |
| Inception | `inception` |
| OpenReason | `openreason` |
| Neuralwatt | `neuralwatt` |
| IO.NET | `io-net` |
| NaN | `nan` |
| Modal | `modal` |
| Cloudflare Workers AI | `cloudflare-workers-ai` |
| xxapi | `xxapi` |
| Standard Compute | `standardcompute` |
| Isoquant | `isoquant` |
| Friendli | `friendli` |
| Echo | `echo` |
| Xiaomi Token Plan (China) | `xiaomi-token-plan-cn` |
| OrcaRouter | `orcarouter` |
| CoralBricks | `coralbricks` |
| CrossModel | `crossmodel` |
| Azure Cognitive Services | `azure-cognitive-services` |
| InferAll | `inferall` |
| Cohere | `cohere` |
| NeoSmith | `neosmith` |
| AMD Token Lab (Global) | `amd-tokenlab` |
| Zhipu AI | `zhipuai` |
| BytePlus ModelArk | `byteplus` |
| Novita AI | `novita-ai` |
| ProxyStacks Relay | `proxystacks` |
| DigitalOcean | `digitalocean` |
<!-- PROVIDERS:END -->

## License

MIT
