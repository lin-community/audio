# audio

[English](README.md) | 简体中文

面向 [Lin](https://github.com/linlang-dev/lin) 编程语言的纯 Lin 音频缓冲区、RIFF WAVE 编解码器、RFC 9639 FLAC 无损编解码器、RFC 3533 Ogg 容器与 DSP 处理管线。

零外部依赖、零 FFI（`[pure]`），需要 Lin `>= 0.22.0`，兼容多目标（`native` 与 `wasm32-wasi`）。

## 功能特性

- **核心音频缓冲区（`src/buffer.lin`）**：
  - `AudioBuffer`（范围 `[-1.0, 1.0]` 的交错 `F64` 采样）与结构化 `AudioError`。
  - `NewBuffer`、`Silence`、`FrameCount`、`DurationSeconds`、`Peak`、`Rms`、`ToMono`、`ToStereo`、`Trim`、`Concat`、`Mix`、`MixInto`（原地混合）、`ApplyGain`、`Normalize`。
  - 动态大小采样列表通过直接 `Push` 循环构建（当前 `List[T]` 尚无预留容量/批量追加 API）；`MixInto` 与重采样器避免逐帧分配。
- **RIFF WAVE 编解码器（`src/wav.lin`）**：
  - `InspectWav`、`DecodeWav`、`EncodeWav8`、`EncodeWav16`、`EncodeWav24`、`EncodeWav32`、`EncodeWav32Float`、`EncodeWav64Float`。
  - 支持 8 位无符号 PCM、16/24/32 位有符号小端 PCM、IEEE 754 32 位与 64 位浮点（`formatTag = 3`），以及经过校验的 `WAVE_FORMAT_EXTENSIBLE`（校验 `cbSize` 与 fmt 块匹配、非零 `validBits <= 容器位宽` 以及完整 `KSDATAFORMAT_SUBTYPE` GUID 含 Data1 高字节）。
  - 安全跳过未知块（`LIST`、`INFO`、`JUNK`、`fact` 等），严格执行边界与 RIFF 字对齐校验，与 Python 标准库 `wave` 逐位一致，并显式拒绝不支持的格式标签或位深。
- **RFC 9639 FLAC 无损编解码器（`src/flac.lin`）**：
  - 查表驱动的 CRC-8（`0x07`）、CRC-16（`0x8005`）与 RFC 1321 MD5 音频签名（`FlacCrc8`、`FlacCrc16`、`FlacMd5`），采用竞争安全的原子比较交换懒加载缓存表及无阻塞独立构建回退。
  - **解码器（`InspectFlac`、`DecodeFlac`）**：支持 `fLaC` 魔数、`STREAMINFO` 与元数据块跳过、帧头同步（`0x3FFE`）、UTF-8 编码帧/采样编号、Independent/LeftSide/RightSide/MidSide 声道去相关、全部 4 种字帧类型（`CONSTANT`、`VERBATIM`、0..4 阶 `FIXED`、任意阶量化系数与移位 `LPC`、wasted bits）、`RICE` 与 `RICE2`（含转义分区），以及严格的 CRC-8 / CRC-16 / MD5 校验。使用 64 位 MSB 优先预取位读取器与前导零一元解码，并实时重建 FIXED/LPC 采样而无需临时残差列表。
  - **编码器（`EncodeFlac`、`EncodeFlacWithOptions`）**：输出符合 RFC 9639 的 FLAC 流，带有效 MD5、`CONSTANT` / `FIXED`（0..4）/ `VERBATIM` 字帧、自适应 `RICE`/`RICE2` 分区编码、立体声去相关（`Auto` / `Independent` / `MidSide` / `LeftSide` / `RightSide`）以及 CRC-8/CRC-16 校验和。
- **RFC 3533 Ogg 容器（`src/ogg.lin`）**：
  - 精确的非反射 OggS CRC-32（`0x04C11DB7`）及竞争安全懒加载 256 项查找表，`OggPage` 编解码器（`EncodeOggPage`、`DecodeOggPageAt`、`DecodeOggPages`），支持 BOS/EOS/CONTINUED 标志、granule 位置、分段 lacing 与 CRC 校验。
  - `DecodeOggPages` / `DecodeOggPacketStream` 校验单逻辑比特流序列号连续性与 RFC 3533 页序号递增（含 32 位回绕 `0xFFFFFFFF -> 0`），拒绝混合序列号、重复、缺失及乱序页。
  - `OggPacketStream`（`NewOggPacketStream`、`DecodeOggPacketStream`）支持跨多页包封帧与重组（包括超过 255B 与 65025B 的大包）以及单缓冲区页编码。
  - Ogg 页头字段直接从源字节缓冲区原地解析（无额外头暂存分配）；每个解码得到的 `OggPage` 拥有其分段表与载荷副本以维持值类型 API。字节区间拷贝使用集中的直接索引循环（当前标准库 `List[T]` 尚无预留容量/批量追加 API）；编解码器保持纯 Lin 且无 FFI。
- **DSP 处理管线（`src/dsp.lin`）**：
  - 波形发生器：`Sine`、`Square`、`Sawtooth`、`Triangle`、`WhiteNoise`、`Sweep`。
  - 包络：`AdsrEnvelope`（`NewAdsr`、`ApplyAdsr`）。
  - Audio EQ Cookbook 双二阶 IIR 滤波器：`LowPass`、`HighPass`、`BandPass`、`Notch`、`PeakingEq`。
  - 重采样器：`ResampleLinear`（相位累加器）与抗混叠汉宁窗 `ResampleSinc`（可复用逐帧累加器）；有理采样率比例在约简相位数不超过 1024 时使用预计算分相 sinc 核查表，更大分母自动回退为直接逐抽头计算。
  - 频谱分析：基-2 Cooley-Tukey `Fft`、`Ifft`、`MagnitudeSpectrum`、`HannWindow`，共享 4096 点预计算余弦/正弦旋转因子表。
  - 效果与动态处理：`Delay`、`SoftClip`、`Limiter`。

## 安装

使用 Lin 包管理器添加依赖并拉取：

```bash
lin add lin-community/audio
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

```bash
lin bench . --samples 5 --format table
```

基准测试覆盖 4096 点 FFT、线性/窗函数 sinc 重采样、48 kHz WAV 16 位立体声编解码、FLAC 立体声编解码、Ogg CRC-32 / 包编解码以及非原地/原地混音（`src/audio_bench_test.lin`）。

## 开发命令

```bash
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache .
lin bench . --samples 5
lin test --target wasm32-wasi --no-cache .
```

## 许可证

基于 [Apache License 2.0](LICENSE) 开源。
