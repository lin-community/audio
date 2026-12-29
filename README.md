# audio

English | [简体中文](README.zh-CN.md)

Pure-Lin audio buffer, RIFF WAVE codec, RFC 9639 FLAC lossless codec, RFC 3533 Ogg container, and DSP pipeline for the [Lin](https://github.com/linlang-dev/lin) programming language.

Zero external dependencies, zero FFI (`[pure]`), requires Lin `>= 0.22.0`, and cross-target compatible (`native` & `wasm32-wasi`).

## Features

- **Core Audio Buffer (`src/buffer.lin`)**:
  - `AudioBuffer` (interleaved `F64` samples in `[-1.0, 1.0]`) and structured `AudioError`.
  - `NewBuffer`, `Silence`, `FrameCount`, `DurationSeconds`, `Peak`, `Rms`, `ToMono`, `ToStereo`, `Trim`, `Concat`, `Mix`, `MixInto` (in-place blending), `ApplyGain`, `Normalize`.
  - Pre-sized output buffers with SIMD `F64x2` gain/mixing kernels in `Mix`, `MixInto`, and `ApplyGain`.
- **RIFF WAVE Codec (`src/wav.lin`)**:
  - `InspectWav`, `DecodeWav`, `EncodeWav8`, `EncodeWav16`, `EncodeWav24`, `EncodeWav32`, `EncodeWav32Float`, `EncodeWav64Float`.
  - Supports 8-bit unsigned PCM, 16/24/32-bit signed little-endian PCM, IEEE 754 32-bit and 64-bit float (`formatTag = 3`), and validated `WAVE_FORMAT_EXTENSIBLE` (cbSize fits fmt chunk, non-zero validBits <= container bits, full KSDATAFORMAT_SUBTYPE GUID including Data1 high bytes).
  - Safely skips unknown chunks (`LIST`, `INFO`, `JUNK`, `fact`, etc.) with strict bounds and RIFF word-alignment validation, matching Python stdlib `wave` bit-for-bit, and rejects unsupported format tags/bit depths explicitly.
- **RFC 9639 FLAC Lossless Codec (`src/flac.lin`)**:
  - Table-driven CRC-8 (`0x07`), CRC-16 (`0x8005`), and streaming RFC 1321 MD5 audio signature (`FlacCrc8`, `FlacCrc16`, `FlacMd5`), using race-safe atomic-compare-exchange lazy table caches with a non-blocking independent-build fallback and `.rodata` MD5 round constants.
  - **Decoder (`InspectFlac`, `DecodeFlac`)**: `fLaC` magic, `STREAMINFO` + metadata block skipping, frame header sync (`0x3FFE`), UTF-8 coded frame/sample numbers, Independent/LeftSide/RightSide/MidSide channel decorrelation, all 4 subframe types (`CONSTANT`, `VERBATIM`, `FIXED` orders 0..4, `LPC` arbitrary order with quantized coefficients and shift, wasted bits), `RICE` & `RICE2` (including escaped partitions), and strict CRC-8 / CRC-16 / MD5 verification. Uses a 64-bit MSB-first prefetched bit reader with combined fast Rice decoding and specialized register-carried FIXED order 0..4 reconstruction without a temporary residual list.
  - **Encoder (`EncodeFlac`, `EncodeFlacWithOptions`)**: emits RFC 9639 compliant FLAC files with streaming MD5, `CONSTANT` / `FIXED` (0..4) / `VERBATIM` subframes, adaptive `RICE`/`RICE2` partition coding with a 64-bit bit writer and reusable per-stream scratch buffers, stereo decorrelation (`Auto` / `Independent` / `MidSide` / `LeftSide` / `RightSide`), and CRC-8/CRC-16 checksums.
- **RFC 3533 Ogg Container (`src/ogg.lin`)**:
  - Exact non-reflected OggS CRC-32 (`0x04C11DB7`) using safe slice-by-4 `.rodata` lookup tables (`0 unsafe`), `OggPage` encoder/decoder (`EncodeOggPage`, `DecodeOggPageAt`, `DecodeOggPages`) with BOS/EOS/CONTINUED flags, granule positions, segment lacing, and CRC verification.
  - `DecodeOggPages` / `DecodeOggPacketStream` validate single-logical-bitstream serial continuity and RFC 3533 page sequence ordering (increment by one, 32-bit wrap `0xFFFFFFFF -> 0`), rejecting mixed serials, duplicates, gaps, and out-of-order pages.
  - `OggPacketStream` (`NewOggPacketStream`, `DecodeOggPacketStream`) for multi-page packet framing and reassembly (including `>255B` and `>65025B` packets spanning multiple pages) with coalesced contiguous segment slicing and pre-sized single-buffer page encoding.
- **DSP Pipeline (`src/dsp.lin`)**:
  - Waveform generators: `Sine`, `Square`, `Sawtooth`, `Triangle`, `WhiteNoise`, `Sweep`.
  - Envelope: `AdsrEnvelope` (`NewAdsr`, `ApplyAdsr`).
  - Audio EQ Cookbook Biquad IIR filters: `LowPass`, `HighPass`, `BandPass`, `Notch`, `PeakingEq`.
  - Resamplers: SIMD `F64x2` stereo `ResampleLinear` and anti-aliased Hann-windowed `ResampleSinc` with range-reduced `< 1e-15` simultaneous `FastSinCos`, pre-normalized per-phase kernel tables (up to 1024 reduced phases), and SIMD stereo interior/fallback convolution.
  - Spectral analysis: radix-2 Cooley-Tukey `Fft`, `Ifft`, `MagnitudeSpectrum`, `HannWindow`, sharing a 4096-point precomputed cosine/sine twiddle table.
  - Effects & dynamics: `Delay`, `SoftClip`, `Limiter`.

## Installation

Add `audio` to your `lin.toml`:

```toml
[dependencies]
audio = { pkg = "lin-community/audio", version = "0.1.11" }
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

Measured on Apple Silicon (`aarch64-macos`, `Lin 0.22.0-rc.1`, `lin bench --opt speed --samples 5 --time 300ms .`):

| Benchmark | `0.1.10` | `0.1.11` | Speedup | Throughput | Alloc (`0.1.11`) |
| --- | ---: | ---: | ---: | ---: | ---: |
| `BenchAudioMix10k` | 155.7 us | **7.5 us** | **20.8×** | 19.79 GB/s | 156.3 KB / 2a |
| `BenchResampleLinear48kTo44100` | 75.4 us | **10.7 us** | **7.05×** | 6.17 GB/s | 63.4 KB / 2a |
| `BenchWavDecode16Stereo48k` | 274.3 us | **41.2 us** | **6.66×** | 1.09 GB/s | 187.5 KB / 2a |
| `BenchResampleSinc44100To32000` | 350.5 us | **138.9 us** | **2.52×** | 484.5 MB/s | 91.0 KB / 16a |
| `BenchFlacDecodeStereo16` | 255.8 us | **132.5 us** | **1.93×** | 7.4 MB/s | 48.8 KB / 27a |
| `BenchOggPacketEncode16KiB` | 66.3 us | **36.7 us** | **1.81×** | 425.9 MB/s | 32.7 KB / 11a |
| `BenchWavEncode16Stereo48k` | 148.8 us | **89.1 us** | **1.67×** | 513.9 MB/s | 47.0 KB / 2a |
| `BenchOggPacketDecode16KiB` | 59.2 us | **35.8 us** | **1.65×** | 436.9 MB/s | 32.8 KB / 14a |
| `BenchResampleSinc44100To32001Fallback` | 1.9 ms | **1.2 ms** | **1.58×** | 55.6 MB/s | 50.1 KB / 4a |
| `BenchFlacEncodeStereo16` | 943.8 us | **606.1 us** | **1.56×** | 6.4 MB/s | 59.4 KB / 29a |
| `BenchOggCrc32_64KiB` | 161.4 us | **124.3 us** | **1.30×** | 502.9 MB/s | 0 B / 0a |
| `BenchResampleSinc16kTo8k` | 23.3 us | **18.9 us** | **1.23×** | 828.4 MB/s | 9.2 KB / 16a |
| `BenchFft4096` | 131.6 us | **122.6 us** | **1.07×** | 509.7 MB/s | 64.1 KB / 4a |
| `BenchAudioMixInto10k` | 2.9 us | **2.9 us** | **1.00×** | 51.62 GB/s | 0 B / 0a |

```bash
lin bench --opt speed --samples 5 --time 300ms .
```

## Development

```bash
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache .
lin bench . --samples 5
lin test --target wasm32-wasi --no-cache .
```

## License

Licensed under the [Apache License, Version 2.0](LICENSE).
