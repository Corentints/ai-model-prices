# ai-model-prices

[![npm](https://img.shields.io/npm/v/ai-model-prices)](https://www.npmjs.com/package/ai-model-prices)
[![npm downloads](https://img.shields.io/npm/dm/ai-model-prices)](https://www.npmjs.com/package/ai-model-prices)

Pricing data for AI models, typed and kept up to date daily from [models.dev](https://models.dev).

<!-- STATS:START -->
**318 providers · 10493 models · Updated 2027-01-01**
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
| Bailing | `bailing` |
| Fortytwo | `fortytwo` |
| Outer Labs | `outerlabs` |
| Token Harbor | `tokenharbor` |
| Google | `google` |
| Autarcho | `autarcho` |
| Vercel AI Gateway | `vercel` |
| SubQ | `subq` |
| Architect Inference | `liquid` |
| OpenCode | `opencode` |
| Entrim | `entrim` |
| AI Power Grid | `aipg` |
| Reflection | `reflection` |
| DevPass (LLM Gateway) | `llmgateway` |
| ai& | `aiand` |
| HPC-AI | `hpc-ai` |
| Cloudflare Workers AI | `cloudflare-workers-ai` |
| Tencent Token Plan | `tencent-token-plan` |
| Wally | `wally` |
| Nodecode | `nodecode` |
| Tinfoil | `tinfoil` |
| Perplexity Agent | `perplexity-agent` |
| Hubris | `hubris` |
| Azure | `azure` |
| Hopper | `hopper` |
| Morph | `morph` |
| Poe | `poe` |
| Watt Cloud | `watt` |
| Munito AI | `munito` |
| Zenifra | `zenifra` |
| Volcengine Ark Coding Plan | `volcengine-coding-plan` |
| Kosmik Compute | `kosmik` |
| Munito AI (EU) | `munito-eu` |
| Ambient | `ambient` |
| Vispark | `vispark` |
| TokenGo | `tokengo` |
| CrossModel | `crossmodel` |
| Deep Infra | `deepinfra` |
| Eden AI | `edenai` |
| SenseNova (China) | `sensenova` |
| CheapestToken | `cheapest-token` |
| GraphN | `graphn` |
| Mixlayer | `mixlayer` |
| Bumo Router | `bumo` |
| Pioneer | `pioneer` |
| Baseten | `baseten` |
| KUAE Cloud Coding Plan | `kuae-cloud-coding-plan` |
| IO.NET | `io-net` |
| Amazon Bedrock | `amazon-bedrock` |
| Alibaba Token Plan | `alibaba-token-plan` |
| AbliteratedLLM | `abliteratedllm` |
| AKI.IO | `aki-io` |
| OpenRouter | `openrouter` |
| TheRouter | `therouter` |
| Cerebras | `cerebras` |
| Nebius Token Factory | `nebius` |
| Kunavo | `kunavo` |
| MiniMax (minimax.cn) | `minimax-cn` |
| ZeroGPU | `zerogpu` |
| Infer by Flow7 | `infer` |
| Upstage | `upstage` |
| OpenCode Go | `opencode-go` |
| AMD Token Factory (China) | `amd` |
| TrustedRouter | `trustedrouter` |
| Moneo | `moneo` |
| DInference | `dinference` |
| Boundless | `boundless` |
| Synthorai | `synthorai` |
| Kimchi Inference | `kimchi` |
| MiniMax Token Plan (minimax.io) | `minimax-coding-plan` |
| OVHcloud AI Endpoints | `ovhcloud` |
| stepping stone AG | `stepping-stone` |
| LLMTR | `llmtr` |
| Xiaomi | `xiaomi` |
| CloudFerro Sherlock | `cloudferro-sherlock` |
| Meta | `meta` |
| NaN | `nan` |
| Umans AI Coding Plan | `umans-ai-coding-plan` |
| TokenWatt | `tokenwatt` |
| Merge Gateway | `merge-gateway` |
| Claudinio | `claudinio` |
| SAP AI Core | `sap-ai-core` |
| Klavo AI | `klavo` |
| STACKIT | `stackit` |
| Adaption | `adaption` |
| Ollama Cloud | `ollama-cloud` |
| Z.AI | `zai` |
| StepFun (China) | `stepfun` |
| Vertex (Anthropic) | `google-vertex-anthropic` |
| UnoRouter | `unorouter` |
| RuAPI | `ruapi` |
| Verda | `verda` |
| Meganova | `meganova` |
| SaladCloud AI Gateway | `salad-cloud` |
| Adzuki AI | `adzuki` |
| DotHoosh | `dothoosh` |
| Vertex | `google-vertex` |
| Zro | `zro` |
| Zhipu AI | `zhipuai` |
| Lynkr | `lynkr` |
| Pareto Inference | `pareto` |
| Friendli | `friendli` |
| Regolo AI | `regolo-ai` |
| klokintegration.se | `klokintegration` |
| Xiaomi Token Plan (Europe) | `xiaomi-token-plan-ams` |
| GitHub Copilot | `github-copilot` |
| TokenLab | `tokenlab` |
| Chutes | `chutes` |
| SambaNova | `sambanova` |
| GitLab Duo | `gitlab` |
| Neuralwatt | `neuralwatt` |
| Neon | `neon` |
| AnonRouter | `anonrouter` |
| OpenReason | `openreason` |
| Melious | `melious` |
| GMI Cloud | `gmicloud` |
| SayGM | `saygm` |
| Modular | `modular` |
| Fireworks AI | `fireworks-ai` |
| LLM Gateway | `llmgateway-providers` |
| Cloudflare AI Gateway | `cloudflare-ai-gateway` |
| Kenari | `kenari` |
| Privatemode | `privatemode-ai` |
| Synthetic | `synthetic` |
| Anthropic | `anthropic` |
| AIHubMix | `aihubmix` |
| Prime Inference | `prime` |
| Alibaba | `alibaba` |
| Modelis | `modelis` |
| Teapot Router | `teapot-router` |
| Scaleway | `scaleway` |
| Subconscious | `subconscious` |
| StepFun (Global) | `stepfun-ai` |
| Vivgrid | `vivgrid` |
| Wafer | `wafer.ai` |
| SAGG | `sagg` |
| Ezkielyna | `ezkielyna` |
| LMStudio | `lmstudio` |
| routing.run | `routing-run` |
| Inference Cooperative | `inference-coop` |
| Helicone | `helicone` |
| Tencent Coding Plan (China) | `tencent-coding-plan` |
| OpenAI | `openai` |
| Pareto by Unbiased | `unbiased` |
| Kitani | `kitani` |
| Refuseless | `refuseless` |
| meraGPT | `meragpt` |
| Thinking Machines | `thinkingmachines` |
| SOKKAN Router | `sokkan` |
| BytePlus ModelArk | `byteplus` |
| evroc | `evroc` |
| Alibaba Coding Plan | `alibaba-coding-plan` |
| abliteration.ai | `abliteration-ai` |
| Impossibl | `impossibl` |
| SCNet Token Plan | `scnet-token-plan` |
| Concentrate | `concentrate` |
| Inference APIs | `inferenceapis` |
| EmpirioLabs AI | `empiriolabs` |
| Inco | `inco` |
| submodel | `submodel` |
| Cortecs | `cortecs` |
| Sarvam AI | `sarvam` |
| Perplexity | `perplexity` |
| ainetcafe | `ainetcafe` |
| LucidQuery | `lucidquery` |
| CoralBricks | `coralbricks` |
| Vancine | `vancine` |
| CedarLLM | `cedarllm` |
| Alibaba (China) | `alibaba-cn` |
| DaoXE | `daoxe` |
| Kimi For Coding (kimi.com) | `kimi-code-plan-cn` |
| LowRouter | `lowrouter` |
| CloudCode.ONE | `cloudcode` |
| AIGROW | `aigrow` |
| Obscurify.ai | `obscurify` |
| Isoquant | `isoquant` |
| Volcengine Ark | `volcengine` |
| Jalapeno Cloud | `jalapeno` |
| cheapaimodel | `cheapaimodel` |
| Databricks | `databricks` |
| Standard Compute | `standardcompute` |
| cheapllm.shop | `cheapllm` |
| Novita AI | `novita-ai` |
| Moonshot AI | `moonshotai` |
| 302.AI | `302ai` |
| ProxyStacks Relay | `proxystacks` |
| KoRouter | `korouter` |
| Unrestricted | `unrestricted` |
| Hugging Face | `huggingface` |
| engy | `engy` |
| MiniMax (minimax.io) | `minimax` |
| Huawei Cloud MAAS | `huawei-maas` |
| Lyceum | `lyceum` |
| D.Run (China) | `drun` |
| Arcee | `arcee` |
| QVAC | `qvac` |
| Respan | `respan` |
| InferX | `inferx` |
| Vultr | `vultr` |
| Together AI | `togetherai` |
| SpaceXSI | `xai` |
| MiniMax Token Plan (minimax.cn) | `minimax-cn-coding-plan` |
| Wallaby | `wallaby` |
| RunInfra | `runinfra` |
| Infersia | `infersia` |
| FastRouter | `fastrouter` |
| InferAll | `inferall` |
| Rayline | `rayline` |
| Tenstorrent | `tenstorrent` |
| Gisoo | `gisoo` |
| TokenRouter | `tokenrouter` |
| Agnes AI | `agnes` |
| SiliconFlow (China) | `siliconflow-cn` |
| EBCloud | `ebcloud` |
| TensorX | `tensorx` |
| Phase Router | `phase` |
| HUMAIN | `humain` |
| Xiaomi Token Plan (Singapore) | `xiaomi-token-plan-sgp` |
| AI/ML API | `aimlapi` |
| Nvidia | `nvidia` |
| Alibaba Coding Plan (China) | `alibaba-coding-plan-cn` |
| ParalonCloud | `paraloncloud` |
| AI-ROUTER | `ai-router` |
| ClinePass | `cline-pass` |
| Frequency | `frequency` |
| Snowflake Cortex | `snowflake-cortex` |
| Bothub | `bothub` |
| CommandCode | `commandcode` |
| Qiniu | `qiniu-ai` |
| superbot | `superbot-gg` |
| Powerspring | `powerspring` |
| NEAR AI Cloud | `nearai` |
| Kilo Gateway | `kilo` |
| NeoSmith | `neosmith` |
| Inceptron | `inceptron` |
| Charm Hyper | `hyper` |
| AMD Token Lab (Global) | `amd-tokenlab` |
| watsonx.ai | `watsonx` |
| Phala | `phala` |
| Hostinger Router | `hostinger-router` |
| Opper | `opper` |
| Requesty | `requesty` |
| Mallard AI | `mallard` |
| Oathbreaker AI | `oathbreaker` |
| SiliconFlow | `siliconflow` |
| APIKO | `apiko` |
| ModelScope | `modelscope` |
| LongCat | `longcat` |
| Crusoe | `crusoe` |
| JZSTOKEN | `jzstoken` |
| GreenPT | `greenpt` |
| DigitalOcean | `digitalocean` |
| OCI Generative AI | `oci` |
| DeepSeek | `deepseek` |
| Moonshot AI (China) | `moonshotai-cn` |
| Tencent TokenHub | `tencent-tokenhub` |
| Nova | `nova` |
| Sakana AI | `sakana` |
| QiHang | `qihang-ai` |
| Modal | `modal` |
| xxapi | `xxapi` |
| NanoGPT | `nano-gpt` |
| TeamoRouter | `teamorouter` |
| JoinGonka | `joingonka` |
| Kimi For Coding (kimi.ai) | `kimi-code-plan-global` |
| Doubleword | `doubleword` |
| Mistral | `mistral` |
| Confidential AI | `confidential-ai` |
| Venice AI | `venice` |
| Infomaniak | `infomaniak` |
| Berget.AI | `berget` |
| UplinkSwitch | `uplinkswitch` |
| Hetzner | `hetzner` |
| Groq | `groq` |
| 50X | `fiftyx` |
| Echo | `echo` |
| Xiaomi Token Plan (China) | `xiaomi-token-plan-cn` |
| Runcrate | `runcrate` |
| Aixy | `aixy` |
| Xpersona | `xpersona` |
| Zeldoc | `zeldoc` |
| Cohere | `cohere` |
| Keln | `keln` |
| PrimaLabs | `primalabs` |
| Ofox | `ofox` |
| Inception | `inception` |
| Zhipu AI Coding Plan | `zhipuai-coding-plan` |
| Tokenify | `tokenify` |
| LithosAI | `lithosai` |
| FreeModel | `freemodel` |
| SandBase | `sandbase` |
| Augure | `augure` |
| Abacus | `abacus` |
| Gnani AI | `gnani` |
| Umans AI | `umans-ai` |
| UncensuredAI | `uncensuredai` |
| Inference | `inference` |
| nokeep | `nokeep` |
| ZenMux | `zenmux` |
| OrcaRouter | `orcarouter` |
| Z.AI Coding Plan | `zai-coding-plan` |
| IteraCompute | `iteracompute` |
| above.dev | `above` |
| Poolside | `poolside` |
| SparrowCodes | `sparrowcodes` |
| Atomic Chat | `atomic-chat` |
| Inferris | `inferris` |
| Jiekou.AI | `jiekou` |
| Pendra | `pendra` |
| FrogBot | `frogbot` |
| SCX.ai | `scx-ai` |
| Moark | `moark` |
| Bee by HEOSSI | `bee` |
| CoreWeave | `wandb` |
| Alibaba Token Plan (China) | `alibaba-token-plan-cn` |
| Auriko | `auriko` |
| Azure Cognitive Services | `azure-cognitive-services` |
| Logits | `logits` |
<!-- PROVIDERS:END -->

## License

MIT
