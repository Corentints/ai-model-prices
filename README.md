# ai-model-prices

[![npm](https://img.shields.io/npm/v/ai-model-prices)](https://www.npmjs.com/package/ai-model-prices)
[![npm downloads](https://img.shields.io/npm/dm/ai-model-prices)](https://www.npmjs.com/package/ai-model-prices)

Pricing data for AI models, typed and kept up to date daily from [models.dev](https://models.dev).

<!-- STATS:START -->
**317 providers · 9731 models · Updated 2026-12-16**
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
| Jiekou.AI | `jiekou` |
| Xiaomi Token Plan (Europe) | `xiaomi-token-plan-ams` |
| Inception | `inception` |
| Cortecs | `cortecs` |
| Cohere | `cohere` |
| Cloudflare Workers AI | `cloudflare-workers-ai` |
| Azure Cognitive Services | `azure-cognitive-services` |
| AnonRouter | `anonrouter` |
| ainetcafe | `ainetcafe` |
| Vispark | `vispark` |
| Powerspring | `powerspring` |
| AI-ROUTER | `ai-router` |
| Friendli | `friendli` |
| UnoRouter | `unorouter` |
| Alibaba Coding Plan | `alibaba-coding-plan` |
| Obscurify.ai | `obscurify` |
| Inferris | `inferris` |
| SaladCloud AI Gateway | `salad-cloud` |
| Zro | `zro` |
| Sakana AI | `sakana` |
| Anthropic | `anthropic` |
| RuAPI | `ruapi` |
| Chutes | `chutes` |
| GitHub Copilot | `github-copilot` |
| Upstage | `upstage` |
| Inference APIs | `inferenceapis` |
| CloudCode.ONE | `cloudcode` |
| submodel | `submodel` |
| Ofox | `ofox` |
| StepFun (Global) | `stepfun-ai` |
| DevPass (LLM Gateway) | `llmgateway` |
| xxapi | `xxapi` |
| Mistral | `mistral` |
| Kitani | `kitani` |
| NeoSmith | `neosmith` |
| Tencent Coding Plan (China) | `tencent-coding-plan` |
| Gisoo | `gisoo` |
| Crusoe | `crusoe` |
| SOKKAN Router | `sokkan` |
| Morph | `morph` |
| TokenLab | `tokenlab` |
| CheapestToken | `cheapest-token` |
| Agnes AI | `agnes` |
| Bothub | `bothub` |
| LLMTR | `llmtr` |
| Arcee | `arcee` |
| Nova | `nova` |
| Outer Labs | `outerlabs` |
| Isoquant | `isoquant` |
| Perplexity Agent | `perplexity-agent` |
| Privatemode | `privatemode-ai` |
| QVAC | `qvac` |
| BytePlus ModelArk | `byteplus` |
| Lyceum | `lyceum` |
| ParalonCloud | `paraloncloud` |
| AI/ML API | `aimlapi` |
| Verda | `verda` |
| Standard Compute | `standardcompute` |
| Subconscious | `subconscious` |
| CrossModel | `crossmodel` |
| Modelis | `modelis` |
| Vivgrid | `vivgrid` |
| AIHubMix | `aihubmix` |
| cheapllm.shop | `cheapllm` |
| Infomaniak | `infomaniak` |
| Hostinger Router | `hostinger-router` |
| Inceptron | `inceptron` |
| D.Run (China) | `drun` |
| OVHcloud AI Endpoints | `ovhcloud` |
| Reflection | `reflection` |
| Ambient | `ambient` |
| Qiniu | `qiniu-ai` |
| above.dev | `above` |
| EBCloud | `ebcloud` |
| SAGG | `sagg` |
| DInference | `dinference` |
| STACKIT | `stackit` |
| klokintegration.se | `klokintegration` |
| Xiaomi Token Plan (China) | `xiaomi-token-plan-cn` |
| Synthetic | `synthetic` |
| Gnani AI | `gnani` |
| Respan | `respan` |
| Lynkr | `lynkr` |
| SenseNova (China) | `sensenova` |
| APIKO | `apiko` |
| Refuseless | `refuseless` |
| Autarcho | `autarcho` |
| Atomic Chat | `atomic-chat` |
| SCX.ai | `scx-ai` |
| Kilo Gateway | `kilo` |
| Moonshot AI | `moonshotai` |
| FreeModel | `freemodel` |
| Wallaby | `wallaby` |
| SambaNova | `sambanova` |
| CoralBricks | `coralbricks` |
| Adzuki AI | `adzuki` |
| evroc | `evroc` |
| ProxyStacks Relay | `proxystacks` |
| Azure | `azure` |
| Meganova | `meganova` |
| PrimaLabs | `primalabs` |
| Kosmik Compute | `kosmik` |
| Boundless | `boundless` |
| ZeroGPU | `zerogpu` |
| MiniMax (minimax.io) | `minimax` |
| routing.run | `routing-run` |
| LLM Gateway | `llmgateway-providers` |
| Umans AI Coding Plan | `umans-ai-coding-plan` |
| TokenRouter | `tokenrouter` |
| Zhipu AI Coding Plan | `zhipuai-coding-plan` |
| Berget.AI | `berget` |
| RunInfra | `runinfra` |
| Baseten | `baseten` |
| Mixlayer | `mixlayer` |
| Augure | `augure` |
| ZenMux | `zenmux` |
| Opper | `opper` |
| Hetzner | `hetzner` |
| nokeep | `nokeep` |
| Claudinio | `claudinio` |
| AbliteratedLLM | `abliteratedllm` |
| Kimchi Inference | `kimchi` |
| Nvidia | `nvidia` |
| LucidQuery | `lucidquery` |
| Frequency | `frequency` |
| Xiaomi Token Plan (Singapore) | `xiaomi-token-plan-sgp` |
| LithosAI | `lithosai` |
| GMI Cloud | `gmicloud` |
| Munito AI | `munito` |
| watsonx.ai | `watsonx` |
| TokenWatt | `tokenwatt` |
| Concentrate | `concentrate` |
| Hopper | `hopper` |
| DaoXE | `daoxe` |
| Scaleway | `scaleway` |
| SiliconFlow (China) | `siliconflow-cn` |
| KUAE Cloud Coding Plan | `kuae-cloud-coding-plan` |
| AKI.IO | `aki-io` |
| IO.NET | `io-net` |
| Alibaba Token Plan | `alibaba-token-plan` |
| SAP AI Core | `sap-ai-core` |
| TensorX | `tensorx` |
| Sarvam AI | `sarvam` |
| Kimi For Coding (kimi.com) | `kimi-code-plan-cn` |
| Vertex (Anthropic) | `google-vertex-anthropic` |
| UncensuredAI | `uncensuredai` |
| Vercel AI Gateway | `vercel` |
| Modular | `modular` |
| Cloudflare AI Gateway | `cloudflare-ai-gateway` |
| Bailing | `bailing` |
| Together AI | `togetherai` |
| Merge Gateway | `merge-gateway` |
| SparrowCodes | `sparrowcodes` |
| abliteration.ai | `abliteration-ai` |
| Tinfoil | `tinfoil` |
| Neuralwatt | `neuralwatt` |
| stepping stone AG | `stepping-stone` |
| Vultr | `vultr` |
| MiniMax Token Plan (minimax.io) | `minimax-coding-plan` |
| DeepSeek | `deepseek` |
| Phase Router | `phase` |
| Wafer | `wafer.ai` |
| Nodecode | `nodecode` |
| CedarLLM | `cedarllm` |
| Google | `google` |
| IteraCompute | `iteracompute` |
| AI Power Grid | `aipg` |
| GraphN | `graphn` |
| engy | `engy` |
| Perplexity | `perplexity` |
| Charm Hyper | `hyper` |
| CoreWeave | `wandb` |
| SandBase | `sandbase` |
| InferAll | `inferall` |
| Inference Cooperative | `inference-coop` |
| Kimi For Coding (kimi.ai) | `kimi-code-plan-global` |
| Phala | `phala` |
| FrogBot | `frogbot` |
| TokenGo | `tokengo` |
| Infer by Flow7 | `infer` |
| Zenifra | `zenifra` |
| Groq | `groq` |
| JoinGonka | `joingonka` |
| Moneo | `moneo` |
| Xiaomi | `xiaomi` |
| MiniMax (minimax.cn) | `minimax-cn` |
| Regolo AI | `regolo-ai` |
| InferX | `inferx` |
| SubQ | `subq` |
| Huawei Cloud MAAS | `huawei-maas` |
| OrcaRouter | `orcarouter` |
| meraGPT | `meragpt` |
| Pareto by Unbiased | `unbiased` |
| Tencent Token Plan | `tencent-token-plan` |
| Mallard AI | `mallard` |
| Pendra | `pendra` |
| StepFun (China) | `stepfun` |
| SiliconFlow | `siliconflow` |
| Jalapeno Cloud | `jalapeno` |
| Logits | `logits` |
| Unrestricted | `unrestricted` |
| superbot | `superbot-gg` |
| Moonshot AI (China) | `moonshotai-cn` |
| NanoGPT | `nano-gpt` |
| Infersia | `infersia` |
| Snowflake Cortex | `snowflake-cortex` |
| Aixy | `aixy` |
| OpenCode Go | `opencode-go` |
| Klavo AI | `klavo` |
| Vancine | `vancine` |
| OpenRouter | `openrouter` |
| Amazon Bedrock | `amazon-bedrock` |
| OpenAI | `openai` |
| 302.AI | `302ai` |
| Auriko | `auriko` |
| Xpersona | `xpersona` |
| Kunavo | `kunavo` |
| Helicone | `helicone` |
| FastRouter | `fastrouter` |
| Eden AI | `edenai` |
| HPC-AI | `hpc-ai` |
| Tencent TokenHub | `tencent-tokenhub` |
| Keln | `keln` |
| Abacus | `abacus` |
| Oathbreaker AI | `oathbreaker` |
| Entrim | `entrim` |
| ai& | `aiand` |
| Meta | `meta` |
| Inference | `inference` |
| JZSTOKEN | `jzstoken` |
| Wally | `wally` |
| EmpirioLabs AI | `empiriolabs` |
| Bumo Router | `bumo` |
| Volcengine Ark | `volcengine` |
| Token Harbor | `tokenharbor` |
| Neon | `neon` |
| Novita AI | `novita-ai` |
| Teapot Router | `teapot-router` |
| CloudFerro Sherlock | `cloudferro-sherlock` |
| Z.AI Coding Plan | `zai-coding-plan` |
| ClinePass | `cline-pass` |
| Synthorai | `synthorai` |
| Thinking Machines | `thinkingmachines` |
| OpenReason | `openreason` |
| UplinkSwitch | `uplinkswitch` |
| Fortytwo | `fortytwo` |
| SCNet Token Plan | `scnet-token-plan` |
| ModelScope | `modelscope` |
| Runcrate | `runcrate` |
| Tokenify | `tokenify` |
| Alibaba Coding Plan (China) | `alibaba-coding-plan-cn` |
| CommandCode | `commandcode` |
| Databricks | `databricks` |
| Prime Inference | `prime` |
| Nebius Token Factory | `nebius` |
| LowRouter | `lowrouter` |
| Zhipu AI | `zhipuai` |
| Moark | `moark` |
| NaN | `nan` |
| Confidential AI | `confidential-ai` |
| Requesty | `requesty` |
| Watt Cloud | `watt` |
| Poe | `poe` |
| HUMAIN | `humain` |
| Modal | `modal` |
| GreenPT | `greenpt` |
| AMD Token Lab (Global) | `amd-tokenlab` |
| DotHoosh | `dothoosh` |
| Vertex | `google-vertex` |
| Tenstorrent | `tenstorrent` |
| Ezkielyna | `ezkielyna` |
| AMD Token Factory (China) | `amd` |
| Architect Inference | `liquid` |
| AIGROW | `aigrow` |
| OCI Generative AI | `oci` |
| DigitalOcean | `digitalocean` |
| Alibaba (China) | `alibaba-cn` |
| Pioneer | `pioneer` |
| SayGM | `saygm` |
| QiHang | `qihang-ai` |
| NEAR AI Cloud | `nearai` |
| MiniMax Token Plan (minimax.cn) | `minimax-cn-coding-plan` |
| Pareto Inference | `pareto` |
| TeamoRouter | `teamorouter` |
| Alibaba | `alibaba` |
| Hugging Face | `huggingface` |
| Kenari | `kenari` |
| Fireworks AI | `fireworks-ai` |
| Alibaba Token Plan (China) | `alibaba-token-plan-cn` |
| Z.AI | `zai` |
| LMStudio | `lmstudio` |
| Inco | `inco` |
| Echo | `echo` |
| TheRouter | `therouter` |
| SpaceXSI | `xai` |
| Zeldoc | `zeldoc` |
| Volcengine Ark Coding Plan | `volcengine-coding-plan` |
| LongCat | `longcat` |
| Umans AI | `umans-ai` |
| Ollama Cloud | `ollama-cloud` |
| Bee by HEOSSI | `bee` |
| Melious | `melious` |
| Hubris | `hubris` |
| Rayline | `rayline` |
| Adaption | `adaption` |
| Poolside | `poolside` |
| Deep Infra | `deepinfra` |
| OpenCode | `opencode` |
| Munito AI (EU) | `munito-eu` |
| GitLab Duo | `gitlab` |
| Venice AI | `venice` |
| Impossibl | `impossibl` |
| KoRouter | `korouter` |
| Doubleword | `doubleword` |
| 50X | `fiftyx` |
| Cerebras | `cerebras` |
| cheapaimodel | `cheapaimodel` |
<!-- PROVIDERS:END -->

## License

MIT
