# Test report: T41 Vanhua T55A (T41LQ, gc5603)

Public test report. All results are from the OpenIMP / open-tx-isp campaign, each line carries its source. State = merged `next`/`aperto` unless marked *pending*. Index: [Test Reports](Test-Reports). Rules: [Release Gates](Release-Gates).

## Hardware

- SoC T41LQ, sensor gc5603, Ethernet, flash 16 MB NOR, speaker no, microphone no. 1 device tested.

## Firmware

- Profile `vanhua_t55a_t41lq_gc5603_eth` (`configs/cameras-exp`), kernel 4.4.94 (merged); 7.4 profile with V4L2 sensor driver merged upstream ([`1b33ef4df`](https://github.com/Lu-Fi/thingino-firmware/commit/1b33ef4df)).

## Stacks tested

OpenIMP + open-tx-isp (open stack, streamer timps) and the vendor libimp + vendor tx-isp module as reference (vendor reference loaded for the comparison only). Ran the vendor stack until 2026-11-07, then the open stack.

## Results

- Open stack from a flashed image since 2026-11-07; reload verified 10/10, tuning and driver controls device-tested ([Per-SoC Status](Per-SoC-Status)). Audio only at API level (no hardware).
- No light-box run on this model (T41 box camera: [Test-Report-T41-Cinnado-D1-T41NQ](Test-Report-T41-Cinnado-D1-T41NQ)); no gate soak.

## Known issues

- [#656](https://github.com/Lu-Fi/openimp/issues/656) soak: device offline after 2026-11-15 (closed); [#465](https://github.com/Lu-Fi/openimp/issues/465) different snapshot sizes with a locally built ko (closed); [#423](https://github.com/Lu-Fi/openimp/issues/423) AF statistics apitest label (closed)

## Adaptations made

- gc5603 clock names and fps limits ([`e85c4d9b6`](https://github.com/Lu-Fi/thingino-firmware/commit/e85c4d9b6)), merged. Why: sensor did not start properly on T41.
- timps i2c address default and T41LQ memory split ([`f06cabdec`](https://github.com/Lu-Fi/thingino-firmware/commit/f06cabdec), [`3597a4f4e`](https://github.com/Lu-Fi/thingino-firmware/commit/3597a4f4e)), rmem 25M ([`24ec28c74`](https://github.com/Lu-Fi/thingino-firmware/commit/24ec28c74)). Why: 64 MB board layout.
- gc5603 tuning-file fix (open-tx-isp README).

## Not tested

- Audio (no hardware), light box, soak.

**Date of the evidence:** 2026-11-07..2026-11-15
