# PulpTempoSampler

A tempo-matching **slice sampler** for macOS — drag in a loop and it stretches to
your project tempo, slices on transients, and plays across the keyboard. Ships as
**Audio Unit (AU), VST3, CLAP**, and a **standalone app**, all in one signed +
notarized installer.

Built with the [Pulp](https://github.com/danielraffel/pulp) audio framework
(C++20 core, GPU-rendered UI).

## Install

1. Download `PulpTempoSampler-<version>.pkg` from the [latest release](../../releases/latest).
2. Open it and follow the installer. It's signed with a Developer ID and
   notarized by Apple, so Gatekeeper will let it through cleanly.

It installs:

| Format | Location |
|--------|----------|
| Audio Unit | `~/Library/Audio/Plug-Ins/Components/PulpTempoSampler.component` |
| VST3 | `~/Library/Audio/Plug-Ins/VST3/PulpTempoSampler.vst3` |
| CLAP | `~/Library/Audio/Plug-Ins/CLAP/PulpTempoSampler.clap` |
| Standalone | `/Applications/PulpTempoSampler.app` |

## Modes

Three trigger modes, Logic Quick Sampler–style:

- **Classic** — the key controls how long the sound lasts (hold = sustain, release
  = stop). Pitched across the keyboard. For instruments, pads, sustained material.
- **One-Shot** — press once and the whole sample plays through; note-off is
  ignored. For drums, hits, vocal chops, risers.
- **Slice** — the loop is chopped on its transients and each key plays one slice,
  tempo-matched to your host. For chopping breakbeats and loops.

**LINK** follows your DAW tempo (Classic/One-Shot play at the sample's own tempo or
synced); **Direction** (Forward/Reverse) and **Loop** (None/Forward/Reverse/
Ping-Pong) shape playback. Your loaded sample and all settings persist across
close/reopen and project reload.

## Notes

This is an example instrument built on Pulp; the source lives in the Pulp repo
under `examples/PulpTempoSampler`. Releases here are the packaged, ready-to-run
builds.
