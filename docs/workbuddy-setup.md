# Connect WorkBuddy to Turbo8 · WorkBuddy 设置指南

[English](#english) · [中文](#中文) · [First-time guide / 首次设置](first-time-guide.md)

## English

On a desktop build with WorkBuddy support, choose **AI Setup Wizard → SET UP WORKBUDDY**, or open **AI Config → Provider → WorkBuddy International**. In Developer Mode the provider is labelled **WorkBuddy**.

1. If you see **Install CodeBuddy CLI**, select it and click **INSTALL**. The installer uses Node.js and npm on this computer. If installation fails, the dialog shows the reason and offers **RETRY** and a [manual installation guide](https://www.codebuddy.ai/docs/cli/installation).
2. Click **Connect** and finish the International Site sign-in in your browser. If the browser does not appear, use **Open sign-in page** once the link is available. If Turbo8 asks to switch sites, continuing replaces the current CLI login on this computer.
3. When Turbo8 shows **Signed in**, continue to the model list. Choose **GPT-6 Astra** if offered. In the wizard select **START CREATING**. In AI Config select **SAVE**.
4. To verify the connection, open **AI Config → CAPABILITY TEST**. The six rows check connection, web search, image understanding, image generation, cartridge editing, and run/input. The tests make real requests and image generation may use credits. If CodeBuddy reports a missing image model, open CodeBuddy CLI and use `/model:text-to-image` to select an available one.
5. **Plan & Usage** opens your account page for plan and usage details. **SIGN OUT** also signs CodeBuddy CLI out on this computer.

## 中文

在支持 WorkBuddy 的桌面版中，选择 **AI Setup Wizard → SET UP WORKBUDDY**，或进入 **AI Config → Provider → WorkBuddy International**。开发者模式中显示为 **WorkBuddy**。

1. 如果按钮显示 **Install CodeBuddy CLI**，点击后在弹窗中选择 **INSTALL**。安装需要本机有 Node.js 和 npm。失败时弹窗会显示原因，可点 **RETRY** 重试或打开[手动安装指南](https://www.codebuddy.ai/docs/cli/installation)。
2. 点 **Connect**，在浏览器完成国际站登录。如果浏览器没有弹出，待 **Open sign-in page** 出现后点击打开。如果 Turbo8 提示切换站点，继续操作会替换本机当前的 CLI 登录。
3. 显示 **Signed in** 后进入模型列表。账号提供 **GPT-6 Astra** 时优先选择它。在向导中点 **START CREATING**，或在 AI Config 中点 **SAVE**。
4. 需要验证时打开 **AI Config → CAPABILITY TEST**，可查看连接、联网搜索、图片理解、生图、卡带编辑、运行与输入六项结果。测试会发出真实请求，生图可能消耗额度。如果 CodeBuddy 明确提示缺少图片模型，在 CLI 中使用 `/model:text-to-image` 选择账号可用的模型。
5. **Plan & Usage** 打开账号的套餐与用量页面。**SIGN OUT** 也会退出这台电脑上的 CodeBuddy CLI。
