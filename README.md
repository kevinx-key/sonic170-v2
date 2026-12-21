<p align="center"><img src="logo.png" width="120" alt="kindlestar logo"></p>

# 🎹 CARRERA — Keyboard Lighting Editor

> 🔧 Web lighting tool for **kindlestar CARRERA** (75% keyboard; hotswap + solder). Adapted from the sonic170 v2 editor (v47.79): CARRERA LED zones = LED0 Caps + LED1 power indicator + left/right LED bars (58 LEDs, LED2-59).

**🌐 中文: [中文](README_zh-CN.md)**

## 📄 Files

| File | Description |
|---|---|
| `carrera-rgb-control.html` | **CARRERA web editor** (single file, zero deps, WebHID, offline-capable, current **v1.39**) |
| `sonic170v2-rgb-control.html.bak` | unmodified sonic170 original (rollback reference) |
| `CARRERA_HS_v1.8.4.bin` / `CARRERA_SD_v1.8.4.bin` | hotswap / solder firmware |
| `CARRERA_HS_via.json` / `CARRERA_SD_via.json` | hotswap / solder VIA definitions; `SONIC170_*` / `sonic170_*` are leftover sonic170 assets |

## ✨ Features (v1.39)

- 🔅 **High-contrast test (v1.39 / firmware 1.8.4)** — dot stays at **100**, other lit blocks/base/LED1 drop to **10** (10x contrast) to verify the dot is clearly distinct.

- 🔅 **Higher dot contrast (v1.38 / firmware 1.8.3)** — dot stays at **100**, while other lit blocks/base/LED1 drop from **70 to 40**; 100/40 = 2.5x contrast and a darker overall boot effect.

- 🔅 **Boot dot 150→100 (v1.37 / firmware 1.8.2)** — both boards keep the unified v2 boot script; the moving dot is now **100**, while other lit blocks/base/LED1 stay at **70**.

- 🔅 **Boot dot 200→150 (v1.36 / firmware 1.8.1)** — both boards keep the unified v2 boot script; the moving dot is now **150**, while all other lit blocks/base/LED1 stay at **70**.

- 💡 **Unified boot animation + brightness (v1.35 / firmware 1.8.0)** — both boards now use the v2 boot script (SD old v1 script is kept as `boot_animation_v1.c`); the moving dot is **200**, all other lit blocks/base/LED1 are **70**.

- 🔢 **HS/SD firmware version unified (v1.34)** — both builds are now **1.7.0** (SD no longer uses a separate 1.6.0); embedded firmware, download buttons, `latest.json`, and docs are synced so SD cannot be mistaken for an older build.

- ✂️ **Rear-bar effect cleanup (v1.33 / firmware HS 1.7.0, SD 1.7.0)** — the 58-LED single-row bar now drops effects that have no visible result on a straight strip: **2-14 and 23-27**. Remaining: **0/1, 15-22, 28/29, 31**. The web Pad mode list, VIA Back Light effect list, firmware allowlist, and `PAD_MODE_NEXT` cycle are all synced; old configs with removed modes fall back to Solid. The single-LED Power LED list is unchanged.

- 🎞️ **Fixed 20-frame animation (v1.32)** — The animation now always has exactly 20 frames in one buffer; 5/10/30/60 only set playback speed, with no per-FPS frame banks and no “Copy to Bank”. Importing/loading fewer than 20 frames pads blank frames; more than 20 is truncated with a warning. Legacy `banks` settings still load.

- ⏱️ **FPS bank fix (v1.31)** — 30/60fps banks were being overwritten with 10 frames. `animSwitchBank` now initializes each bank to its fixed size (5/10 → 5/10 frames, 30/60 → 20-frame hardware cap) and resamples the current animation when the target is empty; the FPS dropdown, copy buttons, and connect-time readback all go through the same path. 30/60 are playback rates, not 30/60 frames.

- 💡 **Frame animation as an Effect (v1.30 / firmware HS 1.7.0, SD 1.7.0)** — VIA drops the pattern dropdown; the Back Light **Effect** dropdown now includes **31 Frame Animation**. Selecting 31 makes the firmware switch to the animation slot automatically and hides effect speed/color, leaving only **Animation Brightness** (ID 39, 0-200); selecting 0-29 switches back to pattern 1. `PAD_MODE_NEXT` cycles 0..29 → 31 → 0. One effect list, no pattern selector.

