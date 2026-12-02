# Valhalla-xmem

A fork of [VIctory](https://github.com/Marvisak/VIctory), an Xbox Series runtime for PCs, that runs titles under
Wine on Linux with an AMD graphics card. It is built on
[lobomfz/VIctory-xmem](https://github.com/lobomfz/VIctory-xmem), whose patched RADV driver maps the title's
memory straight into the GPU, as the console shares one memory between CPU and GPU, so nothing is copied back
and forth every frame. On top of that it adds the launcher, the mouse handling and the frame generation of the
Valhalla fork, and FSR 4 under plain Wine.

**No game files are in this repository, and none will be.** Bring your own dump of a title you own. See
[docs/asset-policy.md](docs/asset-policy.md).

## What it adds to xmem

- **Launcher** (`valhalla/launcher/valhalla.py`, PySide6), from the Valhalla fork: presets, resolution, AMD FSR,
  frame generation, ray tracing, mouse settings, a system check, shader preparation, Play/Stop.
- **AMD FSR 4** with AMD's PC FidelityFX at any output size. The PC FidelityFX is loaded before the D3D12 device
  is made, so vkd3d-proton loads AMD's FSR 4 driver part (`amdxc64.dll`) with it. The title's own console FSR
  only takes a 1920x1080 output and leaves the world black.
- **AMD frame generation** (`VICTORY_FIDELITYFX_FRAMEGEN=1`, diagnostics builds), from the Valhalla fork. The
  title's UI layer is kept out of the generated frames, so text and the minimap do not smear. The stats panel
  shows the displayed and the real frame rate.
- **Mouse look** from the Valhalla fork. A click into the window captures the mouse and Esc/P frees it. The
  camera turns per frame through the inverse of the title's stick curve, so slow movements are not lost in the
  dead zone. Controller, keyboard and mouse feed one pad.
- Scripts that keep everything outside the source tree: `valhalla/play.sh` and `valhalla/build.sh`.

## Measured

On one PC (Ryzen 9 9950X3D, 64 GB, Radeon RX 7900 XTX with resizable BAR,
Arch-based Linux, Wine 11.23), Series X profile, ray tracing off, 2560x1440,
FSR 4 Quality + frame generation:

| | frame time | frames per second |
|---|---|---|
| Valhalla-xmem (upstream merge), free roam | ~16.7 ms shown | ~60 shown, ~30 real |
| Valhalla-xmem (upstream merge), cutscene | 12.6 ms shown | ~79 shown, ~40 real |

Field observations from play (MangoHud and the frame-generation telemetry),
not 5-second-window medians. The telemetry reported 300 presents per 5-second
window with every presented frame generated, so the shown rate is exactly
twice the real one. The card ran 90-100% during play with 21-23 GB of its
24 GB in the unified pool. RDNA 3 (gfx1100) works, FSR 4.1.1 included. The
lazy-L2 writeback patch is inert on this card; see the field-report issue
and PR #6.

Pacing, from the title's own 5-second telemetry over identical scripted
routes (five builds, two to three warm runs each): stock driver builds show
periodic pacing alternations (66-75 per ~170 windows, worst 5-second window
179-246 ms); rebuilding the drivers with `-O3 -march=native` removes them
(0 per ~204 windows in every warm run, worst 99-114 ms). Medians are equal by
construction — the title's limiter caps them — so the signal is in the tails.
The lazy-L2 gate makes no difference to it (see PR #6's numbers: within noise
in capped free roam).

Video (free roam with the stats overlay): https://www.redgifs.com/watch/pleasanteasyhornet

The upstream repository carries separate measurements from an RX 9070 XT
(RDNA 4); this fork reports only what was measured on RDNA 3.

## Where the frame goes

A base frame at the title's 30 Hz limiter is 33.3 ms of wall time. On a desktop
card with headroom (RX 7900 XTX, Ryzen 9 9950X3D, 1440p, ray tracing off) the
GPU does only about 7-8 ms of real work inside each of those frames: the card
is starved, not saturated. The rest of the frame is the title's own thread —
building and handing frame lists to the runtime, and waiting at the runtime's
in-flight cap while it does.

- The runtime holds at most `VICTORY_LATE_MOST` (default 256) late frame lists
  at once; past that the title thread waits. Where the title submits faster
  than the GPU drains, raising the cap removes the stall — upstream reports
  the title-thread wait falling from 7.1 ms to 0.0 ms at 1024 on one machine.
  Do not raise it blindly: a frame whose lists are all held at once can run
  the descriptor slots out, and the runtime stops with an explicit error.
  Test 512, then 1024. Measured on this fork's `t27` branch (RX 7900 XTX,
  1440p, one warm run per setting, 34 windows): 256 -> 512 -> 1024 gave p99
  41.4 -> 38.8 -> 35.6 ms, worst 5-second window 402 -> 146 -> 139 ms, pacing
  alternations 7 -> 4 -> 3; 1024 ran clean.
- `VICTORY_PIN_TITLE=1` keeps the title's threads on one CPU cluster (on an
  X3D chip: the one with the big cache).
