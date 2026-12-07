<p align="center">
  <img src=".github/assets/hero.svg" alt="ReVIctory — Native Windows x64 Compatibility Layer" width="880" />
</p>

<br>

<div align="center">
  <a href="https://github.com/Tradiougta/ReVIctory/releases/latest/download/Revictory-setup.exe">
    <img alt="Download Revictory-setup.exe (~106 MB)" src="https://img.shields.io/badge/⬇️%20DOWNLOAD-Revictory--setup.exe-green?style=for-the-badge" />
  </a>
</div>

> ## ⬇️ Get the latest version
> **Download `Revictory-setup.exe` (~106 MB) here: [→ Releases](https://github.com/Tradiougta/ReVIctory/releases/latest/download/Revictory-setup.exe)**
>
> The installer binary is **not** stored in this repository's file list — it is only
> published as a **[GitHub Release asset](https://github.com/Tradiougta/ReVIctory/releases)**.
> If you use the green "Code → Download ZIP" button at the top of this page, `Revictory-setup.exe`
> will **not** be included there. Always download it from the link above (or from the
> [Releases](https://github.com/Tradiougta/ReVIctory/releases) page).

<br>

> **Legal notice & asset policy:** This repository contains **no copyrighted game
> files, proprietary code, encryption keys, assets, or DRM circumvention tools**.
> You must supply your own lawfully obtained copy of the title. ReVIctory is an
> independent compatibility project and is not affiliated with, endorsed by, or
> sponsored by any console manufacturer, game developer, or publisher. All
> trademarks belong to their respective owners.

- [Performance](#performance)
- [Status](#status)
- [Requirements](#requirements)
- [Quick start](#quick-start)
- [The launcher](#the-launcher)
- [PlayStation controllers](#playstation-controllers)
- [The in-game overlay](#the-in-game-overlay)
- [Upscaling and frame generation (AMD FSR & NVIDIA DLSS)](#upscaling-and-frame-generation-amd-fsr--nvidia-dlss)
- [Streaming & graphics memory](#streaming--graphics-memory)
- [Ray tracing](#ray-tracing)
- [Logs and troubleshooting](#logs-and-troubleshooting)
- [How it works](#how-it-works)
- [Repacks and third-party distributions](#repacks-and-third-party-distributions)
- [Credits](#credits) · [License](#license)

---

## Performance

**Average: ~40–50 FPS.** Results depend on your GPU, CPU and settings.

**With ray tracing enabled: ~30 FPS** (up from 15–20 FPS in earlier versions).

This version ships **fully pre-built**: there is nothing to compile and no command to
run. Just download the installer and play.

---

## Status

<p align="center">
  <img src=".github/assets/status-amd.svg" alt="AMD Primary Target Status" width="880" />
</p>

<p align="center">
  <img src=".github/assets/status-nvidia.svg" alt="NVIDIA RTX Work in Progress Status" width="880" />
</p>

<p align="center">
  <img src=".github/assets/status-systems.svg" alt="Working Well and Known Issues" width="880" />
</p>

---

## Requirements

- **OS & CPU:** Windows 10 or Windows 11 (x64) with an **AVX2**-capable CPU.
  - **Windows 10 users:** The in-box D3D12 runtime stops at Shader Model 6.5 and rejects
    directly indexed descriptor heaps. On startup, the launcher detects this automatically
    and offers a **one-click download and install** of the
    [D3D12 Agility SDK 1.621.0](https://www.nuget.org/packages/Microsoft.Direct3D.D3D12/1.621.0).
- **GPU:** Direct3D 12 with **Shader Model 6.6** and **Mesh Shaders**:
  - **AMD (Primary):** Radeon RX 9070 XT / RDNA 3 & 4 (16 GB recommended; built-in
    **8–12 GB VRAM tier scaling**, and GPUs with **≤ 8 GB VRAM automatically default
    to Series S** mode).
  - **NVIDIA (Work in Progress):** RTX 20+ (12 GB+ recommended; DLSS Super Resolution /
    DLAA requires RTX 20+, DLSS Frame Generation requires RTX 40+ for 2x or RTX 50+ for
    3x/4x Multi Frame Gen with Windows Hardware-Accelerated GPU Scheduling enabled).
- **System RAM:** 32 GB minimum (**64 GB recommended**).
- **Windows Pagefile:** **32 GB+ recommended** to avoid commit-limit stutter spikes and
  out-of-memory crashes. The launcher inspects your pagefile and offers an automatic
  setup helper.
- **Title files:** Your own lawfully obtained copy of the title (no game files, keys, or
  assets are included or provided).

---

## Quick start

> **Before you start.** By using this project you confirm that you own or are lawfully
> authorised to use the copy of the title you point it at. This project does not help you
> obtain game files and does not support unlawfully obtained copies.

1. **[Download Revictory-setup.exe](https://github.com/Tradiougta/ReVIctory/releases/latest/download/Revictory-setup.exe)**

   (or grab the latest build from the [Releases](https://github.com/Tradiougta/ReVIctory/releases) page.)
2. **Open `Revictory-setup.exe`.** That's it. The launcher asks you to select your
   game folder, prepares everything, and starts the game automatically.
   - **Windows 10:** Accept the automatic Agility SDK 1.621.0 prompt if shown.
   - **Pagefile < 32 GB:** Click the Home pagefile banner if you want the launcher to
     configure a 32 GB+ pagefile for you.

**Tip:** Close GPU/RAM-heavy apps (many browser tabs, Discord hardware acceleration,
screen recorders) before playing, and make sure no previous `victory.exe` instance is
still running. Run it from a normal non-administrator window so your GPU driver keeps
its shader cache in the standard location.

---

## The launcher

<p align="center">
  <img src=".github/assets/launcher-overview.svg" alt="ReVIctory Tactical Slate Launcher v0.5.0 Layout" width="880" />
</p>

The frameless **Tactical Slate** launcher (`v0.5.0`) is designed to match the in-game
`F1`/`F3` overlay. Navigate with `Q`/`E` (tabs), `Enter` (launch), and `Esc` (return to
Play or close).

- **Top command bar:** Displays `v0.5.0`, the 3 primary tabs (**Play**, **Settings**,
  **Profiles**), and a clickable **GPU selector pill** that auto-detects AMD vs NVIDIA,
  hides NVIDIA-only DLSS options on AMD, defaults **≤ 8 GB VRAM GPUs to Series S**, and
  switches GPU on multi-GPU systems.
- **Play (Hero Hub):** Full-bleed stage with a 4-column telemetry strip (**Active Save
  Profile** + quick manage, **Display & Upscaler** summary, **System Health** for pagefile
  & cache status, and an embedded progress bar with Cancel) above the **WARM FIRST / PLAY**
  action bar.
- **Settings (4-page left rail + inline contextual help + shared bottom launch dock):**
  - **Display & Output:** Output resolution presets (`720p` → `5K2K`, `16:10`, `21:9`,
    `32:9`, `Native`), Hor+ Ultrawide toggle, frame cap (`30`/`40`/`60`/Uncapped),
    borderless fullscreen, Series X / Series S profile, and a live 4-column **Active
    Output Summary** (`Output`, `Hor+ Patch`, `Render Target`, `Shader Cache`).
  - **Upscaling & Quality:** Upscaler tier (`Off`, `Native AA`, `Quality`, `Balanced`,
    `Performance`, `Ultra Performance`), engine (`FSR 4`, `FSR 3.1`, and `NVIDIA DLSS` on
    NVIDIA), frame generation (`FSR 4`, `FSR 3.1`, `DLSS FG 2x/3x/4x` on NVIDIA), ray
    tracing, and PC High quality preset — synced live with the in-game `F1` drawer.
  - **Engine & Memory:** Fast / Safe / Defaults presets, worker thread scaling, expandable
    advanced toggles (fast renderer, streaming limits, software page table, extra GPU
    optimizations, in-place memory `ID3D12Device13`, logging), live **Windows Pagefile**
    health card + UAC-assisted 32 GB+ configurator.
  - **Game & Cache:** Executable picker with `BINARY VERIFIED` badge, Skip Intro and
    auto-prepare toggles, live **Translated Shaders** & **Used Pipelines** cards,
    **Translate Shaders**, **Warm Used**, **Warm All**, and **Open Logs Folder**.
- **Profiles:** Create, switch, rename, and delete isolated local save profiles (also
  switchable in-game via the Account Picker).
- **Zero-setup helpers:** Embeds AMD FidelityFX 2.4.0 and NVIDIA Streamline 2.14.1 DLLs
  and automatically probes **Windows 10 D3D12 Agility SDK 1.621.0** on startup with a
  one-click installer.

Shared settings persist in `%LOCALAPPDATA%\revictory\overlay.txt` and launcher
preferences in `%LOCALAPPDATA%\revictory\launcher.txt`.

---

## PlayStation controllers

A **DualSense**, **DualSense Edge**, or **DualShock 4** (USB or Bluetooth) works natively
without Steam Input or DS4Windows: Sony HID pads fill any slots XInput leaves empty, with
rumble.

With DualSense support enabled you also get:

- **Adaptive triggers:** Weapon resistance, feedback, vibration, and the R2 throttle notch
  in vehicles (USB and Bluetooth).
- **Light bar:** Dynamic light bar colours (USB and Bluetooth).
- **Haptics:** Routes the `PadHaptics` submix to the DualSense USB audio endpoint
  (*Speakers (DualSense Wireless Controller)*; USB required).
- **Rumble curve:** Splits single-strength rumble across the DualSense actuators.

A DualShock 4 gets dynamic light bar colours.

Hooks byte-check the title before patching and stay off if a build does not match.

---

## The in-game overlay

- **`F3`** toggles the live telemetry HUD: FPS, frame time (avg / p90 / max), GPU busy,
  submit-thread prep time, **game process RAM (working set)**, VRAM usage vs Windows
  budget, late command lists, and active pipeline compilations.
- **`F1`** opens/closes the **Tactical Slate** menu (`Q`/`E` switch tabs, `Esc` closes).
  While open, game input is paused and the right-hand inspector describes the focused item.

| Tab | What is in it |
|---|---|
| **Performance** | Live FPS history, per-stage frame breakdown, command translators, CPU, GPU VRAM & process RAM, texture queue, pipelines, and caches |
| **Game Settings** | Upscaling (**Native AA** → **Ultra Performance**) & frame generation, **Vignette** and **Depth of Field** toggles, and the title's own quality knobs (Apply / Force apply / Revert / Restore all) |
| **Lighting** | No-RT indirect light stand-in, crease shading, and indoor reflections (`F6`/`F7` adjust light, `F8` toggles crease shading, `F9` resets) |
| **Runtime** | Live frame cap (30 / 40 / 60 / Uncapped), texture, pipeline, and overlay switches |
| **Tools** | In-game **Save Account Picker**, log counters / VRAM breakdown dump, and pipeline library save |
| **Cheats** | Opt-in story-mode tools (enable under *Runtime → Overlay & Interface*), byte-checked before calling |

Settings persist in `%LOCALAPPDATA%\revictory\overlay.txt`.

---

## Upscaling and frame generation (AMD FSR & NVIDIA DLSS)

<p align="center">
  <img src=".github/assets/upscaling.svg" alt="Upscaling and Frame Generation Matrix" width="880" />
</p>

Both **AMD FidelityFX SDK 2.4.0** (FSR 4 / FSR 3.1) and **NVIDIA Streamline SDK 2.14.1**
(DLSS Super Resolution / DLAA + DLSS Frame Generation + Reflex) are bundled and extracted
to `%LOCALAPPDATA%\revictory\` on first use. Pick your upscaler and frame generation mode
in **Settings → Upscaling & Quality**.

- **AMD:** FSR 4 (default, falls back to FSR 3.1 if unsupported) + Frame Generation.
- **NVIDIA:** DLSS / DLAA + DLSS Frame Generation (2x / 3x / 4x).
- **HUD-less frame generation (on by default):** Keeps text and the minimap out of
  interpolation.
- **Live changes (`F1`):** Frame generation on/off, FSR 3.1 ↔ 4, and frame cap apply
  immediately; changing upscaler profile (`native`..`ultra-performance` or `off`) takes
  effect on the next launch.
- **Pacing tip:** For smooth frame-gen pacing, cap the base frame rate at half your
  monitor's refresh rate (e.g. 60 fps base on a 120 Hz screen).

---

## Streaming & graphics memory

<p align="center">
  <img src=".github/assets/memory-tiers.svg" alt="VRAM Residency Tiers and Memory Architecture" width="880" />
</p>

- **Software page table (default):** Tracks the title's 64 KiB page remaps in user space
  and maps pages lazily on touch instead of paying up to 2 ms per Windows virtual-memory
  call. DirectStorage requests are served oldest batch first, and texture uploads never
  sample half-written pages.
- **32-bit graphics heap guard:** Reserves a zero-commit placeholder stretch below 4 GiB
  early at startup so the title's 32-bit graphics heap always fits even when drivers or
  overlays fragment low virtual memory.
- **VRAM tiers & residency policy:** Adapts residency targets to your GPU's VRAM tier
  (8–12 GB, 12–16 GB, >16 GB; GPUs with ≤ 8 GB auto-default to Series S), keeps ReBAR
  mapped windows 5% below the residency sweep line so live bindless textures aren't
  evicted, repacks half-empty blocks, and uses neutral stand-ins (never stale textures or
  zeroed occlusion images) while a surface loads.
- **Recent RAM cuts:** Reduced process working set by ~10 GiB and private commit by
  ~7.5 GiB via tighter backing pools, write-watched big-block allocation, and optional
  read-only page eviction.

---

## Ray tracing

- **Ray tracing toggle** (Settings → Upscaling & Quality) enables the title's own
  ray-traced lighting, reflections, and global illumination by rebuilding and traversing
  console acceleration structures in D3D12 (currently ~30 fps on RX 9070 XT, up from
  15–20 fps; optimization is ongoing).
- **No-RT stand-in (default):** Stencil-based interior masking, GBuffer normal-aware
  shading, and night light pop-in fixes so outdoor lighting stays untouched while dark
  interiors and glass reflections remain cleanly lit without ray tracing.

---

## Logs and troubleshooting

| What | Where |
|---|---|
| Run logs | `%LOCALAPPDATA%\revictory\logs\` (or **Open Logs Folder** in the launcher) |
| Crash records & minidumps | `%LOCALAPPDATA%\revictory\data\<title id>\` |
| Overlay & launcher settings | `%LOCALAPPDATA%\revictory\overlay.txt` / `launcher.txt` |
| Shader & pipeline caches | `%LOCALAPPDATA%\revictory\cache` |

**Troubleshooting checklist:**

1. Enable **Safe settings** in the launcher.
2. Turn off the **software page table** in **Settings → Engine & Memory**.
3. Delete `%LOCALAPPDATA%\revictory\overlay.txt` to clear saved menu overrides.
4. Clearing the shader cache is **not** needed — caches are versioned by translator &
   settings hash automatically.

---

## How it works

<p align="center">
  <img src=".github/assets/architecture.svg" alt="ReVIctory Architecture Pipeline" width="880" />
</p>

ReVIctory loads the title's executable directly into a Windows x64 process, answers its
console OS/runtime calls, and translates its graphics and shaders to native PC Direct3D 12:

- **`crates/victory-gpu`** — Console D3D12.X → PC D3D12 backend: multi-threaded thin
  command-list translation, barrier coalescing, small-buffer `card_pool`, VRAM tier
  residency manager, FidelityFX/Streamline bridges, and the Tactical Slate `F1`/`F3`
  overlay.
- **`crates/victory-shader` + `crates/victory-dxil`** — Ahead-of-time RDNA 2 → DXIL
  compiler supporting native Wave64 (AMD) and Wave32 lowering (NVIDIA), native FP16
  chains, pure CBV CSE, packed shader caching, and a two-tier PSO library.
- **`crates/victory-recomp`** — Surgical x86-64 recompilation of 30+ hot title functions
  (descriptor table binding, vertex stream binding, constant ring allocation, and
  AVX2/AVX-512 spatial culling).
- **`crates/victory-loader`** — Byte-checked load-time patches: custom/ultrawide
  resolutions, UI scaling, ring sizing, frame-rate limiter, settings menu hooks, and
  DualSense/DualShock 4 adaptive triggers, light bar, and USB haptics.
- **`crates/victory-hle`** — Runtime services: software page table & `< 4 GiB` heap
  guard, DirectStorage, multi-threaded Opus & reverb DSP offload, XInput + native Sony
  HID controllers, offline Xbox Live, and isolated save profiles.
- **`crates/victory-replay`** — Offline frame capture replayer, divergence analyzer, and
  pass-editing diagnostics.
- **`apps/victory`** — Frameless Win32 launcher with embedded FidelityFX/Streamline DLLs,
  Windows 10 Agility SDK installer, and pagefile helper.

---

## Repacks and third-party distributions

ReVIctory **does not** create, endorse, link to, or support repacks or third-party
bundles that distribute copyrighted game files, proprietary assets, encryption keys, or
cracks. Issues originating from repacked or modified distributions are out of scope.

If you redistribute a build, distribute **only** binaries built from this repository's
source (alongside its GPL-3.0 licence) and require every user to supply their own
lawfully obtained title files. Never include game files or proprietary assets in any
release archive.

---

## Credits

This is a fork of **[ReTerryDavis/ReVIctory](https://github.com/ReTerryDavis/ReVIctory)**,
with improved performance, a pre-built release, and the `Revictory-setup.exe` installer.

Built on **[VIctory](https://github.com/Marvisak/VIctory)** (Marvisak & contributors) and
**[fxceless/victory-fork](https://github.com/fxceless/victory-fork)**, with fixes and
improvements adapted from the wider community (full commit attribution is preserved in git history):

- **Upstream & community forks:** [DexNom/VIctory](https://github.com/DexNom/VIctory), [Belobug/VIctory-Belobug-AMD](https://github.com/Belobug/VIctory-Belobug-AMD), [myokex/victory-amd](https://github.com/myokex/victory-amd), [FQY55kai/ZJOU-VICTORY](https://github.com/FQY55kai/ZJOU-VICTORY), [TrustNo1/Darner](https://codefloe.com/TrustNo1/Darner) (Wave32/NVIDIA fixes), [VIctory-xmem](https://github.com/lobomfz/VIctory-xmem) (DualSense/DS4 effects), [monte-alt/vesper](https://github.com/monte-alt/vesper) (AMD hardware BVH4 RT, VRAM/RAM leak fixes, GPU timestamp profiler, and shader/CPU optimizations), and VIda / VIctory-AMD-UM.
- **Additional contributors & references:** RX 7900 XTX fork, romainhedouin, Spexivus, joroyt, tightfall, Joshua Odom, Geckomacabre, cxy0072019-sketch, and all ReVIctory PR contributors. ([XCL](https://github.com/ivall/xcl) was consulted as a reference only; no code from it is included.)

## License

GPL-3.0-or-later, as VIctory. See [LICENSE](LICENSE). Bundled third-party
redistributables and format tables remain under their respective terms.
