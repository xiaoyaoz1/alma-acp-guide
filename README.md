Alma 对接豆包 CLI / WorkBuddy（CodeBuddy）ACP 配置说明
=====================================================

日期：2026-12-25
适用环境：macOS（本机验证，路径已脱敏）
目标：把豆包 CLI、WorkBuddy(CodeBuddy) 作为 ACP agent 接入 Alma

一、背景 / 结论
1) OpenCode 的 ACP agent CLI 命令
   - 命令：opencode acp
   - 认证：先在终端执行 opencode auth login
   - 说明：opencode acp 由 ACP 客户端通过 stdio 调用，直接在终端运行会看起来“卡住”，属于正常现象。

2) Gemini 桌面 App（gemini.google/desktop）
   - 官方 Gemini 桌面 App：没有 ACP 服务/ACP agent 接口（不是 ACP server）。
   - Gemini CLI（命令行）支持 ACP：gemini --acp。
   - 相关产品：
     - Google Antigravity 支持 ACP：agy acp
     - 第三方 gemini-task-acp（非 Google 官方）可通过 macOS 辅助功能驱动本机 Gemini.app，对外提供 ACP stdio 服务：
       GitHub: https://github.com/carleft/gemini-task-acp
       npm:    https://www.npmjs.com/package/gemini-task-acp

3) WorkBuddy 是否支持 ACP
   - 支持（WorkBuddy Code CLI / CodeBuddy Code 原生支持 ACP）。
   - 官方/CLI 形式命令：codebuddy --acp


二、本次实际处理记录（做了什么）
A. 清理旧 Gemini CLI（按用户要求）
   - 发现并卸载：
     - npm 全局：@google/gemini-cli@0.74.1（~/.local/bin/gemini）
     - Homebrew：gemini-cli@0.31.0（/opt/homebrew/Cellar/gemini-cli/0.31.0，已被上游标记 disabled）
   - 删除配置目录：~/.gemini

B. 豆包 CLI（已安装并登录）接入 Alma
   - 本机 doubao 路径（示例）：~/.local/bin/doubao
   - 本机版本（示例）：2.42.1
   - doubao ACP 用法（本机 --help 实测）：
       doubao acp serve [选项]
       doubao --acp [选项]
   - 遇到的问题与原因：
     1. 在 Alma 中填 `acp`（单参数）时报错：
        invalid_arguments: Use doubao acp serve to start ACP.
        原因：少传了 serve；或 Alma 只支持一个参数入口导致参数拆分不符合预期。
     2. 改成 `--acp` 后，Alma 报：
        Failed to discover ACP models: Invalid params: Product name is required. Provide a non-empty clientInfo.name in initialize.
        原因：Alma 发起 initialize 时 clientInfo.name 为空；Doubao CLI 要求非空。
   - 解决方案（已落地并验证）：
     创建本地包装脚本 ~/.local/bin/doubao-acp-alma
     - 作用：启动 `doubao --acp`，并在 initialize 请求中自动补全 clientInfo.name="Alma"（仅当 name 为空/缺失时）。
     - 这样 Alma 只需填一个命令、参数留空。

C. WorkBuddy（桌面版）/ CodeBuddy ACP 接入 Alma
   - 本机最初状态：仅安装 WorkBuddy 桌面版（/Applications/WorkBuddy.app），未安装 codebuddy CLI 命令。
   - 桌面版内置 CLI 位置（发现）：
       /Applications/WorkBuddy.app/Contents/Resources/app.asar.unpacked/cli/
     但直接用内置 bundle 在本机测试 `--acp` 时未返回 initialize 响应（不稳定/不适合作为 Alma 配置）。
   - 解决方案（已落地并验证）：
     安装官方 CLI：npm install -g @tencent-ai/codebuddy-code
     安装后命令：
       ~/.local/bin/codebuddy
       ~/.local/bin/codebuddy-acp-server
     版本（示例）：2.191.9
   - ACP 初始化测试通过（返回 protocolVersion=1 和 agentCapabilities）。
   - 注意：WorkBuddy 桌面版登录态与 CLI 登录态分开。
     若 Alma 里提示 401 / Authentication required，需在终端执行 `codebuddy`，再输入 `/login` 完成 CLI 登录。


三、Alma 配置（最终可用）
【推荐】豆包（Doubao CLI，ACP）
- 命令（Command）：~/.local/bin/doubao-acp-alma
- 参数（Arguments）：（留空）
- 说明：
  - 该包装脚本已创建并可执行。
  - 脚本内部实际启动：~/.local/bin/doubao --acp
  - 已本地验证：空 clientInfo.name 的 initialize 也能正常返回。

【推荐】WorkBuddy / CodeBuddy（ACP）
- 命令（Command）：~/.local/bin/codebuddy
- 参数（Arguments）：--acp
- 说明：
  - 单参数，适配 Alma 只有一个参数入口的情况。
  - 已本地验证 initialize 正常返回。

【可选】OpenCode（ACP）
- 命令（Command）：opencode（或绝对路径 ~/.opencode/bin/opencode）
- 参数（Arguments）：acp
- 前置：终端先执行 opencode auth login


四、本地验证命令（已实际跑通过）
1) 豆包（通过包装脚本）
printf '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":1,"clientCapabilities":{},"clientInfo":{"name":"","version":"0.1"}}}\n' \
| ~/.local/bin/doubao-acp-alma

预期：返回 JSON-RPC result，包含 agentInfo.name="doubao"，version="<your-version>"

2) WorkBuddy / CodeBuddy（官方 CLI）
printf '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":1,"clientCapabilities":{},"clientInfo":{"name":"Alma","version":"1.0.0"}}}\n' \
| ~/.local/bin/codebuddy --acp

预期：返回 JSON-RPC result，包含 protocolVersion=1 和 agentCapabilities


五、常见问题 / 排错
1) 报错：Use doubao acp serve to start ACP
   - 原因：参数只传了 acp 没传 serve，或参数被 Alma 合并/拆分异常。
   - 解决：用 ~/.local/bin/doubao-acp-alma（参数留空），或确保传 `--acp`。

2) 报错：Product name is required... clientInfo.name in initialize
   - 原因：ACP 客户端 initialize 里的 clientInfo.name 为空。
   - 解决：使用 doubao-acp-alma 包装脚本（自动补 name）。

3) 命令能启动但“看起来卡住”
   - 原因：ACP agent 是 stdio JSON-RPC 服务进程，等待客户端消息，属于正常。

4) WorkBuddy 报 401 Authentication required
   - 原因：CLI 未登录（桌面版登录不等于 CLI 登录）。
   - 处理：终端执行 `codebuddy`，然后输入 `/login` 完成登录。

5) WorkBuddy 报 429 超出频率限制
   - 原因：账号/模型的服务端频率或用量限制（不是 Alma 配置问题）。
   - 处理：等提示的重置时间，或切换其他模型继续使用。

6) Alma 找不到命令
   - 用绝对路径（本说明里的路径均为示例路径，请按 `which <命令>` 替换成自己的路径）。


六、相关文件（本机）
- 豆包 ACP 包装脚本：~/.local/bin/doubao-acp-alma
- WorkBuddy ACP 包装脚本（可选）：~/.local/bin/workbuddy-acp-alma
  （内部执行 ~/.local/bin/codebuddy --acp，当前 Alma 直接填 codebuddy + --acp 也可）
- 豆包 CLI：~/.local/bin/doubao
- CodeBuddy CLI：~/.local/bin/codebuddy
