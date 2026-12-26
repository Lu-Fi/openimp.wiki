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
| [#2502](https://github.com/Lu-Fi/openimp/issues/2502) | [T41] ISP masks of an ended process stay in the picture of the next one | medium | open |
| [#2499](https://github.com/Lu-Fi/openimp/issues/2499) | [T40/T41] StopRecvPic can drop an unread IDR: after the next StartRecvPic up to a whole GOP does not decode | medium | open |
| [#2498](https://github.com/Lu-Fi/openimp/issues/2498) | [T40] driver: a channel start sometimes completes no frame at all (done ring: 0 pushes in 2 s), the next restart works | medium | open |
| [#2495](https://github.com/Lu-Fi/openimp/issues/2495) | [T40/T41] GetStream returns one pack per access unit, the vendor one pack per stream section (SPS, PPS, SEI, slice) | low | open |
| [#2477](https://github.com/Lu-Fi/openimp/issues/2477) | [T40/T41] IMP_Free hands rmem back without write-back and invalidate (arena and pools) | low | open |
| [#2473](https://github.com/Lu-Fi/openimp/issues/2473) | [T40] some channel restarts take 0.4 to 12 s until the first frames, up to 3 of 60 show NO SENSOR SIGNAL | medium | open |
| [#2471](https://github.com/Lu-Fi/openimp/issues/2471) | [T40] driver: removed ISP masks come back at the next channel or sensor restart (Tzn_Msca_Shd_mask reads the enable byte as 32 bits) | medium | open |
| [#2468](https://github.com/Lu-Fi/openimp/issues/2468) | [T40] driver: MSCA reprogramming writes 0 to the mask enable word 0x16014 in the running frame, privacy masks missing for the rest of the frame | high | open |
| [#2464](https://github.com/Lu-Fi/openimp/issues/2464) | [T40] ISR reads one done entry per interrupt on channels 1 and 2: a stall longer than one frame can halve the sub frame rate for good | medium | open |
| [#2461](https://github.com/Lu-Fi/openimp/issues/2461) | [T40] csi_core_ops_init: empty asm statement keeps two addresses alive that nobody reads | - | open |
| [#2458](https://github.com/Lu-Fi/openimp/issues/2458) | [T40/T41] rmem allocator lock waits in 1 ms sleeps and is held across the cache flush ioctl | low | open |
| [#2420](https://github.com/Lu-Fi/openimp/issues/2420) | [T40/T41] raptor-hal calls IMP_Alloc(size) / IMP_PoolAlloc(pool, size): not the vendor ABI | low | open |
| [#2413](https://github.com/Lu-Fi/openimp/issues/2413) | [T31/T40/T41] Codec core low findings E1a-44..49, E1a-51: HEVC 8x8 scaling list order, AL_sWriteFwdCoeffs pointer truncation on 64-bit hosts, untested AVC/HEVC tables, dead SW H.264 stub, #2290 pool limits | low | open |
| [#2385](https://github.com/Lu-Fi/openimp/issues/2385) | [T40] tests/t40_vawb_host.sh is red on next (prefail, rc 2) -> merge oracle stores no result -> t40 batch ORACLE INFRA + GHOLD | high | open |
| [#2333](https://github.com/Lu-Fi/openimp/issues/2333) | [OpenIMP] A review low group: 4 minor findings (A-21..A-24) | low | open |
| [#2306](https://github.com/Lu-Fi/openimp/issues/2306) | [T40/T41] OpenIMP T40/T41 has no capture thread: each consumer dequeues from the frame channel itself (F-12) | medium | open |
| [#2305](https://github.com/Lu-Fi/openimp/issues/2305) | [T40/T41] The one lock of the whole T40/T41 FrameSource/ISP front (211 lock_p1/unlock_p1 lines in src/t40) is (F-11) | medium | open |
| [#2292](https://github.com/Lu-Fi/openimp/issues/2292) | [T40] (a) DestroyChn of channel A runs the T40 core reset / clock gate while channel B may be between (E1b-03) | medium | open |
| [#2290](https://github.com/Lu-Fi/openimp/issues/2290) | [T31/T40/T41] The kernel frees coherent buffers only when the last user of the pooled fd closes it (E1a-35) | medium | open |
| [#2285](https://github.com/Lu-Fi/openimp/issues/2285) | [T40/T41] The guard that fixed "stale IRQ consumes the pending entry and chains into dropping every following (E1a-14) | medium | open |
| [#2248](https://github.com/Lu-Fi/openimp/issues/2248) | [T31/T40/T41] AVPU CAVLC: non-aligned slice-header tail is not spliced into Enc2 (Baseline/CAVLC streams undecodable) | medium | open |
| [#2238](https://github.com/Lu-Fi/openimp/issues/2238) | [T40] tisp_awb_main_interrupt_static pushes a 40-byte event record (tisp_event_push reads 48; vendor 0x31ad0) | low | open |
| [#2234](https://github.com/Lu-Fi/openimp/issues/2234) | [T40/T31/T41] AVPU IRQ waiter: failed join leaves a T40 channel without completions, a waiter that exits on a WAIT_IRQ error is never restarted (T4-04, E1a-17) | low | open |
| [#2207](https://github.com/Lu-Fi/openimp/issues/2207) | T40 fix1224 oracle: Tzn_Msca_Shd_mask 2 of 6 mutants hung (>25 % rule) once stacked with the ho1224 mutant time limit | medium | open |
| [#2197](https://github.com/Lu-Fi/openimp/issues/2197) | [T40] tisp_awb_gain_reg prints a bring-up TRACE line every 64th AWB update (ours only), function not provable (UNGEN vprintk) | low | open |
| [#2196](https://github.com/Lu-Fi/openimp/issues/2196) | [T40] tisp_code_create_tuning_node writes through an uninitialised pointer when major != 0; tisp_process_init failure branch is dead and passes unrelated strings | low | open |
| [#2141](https://github.com/Lu-Fi/openimp/issues/2141) | [T40] OUTSIDE-OPEN-STACK tracking: vendor kernel / SDK / sensor-driver findings of the 2026-12-24 review (no fix agents) | low | open |
| [#2140](https://github.com/Lu-Fi/openimp/issues/2140) | [T40] kernel 4.4.94: DMA flush >= 32 KiB blasts the L1 D-cache by index on the calling CPU only (no IPI on XBurst2, 2 cores) - verify | medium | open |
| [#2139](https://github.com/Lu-Fi/openimp/issues/2139) | [T40] kernel 4.4.94: AVPU / IPU / I2D cache-flush ioctls pass user address / len / dir straight to dma_cache_sync (len 0 -> BUG); OpenIMP can send len 0 | medium | open |
| [#2138](https://github.com/Lu-Fi/openimp/issues/2138) | [T40] performance: per register access overhead in system_reg_write / read and per IRQ hooks (flight recorder, watch lookup, fr2 hooks) | low | open |
| [#2137](https://github.com/Lu-Fi/openimp/issues/2137) | [T40] test gaps: several live T40 functions are proven only against our own literal chain or not at all | low | open |
| [#2136](https://github.com/Lu-Fi/openimp/issues/2136) | [T40] log noise: per-ioctl / per-poll / per-IRQ KERN_INFO lines, AWB ISR trace forever, OSD 'not supported' for disabled regions | low | open |
| [#2135](https://github.com/Lu-Fi/openimp/issues/2135) | [T40] bring-up leftovers in live paths: gc4653 synthetic attributes, 2560x1440 / 1920x1080 fallbacks, attr OR-merge | low | open |
| [#2134](https://github.com/Lu-Fi/openimp/issues/2134) | [T40] ioctl / ABI lows: IQ bin path two stores, antiflick argument, s_ctrl deviations, clock release loop, misc -EBUSY as success, recorder copy, video_input_cmd_set | low | open |
| [#2133](https://github.com/Lu-Fi/openimp/issues/2133) | [T40] ISP block lows: GIB return value, sharpness unsigned math, LCE / ADR state, gamma / LSC validation, debug getters, frame-3A unlocked reads | low | open |
| [#2132](https://github.com/Lu-Fi/openimp/issues/2132) | [T40] dead / wrong lifted code left in the module (endless loops, NULL memcpy, x4 slips) - delete under the removal gates | low | open |
| [#2131](https://github.com/Lu-Fi/openimp/issues/2131) | [T40] tx-isp-t40.ko exports 20 of the 29 stock symbols (private_clk_get/put/enable/disable, tisp_math_exp2, tisp_log2_fixed_to_fixed, fix_point_div_32, tx_isp_init/exit) | low | open |
| [#2130](https://github.com/Lu-Fi/openimp/issues/2130) | [T40] SetCCMAttr / GetCCMAttr: always programs CCM with the user saturation, never routes to BCSH like stock; AWB attr snapshot ignores vinum | medium | open |
| [#2129](https://github.com/Lu-Fi/openimp/issues/2129) | [T40] day/night switch: LSC flip / mirror lost, YSP / YDNS / SDNS / MDNS packed at gain 1.0, AE dn refresh missing | medium | open |
| [#2128](https://github.com/Lu-Fi/openimp/issues/2128) | [T40] AWB CT detect: cluster-count blend and gray-world-only preset not in the stock code | medium | open |
| [#2127](https://github.com/Lu-Fi/openimp/issues/2127) | [T40] rmmod leaves ~98 KB AE / AWB buffers, the 32 MiB frame-3A ioremap and other allocations behind (skip_tisp_deinit=1 default) | medium | open |
| [#2126](https://github.com/Lu-Fi/openimp/issues/2126) | [T40] TOP control words: DMSC literal chain tied to bank flag / TOP bit 13 (MDNS), bit 8 never read; 0x6c / 0x48 / 0x20 are constants | medium | open |
| [#2125](https://github.com/Lu-Fi/openimp/issues/2125) | [T40] SET_FMT: frame format accepted without the stock type / field / colorspace checks | medium | open |
| [#2124](https://github.com/Lu-Fi/openimp/issues/2124) | [T40] VIC IRQ ack filter (CTRL = 5), MIPI start sequence and snapraw IRQ routing deviate from stock without a doc row | medium | open |
| [#2123](https://github.com/Lu-Fi/openimp/issues/2123) | [T40] VIN / CSI / sensor glue lifts: vin_s_stream reads the stream mode at attr+0x4f0 (stock +0x13c), slake / release / ioctl legs differ | medium | open |
| [#2122](https://github.com/Lu-Fi/openimp/issues/2122) | [T40] frame channel: only 8 of up to 64 VBs are tracked (buffers 8..63 vanish), REQBUFS allowed while streaming, STREAMOFF leg differs | medium | open |
| [#2121](https://github.com/Lu-Fi/openimp/issues/2121) | [T40] core IRQ: storm guard latches the core ISR off for good, drain-budget bail skips the 3A callbacks of an acked interrupt | medium | open |
| [#2120](https://github.com/Lu-Fi/openimp/issues/2120) | [T40] stream start / stop and MSCA programming run without the stock locks (shared refcounts, read-modify-write of msca_ch_en) | medium | open |
| [#2119](https://github.com/Lu-Fi/openimp/issues/2119) | [T40] every open of /dev/tx-isp wipes the shared 16 KB context and slot table (no first-open test, no lock) | medium | open |
| [#2118](https://github.com/Lu-Fi/openimp/issues/2118) | [T40] tisp_ae_api_get_exp_list reads the ladder at &ctx[87] instead of through the pointer ctx[87] (GetAeExpList returns .bss garbage) | medium | open |
| [#2117](https://github.com/Lu-Fi/openimp/issues/2117) | [T40] WDR enable is not connected: ispcore_s_wdr_en is a stub (stock inlines tisp_s_wdr_en), notify slot table has no VIC / CSI / VIN | medium | open |
| [#2116](https://github.com/Lu-Fi/openimp/issues/2116) | [T40] MSCA post-scale crop (crop_enable/left/top/width/height) never reaches the hardware on the default path | high | open |
| [#2115](https://github.com/Lu-Fi/openimp/issues/2115) | [T40] settle_time_cal: MIPI clock 300..399 gives settle 11 (stock 8), 400..499 gives 70 (stock 11) | high | open |
| [#2083](https://github.com/Lu-Fi/openimp/issues/2083) | [common] sinfo proc lows: T32/T33 min_fps/max_fps missing, zero width/height/fps print 0 (vendor: empty), proc removal under the show lock, BEYOND_VENDOR rows | low | open |
| [#1934](https://github.com/Lu-Fi/openimp/issues/1934) | [runner] T40 light box: all 14 H.265 quality rows per CT invalid on both stacks (H.265 clips 32 dB from the H.264 reference, coding PSNR 51 dB) | high | open |
| [#1933](https://github.com/Lu-Fi/openimp/issues/1933) | [T40] Light box 3000 K: open picture drifts during the enc phase (end vs start reference 52.5 dB, vendor 56.5 dB, +0.4 Y), one run | high | open |
| [#1932](https://github.com/Lu-Fi/openimp/issues/1932) | [T40] ISP + sensor modules 1106 kB vs vendor 760 kB (+46 %, grew 20 kB since 1223a): res row worse, box 1223b | high | open |
| [#1931](https://github.com/Lu-Fi/openimp/issues/1931) | [T40] Night shadows at matched exposure 5.5-8.5 % brighter than vendor again (shadow ratio 1.055-1.085, band 0.95..1.05), box 1223a/1223b | high | open |
| [#1929](https://github.com/Lu-Fi/openimp/issues/1929) | [T40] tisp_af_set_weight serves sensor 0 only: stock also stores the AF zone weights for sensor 1 (documented limit or gap?) | low | open |
| [#1917](https://github.com/Lu-Fi/openimp/issues/1917) | [T40] log lines and lock names differ from stock in tx_isp_csi_probe, csi_video_s_stream and isp_core_tuning_init (line numbers, arguments, mutex names) | low | fix pending merge |
| [#1916](https://github.com/Lu-Fi/openimp/issues/1916) | [T40] Tzn_Msca_Shd_Sta always returns 0: the stock busy test (status & 0x100) is gone, Tzn_Msca_Shd_mask writes while the shadow DMA is busy | medium | fix pending merge |
| [#1915](https://github.com/Lu-Fi/openimp/issues/1915) | [T40] csi_video_s_stream tests the wrong word for the channel bus type (stock reads it through the attribute pointer at sd+0x148+ch*0x60) | high | fix pending merge |
| [#1914](https://github.com/Lu-Fi/openimp/issues/1914) | [T40] __vb2_queue_free never frees the buffer structs (stock: private_kfree per slot) and subtracts 4 x release_count from num_buffers | high | fix pending merge |
| [#1897](https://github.com/Lu-Fi/openimp/issues/1897) | [T40] tests: VIC start/ISR oracles SKIP outside an oracle_env tree root (not fail-closed); core ISR has no vendor oracle | medium | open |
| [#1868](https://github.com/Lu-Fi/openimp/issues/1868) | [T40] QEMU: second runtime reload gives no picture (snap 503) although ISP IRQs flow; sensor_init returns a pointer, send_event -515 | medium | open |
| [#1867](https://github.com/Lu-Fi/openimp/issues/1867) | [T40] tx_isp_fs_probe: channel index gets the whole pad word (index/type/link/state), vendor the index byte | medium | open |
| [#1760](https://github.com/Lu-Fi/openimp/issues/1760) | [T40] lifted subdev_sensor_ops_set_input: select with an active sensor skips the stock early return / release, NULL arguments return 0 | medium | open |
| [#1758](https://github.com/Lu-Fi/openimp/issues/1758) | [T40/T41] x4 pointer slips at lifted sites: vb2 queue cancel on chan+176, reg_map_set, dn event regs (class #1752/#1753) | medium | open |
| [#1750](https://github.com/Lu-Fi/openimp/issues/1750) | T40: tisp_ae_sensor_inform calls isp_printf with one argument (format 'Long max isp dg %d' and value lost; stray format pointer when print_level = 0) | low | open |
| [#1747](https://github.com/Lu-Fi/openimp/issues/1747) | T40: tisp_ae_main_init logs 'AEEVLIST ... (not a kernel ptr)' for valid pointers on every ISP start (dangling else) plus AECHK bring-up lines | low | open |
| [#1741](https://github.com/Lu-Fi/openimp/issues/1741) | [T40] custom AE callback reaches the sensor but the ISP AE state (proc AeIntegrationTime/AeAGain) keeps the old values | - | open |
| [#1698](https://github.com/Lu-Fi/openimp/issues/1698) | [T40] tisp_ae_par_calc stores a kernel pointer in aeShowPar+532 instead of the EV-list index (lost delay slot in the lift) | low | open |
| [#1682](https://github.com/Lu-Fi/openimp/issues/1682) | [T41/T40/T30] lifted common exit returns 0 instead of the delay-slot v0 (-EINVAL) for NULL / ERR_PTR args (7 functions, like #1472) | medium | open |
| [#1666](https://github.com/Lu-Fi/openimp/issues/1666) | [T40] fs_core_ops_ioctl unwind on misc_register failure: channel 0 kept, wrong range, walks below the array (vendor behaviour, kept) | low | open |
| [#1618](https://github.com/Lu-Fi/openimp/issues/1618) | [T40] Eufy: 1 of 66 snapshots black (mean Y 0.7) during the #1565 proof, not reproduced in the next 45 | low | open |
| [#1467](https://github.com/Lu-Fi/openimp/issues/1467) | [T23/T40/T41] vendor-live functions that are dead in our driver (possible missing features): tisp_core_switch_bin, JZ_Isp_Awb, tisp_ae_sec_*, tisp_awb_main_sel_en, tisp_adr_sec_init, tisp_gsm_sec_long_process_api, tisp_data_info_get | low | open |
| [#1310](https://github.com/Lu-Fi/openimp/issues/1310) | [T40] ingenic-sdk main t40/sc5336.c does not compile (video.max_fps / min_fps missing in the T40 header) | - | open |
| [#1290](https://github.com/Lu-Fi/openimp/issues/1290) | [T40] Eufy: first boot after a full OTA joins the fallback network (first scan misses the priority network) and never moves back | low | open |
| [#1245](https://github.com/Lu-Fi/openimp/issues/1245) | [T40/T41] sc5336 (T40) and sc5336p drivers: same unchecked 0x3040 read at stream on as #1195 | medium | open |
| [#458](https://github.com/Lu-Fi/openimp/issues/458) | Test pattern mode 5: colour at maximum gain (T41) and daylight checks (T40/T41) | - | open |

**Solved** (last 20 closed as completed)

| Issue | Title | Closed |
|---|---|---|
| [#2475](https://github.com/Lu-Fi/openimp/issues/2475) | [T40/T41] ISP masks are cut to the crop size although the crop covers the scaler output | 2026-12-26 |
| [#2472](https://github.com/Lu-Fi/openimp/issues/2472) | [T32/T33/T40/T41] lock order inversion isp_mask_lock <-> ISP lock: IMP_ISP_Open against SetMask / SetMaskBlock can hang | 2026-12-26 |
| [#2465](https://github.com/Lu-Fi/openimp/issues/2465) | [T40] ISP privacy masks missing in the first 2 frames of a stream and in 1 frame after each flip change | 2026-12-26 |
| [#2481](https://github.com/Lu-Fi/openimp/issues/2481) | [T23/T40/T41] OSD: a picture as wide as a 1080 or 360 wide (rotated) frame is not drawn: x position wraps to 0xfffffff8 | 2026-12-26 |
| [#2479](https://github.com/Lu-Fi/openimp/issues/2479) | [tests] vendor-header tests that pass with SKIPPED: isp-mask-clip / wire, SnapRaw, T40 / T41 p3-controls, T41 isp-osd / rawvic / rawrow | 2026-12-26 |
| [#2454](https://github.com/Lu-Fi/openimp/issues/2454) | [T40/T41] Encoder SetPool returns 0 but the encoder buffers never come from the pool | 2026-12-26 |
| [#2450](https://github.com/Lu-Fi/openimp/issues/2450) | [T40] FrameSource SetPool returns 0 but the capture buffers never come from the pool (F-13) | 2026-12-26 |
| [#2436](https://github.com/Lu-Fi/openimp/issues/2436) | [T31/T40/T41] rate control: the bit budget of a long GOP wraps, a still scene that gets busy is coded at the minimum QP for a whole GOP | 2026-12-26 |
| [#2432](https://github.com/Lu-Fi/openimp/issues/2432) | [T31/T40/T41] VBR: the elapsed-time share of the rate controller wraps after minutes to hours, the bit rate then leaves the target | 2026-12-26 |
| [#2315](https://github.com/Lu-Fi/openimp/issues/2315) | [T40/T41] Set/Create copy only a "common prefix" of the caller object (T41 256, T40 1772 bytes) and zero the (K2-02) | 2026-12-25 |
| [#2324](https://github.com/Lu-Fi/openimp/issues/2324) | [T40/T41] if (first > 0 && first <= P2_RMEM_SIZE) (96 MB = 0x06000000) treats the first argument as a size (S-12) | 2026-12-25 |
| [#2325](https://github.com/Lu-Fi/openimp/issues/2325) | [T40/T41] Ours has 2 parameters and always flushes with direction 1 (write-back) (S-13) | 2026-12-25 |
| [#2383](https://github.com/Lu-Fi/openimp/issues/2383) | [T40/T41 (T31 UNSURE)] uGopCtrlMode / uNumB / bEnableLT / uFreqLT are stored but never used; vendor rejects modes other than 2/4/16 and runs pyramidal / B / long-term GOPs; OpenIMP always IPPP and returns success | 2026-12-25 |
| [#2412](https://github.com/Lu-Fi/openimp/issues/2412) | [T40] IRQ user table g_t41_irq_users[10] does not match the 13 channels from #2294: 11th video channel gets -ENOSPC, destroying the last listed channel resets the core while channel 11+ still runs | 2026-12-25 |
| [#2382](https://github.com/Lu-Fi/openimp/issues/2382) | [T40/T41] HW RC with uMaxPictureSize 0: vendor PreprocessHwRateCtrl writes 13 more EP3 words per picture class (record words 2 and 4), OpenIMP writes only 0/1/3/5 | 2026-12-25 |
| [#2361](https://github.com/Lu-Fi/openimp/issues/2361) | [T40/T41] P3 HPF setup only fits libaudioProcess-neo; with the stock Ingenic lib the coefficient pointer stays NULL and GetFrame crashes after EnableHpf | 2026-12-25 |
| [#2362](https://github.com/Lu-Fi/openimp/issues/2362) | [T40/T41/T32/T33] P3 audio effects: p3_effects_load keeps the handle after a missing symbol (NULL call on next Enable); Enable/Disable Ns/Agc/Hpf run without a lock (UAF vs GetFrame) | 2026-12-25 |
| [#2360](https://github.com/Lu-Fi/openimp/issues/2360) | [T40/T41] IMP_AI_Enable / IMP_AO_Enable send only ENABLE_STREAM; vendor oss3 zeroes the rate on Disable -> Disable+Enable without SetPubAttr divides by zero in the kernel | 2026-12-25 |
| [#2212](https://github.com/Lu-Fi/openimp/issues/2212) | [T31/T40/T41] H.264 Baseline/Main requests: T31 Baseline command carries High/CABAC words (undecodable), T40/T41 code every channel as High, T31 Main promoted to High | 2026-12-25 |
| [#2319](https://github.com/Lu-Fi/openimp/issues/2319) | [T40/T41] IMP_System_Exit never calls IMP_OSD_Exit_ISP on T40/T41 (O-34) | 2026-12-25 |

Plus 41 open cross-SoC / long-term issues that are not listed per page.
Full list on GitHub: [T40](https://github.com/Lu-Fi/openimp/issues?q=is%3Aissue+label%3Asoc%3AT40).

Generated 2026-12-26 from GitHub labels.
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
