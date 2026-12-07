# ai-model-prices

[![npm](https://img.shields.io/npm/v/ai-model-prices)](https://www.npmjs.com/package/ai-model-prices)
[![npm downloads](https://img.shields.io/npm/dm/ai-model-prices)](https://www.npmjs.com/package/ai-model-prices)

Pricing data for AI models, typed and kept up to date daily from [models.dev](https://models.dev).

<!-- STATS:START -->
**314 providers · 9459 models · Updated 2026-12-07**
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
| OpenReason | `openreason` |
| Outer Labs | `outerlabs` |
| Klavo AI | `klavo` |
| Inference APIs | `inferenceapis` |
| TokenLab | `tokenlab` |
| Ollama Cloud | `ollama-cloud` |
| JoinGonka | `joingonka` |
| Atomic Chat | `atomic-chat` |
| DaoXE | `daoxe` |
| Verda | `verda` |
| UncensuredAI | `uncensuredai` |
| Kosmik Compute | `kosmik` |
| Bee by HEOSSI | `bee` |
| Doubleword | `doubleword` |
| Inference Cooperative | `inference-coop` |
| GraphN | `graphn` |
| Auriko | `auriko` |
| Lyceum | `lyceum` |
| RunInfra | `runinfra` |
| Rayline | `rayline` |
| UnoRouter | `unorouter` |
| Azure | `azure` |
| GMI Cloud | `gmicloud` |
| TokenWatt | `tokenwatt` |
| OpenCode Go | `opencode-go` |
| RuAPI | `ruapi` |
| cheapllm.shop | `cheapllm` |
| LithosAI | `lithosai` |
| Regolo AI | `regolo-ai` |
| FreeModel | `freemodel` |
| Alibaba Token Plan (China) | `alibaba-token-plan-cn` |
| OpenRouter | `openrouter` |
| Umans AI | `umans-ai` |
| Prime Inference | `prime` |
| superbot | `superbot-gg` |
| ClinePass | `cline-pass` |
| Echo | `echo` |
| Arcee | `arcee` |
| Kimi For Coding (kimi.com) | `kimi-code-plan-cn` |
| Impossibl | `impossibl` |
| Morph | `morph` |
| Hubris | `hubris` |
| SaladCloud AI Gateway | `salad-cloud` |
| Snowflake Cortex | `snowflake-cortex` |
| Upstage | `upstage` |
| Augure | `augure` |
| Alibaba (China) | `alibaba-cn` |
| Azure Cognitive Services | `azure-cognitive-services` |
| SambaNova | `sambanova` |
| 302.AI | `302ai` |
| stepping stone AG | `stepping-stone` |
| ParalonCloud | `paraloncloud` |
| TheRouter | `therouter` |
| Standard Compute | `standardcompute` |
| Vertex (Anthropic) | `google-vertex-anthropic` |
| ProxyStacks Relay | `proxystacks` |
| Munito AI (EU) | `munito-eu` |
| Meta | `meta` |
| Synthorai | `synthorai` |
| LLMTR | `llmtr` |
| Moonshot AI | `moonshotai` |
| Huawei Cloud MAAS | `huawei-maas` |
| CoreWeave | `wandb` |
| BytePlus ModelArk | `byteplus` |
| Vispark | `vispark` |
| TeamoRouter | `teamorouter` |
| Pioneer | `pioneer` |
| routing.run | `routing-run` |
| Xiaomi | `xiaomi` |
| watsonx.ai | `watsonx` |
| FastRouter | `fastrouter` |
| SAP AI Core | `sap-ai-core` |
| Merge Gateway | `merge-gateway` |
| QiHang | `qihang-ai` |
| StepFun (China) | `stepfun` |
| Mallard AI | `mallard` |
| LMStudio | `lmstudio` |
| Wallaby | `wallaby` |
| CommandCode | `commandcode` |
| AIHubMix | `aihubmix` |
| APIKO | `apiko` |
| MiniMax Token Plan (minimax.io) | `minimax-coding-plan` |
| Groq | `groq` |
| Lynkr | `lynkr` |
| Mistral | `mistral` |
| Wafer | `wafer.ai` |
| Friendli | `friendli` |
| PrimaLabs | `primalabs` |
| AI/ML API | `aimlapi` |
| Infomaniak | `infomaniak` |
| Google | `google` |
| Tenstorrent | `tenstorrent` |
| Powerspring | `powerspring` |
| Pendra | `pendra` |
| NaN | `nan` |
| Vivgrid | `vivgrid` |
| xAI | `xai` |
| Kimi For Coding (kimi.ai) | `kimi-code-plan-global` |
| Alibaba Coding Plan (China) | `alibaba-coding-plan-cn` |
| KUAE Cloud Coding Plan | `kuae-cloud-coding-plan` |
| AKI.IO | `aki-io` |
| xxapi | `xxapi` |
| InferAll | `inferall` |
| Munito AI | `munito` |
| FrogBot | `frogbot` |
| StepFun (Global) | `stepfun-ai` |
| Reflection | `reflection` |
| Zhipu AI Coding Plan | `zhipuai-coding-plan` |
| Nvidia | `nvidia` |
| LowRouter | `lowrouter` |
| SOKKAN Router | `sokkan` |
| Jiekou.AI | `jiekou` |
| evroc | `evroc` |
| Pareto by Unbiased | `unbiased` |
| Moonshot AI (China) | `moonshotai-cn` |
| Cerebras | `cerebras` |
| Token Harbor | `tokenharbor` |
| Confidential AI | `confidential-ai` |
| DotHoosh | `dothoosh` |
| Fortytwo | `fortytwo` |
| Subconscious | `subconscious` |
| Moneo | `moneo` |
| Tokenify | `tokenify` |
| Boundless | `boundless` |
| Inception | `inception` |
| Charm Hyper | `hyper` |
| Adzuki AI | `adzuki` |
| Logits | `logits` |
| Perplexity Agent | `perplexity-agent` |
| EBCloud | `ebcloud` |
| Autarcho | `autarcho` |
| GreenPT | `greenpt` |
| Jalapeno Cloud | `jalapeno` |
| SiliconFlow (China) | `siliconflow-cn` |
| Bailing | `bailing` |
| OpenAI | `openai` |
| Bothub | `bothub` |
| Z.AI | `zai` |
| DevPass (LLM Gateway) | `llmgateway` |
| Synthetic | `synthetic` |
| Volcengine Ark Coding Plan | `volcengine-coding-plan` |
| TensorX | `tensorx` |
| SCX.ai | `scx-ai` |
| Zhipu AI | `zhipuai` |
| TokenGo | `tokengo` |
| Obscurify.ai | `obscurify` |
| STACKIT | `stackit` |
| Oathbreaker AI | `oathbreaker` |
| Deep Infra | `deepinfra` |
| Cloudflare Workers AI | `cloudflare-workers-ai` |
| DInference | `dinference` |
| Sarvam AI | `sarvam` |
| 50X | `fiftyx` |
| Hostinger Router | `hostinger-router` |
| D.Run (China) | `drun` |
| DigitalOcean | `digitalocean` |
| cheapaimodel | `cheapaimodel` |
| MiniMax (minimax.io) | `minimax` |
| QVAC | `qvac` |
| AbliteratedLLM | `abliteratedllm` |
| AnonRouter | `anonrouter` |
| MiniMax (minimax.cn) | `minimax-cn` |
| OCI Generative AI | `oci` |
| Mixlayer | `mixlayer` |
| Nebius Token Factory | `nebius` |
| Moark | `moark` |
| SAGG | `sagg` |
| AIGROW | `aigrow` |
| Ambient | `ambient` |
| Isoquant | `isoquant` |
| MiniMax Token Plan (minimax.cn) | `minimax-cn-coding-plan` |
| Tinfoil | `tinfoil` |
| Inco | `inco` |
| ZenMux | `zenmux` |
| Zeldoc | `zeldoc` |
| HUMAIN | `humain` |
| SCNet Token Plan | `scnet-token-plan` |
| Kimchi Inference | `kimchi` |
| engy | `engy` |
| AI-ROUTER | `ai-router` |
| Neon | `neon` |
| AI Power Grid | `aipg` |
| EmpirioLabs AI | `empiriolabs` |
| JZSTOKEN | `jzstoken` |
| Melious | `melious` |
| Poe | `poe` |
| LucidQuery | `lucidquery` |
| Kilo Gateway | `kilo` |
| Infersia | `infersia` |
| SiliconFlow | `siliconflow` |
| AMD Token Factory (China) | `amd` |
| Watt Cloud | `watt` |
| Xiaomi Token Plan (Europe) | `xiaomi-token-plan-ams` |
| Amazon Bedrock | `amazon-bedrock` |
| Fireworks AI | `fireworks-ai` |
| Venice AI | `venice` |
| IO.NET | `io-net` |
| Cortecs | `cortecs` |
| CloudCode.ONE | `cloudcode` |
| OpenCode | `opencode` |
| SubQ | `subq` |
| Vercel AI Gateway | `vercel` |
| Cohere | `cohere` |
| Hetzner | `hetzner` |
| meraGPT | `meragpt` |
| Runcrate | `runcrate` |
| ModelScope | `modelscope` |
| SenseNova (China) | `sensenova` |
| Requesty | `requesty` |
| ZeroGPU | `zerogpu` |
| Qiniu | `qiniu-ai` |
| Xiaomi Token Plan (China) | `xiaomi-token-plan-cn` |
| CoralBricks | `coralbricks` |
| Phala | `phala` |
| Modal | `modal` |
| CrossModel | `crossmodel` |
| Wally | `wally` |
| Claudinio | `claudinio` |
| Privatemode | `privatemode-ai` |
| TokenRouter | `tokenrouter` |
| ai& | `aiand` |
| Nodecode | `nodecode` |
| Phase Router | `phase` |
| Abacus | `abacus` |
| Gisoo | `gisoo` |
| klokintegration.se | `klokintegration` |
| GitLab Duo | `gitlab` |
| Zro | `zro` |
| Tencent Token Plan | `tencent-token-plan` |
| Cloudflare AI Gateway | `cloudflare-ai-gateway` |
| Bumo Router | `bumo` |
| CedarLLM | `cedarllm` |
| Helicone | `helicone` |
| Kenari | `kenari` |
| Tencent Coding Plan (China) | `tencent-coding-plan` |
| Volcengine Ark | `volcengine` |
| submodel | `submodel` |
| Tencent TokenHub | `tencent-tokenhub` |
| UplinkSwitch | `uplinkswitch` |
| Kitani | `kitani` |
| SparrowCodes | `sparrowcodes` |
| LongCat | `longcat` |
| Chutes | `chutes` |
| AMD Token Lab (Global) | `amd-tokenlab` |
| OVHcloud AI Endpoints | `ovhcloud` |
| nokeep | `nokeep` |
| Vertex | `google-vertex` |
| NeoSmith | `neosmith` |
| Nova | `nova` |
| abliteration.ai | `abliteration-ai` |
| Umans AI Coding Plan | `umans-ai-coding-plan` |
| Unrestricted | `unrestricted` |
| Xiaomi Token Plan (Singapore) | `xiaomi-token-plan-sgp` |
| DeepSeek | `deepseek` |
| Keln | `keln` |
| above.dev | `above` |
| Crusoe | `crusoe` |
| Alibaba Coding Plan | `alibaba-coding-plan` |
| Modular | `modular` |
| Teapot Router | `teapot-router` |
| Infer by Flow7 | `infer` |
| OrcaRouter | `orcarouter` |
| Inceptron | `inceptron` |
| NanoGPT | `nano-gpt` |
| Ofox | `ofox` |
| Alibaba Token Plan | `alibaba-token-plan` |
| Entrim | `entrim` |
| Agnes AI | `agnes` |
| Xpersona | `xpersona` |
| Inference | `inference` |
| Adaption | `adaption` |
| CloudFerro Sherlock | `cloudferro-sherlock` |
| Poolside | `poolside` |
| Hugging Face | `huggingface` |
| Hopper | `hopper` |
| IteraCompute | `iteracompute` |
| InferX | `inferx` |
| Ezkielyna | `ezkielyna` |
| Meganova | `meganova` |
| Frequency | `frequency` |
| Novita AI | `novita-ai` |
| Alibaba | `alibaba` |
| CheapestToken | `cheapest-token` |
| Opper | `opper` |
| Modelis | `modelis` |
| Eden AI | `edenai` |
| Concentrate | `concentrate` |
| NEAR AI Cloud | `nearai` |
| Scaleway | `scaleway` |
| Anthropic | `anthropic` |
| Sakana AI | `sakana` |
| Pareto Inference | `pareto` |
| Together AI | `togetherai` |
| Aixy | `aixy` |
| Neuralwatt | `neuralwatt` |
| Refuseless | `refuseless` |
| Berget.AI | `berget` |
| Baseten | `baseten` |
| Vancine | `vancine` |
| Perplexity | `perplexity` |
| Zenifra | `zenifra` |
| Z.AI Coding Plan | `zai-coding-plan` |
| LLM Gateway | `llmgateway-providers` |
| Databricks | `databricks` |
| GitHub Copilot | `github-copilot` |
| HPC-AI | `hpc-ai` |
| ainetcafe | `ainetcafe` |
| Liquid Inference | `liquid` |
| Inferris | `inferris` |
| Kunavo | `kunavo` |
| Thinking Machines | `thinkingmachines` |
| KoRouter | `korouter` |
| SandBase | `sandbase` |
| Vultr | `vultr` |
<!-- PROVIDERS:END -->

## License

MIT