- The workload is shader-variant bound (about four dispatches per distinct
  pipeline per frame), so title settings — shadow cascades, crowd density,
  draw distance — move the frame about 1:1, and frame generation is what makes
  the 30 Hz base feel smooth.

Both switches live on branch `t27` (see *Differences from upstream*).

## Differences from upstream

- Branch `t27`: upstream `main` (crates/apps) on this fork's base, plus two
  tuning switches — `VICTORY_LATE_MOST` (the in-flight frame-list cap, see
  *Where the frame goes*) and `VICTORY_PIN_TITLE` (title threads pinned to one
  CPU cluster).
- Branch `pr/lazy-l2-gate`: the lazy-L2 writeback gate fix, filed upstream as
  a pull request. Inert on RDNA 3 as shipped; see the field-report issue.
- The frame-generation UI-composition experiment described in upstream issue
  #9: register the title's UI layer without claiming internal UI
  double buffering. HUD and subtitle text stay clean under frame generation;
  scene-drawn narrative cards are unaffected by it.

Everything else is upstream as-is.

## Requirements

- **An AMD graphics card** (tested: RDNA 3, RDNA 4) **with resizable BAR on**. Without it the runtime stops at start.
  NVIDIA and Intel cards do not work: the memory mapping is a RADV patch.
