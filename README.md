# CloneTTS (On-Device Offline TTS Engine)

🌐 **[English](#english-version)** | **[简体中文](#简体中文版)** | 📋 **[功能更新 / Changes](CHANGELOG.md)**

---

## English Version

CloneTTS is an offline, native Text-to-Speech (TTS) engine for Android devices. It allows you to create custom reference voices and read books or long texts directly on your phone — no internet connection required. All local inference runs strictly on-device.

### Key Features

- **Offline Voice Cloning**: Record 1~3 seconds of speech to create a custom voice
- **PC Server & OpenAI-Compatible TTS** *(New in 0.8.0)*: Connect over LAN to our open-source companion PC servers — **[IndexTTS-Server](https://github.com/sipeter/IndexTTS-Server)** (pure C++ ONNX Runtime IndexTTS 1.5 with Windows desktop console) or **[AudioCpp-Desktop](https://github.com/sipeter/AudioCpp-Desktop)** (Windows desktop console for `audio.cpp`, running IndexTTS 2.5, CosyVoice 3, VoxCPM 2, Qwen3-TTS, M5-TTS) — or any OpenAI-compatible `/v1/audio/speech` backend, unlocking Japanese, Korean, and European languages with automatic fallback to local offline voices when away from Wi-Fi
- **NPU Hardware Acceleration** *(New in 0.7.0)*: On supported Qualcomm Snapdragon flagship devices (8 Gen 2 / 8 Gen 3 / 8 Elite / 8 Elite Gen 5), offload synthesis to the on-device NPU for ~2× speed and significantly lower heat
- **Enhanced Sentence Splitting** *(New in 0.7.0)*: Punctuation-graded pauses, dialogue quotes no longer split apart, mixed Chinese-English long phrases no longer chopped — benefits all devices
- **System TTS**: Registers as an Android system TTS engine, compatible with Legado, Moon+ Reader, etc.
- **HTTP API Server**: Built-in local HTTP server supporting GET and POST requests
- **Speed & Volume Control**: 0.5x–2.0x speech rate, 0%–200% volume
- **Pronunciation Correction**: Add powerful custom plain text or regex-based substitution rules
- **Voice Backup**: ZIP-based export/import with append or overwrite modes

### 📲 Download
- **Google Play**: [Get CloneTTS on Google Play](https://play.google.com/store/apps/details?id=com.sipeter.clonetts)
- **GitHub Releases (Android APK)**: Download the latest `.apk` (64-bit Android 7.0+) from the [Releases](https://github.com/sipeter/CloneTTS/releases) page.
- **Companion Open-Source PC Servers (Windows)**:
  - **[IndexTTS-Server](https://github.com/sipeter/IndexTTS-Server)** ([Releases](https://github.com/sipeter/IndexTTS-Server/releases)) — Pure C++ ONNX Runtime IndexTTS 1.5 server & desktop console (one-click model download, no reference transcript required).
  - **[AudioCpp-Desktop](https://github.com/sipeter/AudioCpp-Desktop)** ([Releases](https://github.com/sipeter/AudioCpp-Desktop/releases)) — Native Windows desktop console for `audio.cpp` (IndexTTS 2.5, CosyVoice 3, VoxCPM 2, Qwen3-TTS, M5-TTS, built-in ASR).
- **Guides (`docs/`)**:
  - [Beginner's Guide & FAQ](docs/CloneTTS%20Beginner's%20Guide%20%26%20FAQ.md)
  - [Reference Audio Guide](docs/CloneTTS%20Reference%20Audio%20Guide.md)
  - [PC & OpenAI-Compatible TTS Server Setup Guide (English)](docs/PC_and_OpenAI_Server_Setup_Guide_EN.md)
  - [PC 端与第三方 OpenAI 服务端接入指南（中文）](docs/PC端与第三方OpenAI服务端接入指南.md)
- **Note on Sideloading**: Some domestic Android systems or messaging apps may show generic security reminders when sideloading APKs outside local app stores or switching the default system TTS engine. CloneTTS runs locally offline with no ads or third-party analytics SDKs. If you prefer a store-verified installation experience, please install via Google Play.

### 1. Mandatory Setup: Battery Optimization & Background Execution
> **CRITICAL! MUST DO!**  
Before any operations, to prevent the system from killing the reading process when your screen is off, please follow the instructions on the **"Help & About"** tab:
1. Go to your phone's system settings and change this app's battery optimization policy to **"Unrestricted"** or **"Allow background activity"**.
2. In your phone's recent tasks (multitasking) view, swipe down on the app card or tap the lock icon to prevent it from being cleared (varies by device brand; some phones may not have this option).

### 2. Download & First Launch
1. **Download**: Navigate to the **Releases** page of this GitHub repository and download the latest `.apk` file.
2. **Installation**: Tap the downloaded APK to install. (Allow installation from unknown sources if prompted.)
3. **First Launch**: On the very first launch, the app extracts AI model data in the background. Please wait a few seconds.
4. **Performance Test**: Run the built-in performance benchmark after installation. If your **RTF > 1**, your device may not be powerful enough for smooth real-time synthesis. The panel also displays the current decoding backend (NPU / CPU) and thread allocation.

### 3. How to Clone & Add a Custom Voice
1. On the **"Voices"** tab, tap **"⋮ (More options)"** in the top right and select **"Add Voice"**.
2. **Provide Reference Audio**: Use the built-in **Studio Recording** for high-fidelity capture, or **Select External** to upload a local audio file (1~3 seconds, single clear sentence, no background noise).
3. **Reference Transcript**: Type the EXACT text spoken in your audio. (Must match perfectly — mismatches will severely degrade synthesis quality.)
4. **Compute Precision (num_steps)**: Default `2` is recommended for best speed. Set to `4` for higher quality at the cost of slower synthesis. Maximum is `8`; values above 8 do not improve quality further.
5. Tap **Save & Enable**. The new voice card appears in the list — tap it to make it the active voice.

### 4. Voice Management
- **Select & Activate Voice**: Tap a voice card to set it as the active default voice.
- **Custom Voice Alias**: Assign a unique name and Alias to your voices. The Alias serves as the critical binding key for external readers (like Legado) when performing **Role-Based TTS** via the HTTP API.
- **Edit Properties**: Tap the `⋮` menu on a card to modify the name, alias, and reference text. The system features real-time alias duplication checking.
- **Backup & Migration**: Supports bulk deletion and exporting/importing voices as `.zip` archive backups (with append/overwrite modes).

### 5. Advanced: Pronunciation Tuning & Performance Monitoring
In the **"Rules"** and **"Settings"** tabs, you can heavily customize your synthesis environment:
- **Custom Pronunciation Rules**: Add plain text or Regex-based substitution rules to fix mispronounced characters or specific names.
- **Sentence Split Regex**: Customize how the engine parses and slices long paragraphs into speakable sentences. Reset to defaults if misconfigured.
- **Model Management & NPU Mode**: View the current model in use and, on supported Qualcomm flagship devices, enable **NPU hardware acceleration** (~2× speed, lower heat). See the Beginner Guide in the `docs` folder for details.
- **Real-Time RTF Monitoring Console**: By enabling detailed logging in settings, you can monitor the precise **RTF (Real-Time Factor)** and inference latency for every single audio chunk directly within the app's waterfall log panel, eliminating any guesswork regarding your device's capabilities.

### 6. Reading Integration

**Mode 1: System TTS (Widest Compatibility)**
In your phone's Settings, search for **"TTS Settings"** (or Text-to-Speech Output) and set the preferred engine to **CloneTTS**. Then tap "Read Aloud" in any reader app (Legado, Moon+ Reader, etc.) — supports **variable speech rate**.

**Mode 2: HTTP API (For Power Users)**
Go to **"Settings"** tab and enable the **"Local HTTP API Service"**. Enter the displayed API address into your reader app's web-TTS configuration.

Two request methods are supported:
- **GET**: `http://127.0.0.1:8080/api/tts?text={{speakText}}&voice=voiceName`
- **POST**: Supports `application/x-www-form-urlencoded` and `application/json` formats for sending long texts

The `voice` parameter matches by voice name or alias.

For reader integration in v0.6.0 and later:
- Use `/api/legado/default` if you want one import rule that always follows the currently selected default voice.
- Use `/api/legado?voice=voiceAlias` to lock to a specific voice that won't change with the default.
- Use `/api/legado/multirole` if you want the multi-character reading flow added in v0.6.0. Configure voice tags / fixed roles first inside CloneTTS.
- For the full walkthrough, see the Beginner Guide in the `docs` folder.

### 7. Communication & Feedback
- **Project Homepage**: [https://github.com/sipeter/CloneTTS](https://github.com/sipeter/CloneTTS)
- **QQ Group**: `640190207`
- **Telegram Channel**: [CloneTTS_channel](https://t.me/CloneTTS_channel)
- **Telegram Group**: [CloneTTS](https://t.me/CloneTTS)

### 8. Disclaimer
CloneTTS is an on-device offline text-to-speech (TTS) and accessibility reading tool. All local reference audio processing and speech synthesis run strictly offline on your device; no voice data is collected, uploaded, or stored by this app. When you optionally configure a remote PC or third-party OpenAI-compatible / Azure TTS server, synthesis text is sent only to the server address you specify. **When creating custom reference voices, you may only use your own voice or audio with explicit legal authorization from the voice owner. Using this app for impersonation, fraud, deception, defamation, or any infringement of voice or privacy rights is strictly prohibited.** You are solely responsible for the lawful use and any required disclosure or labeling of generated audio.

### 9. Core Technology & Third-Party Acknowledgements
This project is made possible by the following open-source projects. We sincerely thank their authors and communities:
- **[sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx)**: Efficient on-device C++ inference pipeline architecture.
- **[ZipVoice](https://github.com/AnyVoiceAI/ZipVoice)**: Zero-shot voice cloning acoustic models.
- **[ONNX Runtime](https://github.com/microsoft/onnxruntime)**: High-performance cross-platform ML inference backend.
- **[Qualcomm AI Engine Direct SDK](https://www.qualcomm.com/developer/software/qualcomm-ai-engine-direct-sdk)**: On-device NPU hardware acceleration backend.
- **[NanoHTTPD](https://github.com/NanoHttpd/nanohttpd)**: Lightweight embedded HTTP server.
- *(For the complete list of third-party libraries and licenses, please refer to the Acknowledgements page within the App.)*

---

## 简体中文版

CloneTTS 是一款运行在安卓系统本地的离线文本转语音 (TTS) 原生引擎。支持通过简短清晰参考音频构建本地自定义朗读音色，并直接用于朗读书籍或长文本。本地推理全程在设备端完成，无需联网。

### 功能特色

- **离线音色克隆**：录制 1~3 秒人声即可生成专属音色
- **PC 服务端与通用 OpenAI TTS 接入** *（0.8.0 新增）*：支持局域网直连两套独立开源的配套 PC 服务端——**[IndexTTS-Server](https://github.com/sipeter/IndexTTS-Server)**（纯 C++ ONNX Runtime IndexTTS 1.5 与 Windows 桌面控制台）或 **[AudioCpp-Desktop](https://github.com/sipeter/AudioCpp-Desktop)**（`audio.cpp` 桌面控制台，支持 IndexTTS 2.5 / CosyVoice 3 / VoxCPM 2 / Qwen3-TTS / M5-TTS），以及任意兼容 OpenAI `/v1/audio/speech` 协议的本地或云端服务（同时支持日/韩/欧等多语种），离开局域网自动回退本地离线音色
- **NPU 硬件加速** *（0.7.0 新增）*：在受支持的高通骁龙旗舰机型（8 Gen 2 / 8 Gen 3 / 8 至尊版 / 8 至尊版 Gen 5）上，将合成运算卸载到端侧 NPU，速度约 2 倍、发热显著降低
- **分句自然度升级** *（0.7.0 新增）*：按标点分级停顿、对话引语不再被拆散、中英混排长句不再被切碎——所有机型均受益
- **系统级 TTS**：注册为安卓系统 TTS 引擎，兼容开源阅读、Moon+ 等阅读器
- **HTTP API 服务**：内置本地 HTTP 服务器，支持 GET 和 POST 请求
- **语速与音量调节**：0.5x ~ 2.0x 语速，0% ~ 200% 音量
- **发音纠错**：支持添加自定义的纯文本或强大的正则表达式替换规则
- **音色备份**：ZIP 格式导入/导出，支持追加或覆盖导入

### 📲 下载安装与文档指南
- **Google Play 商店**：[前往 Google Play 下载正式版](https://play.google.com/store/apps/details?id=com.sipeter.clonetts)
- **GitHub Releases（Android APK）**：前往本仓库 [Releases](https://github.com/sipeter/CloneTTS/releases) 页面下载最新版 `.apk`（仅支持 64 位 Android 7.0+）。
- **配套开源 PC 服务端（Windows）**：
  - **[IndexTTS-Server](https://github.com/sipeter/IndexTTS-Server)**（[Releases 下载页](https://github.com/sipeter/IndexTTS-Server/releases)）— 纯 C++ ONNX Runtime IndexTTS 1.5 服务端与桌面控制台（应用内一键下载模型、无需参考文本）。
  - **[AudioCpp-Desktop](https://github.com/sipeter/AudioCpp-Desktop)**（[Releases 下载页](https://github.com/sipeter/AudioCpp-Desktop/releases)）— `audio.cpp` 原生 Windows 桌面控制台（支持 IndexTTS 2.5 / CosyVoice 3 / VoxCPM 2 / Qwen3-TTS / M5-TTS 与内置 ASR）。
- **详细文档（`docs/`）**：
  - [新手上手指南与 FAQ](docs/CloneTTS%20Beginner's%20Guide%20%26%20FAQ.md)
  - [参考音频录制与选取指南](docs/CloneTTS%20Reference%20Audio%20Guide.md)
  - [PC 端与第三方 OpenAI 服务端接入指南（中文）](docs/PC端与第三方OpenAI服务端接入指南.md)
  - [PC & OpenAI-Compatible TTS Server Setup Guide (English)](docs/PC_and_OpenAI_Server_Setup_Guide_EN.md)
- **侧载安全提醒说明**：本软件正式发布于 Google Play 与 GitHub Releases，未上架国内商业应用商店，也未办理国内商业备案。部分国产安卓系统或社交应用在侧载安装或切换系统默认 TTS 引擎时，可能触发常规未备案侧载安全提醒（本软件纯本地离线运行，无广告、无第三方统计 SDK）。如介意此类提示，建议优先通过 Google Play 安装更新，或在专用阅读设备使用。

### 一、配置必读：电池优化与后台保活
> **非常重要！必做！**  
在开始一切操作前，为了防止手机在您听书息屏时中断朗读（被系统强杀后台），请务必在应用程序底部的 **“帮助说明”** 页面，参考卡片上的提示：
1. 前往手机系统设置，将本应用的电池优化策略改为 **“无限制”** 或 **“允许完全后台行为”**。
2. 在手机的多任务（最近任务）界面，下拉本应用的卡片或点击小锁图标，防止被一键清理掉（不同品牌操作方式略有不同，部分手机可能没有此功能）。

### 二、下载与初次体验
1. **下载与安装**：前往本 GitHub 的 **Releases** 页面下载最新版 `.apk` 并安装。
2. **首次启动**：第一次打开 App 时，系统会在后台解压模型数据，请耐心等待几秒钟。
3. **性能测试**：安装后请运行内置性能基准测试。若 **RTF > 1**，则表示手机可能无法流畅进行实时合成。测试面板还会显示当前的解码后端（NPU / CPU）与线程分配情况。

### 三、如何克隆并添加专属音色
1. 在最下方的 **“音色管理”** 页面中，点击右上角的 **“⋮ (更多选项)”**，选择 **“添加音色”**。
2. **提供参考声音**：使用 **录音室采音** 进行高保真采音，或通过 **外部选取** 上传本地音频（时长要求 1~3 秒，单句清晰的无背景音人声）。
3. **填写发音参考文本**：**一字不差**地填写刚刚录制或上传声音里的纯文本。（文字必须完全匹配，否则发出的声音质量会大幅下降）。
4. **算力精度 (num_steps)**：推荐保留默认的 `2` 步以获得最佳速度体验。如果您追求更高音质，可改为 `4`，但合成速度会相应变慢。最大值为 `8`，超过 8 不会有进一步的音质提升。
5. 点击底部 **保存并启用** 即可。之后在"音色管理"列表点击该卡片即可激活它。

### 四、音色管理
- **选择与激活音色**：点击音色卡片即可选中为当前默认音色。
- **自定义音色代号 (Alias)**：支持为音色设定专属的名称与唯一代号 (Alias)。该代号是开源阅读软件（如 Legado）通过 HTTP API 进行**“分角色听书”**精准调用的核心键值。
- **编辑属性**：点击卡片右侧的 `⋮` 菜单可随时修改名字、代号及发音参考文本。系统会自动执行代号重名校验防护。
- **备份与迁移**：支持通过 `⋮` 菜单进行音色的批量删除与 `.zip` 格式打包导出。导入时可智能选择“追加”或“覆盖”模式。

### 五、高级进阶：发音纠错与性能监控
在底部 **"发音规则"** 与 **"高级设置"** 栏中，您可以对合成体验进行底层的专业级干预：
- **添加发音正则替换**：在 "发音规则" 界面，您可以针对特定的错误多音字添加文本或正则规则替换（例如遇到特定人名强制拼音纠错）。
- **高阶断句正则配置**：这个选项决定了引擎切分小说长句时的停顿界限。配置紊乱时可点击"恢复系统默认"一键重置。
- **模型管理与 NPU 模式**：查看当前模型，并在受支持的高通旗舰机型上开启 **NPU 硬件加速**（速度约 2 倍、发热更低）。详见 `docs` 目录中的新手指南。
- **实时 RTF 监控瀑布台**：在高级设置开启详细日志后，前端界面直通底层协程，您可直观捕捉并在页面底端查看每一句生成的 **RTF（实时推理速率）**和算力耗时，彻底终结盲盒合成！

### 六、如何接管朗读

**模式 1：接管系统 TTS（兼容性最广）**
在手机的"设置"中，搜索 **"TTS 设置"**（或文字转语音输出），将默认引擎改为 **CloneTTS**。随后在"开源阅读"等应用中点击"朗读"即可生效，支持**无级调速**体验。

**模式 2：HTTP API 模式（适合高级用户）**
切换到 **"高级设置"** 界面并打开首行的 **"本地 HTTP API 服务"**。将显示的接口地址填入外部阅读软件（如 Legado）的网络发音设置中即可。

支持两种请求方式：
- **GET 请求**：`http://127.0.0.1:8080/api/tts?text={{speakText}}&voice=音色名`
- **POST 请求**：支持 `application/x-www-form-urlencoded` 和 `application/json` 两种格式，可发送超长文本

`voice` 参数支持音色名称或音色代号 (Alias) 匹配。

对于 0.6.0 及之后版本的阅读器集成：
- 如果您只想导入一条规则并始终跟随当前默认音色，请使用 `/api/legado/default`
- 如果您想固定某一个指定音色、不随默认变化，请使用 `/api/legado?voice=音色代号`
- 如果您想使用 0.6.0 新加入的多角色朗读，请先在 CloneTTS 里配置角色标签 / 固定角色，再使用 `/api/legado/multirole`
- 更完整的上手说明请查看 `docs` 目录中的新手指南

### 七、交流与反馈
- **项目主页**：[https://github.com/sipeter/CloneTTS](https://github.com/sipeter/CloneTTS)
- **官方 QQ 交流群**：`640190207`
- **Telegram 频道**：[CloneTTS_channel](https://t.me/CloneTTS_channel)
- **Telegram 交流群**：[CloneTTS](https://t.me/CloneTTS)

### 八、免责声明
CloneTTS 是一款纯本地离线运行的文本转语音（TTS）朗读与无障碍辅助工具，所有本地参考音频处理与语音合成均在用户设备端完成，不收集、上传或存储任何用户语音数据。当您主动配置远程 PC 或第三方 OpenAI 兼容 / Azure 服务端时，仅将待朗读文本发送至您自行填写的服务器地址。**添加自定义参考音频时，仅限使用本人声音或已获权利人明确合法授权的音频素材；严禁用于冒充他人、电信诈骗、诽谤误导或侵犯他人声音权与隐私等任何违法违规用途。** 用户应依法对所生成音频的使用范围及必要的显著标识义务承担全部责任，因违规使用产生的一切法律后果由用户自行承担。

### 九、核心技术与第三方组件致谢 (Acknowledgements)
本项目的实现离不开以下优秀的开源项目，在此致以诚挚的感谢：
- **[sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx)**: 提供了高效的端侧 C++ 推理流水线架构。
- **[ZipVoice](https://github.com/AnyVoiceAI/ZipVoice)**: 提供了零样本音色克隆的声学模型。
- **[ONNX Runtime](https://github.com/microsoft/onnxruntime)**: 提供了跨平台的高性能推理引擎。
- **[Qualcomm AI Engine Direct SDK](https://www.qualcomm.com/developer/software/qualcomm-ai-engine-direct-sdk)**: 提供了端侧 NPU 硬件加速后端。
- **[NanoHTTPD](https://github.com/NanoHttpd/nanohttpd)**: 提供了轻量级的嵌入式 HTTP 服务器。
- *(完整的第三方开源许可协议与组件清单，请详查 App 内的致谢页面)*
