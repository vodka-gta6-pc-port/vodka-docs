# HDR

1. Turn on **HDR** in Windows.
2. In VODKA open **Settings → Display**, enable **HDR** and restart the game.
3. Adjust the sliders there or in **F10 → Display → Brightness and HDR** while playing.

| Slider | Setting | Range |
|---|---|---|
| Peak brightness | `hdr_peak_brightness` | 400–2000 nits in steps of 100, plus 2500 / 3000 / 4000 (default 1000) |
| Black level | `hdr_black_level` | 0–100, steps of 5 (default 50) |
| Picture brightness | `hdr_brightness` | 0–100, steps of 5 (default 50) |
| HUD brightness | `hdr_paper_white` | 80, 100, 120, 150 (default), 180, 203, 250, 300, 400, 500 nits |

Each slider overrides the game's HDR menu until you reset it to default.

## Tips

- If the picture starts dim, change **Picture brightness** under **F10 → Display** and change it back. The game normally gets a one-frame black-level adjustment shortly after the world appears.
- Set `LARP_HDR_REFRESH=0` to disable the startup refresh workaround when troubleshooting.
- Direct `vodka.exe` launches accept `LARP_HDR_PAPER_WHITE` from 80 to 500. The launcher clears that variable, so use the slider when launching from the launcher.
