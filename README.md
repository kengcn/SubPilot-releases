# SubPilot

[中文说明](#中文说明)

SubPilot translates subtitles into 20 languages with an AI provider of your
choice, using your own API key, or with a prepaid balance and no API key
(Subscription mode). It can also translate English subtitles free on your own
computer, without a key or an account (experimental). It runs on Windows and opens in your browser. The
page comes from the program on your own computer; it is not a website.

The page is in English, Japanese, Simplified Chinese and Traditional Chinese.
In Subscription mode you sign in with your email and buy a pack once, from
USD 0.99 for about 3 films. It does not renew by itself. Feedback is very
welcome (see below).

## Download

Get the latest zip from [Releases](https://github.com/kengcn/SubPilot-releases/releases):

- **`SubPilot-<version>-windows-x64-ffmpeg.zip`**: subtitle files and
  video files. Includes FFmpeg (LGPL).
- **`SubPilot-<version>-windows-x64-standard.zip`**: smaller. Subtitle
  files work as is; for video files, add FFmpeg yourself.
- **`SubPilot-<version>-windows-x64-free.zip`**: your own API key, or
  free on your computer. No account, nothing to buy. For video files, add FFmpeg yourself.

The release page lists the SHA-256 of each zip. To check a download in
PowerShell: `Get-FileHash .\SubPilot-0.14.0-windows-x64-ffmpeg.zip`

## You need

- Windows 10 or 11, 64-bit, with a browser such as Edge, Chrome or Firefox.
- To translate on this computer: nothing else. SubPilot asks before it
  downloads the language files (about 47 MB the first time).
- To use your own key: an API key from Google Gemini, OpenAI, xAI Grok, DeepSeek or
  Anthropic Claude. The provider bills your key; some offer a free tier.

## Get started

1. Unzip the whole folder somewhere you can write to, for example
   `Documents\SubPilot`. Do not copy the program file on its own.
2. Double-click `SubPilot.exe`. SubPilot is not code-signed yet, so
   Windows may show "Windows protected your PC": choose "More info",
   then "Run anyway". The page opens in your browser.
3. Drop a subtitle file on the page, or press "Choose a video". Choose the
   way to translate and the language. Press "Start
   translating".
4. The translation is saved as `<file name>.<language>.srt`, by default
   in `data\outbox`, for example `Movie.zh-CN.srt`.

SubPilot never asks for your API key or a sign-in code in the page. A small
window of its own opens for them.

`QUICKSTART.txt` (English) and `QUICKSTART.zh-CN.txt` (Chinese) in the zip
cover video files, FFmpeg, stopping and continuing, older versions and how
your API key is stored. Please read one first.

## What to expect

- Progress is saved as it goes. A task that was stopped or closed
  (for example a used-up quota or a rejected key) continues without
  translating finished parts again. Closing the page does not stop it.
- Per-minute rate limits are waited out automatically.
- A few lines the AI cannot translate are left untranslated and listed
  at the end.
- A malformed entry in a subtitle file is skipped; the rest is
  translated and the skipped lines are listed at the end.
- Translating on this computer uses TinyTranslate, a small open-source model.
  It works only from English, and the quality is not guaranteed: in our trial
  about one line in six was clearly wrong. Nothing is sent anywhere.
- Subtitle files may be in another language than English when an AI service
  translates; English is tested the most. From a video SubPilot takes only
  English subtitles.
- With your own key, subtitle text is sent to the AI provider you choose. In
  Subscription mode it goes to the SubPilot server, which passes it to
  an AI provider and stores the translation. Your API key and
  sign-in are stored in the `data` folder next to the program, protected by
  Windows for your Windows account; still, do not share or upload that folder.
- When a task with your own key starts, SubPilot downloads its current model
  settings from the SubPilot server; nothing is sent with that request. If it
  fails, the last saved or built-in settings are used.

Known limitations of each version are in its release notes.

## Feedback

Please [open an issue](https://github.com/kengcn/SubPilot-releases/issues)
with:

- the version (at the bottom of "Settings") and which zip you used,
- your browser, the AI service and the target language,
- what you did, what you expected and what happened,
- the text under "Details", and the `error-*.log` /
  `ai-issues-*.log` files from `data\logs` if there are any.

**Never include your API key.** The log files contain subtitle text;
check them before you attach them.

The SubPilot source code is not public.

---

## 中文说明

SubPilot 把字幕翻译成 20 种语言：可以用你自己的 AI 服务 API key，也可以用预付余额、
不需要 API key（订购模式）。英文字幕还可以在自己电脑上免费翻译，不用 key，也不用账户
（实验版）。它在 Windows 上运行，在浏览器里使用；页面来自你自己电脑上的
程序，不是网站。

页面有英文、日文、简体中文和繁体中文。订购模式用邮箱登录后一次性购买，0.99 美元起
（约 3 部影片），不自动续费。非常欢迎反馈（见下方"反馈"）。

### 下载

在 [Releases](https://github.com/kengcn/SubPilot-releases/releases) 下载最新的 zip：

- **`SubPilot-<版本>-windows-x64-ffmpeg.zip`**：可处理字幕文件和视频文件，
  已附带 FFmpeg（LGPL）。
- **`SubPilot-<版本>-windows-x64-standard.zip`**：体积较小。字幕文件可直接
  使用；处理视频文件需要自行放入 FFmpeg。
- **`SubPilot-<版本>-windows-x64-free.zip`**：用自己的 API key，或在本机免费翻译。不需要账户，
  没有购买内容。处理视频文件需要自行放入 FFmpeg。

发布页列出了每个 zip 的 SHA-256。在 PowerShell 中核对下载文件：
`Get-FileHash .\SubPilot-0.14.0-windows-x64-ffmpeg.zip`

### 使用前准备

- Windows 10 或 11，64 位，以及 Edge、Chrome 或 Firefox 等浏览器。
- 本机翻译不需要别的准备。第一次使用时，SubPilot 会先问你，再下载语言文件（约 47 MB）。
- 用自己的 key 时，需要以下任一服务的 API key：Google Gemini、OpenAI、xAI Grok、DeepSeek 或
  Anthropic Claude。费用由服务商向你的 key 收取，部分服务有免费额度。

### 开始使用

1. 把整个文件夹解压到你有写入权限的位置，例如 `Documents\SubPilot`。不要只
   复制程序文件。
2. 双击 `SubPilot.exe`。SubPilot 暂未做代码签名，Windows 可能提示"Windows
   已保护你的电脑"：点"更多信息"，再点"仍要运行"。页面会在浏览器里打开。
3. 把字幕文件拖到页面上，或点"选择视频"。选择翻译方式和语言，
   再点"开始翻译"。
4. 译文保存为 `<文件名>.<语言>.srt`，默认在 `data\outbox`，例如
   `Movie.zh-CN.srt`。

SubPilot 不会在网页里要 API key 或验证码，只会弹出一个小窗口让你输入。

zip 中的 `QUICKSTART.zh-CN.txt`（中文）和 `QUICKSTART.txt`（英文）说明了视频文件、
FFmpeg、停止与继续、以前的版本，以及 API key 的保存方式，请先阅读。

### 预期行为

- 进度随时保存。被停止或关闭的任务（例如额度用完、key 被拒绝）可以接着翻译，
  已完成的部分不会重新翻译。关掉页面不会停止翻译。
- 遇到每分钟请求次数限制时会自动等待。
- AI 无法翻译的少数几行会保留原文，并在结束时列出。
- 字幕文件中格式错误的条目会被跳过，其余照常翻译，结束时列出所在行号。
- 本机翻译用的是开源小模型 TinyTranslate，只能翻译英文字幕，不保证质量：我们试翻时，大约
  六分之一的句子意思明显不对。字幕不会上传。
- 由 AI 服务翻译时，字幕文件也可以是英文以外的语言，但英文测试得最多。从视频里只读取
  英文字幕。
- 用自己的 key 时，字幕文本会发送给你选择的 AI 服务。订购模式下，字幕文本会发送到
  SubPilot 服务器，由它转给 AI 服务，译文会保存在服务器上。API key 和登录信息
  保存在程序旁边的 `data` 文件夹中，由 Windows 按你的 Windows 账户加密；仍请不要分享或上传
  这个文件夹。
- 每次用自己的 key 开始任务时，SubPilot 会从 SubPilot 服务器下载当前的模型设置，这个请求
  不发送任何内容；下载失败时使用上次保存的或内置的设置。

各版本的已知限制见对应的发布说明。

### 反馈

请[提交 issue](https://github.com/kengcn/SubPilot-releases/issues)，中文或英文
均可，并附上：

- 版本（在"设置"最下面）和使用的 zip，
- 浏览器、AI 服务和目标语言，
- 你的操作、预期结果和实际结果，
- "显示详细记录"里的文字，以及 `data\logs` 中的 `error-*.log` /
  `ai-issues-*.log`（如有）。

**切勿包含你的 API key。** 日志文件含有字幕文本，附上前请先检查。

SubPilot 源代码暂不公开。
