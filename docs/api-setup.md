# Connect an API provider to Turbo8

[English](#english) · [中文](#中文) · [Codex / ChatGPT sign-in guide](codex-setup.md)

## English

Use an API provider when you want Turbo8 to send requests to an API endpoint
using your provider's credentials. This mode does **not** need Codex CLI or
Node.js. If you want ChatGPT sign-in instead, choose **Codex** and follow the
separate guide linked above.

### WorkBuddy account on desktop

Install Node.js and the [official CodeBuddy CLI](https://www.codebuddy.ai/docs/cli/installation). In **AI Config → Provider → WorkBuddy**, choose **Create International Account** to open the international site, then **Login → Sign Up**. Choose **Connect International** to sign in through the CLI. Turbo8 remembers the verified site for that account. Developer Mode also offers Chinese Site. **Sign Out** also signs out the local CLI. Reconnect to switch sites. Save your provider selection. The account needs CLI access and requests use WorkBuddy credits. **Automatic** queries the account catalog and prefers full-capability model tiers; Settings and the setup wizard also let you choose a specific account model. The Credits links open your account portal. Each Turbo8 chat keeps its own CodeBuddy session. ImageGen and WebSearch are available automatically when supported by your CLI and account. If the CLI reports a missing image model, run `/model:text-to-image` in CodeBuddy to select an available model.

### Recommended: OpenAI GPT-6 / GPT-6.1

We recommend the **OpenAI GPT-6 family** for AI-assisted game creation in Turbo8.
Our quality-first choice is **GPT-6 Astra** (`gpt-6-astra`); **GPT-6.1 Sol** is
also a good option. The official API example below uses GPT-6 Astra. Confirm model
access and pricing in your own OpenAI account before sending requests.

### Example 1: OpenAI official API

Create a key in the [OpenAI API dashboard](https://platform.openai.com/api-keys),
confirm API billing, then open **Settings → AI settings** in Turbo8.
Fill in these fields in order: provider, endpoint, key, model, protocol.

| Setting | GPT-6 Astra example |
| --- | --- |
| Provider | **OpenAI** |
| ENDPOINT | `https://api.openai.com/v1` |
| API KEY | Your own OpenAI API key |
| MODEL | `gpt-6-astra` |
| API PROTOCOL | **Responses** (or **Auto (recommended)** at this official URL) |
| REASONING EFFORT | **Medium** |

Use the exact model ID `gpt-6-astra`, not the shorthand `astra`. This model needs
Responses for tool calling, which Turbo8 uses to edit games. Medium is a supported
starting point; do not select None or Minimal for this model. See the
[official GPT-6 Astra documentation](https://developers.openai.com/api/docs/models/gpt-6-astra).
If your account cannot access it, choose another documented model you can access
and check its tool/protocol support. This example does not change your saved model.

Use **CAPABILITY TEST** in AI Config, then click **SAVE**. Once that succeeds,
try a small game-editing request to check tool calling as well.

### Example 2: APIKEY.FAN (third-party gateway)

Sign in at [APIKEY.FAN](https://apikey.fan/) and create a key in its own dashboard.
Check your key's group, model access and balance before use. Use the gateway key,
not your OpenAI key or ChatGPT login.

| Setting | APIKEY.FAN example |
| --- | --- |
| Provider | **Custom** |
| ENDPOINT | `https://api.apikey.fan/v1` |
| API KEY | Your APIKEY.FAN-issued key |
| MODEL | `gpt-6-astra`, only if enabled for your key/group |
| API PROTOCOL | **Responses** — select explicitly, not Auto |
| REASONING EFFORT | **Medium**; use Provider default if the gateway rejects this parameter |
| PROVIDER WEB SEARCH | Disabled initially; enable only after confirming support |

The [provider's public quick-start example](https://apikey.fan/) lists this base
URL and Responses protocol, but uses GPT-6.1 Sol. This Turbo8 example chooses
GPT-6 Astra; confirm that your key/group supports that exact model before use.
See also its [integration docs](https://apikey.fan/docs).
In Turbo8, set the endpoint **before** the key, use **GET MODELS & AUTO CONFIG** or **MANUAL**, then save and test. Do not enter the website URL `https://apikey.fan/`
or append `/responses`. Custom + Auto normally selects Chat Completions, so this
example requires choosing **Responses** yourself.

This is a configuration example, not a verified end-to-end compatibility test or
an endorsement. APIKEY.FAN is not OpenAI's official API: the gateway receives your
requests and relevant editor context, and controls its own billing and routing.
Check its terms/privacy policy before use. A successful connection test does not
prove tool calling, web search or every advertised model works in Turbo8.

### Zhipu

Choose **Zhipu**, enter your BigModel API key and keep **Auto**. The default text model is `glm-5.3`.

With the official Zhipu base URL `https://open.bigmodel.cn/api/paas/v4`, keep the chat protocol on **Auto**. The **WEB SEARCH** checkbox defaults to on and uses the standalone `/web_search` API with `search_std`.

the image generation check in **CAPABILITY TEST** and concept previews use the same Zhipu key with the separate `glm-image` model. One test generates one image and may incur a charge.

### Kimi K3

Enable **Developer Mode**, then choose **Kimi (China)** or **Kimi (International)**, enter your Moonshot API key and keep **Auto**. The preset uses
`kimi-k3` for chat, image understanding and Turbo8 editor tools. [Kimi K3 guide](https://platform.kimi.com/docs/guide/kimi-k3-quickstart)

In AI Config, **WEB SEARCH** appears below **API KEY**. Check **WEB SEARCH** and click **CAPABILITY TEST** to test your regional key.

### MiniMax game creation

Enable **Developer Mode**, then choose **MiniMax (China)** or **MiniMax (International)**, enter your regional key and keep **Auto**. The default model
is `MiniMax-M3.1-Flash`. Use `https://api.minimax.cn/anthropic` for China or
`https://api.minimax.io/anthropic` for international accounts. The agent can
send reference images and playtest frames with its messages. It calls `image-01`
for concept art and original game artwork. Generated images appear in chat.
The web search row in **CAPABILITY TEST** checks the search entitlement of the selected key separately.

### Quick setup

1. Obtain an API key from the provider's own dashboard. Confirm model access and
   API billing/credit before use; a ChatGPT subscription is not an API balance.
   [Subscription and API usage are separate](https://learn.chatgpt.com/docs/pricing).
   For OpenAI, start with the [official API quickstart](https://developers.openai.com/api/docs/quickstart)
   and [API key dashboard](https://platform.openai.com/api-keys).
2. In Turbo8, open **Settings → AI settings** and choose **OpenAI**, **Zhipu** or **Custom**.
   Additional provider presets are experimental and require Developer Mode in
   Turbo8, including both MiniMax regions.
3. Set **ENDPOINT first**, then **API KEY**. Editing the endpoint clears the key
   field deliberately, to reduce accidental credential reuse on another host.
4. Click **GET MODELS & AUTO CONFIG**, then choose a model available to your account. If model
   listing is unsupported, use **MANUAL** and enter the exact provider model
   ID. Listing a model does not prove that your account can run it.
5. Use the protocol in the relevant example above; otherwise start with
   **Auto (recommended)** under **API PROTOCOL**. Choose **Provider
   default** for reasoning effort if the model does not support reasoning controls.
6. In builds with **CAPABILITY TEST**, run it from AI Config, then click **SAVE**. The six checks cover connection, web search, image understanding, image generation, cartridge editing, and run/input. Tests make real requests and may consume paid quota, including one image generation attempt.

**Reduce TPD** is off by default in builds that include it. Enable it to send a shorter guide and look up tool details on demand. API chats also condense older successful tool exchanges. Your provider sets the daily limit.

### Base URLs and protocols

These are Turbo8's built-in preset values, not a promise that every model or
third-party gateway supports every feature. Confirm the provider's current
documentation and your account permissions.

| Turbo8 provider | Preset ENDPOINT | Auto selection |
| --- | --- | --- |
| OpenAI | `https://api.openai.com/v1` | Responses at this official URL |
| Zhipu | `https://open.bigmodel.cn/api/paas/v4` | Chat Completions |
| Custom | Your provider's documented base URL | Chat Completions, except recognized official URLs |
| Kimi (China) | `https://api.moonshot.cn/v1` | Chat Completions |
| Kimi (International) | `https://api.moonshot.ai/v1` | Chat Completions |
| MiniMax (International, experimental) | `https://api.minimax.io/anthropic` | Anthropic Messages |
| MiniMax (China, experimental) | `https://api.minimax.cn/anthropic` | Anthropic Messages |
| Anthropic (experimental) | `https://api.anthropic.com/v1` | Anthropic Messages |
| DeepSeek (experimental) | `https://api.deepseek.com/v1` | Chat Completions |
| OpenRouter (experimental) | `https://openrouter.ai/api/v1` | Chat Completions |
| Ollama (experimental) | `http://localhost:11434/v1` | Chat Completions |

Supply a **base URL**, not the final request route. Turbo8 appends `/responses`,
`/chat/completions` or the Anthropic messages route. For example, do not enter
`https://api.openai.com/v1/responses` in ENDPOINT. Remote endpoints must use HTTPS;
plain HTTP is accepted only for loopback hosts. `localhost` means the device
running Turbo8, not another computer on the network.

Auto makes a deterministic protocol choice; it does not probe multiple protocols
or silently retry against another one. For a compatible gateway that supports
Responses, select **Responses** explicitly. Use **Anthropic Messages** only for
an endpoint implementing that protocol.

### Search, local models and costs

- **PROVIDER WEB SEARCH** is optional. The checkbox defaults to on for the
  official Zhipu, Kimi and MiniMax endpoints and the official OpenAI Responses endpoint. Other endpoints need compatible hosted
  `web_search` support and explicit configuration; search can add charges.
  The web search check also makes a real request. Disable it if unsupported.
- A local server may not require a key, but it must already be running and expose
  the compatible API. Model installation and server configuration happen outside
  Turbo8. Local models still need adequate tool-calling capability for editing.
- Long conversations and repeated tool rounds can consume more quota. Check the
  provider's usage dashboard and budgets; Turbo8's connection test does not
  certify spending limits. Review [OpenAI API pricing](https://developers.openai.com/api/docs/pricing)
  or your chosen provider's pricing before use.

### Troubleshooting

| Symptom | Check |
| --- | --- |
| 401 / 403 | Correct provider key, project permissions and account/model access |
| 404 | Base URL, accidental duplicate route, exact model ID and selected protocol |
| 429 | Rate limit or exhausted credit/quota; inspect the provider message |
| Model list unavailable | Enter a documented model ID manually; do not guess an ID |
| Unsupported reasoning/search parameter | Use Provider default reasoning or disable search |
| Model mismatch | Turbo8 rejected a served model different from the requested one; check the gateway without silently substituting models |
| Timeout / TLS / cannot connect | Network, DNS, proxy, certificate and provider status; do not disable certificate verification |

Only send keys to a provider/endpoint you trust. The selected endpoint receives
your prompts and relevant editor/tool context. API keys belong in the settings
field, never in cartridge scripts, public GitHub issues or screenshots. Do not
share settings files containing credentials. If a key leaks, revoke it in the
provider dashboard. See [OpenAI API authentication and key safety](https://developers.openai.com/api/reference/overview).

## 中文

API 模式直接连接你选择的服务商，不需要安装 Codex CLI 或 Node.js。若要使用 ChatGPT
账号登录，请切到 **Codex**，参阅[另一份指引](codex-setup.md)。ChatGPT 订阅不是 API
余额；API 权限、计费和用量请在对应服务商的后台确认。

### 桌面版使用 WorkBuddy 账号

安装 Node.js 和[官方 CodeBuddy CLI](https://www.codebuddy.ai/docs/cli/installation)。在 **AI Config → Provider → WorkBuddy** 中点击 **Create International Account**，在国际站选择 **Login → Sign Up** 创建账号，再点 **Connect International** 登录并保存。Turbo8 会记住该账号已验证的站点。开发者模式也可选择国内站。**Sign Out** 会同时退出本机 CLI，再次连接即可换站。需具备 CLI 访问权益，使用时消耗 WorkBuddy 积分。**Automatic** 根据账号的可用模型优先选择完整能力档，设置页和设置向导都可以手选账号可用的模型。通过 **Credits** 链接可查看官网账户用量。每个 Turbo8 聊天会单独保存对应的 CodeBuddy 会话。连接后自动启用 CLI 和账号支持的生图与搜索工具。如果 CLI 提示缺少生图模型，可在 CodeBuddy 中输入 `/model:text-to-image` 选择账号可用的模型。

### 推荐使用 OpenAI GPT-6 / GPT-6.1

推荐使用 **OpenAI GPT-6 系列**进行 Turbo8 AI 游戏创作。追求极致效果首选
**GPT-6 Astra**（`gpt-6-astra`），**GPT-6.1 Sol** 也是可选方案。
以下官方 API 案例直接以 GPT-6 Astra 为例；调用前请在自己的 OpenAI 账号中确认模型权限和费用。

### 案例一：OpenAI 官方 API

先在 [OpenAI API 后台](https://platform.openai.com/api-keys)创建密钥并确认 API 计费，
然后打开 Turbo8 的 **Settings → AI settings**，按服务商、地址、密钥、模型、协议
的顺序填写：

| 设置项 | GPT-6 Astra 示例 |
| --- | --- |
| Provider | **OpenAI** |
| ENDPOINT | `https://api.openai.com/v1` |
| API KEY | 你自己的 OpenAI API Key |
| MODEL | `gpt-6-astra` |
| API PROTOCOL | **Responses**（这个官方地址也可以选 **Auto (recommended)**） |
| REASONING EFFORT | **Medium** |

模型名要填写完整的 `gpt-6-astra`，不要只写 `astra`。Turbo8 编辑游戏需要工具调用，
此模型应使用 Responses 协议；推理强度可先选 Medium，不要选 None 或 Minimal。
详见 [GPT-6 Astra 官方文档](https://developers.openai.com/api/docs/models/gpt-6-astra)。
如果账号暂时没有权限，请自行选择有权限的模型并确认其工具调用和协议支持；
本示例不会替换你已保存的模型设置。

在 AI Config 点 **CAPABILITY TEST**，再点 **SAVE**；连接成功后，
再尝试一个小型游戏修改请求，检查工具调用是否正常。

### 案例二：APIKEY.FAN 第三方中转

在 [APIKEY.FAN](https://apikey.fan/) 登录并在其后台创建密钥，确认密钥对应的分组、
模型权限和余额。这里使用该平台发放的 Key，不是 OpenAI Key，也不是 ChatGPT 登录。

| 设置项 | APIKEY.FAN 示例 |
| --- | --- |
| Provider | **Custom** |
| ENDPOINT | `https://api.apikey.fan/v1` |
| API KEY | APIKEY.FAN 后台创建的密钥 |
| MODEL | `gpt-6-astra`，前提是你的密钥／分组有权限 |
| API PROTOCOL | 手动选 **Responses**，不要保留 Auto |
| REASONING EFFORT | **Medium**；若网关拒绝该参数，改为 Provider default |
| PROVIDER WEB SEARCH | 先关闭，确认支持后再开启 |

以上地址与 Responses 协议来自[服务商首页的公开接入示例](https://apikey.fan/)，
但服务商示例使用的是 GPT-6.1 Sol。本 Turbo8 案例统一选 GPT-6 Astra，使用前须确认
你的密钥／分组支持这个准确的模型 ID；也可查看其[接入文档](https://apikey.fan/docs)。
在 Turbo8 中**先填地址，再填密钥**，
用 **GET MODELS & AUTO CONFIG** 获取模型或用 **MANUAL** 手动填写，再保存并测试。
不要把网站首页 `https://apikey.fan/` 当成 API 地址，也不要在地址后附加 `/responses`。
Custom 的 Auto 通常会选择 Chat Completions，因此本案例必须手动选择 **Responses**。

这只是配置案例，不代表已完成实际调用兼容性验证，也不是对服务商的背书。
APIKEY.FAN 不是 OpenAI 官方 API；中转服务会接收请求和相关编辑器上下文，
计费与路由由它管理，使用前请阅读其条款和隐私政策。连接成功也不代表工具调用、
联网搜索和所有宣传模型都已在 Turbo8 中验证可用。

### 使用智谱

选择 **Zhipu**，填入智谱开放平台 API Key，保留 **Auto**。默认文本模型为 `glm-5.3`。

智谱的 Endpoint 填 `https://open.bigmodel.cn/api/paas/v4`，聊天协议选 **Auto**。**WEB SEARCH** 默认勾选，编辑器会使用独立的 `/web_search` 接口和 `search_std` 引擎。

**CAPABILITY TEST** 的生图项和游戏概念图使用同一个智谱 Key 调用独立模型 `glm-image`。每次测试会实际生成一张图片，可能产生费用。

### 使用 Kimi K3

开启 **Developer Mode** 后选择 **Kimi (China)** 或 **Kimi (International)**，填入 Kimi 开放平台的 API Key，协议保留 **Auto**。预设模型为 `kimi-k3`，可对话、查看参考图或试玩截图、调用编辑器工具。[Kimi K3 官方指南](https://platform.kimi.com/docs/guide/kimi-k3-quickstart)

**AI Config → API KEY** 下方有 **WEB SEARCH**。勾选后运行 **CAPABILITY TEST** 即可测试所选区域的 Key。

### 使用 MiniMax 制作游戏

开启 **Developer Mode** 后选择 **MiniMax (China)** 或 **MiniMax (International)**，填入所属区域的 Key，协议保留 **Auto**。默认模型为
`MiniMax-M3.1-Flash`。国内使用 `https://api.minimax.cn/anthropic`，国际站使用
`https://api.minimax.io/anthropic`。参考图和试玩截图可以随消息发给模型；
概念图和游戏美术由 `image-01` 生成，生成图保存在聊天中。可以用
**CAPABILITY TEST** 的联网搜索项验证该 Key 的搜索权限。

### 配置顺序

1. 在服务商自己的后台创建 API Key，并确认可用模型、余额或计费方式。
2. 打开 **Settings → AI settings**，选择 **OpenAI**、**Zhipu** 或 **Custom**。MiniMax 中国、国际及其他实验性预设需要开启 **Developer Mode**。
3. **先填 ENDPOINT，再填 API KEY**。修改地址会清空密钥输入框，避免误发给另一个主机。
4. 点 **GET MODELS & AUTO CONFIG** 获取模型；不支持列模型的服务可用 **MANUAL** 填写准确
   模型 ID。列出来不等于账号一定有调用权限。
5. 上面两套案例按各自的协议填写；其他配置可先选 **Auto (recommended)**。
   官方 OpenAI 地址走 Responses，Anthropic
   走 Messages，普通兼容服务默认走 Chat Completions。Auto 不会轮流试接口。
6. 在提供 **CAPABILITY TEST** 的版本中，可在 AI Config 运行能力测试，再点 **SAVE**。六项分别验证连接、联网搜索、图片理解、生图、卡带编辑、运行与输入。测试会发出真实请求，包括一次生图尝试，可能消耗付费额度。

提供 **Reduce TPD** 的版本默认关闭此选项。开启后发送简版指南、按需查询工具参数，API 聊天还会精简较早的成功工具记录。每日额度由服务商决定。

Endpoint 填服务商的**基础地址**，不要再附加 `/responses` 或 `/chat/completions`。
上方表格列出了 Turbo8 内置默认值。远程地址必须使用 HTTPS；`localhost` 指运行
Turbo8 的本机，在手机上填写它并不会连接电脑上的模型服务。

不支持推理参数时，把 **REASONING EFFORT** 改为 **Provider default**。不支持联网
搜索时关闭 **PROVIDER WEB SEARCH**；搜索测试也会真实调用服务并可能收费。

401/403 优先查密钥和权限；404 查基础地址、模型名和协议；429 查额度及限流；
网络或证书报错不要靠关闭安全校验解决。若返回模型与请求不同，应检查网关路由，
不要在不知情的情况下换用另一模型。

密钥只填进可信服务商对应的设置，不要放进游戏脚本、聊天截图或 GitHub。请求内容
和相关编辑器上下文会发送给你配置的 Endpoint；泄露密钥后应立即在服务商后台撤销。

官方参考：[OpenAI 入门](https://developers.openai.com/api/docs/quickstart)、
[密钥后台](https://platform.openai.com/api-keys)、
[API 定价](https://developers.openai.com/api/docs/pricing)。
