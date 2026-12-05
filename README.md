# ai-model-prices

[![npm](https://img.shields.io/npm/v/ai-model-prices)](https://www.npmjs.com/package/ai-model-prices)
[![npm downloads](https://img.shields.io/npm/dm/ai-model-prices)](https://www.npmjs.com/package/ai-model-prices)

Pricing data for AI models, typed and kept up to date daily from [models.dev](https://models.dev).

<!-- STATS:START -->
**314 providers · 9446 models · Updated 2026-12-05**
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
| BytePlus ModelArk | `byteplus` |
| Pendra | `pendra` |
| DeepSeek | `deepseek` |
| Mistral | `mistral` |
| TensorX | `tensorx` |
| LowRouter | `lowrouter` |
| Alibaba (China) | `alibaba-cn` |
| ModelScope | `modelscope` |
| Tencent TokenHub | `tencent-tokenhub` |
| Tokenify | `tokenify` |
| Hugging Face | `huggingface` |
| Nebius Token Factory | `nebius` |
| Gisoo | `gisoo` |
| xxapi | `xxapi` |
| SCX.ai | `scx-ai` |
| Neuralwatt | `neuralwatt` |
| Moonshot AI | `moonshotai` |
| Zhipu AI | `zhipuai` |
| EmpirioLabs AI | `empiriolabs` |
| Vertex (Anthropic) | `google-vertex-anthropic` |
| Outer Labs | `outerlabs` |
| Phase Router | `phase` |
| Anthropic | `anthropic` |
| Inceptron | `inceptron` |
| QiHang | `qihang-ai` |
| Venice AI | `venice` |
| DInference | `dinference` |
| Moonshot AI (China) | `moonshotai-cn` |
| Zhipu AI Coding Plan | `zhipuai-coding-plan` |
| UplinkSwitch | `uplinkswitch` |
| TokenWatt | `tokenwatt` |
| Sarvam AI | `sarvam` |
| JoinGonka | `joingonka` |
| AI Power Grid | `aipg` |
| Echo | `echo` |
| CrossModel | `crossmodel` |
| StepFun (China) | `stepfun` |
| Token Harbor | `tokenharbor` |
| Impossibl | `impossibl` |
| Tinfoil | `tinfoil` |
| Hetzner | `hetzner` |
| Privatemode | `privatemode-ai` |
| Modelis | `modelis` |
| Vercel AI Gateway | `vercel` |
| Boundless | `boundless` |
| GitLab Duo | `gitlab` |
| Baseten | `baseten` |
| LithosAI | `lithosai` |
| Ambient | `ambient` |
| InferX | `inferx` |
| Subconscious | `subconscious` |
| Hopper | `hopper` |
| CoralBricks | `coralbricks` |
| Poe | `poe` |
| Kenari | `kenari` |
| Alibaba Coding Plan (China) | `alibaba-coding-plan-cn` |
| NaN | `nan` |
| CheapestToken | `cheapest-token` |
| klokintegration.se | `klokintegration` |
| Arcee | `arcee` |
| Adaption | `adaption` |
| Alibaba Token Plan (China) | `alibaba-token-plan-cn` |
| Google | `google` |
| IO.NET | `io-net` |
| QVAC | `qvac` |
| Ezkielyna | `ezkielyna` |
| Xiaomi Token Plan (China) | `xiaomi-token-plan-cn` |
| FrogBot | `frogbot` |
| Eden AI | `edenai` |
| ainetcafe | `ainetcafe` |
| Databricks | `databricks` |
| Inference APIs | `inferenceapis` |
| ClinePass | `cline-pass` |
| Modular | `modular` |
| Vertex | `google-vertex` |
| Moneo | `moneo` |
| FastRouter | `fastrouter` |
| CloudCode.ONE | `cloudcode` |
| MiniMax (minimax.cn) | `minimax-cn` |
| Claudinio | `claudinio` |
| TokenRouter | `tokenrouter` |
| Melious | `melious` |
| GMI Cloud | `gmicloud` |
| AI-ROUTER | `ai-router` |
| DotHoosh | `dothoosh` |
| Umans AI | `umans-ai` |
| Kosmik Compute | `kosmik` |
| Zro | `zro` |
| AI/ML API | `aimlapi` |
| Perplexity Agent | `perplexity-agent` |
| Meta | `meta` |
| FreeModel | `freemodel` |
| AMD Token Lab (Global) | `amd-tokenlab` |
| LongCat | `longcat` |
| Tencent Token Plan | `tencent-token-plan` |
| Watt Cloud | `watt` |
| Jalapeno Cloud | `jalapeno` |
| Cortecs | `cortecs` |
| Vispark | `vispark` |
| Synthorai | `synthorai` |
| Confidential AI | `confidential-ai` |
| Cerebras | `cerebras` |
| 302.AI | `302ai` |
| OCI Generative AI | `oci` |
| Cohere | `cohere` |
| superbot | `superbot-gg` |
| Tencent Coding Plan (China) | `tencent-coding-plan` |
| Atomic Chat | `atomic-chat` |
| Crusoe | `crusoe` |
| Vivgrid | `vivgrid` |
| Sakana AI | `sakana` |
| Volcengine Ark Coding Plan | `volcengine-coding-plan` |
| Pareto by Unbiased | `unbiased` |
| Aixy | `aixy` |
| Wafer | `wafer.ai` |
| Inference Cooperative | `inference-coop` |
| Cloudflare Workers AI | `cloudflare-workers-ai` |
| NEAR AI Cloud | `nearai` |
| Augure | `augure` |
| Berget.AI | `berget` |
| NanoGPT | `nano-gpt` |
| Keln | `keln` |
| Xpersona | `xpersona` |
| Nvidia | `nvidia` |
| SCNet Token Plan | `scnet-token-plan` |
| Phala | `phala` |
| Kimi For Coding (kimi.ai) | `kimi-code-plan-global` |
| PrimaLabs | `primalabs` |
| Auriko | `auriko` |
| SOKKAN Router | `sokkan` |
| GreenPT | `greenpt` |
| Thinking Machines | `thinkingmachines` |
| Neon | `neon` |
| InferAll | `inferall` |
| Verda | `verda` |
| above.dev | `above` |
| Entrim | `entrim` |
| Azure Cognitive Services | `azure-cognitive-services` |
| DigitalOcean | `digitalocean` |
| Alibaba | `alibaba` |
| DevPass (LLM Gateway) | `llmgateway` |
| HUMAIN | `humain` |
| Synthetic | `synthetic` |
| EBCloud | `ebcloud` |
| Mallard AI | `mallard` |
| Groq | `groq` |
| Infomaniak | `infomaniak` |
| OpenRouter | `openrouter` |
| SubQ | `subq` |
| Amazon Bedrock | `amazon-bedrock` |
| Adzuki AI | `adzuki` |
| Hubris | `hubris` |
| CloudFerro Sherlock | `cloudferro-sherlock` |
| Novita AI | `novita-ai` |
| routing.run | `routing-run` |
| ZeroGPU | `zerogpu` |
| Tenstorrent | `tenstorrent` |
| APIKO | `apiko` |
| Oathbreaker AI | `oathbreaker` |
| Merge Gateway | `merge-gateway` |
| Unrestricted | `unrestricted` |
| SAP AI Core | `sap-ai-core` |
| D.Run (China) | `drun` |
| JZSTOKEN | `jzstoken` |
| Runcrate | `runcrate` |
| Meganova | `meganova` |
| Fireworks AI | `fireworks-ai` |
| KUAE Cloud Coding Plan | `kuae-cloud-coding-plan` |
| Chutes | `chutes` |
| HPC-AI | `hpc-ai` |
| Cloudflare AI Gateway | `cloudflare-ai-gateway` |
| SiliconFlow | `siliconflow` |
| TheRouter | `therouter` |
| Helicone | `helicone` |
| OpenAI | `openai` |
| KoRouter | `korouter` |
| ZenMux | `zenmux` |
| STACKIT | `stackit` |
| Inception | `inception` |
| Alibaba Coding Plan | `alibaba-coding-plan` |
| Snowflake Cortex | `snowflake-cortex` |
| Nova | `nova` |
| DaoXE | `daoxe` |
| Kimi For Coding (kimi.com) | `kimi-code-plan-cn` |
| LucidQuery | `lucidquery` |
| Agnes AI | `agnes` |
| Upstage | `upstage` |
| CedarLLM | `cedarllm` |
| AnonRouter | `anonrouter` |
| GitHub Copilot | `github-copilot` |
| xAI | `xai` |
| OpenCode | `opencode` |
| stepping stone AG | `stepping-stone` |
| Vultr | `vultr` |
| Kunavo | `kunavo` |
| Kitani | `kitani` |
| TokenGo | `tokengo` |
| UncensuredAI | `uncensuredai` |
| CommandCode | `commandcode` |
| Isoquant | `isoquant` |
| ParalonCloud | `paraloncloud` |
| Z.AI Coding Plan | `zai-coding-plan` |
| Requesty | `requesty` |
| engy | `engy` |
| UnoRouter | `unorouter` |
| Xiaomi Token Plan (Singapore) | `xiaomi-token-plan-sgp` |
| Moark | `moark` |
| Ollama Cloud | `ollama-cloud` |
| cheapllm.shop | `cheapllm` |
| AIHubMix | `aihubmix` |
| AKI.IO | `aki-io` |
| Ofox | `ofox` |
| Munito AI | `munito` |
| RuAPI | `ruapi` |
| Pareto Inference | `pareto` |
| Modal | `modal` |
| Charm Hyper | `hyper` |
| Zenifra | `zenifra` |
| SaladCloud AI Gateway | `salad-cloud` |
| Mixlayer | `mixlayer` |
| Klavo AI | `klavo` |
| Obscurify.ai | `obscurify` |
| Infersia | `infersia` |
| Nodecode | `nodecode` |
| Reflection | `reflection` |
| Together AI | `togetherai` |
| Autarcho | `autarcho` |
| AbliteratedLLM | `abliteratedllm` |
| Morph | `morph` |
| Powerspring | `powerspring` |
| Teapot Router | `teapot-router` |
| Wallaby | `wallaby` |
| meraGPT | `meragpt` |
| Wally | `wally` |
| Perplexity | `perplexity` |
| AMD Token Factory (China) | `amd` |
| SparrowCodes | `sparrowcodes` |
| Jiekou.AI | `jiekou` |
| TokenLab | `tokenlab` |
| SandBase | `sandbase` |
| NeoSmith | `neosmith` |
| Prime Inference | `prime` |
| Refuseless | `refuseless` |
| Bee by HEOSSI | `bee` |
| Umans AI Coding Plan | `umans-ai-coding-plan` |
| TeamoRouter | `teamorouter` |
| Azure | `azure` |
| Xiaomi | `xiaomi` |
| MiniMax Token Plan (minimax.cn) | `minimax-cn-coding-plan` |
| Alibaba Token Plan | `alibaba-token-plan` |
| StepFun (Global) | `stepfun-ai` |
| cheapaimodel | `cheapaimodel` |
| SambaNova | `sambanova` |
| Frequency | `frequency` |
| SAGG | `sagg` |
| Xiaomi Token Plan (Europe) | `xiaomi-token-plan-ams` |
| CoreWeave | `wandb` |
| GraphN | `graphn` |
| submodel | `submodel` |
| Bumo Router | `bumo` |
| RunInfra | `runinfra` |
| OpenReason | `openreason` |
| Concentrate | `concentrate` |
| Z.AI | `zai` |
| Volcengine Ark | `volcengine` |
| ProxyStacks Relay | `proxystacks` |
| SiliconFlow (China) | `siliconflow-cn` |
| LMStudio | `lmstudio` |
| Poolside | `poolside` |
| Bothub | `bothub` |
| Rayline | `rayline` |
| Bailing | `bailing` |
| Inferris | `inferris` |
| IteraCompute | `iteracompute` |
| Scaleway | `scaleway` |
| Doubleword | `doubleword` |
| Lynkr | `lynkr` |
| MiniMax (minimax.io) | `minimax` |
| Fortytwo | `fortytwo` |
| Huawei Cloud MAAS | `huawei-maas` |
| ai& | `aiand` |
| Infer by Flow7 | `infer` |
| Opper | `opper` |
| OpenCode Go | `opencode-go` |
| Kimchi Inference | `kimchi` |
| Abacus | `abacus` |
| Friendli | `friendli` |
| LLMTR | `llmtr` |
| Lyceum | `lyceum` |
| Vancine | `vancine` |
| Pioneer | `pioneer` |
| nokeep | `nokeep` |
| SenseNova (China) | `sensenova` |
| Regolo AI | `regolo-ai` |
| Standard Compute | `standardcompute` |
| Qiniu | `qiniu-ai` |
| Liquid Inference | `liquid` |
| evroc | `evroc` |
| 50X | `fiftyx` |
| Munito AI (EU) | `munito-eu` |
| MiniMax Token Plan (minimax.io) | `minimax-coding-plan` |
| watsonx.ai | `watsonx` |
| OVHcloud AI Endpoints | `ovhcloud` |
| LLM Gateway | `llmgateway-providers` |
| Logits | `logits` |
| abliteration.ai | `abliteration-ai` |
| Kilo Gateway | `kilo` |
| Inco | `inco` |
| Hostinger Router | `hostinger-router` |
| Zeldoc | `zeldoc` |
| OrcaRouter | `orcarouter` |
| AIGROW | `aigrow` |
| Deep Infra | `deepinfra` |
| Inference | `inference` |
<!-- PROVIDERS:END -->

## License

MIT
