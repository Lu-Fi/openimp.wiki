# Test report: T23 Cinnado D1 (T23N, sc2336)

Public test report. All results are from the OpenIMP / open-tx-isp campaign, each line carries its source. State = merged `next`/`aperto` unless marked *pending*. Index: [Test Reports](Test-Reports). Rules: [Release Gates](Release-Gates).

## Hardware

- SoC T23N, sensor sc2336, Wi-Fi ATBM6012BX. 1 device tested. Flash: not recorded here.

## Firmware

- Profile `cinnado_d1_t23n_sc2336_atbm6012bx`, kernel 3.10.14, open stack fleet image.

## Stacks tested

OpenIMP + open-tx-isp with timps; no vendor comparison on this model.

## Results

- Fleet sampler 2026-11-08..2026-12-08: 0 unplanned reboots, 0 oops (`docs/status/soak.json`; sampler data, not a gate soak).

## Known issues

- None specific to this model.

## Adaptations made

- None known.

## Not tested

- Light box, vendor comparison (T23 gate: [Test-Report-T23-Tapo-C500](Test-Report-T23-Tapo-C500)).

**Date of the evidence:** 2026-11-08..12-08 (sampler)
