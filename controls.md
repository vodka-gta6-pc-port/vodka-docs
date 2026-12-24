# Controls

## Default keyboard and mouse

| Action | Key |
|---|---|
| Move | `W` `A` `S` `D` |
| Run / sprint | `Shift` |
| Jump / handbrake | `Space` |
| Crouch / lean | `Ctrl` |
| Reload | `R` |
| Cover | `Q` |
| Swap shoulder | `X` |
| Headlights | `H` |
| Throw / detonate | `G` |
| Drive-by aim | Right mouse button |
| Horn | `N` |
| Confirm menus | `Enter` |
| Switch weapon | Mouse wheel |

Aim, driving sensitivity, Extra PC keys and button icons live in **F10 → Controls**. Key bindings are in **F10 → Key bindings**: select an action, press a new key or mouse button; `Esc` cancels, `Delete` clears.

## Shortcuts

| Key | Action |
|---|---|
| `F5` | Temporarily use on-foot controls |
| `F6` | Lock / unlock the cursor |
| `F7` | Switch first-person / third-person camera (can be reassigned) |
| `F8` | Cycle vehicle camera auto-center: Auto → Off → Original |
| `F9` | Cycle performance overlay (compact → full → off) |
| `F10` | Open the settings and quick menu (movable to F1–F4) |
| `F11` | Dismiss performance alerts / toggle the limiting-factor bar |
| `[` / `]` | Adjust aim sensitivity |
| `Alt + Enter` | Toggle borderless fullscreen |

The controller **View + Menu** chord opens settings too.

## Controllers

- Keep your current controller scheme and set the in-game scheme to **Classic**.
- If a PlayStation controller does not respond, install **SDL3** under **System → Runtimes**, then choose **SDL** under **Settings → Controls → PlayStation controller input** and restart the game.
- **Native** gives the controller priority and pauses other controllers while it reports input; **Auto** respects existing environment overrides.
- With multiple controllers, Auto checks for duplicate input from remapping software. Clean up virtual controllers or use Native if you see delayed PlayStation buttons.
- For high polling rates such as 8 kHz, try `LARP_MOUSE_RAW_BATCH=1`.
- Set `LARP_HIDE_PAD_CURSOR=1` to hide the pointer on controller input until the mouse moves again.

## Extra PC keys

- **Shift** — run / auto-sprint (bind **Shift** to **Auto-sprint** under **F10 → Key bindings** for repeated taps).
- **Space** — jump / handbrake.
- **Ctrl** — crouch / lean / dive.
- **H** — headlights.
- **G** — quick throw or detonation.
- **X** — switch shoulders.
- **RMB** — aim from a vehicle without braking.

## Partial triggers

For a minigame that needs a steady trigger, hold **U** for LT or **O** for RT (each starts at 50%). Hold **Alt** as well when a prompt or vehicle interaction does not detect the keys.

| Hold | Decrease | Increase |
|---|---|---|
| `U` (LT) | `7` | `8` |
| `O` (RT) | `9` | `0` |

Release the number to keep that pressure; release `U` / `O` to let go.

## Slow walk

Add `Walk = LAlt` to `bindings.ini` and hold **Left Alt** while moving on foot. Set `WalkScale` between `0.1` and `1.0` (default `0.3`). If `RightStickMouse` uses `Alt`, use **Right Alt** for mouse-stick control.

## Aircraft

Enable **Aircraft bumper yaw** in **F10 → Controls** or **Keybinds → Vehicles and aircraft**. With **Extra PC keys** and native yaw routes on build 1.0.2.1, Xbox **LB/RB** or DualSense **L1/R1** turn the nose. Enable **Aircraft tenkeyless** on keyboards without a number pad.
