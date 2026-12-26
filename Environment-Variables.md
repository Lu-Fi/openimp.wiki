# Environment variables of OpenIMP

OpenIMP reads many `OPENIMP_*` variables; this page lists the documented ones up to **`next` of 2026-12-06** (RC3 `v2026.11.07-rc3` plus the work after it): the first table was checked against `src/` and `docs/OPENIMP_BEYOND_VENDOR.md` at RC1, the section "Added after RC1" against `getenv` in `src/` of `next` (RC2/RC3 switches, including the T30 variables). Capability symbols that an application can probe are listed at the end. They are read by `libimp.so` inside the application process, so set them in the application's init script or environment, not in your login shell.

Class: **user-facing** means safe to set in production. **debug-only** means diagnostics or A/B rollback; do not set in production.

## Behaviour switches

| Variable | Purpose | Default | Class |
|---|---|---|---|
| `OPENIMP_REF_SHARE` | `0` disables the T21/T23 reference ring | on | user-facing |
| `OPENIMP_T31_HW_JPEG` | `0` selects the software JPEG encoder on T31 | on | user-facing |
| `OPENIMP_T31_OSD` | `0` disables the IPU OSD backend on T31 (covers are still drawn, by the CPU, #2452) | on | user-facing |
| `OPENIMP_ALSA_CAPTURE_CHANNEL` | `0` or `1` picks one channel of the stereo-only I2S capture for the T31 ALSA backend (kernel 7, no `/dev/dsp`) | average of both | user-facing |
| `OPENIMP_T20_RC` | `0` disables the T20 OEM rate controller (CBR/VBR; needs the kernel patch for the NVPU statistics registers) and falls back to the GOP controller | on | user-facing |
| `OPENIMP_T10_RC` | `0` disables the T10 OEM-style rate controller (CBR/VBR) | on | user-facing |
| `OPENIMP_T10_RC_SUPERFRM` | `0` restores vendor-exact T10 VBR (only inside the OEM controller) | on | user-facing |
| `OPENIMP_T20_RC_IAWARE` | `0` vendor P budget, `1` also for VBR/SMART (inside the OEM controller) | on for CBR | user-facing |
| `OPENIMP_T31_RC_CORE` | `legacy` restores the pre-Allegro rate-control core | allegro | user-facing |
| `OPENIMP_ENC_FPS_MASK` | `0` uses the wall-clock timer instead of the vendor frame-count keep mask for encoder output rates below the sensor rate | 1 (mask, timer fallback where the vendor fails) | user-facing |
| `OPENIMP_T21_EPRC` | T21: `0` restores the old GOP controller (vendor-identical eprc is the default) | on | user-facing |
| `OPENIMP_T23_EPRC` | T23: `1` runs eprc for CBR/VBR too, `0` never; unset = eprc for SMART only | SMART only | user-facing |
| `OPENIMP_T20_MBRC` | `1` forces the macroblock-level rate control inside the T20 OEM controller on, any other value off; unset = follows `IMP_Encoder_SetMbRC` (default on, as the vendor) | on | user-facing |
| `OPENIMP_EPRC_MBRC` | `1` enables the macroblock-level RC on T21/T23 (default off there). On T30 the `H264E_T30_SliceInit` macroblock registers are in the command list by default like the vendor (#217, host test, device A/B pending); `0` switches them off | T21/T23 off, T30 on | user-facing (opt-in) |
| `OPENIMP_EPRC_QP_DOWN1` | `1`/`2` limits how fast QP may fall (T21/T23) | off | user-facing (opt-in) |
| `OPENIMP_T31_ROI` | `0` refuses `IMP_Encoder_SetChnRoiAttr` on T31 (encoder ROI, beyond vendor) | on | user-facing |
| `OPENIMP_T21_ROI` | `0` switches the T21 encoder ROI programming off | on | user-facing |
| `OPENIMP_T23_ROI` | `0` switches the T23 encoder ROI (native Helix encoder) off; probe the symbol `OpenIMP_Cap_T23HelixRoi` to detect the feature | on | user-facing |
| `OPENIMP_T40_ROI` | `0` refuses `IMP_Encoder_SetChnRoiAttr` on T40 (encoder ROI as the vendor 1.3.1, device-tested on the T40XP) | on | user-facing |
| `OPENIMP_T41_ROI` | `0` refuses the T41 ROI calls (works under CBR, VBR and FixQP, beyond vendor) | on | user-facing |
| `OPENIMP_VBM_PARK` | `0` frees the frame-source pool of a disabled channel at once instead of parking it for the next pool (T23 default is parking, as on T21) | on | debug-only |
| `OPENIMP_MOTION_V2` | motion v2 (bounding boxes, strength, false-alarm suppression): unset, `1`/`on`/`all` = all features; `0`/`off`/`vendor` = vendor algorithm; `shadow` = all but override; a number = feature mask. Fine tuning: `OPENIMP_MOTION_V2_BG`/`_SUPPRESS`/`_BLOBS`/`_OVERRIDE` (0/1) and parameters `_LEARN`, `_K`, `_MIN_DELTA`, `_SUPPRESS_MS`, `_JUMP_PCT`, `_MIN_CELLS`, `_MIN_FRAMES`, `_MIN_MOVE`. See [Beyond the Vendor](Beyond-the-Vendor) | on (since 2026-10-04) | user-facing |
| `OPENIMP_LOG_SYSLOG` | `1` also logs to syslog | off | user-facing |
| `OPENIMP_LOG_FILE`, `OPENIMP_LOGGER_DEV` | file that the `IMP_LOG_OUT_LOCAL_FILE` sink appends to (default `timp.log`), and the log device of the `IMP_LOG_OUT_SERVER` sink (default `/dev/log_main`, then `/dev/log/main`); ignored in set-user-id processes | `timp.log`, `/dev/log_main` | user-facing |
| `OPENIMP_ISP_ALGO_FUNC` | `0` switches the custom AE/AWB algorithm libraries (`IMP_ISP_SetAeAlgoFunc` / `SetAwbAlgoFunc`) off: both return -1 with ENOTSUP and nothing is registered | on | user-facing |
| `OPENIMP_IVS_VENDOR_ORDER` | `1` posts the IVS result before the channel-free semaphore as the vendor does (a frame fed right after the result is dropped as busy) | off | user-facing (opt-in) |
| `OPENIMP_AI_STALE`, `OPENIMP_AI_STALE_LOG` | `OPENIMP_AI_STALE=0` passes the cleared fragments of the OSS2 capture driver on like the vendor library ([Beyond the Vendor](Beyond-the-Vendor)); `_LOG=1` or a file path logs every dropped run | on, log off | debug-only |
| `OPENIMP_ALSA_CARD` | ALSA card number (`/dev/snd/pcmC<n>D0`) used by the T31 ALSA backend (kernel 7, no `/dev/dsp`) | 0 | user-facing |
| `OPENIMP_HELIX_VENDOR_GOP` | `0` applies a GOP or frame-rate change on the T10/T20/T21 Helix encoders at once as before #367 (tests); default: latched and applied with an IDR at the next picture like the vendor glue | on | debug-only |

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
| `OPENIMP_HELIX_LAZY_CREATE` | `1` creates the T21 / T23 Helix encoder at the first picture again; default since #799 (T30 since #1215) is at `IMP_Encoder_CreateChn`, in channel order (a channel that does not fit fails its CreateChn with the rmem numbers) | debug-only (rollback) |
| `OPENIMP_T20_PUSH` | `0` = old pull model (the encode runs inside the application's `PollingStream`); default on: push model like the vendor, an Encoder-N thread per channel encodes and `PollingStream` only waits (T10 / T20 #896, T21 #1147) | debug-only |
| `OPENIMP_T21_EARLY_UNLOCK` | T21: `1` gives the shared core lock back right after the stream is taken, before the frame release that waits for the application's channel lock (#1147); default off because the A/B on a T21 camera did not lower the 3x gaps of channel 0 | debug-only (opt-in) |
| `OPENIMP_P2_LOCKSTAT` | `1` logs per channel every 10 s the frames taken / encoded, core-lock wait, capture-frame hold, IDR vs P encode time, the `lockheld` phases and the Helix `hx` split (#1072, #1147) | debug-only |
| `OPENIMP_T23_EMC` | EMC scratch layout of the T23 Helix encoder: unset = the T21 layout (24/64/16/20 bytes per macroblock and one page, 720p 468 KiB), `t23` = the earlier larger layout, `vendor` = the stock 1.3.0 layout (research only: it broke the bitstream and hung the VPU on a T23N, #774) | debug-only |
| `OPENIMP_T23_EMC_EXTENT` | `1` / `2`: fill the EMC scratch with 0x00 / 0xa5 and log how far the VPU writes into each buffer (device check of #799) | debug-only |
| `OPENIMP_T23_EMC_CANARY` | `1` with `OPENIMP_T23_EMC=vendor`: pattern past the vendor layout tail, reports writes there (research, #774) | debug-only |
| `OPENIMP_T31_DUMP_SOURCE_DIR` | dump source frames to a directory | debug-only |
| `OPENIMP_T31_VBR_LOOP` | `0` forces open-loop VBR on T31 | debug-only |
| `OPENIMP_T31_AVC_LEGACY` | `1` restores the pre-fix T31 H.264 recovery path | debug-only |
| `OPENIMP_T31_COMPANION_STAGE` | `0` skips the AVPU JPEG companion core per H.264 frame | debug-only |
| `OPENIMP_T31_HW_JPEG_SRC_COHERENT` | `1` puts the JPEG source in coherent memory | debug-only |
| `OPENIMP_T40_LDA131`, `OPENIMP_T40_GOP_IDR`, `OPENIMP_T40_HEVC_HWRC_QP`, `OPENIMP_T40_CBR_RCOPT`, `OPENIMP_T40_FIXQP_LDA`, `OPENIMP_T40_FIXQP_NOHWRC`, `OPENIMP_T40_HWRC_TARGET`, `OPENIMP_T40_CMD12`, `OPENIMP_T40_POC` | `=0` rolls the T40 encoder back to the previous OpenIMP value for A/B (the vendor 1.3.1 FixQP lambda table and GOP IDR words since #495; the HWRC window and EP3 targets of H.264 / H.265 since #556 / #604; the CBR `eRcOptions` start-up since #610; the others are older command-list fixes); `OPENIMP_T40_HEVC_TOOLS` 13 = HEVC without the default scaling lists (15 = vendor, #556); an info line names each switch that is off (all on by default) | debug-only |
| `OPENIMP_T41_STREAM_COPY_MODE`, `OPENIMP_T41_RATE_CONTROL_COUPLING`, `OPENIMP_T41_UNCACHED_COMMAND_RING`, `OPENIMP_T41_UNCACHED_EP3_RING` | `=0` rolls back T41 behaviour | debug-only |
| `OPENIMP_T31_IVS_STATS`, `OPENIMP_AEC_STATS`, `OPENIMP_SOURCE_STATS`, `OPENIMP_T31_FULL_FRAME_STATS`, `OPENIMP_T23_RC_STATS`, `OPENIMP_T20_RC_STATS` | periodic statistics output | debug-only |
| `OPENIMP_HELIX_SOC` | `t10`/`t20` overrides the SoC probe of the combined T10/T20 build | debug-only |
| `OPENIMP_AEC` | `aecm` selects the old WebRTC AECM instead of the `libaudioProcess.so` AEC that `IMP_AI_EnableAec` runs by default since 2026-11-17 (T10-T31, #666) | fallback / A-B test |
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
| `OPENIMP_SU_SHUTDOWN` | `SU_Base_Shutdown`: after a `sync`, unset = SIGUSR2 to init like the vendor libsysutils (busybox powers off, #206); `reboot` = SIGTERM (busybox reboots) | poweroff (vendor) | user-facing |
| `OPENIMP_T41_HEVC_FIXQP_CUQPD` | `0` restores the old H.265 FixQP PPS (`cu_qp_delta_enabled_flag 0`; such streams do not decode) | on | debug-only |
| `OPENIMP_T41_FIXQP_LDA` | `0` uses the integer lambda table instead of the vendor dynamic lambda under FixQP | on | debug-only |
| `OPENIMP_T41_FIXQP_HWRC` | `1` keeps the hardware rate control under FixQP | off | debug-only |
| `OPENIMP_HELIX_JPEG_BUSY_WAIT_MS` | Helix JPEG (T20/T21/T30): how long a JPEG that may be replaced by the last picture waits for the VPU before it is skipped (0 = never wait); used to force the path of `OpenIMP_Encoder_StreamIsReused` | 200 | debug-only |
| `OPENIMP_T41_IVDC_JPEG` | T41: JPEG over IVDC (VPU1, Helix JPEG at 0x13280000) for a JPEG channel on an IVDC source; on by default since 2026-12-08 (#1276), `0` = kill switch (such a JPEG channel then gets no pictures) | on | debug-only |
| `OPENIMP_FLICKER_PLUS` | T10 / T20 / T30 (OIMP Plus, #1337 / #1200, beyond vendor): userspace mains-flicker detector on frame pairs; `0` off, `1` detect (state file `/tmp/openimp_flicker_plus`), `2` AUTO (drives `SetAntiFlickerAttr`, an application 50/60 Hz setting wins) | `0` (off = vendor) | switchable |
| `OPENIMP_HELIX_ZERO_REFS` | T30/T20/T21 Helix H.264: `1` zeroes the reference pictures at `IMP_Encoder_CreateChn` again (default: untouched like the vendor, #1265) | off | debug-only |
| `OPENIMP_HELIX_JPEG_ONE_JOB` | Helix JPEG: `1` = one VPU job per picture like the vendor while the last picture of the same size and tables used at most 1/3 of the stream buffer, else the worst-case stripes; `0` = always stripes. Default 1 on T10/T20, 0 on T21/T30; `2` (T30, T20/T10) also runs the first picture of a size as one job when the JPEG buffer is at least the stock size (#1266). |
| `OPENIMP_HELIX_JPEG_SRC_COPY` | T10/T20 Helix JPEG: `1` = copy the source frame and give the capture frame back at once (interim flow of #939); default 0 = lend the frame for a one-job picture. |
| `OPENIMP_T30_START_QP` | T30 H.264 first-IDR QP: unset/`auto` = from bits per pixel (map fitted on the SC4236), `10`..`51` fixed, `vendor` = 26 (#216) | auto | user-facing |
| `OPENIMP_T30_BLACK_START` | T30 H.264: black pictures until the open AE settled (at most 8 pictures / 0.5 s), then a live IDR with a fresh controller; `0` = live from picture 0 | on | user-facing |
| `OPENIMP_T30_START_FLOOR` | T30 H.264: the controller's min QP is the start QP for the first GOP after a controller start; `0` off | on | user-facing |
| `OPENIMP_T30_FSC` | T30: hexadecimal word for the P-picture `REG_MCE_FSC` register (override of the vendor value `0x08080303`; test hook) | vendor word | debug-only |
| `OPENIMP_HWRC_VENDOR_QP` | T31/T41 CBR hardware rate control words as the vendor (#604): first-IDR QP in the QP word, channel-attribute QP window, T41 P target = 5/7 of the I max picture size; `0` restores the old words | on | debug-only (A/B) |
| `OPENIMP_HEVC_VENDOR_HDR` | T31/T41 H.265 stream as the vendor (#604): headers (High tier, level 5, 10-bit POC lsb, default scaling lists + EP1 tables, deblocking override, lists_modification_present; T31 transform skip), POC 2n, command words; `0` restores the old H.265 stream | on | debug-only (A/B) |
| `OPENIMP_WM_PARTS` | watermark (`SetFisheyeEnableStatus`) parts on T31/T40: bit 0 luma marks of I pictures, bit 1 QP table entries (#402) | 3 | debug-only |
| `OPENIMP_T30_H265` | T30: `0` disables the Radix H.265 path (`PT_H265` refused, `OpenIMP_Cap_H265` = 0) | on | user-facing |
| `OPENIMP_T32_HERA_SECTION_KB` | T32 (in development, QEMU only): size of one HERA bitstream section in KiB; test hook for the BSFULL path (#293) | engine default | debug-only |
| `OPENIMP_T32_VPU_TEST` | T32 (in development, QEMU only): `1` runs the JPEG channel through START + WAIT_COMPLETE and WOR_VPU_REG instead of RUN (#292) | off | debug-only |
| `OPENIMP_AO_CACHE` | T32 (in development, QEMU only): unset = AO cache on like vendor libimp 2.x, `0` = off; on the other SoCs unset = off, `1` = on (#329) | cache on (T32) | debug-only |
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
