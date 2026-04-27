# Effect Meter

| | |
|-|-|
| **Mod id** | `effectmeter` |
| **Version** | 0.1.0 |
| **Game** | Vintage Story 1.20.0+ |

Reusable, **movable HUD** short-time **meters** per effect type (e.g. bleed, poison), **server-authoritative**.

## This repository (important)

This copy contains **`modinfo.json`**, a **prebuilt** `EffectMeter.dll` in the mod root (if present in your copy), and `_inspect/` helper extracts—**C# source is not included** in the Open Game / Take2Mod tree. If you publish to GitHub you can still host the **binary + json** for players; for open source, add a `src/` and `.csproj` when you are ready to share the code. The `.gitignore` here is relaxed so a distributable `EffectMeter.dll` is not automatically excluded.

## Install (players)

Unzip to `%APPDATA%\Roaming\VintagestoryData\Mods\effectmeter\` (or your portable data’s `Mods` folder) with `modinfo.json`, `EffectMeter.dll`, and `assets/` as usual for a `code` mod.

## License

[MIT](LICENSE) — if third-party or derived code is present in the distributed DLL, note it here when you document the source.

**Author:** adams.
