# ai-model-prices

[![npm](https://img.shields.io/npm/v/ai-model-prices)](https://www.npmjs.com/package/ai-model-prices)
[![npm downloads](https://img.shields.io/npm/dm/ai-model-prices)](https://www.npmjs.com/package/ai-model-prices)

Pricing data for AI models, typed and kept up to date daily from [models.dev](https://models.dev).

<!-- STATS:START -->
**317 providers · 9665 models · Updated 2026-12-14**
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
| Bumo Router | `bumo` |
| Privatemode | `privatemode-ai` |
| Vultr | `vultr` |
| STACKIT | `stackit` |
| Tencent TokenHub | `tencent-tokenhub` |
| cheapllm.shop | `cheapllm` |
| DeepSeek | `deepseek` |
| Alibaba Coding Plan (China) | `alibaba-coding-plan-cn` |
| OrcaRouter | `orcarouter` |
| Sakana AI | `sakana` |
| SiliconFlow | `siliconflow` |
| Amazon Bedrock | `amazon-bedrock` |
| Zenifra | `zenifra` |
| Z.AI Coding Plan | `zai-coding-plan` |
| OpenCode Go | `opencode-go` |
| SaladCloud AI Gateway | `salad-cloud` |
| Moark | `moark` |
| Poolside | `poolside` |
| Zeldoc | `zeldoc` |
| Google | `google` |
| ModelScope | `modelscope` |
| Kilo Gateway | `kilo` |
| 50X | `fiftyx` |
| Auriko | `auriko` |
| AIGROW | `aigrow` |
| Adzuki AI | `adzuki` |
| Hetzner | `hetzner` |
| Logits | `logits` |
| TokenWatt | `tokenwatt` |
| Wally | `wally` |
| TokenLab | `tokenlab` |
| Opper | `opper` |
| DInference | `dinference` |
| Volcengine Ark Coding Plan | `volcengine-coding-plan` |
| JoinGonka | `joingonka` |
| Zro | `zro` |
| IO.NET | `io-net` |
| Arcee | `arcee` |
| D.Run (China) | `drun` |
| Inceptron | `inceptron` |
| LMStudio | `lmstudio` |
| MiniMax (minimax.io) | `minimax` |
| Concentrate | `concentrate` |
| SenseNova (China) | `sensenova` |
| Infer by Flow7 | `infer` |
| ZenMux | `zenmux` |
| ZeroGPU | `zerogpu` |
| Xiaomi Token Plan (Singapore) | `xiaomi-token-plan-sgp` |
| ClinePass | `cline-pass` |
| Powerspring | `powerspring` |
| Verda | `verda` |
| Bailing | `bailing` |
| FastRouter | `fastrouter` |
| OpenRouter | `openrouter` |
| Friendli | `friendli` |
| Meganova | `meganova` |
| Echo | `echo` |
| NaN | `nan` |
| Kenari | `kenari` |
| CheapestToken | `cheapest-token` |
| AI/ML API | `aimlapi` |
| Vancine | `vancine` |
| watsonx.ai | `watsonx` |
| LongCat | `longcat` |
| SAGG | `sagg` |
| FreeModel | `freemodel` |
| Vertex (Anthropic) | `google-vertex-anthropic` |
| Pareto by Unbiased | `unbiased` |
| Deep Infra | `deepinfra` |
| Reflection | `reflection` |
| Ambient | `ambient` |
| Azure Cognitive Services | `azure-cognitive-services` |
| Teapot Router | `teapot-router` |
| Prime Inference | `prime` |
| Moonshot AI (China) | `moonshotai-cn` |
| Mallard AI | `mallard` |
| SCNet Token Plan | `scnet-token-plan` |
| Anthropic | `anthropic` |
| Infersia | `infersia` |
| Alibaba Coding Plan | `alibaba-coding-plan` |
| Inference Cooperative | `inference-coop` |
| CedarLLM | `cedarllm` |
| superbot | `superbot-gg` |
| Huawei Cloud MAAS | `huawei-maas` |
| FrogBot | `frogbot` |
| CommandCode | `commandcode` |
| Jalapeno Cloud | `jalapeno` |
| Volcengine Ark | `volcengine` |
| Inferris | `inferris` |
| SparrowCodes | `sparrowcodes` |
| routing.run | `routing-run` |
| Ofox | `ofox` |
| stepping stone AG | `stepping-stone` |
| LLMTR | `llmtr` |
| engy | `engy` |
| SAP AI Core | `sap-ai-core` |
| Tenstorrent | `tenstorrent` |
| JZSTOKEN | `jzstoken` |
| Alibaba Token Plan | `alibaba-token-plan` |
| Aixy | `aixy` |
| AKI.IO | `aki-io` |
| Pareto Inference | `pareto` |
| Wafer | `wafer.ai` |
| UplinkSwitch | `uplinkswitch` |
| Vivgrid | `vivgrid` |
| SubQ | `subq` |
| Obscurify.ai | `obscurify` |
| Alibaba (China) | `alibaba-cn` |
| Qiniu | `qiniu-ai` |
| Perplexity Agent | `perplexity-agent` |
| InferX | `inferx` |
| TeamoRouter | `teamorouter` |
| Impossibl | `impossibl` |
| klokintegration.se | `klokintegration` |
| Munito AI (EU) | `munito-eu` |
| Hugging Face | `huggingface` |
| Unrestricted | `unrestricted` |
| Ezkielyna | `ezkielyna` |
| Modelis | `modelis` |
| ProxyStacks Relay | `proxystacks` |
| AI Power Grid | `aipg` |
| Databricks | `databricks` |
| Xiaomi | `xiaomi` |
| Bee by HEOSSI | `bee` |
| Together AI | `togetherai` |
| OpenCode | `opencode` |
| Inception | `inception` |
| NanoGPT | `nano-gpt` |
| KUAE Cloud Coding Plan | `kuae-cloud-coding-plan` |
| Alibaba | `alibaba` |
| SCX.ai | `scx-ai` |
| LLM Gateway | `llmgateway-providers` |
| Kosmik Compute | `kosmik` |
| CloudFerro Sherlock | `cloudferro-sherlock` |
| DevPass (LLM Gateway) | `llmgateway` |
| Modal | `modal` |
| Azure | `azure` |
| Klavo AI | `klavo` |
| Moneo | `moneo` |
| SiliconFlow (China) | `siliconflow-cn` |
| Poe | `poe` |
| OpenReason | `openreason` |
| Tinfoil | `tinfoil` |
| Inference | `inference` |
| Tokenify | `tokenify` |
| InferAll | `inferall` |
| Novita AI | `novita-ai` |
| meraGPT | `meragpt` |
| TokenGo | `tokengo` |
| DaoXE | `daoxe` |
| Upstage | `upstage` |
| OCI Generative AI | `oci` |
| Berget.AI | `berget` |
| MiniMax (minimax.cn) | `minimax-cn` |
| submodel | `submodel` |
| CloudCode.ONE | `cloudcode` |
| Kimchi Inference | `kimchi` |
| Requesty | `requesty` |
| Synthorai | `synthorai` |
| Jiekou.AI | `jiekou` |
| KoRouter | `korouter` |
| Rayline | `rayline` |
| Gisoo | `gisoo` |
| Phala | `phala` |
| Scaleway | `scaleway` |
| nokeep | `nokeep` |
| OpenAI | `openai` |
| AMD Token Factory (China) | `amd` |
| Alibaba Token Plan (China) | `alibaba-token-plan-cn` |
| SambaNova | `sambanova` |
| Ollama Cloud | `ollama-cloud` |
| GitHub Copilot | `github-copilot` |
| Hubris | `hubris` |
| Lyceum | `lyceum` |
| Confidential AI | `confidential-ai` |
| Claudinio | `claudinio` |
| Sarvam AI | `sarvam` |
| GMI Cloud | `gmicloud` |
| Standard Compute | `standardcompute` |
| SayGM | `saygm` |
| CoreWeave | `wandb` |
| GraphN | `graphn` |
| SandBase | `sandbase` |
| Mistral | `mistral` |
| Fortytwo | `fortytwo` |
| Pioneer | `pioneer` |
| SpaceXSI | `xai` |
| Snowflake Cortex | `snowflake-cortex` |
| Gnani AI | `gnani` |
| GitLab Duo | `gitlab` |
| UnoRouter | `unorouter` |
| Pendra | `pendra` |
| EBCloud | `ebcloud` |
| DigitalOcean | `digitalocean` |
| Melious | `melious` |
| Watt Cloud | `watt` |
| Nvidia | `nvidia` |
| MiniMax Token Plan (minimax.cn) | `minimax-cn-coding-plan` |
| Crusoe | `crusoe` |
| Oathbreaker AI | `oathbreaker` |
| Inference APIs | `inferenceapis` |
| Autarcho | `autarcho` |
| Umans AI Coding Plan | `umans-ai-coding-plan` |
| Kitani | `kitani` |
| Meta | `meta` |
| GreenPT | `greenpt` |
| Agnes AI | `agnes` |
| Frequency | `frequency` |
| Nodecode | `nodecode` |
| Infomaniak | `infomaniak` |
| Atomic Chat | `atomic-chat` |
| Zhipu AI Coding Plan | `zhipuai-coding-plan` |
| Wallaby | `wallaby` |
| xxapi | `xxapi` |
| Venice AI | `venice` |
| Kimi For Coding (kimi.ai) | `kimi-code-plan-global` |
| APIKO | `apiko` |
| Abacus | `abacus` |
| AI-ROUTER | `ai-router` |
| Cortecs | `cortecs` |
| Helicone | `helicone` |
| RunInfra | `runinfra` |
| AIHubMix | `aihubmix` |
| Bothub | `bothub` |
| PrimaLabs | `primalabs` |
| Regolo AI | `regolo-ai` |
| Tencent Coding Plan (China) | `tencent-coding-plan` |
| Doubleword | `doubleword` |
| StepFun (Global) | `stepfun-ai` |
| RuAPI | `ruapi` |
| AMD Token Lab (Global) | `amd-tokenlab` |
| Cerebras | `cerebras` |
| Neon | `neon` |
| Vertex | `google-vertex` |
| Architect Inference | `liquid` |
| Charm Hyper | `hyper` |
| DotHoosh | `dothoosh` |
| Eden AI | `edenai` |
| Zhipu AI | `zhipuai` |
| Cloudflare Workers AI | `cloudflare-workers-ai` |
| LithosAI | `lithosai` |
| Runcrate | `runcrate` |
| CrossModel | `crossmodel` |
| CoralBricks | `coralbricks` |
| NEAR AI Cloud | `nearai` |
| Lynkr | `lynkr` |
| Xpersona | `xpersona` |
| Tencent Token Plan | `tencent-token-plan` |
| Z.AI | `zai` |
| Baseten | `baseten` |
| Phase Router | `phase` |
| NeoSmith | `neosmith` |
| Cloudflare AI Gateway | `cloudflare-ai-gateway` |
| Token Harbor | `tokenharbor` |
| HPC-AI | `hpc-ai` |
| Keln | `keln` |
| Augure | `augure` |
| Vercel AI Gateway | `vercel` |
| Hostinger Router | `hostinger-router` |
| QiHang | `qihang-ai` |
| Hopper | `hopper` |
| Umans AI | `umans-ai` |
| Respan | `respan` |
| Modular | `modular` |
| Chutes | `chutes` |
| 302.AI | `302ai` |
| Boundless | `boundless` |
| SOKKAN Router | `sokkan` |
| Inco | `inco` |
| Subconscious | `subconscious` |
| Merge Gateway | `merge-gateway` |
| Thinking Machines | `thinkingmachines` |
| ai& | `aiand` |
| Neuralwatt | `neuralwatt` |
| Fireworks AI | `fireworks-ai` |
| above.dev | `above` |
| Refuseless | `refuseless` |
| Kunavo | `kunavo` |
| LucidQuery | `lucidquery` |
| Isoquant | `isoquant` |
| Kimi For Coding (kimi.com) | `kimi-code-plan-cn` |
| Entrim | `entrim` |
| StepFun (China) | `stepfun` |
| Morph | `morph` |
| Munito AI | `munito` |
| Nebius Token Factory | `nebius` |
| abliteration.ai | `abliteration-ai` |
| QVAC | `qvac` |
| Synthetic | `synthetic` |
| TokenRouter | `tokenrouter` |
| LowRouter | `lowrouter` |
| Groq | `groq` |
| Nova | `nova` |
| Vispark | `vispark` |
| MiniMax Token Plan (minimax.io) | `minimax-coding-plan` |
| TensorX | `tensorx` |
| AnonRouter | `anonrouter` |
| ainetcafe | `ainetcafe` |
| TheRouter | `therouter` |
| evroc | `evroc` |
| OVHcloud AI Endpoints | `ovhcloud` |
| HUMAIN | `humain` |
| IteraCompute | `iteracompute` |
| cheapaimodel | `cheapaimodel` |
| Adaption | `adaption` |
| Perplexity | `perplexity` |
| UncensuredAI | `uncensuredai` |
| ParalonCloud | `paraloncloud` |
| EmpirioLabs AI | `empiriolabs` |
| Mixlayer | `mixlayer` |
| Cohere | `cohere` |
| Moonshot AI | `moonshotai` |
| AbliteratedLLM | `abliteratedllm` |
| Outer Labs | `outerlabs` |
| Xiaomi Token Plan (China) | `xiaomi-token-plan-cn` |
| Xiaomi Token Plan (Europe) | `xiaomi-token-plan-ams` |
| BytePlus ModelArk | `byteplus` |
<!-- PROVIDERS:END -->

## License

MIT
