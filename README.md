# ai-model-prices

[![npm](https://img.shields.io/npm/v/ai-model-prices)](https://www.npmjs.com/package/ai-model-prices)
[![npm downloads](https://img.shields.io/npm/dm/ai-model-prices)](https://www.npmjs.com/package/ai-model-prices)

Pricing data for AI models, typed and kept up to date daily from [models.dev](https://models.dev).

<!-- STATS:START -->
**317 providers · 9726 models · Updated 2026-12-15**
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
| Synthorai | `synthorai` |
| Watt Cloud | `watt` |
| Baseten | `baseten` |
| Umans AI Coding Plan | `umans-ai-coding-plan` |
| Nebius Token Factory | `nebius` |
| LLM Gateway | `llmgateway-providers` |
| InferX | `inferx` |
| AKI.IO | `aki-io` |
| OpenReason | `openreason` |
| OpenAI | `openai` |
| OpenRouter | `openrouter` |
| SayGM | `saygm` |
| CommandCode | `commandcode` |
| RuAPI | `ruapi` |
| Munito AI | `munito` |
| CoreWeave | `wandb` |
| Outer Labs | `outerlabs` |
| Zenifra | `zenifra` |
| Privatemode | `privatemode-ai` |
| STACKIT | `stackit` |
| Pareto by Unbiased | `unbiased` |
| OpenCode | `opencode` |
| Reflection | `reflection` |
| AnonRouter | `anonrouter` |
| Hostinger Router | `hostinger-router` |
| ProxyStacks Relay | `proxystacks` |
| ZeroGPU | `zerogpu` |
| Cortecs | `cortecs` |
| cheapaimodel | `cheapaimodel` |
| SparrowCodes | `sparrowcodes` |
| cheapllm.shop | `cheapllm` |
| UplinkSwitch | `uplinkswitch` |
| evroc | `evroc` |
| CedarLLM | `cedarllm` |
| Logits | `logits` |
| Chutes | `chutes` |
| LucidQuery | `lucidquery` |
| Venice AI | `venice` |
| Anthropic | `anthropic` |
| FrogBot | `frogbot` |
| EmpirioLabs AI | `empiriolabs` |
| RunInfra | `runinfra` |
| GMI Cloud | `gmicloud` |
| Cerebras | `cerebras` |
| Modelis | `modelis` |
| CloudFerro Sherlock | `cloudferro-sherlock` |
| Aixy | `aixy` |
| Cloudflare Workers AI | `cloudflare-workers-ai` |
| Mallard AI | `mallard` |
| Vispark | `vispark` |
| DotHoosh | `dothoosh` |
| HPC-AI | `hpc-ai` |
| AI/ML API | `aimlapi` |
| MiniMax Token Plan (minimax.io) | `minimax-coding-plan` |
| SiliconFlow (China) | `siliconflow-cn` |
| Hetzner | `hetzner` |
| Morph | `morph` |
| Zro | `zro` |
| Eden AI | `edenai` |
| SAP AI Core | `sap-ai-core` |
| Zhipu AI | `zhipuai` |
| AMD Token Lab (Global) | `amd-tokenlab` |
| Alibaba Token Plan (China) | `alibaba-token-plan-cn` |
| DeepSeek | `deepseek` |
| Requesty | `requesty` |
| Inference | `inference` |
| Alibaba Coding Plan | `alibaba-coding-plan` |
| Arcee | `arcee` |
| Groq | `groq` |
| Refuseless | `refuseless` |
| ParalonCloud | `paraloncloud` |
| Inco | `inco` |
| Neon | `neon` |
| Standard Compute | `standardcompute` |
| Ezkielyna | `ezkielyna` |
| Qiniu | `qiniu-ai` |
| Ofox | `ofox` |
| Bothub | `bothub` |
| Z.AI | `zai` |
| Keln | `keln` |
| Jiekou.AI | `jiekou` |
| ClinePass | `cline-pass` |
| Xiaomi Token Plan (Europe) | `xiaomi-token-plan-ams` |
| PrimaLabs | `primalabs` |
| SCX.ai | `scx-ai` |
| Synthetic | `synthetic` |
| Umans AI | `umans-ai` |
| Rayline | `rayline` |
| superbot | `superbot-gg` |
| Pareto Inference | `pareto` |
| Azure | `azure` |
| Adzuki AI | `adzuki` |
| Runcrate | `runcrate` |
| Nova | `nova` |
| AIGROW | `aigrow` |
| Xpersona | `xpersona` |
| above.dev | `above` |
| LMStudio | `lmstudio` |
| Doubleword | `doubleword` |
| Alibaba Token Plan | `alibaba-token-plan` |
| Infersia | `infersia` |
| QiHang | `qihang-ai` |
| SOKKAN Router | `sokkan` |
| LongCat | `longcat` |
| Inference Cooperative | `inference-coop` |
| OCI Generative AI | `oci` |
| Inference APIs | `inferenceapis` |
| Hopper | `hopper` |
| JoinGonka | `joingonka` |
| Charm Hyper | `hyper` |
| Meganova | `meganova` |
| Merge Gateway | `merge-gateway` |
| Respan | `respan` |
| Databricks | `databricks` |
| HUMAIN | `humain` |
| Impossibl | `impossibl` |
| Kimi For Coding (kimi.ai) | `kimi-code-plan-global` |
| SambaNova | `sambanova` |
| FreeModel | `freemodel` |
| IO.NET | `io-net` |
| Token Harbor | `tokenharbor` |
| Scaleway | `scaleway` |
| Inferris | `inferris` |
| Oathbreaker AI | `oathbreaker` |
| Volcengine Ark | `volcengine` |
| Cohere | `cohere` |
| nokeep | `nokeep` |
| InferAll | `inferall` |
| klokintegration.se | `klokintegration` |
| OpenCode Go | `opencode-go` |
| Frequency | `frequency` |
| Phala | `phala` |
| TeamoRouter | `teamorouter` |
| Crusoe | `crusoe` |
| Xiaomi Token Plan (Singapore) | `xiaomi-token-plan-sgp` |
| Architect Inference | `liquid` |
| routing.run | `routing-run` |
| Nodecode | `nodecode` |
| GraphN | `graphn` |
| Sarvam AI | `sarvam` |
| Thinking Machines | `thinkingmachines` |
| SaladCloud AI Gateway | `salad-cloud` |
| Munito AI (EU) | `munito-eu` |
| NeoSmith | `neosmith` |
| QVAC | `qvac` |
| Tinfoil | `tinfoil` |
| DevPass (LLM Gateway) | `llmgateway` |
| Wally | `wally` |
| Mistral | `mistral` |
| Tencent Token Plan | `tencent-token-plan` |
| Azure Cognitive Services | `azure-cognitive-services` |
| Inception | `inception` |
| Kitani | `kitani` |
| Wallaby | `wallaby` |
| DaoXE | `daoxe` |
| NEAR AI Cloud | `nearai` |
| Powerspring | `powerspring` |
| GreenPT | `greenpt` |
| Sakana AI | `sakana` |
| ainetcafe | `ainetcafe` |
| Volcengine Ark Coding Plan | `volcengine-coding-plan` |
| Tencent TokenHub | `tencent-tokenhub` |
| Neuralwatt | `neuralwatt` |
| Xiaomi | `xiaomi` |
| Upstage | `upstage` |
| MiniMax (minimax.cn) | `minimax-cn` |
| Alibaba Coding Plan (China) | `alibaba-coding-plan-cn` |
| Moonshot AI (China) | `moonshotai-cn` |
| LowRouter | `lowrouter` |
| Friendli | `friendli` |
| Vivgrid | `vivgrid` |
| GitHub Copilot | `github-copilot` |
| StepFun (Global) | `stepfun-ai` |
| Kilo Gateway | `kilo` |
| Infomaniak | `infomaniak` |
| AIHubMix | `aihubmix` |
| CloudCode.ONE | `cloudcode` |
| Moark | `moark` |
| Pendra | `pendra` |
| Mixlayer | `mixlayer` |
| Modal | `modal` |
| NanoGPT | `nano-gpt` |
| Bee by HEOSSI | `bee` |
| Lynkr | `lynkr` |
| Perplexity Agent | `perplexity-agent` |
| watsonx.ai | `watsonx` |
| MiniMax (minimax.io) | `minimax` |
| SAGG | `sagg` |
| Phase Router | `phase` |
| LLMTR | `llmtr` |
| Kenari | `kenari` |
| Kimi For Coding (kimi.com) | `kimi-code-plan-cn` |
| SiliconFlow | `siliconflow` |
| Regolo AI | `regolo-ai` |
| meraGPT | `meragpt` |
| Deep Infra | `deepinfra` |
| Unrestricted | `unrestricted` |
| Together AI | `togetherai` |
| Huawei Cloud MAAS | `huawei-maas` |
| Gisoo | `gisoo` |
| CoralBricks | `coralbricks` |
| SenseNova (China) | `sensenova` |
| Moonshot AI | `moonshotai` |
| SandBase | `sandbase` |
| Google | `google` |
| UncensuredAI | `uncensuredai` |
| Lyceum | `lyceum` |
| Moneo | `moneo` |
| GitLab Duo | `gitlab` |
| AMD Token Factory (China) | `amd` |
| Obscurify.ai | `obscurify` |
| LithosAI | `lithosai` |
| Tencent Coding Plan (China) | `tencent-coding-plan` |
| Atomic Chat | `atomic-chat` |
| stepping stone AG | `stepping-stone` |
| BytePlus ModelArk | `byteplus` |
| CrossModel | `crossmodel` |
| AbliteratedLLM | `abliteratedllm` |
| Poolside | `poolside` |
| Cloudflare AI Gateway | `cloudflare-ai-gateway` |
| Vertex (Anthropic) | `google-vertex-anthropic` |
| NaN | `nan` |
| Wafer | `wafer.ai` |
| Z.AI Coding Plan | `zai-coding-plan` |
| Concentrate | `concentrate` |
| SpaceXSI | `xai` |
| abliteration.ai | `abliteration-ai` |
| Teapot Router | `teapot-router` |
| Autarcho | `autarcho` |
| Berget.AI | `berget` |
| JZSTOKEN | `jzstoken` |
| Helicone | `helicone` |
| Claudinio | `claudinio` |
| KoRouter | `korouter` |
| Modular | `modular` |
| Alibaba (China) | `alibaba-cn` |
| 302.AI | `302ai` |
| Zhipu AI Coding Plan | `zhipuai-coding-plan` |
| AI-ROUTER | `ai-router` |
| ModelScope | `modelscope` |
| Echo | `echo` |
| Novita AI | `novita-ai` |
| D.Run (China) | `drun` |
| SubQ | `subq` |
| EBCloud | `ebcloud` |
| Vertex | `google-vertex` |
| Hugging Face | `huggingface` |
| KUAE Cloud Coding Plan | `kuae-cloud-coding-plan` |
| Perplexity | `perplexity` |
| Alibaba | `alibaba` |
| Fortytwo | `fortytwo` |
| TokenGo | `tokengo` |
| StepFun (China) | `stepfun` |
| Meta | `meta` |
| Poe | `poe` |
| Xiaomi Token Plan (China) | `xiaomi-token-plan-cn` |
| Gnani AI | `gnani` |
| submodel | `submodel` |
| TokenWatt | `tokenwatt` |
| Adaption | `adaption` |
| ai& | `aiand` |
| TensorX | `tensorx` |
| Kimchi Inference | `kimchi` |
| Isoquant | `isoquant` |
| UnoRouter | `unorouter` |
| TokenRouter | `tokenrouter` |
| FastRouter | `fastrouter` |
| Zeldoc | `zeldoc` |
| Pioneer | `pioneer` |
| xxapi | `xxapi` |
| Amazon Bedrock | `amazon-bedrock` |
| Melious | `melious` |
| Tenstorrent | `tenstorrent` |
| Prime Inference | `prime` |
| MiniMax Token Plan (minimax.cn) | `minimax-cn-coding-plan` |
| Auriko | `auriko` |
| engy | `engy` |
| Infer by Flow7 | `infer` |
| OrcaRouter | `orcarouter` |
| SCNet Token Plan | `scnet-token-plan` |
| Ambient | `ambient` |
| Subconscious | `subconscious` |
| Tokenify | `tokenify` |
| Fireworks AI | `fireworks-ai` |
| TokenLab | `tokenlab` |
| Entrim | `entrim` |
| Inceptron | `inceptron` |
| Vancine | `vancine` |
| Vercel AI Gateway | `vercel` |
| Hubris | `hubris` |
| Bailing | `bailing` |
| Kunavo | `kunavo` |
| Verda | `verda` |
| APIKO | `apiko` |
| Opper | `opper` |
| Klavo AI | `klavo` |
| DigitalOcean | `digitalocean` |
| 50X | `fiftyx` |
| Bumo Router | `bumo` |
| TheRouter | `therouter` |
| Kosmik Compute | `kosmik` |
| Jalapeno Cloud | `jalapeno` |
| IteraCompute | `iteracompute` |
| Vultr | `vultr` |
| DInference | `dinference` |
| Nvidia | `nvidia` |
| CheapestToken | `cheapest-token` |
| Ollama Cloud | `ollama-cloud` |
| Boundless | `boundless` |
| OVHcloud AI Endpoints | `ovhcloud` |
| Abacus | `abacus` |
| Snowflake Cortex | `snowflake-cortex` |
| Augure | `augure` |
| AI Power Grid | `aipg` |
| Agnes AI | `agnes` |
| Confidential AI | `confidential-ai` |
| ZenMux | `zenmux` |
<!-- PROVIDERS:END -->

## License

MIT
