# ai-model-prices

[![npm](https://img.shields.io/npm/v/ai-model-prices)](https://www.npmjs.com/package/ai-model-prices)
[![npm downloads](https://img.shields.io/npm/dm/ai-model-prices)](https://www.npmjs.com/package/ai-model-prices)

Pricing data for AI models, typed and kept up to date daily from [models.dev](https://models.dev).

<!-- STATS:START -->
**316 providers · 9643 models · Updated 2026-12-10**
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
| Synthetic | `synthetic` |
| Adaption | `adaption` |
| CoralBricks | `coralbricks` |
| Amazon Bedrock | `amazon-bedrock` |
| DotHoosh | `dothoosh` |
| Impossibl | `impossibl` |
| Zeldoc | `zeldoc` |
| KUAE Cloud Coding Plan | `kuae-cloud-coding-plan` |
| Upstage | `upstage` |
| Friendli | `friendli` |
| Kenari | `kenari` |
| SaladCloud AI Gateway | `salad-cloud` |
| OpenAI | `openai` |
| QVAC | `qvac` |
| Watt Cloud | `watt` |
| SCX.ai | `scx-ai` |
| Arcee | `arcee` |
| CommandCode | `commandcode` |
| KoRouter | `korouter` |
| ParalonCloud | `paraloncloud` |
| LongCat | `longcat` |
| DevPass (LLM Gateway) | `llmgateway` |
| DeepSeek | `deepseek` |
| CloudCode.ONE | `cloudcode` |
| Poolside | `poolside` |
| Wallaby | `wallaby` |
| Moark | `moark` |
| Pareto Inference | `pareto` |
| OrcaRouter | `orcarouter` |
| IO.NET | `io-net` |
| Mallard AI | `mallard` |
| Lyceum | `lyceum` |
| Huawei Cloud MAAS | `huawei-maas` |
| Prime Inference | `prime` |
| Neuralwatt | `neuralwatt` |
| cheapllm.shop | `cheapllm` |
| Pioneer | `pioneer` |
| Volcengine Ark | `volcengine` |
| Wafer | `wafer.ai` |
| Meta | `meta` |
| Keln | `keln` |
| Melious | `melious` |
| Xiaomi Token Plan (Europe) | `xiaomi-token-plan-ams` |
| cheapaimodel | `cheapaimodel` |
| Together AI | `togetherai` |
| SayGM | `saygm` |
| Outer Labs | `outerlabs` |
| Ollama Cloud | `ollama-cloud` |
| OCI Generative AI | `oci` |
| ai& | `aiand` |
| Agnes AI | `agnes` |
| Anthropic | `anthropic` |
| Mistral | `mistral` |
| Obscurify.ai | `obscurify` |
| Hostinger Router | `hostinger-router` |
| Hugging Face | `huggingface` |
| Inference | `inference` |
| Bailing | `bailing` |
| Kilo Gateway | `kilo` |
| Groq | `groq` |
| InferX | `inferx` |
| Z.AI Coding Plan | `zai-coding-plan` |
| Qiniu | `qiniu-ai` |
| Lynkr | `lynkr` |
| Zenifra | `zenifra` |
| SandBase | `sandbase` |
| Synthorai | `synthorai` |
| Teapot Router | `teapot-router` |
| QiHang | `qihang-ai` |
| TensorX | `tensorx` |
| TokenGo | `tokengo` |
| Hopper | `hopper` |
| HPC-AI | `hpc-ai` |
| GraphN | `graphn` |
| Rayline | `rayline` |
| Atomic Chat | `atomic-chat` |
| Morph | `morph` |
| Inco | `inco` |
| CedarLLM | `cedarllm` |
| Thinking Machines | `thinkingmachines` |
| Phase Router | `phase` |
| submodel | `submodel` |
| nokeep | `nokeep` |
| NanoGPT | `nano-gpt` |
| SubQ | `subq` |
| ainetcafe | `ainetcafe` |
| Moonshot AI (China) | `moonshotai-cn` |
| Novita AI | `novita-ai` |
| Hubris | `hubris` |
| Modelis | `modelis` |
| Inference APIs | `inferenceapis` |
| Kimi For Coding (kimi.com) | `kimi-code-plan-cn` |
| Aixy | `aixy` |
| Deep Infra | `deepinfra` |
| AIHubMix | `aihubmix` |
| Infomaniak | `infomaniak` |
| Azure Cognitive Services | `azure-cognitive-services` |
| JZSTOKEN | `jzstoken` |
| Bee by HEOSSI | `bee` |
| Verda | `verda` |
| Alibaba Coding Plan (China) | `alibaba-coding-plan-cn` |
| Inference Cooperative | `inference-coop` |
| Pendra | `pendra` |
| Phala | `phala` |
| Jiekou.AI | `jiekou` |
| Eden AI | `edenai` |
| OpenReason | `openreason` |
| IteraCompute | `iteracompute` |
| AMD Token Factory (China) | `amd` |
| Tencent TokenHub | `tencent-tokenhub` |
| LowRouter | `lowrouter` |
| NaN | `nan` |
| Architect Inference | `liquid` |
| Tenstorrent | `tenstorrent` |
| above.dev | `above` |
| STACKIT | `stackit` |
| GitHub Copilot | `github-copilot` |
| Kosmik Compute | `kosmik` |
| Fortytwo | `fortytwo` |
| AMD Token Lab (Global) | `amd-tokenlab` |
| Modal | `modal` |
| SiliconFlow (China) | `siliconflow-cn` |
| Subconscious | `subconscious` |
| GMI Cloud | `gmicloud` |
| Poe | `poe` |
| OpenRouter | `openrouter` |
| Meganova | `meganova` |
| LLM Gateway | `llmgateway-providers` |
| meraGPT | `meragpt` |
| Cohere | `cohere` |
| Jalapeno Cloud | `jalapeno` |
| Xpersona | `xpersona` |
| engy | `engy` |
| Chutes | `chutes` |
| Umans AI | `umans-ai` |
| Klavo AI | `klavo` |
| Unrestricted | `unrestricted` |
| Alibaba Token Plan | `alibaba-token-plan` |
| Kimchi Inference | `kimchi` |
| ZeroGPU | `zerogpu` |
| PrimaLabs | `primalabs` |
| Ezkielyna | `ezkielyna` |
| CheapestToken | `cheapest-token` |
| Baseten | `baseten` |
| Pareto by Unbiased | `unbiased` |
| Infer by Flow7 | `infer` |
| Infersia | `infersia` |
| Requesty | `requesty` |
| Nebius Token Factory | `nebius` |
| SpaceXSI | `xai` |
| Crusoe | `crusoe` |
| xxapi | `xxapi` |
| Echo | `echo` |
| AI-ROUTER | `ai-router` |
| Powerspring | `powerspring` |
| Token Harbor | `tokenharbor` |
| Databricks | `databricks` |
| Berget.AI | `berget` |
| FastRouter | `fastrouter` |
| Confidential AI | `confidential-ai` |
| Scaleway | `scaleway` |
| Alibaba (China) | `alibaba-cn` |
| Xiaomi | `xiaomi` |
| Logits | `logits` |
| Alibaba | `alibaba` |
| EmpirioLabs AI | `empiriolabs` |
| Vertex (Anthropic) | `google-vertex-anthropic` |
| SAP AI Core | `sap-ai-core` |
| LLMTR | `llmtr` |
| Merge Gateway | `merge-gateway` |
| Modular | `modular` |
| Tencent Coding Plan (China) | `tencent-coding-plan` |
| Z.AI | `zai` |
| SOKKAN Router | `sokkan` |
| Zhipu AI Coding Plan | `zhipuai-coding-plan` |
| Gisoo | `gisoo` |
| Zhipu AI | `zhipuai` |
| Vivgrid | `vivgrid` |
| Azure | `azure` |
| Xiaomi Token Plan (Singapore) | `xiaomi-token-plan-sgp` |
| EBCloud | `ebcloud` |
| Ambient | `ambient` |
| Standard Compute | `standardcompute` |
| Charm Hyper | `hyper` |
| OVHcloud AI Endpoints | `ovhcloud` |
| LMStudio | `lmstudio` |
| TheRouter | `therouter` |
| watsonx.ai | `watsonx` |
| Neon | `neon` |
| Concentrate | `concentrate` |
| Inferris | `inferris` |
| FreeModel | `freemodel` |
| Privatemode | `privatemode-ai` |
| MiniMax Token Plan (minimax.cn) | `minimax-cn-coding-plan` |
| Sarvam AI | `sarvam` |
| Perplexity Agent | `perplexity-agent` |
| Tinfoil | `tinfoil` |
| Mixlayer | `mixlayer` |
| Boundless | `boundless` |
| evroc | `evroc` |
| Moneo | `moneo` |
| CloudFerro Sherlock | `cloudferro-sherlock` |
| Cortecs | `cortecs` |
| Augure | `augure` |
| Auriko | `auriko` |
| StepFun (China) | `stepfun` |
| JoinGonka | `joingonka` |
| Cloudflare AI Gateway | `cloudflare-ai-gateway` |
| SenseNova (China) | `sensenova` |
| Moonshot AI | `moonshotai` |
| Nodecode | `nodecode` |
| Kimi For Coding (kimi.ai) | `kimi-code-plan-global` |
| MiniMax (minimax.io) | `minimax` |
| Inception | `inception` |
| SparrowCodes | `sparrowcodes` |
| Alibaba Token Plan (China) | `alibaba-token-plan-cn` |
| Ofox | `ofox` |
| D.Run (China) | `drun` |
| Refuseless | `refuseless` |
| Xiaomi Token Plan (China) | `xiaomi-token-plan-cn` |
| Vancine | `vancine` |
| Alibaba Coding Plan | `alibaba-coding-plan` |
| RunInfra | `runinfra` |
| ClinePass | `cline-pass` |
| Helicone | `helicone` |
| DInference | `dinference` |
| Nova | `nova` |
| DaoXE | `daoxe` |
| Entrim | `entrim` |
| LucidQuery | `lucidquery` |
| ModelScope | `modelscope` |
| TokenRouter | `tokenrouter` |
| TokenLab | `tokenlab` |
| UplinkSwitch | `uplinkswitch` |
| stepping stone AG | `stepping-stone` |
| OpenCode Go | `opencode-go` |
| Vultr | `vultr` |
| Bothub | `bothub` |
| InferAll | `inferall` |
| FrogBot | `frogbot` |
| Munito AI | `munito` |
| 302.AI | `302ai` |
| Wally | `wally` |
| Tencent Token Plan | `tencent-token-plan` |
| DigitalOcean | `digitalocean` |
| UnoRouter | `unorouter` |
| NeoSmith | `neosmith` |
| klokintegration.se | `klokintegration` |
| Frequency | `frequency` |
| Runcrate | `runcrate` |
| Zro | `zro` |
| UncensuredAI | `uncensuredai` |
| Nvidia | `nvidia` |
| TokenWatt | `tokenwatt` |
| HUMAIN | `humain` |
| Cerebras | `cerebras` |
| ZenMux | `zenmux` |
| RuAPI | `ruapi` |
| ProxyStacks Relay | `proxystacks` |
| SiliconFlow | `siliconflow` |
| AKI.IO | `aki-io` |
| AI Power Grid | `aipg` |
| SambaNova | `sambanova` |
| Bumo Router | `bumo` |
| Perplexity | `perplexity` |
| Vercel AI Gateway | `vercel` |
| Isoquant | `isoquant` |
| Vispark | `vispark` |
| AbliteratedLLM | `abliteratedllm` |
| NEAR AI Cloud | `nearai` |
| APIKO | `apiko` |
| Tokenify | `tokenify` |
| SCNet Token Plan | `scnet-token-plan` |
| Oathbreaker AI | `oathbreaker` |
| Sakana AI | `sakana` |
| GreenPT | `greenpt` |
| Google | `google` |
| Venice AI | `venice` |
| Fireworks AI | `fireworks-ai` |
| AI/ML API | `aimlapi` |
| Gnani AI | `gnani` |
| Munito AI (EU) | `munito-eu` |
| StepFun (Global) | `stepfun-ai` |
| Adzuki AI | `adzuki` |
| Opper | `opper` |
| TeamoRouter | `teamorouter` |
| CrossModel | `crossmodel` |
| Vertex | `google-vertex` |
| superbot | `superbot-gg` |
| OpenCode | `opencode` |
| Reflection | `reflection` |
| Regolo AI | `regolo-ai` |
| CoreWeave | `wandb` |
| Hetzner | `hetzner` |
| LithosAI | `lithosai` |
| routing.run | `routing-run` |
| MiniMax Token Plan (minimax.io) | `minimax-coding-plan` |
| Snowflake Cortex | `snowflake-cortex` |
| abliteration.ai | `abliteration-ai` |
| Inceptron | `inceptron` |
| AnonRouter | `anonrouter` |
| GitLab Duo | `gitlab` |
| SAGG | `sagg` |
| AIGROW | `aigrow` |
| Umans AI Coding Plan | `umans-ai-coding-plan` |
| Autarcho | `autarcho` |
| Kitani | `kitani` |
| MiniMax (minimax.cn) | `minimax-cn` |
| Doubleword | `doubleword` |
| BytePlus ModelArk | `byteplus` |
| Kunavo | `kunavo` |
| 50X | `fiftyx` |
| Cloudflare Workers AI | `cloudflare-workers-ai` |
| Abacus | `abacus` |
| Volcengine Ark Coding Plan | `volcengine-coding-plan` |
| Claudinio | `claudinio` |
<!-- PROVIDERS:END -->

## License

MIT
