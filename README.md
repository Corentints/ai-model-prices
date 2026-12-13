# ai-model-prices

[![npm](https://img.shields.io/npm/v/ai-model-prices)](https://www.npmjs.com/package/ai-model-prices)
[![npm downloads](https://img.shields.io/npm/dm/ai-model-prices)](https://www.npmjs.com/package/ai-model-prices)

Pricing data for AI models, typed and kept up to date daily from [models.dev](https://models.dev).

<!-- STATS:START -->
**317 providers · 9661 models · Updated 2026-12-13**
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
| Gnani AI | `gnani` |
| Token Harbor | `tokenharbor` |
| Xiaomi Token Plan (Europe) | `xiaomi-token-plan-ams` |
| ainetcafe | `ainetcafe` |
| Alibaba Coding Plan | `alibaba-coding-plan` |
| Moonshot AI | `moonshotai` |
| MiniMax Token Plan (minimax.io) | `minimax-coding-plan` |
| AnonRouter | `anonrouter` |
| Tencent TokenHub | `tencent-tokenhub` |
| Claudinio | `claudinio` |
| DeepSeek | `deepseek` |
| Cerebras | `cerebras` |
| Perplexity Agent | `perplexity-agent` |
| Outer Labs | `outerlabs` |
| Rayline | `rayline` |
| OrcaRouter | `orcarouter` |
| Adaption | `adaption` |
| cheapaimodel | `cheapaimodel` |
| Together AI | `togetherai` |
| Wally | `wally` |
| InferX | `inferx` |
| KUAE Cloud Coding Plan | `kuae-cloud-coding-plan` |
| Hostinger Router | `hostinger-router` |
| Pareto by Unbiased | `unbiased` |
| LMStudio | `lmstudio` |
| Teapot Router | `teapot-router` |
| SAP AI Core | `sap-ai-core` |
| klokintegration.se | `klokintegration` |
| Helicone | `helicone` |
| ProxyStacks Relay | `proxystacks` |
| Inco | `inco` |
| Nvidia | `nvidia` |
| AI Power Grid | `aipg` |
| CloudFerro Sherlock | `cloudferro-sherlock` |
| HUMAIN | `humain` |
| Refuseless | `refuseless` |
| Obscurify.ai | `obscurify` |
| Reflection | `reflection` |
| xxapi | `xxapi` |
| Kimi For Coding (kimi.ai) | `kimi-code-plan-global` |
| EBCloud | `ebcloud` |
| Vancine | `vancine` |
| D.Run (China) | `drun` |
| Z.AI Coding Plan | `zai-coding-plan` |
| SenseNova (China) | `sensenova` |
| Subconscious | `subconscious` |
| Munito AI (EU) | `munito-eu` |
| watsonx.ai | `watsonx` |
| Verda | `verda` |
| Jiekou.AI | `jiekou` |
| Atomic Chat | `atomic-chat` |
| Volcengine Ark Coding Plan | `volcengine-coding-plan` |
| Zenifra | `zenifra` |
| Bothub | `bothub` |
| Tencent Coding Plan (China) | `tencent-coding-plan` |
| Fireworks AI | `fireworks-ai` |
| Tencent Token Plan | `tencent-token-plan` |
| OpenReason | `openreason` |
| Cloudflare Workers AI | `cloudflare-workers-ai` |
| Inference Cooperative | `inference-coop` |
| Lyceum | `lyceum` |
| evroc | `evroc` |
| engy | `engy` |
| Perplexity | `perplexity` |
| Poe | `poe` |
| Modal | `modal` |
| Aixy | `aixy` |
| Nebius Token Factory | `nebius` |
| Kilo Gateway | `kilo` |
| SCNet Token Plan | `scnet-token-plan` |
| Auriko | `auriko` |
| Synthetic | `synthetic` |
| UplinkSwitch | `uplinkswitch` |
| Huawei Cloud MAAS | `huawei-maas` |
| SCX.ai | `scx-ai` |
| Amazon Bedrock | `amazon-bedrock` |
| MiniMax Token Plan (minimax.cn) | `minimax-cn-coding-plan` |
| Phala | `phala` |
| SaladCloud AI Gateway | `salad-cloud` |
| GMI Cloud | `gmicloud` |
| Google | `google` |
| Melious | `melious` |
| AMD Token Factory (China) | `amd` |
| KoRouter | `korouter` |
| Doubleword | `doubleword` |
| JoinGonka | `joingonka` |
| PrimaLabs | `primalabs` |
| Infer by Flow7 | `infer` |
| Anthropic | `anthropic` |
| Pioneer | `pioneer` |
| DigitalOcean | `digitalocean` |
| Ofox | `ofox` |
| Bumo Router | `bumo` |
| LongCat | `longcat` |
| stepping stone AG | `stepping-stone` |
| cheapllm.shop | `cheapllm` |
| GreenPT | `greenpt` |
| Zhipu AI | `zhipuai` |
| Modular | `modular` |
| Pendra | `pendra` |
| LLMTR | `llmtr` |
| 302.AI | `302ai` |
| Eden AI | `edenai` |
| LucidQuery | `lucidquery` |
| Neuralwatt | `neuralwatt` |
| DInference | `dinference` |
| Groq | `groq` |
| Vivgrid | `vivgrid` |
| Modelis | `modelis` |
| Powerspring | `powerspring` |
| Adzuki AI | `adzuki` |
| CrossModel | `crossmodel` |
| Alibaba Token Plan (China) | `alibaba-token-plan-cn` |
| AIHubMix | `aihubmix` |
| Xiaomi | `xiaomi` |
| NanoGPT | `nano-gpt` |
| meraGPT | `meragpt` |
| SiliconFlow | `siliconflow` |
| Hugging Face | `huggingface` |
| Moark | `moark` |
| Venice AI | `venice` |
| CheapestToken | `cheapest-token` |
| DaoXE | `daoxe` |
| Inceptron | `inceptron` |
| AKI.IO | `aki-io` |
| Gisoo | `gisoo` |
| OpenCode | `opencode` |
| HPC-AI | `hpc-ai` |
| SandBase | `sandbase` |
| Lynkr | `lynkr` |
| TokenLab | `tokenlab` |
| ZeroGPU | `zerogpu` |
| Kimi For Coding (kimi.com) | `kimi-code-plan-cn` |
| Nodecode | `nodecode` |
| ParalonCloud | `paraloncloud` |
| Opper | `opper` |
| Azure | `azure` |
| Inference APIs | `inferenceapis` |
| OpenCode Go | `opencode-go` |
| APIKO | `apiko` |
| Inception | `inception` |
| OpenAI | `openai` |
| MiniMax (minimax.io) | `minimax` |
| DevPass (LLM Gateway) | `llmgateway` |
| Unrestricted | `unrestricted` |
| Hopper | `hopper` |
| SambaNova | `sambanova` |
| Kitani | `kitani` |
| Vultr | `vultr` |
| SAGG | `sagg` |
| Watt Cloud | `watt` |
| Xiaomi Token Plan (China) | `xiaomi-token-plan-cn` |
| Inferris | `inferris` |
| Architect Inference | `liquid` |
| Mallard AI | `mallard` |
| AI/ML API | `aimlapi` |
| Vispark | `vispark` |
| CoreWeave | `wandb` |
| Arcee | `arcee` |
| Alibaba Token Plan | `alibaba-token-plan` |
| LithosAI | `lithosai` |
| Phase Router | `phase` |
| IO.NET | `io-net` |
| FreeModel | `freemodel` |
| Tenstorrent | `tenstorrent` |
| RuAPI | `ruapi` |
| Kosmik Compute | `kosmik` |
| Kenari | `kenari` |
| Bee by HEOSSI | `bee` |
| Jalapeno Cloud | `jalapeno` |
| Prime Inference | `prime` |
| TokenWatt | `tokenwatt` |
| AbliteratedLLM | `abliteratedllm` |
| Vertex | `google-vertex` |
| Vercel AI Gateway | `vercel` |
| ModelScope | `modelscope` |
| Databricks | `databricks` |
| Inference | `inference` |
| TensorX | `tensorx` |
| Mixlayer | `mixlayer` |
| CommandCode | `commandcode` |
| LowRouter | `lowrouter` |
| Standard Compute | `standardcompute` |
| OpenRouter | `openrouter` |
| Volcengine Ark | `volcengine` |
| SubQ | `subq` |
| Logits | `logits` |
| Wallaby | `wallaby` |
| BytePlus ModelArk | `byteplus` |
| QVAC | `qvac` |
| TokenRouter | `tokenrouter` |
| Nova | `nova` |
| Entrim | `entrim` |
| Abacus | `abacus` |
| CloudCode.ONE | `cloudcode` |
| Infomaniak | `infomaniak` |
| Moneo | `moneo` |
| MiniMax (minimax.cn) | `minimax-cn` |
| Hubris | `hubris` |
| submodel | `submodel` |
| UncensuredAI | `uncensuredai` |
| QiHang | `qihang-ai` |
| Moonshot AI (China) | `moonshotai-cn` |
| Chutes | `chutes` |
| above.dev | `above` |
| Berget.AI | `berget` |
| Regolo AI | `regolo-ai` |
| Synthorai | `synthorai` |
| Xpersona | `xpersona` |
| OVHcloud AI Endpoints | `ovhcloud` |
| Novita AI | `novita-ai` |
| Alibaba Coding Plan (China) | `alibaba-coding-plan-cn` |
| ClinePass | `cline-pass` |
| STACKIT | `stackit` |
| Umans AI | `umans-ai` |
| Wafer | `wafer.ai` |
| Isoquant | `isoquant` |
| Snowflake Cortex | `snowflake-cortex` |
| Baseten | `baseten` |
| OCI Generative AI | `oci` |
| InferAll | `inferall` |
| Tinfoil | `tinfoil` |
| ai& | `aiand` |
| AI-ROUTER | `ai-router` |
| SOKKAN Router | `sokkan` |
| TeamoRouter | `teamorouter` |
| superbot | `superbot-gg` |
| Vertex (Anthropic) | `google-vertex-anthropic` |
| AMD Token Lab (Global) | `amd-tokenlab` |
| Alibaba | `alibaba` |
| Crusoe | `crusoe` |
| LLM Gateway | `llmgateway-providers` |
| Zro | `zro` |
| Boundless | `boundless` |
| SpaceXSI | `xai` |
| GitHub Copilot | `github-copilot` |
| Requesty | `requesty` |
| Oathbreaker AI | `oathbreaker` |
| RunInfra | `runinfra` |
| SparrowCodes | `sparrowcodes` |
| TokenGo | `tokengo` |
| Ambient | `ambient` |
| CoralBricks | `coralbricks` |
| FastRouter | `fastrouter` |
| abliteration.ai | `abliteration-ai` |
| Charm Hyper | `hyper` |
| Xiaomi Token Plan (Singapore) | `xiaomi-token-plan-sgp` |
| Deep Infra | `deepinfra` |
| Runcrate | `runcrate` |
| Klavo AI | `klavo` |
| Bailing | `bailing` |
| DotHoosh | `dothoosh` |
| Scaleway | `scaleway` |
| NeoSmith | `neosmith` |
| Neon | `neon` |
| Munito AI | `munito` |
| AIGROW | `aigrow` |
| Sakana AI | `sakana` |
| JZSTOKEN | `jzstoken` |
| Keln | `keln` |
| Z.AI | `zai` |
| Kunavo | `kunavo` |
| IteraCompute | `iteracompute` |
| Agnes AI | `agnes` |
| Zhipu AI Coding Plan | `zhipuai-coding-plan` |
| Cohere | `cohere` |
| Sarvam AI | `sarvam` |
| Concentrate | `concentrate` |
| Umans AI Coding Plan | `umans-ai-coding-plan` |
| SiliconFlow (China) | `siliconflow-cn` |
| ZenMux | `zenmux` |
| Meganova | `meganova` |
| Qiniu | `qiniu-ai` |
| TheRouter | `therouter` |
| Ollama Cloud | `ollama-cloud` |
| UnoRouter | `unorouter` |
| Fortytwo | `fortytwo` |
| Ezkielyna | `ezkielyna` |
| StepFun (China) | `stepfun` |
| Respan | `respan` |
| Mistral | `mistral` |
| Impossibl | `impossibl` |
| Merge Gateway | `merge-gateway` |
| Zeldoc | `zeldoc` |
| Tokenify | `tokenify` |
| CedarLLM | `cedarllm` |
| Thinking Machines | `thinkingmachines` |
| Cloudflare AI Gateway | `cloudflare-ai-gateway` |
| Upstage | `upstage` |
| Augure | `augure` |
| GraphN | `graphn` |
| GitLab Duo | `gitlab` |
| Frequency | `frequency` |
| EmpirioLabs AI | `empiriolabs` |
| Alibaba (China) | `alibaba-cn` |
| Cortecs | `cortecs` |
| routing.run | `routing-run` |
| NEAR AI Cloud | `nearai` |
| nokeep | `nokeep` |
| FrogBot | `frogbot` |
| SayGM | `saygm` |
| Privatemode | `privatemode-ai` |
| Kimchi Inference | `kimchi` |
| Azure Cognitive Services | `azure-cognitive-services` |
| StepFun (Global) | `stepfun-ai` |
| Hetzner | `hetzner` |
| Pareto Inference | `pareto` |
| Infersia | `infersia` |
| Morph | `morph` |
| 50X | `fiftyx` |
| NaN | `nan` |
| Poolside | `poolside` |
| Meta | `meta` |
| Echo | `echo` |
| Friendli | `friendli` |
| Confidential AI | `confidential-ai` |
| Autarcho | `autarcho` |
<!-- PROVIDERS:END -->

## License

MIT
