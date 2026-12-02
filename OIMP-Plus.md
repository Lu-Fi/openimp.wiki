# OIMP Plus

**OIMP Plus** is the name for the switchable 3A behaviour of the open ISP stack that is deliberately better than the vendor module. The module parameters keep their names; the codename appears in the docs and in the parameter descriptions. Future extensions follow the pattern `oimp_<x>_plus`.

| Codename | What | Status |
|---|---|---|
| `oimp_ae_plus` | AE speed switch (`ae_speed`) | merged; T31 default 1, others 0 |
| `oimp_awb_plus` | AWB study switches (T31; T21, T23, T10, T20, T30) | merged into `next` 2026-12-03, default off; box results pending |

## oimp_ae_plus

The AE speed switch, module parameter `ae_speed` (+ `ae_speed_dn/_dnk/_min/_boost/_hist` for set 3). Sets: 0 = vendor bin values, 1 = T40-equal fall step set, 2 = fast (T31: boost on the fall only, one run lowers the EV by at most half), 3 = custom. Default: **T31 = 1**, all other SoCs 0 (T21, T23, T40, T41 have it as an option; T10/T20/T30 excluded; T32/T33 not wired). T31 light-box run: AE fall after a brightness rise 1.04 s vs vendor 3.34 s, rise 5.31 s vs 6.84 s, 0 % overshoot (#1104, #1126, #1127). Back to the vendor values: `ae_speed=0` (runtime, sysfs).

## oimp_awb_plus

The AWB study switches (#1133). **Merged into open-tx-isp `next` on 2026-12-03 (e506ce692), every switch default 0 = vendor AWB**, switchable at runtime via `/sys/module/<module>/parameters/`. Light-box results (T31, per mode vs the vendor) are pending.

| Parameter | SoC | Default | Values |
|---|---|---|---|
| `awb_gw_fallback` | T31 | 0 | On a failed colour-temperature detection: 0 = vendor static point, 1 = gray world, 2 = hold the last good point, 3 = gray world then hold |
| `awb_ev_blend` | T31, T21, T23 | 0 | 0 = vendor hard switch at the EV thresholds; 1 = CT tables / CT prior blended over the EV like the T23 vendor (T23: zone-weight mesh blend only) |
| `awb_sat_weight` | T31, T21, T23 | 0 | 0 = vendor; 1 = saturated zones weighed down (min/max), 2 = min/mean |
| `awb_hold_last` | T10, T20, T30 | 0 | 0 = vendor calibrated fallback point when no zone has weight; 1 = hold the last good point |

Read-only T31 counters: `awb_gwfb_detect_fail`, `awb_gwfb_used`, `awb_gwfb_gw_fail`, `awb_gwfb_shifted`, `awb_gwfb_held`. Any non-zero default needs the user's OK.

See also: [Beyond the Vendor](Beyond-the-Vendor), [Module Parameters](Module-Parameters).
