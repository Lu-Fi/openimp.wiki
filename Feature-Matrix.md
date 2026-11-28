# Feature matrix

**Current matrix (generated, filterable):** https://lu-fi.github.io/openimp/feature-matrix.html. It is generated from the status data (`docs/status/features.yaml`, 46 features x SoCs, plus the API evidence per vendor function) and shows: works / not working / in progress (construction sign = open issue labelled `type:wip`) / vendor-equal or better (✅+), the open items with issue numbers, the streamer priorities, the release gates ([Release Gates](Release-Gates)) and badges for cells that changed since RC1 or RC2. Every cell explains itself on hover or click (state, evidence, note, issue). The Markdown source in the repository is `docs/FEATURE_MATRIX.md` (branch `next`); project board: https://github.com/users/Lu-Fi/projects/1.

**Update 2026-11-28 (docs, #99): matrix symbols over the 46 features x 10 SoCs: ✅ 283, ✅+ 82, 🔧 39, 📋 11, ? 1, — 44 (against 2026-11-27: T32 row 34 libimp size 📋 -> ✅+ on the build size measurement 777 against 2089 KB, T32 row 39 kernel Helix hardening 📋 -> — (user decisions 2026-11-28), T33 row 34 ✅+). Per SoC (✅ / ✅+ / 🔧 / 📋): T10 32/10/0/0, T20 32/10/0/0, T21 25/16/1/0, T23 33/10/0/0, T30 35/5/0/3, T31 34/9/0/0, T32 12/1/20/7, T33 15/8/17/1, T40 31/8/1/0, T41 34/5/0/0. T32 API cells Encoder_Get/SetQpgMode, SetChnMapRoi and SetChnQpgAI cache -> qemu (QEMU HERA command lists equal to vendor 2.2.0, #977).**

**State 2026-11-22 (`next` after RC3, docs round 21: no symbol moved, cell texts extended for T23 IVDC direct mode / rmem fit, T31 CBR IDR target and T33 encoder / custom AE and AWB; before that docs round 17: T31 / T41 H.265 vendor headers, T30 NR percentage and day/night re-apply, T33 rate control / AEC / OSD; no symbol change): the matrix below is current.** RC3 `v2026.11.07-rc3` is tagged and released (same tag in OpenIMP and open-tx-isp); the RC3 gate is GREEN: 2017 of 2017 streamer-function cells work on the eight gate SoCs, no open critical/high issue, RC3 milestone empty (the last blockers #84, #94 and #108 were closed on 2026-11-07). Counts and gates: [Per-SoC Status](Per-SoC-Status), [Release Gates](Release-Gates). Since RC3 the T30 column was re-judged on the T30X lab runs (up to b88; WDR / ADR / DRC is now supported, four rows stay planned); the T32 and T33 columns show planned (QEMU only).

## Current matrix (OpenIMP `next`, 2026-11-21, after RC3)

Copied from the generated `docs/FEATURE_MATRIX.md`; every row links to its detail section (full per-SoC text, evidence, vendor behaviour). T32 (PRJ007 module) and T33 (T33L module) are on the bench, no light box yet; both joined the Release 1 gate on 2026-11-25 and were not part of RC3.

| # | Feature | T10 | T20 | T21 | T23 | T30 | T31 | T32 | T33 | T40 | T41 |
|--:|---|---|---|---|---|---|---|---|---|---|---|
|  | **ISP core and image pipeline** |  |  |  |  |  |  |  |  |  |  |
| 1 | [ISP core / sensor bring-up](https://github.com/Lu-Fi/openimp/blob/next/docs/FEATURE_MATRIX.md#1-isp-core--sensor-bring-up) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| 2 | [Reload / error handling (rmmod, stop/start)](https://github.com/Lu-Fi/openimp/blob/next/docs/FEATURE_MATRIX.md#2-reload--error-handling-rmmod-stopstart) | ✅+ | ✅+ | ✅+ | ✅+ | ✅ | ✅+ | ✅ | ✅ | ✅+ | ✅+ |
| 3 | [Boot guard (protection against boot loops)](https://github.com/Lu-Fi/openimp/blob/next/docs/FEATURE_MATRIX.md#3-boot-guard-protection-against-boot-loops) | ✅ | ✅ | ✅ | ✅ | 📋 | ✅ | 🔧 | ✅ | ✅ | — |
|  | **Exposure (AE)** |  |  |  |  |  |  |  |  |  |  |
| 4 | [AE control](https://github.com/Lu-Fi/openimp/blob/next/docs/FEATURE_MATRIX.md#4-ae-control) | ✅ | ✅ | ✅+ | ✅+ | ✅ | ✅ | 🔧 | ✅+ | ✅+ | ✅ |
| 5 | [AE compensation, backlight, highlight](https://github.com/Lu-Fi/openimp/blob/next/docs/FEATURE_MATRIX.md#5-ae-compensation-backlight-highlight) | ✅ | ✅ | 🔧 | ✅ | ✅ | ✅ | 🔧 | 🔧 | ✅ | ✅ |
| 6 | [Max gain, IT max, sensor FPS](https://github.com/Lu-Fi/openimp/blob/next/docs/FEATURE_MATRIX.md#6-max-gain-it-max-sensor-fps) | ✅ | ✅ | ✅+ | ✅ | ✅ | ✅ | 🔧 | 🔧 | ✅ | ✅ |
| 7 | [Anti-flicker (50/60 Hz)](https://github.com/Lu-Fi/openimp/blob/next/docs/FEATURE_MATRIX.md#7-anti-flicker-5060-hz) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | 🔧 | ✅+ | ✅+ | ✅ |
|  | **Colour and image quality** |  |  |  |  |  |  |  |  |  |  |
| 8 | [White balance (AWB, presets, manual)](https://github.com/Lu-Fi/openimp/blob/next/docs/FEATURE_MATRIX.md#8-white-balance-awb-presets-manual) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | 🔧 | ✅+ | ✅ | ✅ |
| 9 | [CCM / LSC (lens shading)](https://github.com/Lu-Fi/openimp/blob/next/docs/FEATURE_MATRIX.md#9-ccm--lsc-lens-shading) | ✅+ | ✅ | ✅ | ✅ | ✅ | ✅ | 🔧 | 🔧 | ✅+ | ✅ |
| 10 | [Day/night switching (ISP side)](https://github.com/Lu-Fi/openimp/blob/next/docs/FEATURE_MATRIX.md#10-daynight-switching-isp-side) | ✅ | ✅ | ✅ | ✅+ | ✅ | ✅ | 🔧 | ✅ | ✅ | ✅ |
| 11 | [IR cut / IR LED](https://github.com/Lu-Fi/openimp/blob/next/docs/FEATURE_MATRIX.md#11-ir-cut--ir-led) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | — | ✅ | ✅ |
| 12 | [Brightness / contrast / saturation / sharpness / hue](https://github.com/Lu-Fi/openimp/blob/next/docs/FEATURE_MATRIX.md#12-brightness--contrast--saturation--sharpness--hue) | ✅ | ✅ | ✅+ | ✅ | ✅ | ✅ | 🔧 | 🔧 | ✅ | ✅ |
| 13 | [Mirror / flip](https://github.com/Lu-Fi/openimp/blob/next/docs/FEATURE_MATRIX.md#13-mirror--flip) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| 14 | [WDR / ADR / DRC](https://github.com/Lu-Fi/openimp/blob/next/docs/FEATURE_MATRIX.md#14-wdr--adr--drc) | ✅ | ✅+ | ✅ | ✅ | ✅ | ✅ | 🔧 | 🔧 | ✅ | ✅ |
| 15 | [Defog](https://github.com/Lu-Fi/openimp/blob/next/docs/FEATURE_MATRIX.md#15-defog) | ✅ | ✅+ | ? | ✅ | ✅ | ✅ | 🔧 | 🔧 | — | ✅+ |
| 16 | [Noise reduction (2DNR/3DNR, Sinter, Temper)](https://github.com/Lu-Fi/openimp/blob/next/docs/FEATURE_MATRIX.md#16-noise-reduction-2dnr3dnr-sinter-temper) | ✅+ | ✅+ | ✅+ | ✅ | ✅ | ✅ | 🔧 | 🔧 | ✅ | ✅ |
| 17 | [DPC (defect pixels)](https://github.com/Lu-Fi/openimp/blob/next/docs/FEATURE_MATRIX.md#17-dpc-defect-pixels) | ✅+ | ✅+ | ✅ | ✅ | ✅ | ✅ | 🔧 | 🔧 | — | ✅ |
| 18 | [Scene mode / colour effects (B/W, negative, sepia, vivid)](https://github.com/Lu-Fi/openimp/blob/next/docs/FEATURE_MATRIX.md#18-scene-mode--colour-effects-bw-negative-sepia-vivid) | ✅+ | ✅ | ✅+ | ✅ | ✅ | ✅ | 🔧 | 🔧 | — | — |
| 19 | [Privacy mask (ISP hardware block)](https://github.com/Lu-Fi/openimp/blob/next/docs/FEATURE_MATRIX.md#19-privacy-mask-isp-hardware-block) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | 🔧 | ✅ | ✅ | ✅ |
| 20 | [Front crop / scaler level / CSC presets](https://github.com/Lu-Fi/openimp/blob/next/docs/FEATURE_MATRIX.md#20-front-crop--scaler-level--csc-presets) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | 🔧 | 🔧 | ✅+ | ✅ |
| 21 | [Rotation 90°/270°](https://github.com/Lu-Fi/openimp/blob/next/docs/FEATURE_MATRIX.md#21-rotation-90270) | ✅+ | ✅+ | ✅+ | ✅ | ✅+ | ✅ | 🔧 | ✅+ | ✅ | ✅ |
|  | **Video encoder and streams** |  |  |  |  |  |  |  |  |  |  |
| 22 | [H.264](https://github.com/Lu-Fi/openimp/blob/next/docs/FEATURE_MATRIX.md#22-h264) | ✅ | ✅ | ✅ | ✅+ | ✅+ | ✅ | ✅ | ✅ | ✅ | ✅ |
| 23 | [H.265 / HEVC](https://github.com/Lu-Fi/openimp/blob/next/docs/FEATURE_MATRIX.md#23-h265--hevc) | — | — | — | — | ✅ | ✅ | ✅ | 🔧 | ✅ | ✅ |
| 24 | [JPEG / MJPEG / snapshot](https://github.com/Lu-Fi/openimp/blob/next/docs/FEATURE_MATRIX.md#24-jpeg--mjpeg--snapshot) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅+ | ✅ | ✅ |
| 25 | [Sub-stream / scaler (ch1 640×360)](https://github.com/Lu-Fi/openimp/blob/next/docs/FEATURE_MATRIX.md#25-sub-stream--scaler-ch1-640360) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| 26 | [Rate-control mode (CBR/VBR/FixQP/Capped*/SMART)](https://github.com/Lu-Fi/openimp/blob/next/docs/FEATURE_MATRIX.md#26-rate-control-mode-cbrvbrfixqpcappedsmart) | ✅+ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | 🔧 | ✅ | ✅ |
| 27 | [RC parameters (QP steps, staticTime, changePos, qualityLvl, I bias)](https://github.com/Lu-Fi/openimp/blob/next/docs/FEATURE_MATRIX.md#27-rc-parameters-qp-steps-statictime-changepos-qualitylvl-i-bias) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| 28 | [OSD: text, bitmap, rectangle, line, cover](https://github.com/Lu-Fi/openimp/blob/next/docs/FEATURE_MATRIX.md#28-osd-text-bitmap-rectangle-line-cover) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅+ | ✅ |
| 29 | [IVS / motion detection](https://github.com/Lu-Fi/openimp/blob/next/docs/FEATURE_MATRIX.md#29-ivs--motion-detection) | ✅ | ✅+ | ✅ | ✅ | ✅ | ✅+ | ✅ | 🔧 | ✅ | ✅ |
| 30 | [Frame source / VBM pool](https://github.com/Lu-Fi/openimp/blob/next/docs/FEATURE_MATRIX.md#30-frame-source--vbm-pool) | ✅ | ✅ | ✅+ | ✅ | ✅ | ✅ | 🔧 | 🔧 | ✅ | ✅ |
|  | **Audio (documentation only, no tests)** |  |  |  |  |  |  |  |  |  |  |
| 31 | [Audio input (AI)](https://github.com/Lu-Fi/openimp/blob/next/docs/FEATURE_MATRIX.md#31-audio-input-ai) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | — | — | ✅ | — |
| 32 | [Audio output (AO, speaker)](https://github.com/Lu-Fi/openimp/blob/next/docs/FEATURE_MATRIX.md#32-audio-output-ao-speaker) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | — | — | ✅ | — |
| 33 | [Echo cancellation (AEC)](https://github.com/Lu-Fi/openimp/blob/next/docs/FEATURE_MATRIX.md#33-echo-cancellation-aec) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅+ | — | — | 🔧 | — |
|  | **Memory, size, load** |  |  |  |  |  |  |  |  |  |  |
| 34 | [libimp size (code + data)](https://github.com/Lu-Fi/openimp/blob/next/docs/FEATURE_MATRIX.md#34-libimp-size-code--data) | ✅+ | ✅+ | ✅+ | ✅+ | ✅+ | ✅+ | ✅+ | ✅+ | ✅+ | ✅+ |
| 35 | [Kernel module size](https://github.com/Lu-Fi/openimp/blob/next/docs/FEATURE_MATRIX.md#35-kernel-module-size) | ✅ | ✅ | ✅+ | ✅+ | ✅+ | ✅+ | 📋 | ✅+ | ✅ | ✅ |
| 36 | [Video memory (rmem) / MemFree](https://github.com/Lu-Fi/openimp/blob/next/docs/FEATURE_MATRIX.md#36-video-memory-rmem--memfree) | ✅ | ✅ | ✅+ | ✅+ | ✅ | ✅ | 📋 | ✅ | ✅ | ✅ |
| 37 | [Reference-frame sharing (BUF_SHARE_CFG)](https://github.com/Lu-Fi/openimp/blob/next/docs/FEATURE_MATRIX.md#37-reference-frame-sharing-buf_share_cfg) | — | — | ✅+ | ✅+ | — | — | 📋 | ✅ | — | — |
| 38 | [CPU load (documented figures)](https://github.com/Lu-Fi/openimp/blob/next/docs/FEATURE_MATRIX.md#38-cpu-load-documented-figures) | ✅ | ✅ | ✅+ | ✅ | ✅+ | ✅ | 📋 | ✅+ | ✅ | ✅ |
|  | **Stability, helper libraries, telemetry** |  |  |  |  |  |  |  |  |  |  |
| 39 | [Kernel soc_vpu / Helix hardening](https://github.com/Lu-Fi/openimp/blob/next/docs/FEATURE_MATRIX.md#39-kernel-soc_vpu--helix-hardening) | ✅+ | ✅+ | ✅ | ✅+ | 📋 | — | — | 📋 | — | ✅ |
| 40 | [AVPU kernel driver (T31/T40/T41) review](https://github.com/Lu-Fi/openimp/blob/next/docs/FEATURE_MATRIX.md#40-avpu-kernel-driver-t31t40t41-review) | — | — | — | — | — | ✅+ | — | 🔧 | ✅ | ✅ |
| 41 | [Long-term stability / hangs](https://github.com/Lu-Fi/openimp/blob/next/docs/FEATURE_MATRIX.md#41-long-term-stability--hangs) | ✅ | ✅ | ✅ | ✅ | 📋 | ✅ | 📋 | 🔧 | ✅ | ✅ |
| 42 | [Helper libraries libalog / libsysutils](https://github.com/Lu-Fi/openimp/blob/next/docs/FEATURE_MATRIX.md#42-helper-libraries-libalog--libsysutils) | ✅+ | ✅+ | ✅+ | ✅+ | ✅ | ✅+ | 🔧 | 🔧 | ✅+ | ✅+ |
| 43 | [Tuning getters / readback](https://github.com/Lu-Fi/openimp/blob/next/docs/FEATURE_MATRIX.md#43-tuning-getters--readback) | ✅ | ✅ | ✅+ | ✅ | ✅ | ✅ | 🔧 | ✅ | ✅ | ✅ |
| 44 | [Encoder telemetry / diagnostics](https://github.com/Lu-Fi/openimp/blob/next/docs/FEATURE_MATRIX.md#44-encoder-telemetry--diagnostics) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅+ | 📋 | ✅ | ✅ | ✅ |
|  | **Region of interest** |  |  |  |  |  |  |  |  |  |  |
| 45 | [Encoder ROI (region QP)](https://github.com/Lu-Fi/openimp/blob/next/docs/FEATURE_MATRIX.md#45-encoder-roi-region-qp) | ✅ | ✅ | ✅+ | ✅ | ✅ | ✅+ | 📋 | ✅ | ✅ | ✅+ |
|  | **Stability, helper libraries, telemetry** |  |  |  |  |  |  |  |  |  |  |
| 46 | [Vendor PC ISP tuning tool support](https://github.com/Lu-Fi/openimp/blob/next/docs/FEATURE_MATRIX.md#46-vendor-pc-isp-tuning-tool-support) | — | — | — | — | — | — | — | — | — | — |

## How to read it

RC3 gate SoCs (`v2026.11.07-rc3`): **T10, T20, T21, T23, T30, T31, T40, T41**; T32 (PRJ007 module since 2026-11-24, QEMU for the rest) and T33 (T33L module on the bench, no light box; device API tests up to 2026-11-22: 255 of 258 streamer functions work, mirror / flip and day / night ✅) are Release 1 gate SoCs since 2026-11-25 (no OpenIMP release yet; counts of 2026-11-27 over all 10 SoCs: ✅ 283, ✅+ 81, 🔧 39, 📋 13, ? 1, — 43). T30 has a lab camera (T30X) since 2026-11-03; its column follows the device runs of that camera. Totals of the 46 x 8 gate cells on 2026-11-22: ✅ 256, ✅+ 73, 🔧 2, 📋 3 (all T30), ? 1, — 33 (including the 8 cells of row 46, vendor PC tuning tool, not provided).

| Symbol | Meaning |
|---|---|
| ✅ | supported: works, matches vendor behaviour, tested or backed by the changelog |
| ✅+ | improved beyond vendor: more robust, leaner or more functional than the vendor stack |
| ⚠️ | known defect or deviation: runs, but with a known defect or a deviation from the vendor |
| 🔧 | in progress: code present or a test pending |
| 📋 | planned, not started |
| ❌ | missing: not implemented |
| — | the hardware does not have it |
| ? | unknown: not documented, deliberately not guessed |
Where a cell and the changelog disagree, the changelog and the detail section win; the matrix is a chronological test log and newest results win. Vendor API functions that work / that exist in the SoC's vendor API ("All areas" coverage summary of `docs/FEATURE_MATRIX.md`, 2026-11-16; in brackets the functions that are implemented but not device-tested, `?` = unknown state): T10 328/331 (3), T20 328/331 (3), T21 332/335 (3), T23 456/459 (3), T30 350/352 (2), T31 399/401 (2), T40 387/389 (2), T41 417/427 (10); planned: T32 4/610, T33 32/571 (QEMU only). Streamer-used gaps: none on the eight gate SoCs. Earlier counts (2026-11-07, for the history below): works / vendor functions T10 304/329, T20 304/329, T21 308/333, T23 419/457, T30 286/350, T31 365/406, T40 349/389, T41 392/427.

---

## History

Everything below is historic and kept for reference; it describes `next` or the tags at the dates given and is superseded by the current matrix above.

### RC1 overview (v2026.10.11-rc1, 2026-10-11)

State: **RC1 v2026.10.11-rc1** (OpenIMP agg-35 687a68e4, open-tx-isp 6e464ac7). Full matrix pinned to the RC1 tag: [`docs/FEATURE_MATRIX.md`](https://github.com/Lu-Fi/openimp/blob/v2026.10.11-rc1/docs/FEATURE_MATRIX.md); release: [v2026.10.11-rc1](https://github.com/Lu-Fi/openimp/releases/tag/v2026.10.11-rc1). At RC1 the T30 and T40 columns rested on host and build evidence only (no T30 camera in the lab then; T40 had one first device run), and the vendor-API gap counts were T10 41, T20 39, T21 18, T23 15, T31 8, T30 54 of 347, T40 120 of 398, T41 179. Known issues of RC1: see the [Changelog](Changelog#rc1-v20261011-rc1).

RC1 table:

| # | Feature | T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|--:|---|---|---|---|---|---|---|---|---|
| | **ISP core and image pipeline** | | | | | | | | |
| 1 | [ISP core / sensor bring-up](https://github.com/Lu-Fi/openimp/blob/v2026.10.11-rc1/docs/FEATURE_MATRIX.md#1-isp-core--sensor-bring-up) | ✅ | ✅ | ✅ | ✅ | 🔧 | ✅ | ✅ | ✅ |
| 2 | [Reload / error handling (rmmod, stop/start)](https://github.com/Lu-Fi/openimp/blob/v2026.10.11-rc1/docs/FEATURE_MATRIX.md#2-reload--error-handling-rmmod-stopstart) | ✅+ | ✅+ | ✅+ | ✅+ | ? | ✅+ | ? | ✅ |
| 3 | [Boot guard (protection against boot loops)](https://github.com/Lu-Fi/openimp/blob/v2026.10.11-rc1/docs/FEATURE_MATRIX.md#3-boot-guard-protection-against-boot-loops) | ✅+ | ✅ | ✅+ | ✅ | ? | ✅ | ? | — |
| | **Exposure (AE)** | | | | | | | | |
| 4 | [AE control](https://github.com/Lu-Fi/openimp/blob/v2026.10.11-rc1/docs/FEATURE_MATRIX.md#4-ae-control) | ✅ | ✅ | ✅+ | ✅ | ? | ✅ | 🔧 | ✅ |
| 5 | [AE compensation, backlight, highlight](https://github.com/Lu-Fi/openimp/blob/v2026.10.11-rc1/docs/FEATURE_MATRIX.md#5-ae-compensation-backlight-highlight) | ✅ | ✅ | ✅+ | ✅ | ? | ✅ | — | ✅ |
| 6 | [Max gain, IT max, sensor FPS](https://github.com/Lu-Fi/openimp/blob/v2026.10.11-rc1/docs/FEATURE_MATRIX.md#6-max-gain-it-max-sensor-fps) | ✅ | ✅ | ✅+ | ✅ | ? | ✅ | 🔧 | ✅ |
| 7 | [Anti-flicker (50/60 Hz)](https://github.com/Lu-Fi/openimp/blob/v2026.10.11-rc1/docs/FEATURE_MATRIX.md#7-anti-flicker-5060-hz) | ✅ | ✅ | ✅ | ✅ | ? | ✅ | ? | ✅ |
| | **Colour and image quality** | | | | | | | | |
| 8 | [White balance (AWB, presets, manual)](https://github.com/Lu-Fi/openimp/blob/v2026.10.11-rc1/docs/FEATURE_MATRIX.md#8-white-balance-awb-presets-manual) | ✅ | ✅ | ✅+ | ✅ | ? | ✅ | ? | ✅ |
| 9 | [CCM / LSC (lens shading)](https://github.com/Lu-Fi/openimp/blob/v2026.10.11-rc1/docs/FEATURE_MATRIX.md#9-ccm--lsc-lens-shading) | ✅ | ✅ | ✅+ | ✅ | ? | ✅ | 🔧 | ❌ |
| 10 | [Day/night switching (ISP side)](https://github.com/Lu-Fi/openimp/blob/v2026.10.11-rc1/docs/FEATURE_MATRIX.md#10-daynight-switching-isp-side) | ✅ | ✅ | ✅ | ✅+ | ? | ✅ | ? | ✅ |
| 11 | [IR cut / IR LED](https://github.com/Lu-Fi/openimp/blob/v2026.10.11-rc1/docs/FEATURE_MATRIX.md#11-ir-cut--ir-led) | ✅ | ✅ | ✅ | ✅ | ? | ✅ | ? | ✅ |
| 12 | [Brightness / contrast / saturation / sharpness / hue](https://github.com/Lu-Fi/openimp/blob/v2026.10.11-rc1/docs/FEATURE_MATRIX.md#12-brightness--contrast--saturation--sharpness--hue) | ✅ | ✅ | ✅+ | ✅ | ? | ✅ | ⚠️ | ✅ |
| 13 | [Mirror / flip](https://github.com/Lu-Fi/openimp/blob/v2026.10.11-rc1/docs/FEATURE_MATRIX.md#13-mirror--flip) | ✅ | ✅ | ✅ | ✅ | ? | ✅ | ? | ✅ |
| 14 | [WDR / ADR / DRC](https://github.com/Lu-Fi/openimp/blob/v2026.10.11-rc1/docs/FEATURE_MATRIX.md#14-wdr--adr--drc) | ✅ | ✅+ | ✅+ | ✅+ | ? | ✅ | 🔧 | ❌ |
| 15 | [Defog](https://github.com/Lu-Fi/openimp/blob/v2026.10.11-rc1/docs/FEATURE_MATRIX.md#15-defog) | ✅ | ✅+ | ✅+ | ✅+ | ? | ✅ | — | ❌ |
| 16 | [Noise reduction (2DNR/3DNR, Sinter, Temper)](https://github.com/Lu-Fi/openimp/blob/v2026.10.11-rc1/docs/FEATURE_MATRIX.md#16-noise-reduction-2dnr3dnr-sinter-temper) | ✅+ | ✅+ | ✅+ | ✅ | ? | ✅ | — | ⚠️ |
| 17 | [DPC (defect pixels)](https://github.com/Lu-Fi/openimp/blob/v2026.10.11-rc1/docs/FEATURE_MATRIX.md#17-dpc-defect-pixels) | ✅+ | ✅+ | ✅+ | ✅ | ? | ✅ | — | ❌ |
| 18 | [Scene mode / colour effects (B/W, negative, sepia, vivid)](https://github.com/Lu-Fi/openimp/blob/v2026.10.11-rc1/docs/FEATURE_MATRIX.md#18-scene-mode--colour-effects-bw-negative-sepia-vivid) | ✅+ | ✅ | ✅+ | ✅ | ? | ✅ | — | ❌ |
| 19 | [Privacy mask (ISP hardware block)](https://github.com/Lu-Fi/openimp/blob/v2026.10.11-rc1/docs/FEATURE_MATRIX.md#19-privacy-mask-isp-hardware-block) | ✅ | ✅ | ✅ | ✅ | ? | ✅ | ❌ | ✅ |
| 20 | [Front crop / scaler level / CSC presets](https://github.com/Lu-Fi/openimp/blob/v2026.10.11-rc1/docs/FEATURE_MATRIX.md#20-front-crop--scaler-level--csc-presets) | ✅ | ✅ | ✅ | ✅ | ? | ⚠️ | ❌ | ❌ |
| 21 | [Rotation 90°/270°](https://github.com/Lu-Fi/openimp/blob/v2026.10.11-rc1/docs/FEATURE_MATRIX.md#21-rotation-90270) | — | — | — | ✅ | ? | ✅ | ? | ❌ |
| | **Video encoder and streams** | | | | | | | | |
| 22 | [H.264](https://github.com/Lu-Fi/openimp/blob/v2026.10.11-rc1/docs/FEATURE_MATRIX.md#22-h264) | ✅ | ✅ | ✅ | ✅+ | 🔧 | ✅ | ✅ | ✅ |
| 23 | [H.265 / HEVC](https://github.com/Lu-Fi/openimp/blob/v2026.10.11-rc1/docs/FEATURE_MATRIX.md#23-h265--hevc) | — | — | — | — | ❌ | ✅ | ❌ | ✅ |
| 24 | [JPEG / MJPEG / snapshot](https://github.com/Lu-Fi/openimp/blob/v2026.10.11-rc1/docs/FEATURE_MATRIX.md#24-jpeg--mjpeg--snapshot) | ✅ | ✅ | ✅+ | ✅ | 🔧 | ✅ | 🔧 | ✅ |
| 25 | [Sub-stream / scaler (ch1 640×360)](https://github.com/Lu-Fi/openimp/blob/v2026.10.11-rc1/docs/FEATURE_MATRIX.md#25-sub-stream--scaler-ch1-640360) | ✅ | ✅ | ✅ | ✅ | 🔧 | ✅ | ✅ | ✅ |
| 26 | [Rate-control mode (CBR/VBR/FixQP/Capped*/SMART)](https://github.com/Lu-Fi/openimp/blob/v2026.10.11-rc1/docs/FEATURE_MATRIX.md#26-rate-control-mode-cbrvbrfixqpcappedsmart) | ✅+ | ✅ | ✅ | ✅ | 🔧 | ✅ | ⚠️ | ✅ |
| 27 | [RC parameters (QP steps, staticTime, changePos, qualityLvl, I bias)](https://github.com/Lu-Fi/openimp/blob/v2026.10.11-rc1/docs/FEATURE_MATRIX.md#27-rc-parameters-qp-steps-statictime-changepos-qualitylvl-i-bias) | ✅ | ✅ | ✅ | ✅ | ? | ✅ | ? | ⚠️ |
| 28 | [OSD: text, bitmap, rectangle, line, cover](https://github.com/Lu-Fi/openimp/blob/v2026.10.11-rc1/docs/FEATURE_MATRIX.md#28-osd-text-bitmap-rectangle-line-cover) | ✅ | ✅ | ✅ | ✅ | ? | ✅ | ✅+ | ✅ |
| 29 | [IVS / motion detection](https://github.com/Lu-Fi/openimp/blob/v2026.10.11-rc1/docs/FEATURE_MATRIX.md#29-ivs--motion-detection) | ✅ | ✅+ | ✅ | ✅ | ? | ✅+ | ✅ | ✅ |
| 30 | [Frame source / VBM pool](https://github.com/Lu-Fi/openimp/blob/v2026.10.11-rc1/docs/FEATURE_MATRIX.md#30-frame-source--vbm-pool) | ✅ | ✅ | ✅+ | ✅ | 🔧 | ✅ | ✅ | ✅ |
| | **Audio (documentation only, no tests)** | | | | | | | | |
| 31 | [Audio input (AI)](https://github.com/Lu-Fi/openimp/blob/v2026.10.11-rc1/docs/FEATURE_MATRIX.md#31-audio-input-ai) | ✅ | ✅ | ✅ | ✅ | ? | ✅ | ? | — |
| 32 | [Audio output (AO, speaker)](https://github.com/Lu-Fi/openimp/blob/v2026.10.11-rc1/docs/FEATURE_MATRIX.md#32-audio-output-ao-speaker) | ✅ | ✅ | ✅ | ✅ | ? | ✅ | ? | — |
| 33 | [Echo cancellation (AEC)](https://github.com/Lu-Fi/openimp/blob/v2026.10.11-rc1/docs/FEATURE_MATRIX.md#33-echo-cancellation-aec) | ✅ | ✅ | ✅ | ✅ | ? | ✅+ | ? | — |
| | **Memory, size, load** | | | | | | | | |
| 34 | [libimp size (code + data)](https://github.com/Lu-Fi/openimp/blob/v2026.10.11-rc1/docs/FEATURE_MATRIX.md#34-libimp-size-code--data) | ✅+ | ✅+ | ✅+ | ✅+ | ? | ✅+ | ? | ✅+ |
| 35 | [Kernel module size](https://github.com/Lu-Fi/openimp/blob/v2026.10.11-rc1/docs/FEATURE_MATRIX.md#35-kernel-module-size) | ✅ | ✅ | ✅+ | ✅+ | ? | ✅+ | ? | ✅ |
| 36 | [Video memory (rmem) / MemFree](https://github.com/Lu-Fi/openimp/blob/v2026.10.11-rc1/docs/FEATURE_MATRIX.md#36-video-memory-rmem--memfree) | ✅ | ✅ | ✅+ | ✅+ | ? | ✅ | ? | ✅ |
| 37 | [Reference-frame sharing (BUF_SHARE_CFG)](https://github.com/Lu-Fi/openimp/blob/v2026.10.11-rc1/docs/FEATURE_MATRIX.md#37-reference-frame-sharing-buf_share_cfg) | — | — | ✅+ | ✅+ | ? | — | ? | ? |
| 38 | [CPU load (documented figures)](https://github.com/Lu-Fi/openimp/blob/v2026.10.11-rc1/docs/FEATURE_MATRIX.md#38-cpu-load-documented-figures) | ✅ | ✅ | ✅+ | ✅ | ? | ✅ | ? | ✅+ |
| | **Stability, helper libraries, telemetry** | | | | | | | | |
| 39 | [Kernel soc_vpu / Helix hardening](https://github.com/Lu-Fi/openimp/blob/v2026.10.11-rc1/docs/FEATURE_MATRIX.md#39-kernel-soc_vpu--helix-hardening) | ✅+ | ✅+ | ✅+ | ✅+ | ? | — | — | ✅ |
| 40 | [AVPU kernel driver (T31/T40/T41) review](https://github.com/Lu-Fi/openimp/blob/v2026.10.11-rc1/docs/FEATURE_MATRIX.md#40-avpu-kernel-driver-t31t40t41-review) | — | — | — | — | — | ✅+ | 🔧 | ✅ |
| 41 | [Long-term stability / hangs](https://github.com/Lu-Fi/openimp/blob/v2026.10.11-rc1/docs/FEATURE_MATRIX.md#41-long-term-stability--hangs) | ✅ | ✅ | ✅ | ⚠️ | ? | ⚠️ | ? | ⚠️ |
| 42 | [Helper libraries libalog / libsysutils](https://github.com/Lu-Fi/openimp/blob/v2026.10.11-rc1/docs/FEATURE_MATRIX.md#42-helper-libraries-libalog--libsysutils) | ✅+ | ✅+ | ✅+ | ✅+ | ? | ✅+ | ? | ✅+ |
| 43 | [Tuning getters / readback](https://github.com/Lu-Fi/openimp/blob/v2026.10.11-rc1/docs/FEATURE_MATRIX.md#43-tuning-getters--readback) | ✅ | ✅ | ✅+ | ✅ | ? | ✅ | 🔧 | ✅ |
| 44 | [Encoder telemetry / diagnostics](https://github.com/Lu-Fi/openimp/blob/v2026.10.11-rc1/docs/FEATURE_MATRIX.md#44-encoder-telemetry--diagnostics) | ✅+ | ✅+ | ✅+ | ✅+ | ? | ✅+ | ? | ⚠️ |
| | **Region of interest** | | | | | | | | |
| 45 | [Encoder ROI (region QP)](https://github.com/Lu-Fi/openimp/blob/v2026.10.11-rc1/docs/FEATURE_MATRIX.md#45-encoder-roi-region-qp) | ✅ | ✅ | ✅+ | ✅ | ? | ✅+ | ❌ | 🔧 |


### Update 2026-10-24, evening (`next`: OpenIMP f55f620f, open-tx-isp e5030fd4; not released, fleet soak running until 2026-10-25 10:00)

The repository's `docs/FEATURE_MATRIX.md` on `next` is current. Evening pass, 45 rows: **T40** 2 -> 3 ✅+, 16 -> 29 ✅, 7 -> 4 ⚠️, 9 -> 0 🔧, 6 -> 4 unknown (before -> after): #2 reload ✅+ (30/30 cycles; the vendor module oopses on rmmod), #5 AE compensation, #6 limits/FPS, #10 day/night (DMSC follows the night bank), #13 mirror/flip (like vendor: the vendor ignores the sensor flip on this sensor too), #14 WDR/ADR/DRC, #16 noise reduction (Temper ratio), #19 privacy mask, #20 crop/scaler/CSC (like vendor, identical registers), #27 RC parameters (default parameters equal the vendor), #31 microphone, #35 module size (1445 KB, xz 404 against 230 KB, accepted), #43 getters, #44 telemetry all ✅; #9 CCM/LSC ⚠️ (CCM effect small), #12 picture sharpness ⚠️, #29 motion ⚠️, #41 stability ⚠️. **T41:** #27 RC parameters ⚠️ -> ✅ (vendor-equal API, defaults and QP behaviour; faster scene-change recovery than the vendor accepted); colour/CCM/AWB measured at vendor parity with a chart. **T31:** #20 front crop ⚠️ -> ✅ (enlarging up to 2.0x by default). #41 long-term stability stays ⚠️ on T31, T40 and T41 until the soak is evaluated. Counts T41 now 4 ✅+ / 34 ✅ / 1 ⚠️ / 6 -; T31 now 9 ✅+ / 33 ✅ / 1 ⚠️ / 2 -.

### Update 2026-10-24, third pass (`next`: OpenIMP 518df91, open-tx-isp 091e1fa2; not released)

The repository's `docs/FEATURE_MATRIX.md` on `next` is current; this page keeps the RC1 table. Changes since the second pass: **T41** defog 🔧 -> ✅ (diamond lattice fixed: the translated chain read its tables from the wrong rodata image; registers equal the vendor dump; defog is now on by default; strength sweep not tested), noise reduction ⚠️ -> ✅ (the night softness was the missing defog, not NR), DPC ⚠️ -> ✅ (true-dark test: DPC on removes all hot pixels, about 330 peaks per frame remain when bypassed; default = vendor ratio 128), kernel module size ⚠️ -> ✅ (836 KB against the vendor 778 KB, accepted for RC2), CPU load ⚠️ -> ✅ (free-CPU method: the open stack leaves about 4 % more CPU free; the `/proc/stat` system column does not show the vendor kernel-thread time), buffer sharing ? -> — (the vendor has no reference-frame sharing on T40/T41; the vendor stream-slot default and `SetAvpuBsShare` are in an unmerged branch), RC parameters stay ⚠️ (APIs vendor-equal now, IP/PB delta under RE), long-term stability stays ⚠️ (a T41 camera rebooted twice and a second one once under 1080p + 360p at 25 fps 8000 kbit/s, cause open). T40 buffer sharing ? -> —. Counts T41 now 4 ✅+ / 33 ✅ / 2 ⚠️ / 6 — / 0 🔧 / 0 ?; T40 2 ✅+ / 16 ✅ / 7 ⚠️ / 9 🔧 / 5 — / 6 ?; T31 9 ✅+ / 32 ✅ / 2 ⚠️ / 2 —.

### RC2 work in progress (2026-10-17, branches, not in `next`)

Device-tested on branches (details: [Changelog](Changelog)): T41 apitest 217 PASS / 0 FAIL (`GetWdrOutputMode` accepted and read back like the vendor no-op, `GetDefaultBinPath` reports the loaded bin; encoder ROI stays opt-in); T41 AE regulates (dark room IT 2152 / 32x within 4 s, light on back in about 4 s, two sensors; sc5336 target-table knot, gc5603 gain LUT, frame-rate re-apply fixed); T41 boot oops fixed; T40 vendor AE converges per frame in the open driver (devtest, gain still 4-5x above the vendor), T40 anti-flicker Set/Get fixed and on by default; Cinnado D1 T41 profile with IR cut, PTZ and LEDs. Open: T40 module-context inits (BCSH/CCM refresh hang), T41 gc5603 colour cast, streamer day/night detector, PTZ homing.

### Since RC1 (`next`, agg-36 to agg-38, at that time not released; all of it is in RC2/RC3)

The RC1 table above is the RC1 state. `next` had moved on (build and host tests only, no soak yet); changes that touch matrix cells, device-tested where stated (details: [Changelog](Changelog)):

- **T40:** frame-level rate control, AVPU command lists and H.265 (device-tested on its branch), ISP-drawn OSD, `Get/SetMask`, `SwitchBin` (device-tested), `StartNightMode` and `Bypass_Bind` (device-tested), `GetAwbStatistics` (device-tested); SEI, draw attributes, ROI map and about 22 ISP controls host-tested. Gap count 120 to 109 after agg-36.
- **T41:** seven ISP tuning calls of libimp 1.2.6 device-tested (AE/AWB converge step, CT trend offset, EV/AT list, statistics configuration, `GetHVFlip`), `GetAwbStatistics` device-tested; `WaitFrameDone` returns a constant counter; `SwitchBin`, `AutoZoom`, mask block and scaler level host-tested only. Gap count 179 to 177.
- **T23/T31:** `GetAwbZone` device-tested with the vendor block and a freshness check; T23 gaps 15 to 14.
- **T30:** 317 of 334 vendor exports (host tests only, no camera); gaps 54 to 19.
- **At that time in progress, not in `next`:** the open T40 kernel driver on the T40XP/sc830ai board (released since RC2). State 2026-10-15 (driver branch `claude/t40-integration-1015`): test application 24/0, 10 minutes of streaming without an oops, colour cast solved with an opt-in (colour-saturation index about 8), CDNS/YSP/ADR as opt-in vendor-equivalent blocks.
