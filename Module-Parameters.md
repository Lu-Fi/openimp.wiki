# Module parameters (open-tx-isp)

Parameters are set on the module load line (thingino: `/etc/modules.d/*`, for example `tx-isp-t31 isp_clk=100000000`) or read at runtime from `/sys/module/<module>/parameters/` where the permission allows. Permission `0444` means read-only after load. Names, defaults and permissions below were checked by script against the `module_param*()` declarations of open-tx-isp `next` on 2026-11-14 (the page started at the RC1 tag, v2026.10.11-rc1); defaults are the initial values in the source, a thingino load line can override them. Permission `0` means the parameter is not visible in sysfs and can only be given on the load line.

Many diagnostic parameters exist per SoC (T23 regtrace `source_*`/`direct_*`, T40 `enable_*`, T41 `t41_*` telemetry). This page lists the ones that matter to users; the rest are bring-up switches and read-only statistics (do not change them in production). **Every parameter of every SoC with type, permission and default is on the generated page [Module Parameters: complete list](Module-Parameters-All).**

## Common to all SoCs

| Parameter | Type / perm | Default | Meaning |
|---|---|---|---|
| `isp_clk` | int, 0444 on T31, otherwise not in sysfs (perm 0) | T20: 90000000 (T10 builds from the T20 SDK sources); T21: 100000000; T23: 153000000; T30: 90000000; T31: 200000000; T40: 200000000; T41: 300000000 | ISP core clock in Hz. Leave at default unless a sensor mode needs more. |
| `print_level` | int, 0444 on T31, otherwise perm 0 | 1 (T21, T23, T30, T40, T41); `ISP_WARN_LEVEL` = 1 (T31) | ISP driver log verbosity. |
| `qbuf_guard` | bool, 0644 | 1 | Reject frame-channel QBUF buffers that lie outside the rmem window from the kernel command line. Protects against stray DMA. `0` disables the check (debug only). T20, T21, T23, T31, T41. |
| `isp_memopt` | int, read-only | 1 on T31 (since 2026-10-25) and T41, 0 on T23, T40 | ISP memory optimisation. T23, T31, T40, T41. |
| `direct_mode` | int, perm 0 | 0 | ISP direct mode. T23, T41. |

| `fcrop_upscale_pct` | uint, 0644 | T31: 100 since 2026-10-24 (0 before); T23: 0 | Front crop (`IMP_ISP_Tuning_SetFrontCrop`): percentage by which the geometry check tolerates an MSCA upscale (100 = up to 2.0x per axis, the maximum; larger values are clamped); 0 = no upscaling allowed, a window smaller than a running channel's scaler output is refused with -EINVAL. T23 and T31 only. Measured on T23: upscaling up to 2.0 works, at 2.2 the MSCA stalled briefly and the crop was dropped without a reboot; on the T31 2.0x is clean and larger values hang the MSCA (the default is now 100). **Also a runtime marker:** `/sys/module/tx_isp_t23/parameters/fcrop_upscale_pct` or `/sys/module/tx_isp_t31/parameters/fcrop_upscale_pct` exists only in drivers with the safe front-crop path, so an application can test for the file before offering front crop. |

## T10 / T20 (shared firmware generation)

