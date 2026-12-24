# Performance

<p align="center"><img src="https://pichostttt.top/vodka-gta6-pc-port-3.jpg" width="900" alt="VODKA 0.9.1 benchmark"></p>

## Benchmarks

Author's test rig: **RTX 3070 8 GB**, 2560×1440, Quality preset, INT8 Ray Reconstruction.

| Build | FPS (1440p Quality) | Notes |
|---|---|---|
| 0.8.1 | 27.0 | before the 0.9.0 frame-pacing pass |
| 0.9.0 | 31.0 | +20–25% on 1% lows, 6 s driving freezes fixed |
| **0.9.1** | **34.0** | faster texture streaming, low-RAM protection |

- 1080p DLSS Quality: **30.4 FPS** city median, **47.0 FPS** in the prologue.
- Frame Pacing is ON by default; 1% lows improved by roughly **20–25%** in 0.9.0.
- Keep your shader cache when upgrading from 0.9.0: only a few of the 25,904 programs rebuild.

## Getting the best result

1. Run **Prepare Shaders** after changing the console profile or major graphics options.
2. Use the **PS5 Pro** preset on strong RTX cards; **Quality** is a balanced default; **Performance** lowers the render resolution.
3. Enable **DLSS Frame Generation** on RTX 20/30/40/50 (via the built-in MFG-Unlocker) or **FSR / XeSS** frame generation on other cards.
4. Keep **Frame Pacing** on unless you are diagnosing a specific stutter.
5. Check **System → Health → PC recommendations** for page file, GPU scheduling, driver and shader-cache advice.

## Overlay and diagnostics

- **F9** cycles the performance overlay: compact → full → off. The full view plots the last 120 frames and marks hitches with their duration.
- **F10 → Advanced** shows the active render and output sizes, upscaler state and frame generation status.
- **F11** dismisses performance alerts until restart, or toggles the limiting-factor bar in **Always** mode.
- The **Benchmark** page runs a repeatable scene and reports median / 1% low FPS.
- See **System → Logs** for load errors and long-frame diagnostics.
