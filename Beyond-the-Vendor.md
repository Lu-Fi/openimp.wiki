# Beyond the vendor stack

Audience: developers of applications that use the IMP API. For what each function does and its status per SoC see the [API reference](API-Reference). This page lists what OpenIMP and open-tx-isp do differently from, or in addition to, the vendor stack, and how an application uses it. Only items that are device-tested are listed as supported; opt-in or pending items are marked. State: **RC3 (v2026.11.07-rc3) tagged and released, `next` of 2026-11-14 described** (the RC1 list below is kept, newer items are in the section "New since RC1"). The full table with SoC, API, default, detection and status per item is `docs/OPENIMP_BEYOND_VENDOR.md` on [`next`](https://github.com/Lu-Fi/openimp/blob/next/docs/OPENIMP_BEYOND_VENDOR.md) (the same file [pinned to RC1](https://github.com/Lu-Fi/openimp/blob/v2026.10.11-rc1/docs/OPENIMP_BEYOND_VENDOR.md)); the kernel-driver side is on the open-tx-isp wiki page [Beyond the Vendor](https://github.com/Lu-Fi/open-tx-isp/wiki/Beyond-the-Vendor); switches are listed in [Environment Variables](Environment-Variables).

**Application integration notes:** everything is reachable through the standard IMP API with the vendor signatures. Where behaviour differs, it is in what the call returns or what the hardware now does. Applications that must also run on the vendor stack should keep anything extra behind a compile-time switch.

## Application integration notes

There is deliberately **no runtime capability query**; a query call was prototyped and withdrawn. Applications that also build against the vendor SDK should put every call that the vendor headers lack behind a compile-time switch and declare the OpenIMP prototype themselves. OpenIMP's own `imp_isp.h` declares all ISP setters on every platform; vendor headers lack some (for example `SetDPC_Strength`, `SetDefog_Strength`, `SetDRC_Strength`, `SetBcshHue`, `SetBacklightComp`, `SetFrontCrop` on T10/T20/T30).

## New since RC1: RC2 (v2026.10.25-rc2) and RC3 (v2026.11.07-rc3)

State: **RC3 (`v2026.11.07-rc3`) is tagged and released** (2026-11-07, see [Release Gates](Release-Gates)). The items below are in RC3 (and `next`); "device" means run on a camera of that SoC, "QEMU/host" means the evidence is a QEMU or host test only. Details per item are in the repository file `docs/OPENIMP_BEYOND_VENDOR.md` (branch `next`).

### Extensions an application can use or detect

| Item | SoC | How to use or detect | Status |
|---|---|---|---|
| **H.265 capability marker** `OpenIMP_Cap_H265` (int, 1 = this libimp encodes H.265 on T30 with the Radix encoder; 0 when `OPENIMP_T30_H265=0`). | T30 | weak `extern int` | device |
| **Fallback frame "NO SENSOR SIGNAL"**: a channel that gets no sensor frame for 2 s (while a consumer waits) delivers a synthetic NV12 picture (test pattern, black band with the text, frame counter, blinking square) at the channel rate, logs `no sensor signal ... (error 67)` and switches back by itself with monotonic time stamps. Encoder, JPEG and streams stay up; the vendor library delivers nothing. | T40, T41 | **ON by default.** `OPENIMP_FALLBACK_FRAME=0` off, `OPENIMP_FALLBACK_TIMEOUT_MS` (200..60000, default 2000); `OpenIMP_FrameSource_SetFallback(chn, on)` / `GetFallback(chn, &state)` (header `openimp_fallback.h`); detect with the weak symbol `OpenIMP_Cap_FallbackFrame`. Channels with rotation/flip (I2D), IVS and SnapFrame get no synthetic frames. | device (T41 sc5336: 0 frames without it, 15.0 fps with it, no gaps in the counter); T40 host test only |
| **JPEG reuse marker**: a JPEG that is delivered again because the encoder was busy or video memory short carries the current time stamp; a client could not tell it from a fresh one. | T20, T21, T23, T30, T31 (the encoders that can skip a JPEG; T40/T41 never re-deliver) | `OpenIMP_Encoder_StreamIsReused(chn, &stream)` between `GetStream` and `ReleaseStream`: 1 = stand-in, 0 = fresh, -1 = not the held stream (header `openimp_encoder_telemetry.h`, weak symbol). `IMPEncoderStream` is unchanged. `OPENIMP_HELIX_JPEG_BUSY_WAIT_MS` (default 200) forces the path for tests. | device (T21) |
| **Test pattern mode 5 = ISP-middle picture, mode 6 = ISP-input picture** and `OpenIMP_TestPattern_Supported(mode)`. | T21, T23, T31, T40, T41 (mode 5); T10, T20, T41 (mode 6); all (Supported) | See [Test Pattern](Test-Pattern). `Supported` answers 1/0 without switching, so a UI can grey out unsupported modes. | device (mode 5: T21, T23, T31; T40, T41 in the night: luma SSIM 0.84-0.97; mode 6: T10, T20, T41) |
| **Defog strength**: `IMP_ISP_Tuning_SetDefog_Strength` / `GetDefog_Strength` (uint8, 0..255, 128 neutral), not in any vendor library. | T40, T41 | Weak-reference the symbols. | device (T41) |
| **Encoder telemetry** `OpenIMP_Encoder_GetTelemetry` (versioned struct: set `size` first). | T40, T41 | weak symbol | device |
| **T40 AE/AWB/day-night keep running with no stream client** (FrameSource kept open and nobody pulling, e.g. `fs_keepalive`): the P1 frame feeder recycles the idle 3A channel at the channel's frame interval. | T40 | On by default; `OPENIMP_3A_FEED=0` off, `=hi` feeds the highest enabled channel, `OPENIMP_3A_FEED_DIV=n` every n-th interval (1..30). T41 needs nothing. | device (T40: 6.75 AE samples/s without a client, timps CPU +0.5 %) |
| **Own frames into the encoder**: `IMP_FrameSource_ExternInject_*` with `DequeueBuffer/QueueBuffer`; unbound `IMP_Encoder_YuvInit/YuvEncode/YuvExit`, `Vbm*`, `InputJpege` (T41 also `SetIvpuBsSize`, `SetAvpuJpegQp`). Beyond the vendor: a non-zero `outLen` on entry to `YuvEncode` is the capacity of `outAddr`, an access unit that does not fit returns -1 (the vendor overruns the buffer); packed NV12 and frames outside rmem are restaged; `InputJpege` honours `q` 1..100. Set `outLen` to the buffer size before each call. | T40, T41 | Vendor 1.3.1/1.2.6 signatures | device/host |
| **`IMP_Decoder_*`** on T40/T41 return -1 with errno ENOTSUP (there is no hardware JPEG decoder in OpenIMP), so the application learns at `CreateChn` instead of at link time. | T40, T41 | return code | host |
| **Audio extras**: T41 `IMP_AI/AO_Set/GetDigitalGain`, `EnableGetRaw/GetFrameAndRaw`, `EnableAlgo`, `EnableHs`, `IMP_Audio_Select_Codec` (-1 where the audio driver says not supported). | T40, T41 | vendor signatures | host/device (mic only) |

- **T32 (in development, QEMU only, user-approved 2026-11-11):** the AO block queue keeps the caller's `IMPAudioIOAttr` unchanged (the vendor 2.x writes its 40 ms block size back) and starts a fresh block after `IMP_AO_FlushChnBuf` / `ClearChnBuf` (the vendor replays about 30 ms of stale audio); a refused `IMP_Decoder_CreateChn` leaves no half-built channel behind (the vendor leaves its state set, so later calls fail or crash) and a damaged JPEG file does not end the process.

### Behaviour that differs from the vendor (better or deviating on purpose)

| Item | SoC | What an application sees |
|---|---|---|
| **Calm first stream window** (#216): first IDR at a QP estimated from bits per pixel, black pictures until the open AE has settled (the vendor ISP starts dark), no QP below that start QP in the first GOP. First-2 s peak at CBR 2000: 1080p15 1787 kbit/s (vendor stack 2671), 1080p25 1522 (2475). | T30 | On by default; up to 0.5 s of black pictures at stream start. `OPENIMP_T30_START_QP=vendor`, `OPENIMP_T30_BLACK_START=0`, `OPENIMP_T30_START_FLOOR=0` restore the vendor start. Map fitted on the SC4236 only. |
| **Software rotation `SetChnRotate` 90/270** on T23 (up to 1280x720, C) and T30 (MXU2 after a bit-exact selftest), before OSD, IVS and encoder; limits through `OpenIMP_FS_RotateLimits` | T23, T30 | Call `SetChnRotate` before `CreateChn` with the landscape size; the vendor T23 library has no rotation. |
| **IQ bin checked before it replaces the tables** (version, flags, CRCs, bounds): a rejected file keeps the tables in use (the vendor loader points them into the bad file first) | T10, T20 (driver) | Nothing to do; the driver log says why a file was rejected. |
| **No stack dump after ISP warnings** (vendor: a full stack after every warning, a console flood) | T21 (driver) | Default off; module parameter `warn_stack=1` restores the vendor behaviour. |
| **Integration time and WaitFrame** | T21 | `IMP_ISP_Tuning_GetIntegrationTime` reports mode, current time and ceiling (vendor: zeros); `SetIntegrationTime(MANUAL/AUTO)` fixes or releases the exposure (the AE then only moves the gain); `WaitFrame` waits for the next frame and returns the frame count. This works with the **stock Ingenic libimp too** (the change is in the driver). Device-tested. |
| **Manual integration time** | T20 | `SetIntegrationTime(MANUAL)` and `SetExpr(MANUAL)` now change the exposure (before: written to the table, ignored by the AE). The gain is still free, so the AE may compensate in gain. T23: with `SetExpr` the manual time follows but the AE gain holds the brightness. |
| **`GetGamma`** | T20 | Returns the gamma curve in use (calibration table) instead of 129 zeros; writing the read curve back leaves the picture unchanged. |
| **ISP custom mode** | T31, T23 | `SetISPCustomMode(DISABLE)` without a custom bin is a no-op returning 0 (the vendor returns -1), so writing back a value just read does not fail. `ENABLE` without a bin still fails. T23 `GetISPCustomMode` returns 0 (DISABLE) instead of 0xffffffff. |
| **`GetWdr_OutputMode`** on a linear sensor | T31 | Returns 0 with the default mode (the vendor library logs and returns 0; the open driver used to return -1). |
| **ISP-drawn OSD** | T23, T41 | T23: the pictures of `IMP_ISP_Tuning_SetOsdRgnAttr/ShowOsdRgn` appear in the frame; a **hidden picture really goes off** (the vendor driver keeps its enable bit). T41: region API and `Set/GetOSDAttr/OSDBlock` implemented; `pinum` >= 8 or a picture outside the main stream is refused (-ERANGE), `GetOSDBlock` reports the block you ask for; drawn into the main stream only (as the vendor). A bitmap with the bytes B,G,R,A needs `IMP_ISP_ARGB_TYPE_ARGB` on T41 (BGRA takes byte 0 as alpha). Device-tested. |
| **AutoZoom** | T23 | `GetAutoZoom` works; crop off shows the whole sensor picture (before: its top-left corner). Device-tested. |
| **T41 AE tuning calls** | T41 | `GetFaceAe` returns the last accepted request with the enable word (vendor: first word of a history ring, enable undefined); `SetFaceAe` refuses enable other than 0/1 and an enabled empty window; `GetAeExpList` returns the stored list; `SetAeExpList` refuses a mode other than 0/1; `GetAeStatistics` and histThresh report the vendor AE's statistics. Face AE needs the driver parameter `t41_ae_roi_stats=1` (default). Device-tested. |
| **T41 custom AWB algorithm (`IMP_ISP_SetAwbAlgoFunc`)** | T41 | The vendor is a no-op here (its T41 module has no AWB library ioctl: the open at `EnableSensor` fails and the library is never called); OpenIMP serves the custom algorithm with the T40 protocol. Register before `IMP_ISP_EnableSensor`; `handle` gets `info->cur_r_gain` / `cur_b_gain` (the gains in the white-balance registers, 1024 = 1.0), the global and zone statistics, and answers `change = 1` with `r_gain` / `b_gain` in 0x200..0x1800 (`ct` ignored) to hold manual hardware gains. `DisableSensor`, `close` or a crash of the process give the application's white balance back. Needs an open-tx-isp T41 module with the AWB library path (an older module: the open answers ENOTTY, stderr message, library not called). Device-tested (apitest `customalgo_t41`: chroma U/V 124/123 -> 118/130 -> 133/118 -> 124/123 for r x2 / b x0.5, r x0.5 / b x2, start gains). Off: `OPENIMP_ISP_ALGO_FUNC=0`. |
| **T41 custom AE algorithm library is released when its client dies** | T41 | With the vendor kernel module a killed application (crash, `kill -9`) that had registered `IMP_ISP_SetAeAlgoFunc` leaves the library registered: every later `IMP_ISP_EnableSensor` with a library fails with EBUSY and the camera needs a module reload. With the open stack the release of the registering file unregisters the library, so the restarted application registers it again without a reload; a get without a registered library answers EINVAL at once (the vendor module oopses). Nothing to integrate; needs an open-tx-isp T41 module with the release hook (an older module behaves like the vendor). Camera-tested: kill of an idle client and of a client with a worker thread in get, 100 close races, 50 re-open cycles, 6 of 6 reload cycles, 0 oopses. |
| **T10 `IMP_Encoder_SetH264TransCfg` keeps the colours correct** | T10 | The vendor T10 library writes the chroma QP offset into the PPS but its encoder does not apply it, so the decoded chroma shifts (offset 12: chroma mean 154 -> 191, spread 5 -> 14 on a camera). OpenIMP returns and reads back exactly what the vendor does (`Get` never shows the offset on T10/T20) but keeps the stream at offset 0 on T10; T20 and T21 code the offset. Writing the encoder register on a T10 was tested and changes nothing, so the offset cannot be coded correctly there. |
| **CBR "I-aware P budget"** (OpenIMP extra, on by default) | T20 (T10 controller separate) | CBR pays back the cost of the large I picture over the following P pictures, which removes the overshoot of every GOP in static scenes: 1200 kbit/s target: vendor 1583, OpenIMP 1300 kbit/s; camera A/B at a 20 kbit/s target (night scene, 1080p15, GOP 30): vendor 58..62 kbit/s at mean QP 24, OpenIMP 24 kbit/s at mean QP 34. The price is a higher mean QP, because the rate is actually met. SMART and VBR are left as the vendor (SMART within 5 to 7 % of the vendor library). `OPENIMP_T20_RC_IAWARE=0` gives the vendor behaviour (57 kbit/s in the same test); whether the extra stays the default is still to be decided. |
| **T40 AE tuning calls** | T40 | Invalid input is refused with an error where the vendor ignores it (modes, HLC/BLC strength > 10, comp > 255, AeSpeed 0 or > 1024, empty FaceAe window); `AeSpeed` 128 = default, scales the AE step; `GetAeStatistics` returns -1/EAGAIN before the first statistics; `AeExpList`/`AeStartEv` are stored but do not steer the AE. `GetAeExprInfo` is the 220-byte vendor layout. Device-tested (frame AE). |
| **T41 `FrameSource_GetFrame` and FrameDepth** | T41 | Follows the vendor 1.2.5: depth 0 returns 0 and leaves `*frame` untouched, depth N allows N frames held, then the next call waits 2 s and returns 0x80012000. Not like the vendor: the capture queue is shared and keeps the oldest frames if nobody pulls. `FrameSource_Get/SetPool` only records the id. |
| **T41 user gamma curve** | T41 | `SetGammaAttr` with a fixed or user curve reaches the LUT (before: no picture effect). |
| **T41 `SetDefaultBinPath` before `AddSensor`** | T41 | Works (132-byte record, paths up to 127 characters); the given file is loaded instead of `/etc/sensor/<sensor>-t41.bin`. A missing file fails `AddSensor`. |
| **`SetISPBypass`** | T41 | The ioctl is served: Set 0 (full ISP) works and frames keep flowing. Set 1 (the real bypass) is refused with -1 and Get stays 0 (issue 125): there is no usable bypass on T41 yet. |
| **T10/T20 Enable/DisableMovestate** | T10, T20 | Return 0 and run the vendor library logic (day: maximum integration time 3/5 of the current one and the motion filter settings from `/etc/sensor/<sensor>move.txt`; Disable restores the captured block and asks for an IDR). Before: -1. |
| **T31 `GetChnEvalInfo`** | T31 | Returns a 36-byte record (8 bytes for JPEG) laid out like `IMPEncoderStreamInfo`: `iNumBytes` at 0, six counters at 4..27, slice/min/max QP at 28/30/32 (JPEG: size at 0, quality factor at 4). **Deliberate ABI difference:** the vendor 1.1.6 library copies the same data one word late (no `iNumBytes`, every field 4 bytes early); an application that compensated for that shift must not do so with OpenIMP. Before: ENOTSUP. |
| **T41 `FrameSource_SetPool` / `GetPool`** | T41 | Real pools: `IMP_System_MemPoolRequest` reserves a block of rmem, a bound channel takes its capture buffers from it at `EnableChn` (a pool that is too small fails `EnableChn` cleanly), vendor return codes 0x80010001 / 0x80010040 / 0x80010020. Beyond the vendor: `IMP_System_MemPoolFree` releases an idle pool and unbinds the channels that used it. Device-tested (three enable cycles, frames inside the pool, rmem use unchanged). T40 keeps name-only pools. |
| **`IMP_DMIC_*` API** | T31, T40, T41 | All 21 calls work as API round trips (no DMIC board on the test cameras: capture, gain effect and AEC are not proven). Beyond the vendor on T40/T41: `IMP_DMIC_Enable` returns -1 when `/sys/module/audio/parameters/dmic_enable` is 0, where the vendor library oopses the kernel on its first ioctl. |
| **T23 ISP OSD, odd width** | T23 | `SetOSDBlock` (enabled block) and `SetOsdRgnAttr` / `IMP_OSD_SetRgnAttr_PicISP` return -1 for an odd picture width, before any ioctl or memory use. The vendor library and ISP accept it, but an odd width stops the T23 ISP. The open driver refuses it as well (-EINVAL). |
| **T40/T41 first snapshot after an idle period is fresh** | T40, T41 | With the stream kept alive and no consumer, capture buffers older than max(300 ms, 6 frame intervals) are dropped; the first `SnapFrame`/`GetFrame` shows the current scene (log line `dropped stale capture buffers`). Device-tested on both. |
| **T40 manual CCM applies the full 3x3 matrix** and SatEn is kept | T40 | The vendor firmware copies only the R->R coefficient. A caller that relied on the vendor ignoring the rest gets the full matrix. |
| **T40 defog keeps up with day/night and strength changes** | T40 | Three OEM flaws fixed (driver parameters `t40_defog_dn_cache_reset`, `t40_defog_trans_reset_all`, `t40_defog_motion_var`, default 1; 0 = OEM-exact). No API change. |
| **T40 SetSensorFPS with the current rate** | T40 | Returns 0 (was -1 on sensors whose range check refuses the current rate); `SetMaxStreamCnt` on a created channel fails and keeps the count, like the vendor. |
| **T31 `GetSensorRegister`** | T31 | Clears the value field before the ioctl (the stock library leaves it uninitialised), and the driver now forwards the access to the sensor. |
| **Rotation with the MXU2 vector unit** | T10, T20, T31 | 1.5-2.4x faster `SetChnRotate`; bit-exact selftest at start, C fallback; `OPENIMP_MXU=0` keeps C. T31L: the kernel refuses MXU2 for user processes, C is used. |
| **T41 H.264/H.265 FixQP** | T41 | P pictures as small as the vendor's (vendor dynamic lambda); H.265 FixQP streams decode again. |
| **T40 `SU_CIPHER_*` error paths** | T40 | Cipher calls follow the vendor flow; on failures the handle lock is released (the vendor can stay locked), handle numbers are range-checked and `DES_Test` answers "not initialised" before init (the vendor reports a pass). |
| **T41 `IMP_OSD_GetRegionLuma` bounds** | T41 | Same result as the vendor on valid input; an invalid slot is refused instead of a crash, no reads outside the frame, at most 64 entries. |
| **`IMP_ISP_WDR_OPEN` on a linear sensor** (#322, #324) | T40 | `IMP_ISP_WDR_OPEN` (LINEAR, ioctl 0xc0045432) returns 0 and the stream keeps running (21 fps on the Eufy T40XP); the vendor returns 0 too but then delivers no frames. `IMP_ISP_SetPreDqtime` no longer oopses. User decision 2026-11-11. |
| **T41 RAW ring stop on fd release** (#320) | T41 | A RAW ring left enabled by a process that dies or closes the tuning fd is stopped by the open-tx-isp module on release of the fd, the library stops it before freeing its buffer and a blocked VIC worker is cancelled, so disable and close never wait for a frame (the vendor module has no such stop). The ring controls are served by default (`t41_raw_ring=1`, device-tested). |
| **T23 custom AE/AWB statistics wait (`algo_get_wait`)** (#401) | T23 | The stock module answers the library's "get statistics" call at once without data, so a custom-algorithm thread spins at 100 % CPU; the open driver waits up to 2 s for the next AE/AWB run. `algo_get_wait=0` restores the stock answer. User-approved 2026-11-12. |
| **`SU_CIPHER_DES_Test` before `SU_CIPHER_DES_Init`** (#310) | T40, T31 | Answers -18 (uninitialised) instead of the vendor's false "all self tests passed" (T40: the vendor runs its self-test ioctls on fd -1; T31: the vendor libsysutils 1.1.3 reports 0). User-approved 2026-11-12. |
| **T41 RAW ring stop at `IMP_ISP_DisableTuning` / `IMP_ISP_DisableSensor`, clean enable failures** (#345) | T41 | A RAW ring the application left on is stopped (thread, ring, rmem block) while the tuning node is still open; the enable sends the control before it starts the thread, so a refused control (-4090) leaves nothing running and a failed thread start switches the ring off again (-4095). The vendor keeps its raw thread sleeping through the ISP teardown. Device-tested (T41, 0 oops). The open-tx-isp part (drain of the RAW sleepers at teardown) is on a branch, not in `next` yet. |
| **T10/T20 AE flip guard** (#267) | T10, T20 | A one-step flip of the IQ AE-correction curve is held until the exposure moved 1/16 stop (brightness p-p on the T10 light box 0.65 -> 0.28); `t20_ae_flip_guard=0` restores the vendor behaviour. |
| **T33 `IMP_AI_EnableLpf`** (#490) | T33 | Returns 0 on the first call; the vendor 2.0.2.1 returns -1 only because a `dlerror` left pending by an earlier failed lookup in the process fails its function-address check (0 on a second call). QEMU only, user-approved 2026-11-14. |
| **`SU_Base_GetDevID` on T30** (#27) | T30 | The open libsysutils returns the device ID; the vendor 1.0.5 returns -1. Device run on the T30X, user-approved 2026-11-14. |
| **`IMP_ISP_Tuning_SetISPLDC` on T30** (#438) | T30 | `ENABLE` needs more ISP memory than the board's pool holds: OpenIMP returns -1 (the stream stops until `DISABLE`, nothing oopses); the vendor returns 0 and the kernel oopses. A refusal, not a working LDC. |
| **T30 `IMP_Decoder_*`, `IMP_Sp_Alloc`, `IMP_FrameSource_SetSource`** | T30 | Work where the vendor libimp 1.0.5 crashes or fails (`Sp_Alloc` -1, vendor VPU fault on the external channel); an observed vendor crash, not a behaviour change. |
| **`IMP_AENC_GetStream` / `IMP_ADEC_GetStream` defined fields** (#298) | all SoCs | `seq`, `phyAddr` (0) and the ADEC time stamp are filled with defined values; the vendor leaves them as the caller's memory held them. Payload bytes, lengths and the AENC time stamp equal the vendor. User-approved 2026-11-13. |
| **T40 antiflicker integration ladder** (#494) | T40 | The rungs follow the running sensor mode (rung = lines per second / (2 x mains frequency): 10 ms at 20 fps and 50 Hz); the vendor feeds the same formula a stale 15 fps (7.5 ms rungs). No switch. User-approved 2026-11-14. |
| **T30 sensor module pinned while the ISP holds it** (#497) | T30 | `rmmod sensor_*` during a stream is refused ("Resource temporarily unavailable") and the stream runs on; the vendor module lets the unload succeed, frees the subdev under the ISP and oopses. User-approved 2026-11-14. |
| **T10/T20 bounded stream-off polls and buffer-list fix** (#470, #467) | T10, T20 | The DMA-writer busy-bit and T20 VIC-start polls wait at most 500 ms (the vendor spins for ever); frame-channel buffers are unlinked from the core FIFO on cleanup (the vendor leaves them, which reset the camera 3-4 s after a streamer restart). User-approved 2026-11-13. |
| **T30 `VIDIOC_DQBUF` on a pending signal** (#365) | T30 | The wait returns (EINTR, or the call restarts) instead of spinning in the kernel with the signal pending, so SIGINT / SIGTERM of a streamer that waits for a frame take effect. User-approved 2026-11-12, merged in `next`. |
| **T33 ExternInject channels deliver frames** (#57, #480) | T32, T33 | `IMP_FrameSource_ExternInject_EnableChn` works and a bound H.264 channel encodes the injected pictures (10 of 10); the vendor 2.0.2.1 enable fails in QEMU on every channel tried (it reads the format through a frame channel node it never opened). Other observed vendor crashes in the same runs (`PM_Suspend` on a running channel, `LDC_OfflineInit(0)` after `OfflineInit(1)`) are not reproduced. QEMU only, user-approved 2026-11-14. |
| **T32 GOP under one second** (#295, #367) | T32 | After `SetChnFrmRate` right after a `SetGOPSize` the vendor 2.2.0 glue can reach GOP 0 and traps at the next IDR; OpenIMP keeps the GOP in pictures and logs a warning (same case as T30). QEMU only, user-approved 2026-11-12. |

Where to find the status of a single function: the generated matrix https://lu-fi.github.io/openimp/feature-matrix.html (hover or click a cell for state, evidence and issue).

## New in RC1 (since the 2026-10-06 state)

- **Encoder ROI (region QP).** T31 has an ROI the vendor library does not have: `IMP_Encoder_SetChnRoiAttr` / `GetChnRoiAttr` (the T40/T41 call and struct), up to 10 windows, relative or absolute QP, H.264 only, effective on the next picture (no IDR). `SetChnROI` is effective on T21 and T23 (the vendor T21 never programs ROIs; the vendor T23 accepts regions without visible effect) and on T10/T20. Device-tested with the stream checked in VA-API and strict ffmpeg. Rules: window deltas are limited to -25..+25 and the picture QP plus delta to 0..51 (a warning `ROI: requested QP delta ... clamped` is logged); **do not offer -26 as the lowest relative QP** (it produces out-of-range `mb_qp_delta` that software decoders hide and Intel VA-API, VLC, Firefox and Edge show as broken blocks). Under FixQP an extreme window (absolute 5 or relative -25) lowers the P frames almost frame-wide; do not offer the extremes on a fixed-QP stream. Switches: `OPENIMP_T31_ROI`, `OPENIMP_T21_ROI`, `OPENIMP_T23_ROI`. T41 ROI is code only and off (`OPENIMP_T41_ROI=1`, experimental).
- **Capability marker for T23 ROI.** libimp exports the const symbol `OpenIMP_Cap_T23HelixRoi`; older libimps drop T23 ROI regions silently. Probe it with a weak extern (`extern const int OpenIMP_Cap_T23HelixRoi __attribute__((weak));`, test the address) or `dlsym`; absent means an old OpenIMP or the vendor libimp.
- **Front crop (`IMP_ISP_Tuning_SetFrontCrop`).** The window is applied in sensor space, **before** the flip: an application that mirrors the picture must mirror the window too (T23, T21, T31 both axes; T20, T10 vertical only). Convert picture to sensor coordinates, then verify with a labelled picture. Guards beyond stock: T31 refuses (-EINVAL) a window smaller than a running channel's scaler output (the MSCA cannot upscale), and an unscaled main stream makes the call fail; T23 crop off restores the full window; T20/T10 keep a window until a downscaled channel opens. The window is released with the ISP session. **Runtime detection of the safe path:** the file `/sys/module/tx_isp_t23/parameters/fcrop_upscale_pct` (T23) or `/sys/module/tx_isp_t31/parameters/fcrop_upscale_pct` (T31) exists only in drivers with the guards; test for it before offering front crop.
- **T20/T10 `isp-m0` gain cap.** "MAX SENSOR analog gain" in `/proc/jz/isp/isp-m0` now reports the value the AE really reaches (smaller of sensor maximum and the `SetMaxAgain` ceiling, rounded to the sensor's gain step). A day/night rule (decided by the application) that waits for the cap works; with the old value it never saw the cap and stayed in Day mode in the dark.
- **AE compensation timing.** `IMP_ISP_Tuning_SetAeComp` works on T20 (monotonic) and T31 (OEM formula); the T31 AE has about 6 s dead time and needs 25 to 30 s to settle, so do not judge or re-adjust earlier.
- **T21 image controls beyond the vendor kernel:** `SetBrightness` acts as an exposure compensation (value/128 scales the AE luma target; 128 is the vendor picture; allow 2 to 7 s for the AE) and `SetColorfxMode(SEPIA)` works.
- **T23 autofocus getters** (`GetAfHist`, `GetAFMetrices`, `Get/SetAfWeight`, `GetAfZone`) return live values by default (`source_af=1`, as the stock module).
- **Frame source and encoder API:** a JPEG channel feeds itself from the frame source when its video channel is not polled (snapshot-only use needs no H.264 reader); `IMP_Encoder_GetFd` returns a pollable pipe (use only for `select`/`poll`); `GetFrame`/`SnapFrame` wait up to 2 s like the vendor library.
- **Audio:** `IMP_AO` enable/`SendFrame`/`SetVol`, `IMP_AI` enable/`GetFrame`/`SetVol`/`SetGain` and `EnableAec` (OpenIMP AECM, mono 16 kHz) are device-tested on T10, T20, T21, T23 and T31 (ERLE on a speech segment 19 to 25 dB; AECM does not cancel pure tones). On T21 a microphone gain above 0 raises the noise floor.
- **Robustness:** T31 WDR statistics ring persistent across STREAMOFF (100 stop/start cycles and 20 reloads without anomaly); T23 MSCA scratch buffer and frame-source parking (no write into freed buffers after a channel stop).
- **T40/T41 (RC1 list; both are RC3 gate SoCs now):** T41 gamma, CCM, CSC presets, manual exposure readback, frame drop, sensor register, WDR enable and AF weight (device-tested, see the matrix). T40 (then a first device run with CBR at about 20 % of target and no H.265) has H.264, H.265 and a working CBR on the open driver since RC2; current state: [Per-SoC Status](Per-SoC-Status).

## Encoder and rate control

- Capped modes are real: CappedVBR/CappedQuality run a closed-loop regulator with the vendor PSNR cap (42 dB) on T31; plain VBR is closed loop. Vendor behaviour was silent CBR.
- T31 uses the ported Allegro rate-control core for VBR, CappedVBR, CappedQuality and CBR (`OPENIMP_T31_RC_CORE=legacy` restores the old controller).
- Deviations (less than vendor): T31 CBR writes no filler NAL, so a static scene stays below the target bitrate; CappedQuality behaves like CappedVBR. Do not rely on CBR output being exactly at the target.
- T10/T20/T21 accept mode, bitrate, QP range, GOP and fps. Some knobs (QP steps, staticTime, changePos, qualityLvl, I/P delta, bias) are accepted but ignored on paths that do not run the vendor controller; do not expose them as live controls without checking the effective rate-control log line.
- A log line per channel states the effective rate control. Out-of-range QP or fps is clamped with a warning naming the field.
- `CreateChn(PT_H265)` returns -1 on SoCs without HEVC hardware (T10/T20/T21/T23); the vendor returns success and creates a channel that never produces frames. Check the return value and fall back to H.264.
- Real HEVC on T31.
- After 3 failed pictures the T20/T21 encoder is re-created; after 2 fruitless re-creates the channel stops instead of stalling for 20 s per picture. Expect `GetStream` to fail and restart the channel from the application.
- Encoder channel statistics use the vendor layout with a real average bitrate and can be polled for telemetry.

## ISP tuning

- Scene mode and colour effects act on hardware (T21, T20 colour effects); getters return what was set.
- Sinter/Temper denoise strength takes effect on T10, T20, T21 where the vendor firmware ignores it. Value 128 equals the IQ table, so the default picture is identical to the vendor.
- AWB state is kept across stream restarts (T23); on-demand snapshots no longer show a colour cast.
- Maximum analog gain, maximum digital gain (an extra AE stage on T23), IT max and `SetSensorFPS` reach the AE. T21 `ae_it_max_us` acts (the vendor ignores it).
- Unknown tuning control IDs are rejected (T23). Check return codes: an error means the control does not exist.
- T23 front crop rejects windows outside the sensor, smaller than 64x64 or odd-sized with -EINVAL.
- T31 privacy mask: 4 rectangles per channel.

## JPEG / snapshots

- Configured JPEG quality is applied; Helix SoCs adapt quality (-5 on truncation, +5 after 100 clean frames), so the configured value is only the starting point.
- The last JPEG is re-delivered when the encoder is busy or video memory is short. A snapshot can repeat the previous frame under load.
- Hardware JPEG on T31 (CPU about 70 % down to 17 % at one snapshot per second).
- JPEG shares the H.264 bitstream area on T23 and uses a 1 MiB bitstream buffer on T20/T10, saving video memory.

## IVS / motion

- An IVS channel already in use returns EBUSY. Handle it, do not retry blindly.
- Real frame-difference motion detection on T20/T21/T30 (the vendor reported "no motion" always).
- **Motion v2 (on by default since 2026-10-04):** per-cell background model, hold-off after day/night or gain jumps, object grouping, bounding boxes and strength. `OPENIMP_MOTION_V2=0` (or `features = 0` through the API) restores the vendor algorithm; `IMP_IVS_MoveOutput` is then bit-identical to the vendor. Configure with `OPENIMP_MOTION_V2*` (see [Environment Variables](Environment-Variables)) or per channel through the extension API in `include/imp/openimp_ivs_move_ex.h`; the box/strength result is read with `OpenIMP_IVS_MoveGetResultEx()` after `IMP_IVS_GetResult()`:

```c
#include "openimp_ivs_move_ex.h"          /* copy the header, no other dependencies */
#pragma weak OpenIMP_IVS_MoveGetResultEx  /* weak: also links against the vendor libimp */
#pragma weak OpenIMP_IVS_MoveSetConfigEx

if (OpenIMP_IVS_MoveSetConfigEx) {
    OpenIMP_IVS_MoveConfigEx c = { .size = sizeof c,
                                   .version = OPENIMP_IVS_MOVE_EX_VERSION,
                                   .features = 0xf };
    OpenIMP_IVS_MoveSetConfigEx(chn, &c);
}
/* after IMP_IVS_GetResult(): */
OpenIMP_IVS_MoveOutputEx out = { .size = sizeof out, .version = OPENIMP_IVS_MOVE_EX_VERSION };
if (OpenIMP_IVS_MoveGetResultEx && !OpenIMP_IVS_MoveGetResultEx(chn, &out)) { /* objects, suppress reasons */ }
```

ABI rules: every struct starts with `size` and `version`; fields are only appended. Errors: -1 with `EINVAL` (bad channel/size) or `ENOENT` (no move interface on the channel). Status: device-tested on two cameras (T20, T23) over one night in shadow and override mode; fewer false alarms than the vendor algorithm (blinking lights, room light, IR switch); car headlights can still form an object.

## Audio, OSD, rotation

- Real echo cancellation (WebRTC AECM) on T31: `EnableAec` returns an error when it cannot run instead of a fake success. Check the return value.
- T31 OSD drawn by the IPU (default on), also in hardware-JPEG snapshots; T20/T21 OSD through an IPU hook (the vendor path never drew).
- Software rotation 90/270 on T31 (the vendor-equivalent tiles) before OSD, IVS and encoder.

## Reference buffer sharing

T21/T23: reference frames shared between streams, about 1.5 MB less video memory, on by default (`OPENIMP_REF_SHARE=0` disables). Not applicable to T10/T20/T31.

## Robustness

- T40 reload and restart (evening 2026-10-24): 10 reloads, 10 `kill -9` + reload and 10 streamer restarts in one boot, 0 oops, memory flat (the vendor T40 module oopses on rmmod); a streamer killed while streaming no longer leaves the video path busy; tuning calls that used to oops the open T40 module (`SetModuleControl`, `SetMask`, `SetScalerLv`, CCM/CSC) return a result.
- T31 front crop: a window that would enlarge more than 2.0x per axis returns `-EINVAL` instead of hanging the multi-scaler (2.0x is accepted by default).
- T41 rate control: after a sudden light step OpenIMP recovers in about a second, the vendor holds the maximum QP for about 2.5 s; the remaining RC parameters equal the vendor library.
- Reload and stop robustness: 10 stop/start and 10 rmmod/insmod cycles with 0 oops on T20/T21/T23/T31 and T41; kill -9 of the application recovers.
- `rmmod` of a sensor module while streaming is refused (the sensor module is pinned while the ISP is open).
- QBUF buffers outside the rmem window are rejected (`qbuf_guard`).
- Device nodes are opened with `O_CLOEXEC`, so helper processes do not hold `/dev/isp-m0`.
- One startup warning when pools plus fixed buffers exceed video memory, see [Memory](Memory).
- Smaller binaries: libimp about 0.47-0.73 MB depending on the SoC (T41 465,728 B, T23 726 KB) instead of 1.0-1.3 MB.
- Measured against the vendor stack on T20 (night scene, same application): application CPU 10.5 % instead of 25.2 %, snapshot latency 0.20 s instead of 0.45 s; free memory about 5 MB lower because the open module is larger.

## Known deviations (less than vendor)

Real WDR on T23 is missing, T31 CBR writes no filler (a static scene stays below the target bit rate) and CappedQuality behaves like CappedVBR. (The RC1 list also named a T40 CBR at 20 % of the target, no T40 H.265 and a T41 flip without effect: all three are fixed, see [Per-SoC Status](Per-SoC-Status).) The T10/T20 vendor two-pass encoder denoise is not built. The feature matrix keeps the current list.
