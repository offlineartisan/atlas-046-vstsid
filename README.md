# atlas-046-vstsid

**Clocked pulse** · Ring-modulate SID-style square waves.

![Atlas 046 Clocked pulse CLAP editor with Pulse, Ring, Sync and Grit controls](docs/screenshot.png)

[More in FM and chiptune](https://github.com/offlineartisan/gedk-atlas#fm-and-chiptune) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [igorski/VSTSID](https://github.com/igorski/VSTSID) (MIT) as a real-time stereo CLAP plugin (Instrument / Synth) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Commodore 64 SID synthesizer plugin

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-046-vstsid/releases) page:

- **Linux (`x86_64`)**: `atlas-046-vstsid-linux-x86_64.clap.tar.gz` — extract `atlas-046-vstsid.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-046-vstsid-macos-arm64.clap.tar.gz` — extract `atlas-046-vstsid.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=46 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_046_vstsid.so` to `atlas-046-vstsid.clap`.
On macOS, package `target/release/libatlas_046_vstsid.dylib` into `atlas-046-vstsid.clap/Contents/MacOS/atlas-046-vstsid`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
