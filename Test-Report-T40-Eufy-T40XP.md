# Test report: T40 Eufy T40XP (sc830ai)

Public test report. All results are from the OpenIMP / open-tx-isp campaign, each line carries its source. State = merged `next`/`aperto` unless marked *pending*. Index: [Test Reports](Test-Reports). Rules: [Release Gates](Release-Gates).

## Hardware

- SoC T40XP, sensors sc830ai (4K at 20 fps used) and sc3338 (second sensor), Wi-Fi AIC8800D40, flash 32 MB, hardware watchdog, speaker and microphone yes. 1 device tested.

## Firmware

- Profile `eufy_t8416_t40xp_sc830_aic8800d40` (`configs/cameras-exp`), kernel 4.4.94 (merged).

## Stacks tested

OpenIMP + open-tx-isp (open stack, streamer timps) and the vendor libimp + vendor tx-isp module as reference (vendor reference loaded for the comparison only).

## Results

- Fair vendor-vs-open pass ([#84](https://github.com/Lu-Fi/openimp/issues/84), closed 2026-11-07) and further light-box runs 2026-11-12..18: [2026-11-15 5000 K](https://lu-fi.github.io/openimp/lightbox/eufy-t40xp-sc830ai-kajplats-2026-11-15-5000.html), [2026-11-15 3000 K](https://lu-fi.github.io/openimp/lightbox/eufy-t40xp-sc830ai-kajplats-2026-11-15-3000.html), [2026-11-18 5000 K](https://lu-fi.github.io/openimp/lightbox/eufy-t40xp-sc830ai-kajplats-2026-11-18-5000.html). These pre-date the gate counting (no gate verdict recorded). Vendor-equal picture, CPU 0.34 % vs 2.26 % ([Home](Home)).
- Fleet sampler 2026-11-20..28: 0 unplanned reboots, 0 oops (sampler data, no gate soak). No gate light-box run yet (`release.yaml`: T40 `null`).

## Issues (generated)

<!-- issues:begin -->
**Open**

| Issue | Title | Severity | State |
|---|---|---|---|
| [#1814](https://github.com/Lu-Fi/openimp/issues/1814) | [T40] QEMU 0.7.43: no ISP IRQs / frames after a runtime reload (T40 core IRQ reset model fix of #1134 missing) | medium | open |
| [#1800](https://github.com/Lu-Fi/openimp/issues/1800) | [T40] QEMU: kernel oops in IRQ context while insmod of tx_isp_t40 after rmmod (BadVA 0x40028, intermittent) | critical | open |
| [#1787](https://github.com/Lu-Fi/openimp/issues/1787) | [T40] isp_core_tunning_open: stock refuses a second / early open with -1, ours returns 0 (kept, beyond vendor) | low | fix pending merge |
| [#1785](https://github.com/Lu-Fi/openimp/issues/1785) | [T40] lifted tisp_s_statis_config_attr builds the AF block at 4x offsets: kernel stack overwrite on SetStatisConfig with AF on | high | fix pending merge |
| [#1782](https://github.com/Lu-Fi/openimp/issues/1782) | [T40] Tzn_Msca_Shd_osd returns with the MSCA spinlock held when the shadow DMA is busy (stock bug, beyond-vendor fix) | medium | fix pending merge |
| [#1780](https://github.com/Lu-Fi/openimp/issues/1780) | [T40] lifted tisp_bcsh_ct_interpolation: endless loop on CT level 2, blend rows at 4x index, signed blend (t40_csc_unsafe path) | medium | fix pending merge |
| [#1771](https://github.com/Lu-Fi/openimp/issues/1771) | [T40] tisp_data_info_get: AF statistics copy reads the kernel stack (stock bug kept by the lift), 5.4 KB stack frame, wrong return value | medium | open |
| [#1768](https://github.com/Lu-Fi/openimp/issues/1768) | [T40] tisp_mdns_start / tisp_mdns_reg_trig are empty stubs: MDNS start and trigger writes lost (readable module control #1728 exposes it) | medium | fix pending merge |
| [#1760](https://github.com/Lu-Fi/openimp/issues/1760) | [T40] lifted subdev_sensor_ops_set_input: select with an active sensor skips the stock early return / release, NULL arguments return 0 | medium | open |
| [#1758](https://github.com/Lu-Fi/openimp/issues/1758) | [T40/T41] x4 pointer slips at lifted sites: vb2 queue cancel on chan+176, reg_map_set, dn event regs (class #1752/#1753) | medium | open |
| [#1752](https://github.com/Lu-Fi/openimp/issues/1752) | T40: tx_isp_vin_probe initialises the VIN mutex and sensor list head outside the 352-byte VIN allocation (lift x4 pointer offsets: +1184 / +1104), real mutex left zeroed | high | open |
| [#1750](https://github.com/Lu-Fi/openimp/issues/1750) | T40: tisp_ae_sensor_inform calls isp_printf with one argument (format 'Long max isp dg %d' and value lost; stray format pointer when print_level = 0) | low | open |
| [#1747](https://github.com/Lu-Fi/openimp/issues/1747) | T40: tisp_ae_main_init logs 'AEEVLIST ... (not a kernel ptr)' for valid pointers on every ISP start (dangling else) plus AECHK bring-up lines | low | open |
| [#1741](https://github.com/Lu-Fi/openimp/issues/1741) | [T40] custom AE callback reaches the sensor but the ISP AE state (proc AeIntegrationTime/AeAGain) keeps the old values | - | open |
| [#1698](https://github.com/Lu-Fi/openimp/issues/1698) | [T40] tisp_ae_par_calc stores a kernel pointer in aeShowPar+532 instead of the EV-list index (lost delay slot in the lift) | low | open |
| [#1682](https://github.com/Lu-Fi/openimp/issues/1682) | [T41/T40/T30] lifted common exit returns 0 instead of the delay-slot v0 (-EINVAL) for NULL / ERR_PTR args (7 functions, like #1472) | medium | open |
| [#1666](https://github.com/Lu-Fi/openimp/issues/1666) | [T40] fs_core_ops_ioctl unwind on misc_register failure: channel 0 kept, wrong range, walks below the array (vendor behaviour, kept) | low | open |
| [#1656](https://github.com/Lu-Fi/openimp/issues/1656) | [T40] lifted tisp_csc_set_attr: wrong CSC 0xd010/0xd030 values, attribute copied over isp_memopt (t40_csc_unsafe path) | low | fix pending merge |
| [#1618](https://github.com/Lu-Fi/openimp/issues/1618) | [T40] Eufy: 1 of 66 snapshots black (mean Y 0.7) during the #1565 proof, not reproduced in the next 45 | low | open |
| [#1467](https://github.com/Lu-Fi/openimp/issues/1467) | [T23/T40/T41] vendor-live functions that are dead in our driver (possible missing features): tisp_core_switch_bin, JZ_Isp_Awb, tisp_ae_sec_*, tisp_awb_main_sel_en, tisp_adr_sec_init, tisp_gsm_sec_long_process_api, tisp_data_info_get | low | open |
| [#1310](https://github.com/Lu-Fi/openimp/issues/1310) | [T40] ingenic-sdk main t40/sc5336.c does not compile (video.max_fps / min_fps missing in the T40 header) | - | open |
| [#1290](https://github.com/Lu-Fi/openimp/issues/1290) | [T40] Eufy: first boot after a full OTA joins the fallback network (first scan misses the priority network) and never moves back | low | open |
| [#1245](https://github.com/Lu-Fi/openimp/issues/1245) | [T40/T41] sc5336 (T40) and sc5336p drivers: same unchecked 0x3040 read at stream on as #1195 | medium | open |
| [#458](https://github.com/Lu-Fi/openimp/issues/458) | Test pattern mode 5: colour at maximum gain (T41) and daylight checks (T40/T41) | - | open |

**Solved** (last 20 closed as completed)

| Issue | Title | Closed |
|---|---|---|
| [#1672](https://github.com/Lu-Fi/openimp/issues/1672) | [T40] host test framesource_wait_test 'stalled WaitFrame(20)' timing assert flaky under host load | 2026-12-22 |
| [#1431](https://github.com/Lu-Fi/openimp/issues/1431) | [T40] IMP_ISP_Bypass_Bind has no effect: set_fmt never sends PIPO (0x3000009), so bypass channels get no VIC MDMA frames | 2026-12-22 |
| [#1667](https://github.com/Lu-Fi/openimp/issues/1667) | [T40] frame timeStamp is the userspace dequeue time, vendor uses the DQBUF capture stamp (cross-SoC #1655) | 2026-12-22 |
| [#1619](https://github.com/Lu-Fi/openimp/issues/1619) | [T40] lifted tisp_af_set_attr writes through a stray AF context pointer (SetStatisConfig with AF on) | 2026-12-21 |
| [#1407](https://github.com/Lu-Fi/openimp/issues/1407) | [T40/T41] lifted div/mflo and seh left as asm comments: quotient never computed (157 T40 sites, live tx_isp_vic_start / Tiziano_adr_fpga) | 2026-12-20 |
| [#1596](https://github.com/Lu-Fi/openimp/issues/1596) | [T40] tisp_wdr_main_process: auto oracle sees a $v1 return difference (vendor 10660, ours 0) once it no longer times out | 2026-12-20 |
| [#1518](https://github.com/Lu-Fi/openimp/issues/1518) | [T40] isp_main_pre_frame_dequeue sleeps without a timeout: private_schedule_hrtimeout wrapper drops its arguments, ktime split wrong | 2026-12-18 |
| [#1484](https://github.com/Lu-Fi/openimp/issues/1484) | [T40] regtrace flight recorder writes via KSEG1 on every IRQ/ioctl by default (panic_dump_enable=1) | 2026-12-15 |
| [#1437](https://github.com/Lu-Fi/openimp/issues/1437) | [T40] IMP_ISP_DelSensor does not send RELEASE_SENSOR (0x80645406) like the vendor libimp | 2026-12-14 |
| [#1430](https://github.com/Lu-Fi/openimp/issues/1430) | [T40] sensor i2c client lives for the whole module load: a different sensor after a sensor release reuses the old client (vendor unregisters it) | 2026-12-14 |
| [#1419](https://github.com/Lu-Fi/openimp/issues/1419) | [T40] lifted tisp_bcsh_Tccm_RGBYUV overruns its stack (arrays as scalars), unsigned < 0 tests, missing 5th argument | 2026-12-13 |
| [#1418](https://github.com/Lu-Fi/openimp/issues/1418) | [T40/T41] 16 live lifted functions lost a jr.hb tail call (falls through into the next block) | 2026-12-13 |
| [#1409](https://github.com/Lu-Fi/openimp/issues/1409) | [T40] SetModule_Ratio DPC entry and SetFixedContraster are cached/no-op (tisp_s_dpc_ratio, tisp_bcsh_set_mjpeg_contrast not wired) | 2026-12-13 |
| [#1408](https://github.com/Lu-Fi/openimp/issues/1408) | [T40] sensor flip modes 4..6 do not mirror the LSC mesh: tisp_lsc_hvflip lost its tail call, tisp_lsc_mirror_flip removed | 2026-12-13 |
| [#1384](https://github.com/Lu-Fi/openimp/issues/1384) | [T40] feature catalogue: 70 lifted vendor steps whose vendor caller is live in ours but that no build of ours reaches (class b, possible gaps) | 2026-12-13 |
| [#1368](https://github.com/Lu-Fi/openimp/issues/1368) | [T40] gamma strength transform: lift lost the negu step, reads the curve one entry ahead | 2026-12-13 |
| [#1392](https://github.com/Lu-Fi/openimp/issues/1392) | [T40] tiziano_adr_ev_func differs from the vendor on one oracle input (oob_1375 oracle, small --n) | 2026-12-13 |
| [#1390](https://github.com/Lu-Fi/openimp/issues/1390) | [T40] lifted tx_isp_core_ops_g_ctrl: AE statistics vmalloc without size, getter results ignored, CCM isra gets the user pointer | 2026-12-13 |
| [#1388](https://github.com/Lu-Fi/openimp/issues/1388) | [T40] lifted tx_isp_core_ops_s_ctrl: byte controls store through an uninitialised pointer, 0x18000077 runs autozoom, hvflip/fps/error returns differ from the vendor | 2026-12-12 |
| [#1387](https://github.com/Lu-Fi/openimp/issues/1387) | [T40] lifted BCSH TransitParam helpers not vendor-equal: RGB2YUV stack overwrite, RGBYUV sign/magnitude, StrenCal term lost (t40_csc_unsafe path) | 2026-12-12 |

Plus 36 open cross-SoC / long-term issues that are not listed per page.
Full list on GitHub: [T40](https://github.com/Lu-Fi/openimp/issues?q=is%3Aissue+label%3Asoc%3AT40).

Generated 2026-12-23 from GitHub labels.
<!-- issues:end -->

## OIMP Plus (generated)

<!-- plus:begin -->
| Feature | What it does | On this SoC | Default | Proof |
|---|---|---|---|---|
| oimp_ae_plus | faster, overshoot-free auto exposure | kernel: `ae_speed` | 0 | not yet measured in the box |
| oimp_awb_plus | gray-world / hold-last fallback, EV blend, saturation weighting, recover | no | - | - |
| oimp_gamma_plus | brightness-dependent gamma strength (EV knots) | no | - | - |
| oimp_flicker_plus | mains-flicker detector, optional automatic anti-flicker | no | - | - |
| oimp_dn_plus | visible-light figure for the day/night decision (observer only) | kernel: `dn_vis` | 0 | not yet measured in the box |
| oimp_mix_plus | blends several illuminants in a mixed-light scene | no | - | - |

Availability is read from the open-tx-isp driver code (`git grep` on `next`), so a switch is listed only when this SoC's driver has it. Default 0 / off = vendor behaviour unless shown; every switch can be set back at runtime (sysfs). Features without a Plus ON vs OFF box phase are not listed as wins. Source: open-tx-isp `docs/BEYOND_VENDOR.md`, OpenIMP light-box reports.

Generated 2026-12-21 from the OIMP Plus feature table.
<!-- plus:end -->

## Adaptations made

- RMII MAC node disabled in the device tree ([`ed3efe48e`](https://github.com/Lu-Fi/thingino-firmware/commit/ed3efe48e), [`8cbbe420b`](https://github.com/Lu-Fi/thingino-firmware/commit/8cbbe420b), [#242](https://github.com/Lu-Fi/openimp/issues/242)), merged. Why: gpio redefinition dump_stack at boot.
- Capture from MICL, `mono_channel=1` ([`5240763ea`](https://github.com/Lu-Fi/thingino-firmware/commit/5240763ea)), merged. Why: microphone is on the left channel.
- Card-detect and reset button from a camera dtsi, speaker GPIO 63 ([`370b91f9a`](https://github.com/Lu-Fi/thingino-firmware/commit/370b91f9a)), merged. Why: speaker output.
- Kernel rmem flush ioctl range/direction check ([`acd5936b1`](https://github.com/Lu-Fi/thingino-firmware/commit/acd5936b1)), merged. Why: bad user address oops.
- Known hazard: the uImage must fit the 1600k kernel partition (the build only warns); a flash with an overflowing image bricked a device once; USB cloner recovery. Plain `reboot` can fail, `sysrq-b` is used.

## Not tested

- T40 gate light-box run, 72 h gate soak, sc3338 sensor on the open driver.

**Date of the evidence:** 2026-11-07..2026-11-28
