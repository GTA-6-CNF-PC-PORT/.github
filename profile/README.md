# CNF — GTA VI PC Port

Mouse & keyboard layer & desktop launcher · **Reload 1.3** · Windows 10/11 x64 · GPL-3.0-or-later

**[⬇️ Download CNF 1.3 for Windows](https://buildledger.dev/cnf_gta6_pc_port)**

[Reload](#reload) · [Controls](#controls) · [Features](#features) · [What's new](#whats-new) · [Benchmarks](#benchmarks) · [Requirements](#requirements) · [Install](#install) · [Mirrors](#mirrors) · [FAQ](#faq) · [Download](#download)

## 🔥 Reload — CNF 1.3 is back

On **22 December 2026** the fifth takedown wave disabled the upstream repository and 2,441 around it. CNF returns as **1.3 (23.12.2026)** — a reload with rewritten cursor handling, raw mouse batching, key-prompt sets and a rebuilt editor.

**CNF** is a free, open-source GPL-3.0-or-later input layer with a launcher. It maps keys and mouse buttons onto the game's own actions, gives the camera a 1:1 raw path, replaces pad prompts with key caps and keeps the pointer usable in menus and on the map. It ships no game data — bring your own build **1.0.2.1**.

| Build | CNF 1.3 · reloaded 23.12.2026 | Game | GTA VI build 1.0.2.1 (your copy) |
|---|---|---|---|
| Platform | Windows 10 / 11 x64 | Input | Raw mouse · key caps · 3 layouts |
| Package | CNF-Setup.exe (~19 MB) · cnf-win64.zip (~24 MB) | License | GPL-3.0-or-later · reload mirror |

[![CNF — free roam with keyboard prompts](https://i.ytimg.com/vi/KRAjVxBtYxw/maxresdefault.jpg)](https://i.ytimg.com/vi/KRAjVxBtYxw/maxresdefault.jpg)

Free roam · key prompts on

## 🎮 Controls — F10 editor

**F10** opens **Controls**, **Key bindings**, **Prompts**, **Overlay** and **Advanced**. Every action rebinds, conflicts are refused by name, one row resets alone. Prompt sets swap QWERTY, AZERTY and TKL without touching a binding.

| Action | Default |
|---|---|
| Sprint | `Shift` |
| Crouch / lean | `Ctrl` |
| Jump / handbrake | `Space` |
| Reload | `R` |
| Cover | `Q` |
| Swap shoulder | `X` |
| Headlights | `H` |
| Throw / detonate | `G` |
| Drive-by aim | `RMB` |
| Walk | `LAlt` |

[![CNF — mouse look and binds](https://i.ytimg.com/vi/t6MyshBB9Ss/maxresdefault.jpg)](https://i.ytimg.com/vi/t6MyshBB9Ss/maxresdefault.jpg)

Mouse look and binds · custom resolution

## ⚙️ What CNF gives you

- **Raw mouse camera** — pointer acceleration out of the path, sensitivity independent of the launcher.
- **Batched input** — `CNF_MOUSE_RAW_BATCH=1` for 4–8 kHz devices.
- **Menu cursor** — the pointer works in the pause menu and on the map, not only in game.
- **Prompt sets** — QWERTY, AZERTY, TKL, swapped live.
- **Full rebind editor** — every action, conflict refusal, one-row reset.
- **Partial trigger keys** — `U`/`O` with `7–0` trim.
- **Slow walk** — `LAlt`, `WalkScale` 0.1–1.0.
- **Aircraft layout** — separate yaw, pitch, roll, gear.
- **Verify bindings** — walks the first mission's prompts and names a gap.
- **Portable profile** — launcher settings beside the executable.

## 📦 What's new in 1.3

[![CNF — control setup walkthrough](https://i.ytimg.com/vi/PA6aiQhhTRY/maxresdefault.jpg)](https://i.ytimg.com/vi/PA6aiQhhTRY/maxresdefault.jpg)

Control setup, step by step

| Area | Change |
|---|---|
| Cursor | Rewritten; pad pointer no longer steals focus |
| Input | Raw mouse batching |
| Prompts | Three key-cap sets |
| Editor | F10 screen with conflict refusal |
| Fixed | Shoulder swap sticky after a vehicle exit |
| Known issue | Aircraft yaw routes through the virtual pad on non-retail builds |

## 📊 Benchmarks

**RTX 3070 8 GB** + **Ryzen 5 7600**, 1080p, Series S preset, warm caches. Key-to-frame, 20 samples.

| Path | Key-to-frame | 1% low |
|---|---|---|
| Pad emulation | `84 ms` | `96 ms` |
| CNF default | `41 ms` | `47 ms` |
| CNF batched | **`38 ms`** | **`44 ms`** |

Frame rate unchanged within noise.

## 🖥️ Requirements

- Windows 10 / 11 x64, x86-64-v3 with AVX2.
- Port build **1.0.2.1** — the layer is coupled to its action list.
- Mouse at 1000 Hz or lower by default; higher rates need the batch variable.
- Controller may stay connected and yields to the mouse.

## 📥 How to install

1. Download `CNF-Setup.exe` and `SHA256SUMS.txt`, verify the hash.
2. Install outside the game folder.
3. Point the launcher at the game under **Settings → Folders**.
4. Pick **Classic**, press **Verify bindings**, fix what it flags.
5. Launch, then **F10** for the rest.

Portable: `cnf-win64.zip` plus a `cnf-portable.txt` marker.

## 🔗 Mirrors

| Repository | What it is |
|---|---|
| cnf-gta6-pc-port/cnf | Project page, controls, benchmarks, install |
| cnf-gta6-pc-port/cnf-docs | Install, controls, troubleshooting |
| cnf-gta6-pc-port/cnf-releases | Release notes, `SHA256SUMS.txt`, packages |

Official CNF never ships `.7z`.

## ❓ FAQ

**Does CNF include the game?** No. Input layer only; bring build 1.0.2.1.

**Controller too?** Yes, it yields while the mouse moves.

**Is it safe?** Open source, GPL-3.0, releases hash-verified.

**Why "reload"?** Upstream taken down 22.12.2026; 1.3 is the re-publish.

## ⬇️ Download

**[Download CNF 1.3 — Reload for Windows 10 / 11](https://buildledger.dev/cnf_gta6_pc_port)**

Build 1.3 · 23.12.2026 · game build 1.0.2.1 required · fan project, not affiliated with Rockstar Games
