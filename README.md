# VI-Ultrawide

A drop-in `dxgi.dll` that brings ultrawide and any-resolution support to GTA VI (v1.0.2.1), with a properly scaled HUD. It is made for VIctory and its forks and changes nothing in VIctory itself.

<p align="center">
  <img src="docs/21x9-hud.jpg" width="100%" alt="21:9, 3440x1440, first person at the wheel with the HUD">
  <img src="docs/32x9-hud.jpg" width="100%" alt="32:9, 5120x1440, first person at the wheel with the HUD">
  <br>
  <sub>3440x1440 (v0.1.4) &amp; 5120x1440 (v0.1.5) · 7900XTX, 9950X3D · run on <a href="https://git.disroot.org/bonaza/breakwater-victory-7900xtx">bonaza/breakwater-victory-7900xtx</a> · unreleased first-person mod, 1.5x FOV</sub>
</p>

<details>
<summary><b>21:9 Previews</b></summary>
<br>

<p align="center">
  <img src="docs/21x9-boat.jpg" width="100%" alt="21:9, 3440x1440, driving the boat">
</p>
<p align="center">
  <img src="docs/21x9-dpad.jpg" width="100%" alt="21:9 D-pad held">
</p>
<p align="center">
  <img src="docs/21x9-pause.jpg" width="100%" alt="21:9 pause menu">
</p>
<p align="center">
  <img src="docs/21x9-settings.jpg" width="100%" alt="21:9 settings">
</p>
<p align="center">
  <img src="docs/21x9-help.jpg" width="100%" alt="21:9 help">
</p>
<p align="center">
  <img src="docs/21x9-cutscene.jpg" width="100%" alt="21:9 cutscene">
</p>
<p align="center"><sub>3440x1440 · 7900XTX, 9950X3D · run on <a href="https://git.disroot.org/bonaza/breakwater-victory-7900xtx">bonaza/breakwater-victory-7900xtx</a> · v0.1.2</sub></p>

</details>

<details>
<summary><b>32:9 Previews</b></summary>
<br>

<p align="center">
  <img src="docs/32x9-boat.jpg" width="100%" alt="32:9, 3840x1080, driving the boat">
</p>
<p align="center">
  <img src="docs/32x9-dpad.jpg" width="100%" alt="32:9 D-pad held">
</p>
<p align="center">
  <img src="docs/32x9-pause.jpg" width="100%" alt="32:9 pause menu">
</p>
<p align="center">
  <img src="docs/32x9-settings.jpg" width="100%" alt="32:9 settings">
</p>
<p align="center">
  <img src="docs/32x9-help.jpg" width="100%" alt="32:9 help">
</p>
<p align="center">
  <img src="docs/32x9-cutscene.jpg" width="100%" alt="32:9 cutscene">
</p>
<p align="center"><sub>3840x1080 · 7900XTX, 9950X3D · run on <a href="https://git.disroot.org/bonaza/breakwater-victory-7900xtx">bonaza/breakwater-victory-7900xtx</a> · v0.1.2</sub></p>

</details>

<details>
<summary><b>8K &amp; 64:9 Previews</b></summary>
<br>

<p align="center">
  <img src="docs/8k-native.jpg" width="100%" alt="7680x4320 native">
</p>
<p align="center"><sub>7680x4320, rendered natively (not upscaled) · 7900XTX, 9950X3D · run on <a href="https://git.disroot.org/bonaza/breakwater-victory-7900xtx">bonaza/breakwater-victory-7900xtx</a> · v0.1.2</sub></p>

<p align="center">
  <img src="docs/7680x1080-boat.jpg" width="100%" alt="7680x1080, driving the boat">
</p>
<p align="center">
  <img src="docs/7680x1080-pause.jpg" width="100%" alt="7680x1080 pause menu">
</p>
<p align="center">
  <img src="docs/7680x1080-iguana.jpg" width="100%" alt="7680x1080, iguana cutscene">
</p>
<p align="center"><sub>7680x1080 (64:9) · 7900XTX, 9950X3D · run on <a href="https://git.disroot.org/bonaza/breakwater-victory-7900xtx">bonaza/breakwater-victory-7900xtx</a> · v0.1.2</sub></p>

</details>

## Features

- **Automatic resolution**: runs at your monitor's resolution out of the box (`auto_res`).
- **Any resolution and aspect**: 640x360 up to 7680x4320, so 16:9, 21:9, 32:9, 16:10, 4:3 and more (`res_x`, `res_y`).
- **Field of view (FOV) scaling**: 3D and cutscenes use the real aspect, so nothing is stretched. `fov_scale` widens or narrows it.
- **Proper UI adjustment**: the HUD, minimap, D-pad markers and menus keep their 4K proportions and sit in the right place at any resolution. `hud_scale` makes them smaller or larger.
- **Native rendering**: optionally turn off upscaling for a sharper picture — the game's built-in upscaler alone, or all game and VIctory upscaling including a fork's FSR 4 patch (`disable_upscaling`).
- **Borderless fullscreen**: fitted to the monitor with black bars, or stretched (`borderless_fullscreen`, `scale_to_fit`, `stretch_to_fit`).

