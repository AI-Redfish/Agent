# 概述

OpenSky（上游写作 Opensky）是一个基于 MIT 许可证的开源桌面 Agent。你可以用语音或文字让它打开应用、指出按钮、点击、滚动或输入文字。它有 macOS、Windows 和 Linux 版本，但各平台的桌面控制能力不同。

**两种执行方式**

- **内置命令**：例如 `open downloads`。匹配后直接在本机执行，不需要账号、API Key 或语言模型。
- **模型请求**：例如“解释当前窗口里的报错”。OpenSky 根据需要把文字和截图交给选定模型。模型也可以提出点击、输入等操作，由 OpenSky 检查并执行。

本文以官方 `v0.9.19` 为准。


# 安装

从 [GitHub Releases](https://github.com/saadkamal/opensky/releases/latest) 下载对应平台的安装包。若要复现本文配置，可下载 [v0.9.19](https://github.com/saadkamal/opensky/releases/tag/v0.9.19)。

| 平台 | 安装与注意事项 |
| :-- | :-- |
| Windows | 运行 `-win-x64-Setup.exe`，或完整解压 ZIP 后运行 `Opensky.exe`。普通权限启动的 OpenSky 不能在管理员权限窗口中点击或输入。 |
| macOS | Apple Silicon 下载 `-mac-arm64.dmg`，将应用拖到「应用程序」。按需授权辅助功能、屏幕录制和麦克风。 |
| Linux | 下载 x64 AppImage 或 `tar.gz`。AppImage 需添加执行权限，再按 [Linux 指南](https://github.com/saadkamal/opensky/blob/v0.9.19/docs/linux.md) 安装桌面依赖。 |

**Linux 桌面差异**

- **X11** 需要 `xdotool`。**Omarchy / Hyprland** 需要额外的桌面工具，且只支持一块活动屏幕。
- **GNOME Wayland** 通过桌面门户申请屏幕与远程交互权限。`Ctrl + Space` 需改用 GNOME 自定义快捷键，或从托盘打开。
- **niri / Sway** 只有实验性的本地命令模式。它支持滚动、截图、打开和标注，不支持语音、键盘输入或模型请求。


# 快速上手

## 不接模型，先验证本地控制

1. 启动 OpenSky。在首次引导选择 AI 时，点 **Decide later**。
2. 按 `Ctrl + Space` 打开浮动输入栏，或从托盘／菜单栏选择 **Ask Opensky**。
3. 逐条输入下面的命令，每条按 Enter。第一条应显示临时标签，第二条应打开下载目录。

```text
label Hello
open downloads
```

## 接入模型，先观察再操作

1. 打开 **Settings → Your AI**，选择一个连接方式。
2. 打开一个不含敏感信息、且有「静音」按钮的窗口。将 **Settings → Voice → Language** 设为自动或中文，再输入 `指出静音按钮`。如果 OpenSky 能在本地确认这个按钮，就直接标注位置，不调用模型。
3. 需要中断时，点浮动栏或托盘里的 **Stop**。支持全局快捷键的平台也可按 `Esc` 停止当前任务。**Stop 不会撤销已执行的动作。**


# 模型与语音配置

| 连接方式 | 适用场景 | 数据与费用 |
| :-- | :-- | :-- |
| **Use ChatGPT** | 用已有 ChatGPT 账号快速上手 | 通过 Codex 登录，使用 ChatGPT 套餐额度。模型请求可发送文字和截图。 |
| **Keep it on this Mac / PC** | 希望语音和画面都留在本机 | macOS 和 Windows 一次下载约 1.9 GB 的 Qwen3-VL 2B 模型。下载后可离线运行，无 API 费用。 |
| **Use an API key** | 使用 OpenAI、Google Gemini、OpenRouter 等服务 | 由服务商计费。普通模型请求可发送文字和截图；开启 **Live conversation** 后，监听期间还会分享麦克风和选定屏幕。 |
| **Connect your own server** | 使用 Ollama、LM Studio 或兼容网关 | 请求发往你配置的地址。要分析截图并操作桌面，模型应支持图像输入和原生工具调用。 |

## Ollama 本地案例

先安装并启动 Ollama，再下载视觉模型：

```bash
ollama pull qwen3-vl:2b-instruct
```

在 **Settings → Your AI → Switch** 选 **Connect your own server**。填写 `http://localhost:11434/v1`，点 **Connect**，选择模型后点 **Continue**。打开测试窗口，再输入“当前窗口里显示了什么？”。

## 语音输入

macOS 和 Windows 内置 Whisper，默认在本机转录。**本地转录不等于全程离线**：如果连接云模型，文字和所需截图仍可能发往服务商。Linux 不内置 Whisper。若要在 Linux 本地转录，按 [本地运行指南](https://github.com/saadkamal/opensky/blob/v0.9.19/docs/local.md#add-voice-with-whisper) 配置语音服务，再检查 **Settings → Voice**。语音用于输入，回复仍显示为文字。


# 常用桌面命令

以下命令输入 OpenSky **浮动栏**，不是 PowerShell 或 Bash。具体能力取决于桌面环境。

| 命令 | 作用 |
| :-- | :-- |
| `open downloads` | 打开下载目录。 |
| `scroll down` / `scroll up 400` | 在指针所在位置滚动。 |
| `type Hello` | 在目标应用中输入 `Hello`。先用空白文本编辑器测试。 |
| `press primary+a` | 在 macOS 发送 `Command + A`，在 Windows 和 Linux 发送 `Ctrl + A`。 |
| `label Look here` | 在屏幕上显示临时标签。 |
| `screenshot` | 截图到剪贴板，替换原有内容。 |
| `show numbers` / `click 2` | 为活动窗口的控件编号，再选择对应控件。支持 macOS、Windows 和 100% 缩放的 X11。点击前检查确认预览。 |


# CLI 命令

CLI 与浮动栏分开。以下命令在安装好依赖的源码目录内运行，需要桌面图形会话。源码安装步骤见 [官方 README](https://github.com/saadkamal/opensky/blob/v0.9.19/README.md#build-from-source)，要求 Node.js 24。

```bash
npm run cli -- --help
npm run cli -- "open the downloads folder"
npm run cli -- --provider ollama "what is on screen?"
```

第一条查看帮助。第二条运行内置命令，不需要模型。第三条需要本机 Ollama 已运行并下载模型。CLI 只接收文字，不读取桌面应用保存的 API Key；`--json` 输出逐行 JSON 事件。

**CLI 与桌面应用的区别**：Windows 上，CLI 不执行需要人工审批的模型操作。X11 上，CLI 发给模型的截图可能包含所有显示器，而不只是当前屏幕。详见 [CLI 文档](https://github.com/saadkamal/opensky/blob/v0.9.19/docs/cli.md)。


# 权限与隐私

- **先在测试窗口试用。** OpenSky 会用当前桌面权限点击和输入。模型可能点错或被网页文字误导。涉及敏感操作时，在 **Settings → Ask before** 选择 **Every click and keystroke**，并逐项看预览。
- **别把本地转录当作屏幕隐私设置。** 云模型可收到截图；实时会话在监听期间还会分享音频与屏幕，即使你没有说话。先关闭敏感窗口，再开始；结束时点 **Stop**。
- **注意截图与日志。** `screenshot` 会覆盖剪贴板，剪贴板历史可能保留副本。CLI 的 `--json` 可能包含模型拟输入的原文，不要直接公开日志。


# 参考资料

- [官方 README（v0.9.19）](https://github.com/saadkamal/opensky/blob/v0.9.19/README.md)：安装、首次引导与模型连接。
- [本地命令](https://github.com/saadkamal/opensky/blob/v0.9.19/docs/commands.md)与[安全说明](https://github.com/saadkamal/opensky/blob/v0.9.19/SECURITY.md)：命令行为、审批规则和数据流向。
