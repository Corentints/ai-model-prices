# ai-model-prices

[![npm](https://img.shields.io/npm/v/ai-model-prices)](https://www.npmjs.com/package/ai-model-prices)
[![npm downloads](https://img.shields.io/npm/dm/ai-model-prices)](https://www.npmjs.com/package/ai-model-prices)

Pricing data for AI models, typed and kept up to date daily from [models.dev](https://models.dev).

<!-- STATS:START -->
**318 providers · 10417 models · Updated 2026-12-28**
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
| Azure | `azure` |
| AIHubMix | `aihubmix` |
| Xiaomi Token Plan (Europe) | `xiaomi-token-plan-ams` |
| SayGM | `saygm` |
| Bailing | `bailing` |
| SCX.ai | `scx-ai` |
| cheapaimodel | `cheapaimodel` |
| Merge Gateway | `merge-gateway` |
| Inference Cooperative | `inference-coop` |
| CedarLLM | `cedarllm` |
| LucidQuery | `lucidquery` |
| stepping stone AG | `stepping-stone` |
| Wallaby | `wallaby` |
| Tencent Coding Plan (China) | `tencent-coding-plan` |
| Meta | `meta` |
| StepFun (China) | `stepfun` |
| Concentrate | `concentrate` |
| Verda | `verda` |
| Nova | `nova` |
| Groq | `groq` |
| Volcengine Ark | `volcengine` |
| IteraCompute | `iteracompute` |
| Jiekou.AI | `jiekou` |
| Augure | `augure` |
| OCI Generative AI | `oci` |
| IO.NET | `io-net` |
| TensorX | `tensorx` |
| Modelis | `modelis` |
| LowRouter | `lowrouter` |
| TokenRouter | `tokenrouter` |
| NaN | `nan` |
| Autarcho | `autarcho` |
| Mallard AI | `mallard` |
| abliteration.ai | `abliteration-ai` |
| Tencent Token Plan | `tencent-token-plan` |
| Thinking Machines | `thinkingmachines` |
| Pioneer | `pioneer` |
| Venice AI | `venice` |
| Umans AI | `umans-ai` |
| Adzuki AI | `adzuki` |
| UncensuredAI | `uncensuredai` |
| CloudFerro Sherlock | `cloudferro-sherlock` |
| TrustedRouter | `trustedrouter` |
| Perplexity Agent | `perplexity-agent` |
| Zhipu AI Coding Plan | `zhipuai-coding-plan` |
| MiniMax (minimax.io) | `minimax` |
| Gnani AI | `gnani` |
| Oathbreaker AI | `oathbreaker` |
| Privatemode | `privatemode-ai` |
| Mixlayer | `mixlayer` |
| NEAR AI Cloud | `nearai` |
| SambaNova | `sambanova` |
| Zro | `zro` |
| TokenWatt | `tokenwatt` |
| Tenstorrent | `tenstorrent` |
| Fireworks AI | `fireworks-ai` |
| OpenRouter | `openrouter` |
| QVAC | `qvac` |
| Google | `google` |
| Atomic Chat | `atomic-chat` |
| Zhipu AI | `zhipuai` |
| AbliteratedLLM | `abliteratedllm` |
| DInference | `dinference` |
| HUMAIN | `humain` |
| GitLab Duo | `gitlab` |
| DaoXE | `daoxe` |
| Obscurify.ai | `obscurify` |
| Inferris | `inferris` |
| Ollama Cloud | `ollama-cloud` |
| Cloudflare Workers AI | `cloudflare-workers-ai` |
| APIKO | `apiko` |
| Sarvam AI | `sarvam` |
| Munito AI | `munito` |
| Huawei Cloud MAAS | `huawei-maas` |
| SiliconFlow | `siliconflow` |
| NanoGPT | `nano-gpt` |
| AI Power Grid | `aipg` |
| MiniMax Token Plan (minimax.io) | `minimax-coding-plan` |
| Cortecs | `cortecs` |
| SparrowCodes | `sparrowcodes` |
| OpenCode Go | `opencode-go` |
| Nebius Token Factory | `nebius` |
| Nvidia | `nvidia` |
| ClinePass | `cline-pass` |
| SiliconFlow (China) | `siliconflow-cn` |
| Kitani | `kitani` |
| Inception | `inception` |
| Sakana AI | `sakana` |
| Zenifra | `zenifra` |
| Reflection | `reflection` |
| Hugging Face | `huggingface` |
| Lynkr | `lynkr` |
| Kenari | `kenari` |
| MiniMax Token Plan (minimax.cn) | `minimax-cn-coding-plan` |
| Refuseless | `refuseless` |
| Standard Compute | `standardcompute` |
| Synthorai | `synthorai` |
| Eden AI | `edenai` |
| Poolside | `poolside` |
| routing.run | `routing-run` |
| Prime Inference | `prime` |
| Kunavo | `kunavo` |
| Novita AI | `novita-ai` |
| watsonx.ai | `watsonx` |
| Infersia | `infersia` |
| 302.AI | `302ai` |
| Alibaba | `alibaba` |
| Cerebras | `cerebras` |
| Together AI | `togetherai` |
| SAP AI Core | `sap-ai-core` |
| Isoquant | `isoquant` |
| Baseten | `baseten` |
| DeepSeek | `deepseek` |
| MiniMax (minimax.cn) | `minimax-cn` |
| Chutes | `chutes` |
| RunInfra | `runinfra` |
| xxapi | `xxapi` |
| D.Run (China) | `drun` |
| TokenLab | `tokenlab` |
| Vertex | `google-vertex` |
| LithosAI | `lithosai` |
| Vivgrid | `vivgrid` |
| Moonshot AI | `moonshotai` |
| CoreWeave | `wandb` |
| Boundless | `boundless` |
| NeoSmith | `neosmith` |
| Kilo Gateway | `kilo` |
| Meganova | `meganova` |
| Bumo Router | `bumo` |
| nokeep | `nokeep` |
| SpaceXSI | `xai` |
| SandBase | `sandbase` |
| Xiaomi Token Plan (China) | `xiaomi-token-plan-cn` |
| Perplexity | `perplexity` |
| Ambient | `ambient` |
| Requesty | `requesty` |
| GMI Cloud | `gmicloud` |
| SCNet Token Plan | `scnet-token-plan` |
| Alibaba Token Plan | `alibaba-token-plan` |
| Runcrate | `runcrate` |
| Berget.AI | `berget` |
| Tinfoil | `tinfoil` |
| LLMTR | `llmtr` |
| Impossibl | `impossibl` |
| Moneo | `moneo` |
| Friendli | `friendli` |
| Bee by HEOSSI | `bee` |
| Keln | `keln` |
| Tencent TokenHub | `tencent-tokenhub` |
| Cloudflare AI Gateway | `cloudflare-ai-gateway` |
| Cohere | `cohere` |
| AMD Token Factory (China) | `amd` |
| CommandCode | `commandcode` |
| ZenMux | `zenmux` |
| CheapestToken | `cheapest-token` |
| RuAPI | `ruapi` |
| BytePlus ModelArk | `byteplus` |
| Gisoo | `gisoo` |
| KoRouter | `korouter` |
| AI-ROUTER | `ai-router` |
| Neuralwatt | `neuralwatt` |
| Pareto by Unbiased | `unbiased` |
| Claudinio | `claudinio` |
| Powerspring | `powerspring` |
| EBCloud | `ebcloud` |
| Alibaba (China) | `alibaba-cn` |
| Pareto Inference | `pareto` |
| Nodecode | `nodecode` |
| DotHoosh | `dothoosh` |
| PrimaLabs | `primalabs` |
| Hostinger Router | `hostinger-router` |
| KUAE Cloud Coding Plan | `kuae-cloud-coding-plan` |
| SaladCloud AI Gateway | `salad-cloud` |
| cheapllm.shop | `cheapllm` |
| Moark | `moark` |
| GitHub Copilot | `github-copilot` |
| UnoRouter | `unorouter` |
| Scaleway | `scaleway` |
| meraGPT | `meragpt` |
| Xiaomi Token Plan (Singapore) | `xiaomi-token-plan-sgp` |
| Snowflake Cortex | `snowflake-cortex` |
| Synthetic | `synthetic` |
| Hubris | `hubris` |
| Rayline | `rayline` |
| Echo | `echo` |
| LongCat | `longcat` |
| Crusoe | `crusoe` |
| Xiaomi | `xiaomi` |
| CloudCode.ONE | `cloudcode` |
| CoralBricks | `coralbricks` |
| Vertex (Anthropic) | `google-vertex-anthropic` |
| Phala | `phala` |
| Helicone | `helicone` |
| Infomaniak | `infomaniak` |
| Modal | `modal` |
| Qiniu | `qiniu-ai` |
| LLM Gateway | `llmgateway-providers` |
| Confidential AI | `confidential-ai` |
| Amazon Bedrock | `amazon-bedrock` |
| Vercel AI Gateway | `vercel` |
| Jalapeno Cloud | `jalapeno` |
| Alibaba Token Plan (China) | `alibaba-token-plan-cn` |
| Vancine | `vancine` |
| Phase Router | `phase` |
| HPC-AI | `hpc-ai` |
| StepFun (Global) | `stepfun-ai` |
| TokenGo | `tokengo` |
| OpenAI | `openai` |
| Melious | `melious` |
| ZeroGPU | `zerogpu` |
| Charm Hyper | `hyper` |
| Infer by Flow7 | `infer` |
| JoinGonka | `joingonka` |
| Anthropic | `anthropic` |
| Z.AI | `zai` |
| Subconscious | `subconscious` |
| SenseNova (China) | `sensenova` |
| QiHang | `qihang-ai` |
| Respan | `respan` |
| Fortytwo | `fortytwo` |
| Poe | `poe` |
| Lyceum | `lyceum` |
| Alibaba Coding Plan (China) | `alibaba-coding-plan-cn` |
| Neon | `neon` |
| Vispark | `vispark` |
| Ezkielyna | `ezkielyna` |
| InferAll | `inferall` |
| Mistral | `mistral` |
| AI/ML API | `aimlapi` |
| engy | `engy` |
| TheRouter | `therouter` |
| Alibaba Coding Plan | `alibaba-coding-plan` |
| OpenCode | `opencode` |
| STACKIT | `stackit` |
| OpenReason | `openreason` |
| Bothub | `bothub` |
| above.dev | `above` |
| Moonshot AI (China) | `moonshotai-cn` |
| evroc | `evroc` |
| superbot | `superbot-gg` |
| Inco | `inco` |
| AnonRouter | `anonrouter` |
| Modular | `modular` |
| JZSTOKEN | `jzstoken` |
| AMD Token Lab (Global) | `amd-tokenlab` |
| ParalonCloud | `paraloncloud` |
| FreeModel | `freemodel` |
| SOKKAN Router | `sokkan` |
| SubQ | `subq` |
| Z.AI Coding Plan | `zai-coding-plan` |
| Outer Labs | `outerlabs` |
| LMStudio | `lmstudio` |
| Teapot Router | `teapot-router` |
| OVHcloud AI Endpoints | `ovhcloud` |
| SAGG | `sagg` |
| GreenPT | `greenpt` |
| Kimchi Inference | `kimchi` |
| Pendra | `pendra` |
| FastRouter | `fastrouter` |
| Azure Cognitive Services | `azure-cognitive-services` |
| Wally | `wally` |
| Token Harbor | `tokenharbor` |
| Volcengine Ark Coding Plan | `volcengine-coding-plan` |
| Klavo AI | `klavo` |
| Hetzner | `hetzner` |
| ainetcafe | `ainetcafe` |
| Databricks | `databricks` |
| Agnes AI | `agnes` |
| Doubleword | `doubleword` |
| CrossModel | `crossmodel` |
| submodel | `submodel` |
| ModelScope | `modelscope` |
| FrogBot | `frogbot` |
| DevPass (LLM Gateway) | `llmgateway` |
| UplinkSwitch | `uplinkswitch` |
| Umans AI Coding Plan | `umans-ai-coding-plan` |
| Kosmik Compute | `kosmik` |
| Morph | `morph` |
| Deep Infra | `deepinfra` |
| Xpersona | `xpersona` |
| Watt Cloud | `watt` |
| Entrim | `entrim` |
| Regolo AI | `regolo-ai` |
| EmpirioLabs AI | `empiriolabs` |
| Tokenify | `tokenify` |
| Upstage | `upstage` |
| Auriko | `auriko` |
| Munito AI (EU) | `munito-eu` |
| Architect Inference | `liquid` |
| ai& | `aiand` |
| klokintegration.se | `klokintegration` |
| Logits | `logits` |
| Frequency | `frequency` |
| Kimi For Coding (kimi.com) | `kimi-code-plan-cn` |
| Ofox | `ofox` |
| Arcee | `arcee` |
| Abacus | `abacus` |
| DigitalOcean | `digitalocean` |
| Kimi For Coding (kimi.ai) | `kimi-code-plan-global` |
| Adaption | `adaption` |
| Inceptron | `inceptron` |
| Unrestricted | `unrestricted` |
| OrcaRouter | `orcarouter` |
| AIGROW | `aigrow` |
| Inference APIs | `inferenceapis` |
| TeamoRouter | `teamorouter` |
| Vultr | `vultr` |
| Wafer | `wafer.ai` |
| Opper | `opper` |
| Aixy | `aixy` |
| Inference | `inference` |
| AKI.IO | `aki-io` |
| 50X | `fiftyx` |
| InferX | `inferx` |
| GraphN | `graphn` |
| ProxyStacks Relay | `proxystacks` |
| Hopper | `hopper` |
| Zeldoc | `zeldoc` |
<!-- PROVIDERS:END -->

## License

MIT