| Parameter | Default | Meaning |
|---|---|---|
| `isp_mmap_pool_kb` | 0 | Size of the optional V4L2-MMAP frame pool (T10/T20) in KiB. OpenIMP uses USERPTR buffers from rmem and never needs it, so it is off; a V4L2 MMAP client gets -ENOMEM and one log line with the size to set (e.g. `set isp_mmap_pool_kb=8104`). Before 2026-10-04 the default was 8192 and cost 8 MB of lowmem. |
| `t20_simple_ae` | 0 | Load-time only (0444 since 2026-11-16, #627: a runtime change never unparked the firmware thread). Default 0 since 2026-11-17 (#609, #657): the exposure runs the recovered vendor AE graph as the vendor firmware; the firmware thread never parks. 1 = bounded histogram AE (compact AE) instead. |
| `t20_simple_awb` | 1 | Load-time only (0444 since 2026-11-16, #627). Bounded metering-feedback AWB instead of the OEM AWB state graph. |
| `t20_simple_awb_static_only` | 0 | Hold the four static WB gains of the active IQ file (AWB diagnostics). |
| `t20_simple_nr` | 1 | Gain-driven ISP denoise from the active IQ tables. |
| `t20_simple_sharpen` | 0 | Always apply gain-driven sharpening from the compact AE. |
| `t20_trace`, `t20_trace_events`, `t20_*_allow_mask`, `t20_frame_end_stage`, `t20_park_fw_after_first_pass` (load-time only, 0444, #627) | various | Firmware event tracing and IRQ/event gating (bring-up). |
| `t20_ae_last_*`, `t20_awb_last_*`, `t20_iridix_*` (0444) | - | Read-only controller telemetry (last mean, target, exposure, gains, colour temperature). Useful to watch AE/AWB convergence from the shell. |

T10/T20 in RC1: `/proc/jz/isp/isp-m0` ("MAX SENSOR analog gain") reports the analog gain the AE really reaches (the smaller of the sensor maximum and the `SetMaxAgain` ceiling, rounded to the sensor's gain table step); a day/night rule that waits for the cap depends on it. There is no parameter for it.

## T21

| Parameter | Default | Meaning |
|---|---|---|
| `ae_step_shift`, `ae_hold_pct` | - | Removed (they were no-ops once the stock AE ran); a T21 load line that still passes them is refused by a 3.10 kernel. |
| `adr_bypass` | 0 | Diagnostic: force the ADR bit in the top bypass register off. |
| `awb_lux_hyst` | 10 (percent) | AWB lux/low-light threshold hysteresis band; `0` = vendor behaviour. |
| `awb_ir_freeze` | 1 | Freeze AWB at night and restore the day gains on return to day; `0` = vendor behaviour. |
| `awb_gw_fallback` | 0 | **oimp_awb_plus** (see [OIMP Plus](OIMP-Plus)): on a failed CT detection 1 = gray world, 2 = hold last, 3 = both; 0 = vendor static point (#1133, beyond vendor, merged 2026-12-03; T31 box results on [OIMP Plus](OIMP-Plus)) (T31 (runtime, sysfs)) |
| `awb_ev_blend` | 0 | **oimp_awb_plus**: CT tables / CT prior blended over the EV like the T23 vendor (T23: mesh blend only); 0 = vendor hard switch (T31, T21, T23 (runtime, sysfs)) |
| `awb_sat_weight` | 0 | **oimp_awb_plus**: saturated zones weighed down, 1 = min/max, 2 = min/mean; 0 = vendor (T31, T21, T23 (runtime, sysfs)) |
| `awb_hold_last` | 0 | **oimp_awb_plus**: hold the last good point when no zone has mesh weight; 0 = vendor calibrated fallback point (T10, T20, T30 (runtime, sysfs)) |
| `ct_event_thresh` | 50 | Colour-temperature change (K) required before a CT event; reduces register writes. |
| `irqoff_stat`, `irqoff_max_us` | 0 | Debug: measure the longest IRQs-off time of the ISP event thread. |
| `free_watch` (0444) | - | Debug watch of freed buffers. |

## T23

Stock-like defaults of RC1 (they ran overnight plus many application restarts). Parameters with `0644` can be changed at run time under `/sys/module/tx_isp_t23/parameters/`. "debug" parameters exist for bisecting.

| Parameter | Default | Meaning |
|---|---|---|
| `chan_stop_keep_input` | 1 | Keep the input (CSI, sensor, VIC, TISP core) running after the last frame channel STREAMOFF while the ISP streams, as stock does. 0 stops the input with the last channel (debug; hangs together with `msca_fifo_rearm=1`) |
| `msca_keep_enabled` | 2 | STREAMOFF and the MSCA output enable bit: 0 clear, 1 keep when the input stops too, 2 always keep (stock style) |
| `msca_fifo_rearm` | 0 | 1 clears and refills a stopped channel's MSCA address FIFO at STREAMON (debug) |
| `msca_flip_skip_noop` | 1 | No MSCA update request for unchanged mirror/flip bits |
| `msca_restart_skip` | 1 | No MSCA reload on STREAMON of a still-enabled output with unchanged geometry |
| `msca_session_release` | 1 | An ISP STREAMON with the input stopped switches off MSCA outputs left enabled and clears their FIFOs |
| `msca_scratch` | 1 | STREAMOFF parks a kept MSCA output on a scratch area at the tail of the ISP buffer (900 KiB at 720p); QBUFs of a parked channel are held until STREAMON. Read-only counters `msca_scratch_*`. 0 = off (first thing to try if a stop/start hangs) |
| `chan_stop_drain` | 21 | STREAMOFF waits up to N x 10 ms until queued buffers have left the hardware; 0 = no wait |
| `qbuf_cache_inv` | 1 | QBUF invalidates the buffer's cache lines before the addresses reach the FIFO (as stock); 0 = off (debug) |
| `source_af` | 1 (0444) | AF statistics chain of the stock module (AF block, AF interrupt, the AF getters/setters); 0 = off. No measurable CPU or interrupt cost |
| `source_ae_oem` | 1 (0444) | `1` = AE lifted from the OEM module (emulator-identical, backlight compensation and highlight depress); `0` = substitute AE (needs module reload) |
| `ae_oem_debug` | 0 | Log exposure and gain changes of the lifted AE (0644) |
| `source_adr_oem` | 1 (0444) | Lifted vendor ADR |
| `isp_clka`, `isp_clk` | 416000000, 153000000 (load time) | ISP AXI and core clocks in Hz; they really reach the hardware (earlier builds read the wrong clock-table slot) |
| `fcrop_upscale_pct` | 0 | see "Common to all SoCs" |
| `crumbs`, `t23_runtime_trace` | 0 | hang analysis markers, informational logging |
| `isp_day_night_switch_drop_frame_num`, `isp_ch1_dequeue_delay_time`, `isp_ch0_pre_dequeue_*` | int | frame pacing around day/night switch and channel dequeue |
| `direct_mode`, `ivdc_threshold_line`, `ivdc_mem_line`, `isp_memopt` | int, 0444 | `direct_mode=1` sends FrameSource channel 0 through the IVDC block to the encoder like the vendor module (OpenIMP #767); the line values are the IVDC ring height and lead threshold of that mode. Since #770 the four have their own storage (read-only, load-time values), the lifted vendor code can no longer overwrite them |
| `sensor_mount_flip` | uint, 0444, default 0 | Flip the sensor driver applies itself at init (bit 0 horizontal, bit 1 vertical); `3` for the thingino sc2336 / sc2336p drivers with `shvflip=1`. The module XORs it into the flip it sends to the sensor (#787) |
| `ivdc_frames` | uint, 0444 | Counter: channel 0 frames completed at the ISP frame start in direct mode |
| `text_watch`, `enable_irqs_on_streamon`, `log_framechan_payloads`, `direct_*`, `source_*` | bool/uint | register-trace and bring-up switches |

## T30

`isp_clk`, `print_level`, `isp_m1_bufs`, `isp_m2_bufs` (number of buffers on channels 1 and 2), `simple_3a`, `simple_awb`, and geometry overrides (`ispw`, `isph`, `ispleft`, `isptop`, `ispcrop`, `ispcroptl`, `ispcropwh`, `ispscaler`, `ispscalerwh`). This is the complete list of the RC3 T30 driver (`v2026.11.07-rc3`). The T30 ISP bypass graph has no module parameter: the direct raw writer is always built in, and the library variable `OPENIMP_T30_BYPASS_GRAPH=1` enables the graph (default off; device-proven on the T30X, #218).

## T31

`fcrop_upscale_pct` (0644, default 100 = 2.0x on T31 since 2026-10-24) is described under "Common to all SoCs". RC1 front-crop rule: T31 digital zoom works only when every running channel has a scaler output no larger than the window; an unscaled main stream makes `SetFrontCrop` fail with -EINVAL.

| Parameter | Default | Meaning |
|---|---|---|
| `isp_ae_log` | 0 | AE logging. |
| `ae_freeze` | 0 | Freeze AE (debug). |
| `isp_bypass_all`, `isp_bypass_override`, `force_bypass_{adr,defog,dpc,gib,lsc,mdns}` | 0 | Bypass pipeline blocks for image-quality bisection. |
| `isp_bypass_graph` | 0 | T31: 1 enables the vendor ISP bypass graph (link config 1, raw frames from the VIC MDMA); used with `OPENIMP_T31_BYPASS_GRAPH` in the library. |
| `force_identity_ccm`, `force_ccm_*` | 0 | Force an identity or custom colour matrix. |
| `sensor_expo_catchups` | - | Sensor exposure catch-up behaviour. |
| `csi_dump_enable`, `csi_dump_interval_ms`, `t31_runtime_trace` | 0, 1000, 0 | CSI and runtime tracing (`csi_dump_interval_ms` is the dump period in ms). |

## T41

Build switches (not parameters): `TX_ISP_T41_BRINGUP_PARAMS` and `TX_ISP_T41_TMO_SELFTEST` default to `n` since 2026-10-24 (smaller module); the bring-up parameters and `t41_tmo_map_selftest` exist only in a build with `=y`.

Mostly read-only telemetry `t41_*` (AE/AWB/CCM/LSC/gamma states and error counters) plus bring-up switches (`t41_defer_*`, `t41_late_start_mask`, `t41_checkpoint_*`). Notable:

| Parameter | Default | Meaning |
|---|---|---|
| `t41_defog` | 1 (0444) | Translated defog chain (on by default since 2026-10-24, tables fixed); 0 disables it. |
| `t41_native_awb` | 1 (0444) | Use the privately owned, frame-driven calibrated AWB. |
| `t41_ae_flicker_frequency_hz`, `t41_ae_flicker_*_lines` | 60 Hz (0644, bring-up builds only) | Anti-flicker frequency and exposure line limits. |
| `t41_adr_bypass` | -1 (0444) | ADR bypass policy, boot-only diagnostic: -1 follows the calibration, 0 enables ADR, 1 bypasses it. |
| `isp_clk`, `isp_clka`, `isp_clks` | 300000000, 550000000, 550000000 (perm 0) | ISP, AXI and scaler clocks in Hz. |
| `t41_msca_flip_skip_noop` | 1 (0644) | Skip the MSCA update request when the flip bits are unchanged; 0 restores the stock request on every call. |
| `t41_msca_cfg_update` | **2** since 2026-10-13 (0644) | MSCA output geometry, ratios and input size are staged registers that only take effect after a latch request. 2 (default) latches with the output off (pairs with `t41_msca_stop_disable=1`): correct pictures; a channel 1 up to 1920x1080 ran clean with restart cycles (2026-10-19); larger is refused by the SET_FMT gate (`t41_msca_ch1_max_w` / `_h`, 0 = no limit). 1 latches after enable: correct pictures but the output-restart hang returns after a few restart cycles. 0 never latches, so every output keeps its reset geometry (the earlier flashed behaviour). |
| `t41_msca_stop_disable` | **1** since 2026-10-13 (0644) | 1 switches a stopped MSCA output off and waits for its frame to finish (stock behaviour); pairs with `t41_msca_cfg_update=2`. 0 keeps the output enabled with an empty address FIFO; with real scaling it hangs the T41 within a few restart cycles. |
| `t41_msca_ch1_max_w`, `t41_msca_ch1_max_h` | 1920, 1080 (0644) | Largest channel 1 size `SET_FMT` accepts with `t41_msca_cfg_update` >= 2; larger is refused with -EINVAL, 0 in either limit disables the gate. Counter `msca_fmt_refused`. |
| `t41_msca_live_max_w`, `t41_msca_live_max_h` | 1920, 1080 (0644) | Largest output that AutoZoom, mask block and scaler level reprogram while streaming (needs `t41_msca_cfg_update=2`); larger requests are stored and applied at the next output start. Counters `msca_ctl_live`, `msca_ctl_deferred`, `msca_ctl_failed`. |
| `t41_msca_latch_timeout_ms` | 300 (0644) | Wait for the geometry latch. Read-only counters `msca_start_latches`, `msca_latch_timeouts`, `msca_live_disables`, `msca_latch_wait_max_us`. |
| `t41_af` | 0 (0444) | **Opt-in.** 1 turns the T41 AF statistics block on (zone grid, AF interrupt, `IMP_ISP_Tuning_GetAfStatistics` / `GetAFMetricesInfo`); 0 keeps the block off and both calls return EPERM. Counters `af_live`, `af_irqs`, `af_runs`, `af_bad_index` (0444). Device-tested 2026-11-01 (30 min, 180/180 reads, 6 reload cycles); stays off by default until a longer soak. |
| `t41_msca_frame_shadow_commit` | -1 (0644, bring-up builds only) | Negative emits the exact-stock empty MSCA shadow commit per frame. |
| `t41_stock_msca_unity_curve` | -1 (0644) | Negative commits the exact-stock ratio-specific MSCA curves through shadow RAM; positive restores the old power-on coefficients (A/B). |

A module-parameter heap overwrite on T41 occurs only across rmmod/insmod (not in 30 stop/start cycles without a reload). See the `driver/t41/README.md` of open-tx-isp for the full T41 notes.

## T40

Many `enable_*`, `ae_soft_*`, `awb_*`, `bcsh_*`, `ccm_*` parameters used while the userspace-driven AE/AWB is tuned; treat them as bring-up controls. Since 2026-10-24 the bring-up parameter set is a build switch (`TX_ISP_T40_BRINGUP_PARAMS`, default off, module 1557 -> 1445 KB). Parameters that stay:

| Parameter | Default | Meaning |
|---|---|---|
| `t40_dmsc_follow` | 1 | The demosaic block follows the night bank and total gain (night mid-tone lift like the vendor). |
| `bcsh_user_full` | T40 | 1 | CSC gamut 4 (user tables) and the BCSH user CCM copy the whole tables into both WDR halves (the vendor module copies only the first word of each). `0` = vendor behaviour. Host-tested, not yet run on a camera. |
| `t40_ev_follow` | 1 | The AE exposure value is fanned out to defog, ADR, CCM and BCSH like the OEM; 0 restores the frozen parameters (A/B). |
| `t40_clm` | T40 | 1 | CLM colour LUT (TOP bit 16) from the bank flag with the vendor colour-temperature follow-up; 0 = CLM bypassed. |
| `t40_force_bypass`, `t40_force_active` | T40 | 0x20000, 0x6020 (0644) | Bit masks over the TOP word: force a unit off (bypass bits forced set, default bit 17 = YSP, which stays off while it is unsafe; bits 14 / 18 = YDNS / SDNS) / on (default bits 5, 13 and 14) against the tuning bank flag; 0 = follow the bin. Since 2026-11-04 CDNS follows the bank flag like the vendor (no `enable_cdns` opt-in needed); bit 19 of these two overrides it. |
| `ae_speed` | T21, T23, T31, T40, T41 (runtime, sysfs) | 0; **T31: 1** since 2026-12-02 (#1104) | **oimp_ae_plus** (see [OIMP Plus](OIMP-Plus)): faster AE fall after a brightness rise (beyond the vendor, documented in Beyond-the-Vendor): 0 = bin values, 1 = T40-equal fall step set (T31 light-box run: fall 1.04 s vs vendor 3.34 s, 0 % overshoot), 2 = fast (on T31 without the rise flash, #1126), 3 = custom `ae_speed_dn/_dnk/_min/_boost/_hist`, 4 = latency-compensated law (T31; elsewhere = 1, #1158). Sets 1 / 2 / 4 clamp the step factor to 0.5..1.5 and set the rise words (#1155); T31 hunting guard (#1156). |
| `ae_speed_trips` | T31 (read only) | 0 | **oimp_ae_plus**: how often the hunting guard put sets 1 / 2 / 4 back to the vendor words (#1156). |
| `ae_flicker_detect` | T21, T23, T31 (runtime, sysfs) | 0 | **oimp_flicker_plus** (see [OIMP Plus](OIMP-Plus)): 1 = run the T41 vendor mains-flicker detector on the AE zone means (observer only, #1161). |
| `antiflicker_auto` | T21, T23, T31 (runtime, sysfs) | 0 | **oimp_flicker_plus**: 1 = antiflicker AUTO: with antiflicker 50 / 60 Hz on, the integration time may go below one flicker period while no flicker is detected (runs the detector). |
| `ae_flicker_thr` / `ae_flicker_tol` / `ae_flicker_n` / `ae_flicker_hist` | T21, T23, T31 | 20 / 30 / 14 / 5 | **oimp_flicker_plus** detector tuning (T41 vendor values; n 1..15, hist 2..10). |
| `antiflicker_auto_hold` | T21, T23, T31 | 1500 | **oimp_flicker_plus**: AE runs AUTO stays on the flicker grid after a detection. |
| `ae_flicker_state` / `ae_flicker_figure` / `ae_flicker_raised` | T21, T23, T31 (read only) | - | **oimp_flicker_plus**: flag (1 = flicker), last detector figure, times the flag rose. |
| `gamma_ev_knot` / `gamma_ev_str` | T21, T23, T31 (runtime, sysfs) | 50 .. 81940 / all 255 | **oimp_gamma_plus** (see [OIMP Plus](OIMP-Plus)): ten EV knots (integration lines x gain) and gamma strengths 0..255 (T41 vendor law, #1163); all 255 = vendor LUT. |
| `gamma_ev_fixed` | T21, T23, T31 | 0 | **oimp_gamma_plus**: 1 = a user gamma curve stopped the EV law; write 0 to resume. |
| `gamma_ev_strength` / `gamma_ev_now` / `gamma_ev_updates` | T21, T23, T31 (read only) | - | **oimp_gamma_plus**: strength in the registers, last EV, LUT rewrites. |
| `dn_vis` | T31 (runtime, sysfs) | 0 | **oimp_dn_plus** (see [OIMP Plus](OIMP-Plus)): 1 = compute the IR-corrected visible-light figure from the AWB zones (#1162; observer, decides nothing). Tuning `dn_vis_min_g` (4), `dn_vis_sat_g` (250), `dn_vis_ir_rg` / `dn_vis_ir_bg` (IR point, Q10, 0 = unset). |
| `dn_vis_figure` / `_spread` / `_offset` / `_rg` / `_bg` / `_zones` / `_frames` | T31 (read only) | - | **oimp_dn_plus**: figure = max(spread, offset), Q10; under IR alone near 0, visible light raises it. |
| `t40_adr_ev_shift` | 0 | Scales the EV fed to the ADR chain (diagnosis only). |
| `t40_c2_flip` | 0 | Sensor flip through the sensor register profile; off like the vendor, which ignores the sensor flip on the sc830ai. |
| `t40_csc_unsafe` | 0 | 1 re-enables the lifted 92-byte CSC path that overran a stack slot (do not use). |
| `t40_rmmod_skip_slake` | 0 (since #1128, 2026-12-02) | 0 = the stock slake runs on unload; 1 skips it (old behaviour). |
| `t40_c2_state` | read-only | State of the CCM/CSC/gamma/flip section. |

## Added or changed after RC1 (verified against the driver sources of `next`)

| Parameter | SoC | Default / perm | Meaning |
|---|---|---|---|
| `isp_memopt` | T31 | **1** since 2026-10-25 (0444) | Smaller ISP memory layout (MDNS allocation 0x2f8740, fits `rmem=22M`); `0` loads the larger OEM layout. The common table above still lists the other SoCs (T41 1, T23 and T40 0; permission 0, not in sysfs). T32: MDNS memory ratio in 1/1000. |
| `t23_isr_enable` | T23 | masks sources 12, 13, 16 (0644) | ISP core interrupt enable word (core register 0xb0). Default drops three sources that raised an interrupt of their own once per frame and were only acknowledged (78 to 45 IRQ/s at 15 fps). `0xffffffff` = stock; takes effect at once while streaming. |
| `t31_isr_enable` | T31 | masks source 16 (0644) | Same for T31 (105.6 to 90.6 IRQ/s at 30 fps); `0xffffffff` = stock. |
| `t41_isr_enable` | T41 | array of 4 words (0644) | ISP IRQ enable words 0x40020, 0x40060, 0x400a0, 0x400b0; default: all but AF bit 6, all, LSC/BCSH frame-down bits 4+20, 0x3f (stock: all, all, all, 0x3f). |
| `isp_osd` | T23 | 1 (0644) | Write the ISP-drawn OSD pictures into the MSCA every frame; `0` only stores the requests (switch the hardware drawing off). Read-only counters `osd_commits`, `osd_busy_skips`. |
| `mdns_ref_hold` | T23, T41 | 0 (0644) | Bit mask holding the 3D-denoise reference weights at maximum: bit 0 weights 0x799c/0x7a6c, bit 1 fake/mv weights, bit 2 ratio words. For a user of the reference plane (OpenIMP test pattern mode 5 on T23 sets 7 = bits 0 to 2, #340; on T41 only bit 0 exists: it holds the reference gate, weight limits, age weights and ramps at 0xff, #103). 0 = unchanged behaviour, no cost. |
| `t41_vendor_ae` | T41 | 1 (0444) | Run the translated vendor AE per frame; `0` = safe AE controller (then `GetAeStatistics` keeps the raw-histogram reply). |
| `t41_ae_roi_stats` | T41 | 1 (0644) | Copy the ROI-window AE statistics per frame; the face AE (`SetFaceAe`) meters them. `0` = the face AE has nothing to meter. |
| `t41_proc_watch` | T41 | 1 (0444) | Report-only watcher for `/proc/jz/isp` entries. |
| `t40_ae_af_enable` | T40 | 1 (0644) | Antiflicker (`SetAntiFlickerAttr`) reaches the frame AE: integration time in whole half mains periods. `0` = off. |
| `t40_ae_api` | T40 | read-only (0444) | Diagnostic: AE API state and statistics sources. |
| `t40_defog_dn_cache_reset`, `t40_defog_trans_reset_all`, `t40_defog_motion_var` | T40 | 1 (0644) | Defog fixes over the OEM: drop the air-light/transmission caches on a day/night refresh; drop all 256 (not 180) transmission entries on an EV/strength change; motion weighting from the 5x5 window variance. `0` = OEM-exact (bit-identical to the vendor chain). |
| `adr_forced_blocked` | T40 | 0444 | Diagnostic: ADR chain forced-blocked state. |
| `t40_dmsc_day_follow` | T40 | 1 (0644) | With `t40_dmsc_follow` the DMSC chain also runs in day mode (OEM behaviour). `0` = static day block. |
| `t31_awb_impl` | T31 | 2 | AWB colour-temperature detection: 0 reference C, 1 fast C, 2 MXU2 (after a load-time selftest, fast C otherwise); all bit-exact. |
| `t31_mxu2_cpm` | T31 | 0444 | Information only: CPM 0x10000034 read by the selftest (not an MXU2 gate). |
| `fcrop_upscale_pct` | T23, T31 | T31 100, T23 0 (0644) | Front-crop upscale tolerance, clamped to 100 (2.0x per axis); larger windows are refused with `-EINVAL`. |
| `t40_ae_target_oem` | T40 | 1 (0644) | AE target over the bank EV nodes and the OEM zone / band / highlight metering, also the AeTargetComp scaling of the fallback path (#84, #232); `0` = the old fixed output-Y target 122. |
| `t40_ae_stats_src` | T40 | 0 (0644) | AE statistics source: 0 = the hardware AE zone statistics and RAW histogram while their interrupts run, else the sampled frame; 1 hardware; 2 frame grid. The frame AE meters the hardware statistics like the OEM since 2026-11-07 (#232); `t40_ae_api` line `oem` shows `hw=1`. |
| `t40_ae_hi_thr` | T40 | 0 (0644) | Bright band threshold of the OEM metering; 0 = the bank value (230 on the T40 bins). |
| `t40_ae_af_night_bin` | T40 | 1 (0644) | At night the frame AE uses the night bank's antiflicker words (sc830ai: off) unless `SetAntiFlickerAttr` came in night mode; `0` = the day setting at night. |
| `t40_ae_split_legacy` | T40 | 0 (0644) | `1` = the pre-#84 exposure split (IT cap on the rung below max_it, no re-split); 0 = the OEM split (IT on the highest rung, analog gain before ISP dgain, #225). Counter `t40_ae_split_moves` (0444). |
| `t40_ae_fine_trim` | T40 | 1 (0644) | OEM fine convergence of the frame AE (#239): when the coarse stages cannot move and the integration time sits at its ceiling, the ISP digital gain is trimmed toward target/luma (at most 1.08x per sample) until the linear luma is within the OEM tolerance. `0` = the old behaviour (A/B). `t40_ae_fine_trims` (0444) counts the moves. |
| `t40_ae_trade_sensor_gain` | T40 | 1 (0644) | The antiflicker rung trade models the gain the sensor applies (cached `alloc_again` table); `0` = the GC4653 ladder (#219 C1). |
| `t40_gamma_ev` | T40 | 1 (0644) | OEM gamma EV follow-up from the bin strength nodes (#204); `0` = fixed bin curve. Read-only `t40_gamma_ev_str`, `t40_gamma_ev_writes`. A no-op on sc830ai; on 7 of 37 shipped T40 bins it changes the picture with the exposure (vendor behaviour). |
| `cdns_thresh` | T40 | **256** (was 65536; bring-up builds only, 0644) | Chroma NR repack threshold, now the OEM `gain_thres` (#213). |
| `source_awb_lum_th` | T23 | 1 (0644) | Rewrite the AWB luminance threshold (0xb038) from the AE mean on every AWB interrupt like stock (#231 L3); `0` = the fixed start value. Counters `awb_lum_th_runs`, `awb_lum_th_last` (0444). |
| `source_awb_hlil_interval` | T23 | 1 (0644) | Run the HLIL AWB on every N-th AWB statistics interrupt. Default 1 = every interrupt like stock (#233, 2026-11-11; first convergence 0.59 -> 0.35 s); 4 = the old cadence for A/B runs. |
| `t41_raw_ring` | T41 | 1 (0644) | Serve the RAW ring controls 0x80000a7 / 0x80000a8 (`IMP_ISP_RAW_RwControl`) and the RAW row control 0x80000a9 (`IMP_ISP_RAW_RowControl`, #1385); `0` answers -4090. Default 1 since 2026-11-11 (the reset after the first RDMA start was the RAW DMA frame-done handlers, fixed, #320). The VIC frame-done callback does not depend on it. A ring left enabled is stopped on release of the tuning fd. |
| `algo_get_wait` | T23 | 1 (0644) | Custom AE/AWB library statistics request (`IMP_ISP_SetAeAlgoFunc` / `SetAwbAlgoFunc`) waits up to 2 s for the next AE/AWB run instead of answering at once without data (stock behaviour, which makes the library thread spin at 100 % CPU). 0 = stock. Beyond vendor, user-approved. |
| `t40_defog_air_day` | T40 | 1 (0644) | Defog air light curve and output range always from the day bank, also in the night bank (the vendor keeps its day curve for values seen before the day-to-night switch). 0 = curve of the active bank. |
| `warn_stack` | T21 | 0 (0644) | `1` restores the vendor `dump_stack()` after every level >= 2 ISP message (extra: off by default). |
| `t20_trace`, `t10_runtime_trace` / `t20_runtime_trace`, `t20_trace_events` | T10, T20 | not built (since 2026-11-06) | Bring-up traces, only with `TX_ISP_TRACE=y`; the 3.10 kernel refuses an unknown parameter, so remove them from load scripts. |
| `t40_dn_keep_awb1` | T40 | **0** since 2026-11-13 (0644) | `0`: AWB1 (TOP bit 6) follows the bank like the vendor night bank (the new TOP word is written before the AWB refresh at the switch, #332); `1` keeps AWB1 at the day-bank state at night (the pre-#332 behaviour). |
| `t40_dn_top_first` | T40 | 1 (0644) | Vendor order at a day/night bank switch: TOP first, AWB refresh on the new word (#332); `0` = the pre-#332 order. |
| `t40_ae_irq_event` | T40 | 1 (0644) | The AE runs on the hardware statistics interrupt like the vendor (the histogram interrupt pushes event 1, the event thread runs the AE pass, one step per interrupt, also without a frame consumer; #82); `0` = the earlier path (AE pass and sensor write from the channel frame-done). Read-only counters `t40_ae_ev_pushes`, `t40_ae_ev_push_fail`, `t40_ae_ev_runs`. |
| `t40_ae_oem_step`, `t40_ae_every_frame` | T40 | 1, 1 (0644) | The frame AE takes the OEM exposure step (continuous analog gain from the sensor's own allocator, then ISP digital gain; #483) on every AE frame; `t40_ae_oem_step=0` = the old fixed gain-stage ladder, `t40_ae_every_frame=0` = a step on the 3-frame samples only. Counters `t40_ae_oem_steps`, `t40_ae_oem_allocs`, `t40_ae_only_runs`. |
| `t40_ae_dg_delay`, `t40_ae_sensor_fd`, `t40_ae_report_lag` | T40 | -1, 1, -1 (0644) | Loop-delay switches of the frame AE (#412, #474): ISP digital-gain write delay (-1 = like the OEM, from the bank depth; 0 = at once), when the sensor part of a step is written (1 = at the end of the AE pass that decided it, like the OEM frame-done worker, loop delay 3 AE frames; 2 = the older pending queue, loop delay 4; 0 = at once from the AE work, more overshoot), and the exposure that `isp-m0` / `GetExpr` report (-1 = the step decided bank depth + 1 AE frames ago like the OEM, 0 = the last decided step). Debug and A/B. |
| `t40_ae_isp_dgain_max_bin` | T40 | 1 (0644) | The ISP digital-gain ceiling of the AE comes from the live tuning bank (AE limit block, `tisp_ae_sensor_inform` "Long max isp dg"; sc830ai: day 5x, night 4x) instead of the fixed `ae_isp_dgain_max`; `0` restores the parameter. Read-only `t40_ae_isp_dgain_max_now` shows the ceiling in use (#483). |
| `t40_defog_trans_day` | T40 | 1 (0644) | Defog transmission of cell luma >= 180 from the day-bank levels, kept across EV and day/night changes like the OEM cache; `0` = the active bank for all luma (#332, #462). |
| `t41_raw_irq`, `t41_raw_sync`, `t41_raw_disable_ms` | T41 | 1, 1, 1000 (0644) | RAW ring (#320, #345): `t41_raw_irq` calls the RAW WDMA/RDMA frame-done callbacks from the ISR; `t41_raw_sync` writes the frame back from the CPU cache before the RDMA reads it; `t41_raw_disable_ms` is the longest wait for an RDMA frame done when the ring is disabled (`0` = the vendor, no limit). `t41_raw_trace` and `t41_raw_diag` are debug (log the first N ring calls, counters). |
| `ldc_irq`, `ivdc_irq`, `direct_mode` | T32, T33 (0444) | (in development, QEMU only) | Linux IRQ of the LDC (isp-m1, INTC 38) and of the IVDC (INTC 57); `direct_mode=1` routes channel 0 over the IVDC to the encoder. T33 direct mode is device-checked on the T33L module, T32 is QEMU only. `aec_trace` (T33, 0644) logs the first N AE frames, `t32_isposd_trace` (0644) every ISP OSD request. |
| `t33_calgo_wait_ms` | T33 (0644) | 500 | Longest wait (ms) of a custom AE / AWB library get for the next statistics frame, then EAGAIN (OpenIMP #805, beyond vendor: the vendor module has no algorithm behind these commands) |
| `ivdc_test_reset_timeouts` | T32, T33 (0644) | 0 | Test only: the next N IVDC reset waits time out; with 2 the stream on fails with -110 instead of falling back (#756) |
| `srbc_debug` | T33 (0644) | 0 | Log CPM / SRBC state around the ISP reset (#625) |
| `list_check` | T32, T33 (0644) | 0 | Debug: compare the cached register lists with memory on every `/proc/jz/isp/isp-m0` read (slow; the vendor does not compare); 20 reads cost 0.80 s system time with it, 0.01 s without (openimp #1322, #1509) |
| `awb_diag_en` | T41 (0644) | 1 | 0 skips the per-frame AWB diagnostic block (bank walk, MMIO reads); 1 keeps the output unchanged (openimp #1483) |
| `t20_ae_flip_guard` | T10, T20 | 1 (0644) | A one-step flip of the IQ AE-correction curve is held until the exposure moved 1/16 stop (beyond vendor, #267; T10 light box brightness p-p 0.65 -> 0.28); `0` = the vendor behaviour. |
| `frame_path` | T23 (read-only, load time) | 0 | 1 = the lifted vendor frame channel code (`/dev/framechanN`, pad events, core interrupt) instead of the default frame channels; not with `direct_mode=1` (#1173). Three error-path fixes beyond the vendor, see [Beyond the Vendor](Beyond-the-Vendor). |
| `fast_start` | T23 (read-only, load time) | 0 | 1 = kernel fast start: the vendor Zeratul prime of frame channel 0 right after the sensor module loads, so the first picture is ready earlier (first snapshot 459-470 ms vs 579-589 ms after module load on a T23 test camera). Implies `frame_path=1`, not with `direct_mode=1`, needs a matching OpenIMP `next`. In thingino: `BR2_ISP_PARAMS="fast_start=1"`. User page: [T23 fast start](https://github.com/Lu-Fi/open-tx-isp/blob/next/docs/T23_FAST_START.md) (#1173) |
| `init_vw`, `init_vh`, `nrvbs` | T23 (read-only, load time) | 0 = automatic | Size and buffer count of the primed channel 0 (else the vendor bootargs `init_vw=` `init_vh=` `nrvbs=`, else the sensor size and 2). Must equal the streamer's channel 0. Only used with `fast_start=1`. |
| `fs_chn0_paddr`, `fs_ncu_size` | T23 (read-only) | - | Layout of the primed channel 0 (physical address, NCU size); read by OpenIMP to adopt the buffers as its first pool (RVBMPool0). |
| `t41_vae_colour_ev` | T41 (0644) | 1 | CCM and BCSH follow the vendor AE exposure value per frame like stock (`tisp_ccm_ev_update`, `tisp_bcsh_ev_update`); 0 = off. Vendor-equal, not beyond vendor (#1178). |
| `tgain_keep` | T21, T23, T31, T41 (0644) | 0 | 1 = keep the vendor last-gain / EV gates across streams; 0 = the gain blocks take the first AE gain of every stream again (openimp #1462, beyond vendor). |
| `blk_tgain` | T31 (read-only) | - | Last total gain the gain blocks took (readout for the #1462 proof). |

**Build option (not a module parameter):** `TX_ISP_T30_OS=y` is the default for the T30 module since 2026-11-13 (#274, #487): the recovered unit is built at `-Os` like the common objects (loaded size about 343 KB against about 628 KB at `-O0`, vendor about 348 KB; device-tested on the T30X, 35 min soak); `TX_ISP_T30_OS=n` builds the old `-O0` unit. `build_local.sh` defaults the build id to `local` (a short id, so a local module gets the firmware layout).

Removed: `t40_oem_ae` (the lifted OEM AE is gone); since 2026-11-02 also the T40 bring-up parameters `enable_clm`, `clm_ct`, `clm_ct_now`, `clm_ct_region`, `clm_defer_trig`, `clm_last_ret`, `clm_stage_limit`, `clm_stage_reached`, `isp_block_init_clm_ret`, `enable_oem_isr_lit`, `oem_isr_lit_cut` (the CLM chain and the ISR literal had run 0 instructions in a QEMU trace and are gone, issue 85), `t40_vawb` and `t40_vendor_awb_process` (the old AWB path is plain C now). Opt-in, default off: `t41_af` (T41 AF statistics, issue 179 closed, stays off) and `isp_bypass_graph` (T31). T32 (new, QEMU-tested only) has its own small set (`isp_irq`, `vic_irq`, `listen_timeout_ms`, `t32_trace`, `isp_memopt`); it is not a release SoC.

## Reading values on the camera

```sh
ls /sys/module/ | grep tx_isp
cat /sys/module/tx_isp_t20/parameters/isp_mmap_pool_kb
```

The module directory name uses underscores (`tx_isp_<soc>`); verify the exact name with `ls /sys/module`.
