# atlas-046-vstsid

**Clocked pulse** · Ring-modulate SID-style square waves.

![Atlas 046 Clocked pulse Japanese Industrial CLAP editor with Pulse, Ring, Sync and Grit controls](docs/screenshot.png)

[More in FM and chiptune](https://github.com/offlineartisan/gedk-atlas#fm-and-chiptune) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [igorski/VSTSID](https://github.com/igorski/VSTSID) (MIT) as a real-time stereo CLAP plugin (Instrument / Synth) with an embedded software-rendered Japanese Industrial UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Commodore 64 SID synthesizer plugin

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-046-vstsid/releases) page:

- **Linux (`x86_64`)**: `atlas-046-vstsid-linux-x86_64.clap.tar.gz` — extract `atlas-046-vstsid.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-046-vstsid-macos-arm64.clap.tar.gz` — extract `atlas-046-vstsid.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Editor

The **Japanese Industrial** panel uses GEDK’s native controls. Drag vertically to adjust a macro, hold Shift for finer changes, scroll to step, or right-click to restore its default.

## Build from Source

Use Rust 1.95+ and the [Atlas build kit](https://github.com/offlineartisan/gedk-atlas/tree/6544bfecb5038a3be0ee7e4e5ea670ba800785c5/build-kit) for the matching GEDK controls, DSP and fonts. From this checkout, run

```bash
git clone --depth 1 https://github.com/offlineartisan/gedk-atlas.git ../gedk-atlas
bash ../gedk-atlas/build-kit/build.sh .
```

The native CLAP file or Apple Silicon bundle is written to `dist/`. Mac builds are ad hoc signed.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
