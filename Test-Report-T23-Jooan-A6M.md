# Test report: T23 Jooan A6M (T23N, sc1a4t)

Public test report. All results are from the OpenIMP / open-tx-isp campaign, each line carries its source. State = merged `next`/`aperto` unless marked *pending*. Index: [Test Reports](Test-Reports). Rules: [Release Gates](Release-Gates).

## Hardware

- SoC T23N, sensor sc1a4t, Wi-Fi ATBM6012BX, flash 8 MB, small cube body. 1 device tested. Audio / IR-cut: not recorded here.

## Firmware

- Profile `jooan_a6m_t23n_sc1a4t_atbm6012bx`, kernel 3.10.14.

## Stacks tested

OpenIMP + open-tx-isp (open stack, streamer timps) and the vendor libimp + vendor tx-isp module as reference (vendor reference loaded for the comparison only).

## Results

- Kernel oops in the MXU2 context restore after 18 h on this model was found and fixed ([#229](https://github.com/Lu-Fi/openimp/issues/229), closed 2026-11-07).
- Fast start (vendor frame-channel prime + buffer adoption, opt-in `fast_start=1`): first snapshot 459-470 ms vs 579-589 ms after module load ([#1173](https://github.com/Lu-Fi/openimp/issues/1173), closed; [T23 fast start](https://github.com/Lu-Fi/open-tx-isp/blob/next/docs/T23_FAST_START.md)).
- No light-box run and no gate soak on this model; the T23 gate uses the Tapo C500 ([Test-Report-T23-Tapo-C500](Test-Report-T23-Tapo-C500)).

## Known issues

- [#229](https://github.com/Lu-Fi/openimp/issues/229) MXU2 oops (closed); [#1173](https://github.com/Lu-Fi/openimp/issues/1173) fast start (closed)

## Adaptations made

- Wi-Fi module GPIO toggled on load ({C('80797ea13')}), mic high-pass filter ({C('54ac12d10')}), rmem 16 MB ({C('b3bca646a')}), sc1a4t 30 fps SDK pin ({C('289ec4f05')}): all merged upstream before our campaign, listed for completeness.

## Not tested

- Light box, 72 h soak, kernel 7.x.

**Date of the evidence:** 2026-11 (#229), 2026-12-03 (#1173 tests)
