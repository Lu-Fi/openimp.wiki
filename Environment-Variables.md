# Environment variables of OpenIMP

OpenIMP reads many `OPENIMP_*` variables; this page lists the documented ones up to **RC3 (v2026.11.07-rc3)**: the first table was checked against `src/` and `docs/OPENIMP_BEYOND_VENDOR.md` at RC1, the section "Added after RC1" against `getenv` in `src/` of `next` (RC2/RC3 switches, including the T30 variables). Capability symbols that an application can probe are listed at the end. They are read by `libimp.so` inside the application process, so set them in the application's init script or environment, not in your login shell.

Class: **user-facing** means safe to set in production. **debug-only** means diagnostics or A/B rollback; do not set in production.

## Behaviour switches

| Variable | Purpose | Default | Class |
|---|---|---|---|
| `OPENIMP_REF_SHARE` | `0` disables the T21/T23 reference ring | on | user-facing |
| `OPENIMP_T31_HW_JPEG` | `0` selects the software JPEG encoder on T31 | on | user-facing |
| `OPENIMP_T31_OSD` | `0` disables the IPU OSD backend on T31 | on | user-facing |
| `OPENIMP_ALSA_CAPTURE_CHANNEL` | `0` or `1` picks one channel of the stereo-only I2S capture for the T31 ALSA backend (kernel 7, no `/dev/dsp`) | average of both | user-facing |
| `OPENIMP_T20_RC` | `0` disables the T20 OEM rate controller (CBR/VBR; needs the kernel patch for the NVPU statistics registers) and falls back to the GOP controller | on | user-facing |
| `OPENIMP_T10_RC` | `0` disables the T10 OEM-style rate controller (CBR/VBR) | on | user-facing |
| `OPENIMP_T10_RC_SUPERFRM` | `0` restores vendor-exact T10 VBR (only inside the OEM controller) | on | user-facing |
| `OPENIMP_T20_RC_IAWARE` | `0` vendor P budget, `1` also for VBR/SMART (inside the OEM controller) | on for CBR | user-facing |
| `OPENIMP_T31_RC_CORE` | `legacy` restores the pre-Allegro rate-control core | allegro | user-facing |
| `OPENIMP_T21_EPRC` | T21: `0` restores the old GOP controller (vendor-identical eprc is the default) | on | user-facing |
| `OPENIMP_T23_EPRC` | T23: `1` runs eprc for CBR/VBR too, `0` never; unset = eprc for SMART only | SMART only | user-facing |
| `OPENIMP_T20_MBRC` | `1` enables the macroblock-level rate control inside the T20 OEM controller | off | user-facing (opt-in) |
| `OPENIMP_EPRC_MBRC` | `1` enables the macroblock-level RC on T21/T23; on T30 it puts the `H264E_T30_SliceInit` macroblock registers into the command list (host test only, device A/B pending, #217) | off | user-facing (opt-in) |
| `OPENIMP_EPRC_QP_DOWN1` | `1`/`2` limits how fast QP may fall (T21/T23) | off | user-facing (opt-in) |
| `OPENIMP_T31_ROI` | `0` refuses `IMP_Encoder_SetChnRoiAttr` on T31 (encoder ROI, beyond vendor) | on | user-facing |
| `OPENIMP_T21_ROI` | `0` switches the T21 encoder ROI programming off | on | user-facing |
| `OPENIMP_T23_ROI` | `0` switches the T23 encoder ROI (native Helix encoder) off; probe the symbol `OpenIMP_Cap_T23HelixRoi` to detect the feature | on | user-facing |
| `OPENIMP_T41_ROI` | `1` enables the experimental T41 ROI table (not device-tested; the call returns -1 while off) | off | debug-only |
| `OPENIMP_VBM_PARK` | `0` frees the frame-source pool of a disabled channel at once instead of parking it for the next pool (T23 default is parking, as on T21) | on | debug-only |
| `OPENIMP_MOTION_V2` | motion v2 (bounding boxes, strength, false-alarm suppression): unset, `1`/`on`/`all` = all features; `0`/`off`/`vendor` = vendor algorithm; `shadow` = all but override; a number = feature mask. Fine tuning: `OPENIMP_MOTION_V2_BG`/`_SUPPRESS`/`_BLOBS`/`_OVERRIDE` (0/1) and parameters `_LEARN`, `_K`, `_MIN_DELTA`, `_SUPPRESS_MS`, `_JUMP_PCT`, `_MIN_CELLS`, `_MIN_FRAMES`, `_MIN_MOVE`. See [Beyond the Vendor](Beyond-the-Vendor) | on (since 2026-10-04) | user-facing |
| `OPENIMP_LOG_SYSLOG` | `1` also logs to syslog | off | user-facing |

Note on `OPENIMP_T10_RC` / `OPENIMP_T20_RC`: the OEM-style controller is the default on T10/T20 in RC1 (device-tested on cam-C and cam-E); it only runs for CBR and VBR, other modes use the GOP controller. Older notes that call it opt-in are outdated. Read the "effective rate control" log line at channel creation to see what actually runs.

## Memory

| Variable | Purpose | Class |
|---|---|---|
| `OPENIMP_RMEM_BASE`, `OPENIMP_RMEM_SIZE` | Override the rmem window (both required, page aligned); rejected with a log line if invalid | debug-only |
| `OPENIMP_DISABLE_RMEM` | `1` skips `/dev/rmem` (T31 workaround) | debug-only |
| `OPENIMP_RMEM_NO_REUSE` | `1` restores the old behaviour without reuse | debug-only |
| `OPENIMP_RMEM_MAP` | also logs every live allocation | debug-only |
| `OPENIMP_RMEM_TRACE` | rmem allocation tracing | debug-only |
| `OPENIMP_REF_SHARE_GAP`, `OPENIMP_REF_SHARE_DEBUG` | reference sharing tuning/debug | debug-only |

## Diagnostics and A/B rollbacks

| Variable | Purpose | Class |
|---|---|---|
| `OPENIMP_PROFILE`, `OPENIMP_PROFILE_INTERVAL` | periodic profile report; interval in completed frames | debug-only |
| `OPENIMP_DEBUG_TRACE`, `OPENIMP_STARTUP_TRACE` | very verbose tracing | debug-only |
| `OPENIMP_MOTION_V2_LOG` | `1` = one stderr line per change of the vendor or v2 motion decision | debug-only |
| `OPENIMP_T23_HELIX_BSF` | `1` hard bitstream limit on T23; needs a patched kernel, device test open | debug-only (opt-in) |
| `OPENIMP_T31_DUMP_SOURCE_DIR` | dump source frames to a directory | debug-only |
| `OPENIMP_T31_VBR_LOOP` | `0` forces open-loop VBR on T31 | debug-only |
| `OPENIMP_T31_AVC_LEGACY` | `1` restores the pre-fix T31 H.264 recovery path | debug-only |
| `OPENIMP_T31_COMPANION_STAGE` | `0` skips the AVPU JPEG companion core per H.264 frame | debug-only |
| `OPENIMP_T31_HW_JPEG_SRC_COHERENT` | `1` puts the JPEG source in coherent memory | debug-only |
| `OPENIMP_T41_STREAM_COPY_MODE`, `OPENIMP_T41_RATE_CONTROL_COUPLING`, `OPENIMP_T41_UNCACHED_COMMAND_RING`, `OPENIMP_T41_UNCACHED_EP3_RING` | `=0` rolls back T41 behaviour | debug-only |
| `OPENIMP_T31_IVS_STATS`, `OPENIMP_AEC_STATS`, `OPENIMP_SOURCE_STATS`, `OPENIMP_T31_FULL_FRAME_STATS`, `OPENIMP_T23_RC_STATS`, `OPENIMP_T20_RC_STATS` | periodic statistics output | debug-only |
| `OPENIMP_HELIX_SOC` | `t10`/`t20` overrides the SoC probe of the combined T10/T20 build | debug-only |
| `OPENIMP_T30_HELIX_TIMEOUT_MS`, `OPENIMP_T23_HELIX_TIMEOUT_MS` | shorter Helix wait than the OEM 20 s (100..20000), for testing the failure limit | debug-only |
| `OPENIMP_T23_*`, `OPENIMP_HELIX_*`, `OPENIMP_P1_*`, `OPENIMP_P2_*` | internal bring-up/trace switches, not documented | internal |

Further variables exist in the source; treat everything not listed here as internal. Variables are read once, usually at channel or interface creation, so a restart of the application is needed.

## Added after RC1 (checked against `getenv` in `src/` of `next`)

Behaviour switches (RC2/RC3 work, `next`):

| Variable | Purpose | Default | Class |
|---|---|---|---|
| `OPENIMP_FALLBACK_FRAME` | `0` switches the fallback frame ("NO SENSOR SIGNAL" test picture when the sensor stops, T40/T41) off for all channels; the API call `OpenIMP_FrameSource_SetFallback` works at any time | on | user-facing |
| `OPENIMP_FALLBACK_TIMEOUT_MS` | dwell time without a real frame before the fallback starts, 200..60000 ms | 2000 | user-facing |
| `OPENIMP_3A_FEED` | T40: feed the idle 3A channel so AE/AWB/day-night run with no stream client. `0` off, `hi` feeds the highest enabled channel, anything else the lowest | on (lowest) | user-facing |
| `OPENIMP_3A_FEED_DIV` | T40: feed every n-th frame interval, 1..30 | 1 | user-facing |
| `OPENIMP_MXU` | `0` or `off` keeps every MXU2 kernel (today: channel rotation on T10/T20/T31) on its C reference; otherwise each kernel runs a bit-exact selftest once and uses MXU2 when it passes | on | user-facing |
| `OPENIMP_LOG_LEVEL` | log level `0`..`7` (syslog priorities, one digit); `OPENIMP_DEBUG_TRACE` forces debug. Debug-level code is compiled in only with `OPENIMP_DEBUG=1` at build time | 5 | user-facing |
| `OPENIMP_FS_ROTATE_MAX_PIXELS` | largest picture (pixels) the T21 frame-source rotation handles; larger channels are not rotated | 704x576 | user-facing |
| `OPENIMP_FS_ROTATE_STATS` | non-zero prints frame-source rotation statistics | off | debug-only |
| `OPENIMP_OSD_RETRY`, `OPENIMP_OSD_RETRY_IDLE_MS`, `OPENIMP_OSD_RETRY_WINDOW_MS` | T31/T21 OSD retry after a failed update (on by default on T21, off elsewhere) | per SoC | debug-only |
| `OPENIMP_IVS_MOVE_INTERVAL` | analyse every n-th frame for motion (T31 path) (2..1000), saves CPU | 1 | user-facing |
| `OPENIMP_JPEG_MIN_WAIT_MS` | minimum wait of the JPEG fan-out of the p2 encoder, 0..5000 ms | built-in | debug-only |
| `OPENIMP_SU_SHUTDOWN` | `SU_Base_Shutdown` mode: unset = SIGTERM to init (reboot on busybox), `vendor` = SIGCHLD, `poweroff` = SIGUSR2 | reboot | user-facing |
| `OPENIMP_T41_HEVC_FIXQP_CUQPD` | `0` restores the old H.265 FixQP PPS (`cu_qp_delta_enabled_flag 0`; such streams do not decode) | on | debug-only |
| `OPENIMP_T41_FIXQP_LDA` | `0` uses the integer lambda table instead of the vendor dynamic lambda under FixQP | on | debug-only |
| `OPENIMP_T41_FIXQP_HWRC` | `1` keeps the hardware rate control under FixQP | off | debug-only |
| `OPENIMP_HELIX_JPEG_BUSY_WAIT_MS` | Helix JPEG (T20/T21/T30): how long a JPEG that may be replaced by the last picture waits for the VPU before it is skipped (0 = never wait); used to force the path of `OpenIMP_Encoder_StreamIsReused` | 200 | debug-only |
| `OPENIMP_T30_START_QP` | T30 H.264 first-IDR QP: unset/`auto` = from bits per pixel (map fitted on the SC4236), `10`..`51` fixed, `vendor` = 26 (#216) | auto | user-facing |
| `OPENIMP_T30_BLACK_START` | T30 H.264: black pictures until the open AE settled (at most 8 pictures / 0.5 s), then a live IDR with a fresh controller; `0` = live from picture 0 | on | user-facing |
| `OPENIMP_T30_START_FLOOR` | T30 H.264: the controller's min QP is the start QP for the first GOP after a controller start; `0` off | on | user-facing |
| `OPENIMP_T30_H265` | T30: `0` disables the Radix H.265 path (`PT_H265` refused, `OpenIMP_Cap_H265` = 0) | on | user-facing |
| `OPENIMP_T32_HERA_SECTION_KB` | T32 (planned, QEMU only): size of one HERA bitstream section in KiB; test hook for the BSFULL path (#293) | engine default | debug-only |
| `OPENIMP_T32_VPU_TEST` | T32 (planned, QEMU only): `1` runs the JPEG channel through START + WAIT_COMPLETE and WOR_VPU_REG instead of RUN (#292) | off | debug-only |
| `OPENIMP_AO_CACHE` | T32 (planned, QEMU only): unset = AO cache on like vendor libimp 2.x, `0` = off; on the other SoCs unset = off, `1` = on (#329) | cache on (T32) | debug-only |
| `OPENIMP_T30_EPRC` | T30: `0` = the old GOP controller instead of the OEM picture rate controller (CBR/VBR) | on | debug-only |
| `OPENIMP_T30_EPRC_STATS` | T30: seconds between OEM rate-controller statistics lines (0 = none) | 0 | debug-only |
| `OPENIMP_T30_BYPASS_GRAPH`, `OPENIMP_T23_BYPASS_GRAPH`, `OPENIMP_T41_BYPASS_GRAPH` | `SetISPBypass(DISABLE)` runs the vendor link rebuild with a RAW channel (T23/T41 with the driver parameter `isp_bypass_graph=1`); without it `DISABLE` is refused | off | user-facing |
| `OPENIMP_FS_ROTATE_SPARES` | `1`/`2`: rotate into a spare buffer instead of copying back (one consumer per channel; `VBMLockFrame` does not see spare-backed records) | off | user-facing (opt-in) |
| `OPENIMP_T31_BYPASS_GRAPH` | T31: `IMP_ISP_Tuning_SetISPBypass(DISABLE)` runs the vendor link rebuild (needs the driver parameter `isp_bypass_graph=1`; raw frames, RG12) | off | optional |

Test pattern (see [Test Pattern](Test-Pattern)): `OPENIMP_TEST_PATTERN` (start mode 1..3), `OPENIMP_TEST_PATTERN_CTL` (control socket for `tpctl`), `OPENIMP_TEST_PATTERN_STEP` (grid step), `OPENIMP_TEST_PATTERN_NOISE`, `OPENIMP_TEST_PATTERN_EVENTS` (event script of mode 3), `OPENIMP_TP_LOGO` (`0`/`1`). Mode 5 is entered through `OpenIMP_TestPattern_Set(OPENIMP_TP_ISP_MID, ...)` or `tpctl set 5`; it has no environment variable.

Many further `OPENIMP_T23_*` (Helix bring-up), `OPENIMP_T40_*`, `OPENIMP_T41_DUMP_*`, `OPENIMP_QBUF_*`, `OPENIMP_REF_SHARE_*`, `OPENIMP_PERSIST_TRACE_FILE`, `OPENIMP_DEBUG_ROI`, `OPENIMP_DEBUG_CHROMA_QP` variables exist in `src/` as bring-up or trace switches; treat them as internal.

## Capability symbols (not variables)

An application can probe these exported symbols with a weak `extern` to learn what the loaded libimp does (details: [Beyond the Vendor](Beyond-the-Vendor), `docs/OPENIMP_BEYOND_VENDOR.md`):

| Symbol | Meaning | SoCs |
|---|---|---|
| `OpenIMP_Cap_H265` (int) | 1 = H.265 on the Radix encoder; 0 when `OPENIMP_T30_H265=0` | T30 |
| `OpenIMP_Cap_T23HelixRoi` (const) | the native T23 encoder applies ROI regions | T23 |
| `OpenIMP_Cap_FsRotate` (const int 1) | `SetChnRotate` rotates in software in this build | T10, T20, T21, T23, T30, T31 |
| `int OpenIMP_FS_RotateLimits(int chn, int *max_w, int *max_h, int *max_fps, int *align)` | 0 and the envelope `SetChnRotate` accepts (T10/T20/T21 704x576 pixels, T23/T30 1280x720 pixels, align 16; T31 4096x4096, align 2; `max_fps` 0 = no cap), -1 for a bad channel | same as above |
