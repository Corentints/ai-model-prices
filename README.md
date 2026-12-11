# ai-model-prices

[![npm](https://img.shields.io/npm/v/ai-model-prices)](https://www.npmjs.com/package/ai-model-prices)
[![npm downloads](https://img.shields.io/npm/dm/ai-model-prices)](https://www.npmjs.com/package/ai-model-prices)

Pricing data for AI models, typed and kept up to date daily from [models.dev](https://models.dev).

<!-- STATS:START -->
**317 providers · 9659 models · Updated 2026-12-11**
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
| TokenWatt | `tokenwatt` |
| Vertex | `google-vertex` |
| Kimi For Coding (kimi.ai) | `kimi-code-plan-global` |
| Cloudflare AI Gateway | `cloudflare-ai-gateway` |
| TokenGo | `tokengo` |
| Ezkielyna | `ezkielyna` |
| Autarcho | `autarcho` |
| Hugging Face | `huggingface` |
| AI-ROUTER | `ai-router` |
| Poe | `poe` |
| PrimaLabs | `primalabs` |
| Hostinger Router | `hostinger-router` |
| Munito AI | `munito` |
| Jiekou.AI | `jiekou` |
| 302.AI | `302ai` |
| Anthropic | `anthropic` |
| Gnani AI | `gnani` |
| OpenReason | `openreason` |
| Bothub | `bothub` |
| STACKIT | `stackit` |
| OpenCode | `opencode` |
| Eden AI | `edenai` |
| CrossModel | `crossmodel` |
| Venice AI | `venice` |
| Merge Gateway | `merge-gateway` |
| Xiaomi | `xiaomi` |
| Kenari | `kenari` |
| LLM Gateway | `llmgateway-providers` |
| Tencent Coding Plan (China) | `tencent-coding-plan` |
| Vispark | `vispark` |
| LithosAI | `lithosai` |
| Z.AI Coding Plan | `zai-coding-plan` |
| CoreWeave | `wandb` |
| Kunavo | `kunavo` |
| LowRouter | `lowrouter` |
| above.dev | `above` |
| cheapllm.shop | `cheapllm` |
| StepFun (Global) | `stepfun-ai` |
| ai& | `aiand` |
| Synthetic | `synthetic` |
| Xiaomi Token Plan (China) | `xiaomi-token-plan-cn` |
| Vercel AI Gateway | `vercel` |
| OpenCode Go | `opencode-go` |
| Inference APIs | `inferenceapis` |
| StepFun (China) | `stepfun` |
| Modal | `modal` |
| SubQ | `subq` |
| SparrowCodes | `sparrowcodes` |
| Adzuki AI | `adzuki` |
| TheRouter | `therouter` |
| EBCloud | `ebcloud` |
| DInference | `dinference` |
| ClinePass | `cline-pass` |
| Ollama Cloud | `ollama-cloud` |
| evroc | `evroc` |
| GitLab Duo | `gitlab` |
| xxapi | `xxapi` |
| KoRouter | `korouter` |
| AI/ML API | `aimlapi` |
| InferX | `inferx` |
| OpenRouter | `openrouter` |
| Sakana AI | `sakana` |
| Baseten | `baseten` |
| Auriko | `auriko` |
| engy | `engy` |
| 50X | `fiftyx` |
| MiniMax Token Plan (minimax.cn) | `minimax-cn-coding-plan` |
| Perplexity | `perplexity` |
| Amazon Bedrock | `amazon-bedrock` |
| SCX.ai | `scx-ai` |
| Respan | `respan` |
| Infer by Flow7 | `infer` |
| GMI Cloud | `gmicloud` |
| Deep Infra | `deepinfra` |
| Architect Inference | `liquid` |
| SiliconFlow | `siliconflow` |
| DeepSeek | `deepseek` |
| Tenstorrent | `tenstorrent` |
| Cohere | `cohere` |
| SCNet Token Plan | `scnet-token-plan` |
| ProxyStacks Relay | `proxystacks` |
| Pioneer | `pioneer` |
| AIHubMix | `aihubmix` |
| Opper | `opper` |
| Wally | `wally` |
| Tencent TokenHub | `tencent-tokenhub` |
| Ambient | `ambient` |
| Pareto by Unbiased | `unbiased` |
| Regolo AI | `regolo-ai` |
| SpaceXSI | `xai` |
| Claudinio | `claudinio` |
| FastRouter | `fastrouter` |
| Azure Cognitive Services | `azure-cognitive-services` |
| Poolside | `poolside` |
| Obscurify.ai | `obscurify` |
| MiniMax Token Plan (minimax.io) | `minimax-coding-plan` |
| watsonx.ai | `watsonx` |
| Alibaba (China) | `alibaba-cn` |
| Pendra | `pendra` |
| Boundless | `boundless` |
| Ofox | `ofox` |
| CheapestToken | `cheapest-token` |
| Kilo Gateway | `kilo` |
| Moneo | `moneo` |
| TokenLab | `tokenlab` |
| Confidential AI | `confidential-ai` |
| Unrestricted | `unrestricted` |
| RunInfra | `runinfra` |
| Huawei Cloud MAAS | `huawei-maas` |
| Hubris | `hubris` |
| Aixy | `aixy` |
| Databricks | `databricks` |
| Logits | `logits` |
| ZeroGPU | `zerogpu` |
| Impossibl | `impossibl` |
| AbliteratedLLM | `abliteratedllm` |
| SaladCloud AI Gateway | `salad-cloud` |
| APIKO | `apiko` |
| Groq | `groq` |
| Mallard AI | `mallard` |
| Isoquant | `isoquant` |
| Alibaba Coding Plan | `alibaba-coding-plan` |
| DaoXE | `daoxe` |
| Inception | `inception` |
| Zro | `zro` |
| Thinking Machines | `thinkingmachines` |
| Nova | `nova` |
| DevPass (LLM Gateway) | `llmgateway` |
| LongCat | `longcat` |
| LLMTR | `llmtr` |
| Helicone | `helicone` |
| KUAE Cloud Coding Plan | `kuae-cloud-coding-plan` |
| D.Run (China) | `drun` |
| Gisoo | `gisoo` |
| Novita AI | `novita-ai` |
| Bee by HEOSSI | `bee` |
| Umans AI | `umans-ai` |
| IteraCompute | `iteracompute` |
| Tinfoil | `tinfoil` |
| SAP AI Core | `sap-ai-core` |
| EmpirioLabs AI | `empiriolabs` |
| Watt Cloud | `watt` |
| cheapaimodel | `cheapaimodel` |
| Oathbreaker AI | `oathbreaker` |
| Nvidia | `nvidia` |
| Fortytwo | `fortytwo` |
| Inference Cooperative | `inference-coop` |
| SiliconFlow (China) | `siliconflow-cn` |
| Phala | `phala` |
| SandBase | `sandbase` |
| Requesty | `requesty` |
| Neon | `neon` |
| RuAPI | `ruapi` |
| MiniMax (minimax.io) | `minimax` |
| Vultr | `vultr` |
| OVHcloud AI Endpoints | `ovhcloud` |
| Fireworks AI | `fireworks-ai` |
| Teapot Router | `teapot-router` |
| CloudCode.ONE | `cloudcode` |
| Hopper | `hopper` |
| Frequency | `frequency` |
| Entrim | `entrim` |
| SAGG | `sagg` |
| Echo | `echo` |
| Meta | `meta` |
| AnonRouter | `anonrouter` |
| Sarvam AI | `sarvam` |
| Charm Hyper | `hyper` |
| Atomic Chat | `atomic-chat` |
| TokenRouter | `tokenrouter` |
| FreeModel | `freemodel` |
| TensorX | `tensorx` |
| Doubleword | `doubleword` |
| Perplexity Agent | `perplexity-agent` |
| Standard Compute | `standardcompute` |
| Together AI | `togetherai` |
| Agnes AI | `agnes` |
| Snowflake Cortex | `snowflake-cortex` |
| Bailing | `bailing` |
| SambaNova | `sambanova` |
| Chutes | `chutes` |
| ainetcafe | `ainetcafe` |
| Infomaniak | `infomaniak` |
| JZSTOKEN | `jzstoken` |
| abliteration.ai | `abliteration-ai` |
| Nodecode | `nodecode` |
| BytePlus ModelArk | `byteplus` |
| HUMAIN | `humain` |
| Concentrate | `concentrate` |
| Verda | `verda` |
| ParalonCloud | `paraloncloud` |
| Keln | `keln` |
| Xiaomi Token Plan (Europe) | `xiaomi-token-plan-ams` |
| FrogBot | `frogbot` |
| InferAll | `inferall` |
| NeoSmith | `neosmith` |
| Neuralwatt | `neuralwatt` |
| Alibaba Token Plan (China) | `alibaba-token-plan-cn` |
| Berget.AI | `berget` |
| Alibaba | `alibaba` |
| GreenPT | `greenpt` |
| GitHub Copilot | `github-copilot` |
| Xiaomi Token Plan (Singapore) | `xiaomi-token-plan-sgp` |
| Xpersona | `xpersona` |
| Zeldoc | `zeldoc` |
| AIGROW | `aigrow` |
| NEAR AI Cloud | `nearai` |
| DotHoosh | `dothoosh` |
| meraGPT | `meragpt` |
| GraphN | `graphn` |
| Reflection | `reflection` |
| UplinkSwitch | `uplinkswitch` |
| AMD Token Factory (China) | `amd` |
| Upstage | `upstage` |
| OCI Generative AI | `oci` |
| DigitalOcean | `digitalocean` |
| Modular | `modular` |
| Vancine | `vancine` |
| MiniMax (minimax.cn) | `minimax-cn` |
| AMD Token Lab (Global) | `amd-tokenlab` |
| Prime Inference | `prime` |
| NanoGPT | `nano-gpt` |
| Outer Labs | `outerlabs` |
| Infersia | `infersia` |
| OpenAI | `openai` |
| Tencent Token Plan | `tencent-token-plan` |
| Lyceum | `lyceum` |
| IO.NET | `io-net` |
| AI Power Grid | `aipg` |
| OrcaRouter | `orcarouter` |
| Kimi For Coding (kimi.com) | `kimi-code-plan-cn` |
| Klavo AI | `klavo` |
| ModelScope | `modelscope` |
| Morph | `morph` |
| Alibaba Coding Plan (China) | `alibaba-coding-plan-cn` |
| ZenMux | `zenmux` |
| stepping stone AG | `stepping-stone` |
| HPC-AI | `hpc-ai` |
| LMStudio | `lmstudio` |
| routing.run | `routing-run` |
| nokeep | `nokeep` |
| CloudFerro Sherlock | `cloudferro-sherlock` |
| UncensuredAI | `uncensuredai` |
| Token Harbor | `tokenharbor` |
| SOKKAN Router | `sokkan` |
| Nebius Token Factory | `nebius` |
| Munito AI (EU) | `munito-eu` |
| QVAC | `qvac` |
| Zhipu AI | `zhipuai` |
| LucidQuery | `lucidquery` |
| Meganova | `meganova` |
| Mixlayer | `mixlayer` |
| Jalapeno Cloud | `jalapeno` |
| submodel | `submodel` |
| Phase Router | `phase` |
| Qiniu | `qiniu-ai` |
| Rayline | `rayline` |
| Powerspring | `powerspring` |
| Crusoe | `crusoe` |
| Kimchi Inference | `kimchi` |
| Zhipu AI Coding Plan | `zhipuai-coding-plan` |
| Lynkr | `lynkr` |
| Umans AI Coding Plan | `umans-ai-coding-plan` |
| Melious | `melious` |
| Inco | `inco` |
| klokintegration.se | `klokintegration` |
| Vertex (Anthropic) | `google-vertex-anthropic` |
| CoralBricks | `coralbricks` |
| AKI.IO | `aki-io` |
| JoinGonka | `joingonka` |
| Wafer | `wafer.ai` |
| Subconscious | `subconscious` |
| Volcengine Ark Coding Plan | `volcengine-coding-plan` |
| Scaleway | `scaleway` |
| Wallaby | `wallaby` |
| CedarLLM | `cedarllm` |
| Vivgrid | `vivgrid` |
| Azure | `azure` |
| Friendli | `friendli` |
| Volcengine Ark | `volcengine` |
| Moonshot AI (China) | `moonshotai-cn` |
| Cerebras | `cerebras` |
| Cortecs | `cortecs` |
| Kosmik Compute | `kosmik` |
| Tokenify | `tokenify` |
| Refuseless | `refuseless` |
| Augure | `augure` |
| Zenifra | `zenifra` |
| SayGM | `saygm` |
| Runcrate | `runcrate` |
| NaN | `nan` |
| Moark | `moark` |
| UnoRouter | `unorouter` |
| Inference | `inference` |
| Kitani | `kitani` |
| Arcee | `arcee` |
| Google | `google` |
| TeamoRouter | `teamorouter` |
| Adaption | `adaption` |
| Privatemode | `privatemode-ai` |
| Cloudflare Workers AI | `cloudflare-workers-ai` |
| Hetzner | `hetzner` |
| Mistral | `mistral` |
| Inceptron | `inceptron` |
| Abacus | `abacus` |
| Inferris | `inferris` |
| Modelis | `modelis` |
| Moonshot AI | `moonshotai` |
| Synthorai | `synthorai` |
| Pareto Inference | `pareto` |
| Bumo Router | `bumo` |
| superbot | `superbot-gg` |
| QiHang | `qihang-ai` |
| Z.AI | `zai` |
| SenseNova (China) | `sensenova` |
| CommandCode | `commandcode` |
| Alibaba Token Plan | `alibaba-token-plan` |
<!-- PROVIDERS:END -->

## License

MIT
