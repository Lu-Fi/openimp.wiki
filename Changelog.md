# Changelog

The full, dated change log of the test campaign (since 2026-09-30) is kept with the project documentation as `OPEN_STACK_CHANGELOG.md`, next to the feature matrix (`FEATURE_MATRIX.md`), `OPENIMP_BEYOND_VENDOR.md` and `OPENIMP_SOC_DIFFS.md`. This page is a summary.

## State on 2026-10-04

All six test cameras run the open kernel driver, OpenIMP and timps: cam-A (T31), cam-B (T23), cam-C (T20), cam-D (T21), cam-E (T10) and cam-F (T41). Five of them were flashed with the "all-21" aggregate (open-tx-isp and OpenIMP `next`, full OTA): 30/30 snapshots and 0 oops on every camera. cam-F (T41) runs a separate image revision. No Ingenic or neo helper libraries remain on the images (T23 also needs no vendor helper process).

## Highlights by area

**OpenIMP**
- Real HEVC on T31; hardware JPEG on T31; native Helix encoder on T23 without vendor code.
- Capped rate-control modes, Allegro RC core on T31, vendor-identical OEM controllers on T10/T20, eprc on T21/T23.
- Real motion detection on T20/T21/T30; opt-in motion v2.
- OSD on T20/T21 (IPU hook); real AECM echo cancellation on T31; software rotation on T31.
- Binaries 40-50 % smaller than the vendor library; rmem peak logging and shortfall hints.

**open-tx-isp**
- Lifecycle hardening (locking, use-after-free, STREAMOFF races, bounded tuning access) on all SoCs; module reload clean on every SoC including T41.
- Exposure readback, tuning controls wired (T23 about 45 control IDs), unknown IDs rejected.
- T21: stock AE and ADR lifted instruction by instruction; T23 vendor AE lifted (default on); T20 simple AE/AWB; T41 gc5603 tuning fix.
- Modules smaller than the vendor ones on T23 and T31; 8 MB MMAP pool optional on T10/T20.
- Sensor module pinned while the ISP is open; sensor registry under `/proc/jz/sensor`.

**thingino integration**
- ISP stack choice (`THINGINO_ISP_OPEN`), optional boot guard package, guarded `fw_setenv` for T41.

## Known open items

T23 sporadic Helix errno=5 and rare unexplained hangs; T41 flip, day/night and AE/AWB quality, short IVS gaps; real WDR on T23; T10 image controls undocumented. See the feature matrix for the current table.
