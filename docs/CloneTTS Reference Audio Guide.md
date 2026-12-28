# CloneTTS 参考音频制作指南
# CloneTTS Reference Audio Guide

🌐 **Language / 语言**: [English](#english) | [简体中文](#简体中文)

---

<a name="english"></a>

# English

> 📅 **Last revised: 2026-12-06** (Updated for CloneTTS 0.9.0 · Native 24 kHz audio pipeline / anti-aliased resampling / sample-rate indicator / manual waveform trimming / clean-audio pass-through by default / upward-only RMS & 24 kHz RNNoise)

> This guide is for CloneTTS users. It explains how to select and prepare high-quality reference audio for the best custom voice synthesis results.
>
> ⚠️ **Responsible Use & Copyright Notice**: Please only use your own voice recordings, audio with explicit legal authorization from the voice owner, or openly licensed (e.g., CC0 / public domain) speech samples as reference audio. Unauthorized use of third-party voices is strictly prohibited.

---

## Part 1: How Reference Audio Works

CloneTTS voice cloning is based on **Zero-Shot learning**: the model extracts two types of information from a reference audio clip:

1. **Timbre** (vocal characteristics): vocal cord traits, resonance chamber features, tonal texture
2. **Prosody** (speech rhythm): speaking pace, pause habits, intonation patterns, breath feel

The model "imprints" both types of information into the generated speech. Therefore, **the quality of your reference audio directly determines the ceiling of your synthesis quality**.

---

## Part 2: Core Principles for Selecting Reference Audio

### 2.1 Real Human Voice vs. High-Quality Synthetic Voice?

**Key conclusion: A perfect human recording sets the "highest ceiling" for clone quality, while high-quality synthetic speech provides a "reliable floor" for acoustic purity.**

**1. Why should we always pursue real human recordings?**
Human natural speech contains **subtle micro-features** that machines struggle to replicate: the breath in a voice, the micro-vibrations of vocal cords under different emotions, and the tension and rhythm of natural phrasing. If you can provide an **extremely clean, echo-free** human voice recording, the cloned voice will be more vivid, rich, and natural than any machine-generated voice. Using machine-generated dry audio as your reference sample risks losing this liveliness, resulting in a robotic or announcer-like output.

**2. Why does cloning from a high-quality TTS sometimes sound "better"?**
Many users find that cloning from a high-quality commercial TTS (e.g., neural voices) produces cleaner results than recording casually on a phone. This isn't because machines sound better than humans — it's due to **acoustic environment pollution**:
- **Typical home recordings (high failure rate)**: Most people record in a bedroom or living room without acoustic treatment. This inevitably captures **ambient noise** and **room reflection/reverb**. CloneTTS's zero-shot model is extremely sensitive — it treats these echoes and reflections as part of "your vocal characteristics" and preserves them, making the output sound hollow or muffled.
- **High-quality synthetic voice (stable baseline)**: Top neural TTS engines produce audio with virtually **zero** room reverb or background noise, allowing the model to extract a clean frequency profile reliably.

**Recommended strategy:**
- **Pursue maximum realism (preferred)**: Record clean **dry human speech** yourself in a low-reverb spot such as a walk-in closet (clothes absorb room reflections well) or a quiet car with windows closed, holding your phone close to your mouth — or use studio recordings with explicit legal authorization or open-license (CC0 / public domain) voice datasets.
- **Prioritize convenience and acoustic purity (valid alternative)**: If your environment makes it hard to avoid reverb, or if you simply want a clean, stable voice for reading ebooks, generating a 3–5 second dry audio clip with a top neural TTS as a clean base sample is a safe, low-barrier fallback.

### 2.2 Keep Emotions Consistent

**A single reference audio clip should contain only one emotional state.**

When extracting prosodic patterns, the model "averages" the entire audio clip. If the clip contains mixed emotions:
- Calm first half + excited second half → model learns an awkward "neither calm nor excited" average prosody
- Wildly varying intonation → model becomes confused, output becomes unstable

**Best practice**: Prepare separate reference audio clips for different emotions, and switch between voice profiles to achieve style variation:

| Voice Name | Emotion | Use Case |
|-----------|---------|----------|
| Xiaoyi-Calm | Peaceful, natural | News, expository text |
| Xiaoyi-Happy | Light, cheerful | Dialogue, casual content |
| Xiaoyi-Serious | Deep, composed | Formal settings, solemn content |

### 2.3 Stable Intonation, Avoid Large Fluctuations

The ideal reference audio should be in a **calm, steady** reading state:
- ✅ Even speaking pace, no sudden speed-up/slow-down
- ✅ Consistent volume, no sudden loudness changes
- ✅ Natural intonation, not exaggerated or theatrical
- ❌ Avoid: loud laughter, crying, sighing, exclamations, strong emotional outbursts
- ❌ Avoid: mid-sentence corrections, hesitations, stumbles

### 2.4 Quiet Environment, No Background Noise

Background noise (air conditioner, fan, ambient sounds) will be learned by the model as part of the "speaker's characteristics," causing the generated voice to carry similar background noise.

- ✅ Record indoors in a quiet environment, turn off AC/fans
- ✅ Use a near-field microphone (phone 20–30 cm from mouth)
- ✅ Use your own dry recording, authorized studio voice clips, or openly licensed (CC0 / public domain) voice samples
- ❌ Avoid: outdoor recordings, noisy environments
- ❌ Avoid: audio with background music

> Although CloneTTS includes **24 kHz RNNoise neural denoising** inside **"Advanced Audio Processing (Optional)"** on the Add/Edit Voice screen, denoising is a "subtractive process" — it inevitably sacrifices some voice detail while removing noise. **Keep clean original audio untouched by default; only enable denoising as a remediation tool when noticeable background noise is present.**

### 2.5 Recording with the Built-in Recorder

If you don't have a clean audio clip on hand, you can record directly using CloneTTS's **built-in recorder** ("Voice Hall → ⋮ → Add Local Voice → Studio Recording"):

- Recordings are captured at **44,100 Hz AAC high-fidelity** to minimize compression artifacts, then cleanly converted with anti-aliased resampling to the model's **native 24 kHz** pipeline (see Part 4).
- **Keep it under 8 seconds** (3–6 seconds is ideal). You can play it back immediately and re-record as many times as you like before saving.
- The same principles from this guide still apply: choose a **low-reverb, noise-free** environment (walk-in closet, quiet car, etc.), keep your phone close to your mouth (watch out for plosive pops), and read one calm, complete sentence.

---

## Part 3: Duration

### 3.1 Longer Is Not Always Better

This is the most common misconception. More reference audio **does not mean better results**.

The model uses **cross-attention** to process the reference audio globally:
- **3 seconds**: Already sufficient to extract clear timbre and basic prosody
- **3–6 / 5–8 seconds**: Complete prosodic patterns — the quality/performance sweet spot
- **10+ seconds**: Prosodic information becomes redundant while inference time increases noticeably
- **20–30 seconds**: Marginal additional information, but substantially slower synthesis

### 3.2 Recommended Duration

| Use Case | Recommended Duration | Notes |
|---------|---------------------|-------|
| Quick mobile experience | **3–5 seconds** | Fastest speed, already excellent quality |
| Pursuing higher quality | **5–8 seconds** | More natural prosody, golden range |
| Manual trim suggestion | **3–6 seconds** | When importing audio > 6 seconds, the app prompts manual waveform trimming |
| Recommended upper limit | **8 seconds** | Balances quality and speed |
| Hard limit | 30 seconds | App hard limit — clips longer than this are rejected |

> ⭐ **Why keep reference audio under 8 seconds (ideally 3–6 seconds)?**
> Longer reference audio slows down every synthesized segment. On devices with **NPU hardware acceleration** enabled (supported Qualcomm Snapdragon flagships), longer reference audio increases the total token/frame count per segment, making long text paragraphs more likely to **exceed NPU bucket limits and temporarily fall back to CPU inference** for that segment (slightly slower for that one segment, without interrupting playback). Keeping your reference audio to **3–6 seconds** (and under 8 seconds) delivers great timbre/prosody while minimizing CPU fallback.

### 3.3 Duration Affects Inference Speed

Reference audio length directly affects generation latency because the model must encode and attend over the reference clip. Doubling the reference length increases per-segment latency noticeably on both CPU and NPU devices. Choosing **3–6 seconds** gives the best balance of naturalness and speed.

---

## Part 4: Audio Format & Native 24 kHz Pipeline

### 4.1 Aligned with the Native 24 kHz Acoustic Pipeline (New in 0.9.0)

Starting from **CloneTTS 0.9.0**, reference audio is aligned directly with the ZipVoice / Vocos **24 kHz native acoustic pipeline**:

| Parameter | Target Value |
|-----------|-------------|
| Sample Rate | **24,000 Hz** (24 kHz source passes through natively with zero resampling; 44.1 kHz / 48 kHz sources are cleanly downsampled via anti-aliased windowed Sinc filtering) |
| Bit Depth | **16-bit** |
| Channels | **Mono** |
| Loudness | **Upward-only floor: RMS 0.10** (approx. -20 dBFS), with `0.98` peak anti-clipping limiter |

What this means in practice:
- **Native 24 kHz pass-through**: Clean 24 kHz studio recordings pass straight through with zero resampling loss, preserving high-frequency harmonics and vocal airiness up to **12 kHz**.
- **Anti-aliased 44.1 / 48 kHz conversion**: High-sample-rate 44.1 kHz and 48 kHz recordings are downsampled to 24 kHz using anti-aliased windowed Sinc filtering, avoiding the harsh aliasing artifacts of naive linear interpolation.
- **Sample-rate & format display**: Both the Add Voice and Edit Voice screens clearly display the source clip's sample rate and audio specification, making it easy to spot low-sample-rate files immediately.
- **Upward-only RMS loudness**: Already well-leveled studio audio (e.g., `-17 dBFS`) is **never compressed or turned down**. Only overly quiet recordings are gently boosted up to the `RMS 0.10` floor while protecting peaks below `0.98`.
- Avoid very low sample rates below 16 kHz (especially 8 kHz telephone audio), which lack essential vocal frequencies and produce muffled cloning results.

### 4.2 Supported Input Formats

The app supports common audio formats: **WAV, MP3, M4A, FLAC, OGG**. Select any supported file and the app automatically decodes and prepares it.

---

## Part 5: Manual Waveform Trimming & Handling Silence

### 5.1 Manual Waveform Trimming (New in 0.9.0)

CloneTTS 0.9.0 removes forced automatic truncation and introduces **manual waveform trimming** on both the Add Voice and Edit Voice screens:
- When you import an audio file longer than **6 seconds**, the app displays a trimming suggestion (3–6 seconds recommended) while keeping the full audio intact by default.
- Drag the start and end handles directly on the waveform to isolate a clean, complete sentence, preview the trimmed segment, and tap **"Restore Original Audio"** at any time to revert to the full clip.

### 5.2 Leading/Trailing Silence vs. Internal Pauses

- **Leading/trailing silence**: Long blank gaps at the start and end carry no vocal information and only waste compute time. Prefer trimming them cleanly with the **manual waveform trimmer**; if large silent margins remain, you can optionally expand **"Advanced Audio Processing (Optional)"** and enable **Silence Trimming (VAD)**.
- **Internal pauses — DO NOT remove them**: Natural pauses between clauses and breaths are an essential part of prosody. Cutting out internal pauses makes the cloned voice sound rushed and unnatural.

---

## Part 6: In-App Audio Processing

When you add or edit a voice, CloneTTS automatically performs native 24 kHz format preparation. **Clean original recordings require no extra processing** — both denoising and automatic silence trimming are **off by default** and tucked inside the collapsible **"Advanced Audio Processing (Optional)"** panel:

### 6.1 Processing Pipeline

```
Raw audio (WAV / MP3 / M4A / FLAC / OGG)
  ↓ ① [Optional] Manual waveform trimming (prompts 3–6s selection if > 6s; non-destructive & reversible)
  ↓ ② Automatic 24 kHz normalization: native 24 kHz pass-through or anti-aliased Sinc resampling / Mono / Upward-only RMS 0.10 floor (0.98 peak protection)
  ↓ ③ [Advanced · Off by default] 24 kHz Neural Denoising (RNNoise — enable only for noticeable background noise)
  ↓ ④ [Advanced · Off by default] Silence Trimming (VAD — enable only for long leading/trailing silence)
  → Save as final 24 kHz reference audio
```

### 6.2 24 kHz RNNoise Denoising Levels

| Level | Intensity | Recommended For |
|-------|-----------|----------------|
| **Off (Default)** | No processing | Clean studio / dry recordings (recommended for most clean clips) |
| **Light** | Single pass | Slight background hiss (quiet room recording) |
| **Standard** | Double pass | Noticeable noise (AC / fan hum) |
| **Heavy** | Triple pass | Heavy background noise (noisy environments) |

> Denoising now runs natively in the **24 kHz** pipeline so it preserves far more vocal clarity than legacy 16 kHz denoising, yet it remains a subtractive remedy. Always prefer a clean recording over heavy denoising.

### 6.3 Silence Trimming (VAD) & Restoration

When enabled in the Advanced panel, VAD detects and trims only leading/trailing silence without cutting internal speech pauses. After processing, the app displays a summary (e.g., `5.20s → 3.85s (26% silence removed), denoised (standard)`). You can tap **"Restore Original Audio"** at any time to revert to the untouched source clip.

---

## Part 7: Quick Start Checklist

1. ✅ Pick a **3–8 second** (ideally **3–6 second**) ultra-clean human voice clip — recorded yourself in a low-reverb spot (walk-in closet or quiet car), or sourced from authorized / openly licensed dry recordings
2. ✅ Check the **sample-rate indicator** on the import screen — prefer **24 kHz** (native pass-through) or **44.1 / 48 kHz** (anti-aliased conversion); avoid 8 kHz phone recordings
3. ✅ If your recording environment has unavoidable reverb, use a **high-quality neural synthetic dry clip** as a clean baseline
4. ✅ Keep **emotion consistent** and read a **complete sentence** with steady pace and volume
5. ✅ **Leave clean original audio unprocessed by default** (keep denoising and VAD off); for clips longer than 6 seconds, use **manual waveform trimming** to select a 3–6 second clean phrase; only expand "Advanced Audio Processing" when there is obvious noise or long blank margins
6. ✅ Transcribe the **reference text word-for-word** and preview the result
7. ❌ Never use low-quality, mechanical/metallic legacy synthetic voices as reference audio
8. ❌ Do not use overly long reference audio (hard limit 30s; keep **under 8s**, especially on NPU devices)
9. ❌ Never manually slice out natural pauses in the middle of a sentence

---

<a name="简体中文"></a>

# 简体中文

> 📅 **最后修订：2026-12-06**（适配 CloneTTS 0.9.0 · 24 kHz 原生声学链路 / 44.1 & 48 kHz 抗混叠无损转换 / 采样率规格提示 / 手动波形裁剪 / 清晰原声默认免加工 / RMS 只升不降 / 24 kHz RNNoise 降噪）

> 本文档面向 CloneTTS 用户，帮助你理解如何挑选和制作高质量的参考音频，以获得最佳的自定义音色合成效果。
>
> ⚠️ **合规与声音权提醒**：请仅使用本人录音、已获权利人明确合法授权的音频素材，或开源合规（如 CC0 / 公共领域许可）的语音样本作为参考音频，严禁未经授权使用他人声音。

---

## 一、参考音频的作用原理

CloneTTS 的语音克隆基于 **零样本学习**（Zero-Shot）：模型通过一段参考音频，同时提取两类信息：

1. **音色特征**（Timbre）：声带特性、共鸣腔体特征、音质纹理
2. **韵律模式**（Prosody）：语速节奏、停顿习惯、语调起伏、气息感

模型会把这两类信息“印刻”到生成的语音中。因此，**参考音频的质量直接决定合成效果的上限**。

---

## 二、挑选参考音频的核心原则

### 2.1 到底该用真人录音还是高质量合成语音？

**核心结论：完美的真人录音决定了克隆效果的“最高上限”，而高质量合成语音则是保证声音纯净度的“安全底线”。**

**1. 为什么我们始终追求“真人录音”？**
人类自然语言中包含着机器极难模拟的**微特征**（如呼吸的气息感、声带在不同情绪下的共振缝隙、抑扬顿挫的话语张力）。如果您能提供一段**极致干净、毫无环境回音**的真人原声，它克隆出的专属音色绝对会比任何机器发声都要生动、饱满、有灵魂。如果长期用机器干音来做样本，便容易丢失这份灵动感，带来机械或播音腔。

**2. 解答困惑：为什么有时觉得用高质量 TTS 克隆的效果“好像更好听”？**
在不少用户的实际体验中，反而觉得用高质量商业 TTS 克隆出的效果好于直接用手机录制。这并非因为机器本身比人强，而是由**“环境声学污染”**造成的客观现象：
- **普通真人录音（极易翻车）**：大多数人在卧室或客厅随手拿起手机录音，由于普通房间没有做过专业吸音，不可避免地会录下**环境底噪**和致命的**空间反射回音（空间混响）**。CloneTTS 的零样本模型极其敏感，它会把这些回声和反射杂音当作“您的发音特点”一并保留，导致生成的人声像是在“空旷浴室”或“劣质通道”里说话。
- **高质量合成语音（稳定保底）**：顶尖商业 TTS 生成的干声，其物理混响和底噪几乎为零，模型能轻松提取出干净的频率声线，因此不容易翻车。

**【终极指引策略】：**
- **追求极致生动（首选方案）**：优先准备高质量的**真人干声**——在衣帽间（挂满衣物可吸收室内回音）或紧闭车窗的安静车内等极低混响环境亲自采音（手机贴近嘴边并注意防喷麦），或使用已获明确合法授权的录音素材与开源合规语音数据集。
- **追求省事与纯净音质（有效备选）**：如果物理环境难以避免回音，或只想快速获得清晰稳定的听书音色，用顶级神经 TTS 生成一段 3~5 秒极其明彻的干音作为“纯净底模”，是非常安全稳妥的低门槛替代方案。

### 2.2 情绪保持一致

**一段参考音频只应包含一种情绪状态。**

模型在提取韵律模式时，会对整段音频做“平均化”处理。如果同一段音频中混合了多种情绪：
- 前半段平静 + 后半段激动 → 模型学到一个“不平不激”的奇怪折中韵律
- 忽高忽低的语调 → 模型困惑，输出不稳定

**正确做法**：为不同情绪准备不同的参考音频，通过切换音色来实现风格变化：

| 音色名称 | 参考音频情绪 | 适用场景 |
|---------|------------|---------|
| 晓伊-平和 | 平静、自然 | 新闻、说明文 |
| 晓伊-开心 | 轻快、愉悦 | 对话、轻松内容 |
| 晓伊-严肃 | 低沉、稳重 | 正式场合、庄严内容 |

### 2.3 语调平稳，避免大幅波动

理想的参考音频应该是 **平和、稳定** 的朗读状态：
- ✅ 语速匀称，没有突然加速/减速
- ✅ 音量均匀，没有突然变大/变小
- ✅ 语调自然，不夸张不做作
- ❌ 避免：大笑、哭泣、叹气、惊呼等强烈情绪表达
- ❌ 避免：念到一半改口、卡顿、口误

### 2.4 环境安静，无底噪

底噪（空调声、风扇声、环境嘈杂音）会被模型当作“说话人特征”的一部分学习进去，导致生成的语音也带有类似的背景噪声。

- ✅ 在安静的室内录制，关闭空调/风扇
- ✅ 使用近场麦克风（手机贴近嘴巴 20~30 cm）
- ✅ 使用本人干声录制、已获明确授权的录音素材或开源合规（CC0/公共领域）语音样本
- ❌ 避免：户外录音、嘈杂环境
- ❌ 避免：带有背景音乐的音频

> 虽然 CloneTTS 在导入/编辑页的「高级音频处理（可选）」中内置了支持 **24 kHz 的 RNNoise 神经网络降噪**，但降噪本质仍是“减法处理”，去除噪声的同时难免损失一部分语音细节。**清晰原声默认建议直接保留、无需加工，仅在原声存在明显底噪时再按需开启降噪补救。**

### 2.5 用 App 内置录音机自己采音

如果手头没有现成的干净素材，也可以直接用 CloneTTS 的**内置录音机**录制（“音色大厅 → 右上角 `⋮` → 添加本地音色 → 录音室采音”）：

- 录音以 **44,100 Hz AAC 高保真**采集，尽量避免压缩伪影；导入后自动经抗混叠重采样归一化至 **24 kHz 原生采样率**供模型使用（见第四节）。
- **建议控制在 8 秒以内**（3~6 秒最佳），录完可当场回听，不满意可反复重录，满意再保存。
- 录音同样遵循本文全部原则：选一个**低混响、无底噪**的环境（衣帽间、安静车内等），手机贴近嘴边（防喷麦），情绪平稳、语句完整。

---

## 三、时长选择

### 3.1 并非越长越好

这是最常见的误区。参考音频 **不是越长效果越好**。

模型对参考音频的利用方式是通过 **cross-attention**（交叉注意力）机制进行全局关注：
- **3 秒**：已经足够提取清晰的音色和基本韵律
- **3~6 / 5~8 秒**：韵律模式更完整，是质量与性能的黄金区间
- **10 秒以上**：韵律信息开始冗余，推理时间显著增加
- **20~30 秒**：增加的信息量微乎其微，却大幅拖慢速度

### 3.2 推荐时长

| 场景 | 推荐时长 | 说明 |
|------|---------|------|
| 手机端快速体验 | **3~5 秒** | 速度最快，效果已经很好 |
| 追求高质量 | **5~8 秒** | 韵律更自然，推荐的黄金区间 |
| 手动波形裁剪建议 | **3~6 秒** | 导入超过 6 秒的素材时，App 会提示手动波形裁剪 |
| 建议上限 | **8 秒** | 兼顾效果与速度的实用上限 |
| 硬上限 | 30 秒 | App 硬限制，超过此时长会被拒绝 |

> ⭐ **为什么强调“尽量不超过 8 秒（3~6 秒最佳）”？**
> 除了过长的参考音频会拖慢每一段的合成速度之外，在开启了 **NPU 硬件加速**（部分高通骁龙旗舰机型可用）的设备上，参考音频越长，单段需要处理的数据量越大，遇到超长文本段落时就越容易**超出 NPU 的桶上限而临时回退到 CPU 演算**（该段稍慢，不会断流）。把参考音频控制在 **3~6 秒**（不超过 8 秒），既能保证音色与韵律质量，又能把这种回退降到极低。

### 3.3 时长影响推理速度

参考音频时长直接影响每次生成的延迟——模型需要对参考音频做编码和注意力计算。无论使用 CPU 还是 NPU，时长过长都会拖慢每句合成速度，因此 **3~6 秒**（最多不超过 8 秒）是最省心的区间。

---

## 四、音频格式与 24 kHz 原生链路

### 4.1 对齐 24 kHz 原生声学链路（0.9.0 全面升级）

自 **CloneTTS 0.9.0** 起，参考音频处理已全面升级至与 ZipVoice / Vocos 声码器一致的 **24 kHz 原生格式**：

| 参数 | 目标值 |
|------|-------|
| 采样率 | **24,000 Hz**（24 kHz 原音零重采样无损直通；44.1 kHz / 48 kHz 经抗混叠加窗 Sinc 滤波干净降采样） |
| 位深 | **16-bit** |
| 声道 | **单声道** |
| 响度 | **只升不降（保底 RMS 0.10，约 -20 dBFS）**，带 `0.98` 峰值防削波 |

这意味着：
- **24 kHz 原生直通**：24 kHz 棚录参考音零重采样无损直通，完整保留高达 **12 kHz** 的高频泛音与空气感；
- **44.1 / 48 kHz 抗混叠无损转换**：高规格录音通过抗混叠加窗 Sinc 滤波干净降采样至 24 kHz，不会产生线性插值混叠毛刺；
- **采样率规格提示**：新建与编辑音色页会直观显示音频当前的采样率与规格信息，方便第一时间识别低采样率素材；
- **RMS 只升不降**：原本响度正常的棚录原声（如 `-17 dBFS`）不会被强行压低，仅对偏轻的录音提拉至 `RMS 0.10` 并以 `0.98` 峰值限制防止爆音削波；
- 请避免使用低于 16 kHz 的低规格音频（尤其是 8 kHz 电话音质），高频细节严重缺失会导致克隆音色发闷。

### 4.2 支持的输入格式

App 支持常见音频格式：**WAV、MP3、M4A、FLAC、OGG**。选择任意格式即可，App 会自动解码和转换。

---

## 五、手动波形裁剪与静音处理

### 5.1 手动波形裁剪（0.9.0 新增）

0.9.0 取消了默认强制自动截断，在新建与编辑音色页均提供直观的**手动波形裁剪**：
- 导入超过 **6 秒**的音频时，界面会给出裁剪建议（推荐截取 3~6 秒精华片段），默认完整保留原音不做强制裁剪；
- 可直接在波形上拖动起止点框选干净完整的语句、随时试听截取片段，不满意可一键「恢复原始音频」还原完整原音。

### 5.2 首尾静音与中间停顿

- **首尾静音**：录音前后的大段空白不携带任何信息，只会拖慢推理速度。推荐优先用导入页自带的**手动波形裁剪**去掉首尾空白；若仍有明显空白，可展开「高级音频处理（可选）」按需开启静音裁剪（VAD）。
- **中间停顿（不要去除）**：说话过程中的自然停顿和换气是韵律信息的重要组成部分。如果手动剪掉所有中间停顿，模型学到的韵律会急促生硬、缺乏呼吸感。

---

## 六、导入后的加工处理

将参考音频添加为音色后，App 会自动完成 **24 kHz 原生格式归一化**。对于清晰棚录/高质量原声，**默认免加工直接保留即可**；降噪与静音裁剪均**默认关闭**并收纳在「高级音频处理（可选）」折叠区中，仅在确有需要时手动展开：

### 6.1 处理流程

```
原始音频（WAV / MP3 / M4A / FLAC / OGG）
  ↓ ① [可选] 手动波形裁剪（>6 秒自动推荐 3~6 秒黄金片段，支持片段试听与随时还原完整原音）
  ↓ ② 自动格式归一化：24 kHz 原生直通或 44.1/48 kHz 抗混叠重采样 / 单声道 / 只升不降 RMS 保底 0.10
  ↓ ③ [高级·默认关闭] 24 kHz 神经网络降噪（RNNoise，仅明显底噪时开启）
  ↓ ④ [高级·默认关闭] 静音裁剪（VAD，仅首尾大段空白时开启）
  → 保存为最终 24 kHz 参考音频
```

### 6.2 24 kHz RNNoise 降噪等级选择

| 等级 | 处理强度 | 适用场景 |
|------|---------|---------|
| **关闭（默认）** | 不处理 | 录音室级别/干净干声（清晰原声强烈建议保持关闭） |
| **轻度** | 单遍降噪 | 轻微底噪（安静房间录制） |
| **标准** | 双遍降噪 | 明显底噪（空调/风扇声） |
| **强力** | 三遍降噪 | 较大底噪（户外/嘈杂环境） |

> 0.9.0 的 RNNoise 降噪已全面适配 **24 kHz** 参考音链路，相比旧版 16 kHz 保留了更多高频清晰度，但仍属补救手段。优先使用干净原声始终效果最好。

### 6.3 静音裁剪（VAD）与还原

在高级面板中开启静音裁剪后，App 会自动去除首尾空白静音而保留中间自然停顿，并显示处理统计（例如 `5.20s → 3.85s (去静音26%), 已降噪(标准)`）。若对结果不满意，随时点击「恢复原始音频」即可回退到导入时的完整原音。

---

## 七、快速上手清单

1. ✅ 准备一段 **3~8 秒**（**3~6 秒最佳**）极度干净的真人语音（建议在衣帽间、安静车内等低混响环境自行录制，或使用已获明确授权 / 开源合规的干净干声素材）
2. ✅ 留意导入页的**采样率规格提示**，优先选用 **24 kHz**（原生直通）或 **44.1 / 48 kHz**（抗混叠无损转换）素材，避免 8 kHz 电话音质
3. ✅ 若录音环境回音难以避免，可使用**高质量神经合成干声**作为稳定保底替代
4. ✅ 确保**情绪一致**、**语句完整**，语速和音量平稳自然
5. ✅ **清晰原声默认免加工直接保留**（不要盲目开启降噪和自动静音裁剪）；超过 6 秒的素材优先用**手动波形裁剪**框选 3~6 秒精华片段；仅在原声有明显底噪或首尾大段空白时，再展开「高级音频处理（可选）」按需开启
6. ✅ 一字不差地填写参考文本并试听效果，不满意就换一段参考音频再试
7. ❌ 绝对不要使用低劣、带有明显机械电子杂音的老旧模型合成音作为参考
8. ❌ 不要追求超长参考音频（硬上限 30 秒，建议控制在 **8 秒以内**，NPU 机型更易减少回退）
9. ❌ 不要手动剪掉说话中间的自然停顿
