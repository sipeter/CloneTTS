# 功能更新 / Changes

[English](README.md#english-version) · [简体中文](README.md#简体中文版)

## 0.9.7

- 替换规则新增显式拼音与声调注音语法（如 `{zhang3}史`），推荐用于精确修正多音字读音，兼容全部本地与远程引擎
- 规则编辑与完整测试弹窗新增一键语音试听（支持未保存规则即时试听），并修复规则导入刷新、禁用态提示与远程音色规则生效问题
- 优化 Pokka Mini 极短词朗读收尾体验，减少句尾异常续写，并增补常见古官职多音词词典
- OpenAI 远程源支持自动拉取模型列表与页头一键切换模型，试听参数错误时直接显示服务端详细提示且不再误标离线

- Added explicit `{pinyin+tone}` markup (e.g. `{zhang3}史`) in replacement rules for accurate polyphone overrides across all local and remote engines
- Added one-tap audio preview in rule edit and trace dialogs (works before saving), and fixed rule import reload, disabled-state notices, and remote voice rule application
- Improved Pokka Mini short-phrase endings to prevent trailing hallucination and expanded pronunciation coverage for common historical Chinese titles
- OpenAI remote sources now auto-fetch available models with one-tap model switching in the header, and preview parameter errors surface server details without marking the source offline

## 0.9.6

- 新建远程来源默认使用 MP3 省流格式，支持随时切换 WAV
- 优化试听页样句菜单、主语言下拉选择与模型管理三卡布局，切模式支持不兼容音色提醒
- 优化 Pokka 段落停顿、中文括号与短并列顿号节奏，修复部分多音词读音
- 新增 Pokka 俄语自动与手动重音支持
- 优化英文界面内置音色、推荐标签与降噪选项排版

- New remote TTS sources now default to data-saving MP3 (WAV still selectable)
- Refined audition samples, language dropdown, and 3-mode model cards with voice compatibility prompts
- Smoother Pokka paragraph pauses, Chinese punctuation pacing, and polyphone refinements
- Added automatic and manual Russian stress support in Pokka
- Polished English UI for built-in voices, suggested tags, and noise-reduction controls

## 0.9.5

- Pokka Mini 新增离线日语（共支持 8 种语言）
- 优化连续听书停顿，消除句间过长停顿
- 优化中文时间与常见多音词读音

- Offline Japanese for Pokka Mini (8 languages total)
- Smoother pauses during continuous reading
- Improved Chinese time and polyphone pronunciation

## 0.9.4

- 新增 Pokka Mini 可选扩展引擎，支持设置内按需在线下载或本地导入，无需参考文本即可克隆音色，支持低延迟流式合成与 7 种语言，与原有标准引擎（CPU / 高通 NPU）共用音色库。
- 新增息屏听书按需后台保活开关，息屏连续朗读更稳定，停止朗读后自动释放。
- 默认智能忽略偏移的系统默认语速滑条并保留阅读器调速即时生效，支持按需强制锁定本应用语速。
- 优化参考音频裁剪波形与音色卡片排版，直显生效片段并支持一键恢复原音（保存生效）与试听实时播放进度线，自定义试听页新增多语种快捷文本。

- Added optional Pokka Mini engine (on-demand download or local import) for zero-transcript voice cloning, low-latency streaming synthesis, and 7-language support sharing the same voice library as the standard engine.
- Added an on-demand screen-off reading keep-alive toggle that stops automatically when playback ends.
- Automatically ignores skewed system default TTS sliders while keeping reader speed controls responsive, with an optional app-speed lock.
- Improved reference audio trimming and voice card layout with active-clip waveform view, one-tap original restore (applied on save), live playback progress line, and multilingual audition presets.

## 0.9.3

- 支持导入任意长度参考音频，可在全长波形中自由缩放、定位并裁剪所需片段。
- 参考音频时长上限统一为 10 秒（推荐 3–6 秒），大幅加快长音频导入与解析速度。
- 新增 TalkBack 读屏专用时间轴跳转与起止点微调控件，优化无障碍选段体验。

- Added support for importing reference audio of any length with a zoomable full-length waveform to locate and trim the exact segment you want.
- Capped reference clips at 10 seconds (3–6 seconds recommended) with much faster long-audio import and loading.
- Added TalkBack step controls to jump along long audio and fine-tune start/end points for accessible trimming.

## 0.9.2

- OpenAI 网络来源新增对话语音（`/v1/chat/completions`）协议支持，可直接接入小米 MiMo 等语音合成服务。

- Added Chat Audio (`/v1/chat/completions`) protocol under OpenAI network sources for Xiaomi MiMo and compatible TTS services.

## 0.9.1

- 安装包大幅瘦身，精简运行组件并将降噪权重改为按需加载、用完即释。
- 优化离线解码、声码器与重采样，纯 CPU 合成与参考音降噪明显提速。
- 高通 NPU 启动加速，推理期常驻内存降低约一半。
- 修复备份恢复遗漏字段、多语言切换残留与 TalkBack 读屏体验，并修复多项已知问题。

- Reduced app size by streamlining runtime components and loading denoiser weights on demand.
- Faster offline CPU synthesis, vocoder, and reference audio denoising.
- Faster Qualcomm NPU startup with ~50% lower resident memory during synthesis.
- Fixed backup restore fields, bilingual switching, TalkBack accessibility, and other known issues.

## 0.9.0

- 全新语音前端与端侧神经多音字引擎，多音字准确率与中英混排流畅度大幅提升，优化破折号停顿与段落衔接。
- 参考音升级至 24 kHz 原生采样率，新增手动波形裁剪、采样率规格显示与 24 kHz 参考音降噪。
- 远程来源扩展至三家，新增微软 Azure Speech（自备密钥纯 HTTPS 直连），全量备份导出自动清空远程密钥。
- 界面极简重构：零底栏纯净音色大厅、底部悬浮实时 RTF 胶囊、四大分组设置中心与独立测速工作台。
- CPU 解码提速约 15%；优化骁龙 8 至尊版 Gen 5（V81）NPU 两桶按需加载，修复加载超时与初始化防卡死。
- Google Play 启用独立模型资产包（Play Asset Delivery），后续升级更省流量；保留外部 HTTP 接口，仅支持 64 位 Android 7.0+。

- Rebuilt speech frontend and on-device neural polyphone engine for higher Chinese polyphone accuracy, smoother mixed-language reading, and natural dash/sentence pauses.
- Upgraded reference audio to native 24 kHz with manual waveform trimming, sample-rate display, and 24 kHz denoising support.
- Expanded remote sources to three by adding Microsoft Azure Speech (BYOK pure HTTPS); full backups automatically strip remote API keys.
- Redesigned UI with a clean bottom-bar-free voice hall, floating live RTF capsule, 4-group Settings, and dedicated speed-test screen.
- ~15% faster CPU decoding; switched SM8850 (V81) NPU to 2-bucket on-demand loading to fix load timeouts and initialization ANR.
- Enabled Google Play Asset Delivery for smaller future updates (standalone APK remains fully offline); preserved external HTTP APIs; 64-bit Android 7.0+ only.

## 0.8.0

- 新增官方配套 PC 端 IndexTTS-Server 局域网直连，支持自动同步音色、手机上传参考音频与离线自动回退本地音色。
- 新增通用 OpenAI 兼容 TTS（`POST /v1/audio/speech`）接入，兼容 AudioCpp-Desktop 及本地/云端 OpenAI 协议服务，支持 WAV / MP3 解码与可选语气指令。
- 四架构高通 NPU 模型在线下载切换至更稳定的主源并保留备用源，已安装模型无需重下。
- 测试控制台音色列表按当前本地分组或远程来源独立隔离显示。

- Added LAN connection to the official companion PC server IndexTTS-Server with automatic voice sync, mobile reference upload, and automatic fallback to local offline voices.
- Added generic OpenAI-compatible TTS (`POST /v1/audio/speech`) support for AudioCpp-Desktop and local/cloud backends, with WAV/MP3 decoding and optional style instructions.
- Migrated in-app NPU model downloads across all four architectures to a more reliable primary mirror with fallback; existing installs stay compatible.
- Scoped the test console voice picker strictly to the active local group or remote source tab.

## 0.7.2

- 修复文本包含全角数字时可能崩溃或合成失败的问题，改进全角字母、标点、空格、小数与百分比朗读。
- 改进播控准备失败后的自动恢复与重试能力。
- 修复 `SM8750P` 等带后缀骁龙旗舰芯片型号识别，不再错误隐藏 NPU 模式入口。
- 仅支持 64 位 Android 7.0+ 系统（`arm64-v8a` / `x86_64`）。

- Fixed crashes or failed speech on fullwidth digits and improved reading of fullwidth letters, punctuation, spaces, decimals, and percentages.
- Improved recovery and retry after playback preparation failures.
- Fixed chipset suffix detection (such as `SM8750P`) so the NPU mode entry is no longer hidden on supported devices.
- Requires 64-bit Android 7.0+ (`arm64-v8a` / `x86_64`).

## 0.7.1

- 修复英文句子中的数字被读成中文，以及冠词 `a` 被按字母朗读的问题。
- 修复部分备份恢复失败，以及跨版本恢复备份后音色无法播放的问题。
- 修复阅读服务状态显示与实际可用性不一致的问题，改善服务恢复能力。
- 修复指定旁白音色不生效的问题，支持清空旁白及男女主固定音色，优化语速音量显示与空行处理。

- Fixed numbers being read in Chinese inside English sentences and the article "a" being spelled out as a letter.
- Fixed backup restoration failures and unplayable voices after restoring backups from another edition.
- Fixed the reading service showing as enabled when unavailable and improved service recovery.
- Fixed narrator voice assignment, allowed clearing fixed narrator/lead bindings, and improved speed/volume display and blank-line handling.

## 0.7.0

- 新增端侧高通骁龙 NPU 硬件加速（支持 8 Gen 2 / 8 Gen 3 / 8 至尊版 / 8 至尊版 Gen 5），合成速度约 2 倍、发热显著降低，支持应用内下载、本地导入与三级自动回退。
- 全面升级分句引擎：按标点分级停顿、对话引语不再被拆散、中英混排长句不再被切碎，全机型生效。
- 修复并发 HTTP 请求翻页首句偶发杂音，以及无系统文件管理器崩溃、Android 12+ 后台重启 HTTP 服务崩溃与快速切播 AudioTrack 竞态崩溃。
- 性能测试面板补齐中英双语与 TalkBack 无障碍支持，并显示当前解码后端（NPU / CPU）与智能线程控制。

- Added on-device Qualcomm Snapdragon NPU hardware acceleration (8 Gen 2 / 8 Gen 3 / 8 Elite / 8 Elite Gen 5) for ~2x speed and lower heat, with in-app download, local import, and three-tier automatic fallback.
- Upgraded the sentence-splitting engine with punctuation-graded pauses, intact quoted dialogue, and better mixed Chinese-English phrasing across all devices.
- Fixed occasional noise on concurrent HTTP page turns, missing file-picker crashes, Android 12+ background HTTP restart crashes, and rapid play/stop AudioTrack race crashes.
- Localized the benchmark dialog (Chinese/English) with TalkBack accessibility, active decoder backend display (NPU/CPU), and smart thread controls.

## 0.6.5

- 补齐系统 TTS 与 HTTP 接口播放时的自动背景音联动闭环，修复试听后不停止及长句 15 秒超时中断问题。
- 规则页新增「完整规则测试」，可按启用顺序追踪每条替换规则的命中与替换结果。
- 补齐音效页面无障碍标签，支持在弹窗内直接重命名音效事件并校验重名。

- Closed the automatic ambience BGM loop for Android System TTS and HTTP playback, fixing post-preview stop and 15-second long-utterance timeout issues.
- Added Full Rule Trace in the Rules page to inspect step-by-step matching across all enabled replacement rules.
- Completed accessibility labels for SFX controls and restored in-dialog event renaming with duplicate checks.

## 0.6.4

- 新增一键全量备份与恢复，可将音色、规则与关键配置打包迁移。
- 完善 BGM/SFX 分组递归加载、多格式支持（MP3/OGG/FLAC）及音效映射独立导入导出。
- 新增应用内界面语言切换、设置内性能测试入口，并优化音色新建别名与测试控制台分组筛选。

- Added one-tap full backup and restore to migrate voices, rules, and key settings together.
- Improved recursive grouped BGM/SFX loading, MP3/OGG/FLAC support, and standalone SFX mapping import/export.
- Added manual UI language switching, a direct benchmark entry in Settings, alias setup on creation, and group-scoped test console picking.

## 0.6.3

- 修复 OpenAI 兼容接口接收中文时的乱码问题。
- 修复音色导出只能全量导出的问题，支持弹窗勾选指定音色导出。
- 补齐主界面搜索栏与设置按钮中文无障碍标签，修复 Android 15 设置页系统栏兼容与过渡动画。

- Fixed Chinese text garbling on the OpenAI-compatible TTS endpoint.
- Fixed voice export to allow selecting specific voices instead of always exporting all.
- Completed Chinese accessibility labels on main-screen controls and fixed Android 15 system bar compatibility and transitions in Settings.

## 0.6.2

- 优化 TalkBack 无障碍模式下的主页面导航，并恢复适合无障碍用户的步进式语速与音量调节。
- 修复分组较多时移动音色与批量操作弹窗无法滚动的问题。
- 适配 Android 15/16 无边框显示规范并移除已弃用的系统栏接口。

- Improved TalkBack main-screen navigation and restored step-based speed and volume controls in accessibility mode.
- Fixed group picker dialogs failing to scroll when many groups exist.
- Updated Settings for Android 15/16 edge-to-edge display and removed deprecated system bar APIs.

## 0.6.1

- 修复主页面新建分组闪退，以及删除、移动、导入后分组列表未即时刷新的问题。
- 修复导入到指定分组后界面跳回首个分组的问题，新创建的音色默认归属当前分组。
- 补充当前分组的重命名与删除入口，并将默认导入分组设为受保护兜底分组。

- Fixed crashes when creating a new voice group and missing refreshes after delete, move, or import actions.
- Fixed imports jumping back to the first group and ensured newly created voices stay in the active group.
- Added Rename/Delete actions for the current group and protected the default imported-voices group from deletion.

## 0.6.0

- 新增音色分组管理、声音池、多角色朗读配置与全局跨分组音色搜索。
- 新增统一默认导入路由 `/api/legado/default`，阅读器导入单条规则即可始终跟随当前默认音色。
- 新增应用内模型下载管理器（支持 SHA-256 校验与断点续传）及实验性氛围音（BGM/SFX）系统。
- 重构设置页导航与全屏二级页面布局，整合帮助中心。

- Added voice groups, voice pools, multi-role reading configuration, and global voice search across groups.
- Added the unified `/api/legado/default` route so readers can import one rule that follows the active default voice.
- Added an in-app model download manager (with SHA-256 verification and resume) and an experimental BGM/SFX ambience system.
- Overhauled Settings with drawer navigation, fullscreen sub-pages, and a consolidated help center.

## 0.5.5

- 更新极速模式模型，提升整体试听自然度。
- 修复导入备份时音色别名丢失的问题，追加导入支持自动去重。
- 切换标准/极速模型后自动清空试听缓存。

- Updated the FAST mode model with improved overall listening quality.
- Fixed voice alias loss during backup import and added automatic deduplication on append import.
- Automatically cleared audition cache when switching between Standard and FAST models.

## 0.5.4

- 新增标准/极速双引擎切换，支持按引擎隔离试音缓存并手动清除缓存。
- 新增首次安装两步使用引导（欢迎与性能测试）以及 5 组预设试音文本。
- 优化新音色默认预处理行为，默认关闭降噪与静音裁剪以避免误伤原音。

- Added Standard/FAST dual-engine switching with per-engine audition cache isolation and manual cache clearing.
- Added a 2-step first-launch onboarding flow (welcome and benchmark) and 5 preset audition texts.
- Disabled noise removal and silence trimming by default when creating new voices to avoid unintended audio edits.

## 0.5.3

- 首次安装内置 3 个预设音色，无需录音即可开箱体验。
- 支持多选 ZIP 批量导入与选择性覆盖导入，新增音频格式校验与 30 秒时长上限。
- 合并试听与系统 TTS 引擎实例节省约 150 MB 内存，修复系统 TTS 起播爆音与短句末尾截断。

- Bundled 3 built-in preset voices on first install for instant out-of-the-box preview.
- Added multi-select ZIP batch import, selective overwrite import, audio format validation, and a 30-second cap.
- Consolidated preview and System TTS into one shared engine instance (~150 MB memory saved) and fixed System TTS startup glitches and short-phrase cutoffs.

## 0.5.2

- 本地 HTTP 服务新增 OpenAI 兼容接口，并支持为单个音色独立设置音量增益。
- 集成 RNNoise 神经网络降噪与 VAD 首尾静音裁剪预处理工具。
- 新增设备基准性能测试（RTF）面板、推理线程数调节及 `.json` 替换规则导入导出。
- 适配 Android 15 无边框显示并完善系统 TTS 语言标识兼容与无障碍标签。

- Added an OpenAI-compatible local HTTP endpoint and per-voice volume gain controls.
- Integrated RNNoise neural denoising and VAD leading/trailing silence trimming.
- Added a device RTF benchmark panel, inference thread control, and `.json` replacement rule import/export.
- Adapted to Android 15 edge-to-edge display and improved System TTS locale compatibility and accessibility labels.

## 0.5.1

- 升级推理引擎修复骁龙 8 Elite 闪退，App 试听、系统 TTS 与 HTTP 接口三路径调速即时生效。
- 新增 HTTP 端口自定义与 API 地址一键复制，支持音色长按拖拽排序与批量修改推理步数。
- 修复百分号、缩写年份读法、HTTP 含 `%` 跳句及短句失真问题。

- Upgraded the inference backend to fix Snapdragon 8 Elite crashes and enabled instant speed switching across preview, System TTS, and HTTP API.
- Added custom HTTP port settings, one-tap API URL copy, drag-to-reorder voices, and batch inference step editing.
- Fixed percentage and short-year readings, skipped HTTP sentences containing `%`, and short-phrase distortion.

## 0.5.0

- 优化推理流水线与编码器缓存，显著降低句间延迟与变速重算耗时。
- 新增全局 0.5x–2.0x 语速与 0%–200% 音量控制，支持批量删除与选择性追加导入音色。
- 新增 HTTP API 跨域（CORS）支持、详细推理日志开关与系统 TTS `zh-CN`/`en-US` 语言声明。

- Optimized the inference pipeline and encoder caching to cut inter-sentence latency and speed-change overhead.
- Added global 0.5x–2.0x speed and 0%–200% volume controls, bulk voice deletion, and selective append import.
- Added HTTP API CORS support, verbose inference logging, and explicit `zh-CN`/`en-US` System TTS language declarations.

## 0.4.1

- 新增音色代号（Alias）系统，支持自定义英文代号并用于阅读器配置，避免中文参数编码问题。
- `/api/tts` 接口新增 POST 请求支持（表单与 JSON），突破 GET 请求长度限制。
- 增强实时日志控制台，支持日志去重与长按选择复制。

- Added a custom voice Alias system for reader integration to avoid non-ASCII URL encoding issues.
- Added POST support (form and JSON) to `/api/tts` to remove GET URL length limits.
- Enhanced the live log console with deduplication and long-press text selection/copy.

## 0.4.0

- HTTP API 新增 `voice` 与 `speed` 参数，支持外部阅读器按音色调用与动态调速。
- 新增追加合并与覆盖导入两种音色迁移模式，修复跨设备导入路径失效问题。
- 支持在音色编辑页调整推理步数（`num_steps`），优化底层引擎调度稳定性。

- Added `voice` and `speed` parameters to the HTTP API for multi-voice selection and dynamic speed control from readers.
- Added append and overwrite voice import modes and fixed cross-device path remapping.
- Added per-voice `num_steps` editing and improved underlying engine scheduling stability.

## 0.3.1

- 修正本地 HTTP API 示例地址占位符为 `{{speakText}}`，对齐开源阅读网络导入规范。

- Fixed the local HTTP API example placeholder to `{{speakText}}` for direct Legado network import compatibility.

## 0.3.0

- 重新设计「关于」页面排版，将免责声明、使用帮助与后台保活文档收纳至折叠菜单，并补充 GitHub 项目导航。

- Redesigned the About screen by organizing the disclaimer, help guide, and keep-alive instructions into a clean menu with GitHub links.

## 0.2.0

- 底层引擎新增 `speed` 变速参数并对接 Android 系统语速接口。
- 新增内置录音室功能（44 kHz AAC），支持录音后试听与重录。
- 支持导入兼容 MultiTTS 的 `system_dict.json` 发音纠错字典。

- Added engine-level speech rate (`speed`) support wired to Android's system TTS speech rate.
- Added the built-in 44 kHz AAC studio recorder with instant playback and re-recording.
- Added support for importing MultiTTS-compatible `system_dict.json` pronunciation dictionaries.
