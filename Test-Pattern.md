# Test pattern

OpenIMP can feed a synthetic picture of known content into the pipeline (or switch the sensor's own
test pattern on), so encoder, scaler, rotation, JPEG, IVS and ISP can be checked against an ideal
picture without a scene. Extension beyond the vendor IMP API, default off, all SoCs.

![Logo preview (synthetic)](images/testpattern-logo-preview.png)

| Mode | Picture | Covers |
|---|---|---|
| 0 | off | - |
| 1 | ramp, checkerboard, colour bars, logo | after the ISP: scaler, rotation, OSD, encoder, JPEG |
| 2 | mode 1 + moving square + frame counter | drops, duplicates, reordering, smearing, rate control |
| 3 | grey, noise, counter, objects of given size/contrast/speed | motion detection (IVS input) |
| 4 | the sensor's own test pattern | through the whole ISP (AE/AWB hold optional) |
| 5 | pattern written into the ISP (T21, T23, T31, T40, T41, beyond vendor) | behind the ISP front half: MDNS, BCSH, scaler, encoder, OSD |
| 6 | the ISP's own picture at the ISP input (T10, T20: the Apical test generator; T41: the RAW ring); parameter `isp_pattern` 1..4 (flat field, horizontal bands, vertical bands, vertical bars; default 4) | through the whole ISP (BLC, LSC, demosaic, WB, CCM, gamma, NR, scaler, encoder) with a sensor-independent picture |

Use: `OpenIMP_TestPattern_Set(mode, &params)` / `_Get` from `openimp_testpattern.h` (ABI 1, detect with
`OpenIMP_Cap_TestPattern`), from outside with `OPENIMP_TEST_PATTERN_CTL=<socket>` and
`tpctl set <mode> key=value ...` (e.g. `tpctl set 4 ae_hold=1 awb_hold=1`), start value
`OPENIMP_TEST_PATTERN`. timps 1.10.3+ offers it as `/control testpattern` and WebUI buttons.
`OpenIMP_TestPattern_Supported(mode)` answers 1/0 without switching (modes 0-3 always, mode 4 with a sensor table entry, mode 5 on T21, T23, T31, T40 and T41, mode 6 on T10, T20 and T41), so a UI can grey out switches. Other start variables: `OPENIMP_TEST_PATTERN_STEP`, `_NOISE`, `_EVENTS` (script for mode 3), `OPENIMP_TP_LOGO` (0/1). Host tools compare decoded streams with the ideal picture (PSNR, SSIM, colour bars, counter, position).

## Mode 5 (T21, T23, T31, T40, T41): picture inside the ISP

`OpenIMP_TestPattern_Set(OPENIMP_TP_ISP_MID, NULL)` or `tpctl set 5` writes the mode 1 pattern into the ISP's temporal-denoise reference frame once per frame and holds the reference weight at 1.0, so the picture runs through MDNS, BCSH, scaler and encoder with no driver change beyond the optional parameter `mdns_ref_hold` (set to 1 while mode 5 is active, so the driver itself keeps the weights; without it OpenIMP writes the weight registers every frame). Sensor frames keep flowing. Leaving the mode restores the weights. Device-tested on T23 (luma SSIM mean 0.967 against the ideal picture over 100 frames, chroma only partly); other SoCs return ENOTSUP. The vendor library has no equivalent.

Mode 4 on T20/T21 with the jxf23 sensor: the SDK sensor driver clears the test bit when the gain changes, so OpenIMP re-asserts it until it has held for 4 polls (up to 4 s).

