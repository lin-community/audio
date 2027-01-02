# audio

[English](README.md) | 简体中文

面向 [Lin](https://github.com/linlang-dev/lin) 编程语言的纯 Lin 音频缓冲区、RIFF WAVE 编解码器、RFC 9639 FLAC 无损编解码器、RFC 3533 Ogg 容器与 DSP 处理管线。

零外部依赖、零 FFI（`[pure]`），需要 Lin `>= 0.22.0`，兼容多目标（`native` 与 `wasm32-wasi`）。

## 功能特性

- **核心音频缓冲区（`src/buffer.lin`）**：
  - `AudioBuffer`（范围 `[-1.0, 1.0]` 的交错 `F64` 采样）与结构化 `AudioError`。
  - `NewBuffer`、`Silence`、`FrameCount`、`DurationSeconds`、`Peak`、`Rms`、`ToMono`、`ToStereo`、`Trim`、`Concat`、`Mix`、`MixInto`（原地混合）、`ApplyGain`、`Normalize`。
  - 预分配输出缓冲区，`Mix`、`MixInto` 与 `ApplyGain` 复用 SIMD `F64x2` 增益/混音内核。
- **RIFF WAVE 编解码器（`src/wav.lin`、`src/wav_encode.lin`）**：
  - `InspectWav`、`DecodeWav`、`EncodeWav8`、`EncodeWav16`、`EncodeWav24`、`EncodeWav32`、`EncodeWav32Float`、`EncodeWav64Float`。
  - 支持 8 位无符号 PCM、16/24/32 位有符号小端 PCM、IEEE 754 32 位与 64 位浮点（`formatTag = 3`），以及经过校验的 `WAVE_FORMAT_EXTENSIBLE`（校验 `cbSize` 与 fmt 块匹配、非零 `validBits <= 容器位宽` 以及完整 `KSDATAFORMAT_SUBTYPE` GUID 含 Data1 高字节）。
  - 安全跳过未知块（`LIST`、`INFO`、`JUNK`、`fact` 等），严格执行边界与 RIFF 字对齐校验，与 Python 标准库 `wave` 逐位一致，并显式拒绝不支持的格式标签或位深。
- **RFC 9639 FLAC 无损编解码器（`src/flac.lin`、`src/flac_decode.lin`、`src/flac_encode.lin`、`src/flac_encode_subframe.lin`）**：
  - 查表驱动的 CRC-8（`0x07`）、CRC-16（`0x8005`）与流式 RFC 1321 MD5 音频签名（`FlacCrc8`、`FlacCrc16`、`FlacMd5`），采用竞争安全的原子比较交换懒加载缓存表、无阻塞独立构建回退与 `.rodata` MD5 常量表。
  - **解码器（`InspectFlac`、`DecodeFlac`）**：支持 `fLaC` 魔数、`STREAMINFO` 与元数据块跳过、帧头同步（`0x3FFE`）、UTF-8 编码帧/采样编号、Independent/LeftSide/RightSide/MidSide 声道去相关、全部 4 种字帧类型（`CONSTANT`、`VERBATIM`、0..4 阶 `FIXED`、任意阶量化系数与移位 `LPC`、wasted bits）、`RICE` 与 `RICE2`（含转义分区），以及严格的 CRC-8 / CRC-16 / MD5 校验。使用 64 位 MSB 优先预取位读取器、合并快速 Rice 解码与寄存器递推特化的 FIXED 0..4 阶重建，无需临时残差列表。
  - **编码器（`EncodeFlac`、`EncodeFlacWithOptions`）**：输出符合 RFC 9639 的 FLAC 流，支持流式 MD5、`CONSTANT` / `FIXED`（0..4）/ `VERBATIM` 字帧、基于 64 位位写入器与复用暂存缓冲的自适应 `RICE`/`RICE2` 分区编码、立体声去相关（`Auto` / `Independent` / `MidSide` / `LeftSide` / `RightSide`）以及 CRC-8/CRC-16 校验和。
- **RFC 3533 Ogg 容器（`src/ogg.lin`）**：
  - 精确的非反射 OggS CRC-32（`0x04C11DB7`），采用安全 slice-by-4 `.rodata` 查找表（`0 unsafe`）；`OggPage` 编解码器（`EncodeOggPage`、`DecodeOggPageAt`、`DecodeOggPages`）支持 BOS/EOS/CONTINUED 标志、granule 位置、分段 lacing 与 CRC 校验。
  - `DecodeOggPages` / `DecodeOggPacketStream` 校验单逻辑比特流序列号连续性与 RFC 3533 页序号递增（含 32 位回绕 `0xFFFFFFFF -> 0`），拒绝混合序列号、重复、缺失及乱序页。
  - `OggPacketStream`（`NewOggPacketStream`、`DecodeOggPacketStream`）支持跨多页包封帧与重组（包括超过 255B 与 65025B 的大包），通过连续分段合并切片与预分配单缓冲区页编码减少内存分配。
- **DSP 处理管线（`src/dsp.lin`、`src/dsp_fft.lin`、`src/dsp_resample.lin`、`src/dsp_resample_sinc.lin`、`src/dsp_resample_fallback.lin`）**：
  - 波形发生器：`Sine`、`Square`、`Sawtooth`、`Triangle`、`WhiteNoise`、`Sweep`。
  - 包络：`AdsrEnvelope`（`NewAdsr`、`ApplyAdsr`）。
  - Audio EQ Cookbook 双二阶 IIR 滤波器：`LowPass`、`HighPass`、`BandPass`、`Notch`、`PeakingEq`。
  - 重采样器：SIMD `F64x2` 立体声 `ResampleLinear` 与抗混叠汉宁窗 `ResampleSinc`，采用范围约简 `< 1e-15` 同步 `FastSinCos`、预归一化分相 sinc 核查表（最多 1024 相位）及 SIMD 立体声内点/回退卷积。
  - 频谱分析：基-2 Cooley-Tukey `Fft`、`Ifft`、`MagnitudeSpectrum`、`HannWindow`，共享 4096 点预计算余弦/正弦旋转因子表。
  - 效果与动态处理：`Delay`、`SoftClip`、`Limiter`。
- **实时语音 3A 预处理管线（`src/voice_3a.lin`、`src/voice_3a_pipeline.lin`）**：
  - `AudioProcessor` 依赖倒置契约（`ProcessFrame`、`Reset`）与 `PassthroughProcessor`：为可选扬声器回声消除（AEC）或自定义 DSP 插件提供无 FFI 耦合的扩展点。
  - `VadDetector`（`VadConfig`、`VadDecision`）：能量 + 过零率（ZCR）+ 自适应底噪 + 尾音保持（hangover）实时语音活动检测（`0 B / 0 allocs`）。
  - `SpectralAns`（`AnsConfig`）：基于可复用暂存缓冲的基-2 FFT 谱减法降噪器（`0 B / 0 allocs`）。
  - `AutoGainControl`（`Agc`、`AgcConfig`）：平滑起音/释放自动增益控制，内置噪声门限与限幅保护（`0 B / 0 allocs`）。
  - `Voice3aPipeline`（`Voice3aConfig`、`Voice3aFrameStats`）：统一 `VAD -> ANS -> AGC` 零分配热路径（`ProcessFrameStats`、`ProcessFrame`、`ProcessBuffer`），并通过 `ProcessFrameWithPre` 接入可选外部 AEC 预处理器。

## 安装

在 `lin.toml` 中添加依赖：

```toml
[dependencies]
audio = { pkg = "lin-community/audio", version = "0.2.0" }
```

```bash
lin fetch
```

## 使用示例

```lin
import audio

pub fun Main() -> I64 {
	// 合成 440 Hz 正弦波，施加 ADSR 包络与低通滤波器
	let tone = audio.Sine(440.0, 44100, 44100, 0.8)
	let env = audio.NewAdsr(0.02, 0.1, 0.7, 0.2)
	let shaped = audio.ApplyAdsr(tone, env, 0.8)
	let filtered = audio.LowPass(44100.0, 2000.0, 0.7071).Process(shaped)

	// 无损编码为 FLAC 并验证往返解码
	let flacBytes = match audio.EncodeFlac(filtered) {
		.Ok(b) => b
		.Err(e) => {
			Println(e.Message())
			return 1
		}
	}
	let decoded = match audio.DecodeFlac(flacBytes) {
		.Ok(buf) => buf
		.Err(e) => {
			Println(e.Message())
			return 1
		}
	}

	// 导出为 16 位 RIFF WAVE
	let wavBytes = match audio.EncodeWav16(decoded) {
		.Ok(b) => b
		.Err(e) => {
			Println(e.Message())
			return 1
		}
	}
	Println("Encoded FLAC=${flacBytes.Len()}B, WAV16=${wavBytes.Len()}B, frames=${decoded.FrameCount()}")
	0
}
```

## 基准测试

实测环境：Apple Silicon（`aarch64-macos`，`Lin 0.22.0`，`audio 0.1.13`，`lin bench --opt speed --time 100ms --samples 3 .`）：

| 基准项 | 中位数（`0.1.13`） | 吞吐 | 内存分配（`0.1.13`） |
| --- | ---: | ---: | ---: |
| `BenchAudioMixInto10k` | **3.2 us** | 47.15 GB/s | 0 B / 0a |
| `BenchAudioMix10k` | **7.4 us** | 20.01 GB/s | 156.3 KB / 2a |
| `BenchResampleLinear48kTo44100` | **11.0 us** | 6.00 GB/s | 63.4 KB / 2a |
| `BenchResampleSinc16kTo8k` | **20.4 us** | 764.5 MB/s | 9.1 KB / 16a |
| `BenchOggPacketDecode16KiB` | **36.6 us** | 427.0 MB/s | 32.8 KB / 14a |
| `BenchOggPacketEncode16KiB` | **37.9 us** | 412.5 MB/s | 32.7 KB / 11a |
| `BenchWavDecode16Stereo48k` | **43.1 us** | 1.04 GB/s | 187.5 KB / 2a |
| `BenchWavEncode16Stereo48k` | **96.0 us** | 476.7 MB/s | 47.0 KB / 2a |
| `BenchFft4096` | **128.0 us** | 488.4 MB/s | 64.1 KB / 4a |
| `BenchOggCrc32_64KiB` | **129.7 us** | 481.8 MB/s | 0 B / 0a |
| `BenchFlacDecodeStereo16` | **137.2 us** | 7.1 MB/s | 48.8 KB / 27a |
| `BenchResampleSinc44100To32000` | **144.9 us** | 464.5 MB/s | 91.0 KB / 16a |
| `BenchFlacEncodeStereo16` | **609.5 us** | 6.4 MB/s | 59.4 KB / 29a |
| `BenchResampleSinc44100To32001Fallback` | **1.3 ms** | 52.7 MB/s | 50.1 KB / 4a |

语音 3A 基准（`audio 0.2.0`，`aarch64-macos`，`Lin 0.22.0`，`--opt speed --time 100ms --samples 3`）：

| 基准项 | 中位数（`0.2.0`） | 吞吐 | 内存分配（`0.2.0`） |
| --- | ---: | ---: | ---: |
| `BenchVadDetector256` | **401.6 ns** | 4.75 GB/s | **0 B / 0a** |
| `BenchVoice3aPipeline256` | **23.3 us** | 83.9 MB/s | **0 B / 0a** |
| `BenchSpectralAns256` | **23.7 us** | 82.5 MB/s | **0 B / 0a** |

> **AEC 范围说明**：`audio 0.2.0` 在纯 Lin 零 FFI 内核中内置 `VAD`、FFT 谱减法 `ANS` 与平滑 `AGC`；面向扬声器-麦克风硬件回路的完整声学回声消除（AEC）作为可选插件通过 `AudioProcessor` 依赖倒置契约（`Voice3aPipeline.ProcessFrameWithPre`）按需注入。

```bash
lin bench --opt speed --time 100ms --samples 3 .
```

## 开发命令

```bash
lin fmt --check .
lin check --deny-warnings --include-tests .
lin test --no-cache .
lin test --no-cache --opt speed .
lin test --no-cache --race .
lin test --no-cache --ubsan .
lin bench --opt speed --time 100ms --samples 3 .
lin test --target wasm32-wasi --no-cache .
```

## 许可证

基于 [Apache License 2.0](LICENSE) 开源。
