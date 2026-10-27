# Troubleshooting

Collect first: `dmesg`, the application log (OpenIMP prints to stderr, optionally to syslog with `OPENIMP_LOG_SYSLOG=1`), `cat /proc/meminfo`, `lsmod`.

| Symptom / log line | Meaning | What to do |
|---|---|---|
| `Helix run failed errno=5` / `vpu error status=100` (T23) | The Helix encoder reported an error for one picture. Earlier builds lost a few pictures per hour; that cause (a residual Helix interrupt, status 0x100 after a finished job, treated as an error by the bounded-wait kernel patch) is fixed in the kernel (patch in the thingino `aperto` VPU series, merged upstream). A rare single error (errno 5) is still open: one frame is lost, the stream continues. | Harmless if rare. After 3 consecutive failed pictures (T20/T21/T30 path) the encoder is re-created; after 2 fruitless re-creates the channel stops. Report frequency and stream set. |
| `rmem peak ...` lines | Reserved video memory usage (peak vs total). | Information. See [Memory](Memory). |
| `raise rmem by at least M KB (suggest rmem=<n>M)` | Allocation failed, rmem too small. | Raise rmem or reduce streams. |
| `set ispmem >= N KB` | Driver switched temper/WDR off for lack of ispmem. | Raise ispmem or accept. |
| `no N KiB MMAP frame pool ... USERPTR only` | Optional V4L2 MMAP pool could not be allocated. | Normal with OpenIMP. The pool is off by default (`isp_mmap_pool_kb=0`) since 2026-10-04, so the line only appears if a non-zero pool was set explicitly. |
| `isp-guard: ... open ISP stack not loaded this boot` | The boot guard suppressed the ISP and sensor modules and the application. Reason follows (`isp_open=off/manual`, guard tripped, previous boot did not stay up 300 s). | `S10isp-guard status`, find the crash cause, then `S10isp-guard clear` and reboot. See [Installing and Switching](Installing-and-Switching). |
| `isp-guard: stable after Ns, pending mark cleared` | Normal. | - |
| The camera boot-loops with the open stack | Driver or sensor module crashes early. | Break the loop with `isp_open=manual`/`off` from U-Boot, read `dmesg`. |
| U-Boot environment `Bad CRC` on T41 | The environment is stored with a 64 KiB size but tools used 32 KiB (or the reverse), so U-Boot ignores the stored environment and falls back to defaults (for example `rmem=30M`). | Make `/etc/fw_env.config` use 64 KiB for the T41 environment. A guarded `fw_setenv` refuses to write when the CRC is bad. Do not write over a bad environment. The 64 KiB `fw_env.config` and the CRC guard (pull request 1738) were not merged upstream (closed), so they are not in thingino `aperto`; apply the same change in your own tree. The optional boot guard package is merged in `aperto` (pull request 1749). |
| OOM kill or watchdog reset with several streams | rmem plus ispmem leave too little for Linux. | Reduce rmem to the measured peak plus headroom; fewer parallel streams. |
| `insmod` of the ISP module oopses after a previous `rmmod` | A leftover from an older module (T41 `fs_remove` bug, fixed). | Boot without the old module (`isp_open=manual`), load the fixed build once. |
| `rmmod` of the sensor module is refused while streaming | Intended: the sensor module is pinned while the ISP is open. | Stop the application first. |
| `AddSensor` returns EBUSY after an OOM kill (T41) | The sensor stays registered until reboot (vendor behaviour). | Reboot. A driver fix was not yet usable at the time of writing. |
| `CreateChn(PT_H265)` returns -1 | SoC has no HEVC hardware. | Use H.264. |
| IVS channel create returns EBUSY | Another consumer owns the channel. | Do not retry blindly. |
| Kernel WARN `Data will not fit into plane` (T10) | Seen in the frame-source tick, no oops. | Report; not fatal. |
| A QBUF is rejected | Buffer outside the rmem window (`qbuf_guard`). | Check the `rmem` command line; `qbuf_guard=0` only as a debug step. |
| Image has a colour cast after stream restart (T23, older builds) | White balance reset on every stream start. | Fixed in current builds; update. |
| `no sensor signal for 2000 ms (error 67)` (T40/T41) | The fallback frame started: the sensor delivered no frame for 2 s while a consumer waited, and OpenIMP now sends a synthetic picture (black band "NO SENSOR SIGNAL", frame counter, blinking square) so the streams stay up. It switches back by itself when real frames return. | Check sensor cable, sensor module and `dmesg` (ISP interrupts, sensor I2C). `OPENIMP_FALLBACK_FRAME=0` turns the feature off (the vendor behaviour: no frames); dwell time `OPENIMP_FALLBACK_TIMEOUT_MS`. |
| `dropped stale capture buffers` (T40/T41) | Normal: the stream was kept alive with no consumer, and the first snapshot after the pause skipped capture buffers older than max(300 ms, 6 frame intervals) so it shows the current scene. | Information. An older libimp returns a picture as old as the pause. |
| T40: AE, AWB or day/night freeze while the FrameSource is open but no client pulls frames | All capture buffers were full and the frame 3A had nothing to meter (old libimp or `OPENIMP_3A_FEED=0`). | Use a libimp of 2026-10-26 or later (the idle 3A channel is fed by default, `OPENIMP_3A_FEED`); on the driver side AE also runs with a sub-stream-only consumer. |
| `IMP_ISP_SetISPBypass` / `IMP_ISP_Tuning_SetISPProcess(DISABLE)` wedges the frame flow or has no picture effect | DISABLE of the ISP process is an ISP bypass for the open driver; on T10 it wedged the camera until reboot (found by the device test app and QEMU), on T31/T20 it stops frames in QEMU. On T21 OpenIMP treats DISABLE of an already-disabled bypass as a no-op returning 0 (the vendor library would destroy the link graph and fail). On T41 the ioctl is served but a bypass of 1 does not change the picture yet. | Keep the ISP in full processing (ENABLE); do not call DISABLE on a production camera. Open issues: 119, 126, 106. |
| `IMP_ISP_Tuning_SetISPCustomMode(DISABLE)` returns -1 (T31) / `GetISPCustomMode` returns 0xffffffff (T23) | Older drivers: no custom bin (`/etc/sensor/<sensor>-cust-t31.bin`) loaded. Current `next`: DISABLE without a custom bank is a no-op returning 0; ENABLE without a bank still fails. | Update the driver, or load a custom bin before ENABLE. |
| `IMP_ISP_AddSensor` fails (-1) after `IMP_ISP_SetDefaultBinPath` (T41) | Older libimp sent the 68-byte T40 record, or an older driver refused the ioctl. | Update both OpenIMP and open-tx-isp (paths up to 127 characters; a missing file fails `AddSensor`). |
| `IMP_ISP_Tuning_SetFaceAe` has no effect (T41) | The face AE meters the ROI-window statistics; the driver parameter `t41_ae_roi_stats` is 0 or `t41_vendor_ae` is 0. The vendor AE converges slowly (seconds). | Check `/sys/module/tx_isp_t41/parameters/t41_ae_roi_stats` and `t41_vendor_ae` (both 1 by default). |
| ISP-drawn OSD picture shows only blue/white parts (T41) | The bitmap bytes are B,G,R,A but the component order is BGRA: byte 0 is taken as alpha. | Use `IMP_ISP_ARGB_TYPE_ARGB` for such a bitmap. The hardware draws into the main stream (channel 0) only. |
| ISP-drawn OSD does not appear (T23) | Older driver: the pictures were stored but never written into the MSCA. | Update open-tx-isp (parameter `isp_osd=1`, default). |
| `IMP_ISP_Tuning_GetAeStatistics` returns -1 / EAGAIN (T40) | No statistics yet: the call is made before the first frame of the stream. | Retry after the first frames. |
| `IMP_Encoder_YuvEncode` returns -1 (T40/T41) | The access unit does not fit the output buffer (`outLen` on entry is the capacity), or the bit rate was given in bit/s instead of kbit/s (vendor `YuvInit` multiplies by 1000, so 512000 asks for 512 Mbit/s and the stream buffer allocation fails). | Set `outLen` to the buffer size; give `targetBitrate`/`maxBitrate` in kbit/s. |
| `FrameSource_GetFrame` returns 0x80012000 after 2 s (T41) | Frame depth N: N frames are held by the application and not released. | Release frames; with depth 0 the call returns 0 and leaves `*frame` untouched (vendor 1.2.5 semantics). |

## Telling kernel from userspace problems

Build once with `BR2_PACKAGE_THINGINO_ISP_OPEN_VENDOR_LIBIMP=y` (open driver, vendor libimp). If the problem stays, it is in the driver; if it disappears, look at OpenIMP. The reverse test is the vendor stack image.

## Reporting a problem

Open an issue at https://github.com/Lu-Fi/openimp/issues (userspace, encoder, integration) or https://github.com/Lu-Fi/open-tx-isp/issues (kernel driver, ISP, memory); when unsure, use openimp. Provide: SoC and sensor, image revisions of open-tx-isp and OpenIMP, `dmesg`, application log, stream set (resolutions, codecs), rmem/ispmem values and the rmem peak line. Do not post addresses, credentials or location names.
