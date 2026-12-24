# Settings

<p align="center"><img src="https://pichostttt.top/vodka-gta6-pc-port-3.jpg" width="900" alt="VODKA launcher benchmark and changelog"></p>

## Launcher tabs

| Tab | Main controls |
|---|---|
| **Graphics** | Console quality profile, Quality preset, upscaler, frame generation, Ray Tracing, Reflections, texture streaming, effects |
| **Display** | Resolution, aspect ratio, HDR, frame rate limit, first-person camera, overlays |
| **Controls** | Aim sensitivity, driving, Extra PC keys, button icons, controller input, key bindings |
| **System** | Runtimes, health checks, PC recommendations, logs, version rollback |

Changes save automatically. **Undo** restores only the settings changed by the last profile or preset in the current session.

## Upscalers and frame generation

- **DLSS 5 Neural Rendering** — opt-in on NVIDIA RTX 20/30/40/50 (driver 610.88+), with DLSS Frame Generation and Ray Reconstruction. **Auto** picks model M/L on RTX 40–50 and K elsewhere.
- **AMD FSR** and **Intel XeSS 3.0.2** are available for everyone. XeSS frame generation requires Intel XeSS from **System → Runtimes**.
- **Native DLSS Frame Generation on RTX 20/30/40/50** — built-in Universal MFG-Unlocker v1.7.3 alongside NVIDIA Streamline gives native DLSS Frame Generation (2×–4×) and NVIDIA Reflex.
- **Raw Reflections** *(0.9.1)* — off by default; RTX + DLSS Ray Reconstruction only. Hands reflections to Ray Reconstruction unfiltered for sharper night water and glass.
- **Frame Pacing** — on by default; evens out short and long frames when the CPU is the limit. Can be switched live in **F10**.

Typical `settings.ini` block:

```ini
upscaler = dlss
upscaler_mode = quality
frame_generator = dlss
frame_generation = 2x
reflex = on
```

`upscaler_mode` accepts `native` (DLAA), `ultra quality`, `quality`, `balanced`, `performance` and `ultra performance`.

## Display and ultrawide

- **24 output resolutions** with an aspect-ratio filter: 16:9, 16:10, 21:9, 32:9, 3:2 and 4:3. **Auto** shows all groups with your display's group first.
- **Benchmark** uses the same resolution list and flags black bars or downsampling.
- **VI-Ultrawide** is built into `vodka.exe` (no separate `dxgi.dll`). Enable **Ultrawide options (`uw-options.ini`)** with **Resolution = Auto** to edit `res_x`, `res_y`, `fov_scale`, `hud_scale` and `disable_upscaling`.
- At **3440×1440** or **2560×1080** on Series X, `LARP_UW_MAP=plane` can fix blocky HDR text or oversized pause-map markers.

## In-game menu and overlays

- **F10** opens **Graphics**, **Display**, **Controls**, **Key bindings** and **Advanced**.
- **F9** cycles the performance overlay by default: compact → full → off. The full view plots the last 120 frames and marks hitches with a dot and their duration.
- The menu key can be moved to **F1–F4**; the overlay mode **Off / Simple / Full** is remembered between launches.
- **F11** dismisses performance alerts until restart, or shows/hides the limiting-factor bar when **Performance alerts** is set to **Always**.
- A controller **View + Menu** chord also opens settings.

## Effects

These can be changed under **Settings → Graphics → Effects**, **F10 → Graphics → Effects** or in `settings.ini`:

| Option | What it does |
|---|---|
| `motion_blur` | Camera and object motion blur |
| `depth_of_field` / `LARP_DEPTH_OF_FIELD=0` | Keeps everything in focus when off |
| `color_filter` / `LARP_COLOR_FILTER=0..100` | Reduces the yellow cast without rebuilding shaders |
| `vignette` / `LARP_VIGNETTE=0` | Darkens the corners |
| `aim_vignette` / `LARP_AIM_VIGNETTE=0` | Darkens corners and changes exposure while aiming or driving fast |
| `dark_edges` / `LARP_DARK_EDGES=0` | Darkens screen borders |
| `heat_haze` / `LARP_HEAT_HAZE=0` | Shimmer above hot surfaces |

## Useful environment variables

| Variable | Effect |
|---|---|
| `LARP_RESOLUTION` | Force an output resolution, e.g. `3440x1440` |
| `LARP_FRAME_RATE` | Frame rate limit, e.g. `60` |
| `LARP_PERF_OVERLAY` | Starting performance overlay mode |
| `LARP_PANEL_POSITION` | `top-left`, `top-right`, `bottom-left`, `bottom-right` |
| `LARP_MENU_SCALE` | Menu size 75%–115% |
| `LARP_OVERLAY_OPACITY` | Overlay opacity 40%–100% |
| `LARP_RAIN_FIX=0` | Disable the free-roam rain fix |
| `LARP_MODS_DIR` | Add a mods search folder |
| `LARP_NO_MODS=1` | Disable native mods |
| `LARP_DATA_DIR` / `LARP_CACHE_DIR` | Custom data and cache folders |
| `LARP_HDR_PEAK_BRIGHTNESS`, `LARP_HDR_BLACK_LEVEL`, `LARP_HDR_BRIGHTNESS` | HDR overrides |

Run `vodka.exe config` in the install folder to see the active data and cache paths.
