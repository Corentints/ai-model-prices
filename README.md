# ai-model-prices

[![npm](https://img.shields.io/npm/v/ai-model-prices)](https://www.npmjs.com/package/ai-model-prices)
[![npm downloads](https://img.shields.io/npm/dm/ai-model-prices)](https://www.npmjs.com/package/ai-model-prices)

Pricing data for AI models, typed and kept up to date daily from [models.dev](https://models.dev).

<!-- STATS:START -->
**316 providers · 9585 models · Updated 2026-12-08**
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
| OrcaRouter | `orcarouter` |
| LMStudio | `lmstudio` |
| Verda | `verda` |
| Berget.AI | `berget` |
| Zro | `zro` |
| SiliconFlow (China) | `siliconflow-cn` |
| Vispark | `vispark` |
| Kitani | `kitani` |
| Crusoe | `crusoe` |
| QVAC | `qvac` |
| SubQ | `subq` |
| SAGG | `sagg` |
| OVHcloud AI Endpoints | `ovhcloud` |
| AI-ROUTER | `ai-router` |
| Inference APIs | `inferenceapis` |
| Regolo AI | `regolo-ai` |
| Volcengine Ark | `volcengine` |
| Kimchi Inference | `kimchi` |
| Unrestricted | `unrestricted` |
| Refuseless | `refuseless` |
| Doubleword | `doubleword` |
| Cortecs | `cortecs` |
| Umans AI | `umans-ai` |
| DInference | `dinference` |
| Adaption | `adaption` |
| Kunavo | `kunavo` |
| Atomic Chat | `atomic-chat` |
| Inception | `inception` |
| Meganova | `meganova` |
| Ofox | `ofox` |
| HUMAIN | `humain` |
| Venice AI | `venice` |
| SambaNova | `sambanova` |
| GraphN | `graphn` |
| SandBase | `sandbase` |
| Gnani AI | `gnani` |
| Nodecode | `nodecode` |
| TheRouter | `therouter` |
| Phase Router | `phase` |
| APIKO | `apiko` |
| Z.AI Coding Plan | `zai-coding-plan` |
| Moneo | `moneo` |
| Zhipu AI | `zhipuai` |
| DigitalOcean | `digitalocean` |
| Poe | `poe` |
| FreeModel | `freemodel` |
| TokenWatt | `tokenwatt` |
| Sakana AI | `sakana` |
| SayGM | `saygm` |
| Merge Gateway | `merge-gateway` |
| Perplexity | `perplexity` |
| AIGROW | `aigrow` |
| FastRouter | `fastrouter` |
| Modelis | `modelis` |
| Chutes | `chutes` |
| Fireworks AI | `fireworks-ai` |
| Klavo AI | `klavo` |
| AKI.IO | `aki-io` |
| Meta | `meta` |
| HPC-AI | `hpc-ai` |
| MiniMax Token Plan (minimax.cn) | `minimax-cn-coding-plan` |
| ParalonCloud | `paraloncloud` |
| Aixy | `aixy` |
| Neon | `neon` |
| LongCat | `longcat` |
| Fortytwo | `fortytwo` |
| Modal | `modal` |
| Bailing | `bailing` |
| Infer by Flow7 | `infer` |
| Moonshot AI (China) | `moonshotai-cn` |
| TensorX | `tensorx` |
| EBCloud | `ebcloud` |
| QiHang | `qihang-ai` |
| UplinkSwitch | `uplinkswitch` |
| Mixlayer | `mixlayer` |
| TokenRouter | `tokenrouter` |
| Pendra | `pendra` |
| Alibaba Token Plan | `alibaba-token-plan` |
| CloudFerro Sherlock | `cloudferro-sherlock` |
| Amazon Bedrock | `amazon-bedrock` |
| routing.run | `routing-run` |
| DaoXE | `daoxe` |
| Tencent Token Plan | `tencent-token-plan` |
| Xiaomi Token Plan (Europe) | `xiaomi-token-plan-ams` |
| Alibaba (China) | `alibaba-cn` |
| Frequency | `frequency` |
| Concentrate | `concentrate` |
| ZenMux | `zenmux` |
| StepFun (Global) | `stepfun-ai` |
| GitLab Duo | `gitlab` |
| PrimaLabs | `primalabs` |
| IO.NET | `io-net` |
| Infomaniak | `infomaniak` |
| Standard Compute | `standardcompute` |
| stepping stone AG | `stepping-stone` |
| Auriko | `auriko` |
| Boundless | `boundless` |
| Databricks | `databricks` |
| OCI Generative AI | `oci` |
| Outer Labs | `outerlabs` |
| Adzuki AI | `adzuki` |
| watsonx.ai | `watsonx` |
| Phala | `phala` |
| Wafer | `wafer.ai` |
| Hopper | `hopper` |
| Qiniu | `qiniu-ai` |
| Alibaba Coding Plan | `alibaba-coding-plan` |
| IteraCompute | `iteracompute` |
| Melious | `melious` |
| TokenLab | `tokenlab` |
| Nova | `nova` |
| OpenCode | `opencode` |
| SAP AI Core | `sap-ai-core` |
| Rayline | `rayline` |
| meraGPT | `meragpt` |
| OpenCode Go | `opencode-go` |
| Ezkielyna | `ezkielyna` |
| Together AI | `togetherai` |
| ai& | `aiand` |
| Inference Cooperative | `inference-coop` |
| Watt Cloud | `watt` |
| Autarcho | `autarcho` |
| DotHoosh | `dothoosh` |
| xxapi | `xxapi` |
| Xiaomi Token Plan (China) | `xiaomi-token-plan-cn` |
| GitHub Copilot | `github-copilot` |
| Jalapeno Cloud | `jalapeno` |
| Infersia | `infersia` |
| Cloudflare Workers AI | `cloudflare-workers-ai` |
| Echo | `echo` |
| cheapaimodel | `cheapaimodel` |
| Morph | `morph` |
| Snowflake Cortex | `snowflake-cortex` |
| CloudCode.ONE | `cloudcode` |
| Architect Inference | `liquid` |
| Augure | `augure` |
| OpenRouter | `openrouter` |
| Pioneer | `pioneer` |
| Isoquant | `isoquant` |
| NEAR AI Cloud | `nearai` |
| SparrowCodes | `sparrowcodes` |
| Pareto by Unbiased | `unbiased` |
| Xiaomi | `xiaomi` |
| Helicone | `helicone` |
| Tinfoil | `tinfoil` |
| Zhipu AI Coding Plan | `zhipuai-coding-plan` |
| Gisoo | `gisoo` |
| superbot | `superbot-gg` |
| engy | `engy` |
| Sarvam AI | `sarvam` |
| CrossModel | `crossmodel` |
| FrogBot | `frogbot` |
| CommandCode | `commandcode` |
| Agnes AI | `agnes` |
| Mistral | `mistral` |
| Cloudflare AI Gateway | `cloudflare-ai-gateway` |
| MiniMax Token Plan (minimax.io) | `minimax-coding-plan` |
| AI Power Grid | `aipg` |
| LucidQuery | `lucidquery` |
| MiniMax (minimax.cn) | `minimax-cn` |
| Ollama Cloud | `ollama-cloud` |
| Bumo Router | `bumo` |
| EmpirioLabs AI | `empiriolabs` |
| Opper | `opper` |
| Google | `google` |
| Hugging Face | `huggingface` |
| klokintegration.se | `klokintegration` |
| Lyceum | `lyceum` |
| Thinking Machines | `thinkingmachines` |
| TeamoRouter | `teamorouter` |
| 50X | `fiftyx` |
| Z.AI | `zai` |
| JoinGonka | `joingonka` |
| Obscurify.ai | `obscurify` |
| DevPass (LLM Gateway) | `llmgateway` |
| GMI Cloud | `gmicloud` |
| Synthorai | `synthorai` |
| Subconscious | `subconscious` |
| Prime Inference | `prime` |
| Abacus | `abacus` |
| Kimi For Coding (kimi.ai) | `kimi-code-plan-global` |
| SenseNova (China) | `sensenova` |
| CoreWeave | `wandb` |
| Tencent TokenHub | `tencent-tokenhub` |
| AnonRouter | `anonrouter` |
| AIHubMix | `aihubmix` |
| Bee by HEOSSI | `bee` |
| Token Harbor | `tokenharbor` |
| Jiekou.AI | `jiekou` |
| Modular | `modular` |
| Anthropic | `anthropic` |
| above.dev | `above` |
| Vertex (Anthropic) | `google-vertex-anthropic` |
| Upstage | `upstage` |
| Deep Infra | `deepinfra` |
| Logits | `logits` |
| Vancine | `vancine` |
| Pareto Inference | `pareto` |
| KUAE Cloud Coding Plan | `kuae-cloud-coding-plan` |
| Mallard AI | `mallard` |
| Vercel AI Gateway | `vercel` |
| Inceptron | `inceptron` |
| Friendli | `friendli` |
| Umans AI Coding Plan | `umans-ai-coding-plan` |
| Tokenify | `tokenify` |
| LithosAI | `lithosai` |
| Xpersona | `xpersona` |
| Zeldoc | `zeldoc` |
| ModelScope | `modelscope` |
| NanoGPT | `nano-gpt` |
| ClinePass | `cline-pass` |
| Arcee | `arcee` |
| evroc | `evroc` |
| Lynkr | `lynkr` |
| SOKKAN Router | `sokkan` |
| Cohere | `cohere` |
| Tencent Coding Plan (China) | `tencent-coding-plan` |
| Entrim | `entrim` |
| OpenAI | `openai` |
| Wally | `wally` |
| ProxyStacks Relay | `proxystacks` |
| AMD Token Factory (China) | `amd` |
| Perplexity Agent | `perplexity-agent` |
| Munito AI (EU) | `munito-eu` |
| Moark | `moark` |
| Kosmik Compute | `kosmik` |
| ZeroGPU | `zerogpu` |
| Alibaba Coding Plan (China) | `alibaba-coding-plan-cn` |
| Powerspring | `powerspring` |
| Runcrate | `runcrate` |
| Poolside | `poolside` |
| UnoRouter | `unorouter` |
| SaladCloud AI Gateway | `salad-cloud` |
| LLMTR | `llmtr` |
| Inferris | `inferris` |
| StepFun (China) | `stepfun` |
| BytePlus ModelArk | `byteplus` |
| Confidential AI | `confidential-ai` |
| SCX.ai | `scx-ai` |
| DeepSeek | `deepseek` |
| Novita AI | `novita-ai` |
| Wallaby | `wallaby` |
| Impossibl | `impossibl` |
| NeoSmith | `neosmith` |
| Requesty | `requesty` |
| Oathbreaker AI | `oathbreaker` |
| Charm Hyper | `hyper` |
| Eden AI | `edenai` |
| Privatemode | `privatemode-ai` |
| Vivgrid | `vivgrid` |
| SCNet Token Plan | `scnet-token-plan` |
| Teapot Router | `teapot-router` |
| Kilo Gateway | `kilo` |
| CoralBricks | `coralbricks` |
| Groq | `groq` |
| Neuralwatt | `neuralwatt` |
| 302.AI | `302ai` |
| JZSTOKEN | `jzstoken` |
| submodel | `submodel` |
| Vertex | `google-vertex` |
| CheapestToken | `cheapest-token` |
| STACKIT | `stackit` |
| Volcengine Ark Coding Plan | `volcengine-coding-plan` |
| Nebius Token Factory | `nebius` |
| cheapllm.shop | `cheapllm` |
| Hubris | `hubris` |
| LLM Gateway | `llmgateway-providers` |
| TokenGo | `tokengo` |
| Keln | `keln` |
| OpenReason | `openreason` |
| Alibaba | `alibaba` |
| Moonshot AI | `moonshotai` |
| Huawei Cloud MAAS | `huawei-maas` |
| Munito AI | `munito` |
| MiniMax (minimax.io) | `minimax` |
| Hetzner | `hetzner` |
| D.Run (China) | `drun` |
| Synthetic | `synthetic` |
| Azure Cognitive Services | `azure-cognitive-services` |
| Zenifra | `zenifra` |
| Bothub | `bothub` |
| Baseten | `baseten` |
| UncensuredAI | `uncensuredai` |
| GreenPT | `greenpt` |
| Claudinio | `claudinio` |
| Kimi For Coding (kimi.com) | `kimi-code-plan-cn` |
| InferX | `inferx` |
| abliteration.ai | `abliteration-ai` |
| Cerebras | `cerebras` |
| KoRouter | `korouter` |
| Vultr | `vultr` |
| Kenari | `kenari` |
| Ambient | `ambient` |
| Alibaba Token Plan (China) | `alibaba-token-plan-cn` |
| Inference | `inference` |
| InferAll | `inferall` |
| nokeep | `nokeep` |
| ainetcafe | `ainetcafe` |
| xAI | `xai` |
| NaN | `nan` |
| RunInfra | `runinfra` |
| Inco | `inco` |
| SiliconFlow | `siliconflow` |
| LowRouter | `lowrouter` |
| AbliteratedLLM | `abliteratedllm` |
| Scaleway | `scaleway` |
| Azure | `azure` |
| AMD Token Lab (Global) | `amd-tokenlab` |
| Reflection | `reflection` |
| Tenstorrent | `tenstorrent` |
| Nvidia | `nvidia` |
| Xiaomi Token Plan (Singapore) | `xiaomi-token-plan-sgp` |
| CedarLLM | `cedarllm` |
| AI/ML API | `aimlapi` |
| RuAPI | `ruapi` |
| Hostinger Router | `hostinger-router` |
<!-- PROVIDERS:END -->

## License

MIT