- **Linux with Wine 11.23 or newer** (`/usr/bin/wine`). Proton also works (`WINE_BIN`/`WINESERVER_BIN`/`PREFIX`).
- **32 GB of RAM** or more.
- To build: Rust (the toolchain in `rust-toolchain.toml`), [cargo-xwin](https://github.com/rust-cross/cargo-xwin),
  clang/lld, and for the drivers git, meson, ninja, python-mako, glslang and mingw-w64.

## Setup

**Step by step, with the packages to install: [INSTALL.md](INSTALL.md).** In short:

Everything that is built, downloaded or derived goes to `VALHALLA_HOME`. The default is a folder
`valhalla-xmem-home` beside this repository, never inside it.

```sh
valhalla/build.sh drivers   # patched RADV + vkd3d-proton (a few minutes)
valhalla/build.sh           # victory.exe (diagnostics profile)
echo /path/to/your/dump > ../valhalla-xmem-home/game-dir.txt
# put the third-party DLLs into ../valhalla-xmem-home/dlls/ (see below)
valhalla/play.sh shaders    # translate the shaders ahead (once)
python3 valhalla/launcher/valhalla.py
```

Or without the launcher: `valhalla/play.sh` (1080p), `XOUT=2560x1440 FSR=1 valhalla/play.sh`, or
`FSR=1 FG=1 valhalla/play.sh`. The first start builds the pipelines and takes about 5–7 minutes.

## Third-party DLLs

These are not part of this repository and are under their makers' licences. Get them yourself and put them
into `VALHALLA_HOME/dlls/`:

| File | Where from | Needed for |
|---|---|---|
| `dxgi.dll` | [DXVK](https://github.com/doitsujin/dxvk/releases) 3.1.1, `x64/` | always |
| `d3dcompiler_47.dll` | Microsoft (Windows SDK; xmem's `setup.sh` fetches it) | always |
| `dxil.dll` | Microsoft [DirectXShaderCompiler](https://github.com/microsoft/DirectXShaderCompiler/releases), `bin/x64/` | always |
| `fidelityfx/amd_fidelityfx_upscaler_dx12.dll`, `fidelityfx/amd_fidelityfx_framegeneration_dx12.dll` | AMD [FidelityFX SDK](https://github.com/GPUOpen-LibrariesAndSDKs/FidelityFX-SDK) | FSR, frame generation |
| `fsr4/amdxc64.dll` | a Proton install, `files/lib/wine/x86_64-windows/` | FSR 4 |
| `fsr4/amdxcffx64.dll` | a Proton install, `contrib/` | FSR 4 |

## Settings

`valhalla/play.sh` reads these settings. The launcher sets them for you.

| Variable | Effect |
|---|---|
| `XOUT=2560x1440` | output size (default 1920x1080) |
| `FSR=1` | AMD FSR 4 Quality (`VICTORY_FFX_SCALE=0.5` for Performance) |
| `FG=1` | AMD frame generation (needs `FSR=1`) |
| `VICTORY_BVH_BUILDER=1` | ray tracing |
| `VICTORY_PANEL=1` | stats panel (F3 shows and hides it) |
| `VICTORY_MOUSE_SENS=1.0` | mouse sensitivity (1.0: 0.065° a pixel) |
| `CONSOLE=series-s` | Series S profile |
| `VICTORY_LATE_MOST=512` | in-flight frame-list cap (default 256) — raise it if the title thread stalls at the hand-off; branch `t27` |
| `VICTORY_PIN_TITLE=1` | keep the title's threads on one CPU cluster (the V-Cache one on X3D chips); branch `t27` |

Building the drivers with `-Dc_args=-O3 -march=native` (mesa and vkd3d-proton,
local builds only) is what removes the pacing alternations above.

## Known issues

- **Flickering:** some textures and surfaces still flicker. It is much less without frame generation, and in
  one measurement the brightness the title meters still jumped about every 20 seconds. The cause is not found yet.
- **Black buildings in the distance:** some buildings stay black until you get closer. Upstream VIctory and the
  other forks have the same issue.
- **Missing parts of signs and billboards:** the title creates some graphics and compute pipelines through two
  console methods (0x1c8, 0x218) that VIctory does not implement yet, and goes without them. xmem's experimental
  translation of them (`VICTORY_NATIVE_GRAPHICS`, `VICTORY_NATIVE_COMPUTE`) is not
  ready: with it, faces break. A title-screen dump quantifies the gap upstream
  (lobomfz/VIctory-xmem#74): 72% of the graphics requests are NGG merged-stage
  primitive shaders; content that needs them falls back to bare quads.
- The title locks itself to 30 frames a real one in the world (its console setting).
  `VICTORY_FRAME_INTERVAL_MS=0` does not lift that lock, and the simulation's step
  is tied to the cap: taking the cap off breaks physics. Do not chase higher rates
  that way.
- Ultrawide panels: the title has only 16:9 modes and draws its own letterbox
  inside a wider frame. Size the gamescope window 16:9 (e.g. 2560x1440) and let
  the panel show bars at the sides; a 21:9 window double-letters the image.
- The title can crash in the first minutes after a start (in its own code); start it again.
- Ray tracing is about three times slower.
- Frame generation costs about 11 ms of each real frame at 1440p.

## Licence and credits

GPL-3.0-or-later, see [LICENSE](LICENSE). The source of every change is in this repository.

- [VIctory](https://github.com/Marvisak/VIctory) by Marvisak and contributors.
- [VIctory-xmem](https://github.com/lobomfz/VIctory-xmem) by lobomfz: the unified memory (RADV patch, runtime
  side) and much more; its own credits are in [docs/README-xmem.md](docs/README-xmem.md).
- The Valhalla fork by Slaktarn: launcher, mouse look and frame generation, ported here.
- The forks xmem credits: avatarmanz, fxceless, DexNom, Belobug, FQY55kai, myokex, triippywhale, trustno1-coder,
  PastiiJay, Geckomacabre, cxy0072019-sketch, and others.
- Ported changes name their origin in the commit messages.

**Third-party data:** `crates/victory-formats/src/bcpack-tables.bin` holds the constant tables of the BCPack
texture format. They come from upstream VIctory and are needed to decode BCPack textures. They are not covered
by this repository's licence (see [docs/asset-policy.md](docs/asset-policy.md), "The one exception").

This project is not affiliated with Microsoft, AMD, Valve or any game publisher. Use it only with titles you own.
