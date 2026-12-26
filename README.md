# SubPilot

[中文说明](#中文说明)

SubPilot translates English subtitles into other languages with an AI
provider of your choice, using your own API key, or with a prepaid
balance and no API key (Subscription mode, in the window). It runs on
Windows as a window (`SubPilotGUI.exe`) and as a console program (`SubPilot.exe`).

Version 0.11 adds Subscription mode: sign in with your email and buy a pack
once, from USD 0.99 for about 3 films. It does not renew by itself. Feedback is
very welcome (see below).

## Download

Get the latest zip from [Releases](https://github.com/kengcn/SubPilot-releases/releases):

- **`SubPilot-<version>-windows-x64-ffmpeg.zip`**: subtitle files and
  video files. Includes FFmpeg (LGPL).
- **`SubPilot-<version>-windows-x64-standard.zip`**: smaller. Subtitle
  files work as is; for video files, add FFmpeg yourself.
- **`SubPilot-<version>-windows-x64-cli-free.zip`**: the command-line
  version alone, Free mode only. No window, no account, nothing to buy.
  Start `SubPilot.exe` and follow its own `QUICKSTART.txt`.

The release page lists the SHA-256 of each zip. To check a download in
PowerShell: `Get-FileHash .\SubPilot-0.11.0-windows-x64-ffmpeg.zip`

## You need

- Windows 10 or 11, 64-bit.
- For Free mode, an API key from Google Gemini, OpenAI, xAI Grok, DeepSeek or
  Anthropic Claude. The provider bills your key; some offer a free tier.

## Get started

For `cli-free`, read the `QUICKSTART.txt` in its zip instead.

1. Unzip the whole folder somewhere you can write to, for example
   `Documents\SubPilot`. Do not copy a program file on its own.
2. Double-click `SubPilotGUI.exe`. SubPilot is not code-signed yet, so
   Windows may show "Windows protected your PC": choose "More info",
   then "Run anyway".
3. Choose "Subtitle file" (or "Video file"), the source and output
   folders, your AI provider and the target language. Press
   "Find files", choose the file, "Preview", then "Start". The first
   time, SubPilot asks for your API key.
4. The translation is saved as `<file name>.<language>.srt`, by default
   in `data\outbox`, for example `Movie.zh-CN.srt`.

The window shows Chinese when Windows is set to show Chinese, English
otherwise. `QUICKSTART.txt` (English) and `QUICKSTART.zh-CN.txt`
(Chinese) in the zip cover video files, FFmpeg, stopping and resuming,
the command-line version and how your API key is stored. Please read
one first.

## What to expect

- Progress is saved as it goes. A task that was stopped or closed
  (for example a used-up quota or a rejected key) resumes without
  translating finished parts again, in the window or in `SubPilot.exe`.
- Per-minute rate limits are waited out automatically.
- A few lines the AI cannot translate are kept in English and listed
  at the end.
- A malformed entry in a subtitle file is skipped; the rest is
  translated and the skipped lines are listed at the end.
- In Free mode, subtitle text is sent to the AI provider you choose. In
  Subscription mode it goes to the SubPilot server, which passes it to
  an AI provider and stores the translation. Your API key is
  stored in the `data` folder next to the programs; do not share or
  upload that folder.
- When a task starts, SubPilot downloads its current model settings
  from the SubPilot server; nothing is sent with that request. If it
  fails, the last saved or built-in settings are used.

Known limitations of each version are in its release notes.

## Feedback

Please [open an issue](https://github.com/kengcn/SubPilot-releases/issues)
with:

- the version (`SubPilot.exe --version`) and which zip you used,
- window or command-line version, the AI provider and target language,
- what you did, what you expected and what happened,
- the result text or console output, and the `error-*.log` /
  `ai-issues-*.log` files from `data\logs` if there are any.

**Never include your API key.** The log files contain subtitle text;
check them before you attach them.

The SubPilot source code is not public.

---

## 中文说明

SubPilot 把英文字幕翻译成其他语言：可以使用你自己的 AI 服务 API key，也可以
使用预付余额、不需要 API key（订阅模式，仅限窗口版）。它在 Windows 上有窗口版（`SubPilotGUI.exe`）和命令行版（`SubPilot.exe`）。

0.11 版新增订阅模式：用邮箱登录后一次性购买，0.99 美元起（约 3 部影片），不自动续费。非常欢迎反馈（见下方"反馈"）。

### 下载

在 [Releases](https://github.com/kengcn/SubPilot-releases/releases) 下载最新的 zip：

- **`SubPilot-<版本>-windows-x64-ffmpeg.zip`**：可处理字幕文件和视频文件，
  已附带 FFmpeg（LGPL）。
- **`SubPilot-<版本>-windows-x64-standard.zip`**：体积较小。字幕文件可直接
  使用；处理视频文件需要自行放入 FFmpeg。
- **`SubPilot-<版本>-windows-x64-cli-free.zip`**：只有命令行版，只有免费模式。
  没有窗口、不需要账户、没有购买内容。启动 `SubPilot.exe`，按包内的
  `QUICKSTART.zh-CN.txt` 操作。

发布页列出了每个 zip 的 SHA-256。在 PowerShell 中核对下载文件：
`Get-FileHash .\SubPilot-0.11.0-windows-x64-ffmpeg.zip`

### 使用前准备

- Windows 10 或 11，64 位。
- 免费模式需要以下任一服务的 API key：Google Gemini、OpenAI、xAI Grok、DeepSeek 或
  Anthropic Claude。费用由服务商向你的 key 收取，部分服务有免费额度。

### 开始使用

`cli-free` 版请看包内的 `QUICKSTART.zh-CN.txt`，以下步骤只适用于另外两个版本。

1. 把整个文件夹解压到你有写入权限的位置，例如 `Documents\SubPilot`。不要只
   复制某个程序文件。
2. 双击 `SubPilotGUI.exe`。SubPilot 暂未做代码签名，Windows 可能提示"Windows
   已保护你的电脑"：点"更多信息"，再点"仍要运行"。
3. 选择"字幕文件"（或"视频文件"）、来源和输出文件夹、AI 服务和目标语言。
   点"查找文件"，选择文件，点"预览"，再点"开始"。第一次使用时会要求输入
   API key。
4. 译文保存为 `<文件名>.<语言>.srt`，默认在 `data\outbox`，例如
   `Movie.zh-CN.srt`。

Windows 显示语言为中文时窗口显示中文，否则显示英文。zip 中的
`QUICKSTART.zh-CN.txt`（中文）和 `QUICKSTART.txt`（英文）说明了视频文件、
FFmpeg、停止与续传、命令行版，以及 API key 的保存方式，请先阅读。

### 预期行为

- 进度随时保存。被停止或关闭的任务（例如额度用完、key 被拒绝）可以在窗口版
  或 `SubPilot.exe` 中续传，已完成的部分不会重新翻译。
- 遇到每分钟请求次数限制时会自动等待。
- AI 无法翻译的少数几行会保留英文，并在结束时列出。
- 字幕文件中格式错误的条目会被跳过，其余照常翻译，结束时列出所在行号。
- 免费模式下，字幕文本会发送给你选择的 AI 服务。订阅模式下，字幕文本会发送到
  SubPilot 服务器，由它转给 AI 服务，译文会保存在服务器上。API key 保存在程序旁边的 `data` 文件夹
  中；不要分享或上传这个文件夹。
- 每次开始任务时，SubPilot 会从 SubPilot 服务器下载当前的模型设置，这个请求
  不发送任何内容；下载失败时使用上次保存的或内置的设置。

各版本的已知限制见对应的发布说明。

### 反馈

请[提交 issue](https://github.com/kengcn/SubPilot-releases/issues)，中文或英文
均可，并附上：

- 版本（`SubPilot.exe --version`）和使用的 zip，
- 窗口版还是命令行版、AI 服务和目标语言，
- 你的操作、预期结果和实际结果，
- 结果文字或控制台输出，以及 `data\logs` 中的 `error-*.log` /
  `ai-issues-*.log`（如有）。

**切勿包含你的 API key。** 日志文件含有字幕文本，附上前请先检查。

SubPilot 源代码暂不公开。
