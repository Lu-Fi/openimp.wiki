# Test report: T20 Wyze Cam Pan v1 (T20X, jxf22)

Public test report. All results are from the OpenIMP / open-tx-isp campaign, each line carries its source. State = merged `next`/`aperto` unless marked *pending*. Index: [Test Reports](Test-Reports). Rules: [Release Gates](Release-Gates).

## Hardware

- SoC T20X, sensor jxf22, PTZ yes. Wi-Fi chip, flash: not recorded here. 1 device tested.

## Firmware

- Profile `wyze_campan1_t20x` (jxf22 variant), kernel 3.10.14, open stack image of the fleet.

## Stacks tested

OpenIMP + open-tx-isp with timps (fleet image); no vendor comparison on this model.

## Results

- Fleet sampler 2026-11-07..2026-11-29: 0 unplanned reboots, 0 oops (`docs/status/soak.json`; sampler data, not a gate soak).

## Known issues

- None specific to this model.

## Adaptations made

- None known.

## Not tested

- Light box, vendor comparison, 72 h gate soak (the T20 gate is covered by the Wyze Cam v2, [Test-Report-T20-Wyze-Cam-v2](Test-Report-T20-Wyze-Cam-v2)).

**Date of the evidence:** 2026-11-07..29 (sampler)
