# CloneTTS 新手使用指南与常见问题 (FAQ)
# CloneTTS Beginner's Guide & FAQ

🌐 **Language / 语言**: [English](#english) | [简体中文](#简体中文)

---

<a name="english"></a>

# English

> 📅 **Last revised: 2026-12-06** (Updated for CloneTTS 0.9.0 · Bottom-bar-free Voice Hall / Native 24 kHz reference audio / On-device neural polyphone engine / Dedicated speed-test & live RTF capsule / 4-group Settings / Qualcomm NPU & V81 2-bucket loading / 3 Remote Sources including Azure Speech / Play Asset Delivery)

Welcome to **CloneTTS**! CloneTTS is a native Android offline Text-to-Speech (TTS) engine and custom voice manager that runs completely locally on your phone — and also supports connecting to remote PC servers, OpenAI-compatible backends, and Microsoft Azure Speech. Provide just a few seconds of your own or authorized clean speech to build a custom offline reading voice and integrate seamlessly with reading apps such as **Legado** or any Android System TTS reader.

---

## Part 1: Installation, Delivery & Background Persistence

### 1. Download, Delivery & System Requirements
- **System requirements**: 64-bit Android 7.0+ devices only (`arm64-v8a` / `x86_64`, Android 15+ 16 KB page-size compliant).
- **Google Play (Play Asset Delivery)**: Starting from **0.9.0**, the Google Play release packages the offline voice model in an independent **Play Asset Pack**, so future app updates do not need to re-download the full offline model — saving significant update bandwidth.
- **GitHub Releases (Standalone APK)**: The standalone `.apk` on GitHub Releases remains fully bundled and ready to use completely offline as a single file.
- **First launch**: On first open, CloneTTS unpacks and initializes its built-in standard speech engine (taking a few seconds). The top bar shows your real active backend badge — **`[NPU]`** or **`[CPU]`** — right next to the title.

### 2. Battery Optimization & Background Keep-Alive (Required!)
To prevent Android power-saving policies from terminating speech synthesis or stopping the local HTTP server when the screen is off, complete both steps:
- **Disable battery restrictions**: Open **Settings (top-left `☰`) → Help & About → Battery Optimization & Keep-Alive**, or go to Android Settings → Apps → CloneTTS and set battery usage to **"Unrestricted"** / **"Allow background activity"**.
- **Lock in Recents**: Lock CloneTTS in your phone's recent apps screen (usually by swiping down on the card or tapping the lock icon; varies by manufacturer).

---

## Part 2: Clean Voice Hall & Tap-to-Preview

CloneTTS 0.9.0 adopts a **zero-bottom-bar, zero-floating-button** clean layout so the home screen focuses purely on browsing, organizing, and previewing your voices:

- **Minimal Top Bar**:
  - Top-left **`☰`**: Opens the unified **4-group Settings Center**.
  - **`[NPU]` / `[CPU]` backend capsule** next to the title: Shows the real active inference backend; tap it to jump straight to **Model & Hardware Acceleration**.
  - Top-right **`🔍`**: Global quick search across all local groups and remote sources.
  - Top-right **`⋮`**: Add Local Voice, Add Remote Service, Full Backup / Voice Pack Import & Export, Batch Management, Group Management, and Clear Audio Cache.
- **Capsule Group Strip**: Horizontal pill tabs switch between local voice groups (default and custom groups) and remote sources (with a green/gray dot indicating live online status). Long-press a local voice card to drag and reorder.
- **Tap-to-Preview + Floating Live RTF Capsule**:
  - Tap the circular **`▶`** button on any voice card to preview immediately (automatically detects Chinese/English voices and forces real inference with caching bypassed). While playing, the card's left icon turns into animated equalizer bars.
  - A frosted **live RTF capsule** floats up at the bottom displaying the voice name, active backend (`NPU` / `CPU` / remote source), **real `RTF`**, and **synthesis duration** (e.g., `Huilan · NPU · RTF 0.27x · 0.9s`), then automatically hides a few seconds after playback ends.

---

## Part 3: Creating a Custom Voice (Native 24 kHz)

Tap **`⋮` → "Add Local Voice"** on the Voice Hall screen:

1. **Provide Reference Audio (3–8 seconds ideal, 30s hard limit)**:
   - **Import external file**: Supports WAV, MP3, M4A, FLAC, and OGG. In 0.9.0, the reference pipeline runs at **native 24 kHz** — 24 kHz studio clips pass through losslessly without resampling, 44.1 / 48 kHz clips undergo clean anti-aliased windowed Sinc downsampling, and loudness uses **upward-only RMS 0.10** (never compressing normal-volume recordings).
   - **Sample-rate indicator**: The Add/Edit Voice screen displays the clip's exact sample rate and format specs so you can verify audio quality at a glance.
   - **Built-in Studio Recording**: Record 3–6 seconds of calm, dry speech in a low-reverb environment (walk-in closet, quiet car) with instant playback and re-recording.
   - **Manual Waveform Trimming**: Forced auto-truncation is removed. When importing audio longer than **6 seconds**, the screen offers a waveform trimming suggestion (3–6 seconds ideal). Drag start/end handles to isolate a clean sentence, preview the slice, or restore the full clip anytime.
2. **Advanced Audio Processing (Collapsed & Off by Default)**:
   - **Leave clean original recordings unprocessed** (both denoising and silence trimming default to off).
   - Expand **"Advanced Audio Processing (Optional)"** only when your clip has noticeable background noise or long blank margins to enable **24 kHz RNNoise denoising** or **VAD silence trimming**.
3. **Reference Transcript (Critical)**:
   - Type the **exact words** spoken in your reference clip. The app automatically detects Chinese (`zh-CN`) or English (`en-US`) from the transcript (and you can toggle language manually in Edit Voice).
4. **Inference Steps (`num_steps`)**:
   - Default **`4`** offers the best balance of naturalness and speed; flagship devices or NPU mode can experiment with higher values if desired.

For detailed recording and preparation tips, see the *CloneTTS Reference Audio Guide* in the same `docs/` folder.

---

## Part 4: Unified Settings Center (4 Groups)

Tap **`☰`** at the top left of the Voice Hall to access the streamlined **4-group Settings Center**:

### 1. System Integration & Reading Preferences
- **System Default TTS Card**: Automatically detects whether CloneTTS is set as Android's default TTS engine with a one-tap shortcut to System TTS Settings. If Android's system speech-rate slider is not at `100%`, a clear warning appears with a one-tap toggle to **"Ignore System Speech Rate Slider"** so speeds never stack unpredictably.
- **Global Speed, Volume & Pause Rhythm**: Global speed slider (with one-tap reset to `1.0x`), master volume gain (up to `200%`, combinable with per-voice gain), and three-level pause rhythm selector (**Compact / Natural / Relaxed**).
- **On-Device Neural Polyphone Engine + Replacement Rules**: 0.9.0 ships with a rebuilt speech frontend and an on-device Chinese neural polyphone engine that runs automatically out of the box (significantly improving polyphone accuracy, dash pauses, and mixed Chinese-English flow). For custom novel character names or special terms, you can still add plain-text or regex substitution rules and import/export rule packs.

### 2. Engine Acceleration & Speed Test
- **Model & Hardware Acceleration**: Inspect the built-in standard model (with ~15% faster CPU decoding in 0.9.0) and manage **Qualcomm NPU hardware acceleration** on supported flagships (see Part 5).
- **Custom Audition & Performance Benchmark (Dedicated Screen)**: A standalone speed-test workspace whose top dashboard highlights live **`RTF`**, active backend, **first-chunk latency**, **total synthesis time**, and **audio duration**. Pick voices grouped by local groups or remote sources, load one-tap Chinese polyphone or English test sentences, force real uncached inference on every tap, and expand the collapsible live log & per-chunk RTF breakdown.
- **Export Diagnostic Logs**: One-tap log packaging and sharing entry for easy troubleshooting and bug reports.

### 3. External Integration · Local Interface
- Controls the built-in **Local HTTP API Service** with live port-listening status sync (automatic fallback notice if a port conflicts), custom port configuration, one-tap URL copy for Legado and other readers, and a full endpoint reference page (see Part 6).

### 4. Data Backup & Appearance
- **Full Backup & Voice Packs**: Export/restore a complete `.zip` backup of voices, rules, and app settings, or export/import standalone voice packs (append or overwrite). **Security safeguard in 0.9.0**: Full backup exports **automatically strip all remote API keys** so personal credentials are never leaked in backup files (simply re-enter your key after restoring on a new device).
- **Appearance & Language**: Switch between **Follow System / Light / Dark** themes, toggle Android 12+ Material You dynamic wallpaper color (off by default), and switch UI language between English and Chinese.
- **Help & About**: Direct links to battery keep-alive instructions, online guides, and acknowledgements.

---

## Part 5: Qualcomm NPU Acceleration & Three Remote Sources

### 1. On-Device Qualcomm NPU Hardware Acceleration
Supported on devices powered by flagship Qualcomm Snapdragon platforms (**Snapdragon 8 Gen 2 / 8 Gen 3 / 8 Elite / 8 Elite Gen 5**). Open **Settings → Model & Hardware Acceleration** — if your SoC is supported, the **NPU Mode** card appears automatically:
- **~2× faster synthesis** with noticeably lower heat and power consumption, while preserving **identical audio quality** to CPU mode.
- Obtain the matching architecture package via **in-app online download** or **local `.bin` import**; the app verifies both SoC architecture and file SHA-256 hash automatically.
- **Snapdragon 8 Elite Gen 5 (SM8850 / V81) 2-Bucket On-Demand Loading (New in 0.9.0)**: On V81 devices, NPU initialization now uses **2-bucket on-demand loading**, eliminating the >10-second load timeout and preventing ANR freezes when tapping the screen during startup. Existing users who already downloaded the V81 model do **not** need to re-download it.
- **Three-tier automatic fallback**: Unsupported devices stay on CPU; failed NPU init falls back cleanly to CPU; extra-long paragraphs exceeding NPU bucket limits fall back to CPU for that single segment without interrupting playback. Keep reference audio within **3–8 seconds** to minimize fallback.
- **Smart CPU threading**: With NPU active, the engine automatically optimizes auxiliary CPU threads for cooler operation.

### 2. Three Remote TTS Sources (IndexTTS / OpenAI / New Azure Speech)
Tap **`⋮` → "Add Remote Service"** from the Voice Hall to connect remote TTS providers. All remote sources appear as dedicated pill tabs with live status dots, support tap-to-preview, live RTF capsules, System TTS / HTTP playback, and **automatic fallback to local offline voices** when away from Wi-Fi:

1. **IndexTTS-Server (Companion Open-Source PC Server)**: Connect over LAN to [IndexTTS-Server](https://github.com/sipeter/IndexTTS-Server) (IndexTTS 1.5, zero reference transcript required) with health check, automatic voice sync, and uploading reference audio straight from your phone.
2. **Generic OpenAI-Compatible TTS (`POST /v1/audio/speech`)**: Connect any local or cloud OpenAI-compatible TTS backend — such as [AudioCpp-Desktop](https://github.com/sipeter/AudioCpp-Desktop) running IndexTTS 2.5, CosyVoice 3, VoxCPM 2, Qwen3-TTS, or M5-TTS, as well as vLLM-Omni or cloud endpoints — with URL normalization, `/v1/audio/voices` sync, Bearer auth, custom `model`, optional `instructions`, and WAV/MP3 decoding.
3. **Microsoft Azure Speech (New in 0.9.0 · BYOK Direct HTTPS)**: Connect directly to Microsoft Azure Speech using **your own subscription key** over pure HTTPS REST (no closed-source SDK bundled). Features quick region presets, Neural voice list sync & language filtering, 24 kHz WAV/MP3 output, native speech-rate control, and automatic long-text chunking to avoid rate limits.

> 🔒 **Privacy Note**: When you export a Full Backup in 0.9.0, all remote API / subscription keys (OpenAI Bearer tokens, Azure Speech keys, etc.) are **automatically cleared** from the exported `.zip` archive.

For PC server and OpenAI setup walkthroughs, see *PC & OpenAI-Compatible TTS Server Setup Guide (English)* in `docs/`.

---

## Part 6: Integrating with Reading Apps

### Mode 1: System Default TTS (Simplest & Widest Compatibility)
1. Open **Settings → System Integration & Reading Preferences → System Default TTS Card** and jump to Android TTS settings.
2. Select **CloneTTS** as the preferred engine.
3. Start Read Aloud in any compatible reading app or accessibility service.
- *Tip*: Android's System TTS interface does not pre-buffer upcoming paragraphs. If your device has noticeable gaps between paragraphs, use **Mode 2 (Local HTTP API)** below.

### Mode 2: External Integration · Local HTTP Interface (Recommended for Legado)
Enables seamless pre-buffered audiobook playback with zero inter-paragraph waiting:
1. Open **Settings → External Integration · Local Interface** and enable **Local HTTP Service** (default port `8080`, customizable).
2. Tap to copy the import URL and paste it into Legado (**Read Aloud Engine → Import from URL**):
   - **Default voice route (Recommended)**: `http://127.0.0.1:8080/api/legado/default` — always follows whichever default voice is currently active in CloneTTS (no re-import needed when switching voices).
   - **All voices route**: `http://127.0.0.1:8080/api/legado/all` — exports all available voices as individual entries.
   - **Locked single-voice route**: `http://127.0.0.1:8080/api/legado?voice={voiceAlias}` — permanently binds to one specific voice.
3. *API compatibility*: Standard external HTTP endpoints (such as `GET`/`POST /api/tts` and third-party reader/script integrations) remain fully supported, with default requests always following the currently active voice cleanly.

---

## Part 7: Frequently Asked Questions (FAQ)

**Q1: How do I know if my phone is fast enough for smooth real-time reading?**
A1: Open **Settings → Custom Audition & Performance Benchmark** and run a test. Look at the **`RTF`** value (synthesis time ÷ audio duration). **`RTF < 1.0`** means synthesis is faster than playback (lower is faster and cooler). If `RTF > 1.0`, shorten your reference audio to 3–5 seconds, keep `num_steps` at `4` (or `2`), use Legado HTTP pre-buffering, or enable NPU acceleration on supported Snapdragon flagships.

**Q2: Playback stops when the screen turns off — why?**
A2: Android's battery optimizer killed the background process or froze the local HTTP service. Make sure you completed both steps in Part 1: set battery optimization to **Unrestricted** and **lock CloneTTS in Recents**.

**Q3: Reading speed in System TTS mode feels inconsistent with the speed set in CloneTTS.**
A3: Android's system TTS speed slider stacks on top of CloneTTS's own speed setting. Go to **Settings → System Integration & Reading Preferences** and enable **"Ignore System Speech Rate Slider"** so CloneTTS controls speed cleanly.

**Q4: Why does my cloned voice sound noisy, muffled, or mispronounce a character?**
A4: Most quality issues come from reverb/music in the reference clip or a mismatch between the clip and reference text. Use a clean 3–6 second **24 kHz** dry clip, check the sample-rate indicator, transcribe word-for-word, and **keep denoising off for clean source audio**. For rare novel names or custom pronunciations not covered by the built-in neural polyphone engine, add a rule under **Settings → Pronunciation Dictionary & Replacement Rules**.

**Q5: Why don't I see the "NPU Mode" card, or why did V81 take a moment on first start?**
A5: NPU mode is available only on supported Qualcomm Snapdragon flagships (8 Gen 2 / 8 Gen 3 / 8 Elite / 8 Elite Gen 5). If the card is absent, your chipset is not supported yet — continue using the built-in CPU engine (0.9.0 includes ~15% faster CPU decoding and the neural polyphone engine for all devices). On **Snapdragon 8 Elite Gen 5 (V81)**, 0.9.0 uses **2-bucket on-demand loading** to prevent timeouts and UI freezes, and reuses any previously downloaded V81 package automatically.

**Q6: Why were my Azure / OpenAI API keys empty after restoring a Full Backup?**
A6: This is an intentional security protection introduced in 0.9.0. Full backup exports automatically strip all remote API keys so your private credentials are never exposed if a backup `.zip` is shared or stored in the cloud. Simply re-enter your keys in the remote source settings after restoring.

**Q7: The Local HTTP Service toggle snaps back to off — how do I fix it?**
A7: Another app is using that port or notification/foreground-service permission is denied. Tap the port number to switch to another free port (e.g., `8081` or `18080`), grant notification permission, and toggle it back on.

**Q8: How do I export logs when reporting an issue?**
A8: Go to **Settings → Engine Acceleration & Speed Test → Export Diagnostic Logs** to package and share logs with one tap. Please include your phone model, CloneTTS version, backend (`NPU` / `CPU` / remote source), and integration mode (System TTS / Legado HTTP).

**Q9: Why do some domestic Android phones or messaging apps show a security reminder when sideloading the APK or switching the system TTS engine?**
A9: CloneTTS is officially distributed via **Google Play** and **GitHub Releases** and is not listed on domestic commercial app stores. Some domestic Android ROMs and social apps trigger generic security alerts for non-store sideloaded apps that register as a system TTS engine or request microphone access. CloneTTS runs locally offline with no ads and no third-party analytics SDKs. If you prefer a store-verified installation without sideload warnings, please install and update via **Google Play**, or use it on a dedicated reading device.

---

<a name="简体中文"></a>

# 简体中文

> 📅 **最后修订：2026-12-06**（适配 CloneTTS 0.9.0 · 零底栏纯净音色大厅 / 24 kHz 原生参考音 / 端侧神经多音字引擎 / 独立自定义试听与测速 / 4 大分组设置中心 / 高通 NPU 与 V81 两桶加载 / 三大远程来源含微软 Azure Speech / Google Play 独立模型包）

欢迎使用 **CloneTTS**！这是一款运行在 Android 本地（同时支持直连远程 PC、OpenAI 兼容服务与微软 Azure Speech）的离线文本转语音（TTS）引擎与自定义音色管理工具。只需准备几秒钟本人或已获明确授权的干净参考音频，即可在手机本地离线构建专属朗读音色，无缝对接「开源阅读（Legado）」及各类系统朗读应用。

---

## 一、安装、分发与后台保活（必做）

### 1. 系统要求与分发方式
- **系统要求**：仅支持 **64 位 Android 7.0+** 设备（`arm64-v8a` / `x86_64`，满足 Android 15+ 16 KB 内存页对齐规范）。
- **Google Play 版（Play Asset Delivery 独立模型包）**：自 **0.9.0** 起，Google Play 安装包将离线语音模型拆分为独立资产包，后续升级主程序无需每次重新下载完整模型，更新更省流量。
- **GitHub Releases 直装 APK**：依然完整内嵌模型，单文件离线开箱即用。
- **首次启动**：第一次打开 App 时，会自动在后台释放并初始化内置标准语音模型（约需数秒），顶栏标题右侧会实时显示当前生效后端徽章 **`[NPU]`** 或 **`[CPU]`**。

### 2. 电池优化与后台保活（必做！）
为避免息屏听书时系统省电策略中断语音合成或冻结本地 HTTP 服务，请务必完成以下两项设置：
- **关闭电池限制**：进入「设置（左上角 `☰`）→ 使用帮助与关于 → 电池优化与后台保活」一键跳转，或在手机系统应用管理中将 CloneTTS 设为**「无限制 / 允许完全后台运行」**。
- **锁定最近任务卡片**：在系统多任务界面为 CloneTTS 上锁，防止后台被一键清理（不同品牌手势略有差异）。

---

## 二、零底栏纯净音色大厅与即点即听

0.9.0 采用**零底栏、零悬浮球**的极简纯净音色大厅，首页专注于音色管理与即点即听：

- **极简顶栏**：
  - 左上角 **`☰`**：进入统一的 4 大分组「设置中心」。
  - 标题旁 **`[NPU]` / `[CPU]` 微胶囊**：实时展示当前真实生效的推理后端，点击直达「模型与硬件加速」设置。
  - 右上角 **`🔍`**：全局快速检索本地分组与远程来源中的所有音色。
  - 右上角 **`⋮`**：添加本地音色、添加远程服务源、完整备份 / 音色包导入导出、批量管理、分组管理与清理音频缓存。
- **胶囊分组栏**：横向胶囊标签切换本地分组（默认及自定义分组）与远程服务源（左侧绿色/灰色圆点实时显示在线状态）；长按本地音色卡片可自由拖拽排序。
- **即点即听 + 底部悬浮实时 RTF 胶囊**：
  - 点击任意卡片右侧圆形 **`▶`** 即可立即试听（自动识别中/英文音色并轮播自然短句，强制关闭缓存执行真实推理）；播放期间卡片左侧徽章切换为动态声波律动柱。
  - 底部会自动浮现磨砂 **RTF 胶囊**，实时展示音色名、当前后端（`NPU` / `CPU` / 远程源）、**真实 `RTF`** 与**合成耗时**（如 `蕙兰 · NPU · RTF 0.27x · 0.9s`），播放结束后数秒自动收起，不遮挡日常浏览。

---

## 三、制作高质量专属音色（24 kHz 原生参考音）

点击首页右上角 **`⋮` →「添加本地音色」**：

1. **获取参考音频（3~8 秒最佳，硬上限 30 秒）**：
   - **导入外部音频**：支持 WAV / MP3 / M4A / FLAC / OGG。0.9.0 采用 **24 kHz 原生声学链路**（24 kHz 棚录原声零重采样无损直通；44.1 / 48 kHz 经抗混叠加窗 Sinc 滤波干净降采样；响度**只升不降**，保底 RMS 0.10 并防削波）。
   - **采样率规格提示**：新建与编辑音色页会直观显示音频的采样率与格式规格，方便快速辨别低规格音频。
   - **内置录音室采音**：在低混响、无底噪环境（衣帽间、安静车内等）录制 3~6 秒清晰平稳语句，支持当场回听重录。
   - **手动波形裁剪**：取消默认强制自动截断。导入超过 **6 秒** 的音频时，界面会给出波形裁剪建议，可拖动起止点框选 3~6 秒精华片段并试听，随时一键还原完整原音。
2. **高级音频处理（默认折叠且关闭）**：
   - **清晰棚录/高质量原声建议直接保留免加工**，无需开启降噪或静音裁剪。
   - 仅当原声存在明显环境底噪或首尾大段空白时，再展开「高级音频处理（可选）」按需开启 **24 kHz RNNoise 降噪**或**静音裁剪（VAD）**。
3. **填写参考文本（关键）**：
   - 必须**一字不差**地填写参考音频中实际说出的内容；保存时自动识别中文（`zh-CN`）或英文（`en-US`）语种（也可在编辑音色页随时手动切换）。
4. **算力步数（`num_steps`）**：
   - 默认推荐 **`4`**（兼顾自然音质与流畅速度）；旗舰机或开启 NPU 时可按需尝试更高步数。

详细采音与格式说明请参阅同目录《CloneTTS 参考音频制作指南》。

---

## 四、统一设置中心（4 大分组）

点击首页左上角 **`☰`** 即可直达清晰的 **4 大分组设置中心**：

### 1. 系统接入与朗读偏好
- **系统默认 TTS 接入状态卡**：自动检测 CloneTTS 是否已设为系统默认引擎并提供一键跳转系统 TTS 设置；若检测到系统语速滑条不为 `100%`，会给出醒目提醒并支持一键开启**「忽略系统语速滑条」**，避免语速叠加跑偏。
- **全局语速、音量与停顿节奏**：支持全局语速调节（含一键复位 `1.0x`）、音量增益（最高 `200%`，可与单音色增益叠加）及「紧凑 / 自然 / 舒缓」三段停顿节奏胶囊。
- **内置端侧神经多音字引擎 + 发音替换规则**：0.9.0 重构中英文语音前端并内置端侧神经多音字引擎，开箱自动生效，大幅提升多音字准确率、破折号停顿与中英混排流畅度；针对特定小说人名或专有读音，仍可在「发音词典与替换规则」中配置纯文本/正则替换并导入导出规则包。

### 2. 引擎加速与试听测速
- **模型与硬件加速**：查看内置标准模型（0.9.0 纯 CPU 解码提速约 15%），并在受支持的高通骁龙旗舰机型上开启 **NPU 硬件加速**（详见第五节）。
- **自定义试听与性能测速（独立工作台）**：顶部仪表卡实时高亮展示 **`RTF`**、当前后端、**首包耗时**、**总合成耗时**与**音频时长**；支持按「本地分组 / 远程来源」分段挑选音色、一键填入中文多音字句或英文测试句，每次点击强制**不走缓存真实重算**，底部配有可折叠实时日志与逐块 RTF 明细开关。
- **导出运行诊断日志**：一键打包并分享运行日志，反馈问题更高效。

### 3. 外部联动 · 本地接口
- 内置本地 HTTP 服务开关（实时同步真实端口监听状态，端口冲突会自动回落并提示）、端口自定义、一键复制 Legado 等外部阅读器导入链接以及完整接口说明页（详见第六节）。

### 4. 数据备份与外观
- **完整备份与音色包**：支持一键导出/恢复完整配置与音色备份（`.zip`），以及独立音色包的追加/覆盖导入导出。**0.9.0 安全保护**：导出完整备份时**自动清空所有远程 API 密钥**，防止个人凭据随备份文件外泄（恢复到新设备后按需重填即可）。
- **外观与语言**：支持「跟随系统 / 浅色 / 深色」三段主题切换；Android 12+ 壁纸动态取色默认关闭（可在此按需开启）；支持中英文界面切换。
- **使用帮助与关于**：内置电池优化指南、在线文档直达入口与开源致谢。

---

## 五、高通 NPU 硬件加速与三大远程来源

### 1. 端侧高通 NPU 硬件加速（含 V81 两桶按需加载说明）
搭载高通骁龙旗舰平台（**骁龙 8 Gen 2 / 8 Gen 3 / 8 至尊版 / 8 至尊版 Gen 5**）的机型，进入「设置 → 模型与硬件加速」即可看到 **NPU 模式** 卡片：
- 合成速度约提升至 CPU 的 **2 倍**，长时间听书显著更凉快、更省电，音质与标准模式完全一致。
- 支持应用内一键在线下载或本地 `.bin` 导入，自动校验机型架构与 SHA-256 哈希，不会装错。
- **骁龙 8 至尊版 Gen 5（SM8850 / V81）两桶按需加载（0.9.0 优化）**：0.9.0 将 V81 架构的 NPU 模型改为**两桶按需加载**，大幅缩短首次加载耗时，彻底解决开启 NPU 时超过 10 秒超时以及加载期间触屏卡死（ANR）的问题；此前已下载 V81 模型的用户**无需重新下载**。
- **三级自动回退保护**：机型不支持走标准 CPU；初始化失败自动回退 CPU；超长文本段落超出 NPU 桶上限时该段自动由 CPU 接管，绝不断流。建议参考音频控制在 **3~8 秒** 以减少回退。
- **智能线程分配**：NPU 生效后引擎自动优化辅助 CPU 线程数，进一步控温省电。

### 2. 三大远程来源（IndexTTS / OpenAI / 新增微软 Azure Speech）
在首页右上角 **`⋮` →「添加远程服务」** 即可添加远程源。所有远程来源在首页均以独立胶囊分组展示（带在线状态圆点），支持即点即听、实时 RTF 胶囊、系统 TTS / HTTP 统一调用，并在外出断连时**自动回退到本地离线音色**：

1. **IndexTTS-Server（官方配套开源 PC 端）**：局域网直连 [IndexTTS-Server](https://github.com/sipeter/IndexTTS-Server)（IndexTTS 1.5，免参考文本），支持健康检测、自动同步音色及手机端直接上传参考音频。
2. **通用 OpenAI 兼容服务（`POST /v1/audio/speech`）**：支持接入任意兼容 OpenAI TTS 协议的本地或云端服务——如搭配开源桌面控制台 [AudioCpp-Desktop](https://github.com/sipeter/AudioCpp-Desktop) 运行 IndexTTS 2.5、CosyVoice 3、VoxCPM 2、Qwen3-TTS、M5-TTS，或对接 vLLM-Omni 与云端接口；支持地址规范化、`/v1/audio/voices` 自动同步、Bearer 鉴权、自定义 `model`、可选 `instructions` 及 WAV/MP3 解码。
3. **微软 Azure Speech（0.9.0 新增 · 个人密钥直连）**：用户自备微软 Azure Speech 订阅密钥（BYOK），采用纯 HTTPS REST 直连（不内置任何闭源 SDK），支持常用区域快捷选择、Neural 音色列表拉取与语种筛选、24 kHz WAV/MP3 输出、原生语速调节与长文本自动合块防限流。

> 🔒 **密钥安全提示**：0.9.0 导出全量备份（`.zip`）时，会自动清空所有远程服务的 API 密钥与订阅密钥，确保分享或云端存放备份文件时不泄露个人凭据。

PC 端与 OpenAI 服务端详细部署教程请参阅同目录《PC端与第三方OpenAI服务端接入指南》。

---

## 六、在阅读软件中使用 CloneTTS

### 方式 1：系统默认 TTS（最简单，兼容性最广）
1. 进入「设置 → 系统接入与朗读偏好 → 系统默认 TTS 接入卡」，点击前往系统 TTS 设置。
2. 将首选引擎切换为 **CloneTTS**，在任意支持系统朗读的阅读软件中点击朗读即可。
3. *提示*：受限于 Android 系统 TTS 接口机制，该模式无法跨段提前缓存；若设备算力有限导致段间停顿，推荐使用下方 **本地 HTTP 接口模式**。

### 方式 2：外部联动 · 本地接口（最推荐，Legado 无缝预缓存）
1. 进入「设置 → 外部联动 · 本地接口」，打开 **本地 HTTP 服务** 开关（默认端口 `8080`，可点击修改）。
2. 一键复制导入链接，打开 Legado（开源阅读）→「朗读引擎 → 网络导入」粘贴即可：
   - **默认音色路由（推荐）**：`http://127.0.0.1:8080/api/legado/default` —— 自动跟随 CloneTTS 首页当前选中的默认音色，后续换音色无需重新导入。
   - **全量音色路由**：`http://127.0.0.1:8080/api/legado/all` —— 导入全部可用音色，方便按书指定。
   - **单音色固定路由**：`http://127.0.0.1:8080/api/legado?voice={音色代号}` —— 永久锁定某一指定音色。
3. *接口兼容说明*：面向外部第三方阅读器与脚本的标准本地 HTTP 接口（含 `GET`/`POST /api/tts` 等接口）继续完整保留，默认请求始终干净地跟随当前选中的音色。

---

## 七、常见问题解答 (FAQ)

**Q1：如何判断我的手机能不能流畅实时听书？**
A1：打开「设置 → 自定义试听与性能测速」，点击试听即可直接看到实测 **`RTF`**（合成耗时 ÷ 音频时长）。**`RTF < 1.0`** 表示生成快于播放，可流畅实时听书（越低越快、越省电）；若 `RTF > 1.0`，建议缩短参考音频至 3~5 秒、将 `num_steps` 保持 `4`（或 `2`）、配合 Legado 本地 HTTP 预缓存，或在受支持的骁龙旗舰机型上开启 NPU 加速。

**Q2：为什么息屏听着听着突然没声了？**
A2：通常是系统省电策略杀掉了后台进程或冻结了本地 HTTP 服务。请务必按本文第一节完成**电池优化设为「无限制」**并**锁定多任务卡片**。

**Q3：系统 TTS 模式下语速忽快忽慢，和 App 里调的不一致怎么办？**
A3：系统 TTS 设置里的默认语速滑条会与 App 语速叠加。进入「设置 → 系统接入与朗读偏好」，开启**「忽略系统语速滑条」**，即可由 CloneTTS 统一掌控语速。

**Q4：克隆出来的声音有杂音、闷糊或个别字读错怎么办？**
A4：大多数音质问题源于参考音频带回音/配乐，或参考文本与录音不一致。请更换 3~6 秒极干净的 **24 kHz** 干声、留意导入页的采样率规格提示、确保参考文本一字不差，且**清晰原声默认免加工不要盲目开降噪**。若遇到内置神经多音字引擎未覆盖的生僻人名或特殊读法，可在「设置 → 发音词典与替换规则」中添加替换项。

**Q5：为什么「模型与硬件加速」里看不到 NPU 卡片？V81 机型有什么变化？**
A5：NPU 加速目前仅适配高通骁龙旗舰平台（8 Gen 2 / 8 Gen 3 / 8 至尊版 / 8 至尊版 Gen 5）。看不到卡片表示当前 SoC 暂不支持，直接使用内置 CPU 引擎即可（0.9.0 纯 CPU 解码已提速约 15% 且内置神经多音字，全机型生效）。对于**骁龙 8 至尊版 Gen 5（V81）**，0.9.0 已升级为**两桶按需加载**，解决了加载超时与卡死问题，原有已下载 V81 模型无需重下。

**Q6：恢复完整备份后，为什么 Azure / OpenAI 的远程密钥变成了空的？**
A6：这是 0.9.0 新增的隐私安全保护机制。导出完整备份（`.zip`）时会自动清空所有远程 API 密钥，防止个人密钥在传输或云盘存放备份时外泄。恢复到新设备后在远程服务设置里重新填写密钥即可。

**Q7：开启本地 HTTP 服务时开关自动弹回关闭怎么办？**
A7：说明当前端口被其他应用占用或前台服务通知权限受限。点击端口号更换为其他可用端口（如 `8081` / `18080`），并允许通知权限后重试即可。

**Q8：遇到异常想反馈问题，怎么导出日志？**
A8：直接进入「设置 → 引擎加速与试听测速 → 导出运行诊断日志」即可一键打包分享；提问时请附上手机型号、CloneTTS 版本号、推理后端（NPU / CPU / 远程源）以及使用方式（系统 TTS / Legado HTTP）。

**Q9：国产安卓手机侧载安装或切换系统默认 TTS 时弹出安全/微信提醒怎么办？**
A9：CloneTTS 正式发布于 **Google Play** 与 **GitHub Releases**，未上架国内商业应用商店，也未办理国内商业备案。国产系统安装器及部分社交应用对“非国内商店侧载 + 未备案 + 接管系统默认朗读引擎（TTS）/ 录音权限”的应用通常会触发通用安全提醒，属系统常规策略（本软件纯本地离线运行，无广告、无第三方统计 SDK）。如介意此类提示，建议优先通过 **Google Play** 安装更新，或在专用阅读设备/备用机使用。
