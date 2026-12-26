# ai-model-prices

[![npm](https://img.shields.io/npm/v/ai-model-prices)](https://www.npmjs.com/package/ai-model-prices)
[![npm downloads](https://img.shields.io/npm/dm/ai-model-prices)](https://www.npmjs.com/package/ai-model-prices)

Pricing data for AI models, typed and kept up to date daily from [models.dev](https://models.dev).

<!-- STATS:START -->
**318 providers · 10394 models · Updated 2026-12-26**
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
| Modal | `modal` |
| xxapi | `xxapi` |
| Oathbreaker AI | `oathbreaker` |
| GreenPT | `greenpt` |
| Kimi For Coding (kimi.com) | `kimi-code-plan-cn` |
| nokeep | `nokeep` |
| Tencent TokenHub | `tencent-tokenhub` |
| TeamoRouter | `teamorouter` |
| Moneo | `moneo` |
| Kosmik Compute | `kosmik` |
| Bee by HEOSSI | `bee` |
| Kunavo | `kunavo` |
| Aixy | `aixy` |
| CoreWeave | `wandb` |
| Outer Labs | `outerlabs` |
| Token Harbor | `tokenharbor` |
| AMD Token Factory (China) | `amd` |
| Modular | `modular` |
| abliteration.ai | `abliteration-ai` |
| Neuralwatt | `neuralwatt` |
| Xiaomi Token Plan (Singapore) | `xiaomi-token-plan-sgp` |
| IteraCompute | `iteracompute` |
| Gisoo | `gisoo` |
| Snowflake Cortex | `snowflake-cortex` |
| OVHcloud AI Endpoints | `ovhcloud` |
| EmpirioLabs AI | `empiriolabs` |
| AIGROW | `aigrow` |
| Requesty | `requesty` |
| klokintegration.se | `klokintegration` |
| Boundless | `boundless` |
| evroc | `evroc` |
| TokenLab | `tokenlab` |
| Hostinger Router | `hostinger-router` |
| Lyceum | `lyceum` |
| Alibaba (China) | `alibaba-cn` |
| LLM Gateway | `llmgateway-providers` |
| Moonshot AI (China) | `moonshotai-cn` |
| Cortecs | `cortecs` |
| Xpersona | `xpersona` |
| Pendra | `pendra` |
| STACKIT | `stackit` |
| Synthorai | `synthorai` |
| Kitani | `kitani` |
| Neon | `neon` |
| Tencent Token Plan | `tencent-token-plan` |
| routing.run | `routing-run` |
| TheRouter | `therouter` |
| Z.AI Coding Plan | `zai-coding-plan` |
| MiniMax Token Plan (minimax.cn) | `minimax-cn-coding-plan` |
| Agnes AI | `agnes` |
| NeoSmith | `neosmith` |
| Cloudflare AI Gateway | `cloudflare-ai-gateway` |
| SCNet Token Plan | `scnet-token-plan` |
| Keln | `keln` |
| Augure | `augure` |
| Sakana AI | `sakana` |
| AnonRouter | `anonrouter` |
| DevPass (LLM Gateway) | `llmgateway` |
| Alibaba Token Plan | `alibaba-token-plan` |
| Phala | `phala` |
| Moonshot AI | `moonshotai` |
| DInference | `dinference` |
| Subconscious | `subconscious` |
| CloudFerro Sherlock | `cloudferro-sherlock` |
| Privatemode | `privatemode-ai` |
| OpenCode Go | `opencode-go` |
| Berget.AI | `berget` |
| Moark | `moark` |
| GitHub Copilot | `github-copilot` |
| Inception | `inception` |
| GMI Cloud | `gmicloud` |
| Baseten | `baseten` |
| Infomaniak | `infomaniak` |
| Vertex | `google-vertex` |
| Alibaba Token Plan (China) | `alibaba-token-plan-cn` |
| Groq | `groq` |
| CoralBricks | `coralbricks` |
| Respan | `respan` |
| Auriko | `auriko` |
| Vercel AI Gateway | `vercel` |
| OCI Generative AI | `oci` |
| Ollama Cloud | `ollama-cloud` |
| Opper | `opper` |
| Alibaba Coding Plan | `alibaba-coding-plan` |
| Amazon Bedrock | `amazon-bedrock` |
| engy | `engy` |
| Huawei Cloud MAAS | `huawei-maas` |
| Vivgrid | `vivgrid` |
| meraGPT | `meragpt` |
| Helicone | `helicone` |
| Jalapeno Cloud | `jalapeno` |
| Google | `google` |
| SpaceXSI | `xai` |
| StepFun (Global) | `stepfun-ai` |
| Umans AI | `umans-ai` |
| Kilo Gateway | `kilo` |
| SayGM | `saygm` |
| UplinkSwitch | `uplinkswitch` |
| Zhipu AI | `zhipuai` |
| Claudinio | `claudinio` |
| ZenMux | `zenmux` |
| UncensuredAI | `uncensuredai` |
| above.dev | `above` |
| D.Run (China) | `drun` |
| Impossibl | `impossibl` |
| Inco | `inco` |
| Volcengine Ark Coding Plan | `volcengine-coding-plan` |
| Unrestricted | `unrestricted` |
| Eden AI | `edenai` |
| Hopper | `hopper` |
| SandBase | `sandbase` |
| ParalonCloud | `paraloncloud` |
| Anthropic | `anthropic` |
| Alibaba | `alibaba` |
| Cloudflare Workers AI | `cloudflare-workers-ai` |
| Vertex (Anthropic) | `google-vertex-anthropic` |
| submodel | `submodel` |
| Umans AI Coding Plan | `umans-ai-coding-plan` |
| Vispark | `vispark` |
| Obscurify.ai | `obscurify` |
| TokenGo | `tokengo` |
| Doubleword | `doubleword` |
| RunInfra | `runinfra` |
| 50X | `fiftyx` |
| Adaption | `adaption` |
| Azure Cognitive Services | `azure-cognitive-services` |
| Vancine | `vancine` |
| GraphN | `graphn` |
| Refuseless | `refuseless` |
| SiliconFlow (China) | `siliconflow-cn` |
| SAP AI Core | `sap-ai-core` |
| Pioneer | `pioneer` |
| Logits | `logits` |
| JoinGonka | `joingonka` |
| BytePlus ModelArk | `byteplus` |
| Munito AI | `munito` |
| Wally | `wally` |
| cheapllm.shop | `cheapllm` |
| Mistral | `mistral` |
| Sarvam AI | `sarvam` |
| Reflection | `reflection` |
| LongCat | `longcat` |
| ainetcafe | `ainetcafe` |
| QVAC | `qvac` |
| TokenWatt | `tokenwatt` |
| Xiaomi | `xiaomi` |
| CedarLLM | `cedarllm` |
| Prime Inference | `prime` |
| Zenifra | `zenifra` |
| AI/ML API | `aimlapi` |
| SaladCloud AI Gateway | `salad-cloud` |
| ClinePass | `cline-pass` |
| ModelScope | `modelscope` |
| DaoXE | `daoxe` |
| Pareto by Unbiased | `unbiased` |
| Meta | `meta` |
| LucidQuery | `lucidquery` |
| CheapestToken | `cheapest-token` |
| Echo | `echo` |
| Charm Hyper | `hyper` |
| LMStudio | `lmstudio` |
| Verda | `verda` |
| IO.NET | `io-net` |
| Klavo AI | `klavo` |
| InferX | `inferx` |
| Regolo AI | `regolo-ai` |
| DeepSeek | `deepseek` |
| Runcrate | `runcrate` |
| MiniMax (minimax.io) | `minimax` |
| Standard Compute | `standardcompute` |
| Nodecode | `nodecode` |
| Autarcho | `autarcho` |
| Mixlayer | `mixlayer` |
| Infer by Flow7 | `infer` |
| Frequency | `frequency` |
| Novita AI | `novita-ai` |
| Thinking Machines | `thinkingmachines` |
| Perplexity | `perplexity` |
| watsonx.ai | `watsonx` |
| CrossModel | `crossmodel` |
| HUMAIN | `humain` |
| NaN | `nan` |
| LithosAI | `lithosai` |
| Meganova | `meganova` |
| Bothub | `bothub` |
| SparrowCodes | `sparrowcodes` |
| AbliteratedLLM | `abliteratedllm` |
| Poolside | `poolside` |
| Alibaba Coding Plan (China) | `alibaba-coding-plan-cn` |
| SubQ | `subq` |
| Chutes | `chutes` |
| RuAPI | `ruapi` |
| Crusoe | `crusoe` |
| Merge Gateway | `merge-gateway` |
| Gnani AI | `gnani` |
| CloudCode.ONE | `cloudcode` |
| SenseNova (China) | `sensenova` |
| CommandCode | `commandcode` |
| Inceptron | `inceptron` |
| Jiekou.AI | `jiekou` |
| Xiaomi Token Plan (Europe) | `xiaomi-token-plan-ams` |
| FastRouter | `fastrouter` |
| MiniMax Token Plan (minimax.io) | `minimax-coding-plan` |
| Arcee | `arcee` |
| AI-ROUTER | `ai-router` |
| Poe | `poe` |
| cheapaimodel | `cheapaimodel` |
| PrimaLabs | `primalabs` |
| Lynkr | `lynkr` |
| Hetzner | `hetzner` |
| Fortytwo | `fortytwo` |
| Entrim | `entrim` |
| SCX.ai | `scx-ai` |
| APIKO | `apiko` |
| Kimi For Coding (kimi.ai) | `kimi-code-plan-global` |
| Zro | `zro` |
| Z.AI | `zai` |
| SambaNova | `sambanova` |
| Together AI | `togetherai` |
| DigitalOcean | `digitalocean` |
| TrustedRouter | `trustedrouter` |
| AKI.IO | `aki-io` |
| stepping stone AG | `stepping-stone` |
| SOKKAN Router | `sokkan` |
| Hubris | `hubris` |
| Concentrate | `concentrate` |
| Inference APIs | `inferenceapis` |
| Cohere | `cohere` |
| Volcengine Ark | `volcengine` |
| Zeldoc | `zeldoc` |
| Qiniu | `qiniu-ai` |
| Nebius Token Factory | `nebius` |
| Fireworks AI | `fireworks-ai` |
| Adzuki AI | `adzuki` |
| NEAR AI Cloud | `nearai` |
| Inference Cooperative | `inference-coop` |
| Bumo Router | `bumo` |
| Teapot Router | `teapot-router` |
| Kimchi Inference | `kimchi` |
| Synthetic | `synthetic` |
| Hugging Face | `huggingface` |
| Azure | `azure` |
| Nova | `nova` |
| Rayline | `rayline` |
| OpenCode | `opencode` |
| Perplexity Agent | `perplexity-agent` |
| 302.AI | `302ai` |
| Venice AI | `venice` |
| Ambient | `ambient` |
| Pareto Inference | `pareto` |
| QiHang | `qihang-ai` |
| LowRouter | `lowrouter` |
| Cerebras | `cerebras` |
| Morph | `morph` |
| Inference | `inference` |
| Mallard AI | `mallard` |
| ZeroGPU | `zerogpu` |
| FrogBot | `frogbot` |
| Abacus | `abacus` |
| Powerspring | `powerspring` |
| Vultr | `vultr` |
| Upstage | `upstage` |
| Scaleway | `scaleway` |
| OpenReason | `openreason` |
| superbot | `superbot-gg` |
| OrcaRouter | `orcarouter` |
| JZSTOKEN | `jzstoken` |
| Munito AI (EU) | `munito-eu` |
| TensorX | `tensorx` |
| Wafer | `wafer.ai` |
| Architect Inference | `liquid` |
| Ofox | `ofox` |
| Tinfoil | `tinfoil` |
| Xiaomi Token Plan (China) | `xiaomi-token-plan-cn` |
| Friendli | `friendli` |
| Isoquant | `isoquant` |
| LLMTR | `llmtr` |
| AMD Token Lab (Global) | `amd-tokenlab` |
| TokenRouter | `tokenrouter` |
| AI Power Grid | `aipg` |
| DotHoosh | `dothoosh` |
| Databricks | `databricks` |
| SAGG | `sagg` |
| Infersia | `infersia` |
| Inferris | `inferris` |
| Kenari | `kenari` |
| Wallaby | `wallaby` |
| Melious | `melious` |
| Tencent Coding Plan (China) | `tencent-coding-plan` |
| GitLab Duo | `gitlab` |
| OpenAI | `openai` |
| InferAll | `inferall` |
| KUAE Cloud Coding Plan | `kuae-cloud-coding-plan` |
| Nvidia | `nvidia` |
| AIHubMix | `aihubmix` |
| Confidential AI | `confidential-ai` |
| SiliconFlow | `siliconflow` |
| UnoRouter | `unorouter` |
| Atomic Chat | `atomic-chat` |
| Watt Cloud | `watt` |
| Phase Router | `phase` |
| ai& | `aiand` |
| MiniMax (minimax.cn) | `minimax-cn` |
| Tenstorrent | `tenstorrent` |
| OpenRouter | `openrouter` |
| KoRouter | `korouter` |
| Zhipu AI Coding Plan | `zhipuai-coding-plan` |
| StepFun (China) | `stepfun` |
| Tokenify | `tokenify` |
| Modelis | `modelis` |
| Deep Infra | `deepinfra` |
| Ezkielyna | `ezkielyna` |
| FreeModel | `freemodel` |
| EBCloud | `ebcloud` |
| HPC-AI | `hpc-ai` |
| Bailing | `bailing` |
| NanoGPT | `nano-gpt` |
| ProxyStacks Relay | `proxystacks` |
<!-- PROVIDERS:END -->

## License

MIT
