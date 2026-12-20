# audio

Pure-Lin audio buffer, RIFF WAVE codec, RFC 9639 FLAC lossless codec, RFC 3533 Ogg container, and DSP pipeline for the [Lin](https://github.com/linlang-dev/lin) programming language.

Zero external dependencies, zero FFI (`[pure]`), and cross-target compatible (`native` & `wasm32-wasi`).

## Features

- **Core Audio Buffer (`src/buffer.lin`)**:
  - `AudioBuffer` (interleaved `F64` samples in `[-1.0, 1.0]`) and structured `AudioError`.
  - `NewBuffer`, `Silence`, `FrameCount`, `DurationSeconds`, `Peak`, `Rms`, `ToMono`, `ToStereo`, `Trim`, `Concat`, `Mix`, `ApplyGain`, `Normalize`.
- **RIFF WAVE Codec (`src/wav.lin`)**:
  - `InspectWav`, `DecodeWav`, `EncodeWav8`, `EncodeWav16`, `EncodeWav24`, `EncodeWav32`, `EncodeWav32Float`.
  - Supports 8-bit unsigned PCM, 16/24/32-bit signed little-endian PCM, and IEEE 754 32-bit float (`formatTag = 3`), plus `WAVE_FORMAT_EXTENSIBLE`.
  - Safely skips unknown chunks (`LIST`, `INFO`, `JUNK`, `fact`, etc.) with strict bounds and RIFF word-alignment validation, matching Python stdlib `wave` bit-for-bit.
- **RFC 9639 FLAC Lossless Codec (`src/flac.lin`)**:
  - Exact CRC-8 (`0x07`), CRC-16 (`0x8005`), and RFC 1321 MD5 audio signature (`FlacCrc8`, `FlacCrc16`, `FlacMd5`).
  - **Decoder (`InspectFlac`, `DecodeFlac`)**: `fLaC` magic, `STREAMINFO` + metadata block skipping, frame header sync (`0x3FFE`), UTF-8 coded frame/sample numbers, Independent/LeftSide/RightSide/MidSide channel decorrelation, all 4 subframe types (`CONSTANT`, `VERBATIM`, `FIXED` orders 0..4, `LPC` arbitrary order with quantized coefficients and shift, wasted bits), `RICE` & `RICE2` (including escaped partitions), and strict CRC-8 / CRC-16 / MD5 verification.
  - **Encoder (`EncodeFlac`, `EncodeFlacWithOptions`)**: emits RFC 9639 compliant FLAC files with valid MD5, `CONSTANT` / `FIXED` (0..4) / `VERBATIM` subframes, adaptive `RICE`/`RICE2` partition coding, stereo decorrelation (`Auto` / `Independent` / `MidSide` / `LeftSide` / `RightSide`), and CRC-8/CRC-16 checksums.
- **RFC 3533 Ogg Container (`src/ogg.lin`)**:
  - Exact non-reflected OggS CRC-32 (`0x04C11DB7`), `OggPage` encoder/decoder (`EncodeOggPage`, `DecodeOggPageAt`, `DecodeOggPages`) with BOS/EOS/CONTINUED flags, granule positions, segment lacing, and CRC verification.
  - `OggPacketStream` (`NewOggPacketStream`, `DecodeOggPacketStream`) for multi-page packet framing and reassembly (including `>255B` and `>65025B` packets spanning multiple pages).
- **DSP Pipeline (`src/dsp.lin`)**:
  - Waveform generators: `Sine`, `Square`, `Sawtooth`, `Triangle`, `WhiteNoise`, `Sweep`.
  - Envelope: `AdsrEnvelope` (`NewAdsr`, `ApplyAdsr`).
  - Audio EQ Cookbook Biquad IIR filters: `LowPass`, `HighPass`, `BandPass`, `Notch`, `PeakingEq`.
  - Resamplers: `ResampleLinear` and anti-aliased Hann-windowed `ResampleSinc`.
  - Spectral analysis: radix-2 Cooley-Tukey `Fft`, `Ifft`, `MagnitudeSpectrum`, `HannWindow`.
  - Effects & dynamics: `Delay`, `SoftClip`, `Limiter`.

## Installation

Add `audio` to your `lin.toml`:

```toml
[dependencies]
audio = { pkg = "lin-community/audio", version = "0.1.0" }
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

## Development

```bash
lin fmt --check
lin check --deny-warnings
lin test --no-cache
lin test --target wasm32-wasi --no-cache
```

## License

Licensed under the [Apache License, Version 2.0](LICENSE).
