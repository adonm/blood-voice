# blood-voice

Pure-Blood voice pipeline packages for the Blood language: PCM audio DSP & synthesis, Whisper Slaney log-mel spectrograms, direct-SIMD Silero VAD v6.3/v5.1.2 + Smart Turn v3.2 end-of-turn detection, and Gradium Phonon 31M EN streaming neural TTS. Zero `unsafe`, zero C FFI.

| Package | Path | Caps | Description |
|---|---|---|---|
| `audio_dsp` | `pkg/audio_dsp` | `[]` | PCM16 WAV encode/decode, RMS & STT loudness normalization, 10 ms frame energy & quietest cut point, streaming polyphase Blackman-sinc `Resampler`, ducked PCM mixer, musical note parser & chime/tune/metronome synthesis, markdown/URL speech sanitizer & streaming `SpeechStream` chunker, and bounded linear `PcmFramePool`. |
| `mel` | `pkg/mel` | `[.Scheduler]` | Whisper 80-mel Slaney log-spectrogram feature extractor (`hz_to_mel_slaney`, `mel_to_hz_slaney`, `build_slaney_mel_bank`, `WhisperMelExtractor` with pooled `onnx.TensorScratchPool` extraction, and 16 kHz Smart Turn mel constants). |
| `vad` | `pkg/vad` | `[.Fs, .Scheduler]` | Direct-SIMD Silero VAD v6.3/v5.1.2 engine (`SileroEngine` with `from_onnx_bytes` zero-cap loader, 4-lane SIMD Stockham radix-4 STFT, pruned dead conv taps, zero-alloc `@budget(max_heap_allocs: 0)` 32 ms frame inference ~9.6 µs/frame), zero-alloc `SileroVadState`, official-parity `speech_segments` & streaming `VadEvents`, plus `SmartTurnEngine` backed by `blood-onnx`. |
| `phonon` | `pkg/phonon` | `[.Fs, .Random, .Scheduler]` | Standalone Gradium Phonon 31M EN streaming neural TTS engine (`PhononEngine`, `PhononTokenizer`, `phonon_normalize_text`, `load_phonon_voice_safetensors`, `Resampler24To16`, curated `Voice` catalog & Gradium voice ID mapping) backed by `blood-onnx`. Independent of `mel` and `vad`. |

## Install

Add any package from Git in your `package.blood`:

```blood
deps: [
    Dep { name: "audio_dsp", source: .Git { url: "https://github.com/adonm/blood-voice.git", tag: "v0.2.0", path: "pkg/audio_dsp" }, caps: [] }
    Dep { name: "mel", source: .Git { url: "https://github.com/adonm/blood-voice.git", tag: "v0.2.0", path: "pkg/mel" }, caps: [.Scheduler] }
    Dep { name: "vad", source: .Git { url: "https://github.com/adonm/blood-voice.git", tag: "v0.2.0", path: "pkg/vad" }, caps: [.Fs, .Scheduler] }
    Dep { name: "phonon", source: .Git { url: "https://github.com/adonm/blood-voice.git", tag: "v0.2.0", path: "pkg/phonon" }, caps: [.Fs, .Random, .Scheduler] }
]
// When using mel, vad, or phonon, grant transitive Scheduler access to blood-onnx in your root manifest:
grants: [
    Grant { via: ["mel", "onnx"], source: .Git { url: "https://github.com/adonm/blood-onnx.git", path: "pkg/onnx" }, caps: [.Scheduler] }
]
```

## License

Apache-2.0. See [NOTICE](NOTICE) for third-party MIT attributions.