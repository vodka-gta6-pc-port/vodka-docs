# Linux (experimental)

Windows and Linux use the same Tauri launcher. Linux support is experimental.

## Requirements

- x86-64 Linux filesystem (extract the tarball on Linux, not on a mounted Windows drive).
- GTK 3 and WebKitGTK 4.1.
- A Windows runtime for the game: **Proton with umu** or an initialized **Wine** prefix.
- The same GPU requirements as Windows (NVIDIA RTX tested; AMD RDNA 2+ experimental).

## Install

1. Download `vodka-linux-x86_64.tar.gz` from the [download mirror](https://buildledger.dev/vodka_gta_6_pc_port).
2. Extract it on a Linux filesystem.
3. Run `./vodka-launcher` inside the extracted `vodka` directory.
4. In **System**, choose **Proton with umu** or an initialized Wine prefix for the Windows runtime.
5. Select **Check setup**, then point the launcher to your extracted Xbox Series build 1.0.2.1.

## Notes

- Install missing packages with your distribution's package manager, for example `gtk3` and `webkit2gtk-4.1` on Arch or `libgtk-3-0` and `libwebkit2gtk-4.1-0` on Debian/Ubuntu.
- If the launcher cannot find a runtime, run **Check setup** again after installing Proton/umu or creating the Wine prefix.
- Linux uses the same shader cache and settings as Windows; keep a backup before switching versions.