## Tested on

| Fork | Result | OS | Hardware |
|---|---|---|---|
| [bonaza/breakwater-victory-7900xtx](https://git.disroot.org/bonaza/breakwater-victory-7900xtx) | 3440x1440, 3840x1080, 5120x1440, 7680x1080, 7680x4320 | Arch | 7900XTX |
| [lobomfz/VIctory-xmem](https://github.com/lobomfz/VIctory-xmem) | 3440x1440, 5120x1440 | Arch | 7900XTX |
| [kroeeee-eeee/VIctory-Linux-Proton-Wine-7900XT-XTX](https://github.com/kroeeee-eeee/VIctory-Linux-Proton-Wine-7900XT-XTX) | 3440x1440 | CachyOS | 7900XTX |
| [louketa/paulistalow](https://github.com/louketa/paulistalow) | 5120x1440 | Windows | RTX 5090 |

## Install

1. Copy `dxgi.dll` next to VIctory's own `victory.exe`.
2. Linux/Proton only: add `dxgi=n,b` to `WINEDLLOVERRIDES` (keep any existing overrides such as `d3d12,d3d12core=n` — do not overwrite them; the mod warns at startup when Wine loaded its builtin `d3d12.dll` instead of vkd3d-proton). Windows needs nothing.
3. Start the game. It runs at your monitor's resolution, and `uw-options.ini` is created next to the dll. Edit it and restart to change anything.

To uninstall, delete `dxgi.dll` and `uw-options.ini`.

## Options (`uw-options.ini`)

| Key | Value | Effect |
|---|---|---|
| `auto_res` | `true` (default) / `false` | while `res_x` and `res_y` are empty, use the monitor's resolution |
| `res_x`, `res_y` | pixels; set both or neither | output resolution (overrides `auto_res`) |
| `borderless_fullscreen` | `true` / `stretch` / `false` | borderless window over the monitor: `true` keeps the picture's shape (black bars when it differs from the monitor), `stretch` fills the monitor |
| `scale_to_fit` | `true` / `false` | scale the game window to fit the monitor keeping its aspect ratio (black bars if shapes differ), whether the game's resolution is smaller or larger than the screen |
| `stretch_to_fit` | `true` / `false` | stretch the game window to fill the monitor (even if that distorts the aspect ratio), whether smaller or larger than the screen |
| `fov_scale` | 0.5 - 2 | camera FOV multiplier |
| `hud_scale` | 0.8 - 2 | HUD and menu size: empty or `1` = 4K proportions, `0.8` = 20% smaller, `2` = twice as large |
| `disable_upscaling` | `full` / `game` / `off` (default) | `full` disables all game and VIctory upscaling (FSR, DLSS, including a fork's FSR 4 renderer patch; leaves external mods alone), `game` only the game's own built-in upscaling: sharper, heavier on the GPU. Old `disable_fsr = true` migrates automatically |
| `ignore_gamever` | `true` / `false` (default) | `true` also patches a game version the mod was not made for (every changed byte is still checked first; nothing is patched if they differ) |

Old ini files gain the new options automatically on the next start; your values are kept.

## Known issues

- On screens wider than 16:9, some title cards are stretched horizontally (chapter titles, "Just Like Paradise") and the intro cutscene is stretched.
- The intro cutscene can jitter on some forks (seen on the 7900XTX fork).
- Rendering 7680x4320 natively (`disable_upscaling = full`), the lighting below pixel row 4096 (the bottom 224 rows) is not covered by the wide-render lighting fix.
- On my system (7900XTX with 24 GB VRAM, 32 GB RAM, Arch, breakwater), 7680x4320 native (`disable_upscaling = full`) crashes while loading: the GPU runs out of video memory. v0.1.4 does the same.

## To-Do

- Toggleable black bars
- Fix the stretched title cards and intro cutscene on ultrawide
- Test on more forks and on Windows

## Feedback

Issues are very welcome and appreciated: bugs, broken UI, crashes, or results on a fork, GPU or resolution not listed above. Please [open an issue](https://github.com/outcome/VI-Ultrawide/issues) with your fork, GPU, resolution and `uw-options.ini`, plus a screenshot if something looks off.

## Build

```
cargo xwin build --release   # on Linux (cargo install cargo-xwin); plain cargo build --release on Windows
```

Output: `target/x86_64-pc-windows-msvc/release/dxgi.dll`. The version info needs mingw's `x86_64-w64-mingw32-windres`.

To add a fix: one function in `src/patches.rs`, one key in `src/options.rs`, rebuild, copy the dll.
