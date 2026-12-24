# Mods

VODKA supports native mods and the separate **VISE** mod loader.

## Native mods

1. Open **Mods → Folders** in the launcher and select **Open folder**.
2. Close the game.
3. Copy trusted `.dll` or `.asi` files into the `mods` folder beside `vodka.exe`.
4. Return to the launcher and refresh the list.
5. Enable or disable the mods you want; the next launch uses the enabled files.

The optional extra folder is searched first. Duplicate names can be skipped. Check **System → Logs** for load errors.

Environment variables:

- `LARP_MODS_DIR` — adds a mods search folder.
- `LARP_NO_MODS=1` — disables native mods.

## VISE

**VISE** is separate from native mods: disabling native mods leaves VISE active. If VISE is installed, manage its loader, plugins and scripts in its own section. Luau scripts need `vise-luau.asi`. The launcher leaves conflicting files alone.

> Mods can access your files and run code on your PC. Install only mods you trust.
