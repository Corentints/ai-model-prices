# ai-model-prices

[![npm](https://img.shields.io/npm/v/ai-model-prices)](https://www.npmjs.com/package/ai-model-prices)
[![npm downloads](https://img.shields.io/npm/dm/ai-model-prices)](https://www.npmjs.com/package/ai-model-prices)

Pricing data for AI models, typed and kept up to date daily from [models.dev](https://models.dev).

<!-- STATS:START -->
**316 providers · 9610 models · Updated 2026-12-09**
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
| Zeldoc | `zeldoc` |
| Inferris | `inferris` |
| Abacus | `abacus` |
| Baseten | `baseten` |
| Unrestricted | `unrestricted` |
| CheapestToken | `cheapest-token` |
| Teapot Router | `teapot-router` |
| Watt Cloud | `watt` |
| AbliteratedLLM | `abliteratedllm` |
| Poe | `poe` |
| Azure Cognitive Services | `azure-cognitive-services` |
| Wallaby | `wallaby` |
| SiliconFlow | `siliconflow` |
| LithosAI | `lithosai` |
| DevPass (LLM Gateway) | `llmgateway` |
| Token Harbor | `tokenharbor` |
| SaladCloud AI Gateway | `salad-cloud` |
| DigitalOcean | `digitalocean` |
| SAGG | `sagg` |
| OpenRouter | `openrouter` |
| CoralBricks | `coralbricks` |
| CommandCode | `commandcode` |
| Neuralwatt | `neuralwatt` |
| Zro | `zro` |
| Alibaba Coding Plan (China) | `alibaba-coding-plan-cn` |
| SCX.ai | `scx-ai` |
| Phase Router | `phase` |
| NeoSmith | `neosmith` |
| Vultr | `vultr` |
| CloudFerro Sherlock | `cloudferro-sherlock` |
| Infer by Flow7 | `infer` |
| above.dev | `above` |
| ZenMux | `zenmux` |
| PrimaLabs | `primalabs` |
| SpaceXSI | `xai` |
| Friendli | `friendli` |
| Hugging Face | `huggingface` |
| Charm Hyper | `hyper` |
| Munito AI | `munito` |
| Together AI | `togetherai` |
| Nebius Token Factory | `nebius` |
| Alibaba Token Plan | `alibaba-token-plan` |
| Tinfoil | `tinfoil` |
| Deep Infra | `deepinfra` |
| BytePlus ModelArk | `byteplus` |
| Kenari | `kenari` |
| Obscurify.ai | `obscurify` |
| Cloudflare AI Gateway | `cloudflare-ai-gateway` |
| Azure | `azure` |
| TeamoRouter | `teamorouter` |
| GMI Cloud | `gmicloud` |
| Kosmik Compute | `kosmik` |
| Z.AI Coding Plan | `zai-coding-plan` |
| Helicone | `helicone` |
| Kimchi Inference | `kimchi` |
| Kimi For Coding (kimi.ai) | `kimi-code-plan-global` |
| KoRouter | `korouter` |
| Kunavo | `kunavo` |
| Infersia | `infersia` |
| Mallard AI | `mallard` |
| Moark | `moark` |
| OCI Generative AI | `oci` |
| 302.AI | `302ai` |
| AI Power Grid | `aipg` |
| Xiaomi Token Plan (Singapore) | `xiaomi-token-plan-sgp` |
| Mistral | `mistral` |
| Fireworks AI | `fireworks-ai` |
| Modal | `modal` |
| EmpirioLabs AI | `empiriolabs` |
| Alibaba | `alibaba` |
| DotHoosh | `dothoosh` |
| Impossibl | `impossibl` |
| OpenCode | `opencode` |
| Ollama Cloud | `ollama-cloud` |
| Crusoe | `crusoe` |
| ainetcafe | `ainetcafe` |
| meraGPT | `meragpt` |
| ClinePass | `cline-pass` |
| routing.run | `routing-run` |
| Rayline | `rayline` |
| D.Run (China) | `drun` |
| Moneo | `moneo` |
| Jiekou.AI | `jiekou` |
| Confidential AI | `confidential-ai` |
| Tencent Token Plan | `tencent-token-plan` |
| Perplexity Agent | `perplexity-agent` |
| Vivgrid | `vivgrid` |
| Kimi For Coding (kimi.com) | `kimi-code-plan-cn` |
| Reflection | `reflection` |
| ZeroGPU | `zerogpu` |
| Zhipu AI | `zhipuai` |
| LMStudio | `lmstudio` |
| Adzuki AI | `adzuki` |
| FrogBot | `frogbot` |
| Pioneer | `pioneer` |
| xxapi | `xxapi` |
| Wafer | `wafer.ai` |
| Vispark | `vispark` |
| NanoGPT | `nano-gpt` |
| Xpersona | `xpersona` |
| SambaNova | `sambanova` |
| Hostinger Router | `hostinger-router` |
| Xiaomi | `xiaomi` |
| Cortecs | `cortecs` |
| Venice AI | `venice` |
| Cloudflare Workers AI | `cloudflare-workers-ai` |
| Bothub | `bothub` |
| Xiaomi Token Plan (China) | `xiaomi-token-plan-cn` |
| Modelis | `modelis` |
| Autarcho | `autarcho` |
| Kilo Gateway | `kilo` |
| Runcrate | `runcrate` |
| Huawei Cloud MAAS | `huawei-maas` |
| Melious | `melious` |
| AnonRouter | `anonrouter` |
| Xiaomi Token Plan (Europe) | `xiaomi-token-plan-ams` |
| Prime Inference | `prime` |
| StepFun (Global) | `stepfun-ai` |
| Augure | `augure` |
| IteraCompute | `iteracompute` |
| Fortytwo | `fortytwo` |
| HPC-AI | `hpc-ai` |
| Refuseless | `refuseless` |
| UplinkSwitch | `uplinkswitch` |
| Munito AI (EU) | `munito-eu` |
| Ofox | `ofox` |
| GreenPT | `greenpt` |
| Ezkielyna | `ezkielyna` |
| Amazon Bedrock | `amazon-bedrock` |
| Requesty | `requesty` |
| Lynkr | `lynkr` |
| TokenGo | `tokengo` |
| Bumo Router | `bumo` |
| DaoXE | `daoxe` |
| Hetzner | `hetzner` |
| ParalonCloud | `paraloncloud` |
| Moonshot AI (China) | `moonshotai-cn` |
| cheapaimodel | `cheapaimodel` |
| Echo | `echo` |
| Pareto Inference | `pareto` |
| NEAR AI Cloud | `nearai` |
| ai& | `aiand` |
| Privatemode | `privatemode-ai` |
| OVHcloud AI Endpoints | `ovhcloud` |
| Jalapeno Cloud | `jalapeno` |
| Tencent Coding Plan (China) | `tencent-coding-plan` |
| RunInfra | `runinfra` |
| Logits | `logits` |
| Infomaniak | `infomaniak` |
| Verda | `verda` |
| Mixlayer | `mixlayer` |
| AIGROW | `aigrow` |
| Concentrate | `concentrate` |
| CloudCode.ONE | `cloudcode` |
| Vercel AI Gateway | `vercel` |
| Oathbreaker AI | `oathbreaker` |
| Volcengine Ark Coding Plan | `volcengine-coding-plan` |
| LLM Gateway | `llmgateway-providers` |
| Novita AI | `novita-ai` |
| Poolside | `poolside` |
| 50X | `fiftyx` |
| Boundless | `boundless` |
| AIHubMix | `aihubmix` |
| Inception | `inception` |
| Pendra | `pendra` |
| Nova | `nova` |
| Adaption | `adaption` |
| MiniMax (minimax.io) | `minimax` |
| Meganova | `meganova` |
| Gnani AI | `gnani` |
| TheRouter | `therouter` |
| Inference APIs | `inferenceapis` |
| Subconscious | `subconscious` |
| InferX | `inferx` |
| Regolo AI | `regolo-ai` |
| Phala | `phala` |
| Z.AI | `zai` |
| Google | `google` |
| Powerspring | `powerspring` |
| Eden AI | `edenai` |
| Outer Labs | `outerlabs` |
| Cohere | `cohere` |
| SAP AI Core | `sap-ai-core` |
| Inco | `inco` |
| OrcaRouter | `orcarouter` |
| stepping stone AG | `stepping-stone` |
| UnoRouter | `unorouter` |
| AMD Token Factory (China) | `amd` |
| Entrim | `entrim` |
| TensorX | `tensorx` |
| CoreWeave | `wandb` |
| Inference Cooperative | `inference-coop` |
| EBCloud | `ebcloud` |
| Inceptron | `inceptron` |
| SayGM | `saygm` |
| Gisoo | `gisoo` |
| Scaleway | `scaleway` |
| watsonx.ai | `watsonx` |
| Hubris | `hubris` |
| QiHang | `qihang-ai` |
| OpenCode Go | `opencode-go` |
| SCNet Token Plan | `scnet-token-plan` |
| AKI.IO | `aki-io` |
| CedarLLM | `cedarllm` |
| CrossModel | `crossmodel` |
| GraphN | `graphn` |
| InferAll | `inferall` |
| Agnes AI | `agnes` |
| GitLab Duo | `gitlab` |
| Arcee | `arcee` |
| Qiniu | `qiniu-ai` |
| SenseNova (China) | `sensenova` |
| TokenWatt | `tokenwatt` |
| Perplexity | `perplexity` |
| Tencent TokenHub | `tencent-tokenhub` |
| HUMAIN | `humain` |
| MiniMax Token Plan (minimax.cn) | `minimax-cn-coding-plan` |
| SOKKAN Router | `sokkan` |
| AI/ML API | `aimlapi` |
| NaN | `nan` |
| Sarvam AI | `sarvam` |
| OpenReason | `openreason` |
| Thinking Machines | `thinkingmachines` |
| Snowflake Cortex | `snowflake-cortex` |
| STACKIT | `stackit` |
| LongCat | `longcat` |
| cheapllm.shop | `cheapllm` |
| AI-ROUTER | `ai-router` |
| Moonshot AI | `moonshotai` |
| Upstage | `upstage` |
| Inference | `inference` |
| OpenAI | `openai` |
| Atomic Chat | `atomic-chat` |
| Lyceum | `lyceum` |
| Morph | `morph` |
| DInference | `dinference` |
| IO.NET | `io-net` |
| klokintegration.se | `klokintegration` |
| Tenstorrent | `tenstorrent` |
| SiliconFlow (China) | `siliconflow-cn` |
| Alibaba Token Plan (China) | `alibaba-token-plan-cn` |
| Synthorai | `synthorai` |
| LLMTR | `llmtr` |
| Nvidia | `nvidia` |
| Vancine | `vancine` |
| Modular | `modular` |
| Klavo AI | `klavo` |
| Neon | `neon` |
| Bailing | `bailing` |
| Keln | `keln` |
| Ambient | `ambient` |
| SandBase | `sandbase` |
| Claudinio | `claudinio` |
| AMD Token Lab (Global) | `amd-tokenlab` |
| Groq | `groq` |
| Auriko | `auriko` |
| Zhipu AI Coding Plan | `zhipuai-coding-plan` |
| Databricks | `databricks` |
| Meta | `meta` |
| Anthropic | `anthropic` |
| Kitani | `kitani` |
| Hopper | `hopper` |
| superbot | `superbot-gg` |
| Umans AI | `umans-ai` |
| LucidQuery | `lucidquery` |
| Cerebras | `cerebras` |
| Berget.AI | `berget` |
| nokeep | `nokeep` |
| ProxyStacks Relay | `proxystacks` |
| abliteration.ai | `abliteration-ai` |
| Vertex (Anthropic) | `google-vertex-anthropic` |
| Opper | `opper` |
| Merge Gateway | `merge-gateway` |
| Pareto by Unbiased | `unbiased` |
| Architect Inference | `liquid` |
| QVAC | `qvac` |
| Doubleword | `doubleword` |
| Frequency | `frequency` |
| JoinGonka | `joingonka` |
| TokenRouter | `tokenrouter` |
| Aixy | `aixy` |
| GitHub Copilot | `github-copilot` |
| Vertex | `google-vertex` |
| MiniMax (minimax.cn) | `minimax-cn` |
| Zenifra | `zenifra` |
| Standard Compute | `standardcompute` |
| DeepSeek | `deepseek` |
| RuAPI | `ruapi` |
| TokenLab | `tokenlab` |
| StepFun (China) | `stepfun` |
| APIKO | `apiko` |
| Synthetic | `synthetic` |
| Wally | `wally` |
| Umans AI Coding Plan | `umans-ai-coding-plan` |
| SparrowCodes | `sparrowcodes` |
| Sakana AI | `sakana` |
| Chutes | `chutes` |
| UncensuredAI | `uncensuredai` |
| submodel | `submodel` |
| Nodecode | `nodecode` |
| FreeModel | `freemodel` |
| LowRouter | `lowrouter` |
| MiniMax Token Plan (minimax.io) | `minimax-coding-plan` |
| ModelScope | `modelscope` |
| Bee by HEOSSI | `bee` |
| engy | `engy` |
| SubQ | `subq` |
| KUAE Cloud Coding Plan | `kuae-cloud-coding-plan` |
| Alibaba (China) | `alibaba-cn` |
| Volcengine Ark | `volcengine` |
| evroc | `evroc` |
| FastRouter | `fastrouter` |
| Tokenify | `tokenify` |
| Isoquant | `isoquant` |
| JZSTOKEN | `jzstoken` |
| Alibaba Coding Plan | `alibaba-coding-plan` |
<!-- PROVIDERS:END -->

## License

MIT
