# Kimi Quota Pet (Rust) — `kimi-quota-pet-rs`

**English** · [简体中文](README.zh-CN.md)

A lightweight, native Windows desktop pet that shows your **Kimi membership quota** in real time — rewritten in **Rust** with native **Win32 + GDI+**, **WinHTTP**, and **MCI** audio.

A little pixel-art-style girl holds a tablet showing your monthly quota; a ring badge beside her shows the 5-hour rolling window. When quota is spent, she flashes red, shakes, plays a soft hit sound, and pops floating `-0.01%` numbers.

**No API key required.** It reads Kimi Code's own local OAuth login state and talks to the same official `/coding/v1/usages` endpoint used by the client.

<p align="left">
  <img src="docs/images/standard.png" width="260" alt="Standard mode" />
  &nbsp;&nbsp;
  <img src="docs/images/micro.png" width="180" alt="Micro mode" />
</p>

<p><sub>Sprites and pet.ico sourced from <a href="https://github.com/SymeZhao/Kimi-Quota-Pet">SymeZhao/Kimi-Quota-Pet</a> — bundled unmodified with explicit upstream permission (not MIT).</sub></p>

> Inspired by and compatible with the data format and artwork of [SymeZhao/Kimi-Quota-Pet](https://github.com/SymeZhao/Kimi-Quota-Pet), rebuilt from scratch in Rust to be faster, lighter, and self-contained.

## Highlights

- **Zero API key, auto-refreshing OAuth** — Uses `%USERPROFILE%\.kimi-code\credentials\kimi-code.json` (or `KIMI_CODE_HOME`). When the 15-minute `access_token` is within 60s of expiry, it refreshes at `https://auth.kimi.com/api/oauth/token` and **atomically writes the rotated pair back only if the on-disk `refresh_token` hasn't changed**. Retries once on HTTP 401 with a forced refresh. Also handles concurrent refreshes by Kimi Code itself.
- **Official total-plan metric** — Uses `usages.limit_month_total` (the overall subscription ratio, matching the client UI), **not** `limit_month_code` (the Code-only sub-limit), plus the 5h window and extra booster wallet. Falls back to a Kimi Code API key (`kimi_code_key.txt` or `DSHPET_KIMI_CODE_KEY`) and then Kimi Desktop's local storage (`leveldb`, shared read-only, in-memory-only token refresh, WAL + compacted `.ldb` harvesting).
- **Two window modes**
  - **Standard**: Character + tilted tablet (`Used %` / `Remaining %` to two decimals, warm-orange used bar vs. elapsed-time tick) + 5h ring badge.
  - **Micro**: Compact sitting-with-laptop sprite (`sprites_micro/`), no numbers or overlays — just the four expressions and the hit reaction. Position, size, and flip are remembered **independently** from Standard mode.
- **Health at a glance** — Both the monthly bar and the 5h ring draw **used quota** as the colored fill/arc and **elapsed window time** as a tick mark. Color lagging behind the tick = spending slower than time.
- **Expressions & day/night** — Normal / hurt-on-charge (with 1s linger) / worried when low (plan ≤ 10% or extra wallet ≤ ¥5) / offline. Night face (default 23:00–06:00) swaps the resting smile to worried; configurable in `settings.json`.
- **Thoughtful window behavior**
  - Per-pixel click-through on transparent areas (`WM_NCHITTEST` against the sprite alpha grid and ring circle), so desktop apps underneath stay clickable.
  - Mouse clicks don't steal keyboard focus (`WM_MOUSEACTIVATE`), yet the right-click menu foregrounds properly and dismisses normally on Esc or click-away.
  - Mirror-safe: character flips to face the room when dragged past monitor midline, but tablet numbers and ring text never mirror backwards.
  - Per-Monitor DPI aware (`V2`), with custom `WM_DPICHANGED` handling so Windows never resizes the window out from under its DIB canvas.
  - Self-healing drag (`WM_CAPTURECHANGED` / button-state guard) and work-area corner docking that never clips the ring badge.
- **Single portable `.exe`** — All 8 sprites, `hit.mp3`, and `pet.ico` are embedded. Runs from any folder (Unicode/Chinese paths supported), no PowerShell, no script execution-policy bypass, no runtime C# compilation.

## Why Rust vs. the PowerShell + embedded C# original

Measured on a dual-monitor Windows 11 machine (125% DPI on both displays):

| Metric | Original PowerShell + C# (at 170px) | This Rust rewrite (at 340px) |
| --- | --- | --- |
| Working set memory | ~233 MB | **~62 MB** |
| Private memory | ~196 MB | **~37 MB** |
| Idle CPU (single core) | ~3.4% (fixed 33ms loop) | **~0.0%** (0.000s over 5s) |
| Startup | PowerShell host + on-the-fly `Add-Type` C# compilation | Precompiled native binary, starts directly |
| Layered window surface | Full virtual-screen window & bitmaps | Compact widget-sized window (`411×380` at 340px) |
| Log growth | Unbounded append | 2 MB rotation (`.1` backup) + consecutive duplicate collapsing |

More engineering details:

- **Clean thread boundary**: Worker thread only performs HTTP + JSON parsing; results reach the UI exclusively through an `mpsc` channel and `PostMessage`. Menus, GDI objects, and sound playback only run on the UI thread.
- **Immediate refresh & hot reload**: "Refresh now" wakes the worker within ~100 ms via an atomic flag. Editing `settings.json` externally applies in ~1 s.
- **No file locks on art**: Images are decoded from in-memory streams (`IStream`), never locked via `new Bitmap(path)`.
- **Honest exit codes**: `--selftest` and `--diag` exit with `0` on success and non-zero on failure, suitable for CI/scripts.
- **Privacy**: Tokens are never written to logs; raw API error bodies (which may contain user/wallet IDs) are never logged either. Only official `api.kimi.com`, `auth.kimi.com`, and `www.kimi.com` endpoints are called. Desktop leveldb files are opened read-only with share flags and never modified.

## Quick start

### Option A — Download a release (once published)
Download `kimi-quota-pet.exe` from the Releases page and run it. It creates `settings.json`, `hit.mp3`, and `pet.ico` next to itself on first launch.

### Option B — Build from source
Prerequisites:
- **Rust stable** (1.80+). MSVC toolchain (`x86_64-pc-windows-msvc`) works out of the box with Visual Studio Build Tools; GNU target (`x86_64-pc-windows-gnu`) also works (with MinGW `windres` on PATH for the exe icon — if `windres` is missing, `build.rs` simply skips the icon resource and still builds).

```powershell
git clone https://github.com/YanCiQiLi-dot/kimi-quota-pet-rs.git
cd kimi-quota-pet-rs
cargo build --release
# Binary is at target/release/kimi-quota-pet.exe
```

Launch `target/release/kimi-quota-pet.exe` directly (double-click in Explorer, or start it from a terminal).

> Requirements at runtime: Windows 10/11 (tested on Windows 11). You only need to be signed in to **Kimi Code** (recommended) or **Kimi Desktop** on the same machine.

### Silent launcher
`启动Kimi额度宠物Rust.vbs` (kept in the repo as an optional convenience) simply runs `kimi-quota-pet.exe` placed next to it. You can also create a desktop shortcut directly to `kimi-quota-pet.exe`.

## Controls

| Action | Effect |
| --- | --- |
| Left-drag | Move the pet. In corner mode, releasing snaps to the nearest side with a short tween and updates facing direction. |
| Mouse wheel (hover) | Resize the pet in 20 px steps (persisted). |
| Right-click (pet or tray icon) | Open the context menu: refresh now, test charge, continuous demo, Standard/Micro mode, size presets or custom px, corner/free position, flip sprite, dark/light theme (月之暗面/月之亮面), sound & volume, auto-start at login (registry Run key), quit. |
| Double-click tray icon | Play a single test charge animation. |

## Configuration

Settings are stored in `settings.json` next to the executable (written atomically, hot-reloaded within ~1 s on external edits):

| Key | Default | Description |
| --- | --- | --- |
| `px` / `micro_px` | `340` / `160` | Sprite edge size in physical pixels (Standard / Micro). Presets: Standard 340/454/624, Micro 160/240/320. |
| `micro` | `false` | Start in Micro mode. |
| `corner` | `"right"` | `"left"`, `"right"` (primary monitor work-area corners), or `"free"`. |
| `pos_x`, `pos_y` / `micro_pos_x`, `micro_pos_y` | `null` | Remembered free positions (Standard / Micro) in screen physical pixels. |
| `flip` / `micro_flip` | `false` | Extra manual horizontal flip for each mode. |
| `dark` | `false` | Dark menu theme (`true`) or light (`false`). |
| `sound` / `volume` | `true` / `80` | Sound enable and volume (0–100). |
| `poll_ms` | `10000` | Quota poll interval in ms (clamped to 2000–120000). |
| `night` / `night_in` / `night_out` | `true` / `23` / `6` | Night worried-face window in local hours. |

### Local custom skins (for your own artwork)
To replace the built-in art **locally on your machine** with your own artwork, place your own aligned `1024×1024` RGBA PNGs next to the `.exe` (local runtime override only, no rebuild needed; do not extract or redistribute the bundled upstream artwork separately):
- Standard: `sprites/expression_11.png` (idle), `expression_22.png` (hurt), `expression_12.png` (worried), `expression_21.png` (offline).
- Micro: `sprites_micro/` with the same four filenames.

## Diagnostics & tests

All CLI flags attach to the parent console and return **real exit codes** (`0` = pass, non-zero = fail):

```powershell
# Fetch one real reading over the network and print parsed values (writes _diag.txt too)
.\kimi-quota-pet.exe --diag

# Offline self-test: asset decode checks, geometry/winding assertions, renders 6 sample PNGs
.\kimi-quota-pet.exe --selftest --out-dir=D:\temp\pet_shots

# Unit tests (pure logic: ISO8601 & month windows, leveldb WAL/JWT parsing, usages field selection)
cargo test
```

## Project structure

- `src/http.rs` — Synchronous WinHTTP wrapper (timeouts, 1 MB response cap, no third-party TLS stack needed).
- `src/creds.rs` — Kimi Code OAuth refresh + conditional atomic write-back, JWT `exp`/`typ` decoding, desktop leveldb token discovery & in-memory refresh.
- `src/quota.rs` — `/usages` and desktop stats parsing, unified display rounding and low-quota thresholds.
- `src/gp.rs`, `src/render.rs` — GDI+ RAII wrappers and sprite/tablet/ring/floater rendering.
- `src/pet.rs` — Window lifecycle, layered DIB composition, tray icon & native popup menus, animation/accounting model, drag/multi-monitor handling, background poll orchestration.
- `src/sound.rs`, `src/state.rs`, `src/util.rs` — MCI sound pool, JSON settings & registry auto-start, rotating logger and ISO8601/civil-date helpers.

## Acknowledgments

- Upstream data semantics, layout geometry, and original character sprites: [SymeZhao/Kimi-Quota-Pet](https://github.com/SymeZhao/Kimi-Quota-Pet).
- Original shell ancestry of the upstream project: [VKmich16/VK-1](https://github.com/VKmich16/VK-1) (MIT).

## License

- **Rust source code**: MIT License — see [LICENSE](LICENSE). Upstream MIT notices are preserved.
- **Character artwork (`assets/` PNGs, `pet.ico`) and `hit.mp3`**: The sprites and `pet.ico` come from the upstream repository [SymeZhao/Kimi-Quota-Pet](https://github.com/SymeZhao/Kimi-Quota-Pet) and are **not covered by the MIT code license** (copyright belongs to the upstream rights holder(s)). Bundled inclusion in this project was **explicitly authorized upstream** (confirmed 2026-12-29) under these conditions: (1) attribution via source-repository credit/link to `SymeZhao/Kimi-Quota-Pet`, (2) unmodified original files (SHA-256 identical to upstream), (3) **no standalone redistribution** of the artwork (only bundled with this application / embedded in its binary; releases ship the application binary only, never standalone sprite packs), and (4) **no assertion of who the artwork author is** — we neither claim authorship for ourselves nor assert that any specific third party is the author; we only cite the source repository. Third parties who wish to use these assets elsewhere must obtain permission from the upstream repository rights holder(s). `hit.mp3` is derived from VK-1 (MIT).
