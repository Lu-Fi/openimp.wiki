# OIMP Plus

**OIMP Plus** is the name for the switchable 3A behaviour of the open ISP stack that is deliberately better than the vendor module. The module parameters keep their names; the codename appears in the docs and in the parameter descriptions. Future extensions follow the pattern `oimp_<x>_plus`.

| Codename | What | Status |
|---|---|---|
| `oimp_ae_plus` | AE speed switch (`ae_speed`) | merged; T31 default 1, others 0 |
| `oimp_awb_plus` | AWB study switches (T31; T21, T23, T10, T20, T30) | merged into `next` 2026-12-03, default off; T31 box pass 2026-12-03 done (see below) |
| `oimp_flicker_plus` | mains-flicker detector + antiflicker AUTO (`ae_flicker_detect`, `antiflicker_auto`; T31, T23, T21) | merged into `next` 2026-12-03, default off; host-proven, light-box rows owed (needs a flicker lamp) |
| `oimp_gamma_plus` | EV-driven gamma strength (`gamma_ev_knot`, `gamma_ev_str`; T31, T23, T21) | merged into `next` 2026-12-03, default = vendor LUT (all strengths 255); host-proven, light-box rows owed |
| `oimp_dn_plus` | day/night: IR-corrected visible-light figure (`dn_vis`, T31; observer only) | part 1 merged into `next` 2026-12-03, default off; decision logic = timps design (#1162 open) |

## oimp_ae_plus

The AE speed switch, module parameter `ae_speed` (+ `ae_speed_dn/_dnk/_min/_boost/_hist` for set 3). Sets: 0 = vendor bin values, 1 = T40-equal fall step set, 2 = fast (boost on the fall only, one run lowers the EV by at most half: T31, T21 and T23 (hooks in the lifted stock law), T40 (rise boost; its own law keeps the fall at >= 0.5); on T41 set 2 runs as set 1, #1157), 3 = custom (words clamped: dn <= 0x3ff, knee <= 0x200, min <= 0x100, boost <= 128, history <= 15, #1160). Default: **T31 = 1**, all other SoCs 0 (T21, T23, T40, T41 have it as an option; T10/T20/T30 excluded; T32/T33 not wired). T31 light-box run: AE fall after a brightness rise 1.04 s vs vendor 3.34 s, rise 5.31 s vs 6.84 s, 0 % overshoot (#1104, #1126, #1127). Back to the vendor values: `ae_speed=0` (runtime, sysfs). The bin values are kept per word: a partial writer (tuning tool, a day/night reload an AE run falls into) no longer turns set values into "the bin", and a full bank reload re-snapshots all words (#1160).

**2026-12-03 (#1155, #1156, #1158, open-tx-isp `next`):**
- Sets 1 / 2 (T31 default 1) keep the per-run EV factor in 0.5..1.5 like the T40 law and set the rise words (up knee 0.1, rise step 0.1; the T31 / T23 bins carry 0.05) on T21, T23 and T31: the rise after a darkening is now as fast as the fall without overshoot (sim, EffectFrame 2: lamp to 1/4 3.13 -> 0.53 s, AE comp rise 5.40 -> 3.73 s, falls unchanged).
- Hunting guard (T31): sets 1 / 2 decide "hold" on the bin's 15-run luma mean while the step uses the newest luma, and fall back to the vendor words for 300 AE runs after 3 EV reversals within 60 runs (read-only counter `ae_speed_trips`). Under mains-flicker beats and low-light noise the steady state now equals the vendor set (sim, 22 cases); before, set 1 pumped (luma p-p up to 82 % vs 58 %).
- New `ae_speed=4` (T31, never a default): latency-compensated step law using the vendor's own delay line (`ev0_cache`, EffectFrame of the sensor bin): medium steps about 2x faster than set 1 (lamp to 1/4 0.27 s, AE comp rise 2.00 s), falls equal. Other SoCs run 4 as set 1.
- Device proof owed: T31 light box (next box slot).

## oimp_awb_plus

The AWB study switches (#1133). **Merged into open-tx-isp `next` on 2026-12-03 (e506ce692), every switch default 0 = vendor AWB**, switchable at runtime via `/sys/module/<module>/parameters/`. T31 light-box pass 2026-12-03 (vendor x3 vs open x2 per mode, ABBA; lower = better):

| Row | Vendor | stock | gw1 / gw2 / gw3 | evb | sat1 |
|---|---|---|---|---|---|
| AWB settle 3000 -> 5000 K (s) | 0.61 | 0.61 equal | 0.61 / 0.66 / 0.61 equal | 0.66 equal | 0.61 equal |
| AWB settle 5000 -> 3000 K (s) | 1.32 | 0.71 equal | 0.81 / 0.81 / 0.61 equal | 0.71 equal | 0.61 equal |
| AWB gain step across the EV thresholds (% per 100 ms) | 2.31 | 2.93 equal | 3.03 / 2.61 / 2.75 equal | 3.04 equal | 2.89 equal |
| AWB gain excursion over a dimming sweep (%) | 8.39 | 9.71 equal | 8.86 / 9.90 / 10.17 equal | 9.39 equal | 11.59 **worse** |

The CT detection never failed in the box scene (driver counter `awb_gwfb_detect_fail` 0), so the gray-world / hold modes never engaged; a colour-card scene (needs a person) is still to be measured. `awb_sat_weight=1` widens the WB excursion under dimming. No default change: every switch stays 0 (vendor) until the user decides.

| Parameter | SoC | Default | Values |
|---|---|---|---|
| `awb_gw_fallback` | T31 | 0 | On a failed colour-temperature detection: 0 = vendor static point, 1 = gray world, 2 = hold the last good point, 3 = gray world then hold. The held point is the mean of the last 4 good detections and is dropped on a bank reload (day/night switch, stream start) |
| `awb_ev_blend` | T31, T21, T23 | 0 | 0 = vendor hard switch at the EV thresholds; 1 = CT tables / CT prior blended over the EV like the T23 vendor (T23: zone-weight mesh blend only) |
| `awb_sat_weight` | T31, T21, T23 | 0 | 0 = vendor; 1 = saturated zones weighed down (min/max), 2 = min/mean. Review 2026-12-03: the vendor-form input (unit gains like T41 / T32) replayed on three box recordings is not better than the current one; stays 0, keep / drop decided by a colour-rich grey-dE row |
| `awb_hold_last` | T10, T20, T30 | 0 | 0 = vendor calibrated fallback point when no zone has weight; 1 = hold the last good point (mean of the last 4, dropped on an AWB re-init) |

Read-only T31 counters: `awb_gwfb_detect_fail`, `awb_gwfb_used`, `awb_gwfb_gw_fail`, `awb_gwfb_shifted`, `awb_gwfb_held`, `awb_t1x_blend_frames`, `awb_t1x_satw_frames`, `awb_t1x_restore_skip`, and `awb_det_ev` (the EV the AWB detector compares with `_awb_mode`); the light-box recorder logs them and marks a row whose switch never acted. Any non-zero default needs the user's OK.

See also: [Beyond the Vendor](Beyond-the-Vendor), [Module Parameters](Module-Parameters).

## oimp_flicker_plus

Mains-flicker detection and antiflicker AUTO for T31, T23 and T21 (openimp #1161). Both switches default to 0, which is the vendor behaviour.

- **Detector** (`ae_flicker_detect=1`): the T41 vendor flicker detector (`tisp_ae_fliker_detect`), ported byte for byte from the T41 module, runs on the 15 x 15 AE zone means of the old SoCs. It only reports: `ae_flicker_state` (1 = flicker detected), `ae_flicker_figure` (the detector figure, compared with `ae_flicker_thr`) and `ae_flicker_raised` (read only, sysfs). Tuning: `ae_flicker_thr` / `_tol` / `_n` / `_hist` (T41 vendor values 20 / 30 / 14 / 5).
- **AUTO** (`antiflicker_auto=1`, with antiflicker 50 / 60 Hz on): when the scene needs less exposure than one flicker period, the integration time may go below it (no clipped highlights outdoors) as long as no flicker is detected. A detection keeps the integration time on the flicker grid for `antiflicker_auto_hold` AE runs (1500, about 60 s at 25 fps).
- **Limits** (the vendor law, kept exact): bands that stand still (frame rate a divisor of twice the mains frequency, e.g. 100 Hz light at 20 or 25 fps) cause no frame-to-frame change and are not detected; very deep modulation can overflow the vendor arithmetic and is missed; the threshold is the T41 value and still needs a light-box calibration on the old SoCs.
- **Proof so far**: host only (byte-exact against the T41 vendor function, synthetic scenes, AUTO-off identical to the vendor AE). Light-box rows need a flickering lamp.

## oimp_gamma_plus

EV-driven gamma strength for T31, T23 and T21 (openimp #1163), from the T40 / T41 vendor gamma. Default: all ten strengths 255, which writes the vendor gamma LUT unchanged (byte-identical registers).

- **What it does**: on every exposure change the driver picks a strength 0..255 from ten EV knots (`gamma_ev_knot`, unit integration lines x gain, strictly increasing) and ten strengths (`gamma_ev_str`), with the T41 vendor interpolation. Below 255 the gamma curve is blended towards a linear curve (255 = the bin curve, 0 = linear): less contrast boost in the shadows, so less visible noise at high gain, at the price of darker shadows. Example (sc4336p curve, input 1/16): 807 at 255, 753 at 230, 646 at 180.
- **Scope**: linear (non-WDR) LUT only. A user curve (`IMP_ISP_Tuning_SetGammaAttr`) stops the law like the T41 fixed curve (`gamma_ev_fixed=1`; write 0 to resume). Changes take effect on the next EV change.
- **Read back**: `gamma_ev_strength` (strength now), `gamma_ev_now` (EV seen), `gamma_ev_updates` (LUT rewrites).
- **Suggested values** (recommendations only, derived from the T41 stock bins; not defaults): sc4336p (T31): knots `50,300,800,1600,3200,6400,12800,25600,51200,81940`, strengths `252,252,252,252,252,245,230,215,200,180` (T41 sc4336p night bank at high EV, day bank 252 below). sc2336p / sc1a4t (T23) and jxf23 (T21): the T41 sc2336 bin keeps 255 everywhere (the vendor does not reduce gamma for this sensor class); for a trial only, the same knots with `255,255,255,255,255,245,230,215,200,180`. No T41 bin exists for sc1a4t or jxf23.
- **Proof so far**: host only (the core equals the T41 gamma functions on 22 000 cases; default identity asserted). Light-box rows owed: noise rows and night rows with a tuned set, day rows unchanged.