T40 and T41 (2026-11-11, #103): the picture is drawn once into the 7 MB / 12 MB MDNS reference and the block keeps it (gate, weight and ramp fields set to 0xff, set again from the frame tick when the driver rewrote them; a worker thread redraws it after a stream restart; T40 also clears the coded-reference bit while the mode runs). T41 uses the open-tx-isp parameter `mdns_ref_hold`. Mode 0 gives the live stream back. A mode-5 hold left by a process that died is cleared at `IMP_ISP_EnableTuning` (#347).

## Mode 6 (T10, T20, T41): the ISP's own picture at the ISP input

`OpenIMP_TestPattern_Set(OPENIMP_TP_ISP_IN, &params)` or `tpctl set 6 isp_pattern=N` puts a picture of known content in front of the ISP, so BLC, LSC, demosaic, white balance, colour matrix, gamma, noise reduction, scaler and encoder all see a sensor-independent input (the sensor keeps running; AE, AWB and the streamer's day/night logic keep running on the picture, and the colours show in day mode only). Other SoCs answer `ENOTSUP` (T30 and T40 by decision: no usable generator; T21, T23, T31 have none in the vendor drivers).

- **T10, T20:** the Apical core's video test generator, switched with the driver's own tuning control "Test pattern" (V4L2 `0x98e906`; the stock libimp never sends it). Patterns: 1 flat field, 2 four horizontal bands with a gradient, 3 four vertical bands with a gradient, 4 vertical bars. Device-tested on a T20 (jxf23) and a T10 (3 cycles of all four patterns plus mode 0, expected pictures with identical statistics, the live scene back after mode 0, 0 oopses).
- **T41:** the library drives the vendor RAW ring (`IMP_ISP_RAW_RwControl` path, RAW8, one buffer, 4.7 MB of rmem at 2880x1620) and overwrites every RAW frame with the picture in the sensor's Bayer order. The output rate halves while the mode runs (as with the vendor ring). `EBUSY` while an application ring runs; `IMP_ISP_RAW_RwControl` ENABLE returns -4091 while mode 6 holds the ring; needs open-tx-isp with `t41_raw_ring=1` (default). Device-tested on a T41 (gc5603, 3 cycles, 0 oopses).

## Status per SoC

✅ device-tested, 🔧 implemented, untested, ⏳ in progress, ❌ not possible per hardware test, ❓ open

| Function | T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|---|---|---|---|---|---|---|---|---|
| Mode 1 pattern | ✅ | ✅ | ✅ | ✅ | 🔧 | ✅ | ✅ | ✅ |
| Mode 2 moving | ✅ | 🔧 | ✅ | ✅ | 🔧 | ✅ | ✅ | 🔧 |
| Mode 3 motion test | ✅ (objects shown) | 🔧 | ✅ | ✅ | 🔧 | ✅ | ✅ | 🔧 |
| Mode 4 sensor pattern | 🔧 (jxh42) | ✅ | ✅ (sensor exposure hold) | ✅ | 🔧 | 🔧 (register by hand ✅) | ⏳ | 🔧 sc5336 / ❓ gc5603 |
| Mode 5 ISP-middle | not supported | not supported | ✅ (Y 0.85 / UV 0.89-0.90) | ✅ (Y 0.95-0.96 / UV 0.96-0.98) | not supported | ✅ (Y 0.89 / UV 0.96-0.98) | ✅ night (Y 0.84 / UV 0.87) | ✅ night (Y 0.92 / UV 0.87; colour at maximum gain in the dark open) |
| Mode 6 ISP-input picture | ✅ Apical generator (3 cycles) | ✅ Apical generator (jxf23, 3 cycles) | not supported | not supported | not supported | not supported | not supported | ✅ RAW ring (gc5603, 3 cycles) |

Known limits: static appearing objects in mode 3 are not detected by design (motion v2 ignores them),
objects larger than a grid cell (> 60 px at 640x360) are not drawn, jxf23 needs the AE hold,
gc5603 has no known pattern register, the motion test has no real sensor noise.
Cost: about +8 KB xz on libimp.

Full description: [docs/TESTPATTERN.md](https://github.com/Lu-Fi/openimp/blob/next/docs/TESTPATTERN.md).
