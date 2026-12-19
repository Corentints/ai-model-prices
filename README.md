# ai-model-prices

[![npm](https://img.shields.io/npm/v/ai-model-prices)](https://www.npmjs.com/package/ai-model-prices)
[![npm downloads](https://img.shields.io/npm/dm/ai-model-prices)](https://www.npmjs.com/package/ai-model-prices)

Pricing data for AI models, typed and kept up to date daily from [models.dev](https://models.dev).

<!-- STATS:START -->
**317 providers · 9860 models · Updated 2026-12-19**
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
| Infomaniak | `infomaniak` |
| Z.AI | `zai` |
| Pioneer | `pioneer` |
| Concentrate | `concentrate` |
| Lynkr | `lynkr` |
| Xiaomi Token Plan (Singapore) | `xiaomi-token-plan-sgp` |
| Poe | `poe` |
| KoRouter | `korouter` |
| RunInfra | `runinfra` |
| OpenRouter | `openrouter` |
| GreenPT | `greenpt` |
| CommandCode | `commandcode` |
| Hostinger Router | `hostinger-router` |
| Tencent TokenHub | `tencent-tokenhub` |
| RuAPI | `ruapi` |
| Sakana AI | `sakana` |
| Alibaba Token Plan (China) | `alibaba-token-plan-cn` |
| Zro | `zro` |
| Cortecs | `cortecs` |
| Neon | `neon` |
| TokenRouter | `tokenrouter` |
| SpaceXSI | `xai` |
| ai& | `aiand` |
| Google | `google` |
| Wallaby | `wallaby` |
| MiniMax (minimax.io) | `minimax` |
| Kitani | `kitani` |
| Ofox | `ofox` |
| Nvidia | `nvidia` |
| STACKIT | `stackit` |
| Modal | `modal` |
| Chutes | `chutes` |
| Cloudflare Workers AI | `cloudflare-workers-ai` |
| ClinePass | `cline-pass` |
| Inco | `inco` |
| Cloudflare AI Gateway | `cloudflare-ai-gateway` |
| Hopper | `hopper` |
| Xiaomi Token Plan (China) | `xiaomi-token-plan-cn` |
| Nova | `nova` |
| SayGM | `saygm` |
| EBCloud | `ebcloud` |
| Snowflake Cortex | `snowflake-cortex` |
| OpenAI | `openai` |
| Moark | `moark` |
| AIGROW | `aigrow` |
| Z.AI Coding Plan | `zai-coding-plan` |
| Azure | `azure` |
| Umans AI Coding Plan | `umans-ai-coding-plan` |
| SaladCloud AI Gateway | `salad-cloud` |
| Bumo Router | `bumo` |
| D.Run (China) | `drun` |
| Frequency | `frequency` |
| 302.AI | `302ai` |
| Atomic Chat | `atomic-chat` |
| Tencent Token Plan | `tencent-token-plan` |
| Autarcho | `autarcho` |
| NaN | `nan` |
| Sarvam AI | `sarvam` |
| Tencent Coding Plan (China) | `tencent-coding-plan` |
| Tokenify | `tokenify` |
| above.dev | `above` |
| AI/ML API | `aimlapi` |
| Unrestricted | `unrestricted` |
| Obscurify.ai | `obscurify` |
| EmpirioLabs AI | `empiriolabs` |
| PrimaLabs | `primalabs` |
| Tinfoil | `tinfoil` |
| Volcengine Ark Coding Plan | `volcengine-coding-plan` |
| LongCat | `longcat` |
| FrogBot | `frogbot` |
| LLM Gateway | `llmgateway-providers` |
| Zeldoc | `zeldoc` |
| Entrim | `entrim` |
| CoreWeave | `wandb` |
| SandBase | `sandbase` |
| Subconscious | `subconscious` |
| FastRouter | `fastrouter` |
| QiHang | `qihang-ai` |
| Adzuki AI | `adzuki` |
| Inference | `inference` |
| Prime Inference | `prime` |
| Vertex (Anthropic) | `google-vertex-anthropic` |
| ParalonCloud | `paraloncloud` |
| Jalapeno Cloud | `jalapeno` |
| DigitalOcean | `digitalocean` |
| InferX | `inferx` |
| Inferris | `inferris` |
| Melious | `melious` |
| Upstage | `upstage` |
| AMD Token Factory (China) | `amd` |
| CedarLLM | `cedarllm` |
| JoinGonka | `joingonka` |
| Ollama Cloud | `ollama-cloud` |
| Watt Cloud | `watt` |
| Moonshot AI (China) | `moonshotai-cn` |
| SambaNova | `sambanova` |
| Vispark | `vispark` |
| GitLab Duo | `gitlab` |
| SparrowCodes | `sparrowcodes` |
| routing.run | `routing-run` |
| Together AI | `togetherai` |
| LMStudio | `lmstudio` |
| Reflection | `reflection` |
| Perplexity | `perplexity` |
| Ezkielyna | `ezkielyna` |
| Vertex | `google-vertex` |
| abliteration.ai | `abliteration-ai` |
| Perplexity Agent | `perplexity-agent` |
| superbot | `superbot-gg` |
| Wally | `wally` |
| Zenifra | `zenifra` |
| Opper | `opper` |
| Pareto Inference | `pareto` |
| cheapllm.shop | `cheapllm` |
| submodel | `submodel` |
| Synthetic | `synthetic` |
| ainetcafe | `ainetcafe` |
| Gnani AI | `gnani` |
| Poolside | `poolside` |
| SCX.ai | `scx-ai` |
| DeepSeek | `deepseek` |
| AKI.IO | `aki-io` |
| stepping stone AG | `stepping-stone` |
| Berget.AI | `berget` |
| Runcrate | `runcrate` |
| Isoquant | `isoquant` |
| UplinkSwitch | `uplinkswitch` |
| Kimi For Coding (kimi.ai) | `kimi-code-plan-global` |
| QVAC | `qvac` |
| xxapi | `xxapi` |
| Mixlayer | `mixlayer` |
| IO.NET | `io-net` |
| Alibaba Coding Plan | `alibaba-coding-plan` |
| Alibaba | `alibaba` |
| MiniMax Token Plan (minimax.cn) | `minimax-cn-coding-plan` |
| TheRouter | `therouter` |
| SiliconFlow | `siliconflow` |
| Cerebras | `cerebras` |
| AI-ROUTER | `ai-router` |
| Kilo Gateway | `kilo` |
| HPC-AI | `hpc-ai` |
| Augure | `augure` |
| TokenWatt | `tokenwatt` |
| Token Harbor | `tokenharbor` |
| Vivgrid | `vivgrid` |
| Hetzner | `hetzner` |
| Huawei Cloud MAAS | `huawei-maas` |
| Volcengine Ark | `volcengine` |
| Vancine | `vancine` |
| 50X | `fiftyx` |
| OCI Generative AI | `oci` |
| GMI Cloud | `gmicloud` |
| FreeModel | `freemodel` |
| GitHub Copilot | `github-copilot` |
| LithosAI | `lithosai` |
| Kunavo | `kunavo` |
| APIKO | `apiko` |
| DotHoosh | `dothoosh` |
| Bee by HEOSSI | `bee` |
| Powerspring | `powerspring` |
| Zhipu AI | `zhipuai` |
| Moneo | `moneo` |
| Azure Cognitive Services | `azure-cognitive-services` |
| Crusoe | `crusoe` |
| Pendra | `pendra` |
| Rayline | `rayline` |
| InferAll | `inferall` |
| LowRouter | `lowrouter` |
| Databricks | `databricks` |
| ProxyStacks Relay | `proxystacks` |
| AbliteratedLLM | `abliteratedllm` |
| Eden AI | `edenai` |
| Echo | `echo` |
| Agnes AI | `agnes` |
| CloudCode.ONE | `cloudcode` |
| Alibaba (China) | `alibaba-cn` |
| Thinking Machines | `thinkingmachines` |
| StepFun (Global) | `stepfun-ai` |
| OpenCode Go | `opencode-go` |
| Venice AI | `venice` |
| ZenMux | `zenmux` |
| OpenReason | `openreason` |
| Charm Hyper | `hyper` |
| Arcee | `arcee` |
| Inference Cooperative | `inference-coop` |
| Lyceum | `lyceum` |
| UncensuredAI | `uncensuredai` |
| Qiniu | `qiniu-ai` |
| SubQ | `subq` |
| Friendli | `friendli` |
| OrcaRouter | `orcarouter` |
| Tenstorrent | `tenstorrent` |
| Meganova | `meganova` |
| Nebius Token Factory | `nebius` |
| Inference APIs | `inferenceapis` |
| Modular | `modular` |
| ModelScope | `modelscope` |
| Alibaba Token Plan | `alibaba-token-plan` |
| Fireworks AI | `fireworks-ai` |
| SiliconFlow (China) | `siliconflow-cn` |
| TokenGo | `tokengo` |
| ZeroGPU | `zerogpu` |
| BytePlus ModelArk | `byteplus` |
| Bothub | `bothub` |
| Standard Compute | `standardcompute` |
| Inceptron | `inceptron` |
| Xiaomi | `xiaomi` |
| Boundless | `boundless` |
| Vercel AI Gateway | `vercel` |
| UnoRouter | `unorouter` |
| MiniMax (minimax.cn) | `minimax-cn` |
| StepFun (China) | `stepfun` |
| watsonx.ai | `watsonx` |
| NeoSmith | `neosmith` |
| Hubris | `hubris` |
| Munito AI (EU) | `munito-eu` |
| nokeep | `nokeep` |
| Xiaomi Token Plan (Europe) | `xiaomi-token-plan-ams` |
| DevPass (LLM Gateway) | `llmgateway` |
| Bailing | `bailing` |
| Moonshot AI | `moonshotai` |
| Aixy | `aixy` |
| Kimi For Coding (kimi.com) | `kimi-code-plan-cn` |
| Fortytwo | `fortytwo` |
| Groq | `groq` |
| CheapestToken | `cheapest-token` |
| Oathbreaker AI | `oathbreaker` |
| TokenLab | `tokenlab` |
| OpenCode | `opencode` |
| JZSTOKEN | `jzstoken` |
| AnonRouter | `anonrouter` |
| Kosmik Compute | `kosmik` |
| SOKKAN Router | `sokkan` |
| Vultr | `vultr` |
| Zhipu AI Coding Plan | `zhipuai-coding-plan` |
| LLMTR | `llmtr` |
| Hugging Face | `huggingface` |
| Phala | `phala` |
| Alibaba Coding Plan (China) | `alibaba-coding-plan-cn` |
| Inception | `inception` |
| klokintegration.se | `klokintegration` |
| Refuseless | `refuseless` |
| Mistral | `mistral` |
| GraphN | `graphn` |
| Xpersona | `xpersona` |
| Novita AI | `novita-ai` |
| Wafer | `wafer.ai` |
| Deep Infra | `deepinfra` |
| DaoXE | `daoxe` |
| Phase Router | `phase` |
| Ambient | `ambient` |
| Infer by Flow7 | `infer` |
| Umans AI | `umans-ai` |
| Architect Inference | `liquid` |
| Keln | `keln` |
| Privatemode | `privatemode-ai` |
| Outer Labs | `outerlabs` |
| Modelis | `modelis` |
| KUAE Cloud Coding Plan | `kuae-cloud-coding-plan` |
| SAP AI Core | `sap-ai-core` |
| SenseNova (China) | `sensenova` |
| Kimchi Inference | `kimchi` |
| Logits | `logits` |
| cheapaimodel | `cheapaimodel` |
| CloudFerro Sherlock | `cloudferro-sherlock` |
| Merge Gateway | `merge-gateway` |
| AIHubMix | `aihubmix` |
| Anthropic | `anthropic` |
| SAGG | `sagg` |
| IteraCompute | `iteracompute` |
| Impossibl | `impossibl` |
| Claudinio | `claudinio` |
| engy | `engy` |
| Kenari | `kenari` |
| Requesty | `requesty` |
| DInference | `dinference` |
| Abacus | `abacus` |
| TensorX | `tensorx` |
| MiniMax Token Plan (minimax.io) | `minimax-coding-plan` |
| Confidential AI | `confidential-ai` |
| Synthorai | `synthorai` |
| AI Power Grid | `aipg` |
| Helicone | `helicone` |
| HUMAIN | `humain` |
| Pareto by Unbiased | `unbiased` |
| Klavo AI | `klavo` |
| Amazon Bedrock | `amazon-bedrock` |
| evroc | `evroc` |
| CrossModel | `crossmodel` |
| Cohere | `cohere` |
| Respan | `respan` |
| OVHcloud AI Endpoints | `ovhcloud` |
| Regolo AI | `regolo-ai` |
| Verda | `verda` |
| NanoGPT | `nano-gpt` |
| TeamoRouter | `teamorouter` |
| AMD Token Lab (Global) | `amd-tokenlab` |
| Doubleword | `doubleword` |
| Neuralwatt | `neuralwatt` |
| Scaleway | `scaleway` |
| Jiekou.AI | `jiekou` |
| NEAR AI Cloud | `nearai` |
| Gisoo | `gisoo` |
| Teapot Router | `teapot-router` |
| SCNet Token Plan | `scnet-token-plan` |
| Morph | `morph` |
| Mallard AI | `mallard` |
| CoralBricks | `coralbricks` |
| Adaption | `adaption` |
| Munito AI | `munito` |
| LucidQuery | `lucidquery` |
| Infersia | `infersia` |
| Auriko | `auriko` |
| Meta | `meta` |
| meraGPT | `meragpt` |
| Nodecode | `nodecode` |
| Baseten | `baseten` |
<!-- PROVIDERS:END -->

## License

MIT
