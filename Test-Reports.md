# Test reports

One page per camera model that served as an OpenIMP / open-tx-isp test camera. Every result line cites its source (issue, commit or published light-box report). "n devices" counts devices of the same model. Light-box verdicts are open stack against the vendor stack in the same box (better / equal / worse); rules: [Release Gates](Release-Gates). Reports re-rated on 2026-12-14 ([#1465](https://github.com/Lu-Fi/openimp/issues/1465)) are noted on the pages.

| Camera (model) | SoC | Sensor | Wi-Fi / Ethernet | Kernel | Stacks tested | Last evidence | Headline result |
|---|---|---|---|---|---|---|---|
| [SecuPlug SP1](Test-Report-T10-SecuPlug-SP1) | T10 | jxh42 | MT7601U | 3.10 (7.4 pending) | open, vendor | 2026-12-20 | box pass 2026-11, soak 72 h clean; gate revoked by re-rating; 7.4 Wi-Fi run 2026-12-20 (4 combos) |
| [Wyze Cam v2](Test-Report-T20-Wyze-Cam-v2) | T20X | jxf23 | RTL8189FTV | 3.10 | open, vendor | 2026-12-08 | box worse 0 (also re-rated), soak 72 h clean |
| [Wyze Cam Pan v1](Test-Report-T20-Wyze-Cam-Pan-v1) | T20X | jxf22 | n/r | 3.10 | open | 2026-11-29 | sampler only, 0 reboots |
| [Victure PC420](Test-Report-T21-Victure-PC420) | T21N | jxf23 | Ethernet + RTL8188FTV | 3.10 | open, vendor (2 devices) | 2026-12-09 | box worse 0 originally, re-rated worse 1; soak 72 h clean; #1083 open |
| [Jooan A6M](Test-Report-T23-Jooan-A6M) | T23N | sc1a4t | ATBM6012BX | 3.10 | open, vendor | 2026-12-03 | MXU2 oops fixed (#229), fast start |
| [Tapo C500](Test-Report-T23-Tapo-C500) | T23N | sc2336p | ATBM6012BX | 3.10 | open, vendor | 2026-12-06 | box worse 0 (re-rated too), soak 72 h clean |
| [Cinnado D1 T23N](Test-Report-T23-Cinnado-D1-T23N) | T23N | sc2336 | ATBM6012BX | 3.10 | open | 2026-12-08 | sampler only, 0 reboots |
| [Jooan F2T](Test-Report-T30-Jooan-F2T) | T30X | sc4236 | Ethernet | 3.10 | open, vendor | 2026-11-14 | device runs vendor-equal or better; no box run yet |
| [WUUK Y0510](Test-Report-T31-Wuuk-Y0510) | T31X | sc4336p | SSV6158 | 3.10 | open, vendor | 2026-12-09 | box worse 0, re-rated invalid rows; soak 72 h clean; #1464 open |
| [Cinnado D1 T31L](Test-Report-T31-Cinnado-D1-T31L) | T31L | sc2336 | ATBM6031(X) | 3.10 | open (6 devices) | 2026-12-08 | sampler only, 0 reboots |
| [PRJ007 module](Test-Report-T32-PRJ007) | T32NQ | gc4653 | Ethernet | 3.10 | open, vendor | 2026-12-11 | box worse 0, better 7 (2 beyond vendor); soak not done yet |
| [T33L module](Test-Report-T33-T33L-module) | T33L | cv2005 | Ethernet | 3.10 | open, vendor (also QEMU) | 2026-12-20 | device API test; box gate in progress (full runs 0 failed), no soak |
| [Eufy T40XP](Test-Report-T40-Eufy-T40XP) | T40XP | sc830ai | AIC8800D40 | 4.4 | open, vendor | 2026-11-28 | vendor-equal picture (#84); no gate run yet |
| [Vanhua T55A](Test-Report-T41-Vanhua-T55A) | T41LQ | gc5603 | Ethernet | 4.4 (7.4 profile upstream) | open (vendor until 2026-11-07) | 2026-11-15 | open stack, no box run on this model |
| [Cinnado D1 T41NQ](Test-Report-T41-Cinnado-D1-T41NQ) | T41NQ | sc5336 | ATBM6132BU | 4.4 | open, vendor | 2026-12-14 | box 5000 K pass (re-rated too), soak 72 h clean |

n/r = not recorded here. Family devices of the same models are merged into the model rows without naming where they are.

## Issues (generated)

<!-- issues:begin -->
| SoC | Open | Fix pending merge | Solved (completed) |
|---|---|---|---|
| [T10](https://github.com/Lu-Fi/openimp/issues?q=is%3Aissue+is%3Aopen+label%3Asoc%3AT10) | 21 | 0 | 73 |
| [T20](https://github.com/Lu-Fi/openimp/issues?q=is%3Aissue+is%3Aopen+label%3Asoc%3AT20) | 22 | 0 | 84 |
| [T21](https://github.com/Lu-Fi/openimp/issues?q=is%3Aissue+is%3Aopen+label%3Asoc%3AT21) | 55 | 0 | 58 |
| [T23](https://github.com/Lu-Fi/openimp/issues?q=is%3Aissue+is%3Aopen+label%3Asoc%3AT23) | 43 | 0 | 114 |
| [T30](https://github.com/Lu-Fi/openimp/issues?q=is%3Aissue+is%3Aopen+label%3Asoc%3AT30) | 41 | 0 | 108 |
| [T31](https://github.com/Lu-Fi/openimp/issues?q=is%3Aissue+is%3Aopen+label%3Asoc%3AT31) | 75 | 12 | 91 |
| [T32](https://github.com/Lu-Fi/openimp/issues?q=is%3Aissue+is%3Aopen+label%3Asoc%3AT32) | 42 | 1 | 212 |
| [T33](https://github.com/Lu-Fi/openimp/issues?q=is%3Aissue+is%3Aopen+label%3Asoc%3AT33) | 37 | 3 | 222 |
| [T40](https://github.com/Lu-Fi/openimp/issues?q=is%3Aissue+is%3Aopen+label%3Asoc%3AT40) | 71 | 0 | 174 |
| [T41](https://github.com/Lu-Fi/openimp/issues?q=is%3Aissue+is%3Aopen+label%3Asoc%3AT41) | 60 | 10 | 195 |

92 open cross-SoC / long-term issues are not counted per SoC.

Generated 2026-12-26 from GitHub labels.
<!-- issues:end -->

