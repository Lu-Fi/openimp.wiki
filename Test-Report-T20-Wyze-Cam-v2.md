# Test report: T20 Wyze Cam v2 (T20X, jxf23)

Public test report. All results are from the OpenIMP / open-tx-isp campaign, each line carries its source. State = merged `next`/`aperto` unless marked *pending*. Index: [Test Reports](Test-Reports). Rules: [Release Gates](Release-Gates).

## Hardware

- SoC T20X, sensor jxf23, Wi-Fi RTL8189FTV, flash 16 MB. PTZ no. Audio, IR-cut: not recorded here.

## Firmware

- Profile `wyze_cam2_t20x_jxf23_rtl8189ftv`, kernel 3.10.14. A kernel 7.x open-stack profile `..._k7_open` exists as *pending* work.

## Stacks tested

OpenIMP + open-tx-isp (open stack, streamer timps) and the vendor libimp + vendor tx-isp module as reference (vendor reference loaded for the comparison only).

## Results

- Light box gate run 2026-11-26/27: 5000 K better 8 (1 beyond vendor) / equal 146 / worse 0, 3000 K 7 / 1 / 144 / 0 ([5000 K report](https://lu-fi.github.io/openimp/lightbox/wyze-t20x-jxf23-kajplats-gate-1127-2026-11-27-5000.html), [3000 K report](https://lu-fi.github.io/openimp/lightbox/wyze-t20x-jxf23-kajplats-gate-1127-2026-11-27-3000.html)). Re-rated 2026-12-14 both still pass, worse 0 ([5000 K re-rated](https://lu-fi.github.io/openimp/lightbox/wyze-t20x-jxf23-kajplats-gate-1127-2026-11-27-5000-rerated-1214.html)). Gate counts are better / (of which beyond vendor) / equal / worse against the vendor stack in the same box. On 2026-12-14 the reports were re-rated under stricter rules ([#1465](https://github.com/Lu-Fi/openimp/issues/1465)); the re-rated pages are linked where they differ.
- 72 h soak 2026-12-05..08: 0 unplanned reboots, 0 oops (`release.yaml`, `lightbox_soak`; first attempt 12-02 stopped for Wi-Fi/AP timeouts).
- Since 2026-12-14 the camera also runs kernel 7.x development images; driver rebind and reload tests there produced oopses that were tracked and fixed ([#1602](https://github.com/Lu-Fi/openimp/issues/1602)). They are not part of the 3.10 soak above.
- Earlier box runs 2026-11-08..10 and 2026-11-21 are in the report list of the repository (`docs/lightbox/`).

## Known issues

- [#946](https://github.com/Lu-Fi/openimp/issues/946) jxf23 5000 K AE overshoot after lamp switch (closed)
- [#230](https://github.com/Lu-Fi/openimp/issues/230) fair vendor-vs-open pass on every SoC (open umbrella)

## Adaptations made

- IPU mid-frame wedge mitigation on kernel 3.10 (fast detect, reset, retry): [`ea08985c0`](https://github.com/Lu-Fi/thingino-firmware/commit/ea08985c0), merged. Why: T20 IPU could wedge mid-frame.
- T10/T20 presets 20 fps and 16k audio bitrate ([`cc9524433`](https://github.com/Lu-Fi/thingino-firmware/commit/cc9524433), merged). Why: lower CPU load on small SoCs.
- Kernel 7.x: T20 open-tx-isp port [`e13975a4d`](https://github.com/Lu-Fi/thingino-firmware/commit/e13975a4d) and profile `wyze_cam2_t20x_jxf23_rtl8189ftv_k7_open` [`3cb239c29`](https://github.com/Lu-Fi/thingino-firmware/commit/3cb239c29), *pending*.

## Not tested

- Kernel 7.x open stack on this model (pending).

**Date of the evidence:** 2026-11-26/27 (box), 2026-12-05..08 (soak)
