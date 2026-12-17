# ai-model-prices

[![npm](https://img.shields.io/npm/v/ai-model-prices)](https://www.npmjs.com/package/ai-model-prices)
[![npm downloads](https://img.shields.io/npm/dm/ai-model-prices)](https://www.npmjs.com/package/ai-model-prices)

Pricing data for AI models, typed and kept up to date daily from [models.dev](https://models.dev).

<!-- STATS:START -->
**317 providers · 9744 models · Updated 2026-12-17**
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
| Pareto by Unbiased | `unbiased` |
| RuAPI | `ruapi` |
| Cohere | `cohere` |
| Bumo Router | `bumo` |
| LongCat | `longcat` |
| evroc | `evroc` |
| Impossibl | `impossibl` |
| Autarcho | `autarcho` |
| Baseten | `baseten` |
| LLM Gateway | `llmgateway-providers` |
| Cloudflare AI Gateway | `cloudflare-ai-gateway` |
| Zeldoc | `zeldoc` |
| Phala | `phala` |
| Claudinio | `claudinio` |
| Runcrate | `runcrate` |
| Lynkr | `lynkr` |
| OrcaRouter | `orcarouter` |
| Phase Router | `phase` |
| JZSTOKEN | `jzstoken` |
| Scaleway | `scaleway` |
| HUMAIN | `humain` |
| ainetcafe | `ainetcafe` |
| Opper | `opper` |
| Helicone | `helicone` |
| nokeep | `nokeep` |
| Cortecs | `cortecs` |
| DigitalOcean | `digitalocean` |
| Mallard AI | `mallard` |
| Bothub | `bothub` |
| SubQ | `subq` |
| Zhipu AI Coding Plan | `zhipuai-coding-plan` |
| klokintegration.se | `klokintegration` |
| MiniMax (minimax.cn) | `minimax-cn` |
| Xiaomi Token Plan (Singapore) | `xiaomi-token-plan-sgp` |
| Obscurify.ai | `obscurify` |
| Friendli | `friendli` |
| Vancine | `vancine` |
| StepFun (Global) | `stepfun-ai` |
| Morph | `morph` |
| TheRouter | `therouter` |
| Nebius Token Factory | `nebius` |
| MiniMax Token Plan (minimax.io) | `minimax-coding-plan` |
| Synthetic | `synthetic` |
| Alibaba Coding Plan | `alibaba-coding-plan` |
| TokenLab | `tokenlab` |
| InferAll | `inferall` |
| Thinking Machines | `thinkingmachines` |
| Fireworks AI | `fireworks-ai` |
| DaoXE | `daoxe` |
| ai& | `aiand` |
| Wally | `wally` |
| Volcengine Ark | `volcengine` |
| SaladCloud AI Gateway | `salad-cloud` |
| Echo | `echo` |
| TensorX | `tensorx` |
| Umans AI Coding Plan | `umans-ai-coding-plan` |
| Privatemode | `privatemode-ai` |
| LowRouter | `lowrouter` |
| Melious | `melious` |
| Perplexity Agent | `perplexity-agent` |
| Bee by HEOSSI | `bee` |
| Atomic Chat | `atomic-chat` |
| Nodecode | `nodecode` |
| OCI Generative AI | `oci` |
| xxapi | `xxapi` |
| KoRouter | `korouter` |
| SenseNova (China) | `sensenova` |
| Anthropic | `anthropic` |
| LucidQuery | `lucidquery` |
| NanoGPT | `nano-gpt` |
| Kimi For Coding (kimi.com) | `kimi-code-plan-cn` |
| SiliconFlow (China) | `siliconflow-cn` |
| Modular | `modular` |
| Inference Cooperative | `inference-coop` |
| Eden AI | `edenai` |
| Refuseless | `refuseless` |
| Aixy | `aixy` |
| Snowflake Cortex | `snowflake-cortex` |
| LithosAI | `lithosai` |
| CoreWeave | `wandb` |
| Vultr | `vultr` |
| Xiaomi | `xiaomi` |
| Oathbreaker AI | `oathbreaker` |
| Berget.AI | `berget` |
| AnonRouter | `anonrouter` |
| CoralBricks | `coralbricks` |
| Agnes AI | `agnes` |
| CloudFerro Sherlock | `cloudferro-sherlock` |
| GitHub Copilot | `github-copilot` |
| AKI.IO | `aki-io` |
| AIHubMix | `aihubmix` |
| Wallaby | `wallaby` |
| Pendra | `pendra` |
| Moneo | `moneo` |
| Ezkielyna | `ezkielyna` |
| abliteration.ai | `abliteration-ai` |
| Pioneer | `pioneer` |
| Entrim | `entrim` |
| Xiaomi Token Plan (Europe) | `xiaomi-token-plan-ams` |
| Neuralwatt | `neuralwatt` |
| Requesty | `requesty` |
| superbot | `superbot-gg` |
| engy | `engy` |
| Wafer | `wafer.ai` |
| DeepSeek | `deepseek` |
| Keln | `keln` |
| Kunavo | `kunavo` |
| Verda | `verda` |
| Deep Infra | `deepinfra` |
| Databricks | `databricks` |
| Z.AI | `zai` |
| SayGM | `saygm` |
| cheapaimodel | `cheapaimodel` |
| RunInfra | `runinfra` |
| Bailing | `bailing` |
| SandBase | `sandbase` |
| Munito AI | `munito` |
| Novita AI | `novita-ai` |
| ModelScope | `modelscope` |
| Chutes | `chutes` |
| Hugging Face | `huggingface` |
| Tinfoil | `tinfoil` |
| Vispark | `vispark` |
| Together AI | `togetherai` |
| DInference | `dinference` |
| ZenMux | `zenmux` |
| Jiekou.AI | `jiekou` |
| Vivgrid | `vivgrid` |
| IO.NET | `io-net` |
| Charm Hyper | `hyper` |
| Isoquant | `isoquant` |
| Meta | `meta` |
| Synthorai | `synthorai` |
| Kilo Gateway | `kilo` |
| DotHoosh | `dothoosh` |
| GraphN | `graphn` |
| Regolo AI | `regolo-ai` |
| ZeroGPU | `zerogpu` |
| Fortytwo | `fortytwo` |
| Zenifra | `zenifra` |
| SambaNova | `sambanova` |
| Mixlayer | `mixlayer` |
| Cerebras | `cerebras` |
| Teapot Router | `teapot-router` |
| Xiaomi Token Plan (China) | `xiaomi-token-plan-cn` |
| Tokenify | `tokenify` |
| CrossModel | `crossmodel` |
| AMD Token Factory (China) | `amd` |
| StepFun (China) | `stepfun` |
| OpenAI | `openai` |
| Amazon Bedrock | `amazon-bedrock` |
| LLMTR | `llmtr` |
| Doubleword | `doubleword` |
| Groq | `groq` |
| Alibaba Token Plan | `alibaba-token-plan` |
| InferX | `inferx` |
| Gnani AI | `gnani` |
| UnoRouter | `unorouter` |
| OVHcloud AI Endpoints | `ovhcloud` |
| Gisoo | `gisoo` |
| OpenReason | `openreason` |
| SAP AI Core | `sap-ai-core` |
| Jalapeno Cloud | `jalapeno` |
| Alibaba | `alibaba` |
| DevPass (LLM Gateway) | `llmgateway` |
| GitLab Duo | `gitlab` |
| Unrestricted | `unrestricted` |
| Pareto Inference | `pareto` |
| Rayline | `rayline` |
| SiliconFlow | `siliconflow` |
| Logits | `logits` |
| submodel | `submodel` |
| meraGPT | `meragpt` |
| stepping stone AG | `stepping-stone` |
| CheapestToken | `cheapest-token` |
| Vertex (Anthropic) | `google-vertex-anthropic` |
| Azure Cognitive Services | `azure-cognitive-services` |
| Infer by Flow7 | `infer` |
| Arcee | `arcee` |
| Munito AI (EU) | `munito-eu` |
| Concentrate | `concentrate` |
| Mistral | `mistral` |
| Vercel AI Gateway | `vercel` |
| Sarvam AI | `sarvam` |
| Google | `google` |
| TeamoRouter | `teamorouter` |
| Meganova | `meganova` |
| PrimaLabs | `primalabs` |
| JoinGonka | `joingonka` |
| TokenWatt | `tokenwatt` |
| SOKKAN Router | `sokkan` |
| ParalonCloud | `paraloncloud` |
| Crusoe | `crusoe` |
| Kosmik Compute | `kosmik` |
| OpenCode Go | `opencode-go` |
| Alibaba Token Plan (China) | `alibaba-token-plan-cn` |
| CommandCode | `commandcode` |
| Kitani | `kitani` |
| Huawei Cloud MAAS | `huawei-maas` |
| UncensuredAI | `uncensuredai` |
| Inferris | `inferris` |
| Poe | `poe` |
| Standard Compute | `standardcompute` |
| Inference | `inference` |
| Inceptron | `inceptron` |
| TokenGo | `tokengo` |
| Nova | `nova` |
| HPC-AI | `hpc-ai` |
| IteraCompute | `iteracompute` |
| Cloudflare Workers AI | `cloudflare-workers-ai` |
| AbliteratedLLM | `abliteratedllm` |
| Boundless | `boundless` |
| Adaption | `adaption` |
| Abacus | `abacus` |
| NEAR AI Cloud | `nearai` |
| Hostinger Router | `hostinger-router` |
| Subconscious | `subconscious` |
| Modelis | `modelis` |
| GreenPT | `greenpt` |
| LMStudio | `lmstudio` |
| OpenCode | `opencode` |
| Z.AI Coding Plan | `zai-coding-plan` |
| AI-ROUTER | `ai-router` |
| Alibaba (China) | `alibaba-cn` |
| Prime Inference | `prime` |
| Moark | `moark` |
| AI Power Grid | `aipg` |
| Frequency | `frequency` |
| Vertex | `google-vertex` |
| Tencent TokenHub | `tencent-tokenhub` |
| FreeModel | `freemodel` |
| Inception | `inception` |
| Perplexity | `perplexity` |
| EmpirioLabs AI | `empiriolabs` |
| Xpersona | `xpersona` |
| SAGG | `sagg` |
| CedarLLM | `cedarllm` |
| QiHang | `qihang-ai` |
| SparrowCodes | `sparrowcodes` |
| Poolside | `poolside` |
| above.dev | `above` |
| KUAE Cloud Coding Plan | `kuae-cloud-coding-plan` |
| MiniMax Token Plan (minimax.cn) | `minimax-cn-coding-plan` |
| Auriko | `auriko` |
| 50X | `fiftyx` |
| QVAC | `qvac` |
| OpenRouter | `openrouter` |
| FrogBot | `frogbot` |
| FastRouter | `fastrouter` |
| SpaceXSI | `xai` |
| Klavo AI | `klavo` |
| Kimchi Inference | `kimchi` |
| ClinePass | `cline-pass` |
| Kenari | `kenari` |
| Venice AI | `venice` |
| Token Harbor | `tokenharbor` |
| Tencent Coding Plan (China) | `tencent-coding-plan` |
| 302.AI | `302ai` |
| Umans AI | `umans-ai` |
| Reflection | `reflection` |
| GMI Cloud | `gmicloud` |
| EBCloud | `ebcloud` |
| Volcengine Ark Coding Plan | `volcengine-coding-plan` |
| Zhipu AI | `zhipuai` |
| AIGROW | `aigrow` |
| Adzuki AI | `adzuki` |
| Ambient | `ambient` |
| Sakana AI | `sakana` |
| Ofox | `ofox` |
| APIKO | `apiko` |
| SCNet Token Plan | `scnet-token-plan` |
| SCX.ai | `scx-ai` |
| Nvidia | `nvidia` |
| Kimi For Coding (kimi.ai) | `kimi-code-plan-global` |
| Respan | `respan` |
| NeoSmith | `neosmith` |
| Infomaniak | `infomaniak` |
| Lyceum | `lyceum` |
| Tenstorrent | `tenstorrent` |
| Watt Cloud | `watt` |
| routing.run | `routing-run` |
| Hetzner | `hetzner` |
| CloudCode.ONE | `cloudcode` |
| Inference APIs | `inferenceapis` |
| Azure | `azure` |
| Merge Gateway | `merge-gateway` |
| cheapllm.shop | `cheapllm` |
| Hopper | `hopper` |
| watsonx.ai | `watsonx` |
| AMD Token Lab (Global) | `amd-tokenlab` |
| Neon | `neon` |
| Infersia | `infersia` |
| MiniMax (minimax.io) | `minimax` |
| ProxyStacks Relay | `proxystacks` |
| Moonshot AI (China) | `moonshotai-cn` |
| Ollama Cloud | `ollama-cloud` |
| Upstage | `upstage` |
| AI/ML API | `aimlapi` |
| NaN | `nan` |
| Hubris | `hubris` |
| STACKIT | `stackit` |
| UplinkSwitch | `uplinkswitch` |
| Modal | `modal` |
| Tencent Token Plan | `tencent-token-plan` |
| Alibaba Coding Plan (China) | `alibaba-coding-plan-cn` |
| Moonshot AI | `moonshotai` |
| Inco | `inco` |
| Confidential AI | `confidential-ai` |
| Powerspring | `powerspring` |
| Augure | `augure` |
| Qiniu | `qiniu-ai` |
| BytePlus ModelArk | `byteplus` |
| TokenRouter | `tokenrouter` |
| D.Run (China) | `drun` |
| Outer Labs | `outerlabs` |
| Zro | `zro` |
| Architect Inference | `liquid` |
<!-- PROVIDERS:END -->

## License

MIT
