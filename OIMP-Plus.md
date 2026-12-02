# OIMP Plus

**OIMP Plus** is the name for the switchable 3A behaviour of the open ISP stack that is deliberately better than the vendor module. The module parameters keep their names; the codename appears in the docs and in the parameter descriptions. Future extensions follow the pattern `oimp_<x>_plus`.

| Codename | What | Status |
|---|---|---|
| `oimp_ae_plus` | AE speed switch (`ae_speed`) | merged; T31 default 1, others 0 |
| `oimp_awb_plus` | AWB set (T31) | in progress, not merged; default off |

## oimp_ae_plus

The AE speed switch, module parameter `ae_speed` (+ `ae_speed_dn/_dnk/_min/_boost/_hist` for set 3). Sets: 0 = vendor bin values, 1 = T40-equal fall step set, 2 = fast (T31: boost on the fall only, one run lowers the EV by at most half), 3 = custom. Default: **T31 = 1**, all other SoCs 0 (T21, T23, T40, T41 have it as an option; T10/T20/T30 excluded; T32/T33 not wired). T31 light-box run: AE fall after a brightness rise 1.04 s vs vendor 3.34 s, rise 5.31 s vs 6.84 s, 0 % overshoot (#1104, #1126, #1127). Back to the vendor values: `ae_speed=0` (runtime, sysfs).

## oimp_awb_plus

The AWB set of the T31 tuning (#1133, #1136). **In progress, not merged into `next` yet**; host prototypes and a replay tool exist, light-box results are pending, default off (vendor AWB). The parameters are listed here once they are on `next`.

See also: [Beyond the Vendor](Beyond-the-Vendor), [Module Parameters](Module-Parameters).
