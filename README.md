# atlas-101-chimera-lab

**Tongue clicks** · Sculpt tongue clicks and vocal percussion.

![Atlas 101 Tongue clicks CLAP editor with Tongue, Lips, Clicks and Nose controls](docs/screenshot.png)

[More in Voices and winds](https://github.com/offlineartisan/gedk-atlas#voices-and-winds) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [Franzlazarus/chimera-lab](https://github.com/Franzlazarus/chimera-lab) (MIT) as a real-time stereo CLAP plugin (Instrument / Synth) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Physical vocal-tract synth modeling lungs, folds, tract, lips & nose for vowels, words & wet clicks

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-101-chimera-lab/releases) page:

- **Linux (`x86_64`)**: `atlas-101-chimera-lab-linux-x86_64.clap.tar.gz` — extract `atlas-101-chimera-lab.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-101-chimera-lab-macos-arm64.clap.tar.gz` — extract `atlas-101-chimera-lab.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=101 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_101_chimera_lab.so` to `atlas-101-chimera-lab.clap`.
On macOS, package `target/release/libatlas_101_chimera_lab.dylib` into `atlas-101-chimera-lab.clap/Contents/MacOS/atlas-101-chimera-lab`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
