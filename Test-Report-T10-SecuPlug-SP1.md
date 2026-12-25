# Test report: T10 SecuPlug SP1 (T10L, jxh42)

Public test report. All results are from the OpenIMP / open-tx-isp campaign, each line carries its source. State = merged `next`/`aperto` unless marked *pending*. Index: [Test Reports](Test-Reports). Rules: [Release Gates](Release-Gates).

## Hardware

- SoC T10 (T10L), sensor jxh42, Wi-Fi MT7601U (USB), flash 8 MB, PTZ yes (motor), IR-cut yes. Audio: not recorded here.

## Firmware

- Profile `secuplug_sp1_t10l_jxh42_mt7601`, kernel 3.10.14 (merged image); a kernel 7.4 variant is under test (*pending branches*, see adaptations).

## Stacks tested

OpenIMP + open-tx-isp (open stack, streamer timps) and the vendor libimp + vendor tx-isp module as reference (vendor reference loaded for the comparison only). Kernel 7.4 runs (2026-12-20, *pending branches*): all four combinations vendor libimp / OpenIMP x timps / raptor.

## Results

- Light box, open vs vendor, gate run 2026-11-24..26: 5000 K better 9 (1 beyond vendor) / equal 146 / worse 0, 3000 K better 10 / 1 / 141 / 0: [5000 K report](https://lu-fi.github.io/openimp/lightbox/secuplug-t10-jxh42-kajplats-gate-1125-2026-11-26-5000.html), [3000 K report](https://lu-fi.github.io/openimp/lightbox/secuplug-t10-jxh42-kajplats-gate-1125-2026-11-26-3000.html). Re-rated 2026-12-14: worse 2 (5000 K) / 1 (3000 K), mostly audio output gain / mute / volume rows, so the gate run is revoked ([#1465](https://github.com/Lu-Fi/openimp/issues/1465), `release.yaml`). Gate counts are better / (of which beyond vendor) / equal / worse against the vendor stack in the same box. On 2026-12-14 the reports were re-rated under stricter rules ([#1465](https://github.com/Lu-Fi/openimp/issues/1465)); the re-rated pages are linked where they differ.
- 72 h soak 2026-12-02..05 on the 3.10 image: 0 unplanned reboots, 0 oops (`docs/status/release.yaml`, `lightbox_soak`).
- Kernel 7.4 Wi-Fi, one device (MT7601U in-tree driver, light wpa_supplicant): with the warm-reset kernel fix ([#1608](https://github.com/Lu-Fi/openimp/issues/1608)) 4 full OTAs and 7 plain reboots came back by themselves (45-74 s); day/night and settings after reboot OK with all four stack/streamer combinations.
- Load comparison 2026-12-21 (newest open stack vs vendor, timps v1.15.0, 30 min per run on Wi-Fi: 2 RTSP clients on the main stream + 1 on the sub stream, a snapshot every 6 s, plus a second camera pulling both streams; audio/OSD off). Kernel 7.4 runs use the native 7.x port of the T10 driver ([#1616](https://github.com/Lu-Fi/openimp/issues/1616)):

| | 3.10 open | 3.10 vendor | 7.4 open | 7.4 vendor |
|---|---|---|---|---|
| main fps (2 clients) / kbit/s | 25.0 / 3112 | 25.0 / 3081 | 24.9 / 3084 | 25.0 / 3082 |
| sub fps / kbit/s | 25.0 / 566 | 25.0 / 556 | 25.0 / 569 | 25.0 / 541 |
| snapshots ok | 293/293 | 293/293 | 292/292 | 293/293 |
| timps queue overflows | 6 | 1 | 0 | 0 |
| CPU idle | 75 % | 63 % | 63 % | 63 % |
| oops | 0 | 0 | 0 | 0 |

  Open reaches 100 % (3.10) and 99.6 % (7.4) of the vendor main-stream rate under load. The main-stream collapse of the 2026-12-20 run ([#1611](https://github.com/Lu-Fi/openimp/issues/1611)) did not reproduce in any of the four runs; the earlier low rates were limited by the Wi-Fi uplink at that time, not by the stack.
- AP mode on 7.4 (2026-12-20/21, [#1609](https://github.com/Lu-Fi/openimp/issues/1609)): AP up in 1 s, held 155 s, beacon seen at -30 dBm by a second camera, station mode back about 11 s after the AP stops, 0 oops. Thingino branch rebased on upstream master: full OTA back alone, 5 plain reboots back alone (47-50 s), both streams 23.7 / 24.7 fps over 5 min.

## Issues (generated)

<!-- issues:begin -->
**Open**

| Issue | Title | Severity | State |
|---|---|---|---|
| [#2254](https://github.com/Lu-Fi/openimp/issues/2254) | T10/T20/T30 H.264: vendor SPS has max_num_ref_frames 0 for a GOP of 1 | low | open |
| [#2253](https://github.com/Lu-Fi/openimp/issues/2253) | T10/T20/T30 H.264: SPS gaps_in_frame_num_value_allowed_flag must be 1 in every SPS (vendor) | low | open |
| [#2252](https://github.com/Lu-Fi/openimp/issues/2252) | T10/T20/T30 H.264: SPS max_num_ref_frames drops to 1 on every SPS rebuild (vendor: from maxHSkipType) | medium | open |
| [#2241](https://github.com/Lu-Fi/openimp/issues/2241) | [T10/T20/T30] ISP tuning caches (DRC, Temper, WDR) survive Disable/EnableTuning: a Set with the old value is dropped (I-19) | medium | open |
| [#2231](https://github.com/Lu-Fi/openimp/issues/2231) | [T10/T20] 3.10 dma-buf release: module_put as the last call leaves a return in unloaded text (document) | low | fix pending merge |
| [#2230](https://github.com/Lu-Fi/openimp/issues/2230) | [T10/T20] channel stream-on not under core->stop_lock: races the core stream-off of the same channel (vendor-equal) | low | fix pending merge |
| [#2229](https://github.com/Lu-Fi/openimp/issues/2229) | [T10/T20] 7.x frame queue flags TIMESTAMP_MONOTONIC while the stamps are CLOCK_MONOTONIC_RAW (stock-equal, document) | low | fix pending merge |
| [#2142](https://github.com/Lu-Fi/openimp/issues/2142) | [T10] kernel 3.10.14 soc-t10 cgu_set_parent ORs the inverted parent selector (cgu /= ~(i << 30)) and never updates clk->parent | medium | open |
| [#1965](https://github.com/Lu-Fi/openimp/issues/1965) | [T10/T20] kernel 3.10.14 config: ~410 KiB RAM (log ring, JFFS2 window), debug options only in diag builds, T10 bit-banged sensor I2C | low | open |
| [#1964](https://github.com/Lu-Fi/openimp/issues/1964) | [T10/T20] stability: bound the two endless register polls and replace BUG() / divide traps in frame paths (vendor-equal hazards) | low | open |
| [#1963](https://github.com/Lu-Fi/openimp/issues/1963) | [T10/T20] performance: measure and cut per-frame / IRQ cost (whole-frame cache sync per QBUF, DIS grid copy with DIS off, day/night switch with IRQs off) | low | open |
| [#1962](https://github.com/Lu-Fi/openimp/issues/1962) | [T10/T20] tests: per-function branch coverage of the vdiff replay (scenario proof = called once; review found 5 deviations in untaken branches) | low | open |
| [#1961](https://github.com/Lu-Fi/openimp/issues/1961) | [T10/T20] kernel 3.10.14: remaining soc_vpu / jz_nvpu / jz_ipu error-path defects (FLUSH_CACHE unchecked, CLOSE power-down race, lost free-list token, interruptible IPU waits); no lastpanic hook on T10 | low | open |
| [#1960](https://github.com/Lu-Fi/openimp/issues/1960) | [T10/T20] videobuf: MMAP pool never reuses holes (comment says it does); 3.10 dma-buf export without module owner (fd may outlive rmmod) | low | open |
| [#1959](https://github.com/Lu-Fi/openimp/issues/1959) | [T10/T20] hardening batch 2: S_CROP overflow, pipeline rollback reads subdevs[4], CSI copy without the #1098 fixes, kernel pointer in fmt.pix.priv, ext-memory / i2c write bounds | low | open |
| [#1958](https://github.com/Lu-Fi/openimp/issues/1958) | [T10/T20] bring-up switches writable in the ISR / FSM path, 57 dead lifted functions, 940 lines under #if 0, stale comments, Kbuild per-file flags without effect on 7.x | low | open |
| [#1957](https://github.com/Lu-Fi/openimp/issues/1957) | [T10/T20] firmware unit: 9 small deviations from the stock ko in branches the vdiff replay never takes (misaligned register write, masked sequence >= 5 bytes, iridix 32-bit LUT, NR rows, sensor FSM event 11 / flag) | low | open |
| [#1956](https://github.com/Lu-Fi/openimp/issues/1956) | [T10/T20] IQ bin validator: night table header unchecked, 32-bit size product wraps on the target (host test is 64 bit); contrast curve and AE_BALANCED read past their tables | low | open |
| [#1953](https://github.com/Lu-Fi/openimp/issues/1953) | [T10/T20] sensor fps path: 32-bit VTS overflow for fractional rates (30000/1001), 7.x bridge rounds the fps word, probe error paths unbalanced | low | open |
| [#1951](https://github.com/Lu-Fi/openimp/issues/1951) | [T10/T20] rmmod after a failed stream-off leaves the firmware kthread running on freed state; stale static ispcore after re-probe (3.10); semaphore leak per reload | medium | open |
| [#1950](https://github.com/Lu-Fi/openimp/issues/1950) | [T10/T20] video-in: G_INPUT without an active sensor oopses (NULL vi->active), list walks read past the list head, S_INPUT error labels swapped | medium | open |
| [#1947](https://github.com/Lu-Fi/openimp/issues/1947) | [T20 7.x] soc-vpu-t20 on kernel 7.x is the unpatched vendor driver: signal spin in vpu_wait_complete, double free-list add, user kernel pointers, raw register window (3.10 fixes 0097-0104 missing) | high | open |
| [#1610](https://github.com/Lu-Fi/openimp/issues/1610) | [T10] vendor+raptor on 7.4: speaker crackles while AO is enabled and idle | medium | open |
| [#1609](https://github.com/Lu-Fi/openimp/issues/1609) | [T10 7.4] mt7601u in-tree driver is STA-only: no setup portal / Wi-Fi AP on MT7601U boards | low | open |
| [#1608](https://github.com/Lu-Fi/openimp/issues/1608) | [T10 7.4] cam did not come back after the full OTA reboot; a power cycle booted it fine | medium | open |
| [#1607](https://github.com/Lu-Fi/openimp/issues/1607) | [T10 7.4] wlan.mac from thingino.user.json is not applied: mt7601u keeps the env MAC, DHCP gives another IP | medium | open |
| [#1606](https://github.com/Lu-Fi/openimp/issues/1606) | [T10 7.4] QEMU boot of the .31 WLAN image: missing lib-log/log/play in init scripts, agent listener, timps daynight/EnableChn errors | low | open |

**Solved** (last 20 closed as completed)

| Issue | Title | Closed |
|---|---|---|
| [#1955](https://github.com/Lu-Fi/openimp/issues/1955) | [T10/T20] undocumented deviations from the stock driver: compact AWB default, tuning ioctl changes (WaitFrameDone ms, errno), capture path (sizeimage, dmabuf, qbuf_guard, MMAP pool): BEYOND_VENDOR rows missing | 2026-12-25 |
| [#1954](https://github.com/Lu-Fi/openimp/issues/1954) | [T10/T20] compact AWB colour-temperature lookup t20_awb_ct_update does not clamp to the mesh axes (vendor AWB_mesh 0x2ba04.. clamps): garbage CT outside the axes | 2026-12-25 |
| [#1952](https://github.com/Lu-Fi/openimp/issues/1952) | [T10/T20] SetSensorFPS with a zero low word (e.g. den 0x10000) divides by zero in the sensor driver: kernel oops, no check in apical_isp_fps_s_control | 2026-12-25 |
| [#1949](https://github.com/Lu-Fi/openimp/issues/1949) | [T10/T20] isp_core_frame_channel_streamoff is check-then-act: two stoppers decrement chan_state twice (sleeping wait widened the vendor window) | 2026-12-25 |
| [#1948](https://github.com/Lu-Fi/openimp/issues/1948) | [T10/T20] AE/AWB ROI rejected when the left edge is >= 128/255: ae_roi.part.1 / awb_roi.part.2 shift signed (vendor srl 0x187c4 / 0x18a54) | 2026-12-25 |
| [#1617](https://github.com/Lu-Fi/openimp/issues/1617) | [T10/T20/T21/T32] open ch0 RTSP frame rate 6-17 % below the vendor under 3-client load (light-box stab rows, re-rated by #1615) | 2026-12-22 |
| [#1611](https://github.com/Lu-Fi/openimp/issues/1611) | [T10 7.4] timps RTSP ch0 collapses over Wi-Fi: send-queue overflow -> forced IDR loop, client dropped after 150-170 s | 2026-12-22 |
| [#1622](https://github.com/Lu-Fi/openimp/issues/1622) | [T10 7.4] rmmod tx_isp_t10 oopses in device_link_wq while the DT sensor client jxh42 is bound | 2026-12-21 |
| [#1616](https://github.com/Lu-Fi/openimp/issues/1616) | [T10 7.x] T10 kernel-7 build only works on the old open-tx-isp pin 18601ae: next HEAD has T20 7.x native, T10 not, the t10-7.x/t20-7.x patches no longer apply | 2026-12-21 |
| [#1603](https://github.com/Lu-Fi/openimp/issues/1603) | [T10/T20] tx_isp_t20_firmware.c: two -Wreturn-type errors hidden by -w (lines 14107, 14497) | 2026-12-20 |
| [#1583](https://github.com/Lu-Fi/openimp/issues/1583) | [T10/T20] firmware prints T20FW mesh_reload/switch_wdr traces at KERN_INFO on every stream start | 2026-12-20 |
| [#1578](https://github.com/Lu-Fi/openimp/issues/1578) | T20/T10 7.4 open bridge: analogue gain stuck at 1x (gain code passed to Q10 control) | 2026-12-19 |
| [#1450](https://github.com/Lu-Fi/openimp/issues/1450) | [T10/T20] oracle-nightly re-runs all 115 binoracle blocks every night: no per-block cache | 2026-12-14 |
| [#1353](https://github.com/Lu-Fi/openimp/issues/1353) | [OIMP Plus] flicker_plus detector compared frames ~1 s apart: blind to 100/120 Hz bands at integer fps | 2026-12-12 |
| [#820](https://github.com/Lu-Fi/openimp/issues/820) | [T10] Light-box gate: AWB auto at 5000 K settles in 36 s vs vendor 17 s | 2026-12-05 |
| [#819](https://github.com/Lu-Fi/openimp/issues/819) | [T10] Light-box gate: AE compensation settle slower than vendor (comp 40/160/200: 12-19 s vs 9-12 s) | 2026-12-05 |
| [#1073](https://github.com/Lu-Fi/openimp/issues/1073) | [T10/T20] open-tx-isp next: external/ingenic-sdk submodule committed as an absolute-path symlink (844b702b2) | 2026-11-30 |
| [#962](https://github.com/Lu-Fi/openimp/issues/962) | [T10/T20] encoder rate drop: vendor uses the sensor rate carried on the frame (frame-count mask), OpenIMP paces by wall clock (cross-SoC of #921) | 2026-11-28 |
| [#956](https://github.com/Lu-Fi/openimp/issues/956) | [T10/T20] STREAMOFF does not end a pending LISTEN_BUF wait (EncoderExit/DisableChn wait 0.5 s + 1 s) | 2026-11-27 |
| [#940](https://github.com/Lu-Fi/openimp/issues/940) | [T10] push model: gaps under a nice -20 burst are longer than the vendor's (lost frames per run 26 vs 19, gap count equal) | 2026-11-27 |

Plus 15 open cross-SoC / long-term issues that are not listed per page.
Full list on GitHub: [T10](https://github.com/Lu-Fi/openimp/issues?q=is%3Aissue+label%3Asoc%3AT10).

Generated 2026-12-25 from GitHub labels.
<!-- issues:end -->

## OIMP Plus (generated)

<!-- plus:begin -->
| Feature | What it does | On this SoC | Default | Proof |
|---|---|---|---|---|
| oimp_ae_plus | faster, overshoot-free auto exposure | kernel: `ae_speed` | 0 | not yet measured in the box |
| oimp_awb_plus | gray-world / hold-last fallback, EV blend, saturation weighting, recover | kernel: `awb_sat_weight`, `awb_gw_fallback`, `awb_hold_last` | 0 | not yet measured in the box |
| oimp_gamma_plus | brightness-dependent gamma strength (EV knots) | kernel: `gamma_ev_knot`, `gamma_ev_str` | off (identity) | not yet measured in the box |
| oimp_flicker_plus | mains-flicker detector, optional automatic anti-flicker | userspace (OpenIMP) | 0 | not yet measured in the box |
| oimp_dn_plus | visible-light figure for the day/night decision (observer only) | kernel: `dn_vis` | 0 | not yet measured in the box |
| oimp_mix_plus | blends several illuminants in a mixed-light scene | no | - | - |

Availability is read from the open-tx-isp driver code (`git grep` on `next`), so a switch is listed only when this SoC's driver has it. Default 0 / off = vendor behaviour unless shown; every switch can be set back at runtime (sysfs). Features without a Plus ON vs OFF box phase are not listed as wins. Source: open-tx-isp `docs/BEYOND_VENDOR.md`, OpenIMP light-box reports.

Generated 2026-12-21 from the OIMP Plus feature table.
<!-- plus:end -->

## Adaptations made

- S03mac keeps an already set `wlan.mac` ([#1607](https://github.com/Lu-Fi/openimp/issues/1607)): thingino [`b28f7290e`](https://github.com/Lu-Fi/thingino-firmware/commit/b28f7290e) *pending*. Why: Wi-Fi-only board has no `eth.mac`, so the first boot overwrote the configured MAC.
- timps main stream 1280x720 in the 7.4 profile ([`73e6f38a9`](https://github.com/Lu-Fi/thingino-firmware/commit/73e6f38a9), *pending*, [#1606](https://github.com/Lu-Fi/openimp/issues/1606)). Why: the sensor is 1280x720, a 1920x1080 request made EnableChn fail.
- In-tree `mt7601u` driver on kernel 7.x ([`faa9118c6`](https://github.com/Lu-Fi/thingino-firmware/commit/faa9118c6)) and the T10L 7.4 profile gets its MT7601U Wi-Fi back ([`4d466ed4f`](https://github.com/Lu-Fi/thingino-firmware/commit/4d466ed4f)), both *pending*. Why: out-of-tree driver does not build on 7.x.
- open-tx-isp T10 on kernel 7.x ([`388be7e79`](https://github.com/Lu-Fi/thingino-firmware/commit/388be7e79)), *pending*. Why: T10 ISP driver port to 7.x.
- mt7601u warm-reset kernel patch: reset the MCU and reload the firmware when the old firmware still runs ([`2f7930cef`](https://github.com/Lu-Fi/thingino-firmware/commit/2f7930cef), *pending*, [#1608](https://github.com/Lu-Fi/openimp/issues/1608)). Why: every warm reboot could leave the camera without Wi-Fi.
- mt7601u AP mode kernel patch for the setup portal ([#1609](https://github.com/Lu-Fi/openimp/issues/1609)), *pending*, device-proven.
- T10 driver native on kernel 7.x in open-tx-isp, same source as 3.10 ([#1616](https://github.com/Lu-Fi/openimp/issues/1616)); the 3.10 module stays byte-identical. Why: the 7.4 image no longer needs a patch set for the ISP driver.
- Light wpa_supplicant build used on the 7.4 image (1010 KiB, SAE capable), upstream PR [themactep/thingino-firmware#2669](https://github.com/themactep/thingino-firmware/pull/2669); portal mode needs the AP patch ([#1609](https://github.com/Lu-Fi/openimp/issues/1609)).
- Profile SP1: flip in the sensor instead of the ISP ([`774d1c399`](https://github.com/Lu-Fi/thingino-firmware/commit/774d1c399)), measured motor speed and travel ([`bc8f2ab7f`](https://github.com/Lu-Fi/thingino-firmware/commit/bc8f2ab7f)), both merged.

## Not tested

- 7.4: audio (no tests without a per-test OK, [#1610](https://github.com/Lu-Fi/openimp/issues/1610)), SAE as a client (the access point offers WPA2 only), the setup portal itself (it plays sound prompts; AP mode was tested by hand).

**Date of the evidence:** 2026-11-24..26 (box), 2026-12-02..05 (soak), 2026-12-20 (7.4 Wi-Fi runs), 2026-12-21 (load comparison, AP mode)
