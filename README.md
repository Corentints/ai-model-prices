# ai-model-prices

[![npm](https://img.shields.io/npm/v/ai-model-prices)](https://www.npmjs.com/package/ai-model-prices)
[![npm downloads](https://img.shields.io/npm/dm/ai-model-prices)](https://www.npmjs.com/package/ai-model-prices)

Pricing data for AI models, typed and kept up to date daily from [models.dev](https://models.dev).

<!-- STATS:START -->
**317 providers · 9649 models · Updated 2026-12-12**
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
| Volcengine Ark Coding Plan | `volcengine-coding-plan` |
| Auriko | `auriko` |
| KoRouter | `korouter` |
| Wally | `wally` |
| HPC-AI | `hpc-ai` |
| SparrowCodes | `sparrowcodes` |
| Merge Gateway | `merge-gateway` |
| Obscurify.ai | `obscurify` |
| Synthorai | `synthorai` |
| Mallard AI | `mallard` |
| STACKIT | `stackit` |
| Inferris | `inferris` |
| stepping stone AG | `stepping-stone` |
| Eden AI | `edenai` |
| Morph | `morph` |
| Vivgrid | `vivgrid` |
| CedarLLM | `cedarllm` |
| Boundless | `boundless` |
| Infersia | `infersia` |
| Kilo Gateway | `kilo` |
| QiHang | `qihang-ai` |
| SCX.ai | `scx-ai` |
| Opper | `opper` |
| Inference Cooperative | `inference-coop` |
| 302.AI | `302ai` |
| AI Power Grid | `aipg` |
| CoreWeave | `wandb` |
| superbot | `superbot-gg` |
| Berget.AI | `berget` |
| Confidential AI | `confidential-ai` |
| Tencent Token Plan | `tencent-token-plan` |
| Regolo AI | `regolo-ai` |
| CheapestToken | `cheapest-token` |
| Baseten | `baseten` |
| LLMTR | `llmtr` |
| Alibaba Token Plan (China) | `alibaba-token-plan-cn` |
| NanoGPT | `nano-gpt` |
| Tinfoil | `tinfoil` |
| Alibaba Coding Plan (China) | `alibaba-coding-plan-cn` |
| InferX | `inferx` |
| Friendli | `friendli` |
| AI/ML API | `aimlapi` |
| Klavo AI | `klavo` |
| DigitalOcean | `digitalocean` |
| IO.NET | `io-net` |
| Abacus | `abacus` |
| Nodecode | `nodecode` |
| Jalapeno Cloud | `jalapeno` |
| Nova | `nova` |
| engy | `engy` |
| Infer by Flow7 | `infer` |
| Amazon Bedrock | `amazon-bedrock` |
| Poolside | `poolside` |
| Lyceum | `lyceum` |
| Claudinio | `claudinio` |
| xxapi | `xxapi` |
| Azure Cognitive Services | `azure-cognitive-services` |
| Helicone | `helicone` |
| AIGROW | `aigrow` |
| Kunavo | `kunavo` |
| Alibaba | `alibaba` |
| SenseNova (China) | `sensenova` |
| Xiaomi Token Plan (Europe) | `xiaomi-token-plan-ams` |
| Inference | `inference` |
| Volcengine Ark | `volcengine` |
| Perplexity | `perplexity` |
| Venice AI | `venice` |
| Hubris | `hubris` |
| APIKO | `apiko` |
| Keln | `keln` |
| Moneo | `moneo` |
| OCI Generative AI | `oci` |
| JZSTOKEN | `jzstoken` |
| AMD Token Factory (China) | `amd` |
| Novita AI | `novita-ai` |
| LongCat | `longcat` |
| D.Run (China) | `drun` |
| Isoquant | `isoquant` |
| TheRouter | `therouter` |
| Vertex (Anthropic) | `google-vertex-anthropic` |
| ModelScope | `modelscope` |
| Together AI | `togetherai` |
| watsonx.ai | `watsonx` |
| UncensuredAI | `uncensuredai` |
| Modal | `modal` |
| Cortecs | `cortecs` |
| RunInfra | `runinfra` |
| Ofox | `ofox` |
| FreeModel | `freemodel` |
| Ezkielyna | `ezkielyna` |
| Meganova | `meganova` |
| Nebius Token Factory | `nebius` |
| DeepSeek | `deepseek` |
| 50X | `fiftyx` |
| StepFun (China) | `stepfun` |
| Ollama Cloud | `ollama-cloud` |
| Munito AI | `munito` |
| InferAll | `inferall` |
| ai& | `aiand` |
| Phase Router | `phase` |
| Tokenify | `tokenify` |
| Moonshot AI | `moonshotai` |
| DaoXE | `daoxe` |
| Bailing | `bailing` |
| SAP AI Core | `sap-ai-core` |
| Kimi For Coding (kimi.ai) | `kimi-code-plan-global` |
| GMI Cloud | `gmicloud` |
| evroc | `evroc` |
| Fortytwo | `fortytwo` |
| Cloudflare AI Gateway | `cloudflare-ai-gateway` |
| MiniMax (minimax.cn) | `minimax-cn` |
| Gnani AI | `gnani` |
| OpenCode | `opencode` |
| SaladCloud AI Gateway | `salad-cloud` |
| Inference APIs | `inferenceapis` |
| Z.AI | `zai` |
| Meta | `meta` |
| GreenPT | `greenpt` |
| routing.run | `routing-run` |
| Chutes | `chutes` |
| Bumo Router | `bumo` |
| RuAPI | `ruapi` |
| Arcee | `arcee` |
| TokenRouter | `tokenrouter` |
| Vultr | `vultr` |
| GitLab Duo | `gitlab` |
| Melious | `melious` |
| Xpersona | `xpersona` |
| Inceptron | `inceptron` |
| Neon | `neon` |
| cheapaimodel | `cheapaimodel` |
| Echo | `echo` |
| Refuseless | `refuseless` |
| Mixlayer | `mixlayer` |
| Scaleway | `scaleway` |
| Watt Cloud | `watt` |
| Perplexity Agent | `perplexity-agent` |
| SAGG | `sagg` |
| MiniMax Token Plan (minimax.cn) | `minimax-cn-coding-plan` |
| Jiekou.AI | `jiekou` |
| Runcrate | `runcrate` |
| Modular | `modular` |
| Phala | `phala` |
| cheapllm.shop | `cheapllm` |
| Oathbreaker AI | `oathbreaker` |
| HUMAIN | `humain` |
| Poe | `poe` |
| LowRouter | `lowrouter` |
| SCNet Token Plan | `scnet-token-plan` |
| nokeep | `nokeep` |
| above.dev | `above` |
| Nvidia | `nvidia` |
| Hopper | `hopper` |
| Gisoo | `gisoo` |
| LucidQuery | `lucidquery` |
| Ambient | `ambient` |
| Azure | `azure` |
| Architect Inference | `liquid` |
| AIHubMix | `aihubmix` |
| Crusoe | `crusoe` |
| TokenGo | `tokengo` |
| SpaceXSI | `xai` |
| Subconscious | `subconscious` |
| Augure | `augure` |
| Aixy | `aixy` |
| Xiaomi | `xiaomi` |
| Google | `google` |
| Hetzner | `hetzner` |
| ainetcafe | `ainetcafe` |
| Kimchi Inference | `kimchi` |
| Alibaba Token Plan | `alibaba-token-plan` |
| OpenAI | `openai` |
| ZenMux | `zenmux` |
| Inception | `inception` |
| Charm Hyper | `hyper` |
| CoralBricks | `coralbricks` |
| Moark | `moark` |
| OVHcloud AI Endpoints | `ovhcloud` |
| DotHoosh | `dothoosh` |
| BytePlus ModelArk | `byteplus` |
| OpenCode Go | `opencode-go` |
| ClinePass | `cline-pass` |
| CloudCode.ONE | `cloudcode` |
| Tencent Coding Plan (China) | `tencent-coding-plan` |
| Zhipu AI Coding Plan | `zhipuai-coding-plan` |
| Zro | `zro` |
| TeamoRouter | `teamorouter` |
| Concentrate | `concentrate` |
| LMStudio | `lmstudio` |
| Doubleword | `doubleword` |
| Kenari | `kenari` |
| Moonshot AI (China) | `moonshotai-cn` |
| Prime Inference | `prime` |
| Logits | `logits` |
| CommandCode | `commandcode` |
| Wallaby | `wallaby` |
| Anthropic | `anthropic` |
| Modelis | `modelis` |
| Kimi For Coding (kimi.com) | `kimi-code-plan-cn` |
| Entrim | `entrim` |
| Umans AI | `umans-ai` |
| QVAC | `qvac` |
| AbliteratedLLM | `abliteratedllm` |
| Autarcho | `autarcho` |
| Synthetic | `synthetic` |
| CrossModel | `crossmodel` |
| Sakana AI | `sakana` |
| Vancine | `vancine` |
| Zeldoc | `zeldoc` |
| EBCloud | `ebcloud` |
| Pareto Inference | `pareto` |
| Requesty | `requesty` |
| Kosmik Compute | `kosmik` |
| Xiaomi Token Plan (Singapore) | `xiaomi-token-plan-sgp` |
| TokenLab | `tokenlab` |
| Powerspring | `powerspring` |
| Z.AI Coding Plan | `zai-coding-plan` |
| meraGPT | `meragpt` |
| DInference | `dinference` |
| DevPass (LLM Gateway) | `llmgateway` |
| Token Harbor | `tokenharbor` |
| SayGM | `saygm` |
| StepFun (Global) | `stepfun-ai` |
| Upstage | `upstage` |
| CloudFerro Sherlock | `cloudferro-sherlock` |
| Databricks | `databricks` |
| Snowflake Cortex | `snowflake-cortex` |
| Tenstorrent | `tenstorrent` |
| klokintegration.se | `klokintegration` |
| FrogBot | `frogbot` |
| EmpirioLabs AI | `empiriolabs` |
| Vertex | `google-vertex` |
| Pareto by Unbiased | `unbiased` |
| KUAE Cloud Coding Plan | `kuae-cloud-coding-plan` |
| Sarvam AI | `sarvam` |
| GraphN | `graphn` |
| Frequency | `frequency` |
| AKI.IO | `aki-io` |
| LithosAI | `lithosai` |
| AMD Token Lab (Global) | `amd-tokenlab` |
| Alibaba (China) | `alibaba-cn` |
| SandBase | `sandbase` |
| Pioneer | `pioneer` |
| Bee by HEOSSI | `bee` |
| PrimaLabs | `primalabs` |
| Hugging Face | `huggingface` |
| Mistral | `mistral` |
| NaN | `nan` |
| OpenReason | `openreason` |
| AnonRouter | `anonrouter` |
| UplinkSwitch | `uplinkswitch` |
| Vispark | `vispark` |
| Bothub | `bothub` |
| AI-ROUTER | `ai-router` |
| Infomaniak | `infomaniak` |
| Lynkr | `lynkr` |
| OrcaRouter | `orcarouter` |
| Outer Labs | `outerlabs` |
| Privatemode | `privatemode-ai` |
| Huawei Cloud MAAS | `huawei-maas` |
| Cerebras | `cerebras` |
| Kitani | `kitani` |
| OpenRouter | `openrouter` |
| Teapot Router | `teapot-router` |
| ZeroGPU | `zerogpu` |
| SambaNova | `sambanova` |
| Agnes AI | `agnes` |
| Deep Infra | `deepinfra` |
| MiniMax (minimax.io) | `minimax` |
| FastRouter | `fastrouter` |
| abliteration.ai | `abliteration-ai` |
| GitHub Copilot | `github-copilot` |
| submodel | `submodel` |
| UnoRouter | `unorouter` |
| Fireworks AI | `fireworks-ai` |
| ParalonCloud | `paraloncloud` |
| Cohere | `cohere` |
| Tencent TokenHub | `tencent-tokenhub` |
| Impossibl | `impossibl` |
| SiliconFlow | `siliconflow` |
| Standard Compute | `standardcompute` |
| SiliconFlow (China) | `siliconflow-cn` |
| Xiaomi Token Plan (China) | `xiaomi-token-plan-cn` |
| IteraCompute | `iteracompute` |
| ProxyStacks Relay | `proxystacks` |
| Reflection | `reflection` |
| Zenifra | `zenifra` |
| Neuralwatt | `neuralwatt` |
| NEAR AI Cloud | `nearai` |
| Hostinger Router | `hostinger-router` |
| SOKKAN Router | `sokkan` |
| Respan | `respan` |
| Umans AI Coding Plan | `umans-ai-coding-plan` |
| Cloudflare Workers AI | `cloudflare-workers-ai` |
| Wafer | `wafer.ai` |
| Unrestricted | `unrestricted` |
| Groq | `groq` |
| Zhipu AI | `zhipuai` |
| NeoSmith | `neosmith` |
| LLM Gateway | `llmgateway-providers` |
| Inco | `inco` |
| Alibaba Coding Plan | `alibaba-coding-plan` |
| Atomic Chat | `atomic-chat` |
| Munito AI (EU) | `munito-eu` |
| MiniMax Token Plan (minimax.io) | `minimax-coding-plan` |
| Adzuki AI | `adzuki` |
| TokenWatt | `tokenwatt` |
| JoinGonka | `joingonka` |
| Pendra | `pendra` |
| Rayline | `rayline` |
| Vercel AI Gateway | `vercel` |
| Adaption | `adaption` |
| Verda | `verda` |
| SubQ | `subq` |
| Qiniu | `qiniu-ai` |
| Thinking Machines | `thinkingmachines` |
| TensorX | `tensorx` |
<!-- PROVIDERS:END -->

## License

MIT
