# Connect Codex to Turbo8

[English](#english) · [中文](#中文) · [API provider setup](api-setup.md)

## English

Open **AI SETUP WIZARD → SET UP CODEX** first. Use the detected account or install the dependency named in the status message, then choose **CHECK AGAIN**. For CodeBuddy accounts see the [WorkBuddy guide](workbuddy-setup.md).

Turbo8's **Codex** provider connects to a local Codex app-server process, using
either Codex CLI or the native engine bundled with **Codex App / ChatGPT**.
Unconfigured desktop installations default to Codex; existing saved providers
and API configurations are preserved. Mobile/Web installations retain OpenAI.
Install the dependencies on the **same computer** running Turbo8. The local
tools adapter also needs Node.js: Turbo8 uses the App's bundled Node when found,
so a separate Node installation is only needed if the App does not supply it.
This integration is desktop-only; installing these tools on another computer does
not connect an Android device. Windows/Linux setup is described below, but is not
a claim of device validation for every Turbo8 release.

### 1. If Codex App is already installed

Open it once to finish its normal setup, then reopen Turbo8. Turbo8 searches
PATH first, then the App's native worker (not its desktop GUI). On Windows this
includes per-user installs, App-managed versioned workers and current-user
Microsoft Store package locations. On macOS it checks Codex.app and ChatGPT.app
in `/Applications` and your user Applications folder. No system PATH change,
administrator access or separate CLI installation is needed when the worker is
found. This does not control the App's chat window: Turbo8 starts its own worker.

App layouts can change. If a worker is missing or startup is blocked, follow the
reported error or use the standalone CLI below. Windows paths are covered by
resolver fixtures; actual Windows App-only connection validation is still pending.

### 2. Install Node.js only if reported missing

Open the [official Node.js download page](https://nodejs.org/en/download), select
the current **LTS** release and your operating system/architecture, and follow
its installation instructions. Reopen Terminal / PowerShell afterwards:

```sh
node --version
npm --version
```

Both should print a version. If either command is missing, complete Node.js
installation and check PATH before continuing.

### 3. Alternatively, install Codex CLI

One supported installation method is npm:

```sh
npm install -g @openai/codex@latest
codex --version
```

For alternative installers, follow the
[official Codex CLI guide](https://developers.openai.com/codex/cli/).
The npm update command is documented in OpenAI's
[CLI workflow guide](https://developers.openai.com/cookbook/examples/codex/using_goals_in_codex).
Do not install the unrelated `openai` npm package as a replacement for Codex.

### 4. Connect in Turbo8

1. Fully quit and reopen Turbo8 after installing the dependencies.
2. Open **Settings → AI settings**, select **Codex** if a provider selector is shown.
3. Select **CONNECT CHATGPT** and complete the browser sign-in yourself.
4. If needed, use **USE DEVICE CODE**, then **OPEN SIGN-IN** and **COPY CODE**.
5. Wait for **CONNECTED**, choose an available model and save your settings.

An eligible ChatGPT account and remaining Codex usage are required. Model access
and limits depend on the account; installation does not grant them. This Turbo8
provider uses ChatGPT sign-in, not an API key entered in Turbo8. See
[OpenAI authentication guidance](https://developers.openai.com/codex/auth/).

### Recommended model: GPT-6 / GPT-6.1

For Turbo8 AI game creation, we recommend the **OpenAI GPT-6 family**, starting
with **GPT-6 Astra** (`gpt-6-astra`) as our quality-first choice when available.
After **CONNECTED**, select it in Turbo8's model list and save your settings.
**GPT-6.1 Sol** (`gpt-6.1-sol`) is also a good option. Start with the model's default
reasoning effort and increase it for more complex tasks.

Use the models actually returned for your account. A missing model does not by
itself mean your CLI is outdated: access also depends on your plan, workspace
policy and rollout. Updating Codex does not grant model access. See the
[official Codex model guide](https://learn.chatgpt.com/docs/models).
This recommendation does not automatically replace your saved model.

### Troubleshooting

- **“Codex and Node.js were not found…”**: Turbo8 cannot locate the executables,
  including the App's bundled copies. Open Codex App once or install the CLI and
  only the missing dependencies.
  On macOS/Linux, run `command -v node` and `command -v codex`. On Windows, use
  `where.exe node` and `where.exe codex`. The locations must be visible to Turbo8's
  process, not only to a terminal startup script.
- **Works in Terminal, not in Turbo8**: GUI apps can inherit a different PATH.
  Restart Turbo8; on macOS, signing out and back in may be needed after changing
  the login environment. Version-manager installations may require launching
  Turbo8 from the configured shell. Never replace an existing executable blindly.
- **Windows npm shim**: the current Turbo8 launcher looks for `codex.exe`, not
  `codex.cmd` or a WSL command. If only a shim is present, use the Windows native
  installation method linked by the official CLI guide and ensure `codex.exe`
  is on the Windows PATH. Node.js must also be installed on Windows, not only WSL.
- **macOS lookup**: Turbo8 additionally checks `/opt/homebrew/bin` and
  `/usr/local/bin` as well as the App locations above.
- **Server fails to start**: update Codex, check `codex app-server --help`, restart
  Turbo8 and retry. Don't manually start a competing app-server; Turbo8 starts its
  own local process. Security software may need to allow local loopback traffic.
- **Browser login fails**: try device-code login. Account or workspace policy may
  need to enable it. Follow the official authentication guide above.
- **CONNECTED but no models/usage**: check account access, network and account
  restrictions. Reconnecting cannot increase the account's allowance.
- **Permission error during npm installation**: use an installation location
  writable by your user or another official installation method. Do not solve it
  by disabling security controls or recursively changing system-directory permissions.

Never paste passwords, API keys, login codes or Codex credential files into a
GitHub issue. A useful report includes the OS, `node --version`, `codex --version`
and the Turbo8 status message with personal information removed.

## 中文

先打开 **AI SETUP WIZARD → SET UP CODEX** 查看检测结果。已登录可直接选模型；缺少组件时按提示安装，再点 **CHECK AGAIN**。使用 CodeBuddy 账号请参阅 [WorkBuddy 指南](workbuddy-setup.md#中文)。

Turbo8 的 **Codex** 接入可以使用 Codex CLI，也可以直接使用 **Codex App / ChatGPT**
内置的原生引擎，不再要求单独安装 CLI 或把它加入 PATH。尚未配置 AI 的桌面用户默认
选择 Codex；已有服务商和 API 配置保持不变，移动端/Web 仍默认 OpenAI。
相关程序必须安装在运行 Turbo8 的**同一台电脑**。本地工具适配器需要 Node.js，
会优先使用已检测到的 App 内置 Node，只有未找到时才需要另装。
这不是 Android 端远程连接方案；在电脑上安装不会自动连接手机。

### 安装与连接

1. 已安装 Codex App：先打开一次完成正常初始化，再重启 Turbo8。Windows 会查找
   用户安装目录、App 管理的版本化引擎目录和当前用户的 Microsoft Store 安装位置；
   macOS 会检查系统和用户 Applications 目录中的 Codex.app、ChatGPT.app。
   这不是操作 App 聊天窗口，而是启动它内置的原生 app-server。不会修改系统 PATH、
   复制程序、申请管理员权限或改动系统安全设置。Windows App-only 连接仍待真机验证，
   当前 Windows 路径测试为模拟安装目录的回归测试。
2. 仅在提示缺少 Node.js 时，到 [Node.js 官网](https://nodejs.org/en/download)选择当前 **LTS** 版本，按系统和
   芯片架构安装。重新打开终端，用 `node --version` 和 `npm --version` 确认安装。
3. 若没有 App 或其内置引擎不可用，可在终端运行 `npm install -g @openai/codex@latest`，再运行 `codex --version`。
   也可选择 [Codex 官方安装页](https://developers.openai.com/codex/cli/)中的其他方式。
4. 完全退出并重新打开 Turbo8，进入 **Settings → AI settings**。如显示服务商选择，
   选 **Codex**，点击 **CONNECT CHATGPT**，自行在浏览器完成登录。
5. 浏览器回调不成功时，可试 **USE DEVICE CODE**；通过 **OPEN SIGN-IN** 打开页面，
   **COPY CODE** 复制验证码。账号或组织可能需要先允许设备码登录。
6. 显示 **CONNECTED** 后选择可用模型并保存设置。是否可用及额度取决于账号，
   安装工具本身不会提供额度。本接入使用 ChatGPT 登录，不是在 Turbo8 中填写 API Key。

### 推荐模型：GPT-6 / GPT-6.1

推荐使用 **OpenAI GPT-6 系列**进行 Turbo8 AI 游戏创作，优先选择
**GPT-6 Astra**（`gpt-6-astra`）以追求极致创作效果；**GPT-6.1 Sol**
（`gpt-6.1-sol`）也可以。显示 **CONNECTED** 后，在 Turbo8 的模型列表中
选择账号可用的模型并保存设置。
推理强度先使用模型默认值，复杂任务再提高。

请以账号实际返回的模型列表为准。模型没有出现不一定是 CLI 太旧，也可能与套餐、
组织策略或开放进度有关；升级 CLI 不会自动获得模型权限。详见
[Codex 官方模型指引](https://learn.chatgpt.com/docs/models)。以上推荐不会自动替换
你已保存的模型设置。

### 装好了仍提示未安装？

先检查终端中两条版本命令是否成功。macOS/Linux 用 `command -v node`、
`command -v codex` 查看位置，Windows 用 `where.exe node`、`where.exe codex`。
图形界面应用的 PATH 可能与终端不同，尤其是 nvm 等版本管理器安装；请让 Turbo8
继承正确环境后重启。不要覆盖其他可执行文件或随意修改系统目录权限。

Windows 需要找到原生引擎 **codex.exe**，可以来自 Codex App 内部；App 的 GUI
可执行程序不会当作命令行引擎启动。只有 npm 的 `codex.cmd` 或只装在 WSL
中并不足够。请按官方 CLI 页使用 Windows 原生安装方式，并把可执行文件目录放进
Windows PATH；Node.js 也需安装在 Windows 中。

启动失败可先更新 CLI，用 `codex app-server --help` 检查该命令是否可用，然后重启
Turbo8。Turbo8 会自行启动本地服务，无需手动常驻另一个 app-server。网络、账号限制
或剩余额度问题请参阅 [官方登录说明](https://developers.openai.com/codex/auth/)。

反馈时只提供系统、工具版本及去除个人信息的错误提示；不要上传登录凭据、验证码或密钥。
