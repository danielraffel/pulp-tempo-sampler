# PulpTempoSampler

A tempo-matching **slice sampler** for macOS — drag in a loop and it stretches to
your project tempo, slices on transients, and plays across the keyboard. Ships as
**Audio Unit (AU), VST3, CLAP**, and a **standalone app**, all in one signed +
notarized installer.

Built with the [Pulp](https://github.com/Generous-Corp/pulp) audio framework
(C++20 core, GPU-rendered UI).

## Install

1. Download `PulpTempoSampler-<version>.pkg` from the [latest release](../../releases/latest).
2. Open it and follow the installer. Use **Customize** to choose any combination
   of AU, VST3, CLAP, and standalone formats.

The package is signed with a Developer ID and notarized by Apple, so Gatekeeper
can validate it before installation.

It installs:

| Format | Location |
|--------|----------|
| Audio Unit | `/Library/Audio/Plug-Ins/Components/PulpTempoSampler.component` |
| VST3 | `/Library/Audio/Plug-Ins/VST3/PulpTempoSampler.vst3` |
| CLAP | `/Library/Audio/Plug-Ins/CLAP/PulpTempoSampler.clap` |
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

## How it works

Tempo detection, transient analysis, and time stretching run away from the
audio callback. When a render is ready, the sampler publishes the audio and its
matching fixed-capacity slice map as one generation. The callback reads that
snapshot without allocating or taking a mutex, while active voices retain the
older audio generation until they finish.

The instrument uses Pulp's shared sampler primitives for onset-to-slice
selection, key mapping, loop traversal, and interpolation. Its musical policies
remain intentionally local: eight voices, deterministic first-voice stealing,
sustain and held-loop behavior, play-through one-shots, and its existing ADSR
automation. Version 1.7.1 keeps the same bundle identifiers, parameter IDs, and
serialized state schema as 1.7.0.

## Notes

This is an example instrument built on Pulp; the source lives in the Pulp repo
under `examples/PulpTempoSampler`. Releases here are the packaged, ready-to-run
builds.
