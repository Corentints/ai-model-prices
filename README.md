# ai-model-prices

[![npm](https://img.shields.io/npm/v/ai-model-prices)](https://www.npmjs.com/package/ai-model-prices)
[![npm downloads](https://img.shields.io/npm/dm/ai-model-prices)](https://www.npmjs.com/package/ai-model-prices)

Pricing data for AI models, typed and kept up to date daily from [models.dev](https://models.dev).

<!-- STATS:START -->
**314 providers · 9456 models · Updated 2026-12-06**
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
| RunInfra | `runinfra` |
| FastRouter | `fastrouter` |
| LithosAI | `lithosai` |
| Perplexity | `perplexity` |
| Novita AI | `novita-ai` |
| Neon | `neon` |
| Kenari | `kenari` |
| PrimaLabs | `primalabs` |
| Inference APIs | `inferenceapis` |
| Alibaba Coding Plan (China) | `alibaba-coding-plan-cn` |
| Fireworks AI | `fireworks-ai` |
| SCX.ai | `scx-ai` |
| Umans AI Coding Plan | `umans-ai-coding-plan` |
| Tencent Coding Plan (China) | `tencent-coding-plan` |
| OrcaRouter | `orcarouter` |
| Azure | `azure` |
| Wafer | `wafer.ai` |
| meraGPT | `meragpt` |
| cheapaimodel | `cheapaimodel` |
| NanoGPT | `nano-gpt` |
| Hetzner | `hetzner` |
| KoRouter | `korouter` |
| AbliteratedLLM | `abliteratedllm` |
| Entrim | `entrim` |
| FrogBot | `frogbot` |
| Nodecode | `nodecode` |
| Merge Gateway | `merge-gateway` |
| Poolside | `poolside` |
| TheRouter | `therouter` |
| Wally | `wally` |
| Zeldoc | `zeldoc` |
| Synthetic | `synthetic` |
| LongCat | `longcat` |
| Claudinio | `claudinio` |
| IO.NET | `io-net` |
| EmpirioLabs AI | `empiriolabs` |
| GraphN | `graphn` |
| AI-ROUTER | `ai-router` |
| JZSTOKEN | `jzstoken` |
| DInference | `dinference` |
| Qiniu | `qiniu-ai` |
| ai& | `aiand` |
| cheapllm.shop | `cheapllm` |
| Keln | `keln` |
| Subconscious | `subconscious` |
| Impossibl | `impossibl` |
| OVHcloud AI Endpoints | `ovhcloud` |
| nokeep | `nokeep` |
| Synthorai | `synthorai` |
| Vultr | `vultr` |
| CoreWeave | `wandb` |
| Munito AI (EU) | `munito-eu` |
| Munito AI | `munito` |
| Jalapeno Cloud | `jalapeno` |
| AI Power Grid | `aipg` |
| Scaleway | `scaleway` |
| Vancine | `vancine` |
| Azure Cognitive Services | `azure-cognitive-services` |
| SiliconFlow (China) | `siliconflow-cn` |
| ProxyStacks Relay | `proxystacks` |
| SCNet Token Plan | `scnet-token-plan` |
| Ollama Cloud | `ollama-cloud` |
| Inferris | `inferris` |
| Tokenify | `tokenify` |
| QVAC | `qvac` |
| STACKIT | `stackit` |
| Augure | `augure` |
| AI/ML API | `aimlapi` |
| TensorX | `tensorx` |
| Ofox | `ofox` |
| D.Run (China) | `drun` |
| LowRouter | `lowrouter` |
| CheapestToken | `cheapest-token` |
| Jiekou.AI | `jiekou` |
| TokenLab | `tokenlab` |
| UncensuredAI | `uncensuredai` |
| 50X | `fiftyx` |
| Kimi For Coding (kimi.ai) | `kimi-code-plan-global` |
| OCI Generative AI | `oci` |
| Requesty | `requesty` |
| Phase Router | `phase` |
| Isoquant | `isoquant` |
| superbot | `superbot-gg` |
| Pareto by Unbiased | `unbiased` |
| KUAE Cloud Coding Plan | `kuae-cloud-coding-plan` |
| Tinfoil | `tinfoil` |
| Opper | `opper` |
| Adaption | `adaption` |
| Bailing | `bailing` |
| watsonx.ai | `watsonx` |
| Berget.AI | `berget` |
| Verda | `verda` |
| Token Harbor | `tokenharbor` |
| ClinePass | `cline-pass` |
| Sakana AI | `sakana` |
| BytePlus ModelArk | `byteplus` |
| Cerebras | `cerebras` |
| Inceptron | `inceptron` |
| OpenReason | `openreason` |
| LucidQuery | `lucidquery` |
| EBCloud | `ebcloud` |
| Auriko | `auriko` |
| AKI.IO | `aki-io` |
| RuAPI | `ruapi` |
| Z.AI Coding Plan | `zai-coding-plan` |
| Inference | `inference` |
| GitLab Duo | `gitlab` |
| Liquid Inference | `liquid` |
| Alibaba Token Plan | `alibaba-token-plan` |
| Vercel AI Gateway | `vercel` |
| Adzuki AI | `adzuki` |
| Bumo Router | `bumo` |
| Groq | `groq` |
| AMD Token Factory (China) | `amd` |
| Infersia | `infersia` |
| Arcee | `arcee` |
| Ambient | `ambient` |
| submodel | `submodel` |
| CloudFerro Sherlock | `cloudferro-sherlock` |
| Zhipu AI Coding Plan | `zhipuai-coding-plan` |
| Autarcho | `autarcho` |
| Z.AI | `zai` |
| Moneo | `moneo` |
| Moark | `moark` |
| SambaNova | `sambanova` |
| Xiaomi | `xiaomi` |
| Xiaomi Token Plan (Singapore) | `xiaomi-token-plan-sgp` |
| Oathbreaker AI | `oathbreaker` |
| StepFun (Global) | `stepfun-ai` |
| Databricks | `databricks` |
| Kunavo | `kunavo` |
| Meta | `meta` |
| AIGROW | `aigrow` |
| Aixy | `aixy` |
| MiniMax Token Plan (minimax.io) | `minimax-coding-plan` |
| Refuseless | `refuseless` |
| Morph | `morph` |
| SubQ | `subq` |
| Pioneer | `pioneer` |
| Zro | `zro` |
| Mallard AI | `mallard` |
| IteraCompute | `iteracompute` |
| CedarLLM | `cedarllm` |
| Umans AI | `umans-ai` |
| Atomic Chat | `atomic-chat` |
| Perplexity Agent | `perplexity-agent` |
| InferX | `inferx` |
| TokenRouter | `tokenrouter` |
| NaN | `nan` |
| Ezkielyna | `ezkielyna` |
| Nebius Token Factory | `nebius` |
| Reflection | `reflection` |
| Cloudflare AI Gateway | `cloudflare-ai-gateway` |
| ZenMux | `zenmux` |
| Hugging Face | `huggingface` |
| OpenCode | `opencode` |
| Hopper | `hopper` |
| Deep Infra | `deepinfra` |
| HUMAIN | `humain` |
| Lynkr | `lynkr` |
| Logits | `logits` |
| Vertex (Anthropic) | `google-vertex-anthropic` |
| GitHub Copilot | `github-copilot` |
| Rayline | `rayline` |
| Frequency | `frequency` |
| SiliconFlow | `siliconflow` |
| NeoSmith | `neosmith` |
| Prime Inference | `prime` |
| JoinGonka | `joingonka` |
| Xiaomi Token Plan (Europe) | `xiaomi-token-plan-ams` |
| HPC-AI | `hpc-ai` |
| MiniMax Token Plan (minimax.cn) | `minimax-cn-coding-plan` |
| Infomaniak | `infomaniak` |
| AnonRouter | `anonrouter` |
| StepFun (China) | `stepfun` |
| SandBase | `sandbase` |
| Modelis | `modelis` |
| DotHoosh | `dothoosh` |
| AIHubMix | `aihubmix` |
| Outer Labs | `outerlabs` |
| Mistral | `mistral` |
| Vispark | `vispark` |
| LMStudio | `lmstudio` |
| MiniMax (minimax.io) | `minimax` |
| CloudCode.ONE | `cloudcode` |
| Friendli | `friendli` |
| Teapot Router | `teapot-router` |
| Bee by HEOSSI | `bee` |
| Poe | `poe` |
| Tencent Token Plan | `tencent-token-plan` |
| Amazon Bedrock | `amazon-bedrock` |
| LLM Gateway | `llmgateway-providers` |
| Xiaomi Token Plan (China) | `xiaomi-token-plan-cn` |
| Bothub | `bothub` |
| Moonshot AI | `moonshotai` |
| SAGG | `sagg` |
| Standard Compute | `standardcompute` |
| Huawei Cloud MAAS | `huawei-maas` |
| Alibaba | `alibaba` |
| Google | `google` |
| Xpersona | `xpersona` |
| Cohere | `cohere` |
| xAI | `xai` |
| Runcrate | `runcrate` |
| QiHang | `qihang-ai` |
| stepping stone AG | `stepping-stone` |
| CoralBricks | `coralbricks` |
| TokenGo | `tokengo` |
| Watt Cloud | `watt` |
| Volcengine Ark | `volcengine` |
| Confidential AI | `confidential-ai` |
| AMD Token Lab (Global) | `amd-tokenlab` |
| TeamoRouter | `teamorouter` |
| Gisoo | `gisoo` |
| UnoRouter | `unorouter` |
| Inception | `inception` |
| Agnes AI | `agnes` |
| Pareto Inference | `pareto` |
| Fortytwo | `fortytwo` |
| MiniMax (minimax.cn) | `minimax-cn` |
| Inference Cooperative | `inference-coop` |
| Kimi For Coding (kimi.com) | `kimi-code-plan-cn` |
| Echo | `echo` |
| Vertex | `google-vertex` |
| Doubleword | `doubleword` |
| Powerspring | `powerspring` |
| Cloudflare Workers AI | `cloudflare-workers-ai` |
| DeepSeek | `deepseek` |
| Zenifra | `zenifra` |
| Moonshot AI (China) | `moonshotai-cn` |
| Tenstorrent | `tenstorrent` |
| xxapi | `xxapi` |
| engy | `engy` |
| klokintegration.se | `klokintegration` |
| Venice AI | `venice` |
| CrossModel | `crossmodel` |
| Crusoe | `crusoe` |
| Baseten | `baseten` |
| Tencent TokenHub | `tencent-tokenhub` |
| SaladCloud AI Gateway | `salad-cloud` |
| Alibaba (China) | `alibaba-cn` |
| Pendra | `pendra` |
| Kimchi Inference | `kimchi` |
| Together AI | `togetherai` |
| Alibaba Coding Plan | `alibaba-coding-plan` |
| Hubris | `hubris` |
| DevPass (LLM Gateway) | `llmgateway` |
| Upstage | `upstage` |
| Kosmik Compute | `kosmik` |
| Abacus | `abacus` |
| FreeModel | `freemodel` |
| Sarvam AI | `sarvam` |
| Thinking Machines | `thinkingmachines` |
| Eden AI | `edenai` |
| InferAll | `inferall` |
| ainetcafe | `ainetcafe` |
| Infer by Flow7 | `infer` |
| SAP AI Core | `sap-ai-core` |
| evroc | `evroc` |
| Anthropic | `anthropic` |
| Volcengine Ark Coding Plan | `volcengine-coding-plan` |
| Modular | `modular` |
| LLMTR | `llmtr` |
| abliteration.ai | `abliteration-ai` |
| Privatemode | `privatemode-ai` |
| TokenWatt | `tokenwatt` |
| CommandCode | `commandcode` |
| 302.AI | `302ai` |
| GMI Cloud | `gmicloud` |
| Cortecs | `cortecs` |
| above.dev | `above` |
| ZeroGPU | `zerogpu` |
| Meganova | `meganova` |
| Regolo AI | `regolo-ai` |
| Nova | `nova` |
| Unrestricted | `unrestricted` |
| Kitani | `kitani` |
| APIKO | `apiko` |
| SOKKAN Router | `sokkan` |
| Helicone | `helicone` |
| Inco | `inco` |
| Modal | `modal` |
| Zhipu AI | `zhipuai` |
| SparrowCodes | `sparrowcodes` |
| OpenCode Go | `opencode-go` |
| routing.run | `routing-run` |
| OpenAI | `openai` |
| Concentrate | `concentrate` |
| Charm Hyper | `hyper` |
| GreenPT | `greenpt` |
| ModelScope | `modelscope` |
| Nvidia | `nvidia` |
| Wallaby | `wallaby` |
| Hostinger Router | `hostinger-router` |
| Mixlayer | `mixlayer` |
| Alibaba Token Plan (China) | `alibaba-token-plan-cn` |
| Chutes | `chutes` |
| Melious | `melious` |
| Kilo Gateway | `kilo` |
| OpenRouter | `openrouter` |
| SenseNova (China) | `sensenova` |
| UplinkSwitch | `uplinkswitch` |
| Snowflake Cortex | `snowflake-cortex` |
| Boundless | `boundless` |
| DigitalOcean | `digitalocean` |
| Vivgrid | `vivgrid` |
| Lyceum | `lyceum` |
| Phala | `phala` |
| Obscurify.ai | `obscurify` |
| ParalonCloud | `paraloncloud` |
| NEAR AI Cloud | `nearai` |
| DaoXE | `daoxe` |
| Neuralwatt | `neuralwatt` |
| Klavo AI | `klavo` |
<!-- PROVIDERS:END -->

## License

MIT
