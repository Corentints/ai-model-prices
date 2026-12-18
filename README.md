# ai-model-prices

[![npm](https://img.shields.io/npm/v/ai-model-prices)](https://www.npmjs.com/package/ai-model-prices)
[![npm downloads](https://img.shields.io/npm/dm/ai-model-prices)](https://www.npmjs.com/package/ai-model-prices)

Pricing data for AI models, typed and kept up to date daily from [models.dev](https://models.dev).

<!-- STATS:START -->
**317 providers · 9803 models · Updated 2026-12-18**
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
| Bailing | `bailing` |
| Perplexity | `perplexity` |
| Logits | `logits` |
| LucidQuery | `lucidquery` |
| Hostinger Router | `hostinger-router` |
| SubQ | `subq` |
| FrogBot | `frogbot` |
| Ollama Cloud | `ollama-cloud` |
| Tencent Coding Plan (China) | `tencent-coding-plan` |
| Infer by Flow7 | `infer` |
| Arcee | `arcee` |
| Infersia | `infersia` |
| Scaleway | `scaleway` |
| PrimaLabs | `primalabs` |
| Azure Cognitive Services | `azure-cognitive-services` |
| Z.AI | `zai` |
| Wallaby | `wallaby` |
| TensorX | `tensorx` |
| Cloudflare Workers AI | `cloudflare-workers-ai` |
| SaladCloud AI Gateway | `salad-cloud` |
| Amazon Bedrock | `amazon-bedrock` |
| Subconscious | `subconscious` |
| CrossModel | `crossmodel` |
| Doubleword | `doubleword` |
| TokenGo | `tokengo` |
| Venice AI | `venice` |
| Moonshot AI | `moonshotai` |
| JZSTOKEN | `jzstoken` |
| Zhipu AI Coding Plan | `zhipuai-coding-plan` |
| Munito AI (EU) | `munito-eu` |
| ModelScope | `modelscope` |
| Powerspring | `powerspring` |
| NeoSmith | `neosmith` |
| Sarvam AI | `sarvam` |
| Poe | `poe` |
| AnonRouter | `anonrouter` |
| ClinePass | `cline-pass` |
| SAP AI Core | `sap-ai-core` |
| OVHcloud AI Endpoints | `ovhcloud` |
| Nvidia | `nvidia` |
| CommandCode | `commandcode` |
| EBCloud | `ebcloud` |
| QiHang | `qihang-ai` |
| ParalonCloud | `paraloncloud` |
| Zhipu AI | `zhipuai` |
| SpaceXSI | `xai` |
| Volcengine Ark | `volcengine` |
| UncensuredAI | `uncensuredai` |
| Moark | `moark` |
| SCX.ai | `scx-ai` |
| Xiaomi | `xiaomi` |
| CloudCode.ONE | `cloudcode` |
| Xpersona | `xpersona` |
| GreenPT | `greenpt` |
| cheapaimodel | `cheapaimodel` |
| Perplexity Agent | `perplexity-agent` |
| Architect Inference | `liquid` |
| Frequency | `frequency` |
| Morph | `morph` |
| MiniMax (minimax.io) | `minimax` |
| AI Power Grid | `aipg` |
| GMI Cloud | `gmicloud` |
| Neuralwatt | `neuralwatt` |
| Jiekou.AI | `jiekou` |
| Vertex (Anthropic) | `google-vertex-anthropic` |
| Umans AI Coding Plan | `umans-ai-coding-plan` |
| Adzuki AI | `adzuki` |
| Atomic Chat | `atomic-chat` |
| Hubris | `hubris` |
| TokenWatt | `tokenwatt` |
| Gnani AI | `gnani` |
| IO.NET | `io-net` |
| Huawei Cloud MAAS | `huawei-maas` |
| Sakana AI | `sakana` |
| Refuseless | `refuseless` |
| DInference | `dinference` |
| StepFun (China) | `stepfun` |
| SambaNova | `sambanova` |
| Tinfoil | `tinfoil` |
| Entrim | `entrim` |
| RunInfra | `runinfra` |
| UplinkSwitch | `uplinkswitch` |
| Xiaomi Token Plan (Europe) | `xiaomi-token-plan-ams` |
| Alibaba Token Plan (China) | `alibaba-token-plan-cn` |
| GitHub Copilot | `github-copilot` |
| Boundless | `boundless` |
| Ezkielyna | `ezkielyna` |
| MiniMax Token Plan (minimax.cn) | `minimax-cn-coding-plan` |
| Fortytwo | `fortytwo` |
| Impossibl | `impossibl` |
| Watt Cloud | `watt` |
| Respan | `respan` |
| Regolo AI | `regolo-ai` |
| Helicone | `helicone` |
| Kimi For Coding (kimi.com) | `kimi-code-plan-cn` |
| Nebius Token Factory | `nebius` |
| CoreWeave | `wandb` |
| Moonshot AI (China) | `moonshotai-cn` |
| Kilo Gateway | `kilo` |
| Cerebras | `cerebras` |
| ainetcafe | `ainetcafe` |
| Qiniu | `qiniu-ai` |
| Prime Inference | `prime` |
| Hopper | `hopper` |
| Vispark | `vispark` |
| ZeroGPU | `zerogpu` |
| Phase Router | `phase` |
| Kunavo | `kunavo` |
| APIKO | `apiko` |
| Snowflake Cortex | `snowflake-cortex` |
| Oathbreaker AI | `oathbreaker` |
| SandBase | `sandbase` |
| Isoquant | `isoquant` |
| cheapllm.shop | `cheapllm` |
| Lynkr | `lynkr` |
| Vancine | `vancine` |
| Google | `google` |
| Modelis | `modelis` |
| SayGM | `saygm` |
| ProxyStacks Relay | `proxystacks` |
| Mixlayer | `mixlayer` |
| EmpirioLabs AI | `empiriolabs` |
| STACKIT | `stackit` |
| Reflection | `reflection` |
| InferX | `inferx` |
| AbliteratedLLM | `abliteratedllm` |
| SparrowCodes | `sparrowcodes` |
| NanoGPT | `nano-gpt` |
| submodel | `submodel` |
| Cloudflare AI Gateway | `cloudflare-ai-gateway` |
| Azure | `azure` |
| OpenAI | `openai` |
| Runcrate | `runcrate` |
| Pareto by Unbiased | `unbiased` |
| Kimchi Inference | `kimchi` |
| MiniMax (minimax.cn) | `minimax-cn` |
| evroc | `evroc` |
| meraGPT | `meragpt` |
| TeamoRouter | `teamorouter` |
| Anthropic | `anthropic` |
| Modal | `modal` |
| Autarcho | `autarcho` |
| engy | `engy` |
| Token Harbor | `tokenharbor` |
| Thinking Machines | `thinkingmachines` |
| Augure | `augure` |
| Deep Infra | `deepinfra` |
| Nodecode | `nodecode` |
| JoinGonka | `joingonka` |
| ZenMux | `zenmux` |
| HPC-AI | `hpc-ai` |
| Tencent TokenHub | `tencent-tokenhub` |
| Alibaba | `alibaba` |
| Meganova | `meganova` |
| Munito AI | `munito` |
| Bee by HEOSSI | `bee` |
| Confidential AI | `confidential-ai` |
| LithosAI | `lithosai` |
| DotHoosh | `dothoosh` |
| AIHubMix | `aihubmix` |
| stepping stone AG | `stepping-stone` |
| Abacus | `abacus` |
| Kitani | `kitani` |
| Tencent Token Plan | `tencent-token-plan` |
| SCNet Token Plan | `scnet-token-plan` |
| 302.AI | `302ai` |
| Keln | `keln` |
| Ofox | `ofox` |
| NaN | `nan` |
| Tokenify | `tokenify` |
| Wally | `wally` |
| Berget.AI | `berget` |
| TokenRouter | `tokenrouter` |
| Alibaba Coding Plan (China) | `alibaba-coding-plan-cn` |
| DevPass (LLM Gateway) | `llmgateway` |
| Bumo Router | `bumo` |
| GraphN | `graphn` |
| Cortecs | `cortecs` |
| Privatemode | `privatemode-ai` |
| Vercel AI Gateway | `vercel` |
| OpenCode | `opencode` |
| Nova | `nova` |
| CedarLLM | `cedarllm` |
| Upstage | `upstage` |
| Jalapeno Cloud | `jalapeno` |
| Inference APIs | `inferenceapis` |
| Zro | `zro` |
| routing.run | `routing-run` |
| Meta | `meta` |
| AIGROW | `aigrow` |
| AMD Token Factory (China) | `amd` |
| Phala | `phala` |
| SenseNova (China) | `sensenova` |
| xxapi | `xxapi` |
| Inceptron | `inceptron` |
| AKI.IO | `aki-io` |
| FastRouter | `fastrouter` |
| Outer Labs | `outerlabs` |
| Melious | `melious` |
| AMD Token Lab (Global) | `amd-tokenlab` |
| Inception | `inception` |
| Kenari | `kenari` |
| Xiaomi Token Plan (China) | `xiaomi-token-plan-cn` |
| Vertex | `google-vertex` |
| Rayline | `rayline` |
| UnoRouter | `unorouter` |
| AI-ROUTER | `ai-router` |
| Echo | `echo` |
| CoralBricks | `coralbricks` |
| QVAC | `qvac` |
| LLM Gateway | `llmgateway-providers` |
| Novita AI | `novita-ai` |
| OrcaRouter | `orcarouter` |
| OpenReason | `openreason` |
| Xiaomi Token Plan (Singapore) | `xiaomi-token-plan-sgp` |
| Ambient | `ambient` |
| Chutes | `chutes` |
| Wafer | `wafer.ai` |
| Infomaniak | `infomaniak` |
| Synthorai | `synthorai` |
| Gisoo | `gisoo` |
| Together AI | `togetherai` |
| Baseten | `baseten` |
| Vultr | `vultr` |
| IteraCompute | `iteracompute` |
| LLMTR | `llmtr` |
| Cohere | `cohere` |
| OpenRouter | `openrouter` |
| Zenifra | `zenifra` |
| RuAPI | `ruapi` |
| Crusoe | `crusoe` |
| 50X | `fiftyx` |
| DaoXE | `daoxe` |
| Inference | `inference` |
| Pareto Inference | `pareto` |
| Z.AI Coding Plan | `zai-coding-plan` |
| Klavo AI | `klavo` |
| Alibaba (China) | `alibaba-cn` |
| Unrestricted | `unrestricted` |
| FreeModel | `freemodel` |
| SAGG | `sagg` |
| D.Run (China) | `drun` |
| GitLab Duo | `gitlab` |
| above.dev | `above` |
| Requesty | `requesty` |
| Inferris | `inferris` |
| Bothub | `bothub` |
| CloudFerro Sherlock | `cloudferro-sherlock` |
| Claudinio | `claudinio` |
| Aixy | `aixy` |
| HUMAIN | `humain` |
| InferAll | `inferall` |
| LMStudio | `lmstudio` |
| Auriko | `auriko` |
| superbot | `superbot-gg` |
| abliteration.ai | `abliteration-ai` |
| Groq | `groq` |
| SiliconFlow (China) | `siliconflow-cn` |
| Alibaba Coding Plan | `alibaba-coding-plan` |
| Agnes AI | `agnes` |
| KUAE Cloud Coding Plan | `kuae-cloud-coding-plan` |
| Inference Cooperative | `inference-coop` |
| Concentrate | `concentrate` |
| watsonx.ai | `watsonx` |
| Hetzner | `hetzner` |
| Volcengine Ark Coding Plan | `volcengine-coding-plan` |
| Modular | `modular` |
| Fireworks AI | `fireworks-ai` |
| Eden AI | `edenai` |
| Alibaba Token Plan | `alibaba-token-plan` |
| Lyceum | `lyceum` |
| Neon | `neon` |
| Friendli | `friendli` |
| Obscurify.ai | `obscurify` |
| LowRouter | `lowrouter` |
| ai& | `aiand` |
| Verda | `verda` |
| Merge Gateway | `merge-gateway` |
| Adaption | `adaption` |
| klokintegration.se | `klokintegration` |
| Standard Compute | `standardcompute` |
| OCI Generative AI | `oci` |
| Inco | `inco` |
| OpenCode Go | `opencode-go` |
| LongCat | `longcat` |
| Teapot Router | `teapot-router` |
| TokenLab | `tokenlab` |
| Kimi For Coding (kimi.ai) | `kimi-code-plan-global` |
| MiniMax Token Plan (minimax.io) | `minimax-coding-plan` |
| Mallard AI | `mallard` |
| Poolside | `poolside` |
| Tenstorrent | `tenstorrent` |
| NEAR AI Cloud | `nearai` |
| SOKKAN Router | `sokkan` |
| DeepSeek | `deepseek` |
| TheRouter | `therouter` |
| Databricks | `databricks` |
| Kosmik Compute | `kosmik` |
| Pioneer | `pioneer` |
| Pendra | `pendra` |
| nokeep | `nokeep` |
| Hugging Face | `huggingface` |
| StepFun (Global) | `stepfun-ai` |
| BytePlus ModelArk | `byteplus` |
| Charm Hyper | `hyper` |
| CheapestToken | `cheapest-token` |
| Mistral | `mistral` |
| Vivgrid | `vivgrid` |
| Synthetic | `synthetic` |
| AI/ML API | `aimlapi` |
| Moneo | `moneo` |
| DigitalOcean | `digitalocean` |
| SiliconFlow | `siliconflow` |
| Umans AI | `umans-ai` |
| Opper | `opper` |
| KoRouter | `korouter` |
| Zeldoc | `zeldoc` |
<!-- PROVIDERS:END -->

## License

MIT
