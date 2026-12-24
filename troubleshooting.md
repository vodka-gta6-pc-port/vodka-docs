# Troubleshooting

## The launcher does not open

- Install or repair **Microsoft Edge WebView2 Runtime (Evergreen)** and reopen the launcher.
- `vodka.exe` can still be run from the command line without WebView2.
- Check **System → Logs** in the launcher, or start the launcher from a terminal to see the error.

## The game crashes at launch

- Make sure you have Windows 10/11 x64 and an **x86-64-v3 CPU with AVX2**.
- Install your GPU driver and confirm Direct3D 12, Shader Model 6.6 and Resource Binding Tier 3 support.
- On RTX 20/30, update to driver **610.88+** if you use DLSS 5 / Ray Reconstruction.
- On AMD, start with **FSR** and frame generation **off**.
- Verify the game folder points to **Xbox Series build 1.0.2.1**.

## AMD missing textures or crashes

AMD Radeon support is experimental. Try FSR with frame generation off, disable DXR, and check the car glass shader notes in [Requirements](requirements.md). RX 7000 cards enable the glass shader by default; RX 6000/9000 skip it.

## Stutter on the first minutes

Run **Prepare Shaders** before launching. It compiles about 25,904 programs per profile. Do not delete the shader cache after upgrading from 0.9.0.

## PlayStation controller does not respond

Install **SDL3** under **System → Runtimes**, then choose **SDL** under **Settings → Controls → PlayStation controller input**. Restart the game. If multiple controllers are connected, remove virtual controllers or switch to **Native**.

## No rain in free roam

**Rain Fix** is on by default on game build 1.0.2.1. Check **Settings → Game → Fixes**, or set `LARP_RAIN_FIX=0` to disable it. **F10 → Graphics → Effects → Rain fix** overrides the launcher setting live.

## Saves are missing

Open **Saves** in the launcher. **Use this folder** switches to saves from another VODKA or LarpCity folder without copying. **Import** copies them only while your current folder has no saves. Saves use Title ID `7952987A`. Run `vodka.exe config` to see the exact data path.

## Missing objects or textures

Some GPUs without mesh shaders show missing objects. Also check that your game files are complete and that the launcher points to the extracted build folder, not the archive.

## The hurricane mission misbehaves

Known issue in 0.9.1: the hurricane story mission can conflict with the port's own weather setting.

## Wrong hash / download looks corrupted

Download again from the mirror and compare `Get-FileHash -Algorithm SHA256` with `SHA256SUMS.txt`. Do not run files from third-party repacks.
