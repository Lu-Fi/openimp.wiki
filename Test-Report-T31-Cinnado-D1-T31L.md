# Test report: T31 Cinnado D1 (T31L, sc2336)

Public test report. All results are from the OpenIMP / open-tx-isp campaign, each line carries its source. State = merged `next`/`aperto` unless marked *pending*. Index: [Test Reports](Test-Reports). Rules: [Release Gates](Release-Gates).

## Hardware

- SoC T31L, sensor sc2336, Wi-Fi ATBM6031(X). Flash: not recorded here. 6 devices of this model are in the fleet; 5 were sampled.

## Firmware

- Profile `cinnado_d1_t31l_sc2336_atbm6031` / `..._atbm6031x`, kernel 3.10.14, open stack fleet image.

## Stacks tested

OpenIMP + open-tx-isp with timps. Vendor comparisons for T31 use the box camera ([Test-Report-T31-Wuuk-Y0510](Test-Report-T31-Wuuk-Y0510)); several devices of this model served as apitest cameras.

## Results

- Fleet sampler 2026-11-07..2026-12-08, 5 devices: 0 unplanned reboots, 0 oops each (`docs/status/soak.json`; sampler data, not a gate soak).

## Known issues

- [#94](https://github.com/Lu-Fi/openimp/issues/94) T31L reset after 52 h (closed 2026-11-07 after a 3 h debug-kernel stress without reset)

## Adaptations made

- None specific to this model.

## Not tested

- Light box on this model, per-device soak with release image.

**Date of the evidence:** 2026-11-07..12-08 (sampler)