- 🎨 Per-pattern config — 8 pattern slots (3 factory + 5 custom, 58-LED bitmap) with own effect/color/brightness/speed
- 🖌️ Rear LED bar pattern editor — 58 LEDs shown as a **single physical row, left→right** (left board x=0..28 + right board x=29..57) with compressed spacing to fit the whole strip on one screen; eraser / fill / invert / clear / Mirror H (full-row) / Rotate 180° (full-chain mirror) / shift (crosses the board boundary continuously) / direction
- 🎯 **Device-accurate live preview (v1.22 math + v1.25 data colors)** — per-mode port of the QMK 0.33 effect math and time base (`scale16by8` clock, `FASTLED_SCALE8_FIXED`, 180° direction rotation, custom 21/22/26/27/28 timing); v1.25 shows the picker data color 1:1 (a #ff0000 swatch renders as #ff0000; the brightness slider only sets the relative reference for effect v-modulation, so 255,0,0 is never dimmed to 138,0,0), and removes v1.22's separate device strip because the editor itself is now the physical row; v1.24 aligns each rear-bar LED's rendering to the power LED (same 26%/74% facet cut, no transparent border stealing ~30% of the emitting area, size-proportional glow) and lets the per-frame \previewRgba\ own all LED colors
- 🧩 **VIA Back Light page fix (v1.29)** — `Rear Bar` is renamed to `Back Light`; the `showIf` hiding logic is removed so all Back Light controls (enable/direction/pattern/brightness/effect/speed/color) are always visible and editable, and the Power LED controls stay visible too. This is a real merge, not a hidden/deleted control set.
- 🧩 **VIA lighting-page merge (v1.28)** — VIA now has a single `Lighting` page with `Rear Bar` and `Power LED` sections; the `GIF Animation` info submenu and the `Pattern Guide` hint are removed (the pattern dropdown itself labels GIF/normal); Power LED brightness range is now 0-200 and the unused FLICKER option is gone.
- 🧩 **VIA definition rebuild (v1.27)** — based on the compact pre-October definition: restores `layouts.labels` and the Split Backspace / 7U / ISO compatibility layout page (fixes the bottom-row 0.5u short/misaligned geometry); removes the five `CUSTOM_PATTERN_*` menus; the `Lighting` page now drives the rear bar via the custom IDs (brightness/effect/speed/color, channel 0 IDs 22-25); the `RGB_CONTROL` pattern dropdown keeps only **GIF Animation (3)** and **Lighting Effect (1)**; HS/SD, repo-root, and embedded copies are synced.
- 🧩 **VIA keycodes fix (v1.26)** — the VIA JSON `keycodes` entry changed from the compatibility fallback `qmk_lighting` to the explicit `qmk_rgb_matrix_keycodes` (CARRERA firmware uses RGB Matrix); this removes VIA's protocol-13 “lighting subsystem cannot be determined / UG_* and RM_* both exposed” warning. The two embedded HS/SD VIA JSON blocks, repo-root JSON files, and firmware-side JSON files are all updated.
- 🎞️ Frame animation (58-LED, single slot = pattern 3, ≤20 frames × 174B) — brush/eraser/fill/picker/select/onion/mirror/preview, fps banks 5/10/30/60 (30/60 capped at 20 frames), PNG/GIF import, PNG/sheet/GIF export, library, upload/read-back/clear
- 💡 Power LED (LED1) / CapsLock LED (LED0) / Rear LED bar (LED2-59) independent control (brightness ≤200, matching firmware)
- 🔥 In-browser DFU flashing (adapted to CARRERA STM32F072: 128KB = 64 pages × 2KB erase)
- 🌐 EN/CN UI + config import/export + firmware download (embedded CARRERA_HS v1.8.4 / CARRERA_SD v1.8.4)
- ⏫ Update check (repo configurable — asks once on first click; set a default before publishing)

### vs sonic170

| Item | Status |
|---|---|
| Typing feedback effects | removed (not a CARRERA feature) |
| LED count/layout | 13×13(169) → rear bar 58 LEDs, **single physical row left→right (x=0..57)** |
| Direction/transforms | redefined for a 58-LED chain: Direction = chain reverse, Mirror H = full-row mirror, Rotate = 180° full-chain mirror, left/right shift = continuous physical-position move. **Rotate 90° and vertical moves don't exist on a single-chain bar → buttons stay visible but disabled with tooltips** (no fake ops) |
| Animation | 58-LED frames (174B), single slot = pattern 3, ≤20 frames (30/60fps banks capped; value still sent as play rate) |
| DFU | erase switched to F072 (64 × 2KB pages) |
| Update check | repo asked on first click (localStorage `carrera_gh_repo`); asset matching for CARRERA_hs/CARRERA_sd |
| Firmware download | embedded CARRERA_HS v1.8.4 / CARRERA_SD v1.8.4 (both hotswap and solder available) |
| VIA JSON | embedded CARRERA_HS_via.json (0x4351:0x0080) / CARRERA_SD_via.json (0x4351:0x0081) |

> ⚠️ **Matching firmware = v1.8.4** (dual EEPROM domains + zone rendering): page controls patterns/effects/animation via value_id 1-47 into the firmware rgb_control zone system; after the 2s boot effect, zone rendering takes over. **Settings now survive power cycles** (custom F0 EEPROM driver); master OFF intentionally not persisted (B-plan). The persisted page-header magic is unchanged, so settings from older CC01 builds carry over.

## 🚀 Quick start

1. Open `carrera-rgb-control.html` in Chrome/Edge (double-click, fully offline).
2. Click **Connect** and pick the keyboard (0x4351:0x0080).
3. Edit effects/patterns — live once connected (local preview without connection).
4. Flashing: hold **Esc** while plugging in (bootmagic) → DFU, then:
   `dfu-util -d 0483:df11 -a 0 -s 0x08000000:leave -D CARRERA_HS_v1.8.4.bin`

> ⚠️ **Important**: the embedded firmware is **CARRERA_HS v1.8.4** (dual EEPROM domains + zone rendering). To flash: hold **Esc** while plugging in (DFU), then use the page's "Flash Firmware (DFU)" button or dfu-util.

## 📜 License

[MIT No-Claude](LICENSE) © 2026 kindlestar (kevinxu)
