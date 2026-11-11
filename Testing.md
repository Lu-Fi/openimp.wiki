# Testing

## Quick device check ("camchk" style)

After flashing a full image, a short check per camera:

1. **Boot and modules:** `lsmod` shows `tx_isp_<soc>` and the sensor module; `dmesg` has no oops, no `Call Trace`, no `ispmem`/rmem shortfall lines.
2. **Boot guard:** `S10isp-guard status` shows no `pending` after 5 minutes of uptime and no `tripped`.
3. **Streams:** pull the main stream and the sub stream for a few seconds each (RTSP or the application's HTTP endpoints); decode the result with an external decoder and check for errors.
4. **Snapshots:** 30 consecutive JPEG snapshots, all non-empty and decodable. The campaign criterion is 30/30.
5. **MJPEG / MP4:** pull a few seconds and decode.
6. **Memory:** record the OpenIMP rmem peak line and `MemFree`.
7. **Log:** the effective rate-control line per channel is present; no `Helix run failed` or VPU error lines (or count them).
8. **Day/night:** switch day/night and back several times, then repeat steps 1 and 4.

Pass criteria used in the campaign: 30/30 snapshots, 0 oops, 0 VPU errors, boot guard not tripped.

## Reload test

With the application stopped, `rmmod`/`insmod` the ISP module 10 times (with and without `kill -9` of the application before), expect refcount 0 and 0 oops after every cycle.

## Soak

Run the streams for hours (the longest campaign runs were 2 h 34 min to 2 h 53 min at 25 fps with 0 decode errors) and log a short status line (uptime, `MemFree`, error counters) every few minutes.

## A/B method against the vendor stack

To judge the open stack fairly:

- Build **two full OTA images** that differ only in the ISP choice (`THINGINO_ISP_OPEN` versus `THINGINO_ISP_PROPRIETARY`), same application revision, same configuration.
- Same camera, same scene, same lighting (night scenes are repeatable); one warm-up period before measuring.
- Measure: application CPU (all threads), system CPU, resident memory and thread count, time from start to first image, snapshot latency (average of 10), bitrate main/sub at the same target, `MemFree`.
- Rate-control A/B: same target bitrate (for example 1200 kbit/s) for 60 s per mode (CBR, VBR, SMART).
- Image checks: compare mean luma and white-balance gains on neutral regions; use the same exposure limits.

Example result (T20, night scene): application CPU 10.5 % versus 25.2 %, system CPU 15.3 % versus 33.5 %, first image 2.5 s versus 3.0 s, snapshot latency 0.20 s versus 0.45 s, free memory 46.9 MB versus 52.3 MB.

## Device API test app (`openimp-apitest`): one app per SoC

Since 2026-10-26 there is **one device test app per SoC** (sources in `tools/apitest`, branch `next`) that calls every non-image vendor IMP/SU function against the libimp on the camera and prints `[A] <function> ret=<r> PASS|FAIL|N/A|SKIP <reason>`. The former image tool (`imgfx`, one image-changing ISP function at a time) and the T40 device test are folded into it as areas.

- **Binary and CLI:** `apitest_<soc>` (on a camera: `openimp-apitest`). `openimp-apitest SENSOR I2C_ADDR W H [areas]`; areas `sys,fs,enc,osd,ivs,audio,isp,su,cases`, plus `picture` (image functions, statistics measured in memory, no picture leaves the camera) and `t40dev` (T40 only). `--list` prints the vendor functions of the build, `--areas` the areas, `--cases` the case names of area `cases` (select with `APITEST_CASES=a,b`), `--json FILE` writes one JSON report (function -> PASS/FAIL/RT/NA/SKIP + detail + area). Exit status 1 when any line is FAIL. A watchdog ends a run after 60 s without a result.
- **Build on the camera image:** `make apitest PLATFORM=<SoC> TOOLCHAIN_PREFIX=... APITEST_HEADERS=<ingenic-headers> [DESTDIR=...]` (T10: `PLATFORM=T20 APITEST_SOC=T10`); in thingino the package option `BR2_PACKAGE_OPENIMP_APITEST` ("OpenIMP device test app", default off) installs `/usr/bin/openimp-apitest`.
- **Run:** stop the streamer first (the test owns ISP, FrameSource and encoder), `export APITEST_AO=0` (no speaker call at all), run `openimp-apitest --json /tmp/apitest.json SENSOR I2C W H sys,fs,enc,osd,ivs,audio,isp,su,cases`, copy the JSON, remove it, restart the streamer. Send the JSON with an issue or pull request. Other variables: `APITEST_MODE=night`, `APITEST_AIDEV`, `APITEST_SNAPDIR` (optional Y snapshots of some cases), `APITEST_SKIPFN` (skip a function), `APITEST_CASES`.
- **Guards:** every output buffer sits in an arena with 64 guard bytes on both sides (`FAIL OVERWRITE` = a function wrote outside the vendor struct of this SoC). Audio is microphone-only; AO/AEC calls are silence-only and counted as `rt` (round trip).
- **Evidence levels** feed the status data and the [generated matrix](https://lu-fi.github.io/openimp/feature-matrix.html): `dev` (effect checked on a camera), `dev+` (better than vendor), `run` (a streamer imports the function and the fleet soak passed), `rt` (same-value Get/Set round trip), `no-op` (vendor no-op matched), `nohw` (done, not verified on hardware: the board lacks the device, e.g. RTC, ADC, cipher; OpenIMP and the vendor library answer alike), `qemu`, `host`.
- **Completeness:** `tools/apitest/check_coverage.py` (part of `make status-check`) requires every vendor function of the seven gate SoCs to have a case or an entry with category and reason in `tools/apitest/untestable.yaml` (categories sound, reboot, power, hardware, wedges-isp, no-signature, own-topology, not-in-soc-api, backlog).
- **Scripts (maintainers):** `run_cam.sh` (one camera under a lock: preflight, run, health check, `result.json`), `run_swap.sh` (apitest with the open ISP module and/or libimp of `next` swapped in at run time, no flash, stock restored afterwards), `qemu_run.py` (the same cases in QEMU), `results2json.py` / `merge_evidence.py` (reports to evidence).

## QEMU first

Every new apitest case runs in QEMU of its SoC before it goes to a camera (rule since 2026-10-26): `tools/apitest/qemu_run.py PORT SOC SENSOR I2C W H build/apitest_<soc> [case ...]` pushes the binary over the console, stops the streamer, runs one case at a time and checks after each that a fresh `FrameSource_EnableChn` works, frames flow and dmesg has no oops. QEMU proves return codes, Get/Set round trips, crashes and that the frame flow survives; it cannot prove picture effects (the camera does, and only for cases that were QEMU-safe). Anything that crashes the guest or stops the frames in QEMU is a bug and never runs on a camera. A SoC without a camera (T30) gets evidence level `qemu`. Example of why: `IMP_ISP_Tuning_SetISPProcess(DISABLE)` (ISP bypass for the driver) wedged a T10 until reboot, so the case sends ENABLE only (`APITEST_PROCESS_BYPASS=1` runs the wedging value, QEMU only).

## Status checks and test pattern tools

`make status-check` validates `docs/status/*` (features, issues, soak, release rules), that the generated `FEATURE_MATRIX.md` is current and the apitest coverage; `make check` runs the host tests. The test pattern ([Test Pattern](Test-Pattern)) and the fallback frame (`tools/fbtest`, `tests/fallback`) have their own tools.

## Debug-only tools

- `OPENIMP_PROFILE=1` prints a periodic profile report (see [Environment Variables](Environment-Variables)).
- `t23tune` (T23): show and set max gain, IT max, DRC, defog, sinter, flip, max dgain from the shell.
- The T20 module exposes AE/AWB telemetry as read-only parameters (`t20_ae_last_*`, `t20_awb_last_*`).

## Rules

- No audio playback tests (speaker, echo cancellation) on shared test cameras without explicit agreement.
- Flash only complete OTA images.

## QEMU scene AE/AWB test (no camera)

`tools/qemu/gen_scenes.sh` makes short synthetic clips (static grey, brightness ramps, dark-to-bright step, warm-to-cool tint) that QEMU 0.7.14 plays as the video sensor input. `tools/qemu/scene_ae_test.sh <t31|t20|t20j> <clip|all>` boots the matching image, samples exposure, gains, ISP EV, white-balance gains, colour temperature and running mode from inside the guest, and `tools/qemu/ae_analyze.py` checks convergence time, steady state, overshoot, exposure direction against the scene and AWB direction under the tint (exit 1 on a failed check). Limit: QEMU turns exposure into picture brightness only for some sensor models (jxf22, gc2053, sc4236, os02g10, os08c10, cv2005), so with the other models (T31 sc2336, T20 jxf23) the AE loop stays open and only the exposure is judged. The test found that the T20 white balance never ran with the jxf22 IQ bin (#353, fixed).

## QEMU crash bench (no camera)

The `ingenic-txx` branch of [gtxaspec/qemu](https://github.com/gtxaspec/qemu) models T10, T20, T21, T23, T31, T40 and T41 (`-M ingenic-<soc>`). A camera flash image (a copy: QEMU writes the flash) boots unchanged, the sensor is a modelled device on the board's I2C bus, modules load and the streamer starts on all seven; the AVPU encoder runs on the host CPU. The ISP is a register-file model with synthetic colour-bar frames (no 3A statistics), so it is for oops, hang and reload tests, not for picture quality or timing. It found the T40 `rmmod` oops, the T40 ISR slot-index crash and the pending-interrupt storm on reload (T31/T23/T21). Details and the per-SoC table: `docs/QEMU_TESTING.md` in open-tx-isp.

