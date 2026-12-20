# ai-model-prices

[![npm](https://img.shields.io/npm/v/ai-model-prices)](https://www.npmjs.com/package/ai-model-prices)
[![npm downloads](https://img.shields.io/npm/dm/ai-model-prices)](https://www.npmjs.com/package/ai-model-prices)

Pricing data for AI models, typed and kept up to date daily from [models.dev](https://models.dev).

<!-- STATS:START -->
**317 providers · 9916 models · Updated 2026-12-20**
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
| HPC-AI | `hpc-ai` |
| Perplexity | `perplexity` |
| Abacus | `abacus` |
| Pareto Inference | `pareto` |
| KUAE Cloud Coding Plan | `kuae-cloud-coding-plan` |
| Runcrate | `runcrate` |
| ZeroGPU | `zerogpu` |
| xxapi | `xxapi` |
| ainetcafe | `ainetcafe` |
| Perplexity Agent | `perplexity-agent` |
| OpenReason | `openreason` |
| Jiekou.AI | `jiekou` |
| SCNet Token Plan | `scnet-token-plan` |
| Databricks | `databricks` |
| SaladCloud AI Gateway | `salad-cloud` |
| Poe | `poe` |
| Amazon Bedrock | `amazon-bedrock` |
| engy | `engy` |
| MiniMax (minimax.io) | `minimax` |
| Vertex | `google-vertex` |
| Neuralwatt | `neuralwatt` |
| Architect Inference | `liquid` |
| Ofox | `ofox` |
| Modelis | `modelis` |
| Reflection | `reflection` |
| EBCloud | `ebcloud` |
| AI/ML API | `aimlapi` |
| 50X | `fiftyx` |
| Cohere | `cohere` |
| Scaleway | `scaleway` |
| abliteration.ai | `abliteration-ai` |
| Nova | `nova` |
| Standard Compute | `standardcompute` |
| GraphN | `graphn` |
| JoinGonka | `joingonka` |
| LowRouter | `lowrouter` |
| Fireworks AI | `fireworks-ai` |
| IO.NET | `io-net` |
| Bothub | `bothub` |
| Munito AI (EU) | `munito-eu` |
| CrossModel | `crossmodel` |
| QiHang | `qihang-ai` |
| Kimchi Inference | `kimchi` |
| Merge Gateway | `merge-gateway` |
| Bailing | `bailing` |
| QVAC | `qvac` |
| Meta | `meta` |
| Tencent TokenHub | `tencent-tokenhub` |
| GitLab Duo | `gitlab` |
| HUMAIN | `humain` |
| above.dev | `above` |
| Qiniu | `qiniu-ai` |
| Eden AI | `edenai` |
| Oathbreaker AI | `oathbreaker` |
| Snowflake Cortex | `snowflake-cortex` |
| Zro | `zro` |
| StepFun (Global) | `stepfun-ai` |
| SenseNova (China) | `sensenova` |
| DotHoosh | `dothoosh` |
| Moonshot AI (China) | `moonshotai-cn` |
| Klavo AI | `klavo` |
| Synthetic | `synthetic` |
| BytePlus ModelArk | `byteplus` |
| Infer by Flow7 | `infer` |
| Mixlayer | `mixlayer` |
| Outer Labs | `outerlabs` |
| InferAll | `inferall` |
| Xiaomi | `xiaomi` |
| UnoRouter | `unorouter` |
| AI Power Grid | `aipg` |
| Upstage | `upstage` |
| Confidential AI | `confidential-ai` |
| Verda | `verda` |
| LMStudio | `lmstudio` |
| Umans AI Coding Plan | `umans-ai-coding-plan` |
| FrogBot | `frogbot` |
| JZSTOKEN | `jzstoken` |
| AIHubMix | `aihubmix` |
| Refuseless | `refuseless` |
| SAP AI Core | `sap-ai-core` |
| CoreWeave | `wandb` |
| AKI.IO | `aki-io` |
| OpenAI | `openai` |
| LLMTR | `llmtr` |
| APIKO | `apiko` |
| ParalonCloud | `paraloncloud` |
| Zenifra | `zenifra` |
| NaN | `nan` |
| Kunavo | `kunavo` |
| Sakana AI | `sakana` |
| SAGG | `sagg` |
| LucidQuery | `lucidquery` |
| AMD Token Lab (Global) | `amd-tokenlab` |
| Powerspring | `powerspring` |
| DInference | `dinference` |
| Wallaby | `wallaby` |
| Gisoo | `gisoo` |
| Hopper | `hopper` |
| Vercel AI Gateway | `vercel` |
| Baseten | `baseten` |
| Alibaba Token Plan | `alibaba-token-plan` |
| Friendli | `friendli` |
| Cloudflare Workers AI | `cloudflare-workers-ai` |
| Inference Cooperative | `inference-coop` |
| GitHub Copilot | `github-copilot` |
| Alibaba (China) | `alibaba-cn` |
| Tencent Token Plan | `tencent-token-plan` |
| Prime Inference | `prime` |
| Phala | `phala` |
| OpenRouter | `openrouter` |
| CheapestToken | `cheapest-token` |
| Doubleword | `doubleword` |
| RunInfra | `runinfra` |
| Aixy | `aixy` |
| CoralBricks | `coralbricks` |
| Nvidia | `nvidia` |
| Hubris | `hubris` |
| OCI Generative AI | `oci` |
| Pareto by Unbiased | `unbiased` |
| PrimaLabs | `primalabs` |
| Opper | `opper` |
| watsonx.ai | `watsonx` |
| DigitalOcean | `digitalocean` |
| Auriko | `auriko` |
| UplinkSwitch | `uplinkswitch` |
| TeamoRouter | `teamorouter` |
| OpenCode | `opencode` |
| Azure | `azure` |
| Volcengine Ark Coding Plan | `volcengine-coding-plan` |
| UncensuredAI | `uncensuredai` |
| SiliconFlow (China) | `siliconflow-cn` |
| MiniMax Token Plan (minimax.io) | `minimax-coding-plan` |
| Jalapeno Cloud | `jalapeno` |
| MiniMax Token Plan (minimax.cn) | `minimax-cn-coding-plan` |
| LLM Gateway | `llmgateway-providers` |
| NeoSmith | `neosmith` |
| Pioneer | `pioneer` |
| Alibaba Coding Plan (China) | `alibaba-coding-plan-cn` |
| NEAR AI Cloud | `nearai` |
| Vivgrid | `vivgrid` |
| StepFun (China) | `stepfun` |
| Tokenify | `tokenify` |
| Inferris | `inferris` |
| ProxyStacks Relay | `proxystacks` |
| Deep Infra | `deepinfra` |
| KoRouter | `korouter` |
| Thinking Machines | `thinkingmachines` |
| Claudinio | `claudinio` |
| OVHcloud AI Endpoints | `ovhcloud` |
| Morph | `morph` |
| Wally | `wally` |
| Kosmik Compute | `kosmik` |
| IteraCompute | `iteracompute` |
| Volcengine Ark | `volcengine` |
| InferX | `inferx` |
| Obscurify.ai | `obscurify` |
| Cloudflare AI Gateway | `cloudflare-ai-gateway` |
| Meganova | `meganova` |
| Phase Router | `phase` |
| Watt Cloud | `watt` |
| Atomic Chat | `atomic-chat` |
| CommandCode | `commandcode` |
| AI-ROUTER | `ai-router` |
| Gnani AI | `gnani` |
| Helicone | `helicone` |
| AbliteratedLLM | `abliteratedllm` |
| Kenari | `kenari` |
| Impossibl | `impossibl` |
| Boundless | `boundless` |
| Lyceum | `lyceum` |
| Melious | `melious` |
| FreeModel | `freemodel` |
| Inceptron | `inceptron` |
| Google | `google` |
| Charm Hyper | `hyper` |
| Modal | `modal` |
| Munito AI | `munito` |
| Nodecode | `nodecode` |
| RuAPI | `ruapi` |
| GMI Cloud | `gmicloud` |
| superbot | `superbot-gg` |
| AIGROW | `aigrow` |
| Sarvam AI | `sarvam` |
| Inference | `inference` |
| evroc | `evroc` |
| Hugging Face | `huggingface` |
| Vispark | `vispark` |
| Zhipu AI | `zhipuai` |
| Privatemode | `privatemode-ai` |
| Echo | `echo` |
| routing.run | `routing-run` |
| Autarcho | `autarcho` |
| Chutes | `chutes` |
| Z.AI | `zai` |
| EmpirioLabs AI | `empiriolabs` |
| Infomaniak | `infomaniak` |
| Bee by HEOSSI | `bee` |
| SubQ | `subq` |
| SOKKAN Router | `sokkan` |
| Ezkielyna | `ezkielyna` |
| klokintegration.se | `klokintegration` |
| DevPass (LLM Gateway) | `llmgateway` |
| DeepSeek | `deepseek` |
| Huawei Cloud MAAS | `huawei-maas` |
| submodel | `submodel` |
| Kitani | `kitani` |
| SayGM | `saygm` |
| Moark | `moark` |
| SandBase | `sandbase` |
| ZenMux | `zenmux` |
| TokenGo | `tokengo` |
| Arcee | `arcee` |
| Hetzner | `hetzner` |
| Inco | `inco` |
| TokenLab | `tokenlab` |
| Augure | `augure` |
| TokenWatt | `tokenwatt` |
| MiniMax (minimax.cn) | `minimax-cn` |
| Ambient | `ambient` |
| Umans AI | `umans-ai` |
| Rayline | `rayline` |
| Azure Cognitive Services | `azure-cognitive-services` |
| ai& | `aiand` |
| Logits | `logits` |
| CloudCode.ONE | `cloudcode` |
| Novita AI | `novita-ai` |
| Agnes AI | `agnes` |
| LongCat | `longcat` |
| Ollama Cloud | `ollama-cloud` |
| Respan | `respan` |
| Regolo AI | `regolo-ai` |
| CloudFerro Sherlock | `cloudferro-sherlock` |
| SiliconFlow | `siliconflow` |
| Adaption | `adaption` |
| 302.AI | `302ai` |
| stepping stone AG | `stepping-stone` |
| Unrestricted | `unrestricted` |
| Kimi For Coding (kimi.com) | `kimi-code-plan-cn` |
| Alibaba Token Plan (China) | `alibaba-token-plan-cn` |
| cheapaimodel | `cheapaimodel` |
| STACKIT | `stackit` |
| TensorX | `tensorx` |
| Venice AI | `venice` |
| Isoquant | `isoquant` |
| Berget.AI | `berget` |
| Alibaba | `alibaba` |
| Fortytwo | `fortytwo` |
| Wafer | `wafer.ai` |
| Alibaba Coding Plan | `alibaba-coding-plan` |
| Poolside | `poolside` |
| Concentrate | `concentrate` |
| Xiaomi Token Plan (Europe) | `xiaomi-token-plan-ams` |
| Vultr | `vultr` |
| ClinePass | `cline-pass` |
| Kimi For Coding (kimi.ai) | `kimi-code-plan-global` |
| Adzuki AI | `adzuki` |
| Hostinger Router | `hostinger-router` |
| meraGPT | `meragpt` |
| Synthorai | `synthorai` |
| Requesty | `requesty` |
| Cerebras | `cerebras` |
| Keln | `keln` |
| Tencent Coding Plan (China) | `tencent-coding-plan` |
| Groq | `groq` |
| TokenRouter | `tokenrouter` |
| SambaNova | `sambanova` |
| Inference APIs | `inferenceapis` |
| AMD Token Factory (China) | `amd` |
| Anthropic | `anthropic` |
| Lynkr | `lynkr` |
| Vertex (Anthropic) | `google-vertex-anthropic` |
| cheapllm.shop | `cheapllm` |
| CedarLLM | `cedarllm` |
| Vancine | `vancine` |
| Cortecs | `cortecs` |
| AnonRouter | `anonrouter` |
| Nebius Token Factory | `nebius` |
| Z.AI Coding Plan | `zai-coding-plan` |
| Tenstorrent | `tenstorrent` |
| Bumo Router | `bumo` |
| Kilo Gateway | `kilo` |
| GreenPT | `greenpt` |
| DaoXE | `daoxe` |
| SCX.ai | `scx-ai` |
| OpenCode Go | `opencode-go` |
| OrcaRouter | `orcarouter` |
| Zhipu AI Coding Plan | `zhipuai-coding-plan` |
| ModelScope | `modelscope` |
| Entrim | `entrim` |
| NanoGPT | `nano-gpt` |
| SpaceXSI | `xai` |
| Xpersona | `xpersona` |
| nokeep | `nokeep` |
| Mallard AI | `mallard` |
| Moonshot AI | `moonshotai` |
| Pendra | `pendra` |
| Neon | `neon` |
| Zeldoc | `zeldoc` |
| TheRouter | `therouter` |
| D.Run (China) | `drun` |
| Infersia | `infersia` |
| LithosAI | `lithosai` |
| Subconscious | `subconscious` |
| Moneo | `moneo` |
| Xiaomi Token Plan (Singapore) | `xiaomi-token-plan-sgp` |
| Teapot Router | `teapot-router` |
| FastRouter | `fastrouter` |
| Mistral | `mistral` |
| Tinfoil | `tinfoil` |
| Crusoe | `crusoe` |
| Xiaomi Token Plan (China) | `xiaomi-token-plan-cn` |
| Modular | `modular` |
| Together AI | `togetherai` |
| Token Harbor | `tokenharbor` |
| SparrowCodes | `sparrowcodes` |
| Inception | `inception` |
| Frequency | `frequency` |
<!-- PROVIDERS:END -->

## License

MIT
