# atlas-031-s-mu2000

**Layered mallet** · Layer a mallet attack with a pitched FM tone.

![Atlas 031 Layered mallet CLAP editor with Attack, Body, Metal and Chime controls](docs/screenshot.png)

[More in Keys and strings](https://github.com/offlineartisan/gedk-atlas#keys-and-strings) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [tarboh/S-MU2000](https://github.com/tarboh/S-MU2000) (BSD-3-Clause) as a real-time stereo CLAP plugin (Instrument / Synth) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Yamaha MU2000 hardware emulator running real firmware

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-031-s-mu2000/releases) page:

- **Linux (`x86_64`)**: `atlas-031-s-mu2000-linux-x86_64.clap.tar.gz` — extract `atlas-031-s-mu2000.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-031-s-mu2000-macos-arm64.clap.tar.gz` — extract `atlas-031-s-mu2000.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=31 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_031_s_mu2000.so` to `atlas-031-s-mu2000.clap`.
On macOS, package `target/release/libatlas_031_s_mu2000.dylib` into `atlas-031-s-mu2000.clap/Contents/MacOS/atlas-031-s-mu2000`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
