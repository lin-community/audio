# audio

English | [简体中文](README.zh-CN.md)

Pure-Lin audio buffer, RIFF WAVE codec, RFC 9639 FLAC lossless codec, RFC 3533 Ogg container, and DSP pipeline for the [Lin](https://github.com/linlang-dev/lin) programming language.

Zero external dependencies, zero FFI (`[pure]`), requires Lin `>= 0.22.0`, and cross-target compatible (`native` & `wasm32-wasi`).

## Features

- **Core Audio Buffer (`src/buffer.lin`)**:
  - `AudioBuffer` (interleaved `F64` samples in `[-1.0, 1.0]`) and structured `AudioError`.
  - `NewBuffer`, `Silence`, `FrameCount`, `DurationSeconds`, `Peak`, `Rms`, `ToMono`, `ToStereo`, `Trim`, `Concat`, `Mix`, `MixInto` (in-place blending), `ApplyGain`, `Normalize`.
  - Pre-sized output buffers with SIMD `F64x2` gain/mixing kernels in `Mix`, `MixInto`, and `ApplyGain`.
- **RIFF WAVE Codec (`src/wav.lin`, `src/wav_encode.lin`)**:
  - `InspectWav`, `DecodeWav`, `EncodeWav8`, `EncodeWav16`, `EncodeWav24`, `EncodeWav32`, `EncodeWav32Float`, `EncodeWav64Float`.
  - Supports 8-bit unsigned PCM, 16/24/32-bit signed little-endian PCM, IEEE 754 32-bit and 64-bit float (`formatTag = 3`), and validated `WAVE_FORMAT_EXTENSIBLE` (cbSize fits fmt chunk, non-zero validBits <= container bits, full KSDATAFORMAT_SUBTYPE GUID including Data1 high bytes).
  - Safely skips unknown chunks (`LIST`, `INFO`, `JUNK`, `fact`, etc.) with strict bounds and RIFF word-alignment validation, matching Python stdlib `wave` bit-for-bit, and rejects unsupported format tags/bit depths explicitly.
- **RFC 9639 FLAC Lossless Codec (`src/flac.lin`, `src/flac_decode.lin`, `src/flac_encode.lin`, `src/flac_encode_subframe.lin`)**:
  - Table-driven CRC-8 (`0x07`), CRC-16 (`0x8005`), and streaming RFC 1321 MD5 audio signature (`FlacCrc8`, `FlacCrc16`, `FlacMd5`), using race-safe atomic-compare-exchange lazy table caches with a non-blocking independent-build fallback and `.rodata` MD5 round constants.
  - **Decoder (`InspectFlac`, `DecodeFlac`)**: `fLaC` magic, `STREAMINFO` + metadata block skipping, frame header sync (`0x3FFE`), UTF-8 coded frame/sample numbers, Independent/LeftSide/RightSide/MidSide channel decorrelation, all 4 subframe types (`CONSTANT`, `VERBATIM`, `FIXED` orders 0..4, `LPC` arbitrary order with quantized coefficients and shift, wasted bits), `RICE` & `RICE2` (including escaped partitions), and strict CRC-8 / CRC-16 / MD5 verification. Uses a 64-bit MSB-first prefetched bit reader with combined fast Rice decoding and specialized register-carried FIXED order 0..4 reconstruction without a temporary residual list.
  - **Encoder (`EncodeFlac`, `EncodeFlacWithOptions`)**: emits RFC 9639 compliant FLAC files with streaming MD5, `CONSTANT` / `FIXED` (0..4) / `VERBATIM` subframes, adaptive `RICE`/`RICE2` partition coding with a 64-bit bit writer and reusable per-stream scratch buffers, stereo decorrelation (`Auto` / `Independent` / `MidSide` / `LeftSide` / `RightSide`), and CRC-8/CRC-16 checksums.
- **RFC 3533 Ogg Container (`src/ogg.lin`)**:
  - Exact non-reflected OggS CRC-32 (`0x04C11DB7`) using safe slice-by-4 `.rodata` lookup tables (`0 unsafe`), `OggPage` encoder/decoder (`EncodeOggPage`, `DecodeOggPageAt`, `DecodeOggPages`) with BOS/EOS/CONTINUED flags, granule positions, segment lacing, and CRC verification.
  - `DecodeOggPages` / `DecodeOggPacketStream` validate single-logical-bitstream serial continuity and RFC 3533 page sequence ordering (increment by one, 32-bit wrap `0xFFFFFFFF -> 0`), rejecting mixed serials, duplicates, gaps, and out-of-order pages.
  - `OggPacketStream` (`NewOggPacketStream`, `DecodeOggPacketStream`) for multi-page packet framing and reassembly (including `>255B` and `>65025B` packets spanning multiple pages) with coalesced contiguous segment slicing and pre-sized single-buffer page encoding.
- **DSP Pipeline (`src/dsp.lin`, `src/dsp_fft.lin`, `src/dsp_resample.lin`, `src/dsp_resample_sinc.lin`, `src/dsp_resample_fallback.lin`)**:
  - Waveform generators: `Sine`, `Square`, `Sawtooth`, `Triangle`, `WhiteNoise`, `Sweep`.
  - Envelope: `AdsrEnvelope` (`NewAdsr`, `ApplyAdsr`).
  - Audio EQ Cookbook Biquad IIR filters: `LowPass`, `HighPass`, `BandPass`, `Notch`, `PeakingEq`.
  - Resamplers: SIMD `F64x2` stereo `ResampleLinear` and anti-aliased Hann-windowed `ResampleSinc` with range-reduced `< 1e-15` simultaneous `FastSinCos`, pre-normalized per-phase kernel tables (up to 1024 reduced phases), and SIMD stereo interior/fallback convolution.
  - Spectral analysis: radix-2 Cooley-Tukey `Fft`, `Ifft`, `MagnitudeSpectrum`, `HannWindow`, sharing a 4096-point precomputed cosine/sine twiddle table.
  - Effects & dynamics: `Delay`, `SoftClip`, `Limiter`.
- **Real-Time Voice 3A Pre-Processing (`src/voice_3a.lin`, `src/voice_3a_pipeline.lin`)**:
  - `AudioProcessor` DIP trait (`ProcessFrame`, `Reset`) and `PassthroughProcessor` — cleanly decouples optional loudspeaker acoustic echo cancellation (AEC) or custom DSP plugins from the pure-Lin core.
  - `VadDetector` (`VadConfig`, `VadDecision`): energy + zero-crossing-rate (ZCR) + adaptive noise floor + hangover smoothing (`0 B / 0 allocs`).
  - `SpectralAns` (`AnsConfig`): radix-2 FFT spectral-subtraction acoustic noise suppressor with reusable scratch buffers (`0 B / 0 allocs`).
  - `AutoGainControl` (`Agc`, `AgcConfig`): smooth attack/release envelope follower with noise gating and ceiling limiter (`0 B / 0 allocs`).
  - `Voice3aPipeline` (`Voice3aConfig`, `Voice3aFrameStats`): unified `VAD -> ANS -> AGC` hot path (`ProcessFrameStats`, `ProcessFrame`, `ProcessBuffer`) plus `ProcessFrameWithPre` DIP hook for optional external loudspeaker AEC plugins.

## Installation

Add `audio` to your `lin.toml`:

```toml
[dependencies]
audio = { pkg = "lin-community/audio", version = "0.2.0" }
```

```bash
lin fetch
```

## Usage

```lin
import audio

pub fun Main() -> I64 {
	// Synthesize a 440 Hz tone, apply an ADSR envelope and low-pass filter
	let tone = audio.Sine(440.0, 44100, 44100, 0.8)
	let env = audio.NewAdsr(0.02, 0.1, 0.7, 0.2)
	let shaped = audio.ApplyAdsr(tone, env, 0.8)
	let filtered = audio.LowPass(44100.0, 2000.0, 0.7071).Process(shaped)

	// Encode losslessly to FLAC and verify round-trip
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

	// Export as 16-bit RIFF WAVE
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

## Benchmarks

Measured on Apple Silicon (`aarch64-macos`, `Lin 0.22.0`, `audio 0.1.13`, `lin bench --opt speed --time 100ms --samples 3 .`):

| Benchmark | Median (`0.1.13`) | Throughput | Alloc (`0.1.13`) |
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

Voice 3A benchmarks (`audio 0.2.0`, `aarch64-macos`, `Lin 0.22.0`, `--opt speed --time 100ms --samples 3`):

| Benchmark | Median (`0.2.0`) | Throughput | Alloc (`0.2.0`) |
| --- | ---: | ---: | ---: |
| `BenchVadDetector256` | **401.6 ns** | 4.75 GB/s | **0 B / 0a** |
| `BenchVoice3aPipeline256` | **23.3 us** | 83.9 MB/s | **0 B / 0a** |
| `BenchSpectralAns256` | **23.7 us** | 82.5 MB/s | **0 B / 0a** |

> **AEC Scope Disclosure**: `audio 0.2.0` ships 100% pure-Lin `VAD`, FFT spectral-subtraction `ANS`, and smooth `AGC` with zero FFI. Full loudspeaker-to-microphone Acoustic Echo Cancellation (AEC) is intentionally optional and plugs in via the `AudioProcessor` DIP trait (`Voice3aPipeline.ProcessFrameWithPre`).

```bash
lin bench --opt speed --time 100ms --samples 3 .
```

## Development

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

## License

Licensed under the [Apache License, Version 2.0](LICENSE).
