# Forza Horizon for PS5

Native PS5 port of the Xbox 360 game **Forza Horizon** (2012), based on
[Forza Horizon 1: ReImagined](https://github.com/Dyotson/RecompiledForzaHorizon)
(the PC recompilation by Dyotson) and the [ReXGlue SDK](https://github.com/rexglue/rexglue-sdk),
rendered with Vulkan through RADV. Title ID: **PPSA99690**.

The game's PowerPC code is statically recompiled to native code. You must supply
your own **Forza Horizon** Xbox 360 disc 1 image (USA release). Game files,
generated game code and saves are not distributed with this project.

[Releases](https://github.com/mshivam019/fh-ps5/releases) ·
[Install](INSTALL.md) · [Build from source](ps5/BUILD.md)

## State

- Native homebrew title launched from the PS5 home screen (tested on firmware 9.00).
- Boots to the title screen, profile, free roam and races, with audio, DualSense
  input and saves, at the original 30 FPS.
- **Free roam holds 30 FPS since v0.2.0.** The stutter while the world loads came
  from the game's threads sleeping and waking on the emulator's kernel lock; they
  now try for it first. In the last measured drive (one console, firmware 9.00)
  one frame in 205 seconds reached 50 ms. Short hitches while the game starts
  and loads remain.
- PlayStation button prompts are built in but not yet verified on a console.
- ISO-to-module setup has passed a local end-to-end run. The updated desktop
  packaging adds repeatable folder checks; see [INSTALL.md](INSTALL.md).

Development notes, measurements and the ongoing render-thread optimization live
on the [`optimize-render-thread`](https://github.com/mshivam019/fh-ps5/tree/optimize-render-thread)
branch (`STATUS.md`, `PLAN.md`).

## Install

Use the app ZIP and the setup ZIP from the latest release. Updating from v0.1.0
needs only the new app: game files prepared for v0.1.0 keep working.
On Windows x64, install Python 3.11+ and Git, then run `Setup-Windows.cmd`.
It downloads the native tools automatically; WSL2 is unnecessary. On Linux, run
`sh setup.sh`. Choose your ISO and output folder.
Already have a prepared game folder? Run `Prepare-Game-Files-Windows.cmd` or
`sh prepare-game-files.sh` to reuse it without compiling.

The result is a checked `PPSA99690` folder you can copy using any method.
Validation and optional FTP transfer are separate commands. No M.2 drive,
PS5 Upload or wired connection is required. See [INSTALL.md](INSTALL.md)
for the full-folder option, requirements and save-preserving update instructions.

## How it works

The app (`eboot.bin`) contains the PS5 runtime only. Setup builds the game code
from your disc into a private module, `game/forza.module`, which the app loads
at startup and binds to its runtime (`ps5/module/`). Port-specific changes:

- **PS5 runtime** (`ps5/patches/rexglue-ps5.patch` on the pinned SDK plus the
  PC port's SDK patches): sandbox paths, fibers, clocks, guest memory on PS5
  direct memory with 16 KB-page write watches, native display with
  refresh-synchronized frame pacing, background shader compilation, and GPU
  command-processor and memory-synchronization work: commands are decoded on one
  thread and applied on a second one, both on CPU cores of their own; every
  thread tries for the emulator's global lock before sleeping on it; the runtime batches validity and
  protection updates per upload, answers protection queries from tracked state,
  and the virtual filesystem has its own lock.
- **Game module** (`ps5/module/`): loader, app/module contract, and
  `title_waits.cpp`, which gives the game's render-idle sleep and GPU fence
  polling real waits.
- **PlayStation button prompts** (`ps5/app/button_prompts.cpp`): Xbox prompt
  textures are recognised by content hash and redrawn as PlayStation glyphs.
- **Diagnostics** (`ps5/app/diagnostic_trace.cpp`, `tools/frame-trace.py`):
  five-second frame, memory-synchronization and lock-holder summaries in the
  runtime log, an optional per-frame stage log (`ps5_long_frame_log`) and a
  bounded binary frame trace (`/app0/trace.enable`).

## Repository layout

```text
ps5/app/       Native app: startup, input, prompts, display, diagnostics
ps5/module/    Game-module loader, the app/module contract and title hooks
ps5/tools/     Setup, module build, app build, host tests and release packaging
ps5/patches/   ReXGlue SDK changes for PS5
ps5/tests/     Host tests for the memory, shared-memory, display and wait code
tools/         SDK preparation, console helpers, Linux run script, texture dump
```

## Credits and licensing

The Forza Horizon 1: ReImagined project by Dyotson and contributors (MIT)
supplies the code-generation configuration, game hooks and SDK patches; ReXGlue
by Tom Clay (derived from Xenia) supplies the recompiler and runtime. Mihawk's
PS5 Vulkan template supplies the native graphics and application foundation.
The dynamic-buffer content tracking follows BrinooTk's PS5X360 (off by default).

Project code is MIT ([LICENSE](LICENSE)). The app also contains BSD, MIT, zlib,
Apache-2.0, LGPL and GPL components; see
[`ps5/THIRD_PARTY_NOTICES.txt`](ps5/THIRD_PARTY_NOTICES.txt). Each release
includes their license texts and a source archive. Artwork credits are in
[`ps5/sce_sys/CREDITS.md`](ps5/sce_sys/CREDITS.md).

This is an unofficial fan project, not affiliated with or endorsed by Playground
Games, Turn 10 Studios, Microsoft or Sony.
