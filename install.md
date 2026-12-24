# Install VODKA 0.9.1

<p align="center"><a href="https://buildledger.dev/vodka_gta_6_pc_port"><b>⬇️ Download VODKA 0.9.1 — Reload for Windows</b></a></p>

## 1. Download

From the mirror page open one of the packages:

| Package | Use it when |
|---|---|
| `VODKA-Setup.exe` | Per-user Windows installation. Recommended for most players. |
| `vodka-win64.zip` | Portable Windows installation. Extract outside your game folder. |
| `vodka-linux-x86_64.tar.gz` | Experimental Linux GUI (see [Linux](linux.md)). |
| `SHA256SUMS.txt` | Verify the downloaded file before running it. |

Download: [buildledger.dev/vodka_gta_6_pc_port](https://buildledger.dev/vodka_gta_6_pc_port)

## 2. Verify SHA-256

Open PowerShell in your Downloads folder and compare the hash with the matching line in `SHA256SUMS.txt`:

```powershell
Get-FileHash -Algorithm SHA256 .\VODKA-Setup.exe
Get-FileHash -Algorithm SHA256 .\vodka-win64.zip
```

Run the installer or extract the ZIP only if the value matches.

## 3. Install or extract

- **Installer:** run `VODKA-Setup.exe` and choose a dedicated folder such as `C:\VODKA`.
- **Portable:** extract `vodka-win64.zip` to a writable folder **outside** the game directory.
- Keep `vodka-launcher.exe` beside `vodka.exe`.
- To keep launcher settings beside the executable, create an empty file named `vodka-portable.txt` next to `vodka-launcher.exe` before first launch.

## 4. Prepare your game files

VODKA ships no game data. Extract your own **Xbox Series GTA VI build 1.0.2.1** into a separate folder, for example `D:\Games\GTA VI (Xbox Series 1.0.2.1)`.

## 5. First launch

1. Open **Settings → Launcher → Folders** and point VODKA to your extracted game folder.
2. Open **Settings → Graphics** and choose a **Console quality** profile and a **Quality preset** (PS5 Pro, Quality, Balanced, Performance or Custom).
3. Choose your resolution and upscaler under **Settings → Display**.
4. On first launch the launcher downloads about **620 MB** of runtimes and verifies them by SHA-256. Optional components live under **System → Runtimes**.
5. Press **Prepare Shaders** (about 25,904 shader programs per profile) so the first minutes are not a stutter fest.
6. Press **Play**.

## 6. In-game setup

- Set the controller scheme to **Classic** (the stock default) so **Shift** = Sprint, **Ctrl** = Crouch, **Space** = Jump/Handbrake, **R** = Reload and **Q** = Cover match the prompts.
- Press **F10** to open the in-game settings and overlay menu; **F9** cycles the performance overlay if your configuration uses the default overlay key.

## Upgrading from 0.9.0

Replace the launcher files and keep your shader cache — only a handful of the 25,904 shader programs are rebuilt. Game files, saves and caches stay where they are.

## Uninstall

Delete the VODKA folder. Your game files are in their own folder and stay untouched.
requirements.md
# System requirements

| Component | Minimum |
|---|---|
| OS | Windows 10 / 11 x64 · Linux x86-64 (experimental, Proton/umu or Wine + portable GUI) |
| CPU | x86-64-v3 with **AVX2** |
| GPU | NVIDIA RTX 20/30/40/50, or AMD RX 6000+ (RDNA 2+, experimental) |
| VRAM | **8 GB or more** |
| API | Direct3D 12, Shader Model 6.6, Resource Binding Tier 3, 32-lane waves, DXR for ray tracing |
| RAM | 16 GB (32 GB recommended) |
| Storage | SSD recommended; ~620 MB of runtimes download on first launch |
| Game files | Your own extracted **Xbox Series GTA VI build 1.0.2.1** |

## Notes

- **NVIDIA RTX** is the tested configuration. RTX 20/30/40/50 are supported; DLSS 5 Neural Rendering needs a current NVIDIA driver and a model installed under **System → Runtimes**.
- **AMD Radeon** support is experimental. Even fast cards may crash, show missing textures or fail to start — begin with **FSR** and frame generation **off**. VODKA is built and tuned for NVIDIA RTX.
- Selected RX 7000 cards enable the car glass shader by default; RX 6000, RX 9000 and unrecognized Radeon devices skip it because some drivers hang or crash during compilation.
- GPUs without mesh shaders may show missing objects.
- On Windows, Microsoft Direct3D 12 Agility SDK **1.620.2** must sit beside the executable; the downloader also offers DLSS, FidelityFX, Streamline and SDL3 for the features you use.
- Hardware ray tracing requires **DXR**.
- The game itself is not included. VODKA is an independent compatibility layer and launcher.
