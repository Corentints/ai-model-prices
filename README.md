# ai-model-prices

[![npm](https://img.shields.io/npm/v/ai-model-prices)](https://www.npmjs.com/package/ai-model-prices)
[![npm downloads](https://img.shields.io/npm/dm/ai-model-prices)](https://www.npmjs.com/package/ai-model-prices)

Pricing data for AI models, typed and kept up to date daily from [models.dev](https://models.dev).

<!-- STATS:START -->
**318 providers · 10531 models · Updated 2027-01-02**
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
| evroc | `evroc` |
| Synthetic | `synthetic` |
| NEAR AI Cloud | `nearai` |
| KUAE Cloud Coding Plan | `kuae-cloud-coding-plan` |
| LowRouter | `lowrouter` |
| AI-ROUTER | `ai-router` |
| Inference Cooperative | `inference-coop` |
| Synthorai | `synthorai` |
| Echo | `echo` |
| Xiaomi Token Plan (Europe) | `xiaomi-token-plan-ams` |
| Alibaba (China) | `alibaba-cn` |
| Modal | `modal` |
| IO.NET | `io-net` |
| Subconscious | `subconscious` |
| Infersia | `infersia` |
| Kunavo | `kunavo` |
| Nodecode | `nodecode` |
| Autarcho | `autarcho` |
| Architect Inference | `liquid` |
| Neon | `neon` |
| TeamoRouter | `teamorouter` |
| SOKKAN Router | `sokkan` |
| Fortytwo | `fortytwo` |
| Gisoo | `gisoo` |
| CedarLLM | `cedarllm` |
| GitLab Duo | `gitlab` |
| LMStudio | `lmstudio` |
| Logits | `logits` |
| Claudinio | `claudinio` |
| IteraCompute | `iteracompute` |
| Hostinger Router | `hostinger-router` |
| TensorX | `tensorx` |
| LongCat | `longcat` |
| Moneo | `moneo` |
| Volcengine Ark Coding Plan | `volcengine-coding-plan` |
| Deep Infra | `deepinfra` |
| OpenAI | `openai` |
| DevPass (LLM Gateway) | `llmgateway` |
| Neuralwatt | `neuralwatt` |
| Databricks | `databricks` |
| Rayline | `rayline` |
| Runcrate | `runcrate` |
| MiniMax Token Plan (minimax.cn) | `minimax-cn-coding-plan` |
| cheapllm.shop | `cheapllm` |
| SiliconFlow | `siliconflow` |
| Wallaby | `wallaby` |
| Inference APIs | `inferenceapis` |
| Baseten | `baseten` |
| HPC-AI | `hpc-ai` |
| D.Run (China) | `drun` |
| Meganova | `meganova` |
| OpenRouter | `openrouter` |
| LithosAI | `lithosai` |
| Inception | `inception` |
| SandBase | `sandbase` |
| Opper | `opper` |
| Inco | `inco` |
| LLM Gateway | `llmgateway-providers` |
| 50X | `fiftyx` |
| SAGG | `sagg` |
| OpenCode | `opencode` |
| Umans AI Coding Plan | `umans-ai-coding-plan` |
| TokenGo | `tokengo` |
| above.dev | `above` |
| Chutes | `chutes` |
| watsonx.ai | `watsonx` |
| superbot | `superbot-gg` |
| SubQ | `subq` |
| Concentrate | `concentrate` |
| Z.AI | `zai` |
| RunInfra | `runinfra` |
| Inceptron | `inceptron` |
| Zro | `zro` |
| Poe | `poe` |
| Gnani AI | `gnani` |
| Pareto by Unbiased | `unbiased` |
| Novita AI | `novita-ai` |
| Infomaniak | `infomaniak` |
| Alibaba | `alibaba` |
| Modelis | `modelis` |
| Fireworks AI | `fireworks-ai` |
| Crusoe | `crusoe` |
| LucidQuery | `lucidquery` |
| Zenifra | `zenifra` |
| Berget.AI | `berget` |
| Privatemode | `privatemode-ai` |
| Entrim | `entrim` |
| Tenstorrent | `tenstorrent` |
| Refuseless | `refuseless` |
| Inferris | `inferris` |
| Azure Cognitive Services | `azure-cognitive-services` |
| Scaleway | `scaleway` |
| DInference | `dinference` |
| SCX.ai | `scx-ai` |
| AMD Token Lab (Global) | `amd-tokenlab` |
| SAP AI Core | `sap-ai-core` |
| SayGM | `saygm` |
| Reflection | `reflection` |
| Vultr | `vultr` |
| AMD Token Factory (China) | `amd` |
| Jiekou.AI | `jiekou` |
| ainetcafe | `ainetcafe` |
| Inference | `inference` |
| CheapestToken | `cheapest-token` |
| Venice AI | `venice` |
| Tinfoil | `tinfoil` |
| TokenWatt | `tokenwatt` |
| Jalapeno Cloud | `jalapeno` |
| InferX | `inferx` |
| Xpersona | `xpersona` |
| PrimaLabs | `primalabs` |
| Standard Compute | `standardcompute` |
| Eden AI | `edenai` |
| LLMTR | `llmtr` |
| Respan | `respan` |
| Alibaba Coding Plan | `alibaba-coding-plan` |
| Bailing | `bailing` |
| abliteration.ai | `abliteration-ai` |
| TokenLab | `tokenlab` |
| TrustedRouter | `trustedrouter` |
| Bothub | `bothub` |
| Tencent TokenHub | `tencent-tokenhub` |
| Impossibl | `impossibl` |
| Aixy | `aixy` |
| TheRouter | `therouter` |
| ProxyStacks Relay | `proxystacks` |
| CloudFerro Sherlock | `cloudferro-sherlock` |
| AbliteratedLLM | `abliteratedllm` |
| SpaceXSI | `xai` |
| AIHubMix | `aihubmix` |
| AnonRouter | `anonrouter` |
| OrcaRouter | `orcarouter` |
| CrossModel | `crossmodel` |
| Modular | `modular` |
| EmpirioLabs AI | `empiriolabs` |
| FreeModel | `freemodel` |
| Friendli | `friendli` |
| Vertex | `google-vertex` |
| SparrowCodes | `sparrowcodes` |
| Cerebras | `cerebras` |
| DaoXE | `daoxe` |
| ParalonCloud | `paraloncloud` |
| Wally | `wally` |
| Obscurify.ai | `obscurify` |
| QiHang | `qihang-ai` |
| Perplexity Agent | `perplexity-agent` |
| Bee by HEOSSI | `bee` |
| JZSTOKEN | `jzstoken` |
| Munito AI | `munito` |
| ClinePass | `cline-pass` |
| UnoRouter | `unorouter` |
| InferAll | `inferall` |
| AKI.IO | `aki-io` |
| BytePlus ModelArk | `byteplus` |
| AI Power Grid | `aipg` |
| GitHub Copilot | `github-copilot` |
| Poolside | `poolside` |
| OVHcloud AI Endpoints | `ovhcloud` |
| Isoquant | `isoquant` |
| Vertex (Anthropic) | `google-vertex-anthropic` |
| Sarvam AI | `sarvam` |
| 302.AI | `302ai` |
| DigitalOcean | `digitalocean` |
| Confidential AI | `confidential-ai` |
| CoralBricks | `coralbricks` |
| Auriko | `auriko` |
| Cloudflare Workers AI | `cloudflare-workers-ai` |
| JoinGonka | `joingonka` |
| ai& | `aiand` |
| NanoGPT | `nano-gpt` |
| Hubris | `hubris` |
| ZeroGPU | `zerogpu` |
| Zhipu AI Coding Plan | `zhipuai-coding-plan` |
| AI/ML API | `aimlapi` |
| Regolo AI | `regolo-ai` |
| Tencent Coding Plan (China) | `tencent-coding-plan` |
| Mallard AI | `mallard` |
| EBCloud | `ebcloud` |
| Qiniu | `qiniu-ai` |
| Cohere | `cohere` |
| Phase Router | `phase` |
| Agnes AI | `agnes` |
| GreenPT | `greenpt` |
| Augure | `augure` |
| StepFun (Global) | `stepfun-ai` |
| Xiaomi Token Plan (Singapore) | `xiaomi-token-plan-sgp` |
| xxapi | `xxapi` |
| routing.run | `routing-run` |
| SaladCloud AI Gateway | `salad-cloud` |
| Ollama Cloud | `ollama-cloud` |
| Xiaomi | `xiaomi` |
| SCNet Token Plan | `scnet-token-plan` |
| klokintegration.se | `klokintegration` |
| Requesty | `requesty` |
| RuAPI | `ruapi` |
| Ambient | `ambient` |
| Kimchi Inference | `kimchi` |
| Vercel AI Gateway | `vercel` |
| Abacus | `abacus` |
| Z.AI Coding Plan | `zai-coding-plan` |
| Melious | `melious` |
| Mixlayer | `mixlayer` |
| Hetzner | `hetzner` |
| Prime Inference | `prime` |
| stepping stone AG | `stepping-stone` |
| cheapaimodel | `cheapaimodel` |
| DeepSeek | `deepseek` |
| Volcengine Ark | `volcengine` |
| Keln | `keln` |
| Vivgrid | `vivgrid` |
| Helicone | `helicone` |
| StepFun (China) | `stepfun` |
| nokeep | `nokeep` |
| Zeldoc | `zeldoc` |
| Perplexity | `perplexity` |
| Moark | `moark` |
| Ofox | `ofox` |
| UncensuredAI | `uncensuredai` |
| Token Harbor | `tokenharbor` |
| NeoSmith | `neosmith` |
| Pareto Inference | `pareto` |
| Kimi For Coding (kimi.ai) | `kimi-code-plan-global` |
| Merge Gateway | `merge-gateway` |
| FrogBot | `frogbot` |
| CoreWeave | `wandb` |
| MiniMax Token Plan (minimax.io) | `minimax-coding-plan` |
| Bumo Router | `bumo` |
| Nova | `nova` |
| Alibaba Token Plan | `alibaba-token-plan` |
| CommandCode | `commandcode` |
| Cloudflare AI Gateway | `cloudflare-ai-gateway` |
| submodel | `submodel` |
| Together AI | `togetherai` |
| Frequency | `frequency` |
| ZenMux | `zenmux` |
| Zhipu AI | `zhipuai` |
| Kosmik Compute | `kosmik` |
| Pendra | `pendra` |
| Cortecs | `cortecs` |
| APIKO | `apiko` |
| Nebius Token Factory | `nebius` |
| NaN | `nan` |
| ModelScope | `modelscope` |
| Tokenify | `tokenify` |
| FastRouter | `fastrouter` |
| Huawei Cloud MAAS | `huawei-maas` |
| MiniMax (minimax.io) | `minimax` |
| Munito AI (EU) | `munito-eu` |
| STACKIT | `stackit` |
| Lynkr | `lynkr` |
| Nvidia | `nvidia` |
| Alibaba Token Plan (China) | `alibaba-token-plan-cn` |
| Thinking Machines | `thinkingmachines` |
| Klavo AI | `klavo` |
| CloudCode.ONE | `cloudcode` |
| HUMAIN | `humain` |
| Outer Labs | `outerlabs` |
| Infer by Flow7 | `infer` |
| SenseNova (China) | `sensenova` |
| Groq | `groq` |
| engy | `engy` |
| Kitani | `kitani` |
| Snowflake Cortex | `snowflake-cortex` |
| Upstage | `upstage` |
| Adaption | `adaption` |
| Amazon Bedrock | `amazon-bedrock` |
| SiliconFlow (China) | `siliconflow-cn` |
| Kimi For Coding (kimi.com) | `kimi-code-plan-cn` |
| Teapot Router | `teapot-router` |
| Anthropic | `anthropic` |
| Hugging Face | `huggingface` |
| DotHoosh | `dothoosh` |
| TokenRouter | `tokenrouter` |
| Atomic Chat | `atomic-chat` |
| OpenCode Go | `opencode-go` |
| Wafer | `wafer.ai` |
| Verda | `verda` |
| Sakana AI | `sakana` |
| Kilo Gateway | `kilo` |
| SambaNova | `sambanova` |
| Tencent Token Plan | `tencent-token-plan` |
| Meta | `meta` |
| MiniMax (minimax.cn) | `minimax-cn` |
| Morph | `morph` |
| Phala | `phala` |
| Hopper | `hopper` |
| Vispark | `vispark` |
| Lyceum | `lyceum` |
| Moonshot AI (China) | `moonshotai-cn` |
| OpenReason | `openreason` |
| Ezkielyna | `ezkielyna` |
| Adzuki AI | `adzuki` |
| Pioneer | `pioneer` |
| Unrestricted | `unrestricted` |
| Vancine | `vancine` |
| GMI Cloud | `gmicloud` |
| KoRouter | `korouter` |
| Powerspring | `powerspring` |
| UplinkSwitch | `uplinkswitch` |
| Xiaomi Token Plan (China) | `xiaomi-token-plan-cn` |
| meraGPT | `meragpt` |
| Mistral | `mistral` |
| Umans AI | `umans-ai` |
| GraphN | `graphn` |
| Oathbreaker AI | `oathbreaker` |
| Alibaba Coding Plan (China) | `alibaba-coding-plan-cn` |
| Azure | `azure` |
| QVAC | `qvac` |
| Kenari | `kenari` |
| Moonshot AI | `moonshotai` |
| Boundless | `boundless` |
| Google | `google` |
| Arcee | `arcee` |
| OCI Generative AI | `oci` |
| Charm Hyper | `hyper` |
| Doubleword | `doubleword` |
| Watt Cloud | `watt` |
| AIGROW | `aigrow` |
<!-- PROVIDERS:END -->

## License

MIT
