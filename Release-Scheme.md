# Release scheme

Both repositories (OpenIMP and open-tx-isp) use the same scheme. Not to be confused with thingino-firmware's own branch `aperto`, which pins the revisions described here.

| Ref | Purpose |
|---|---|
| `main` | the original author's line (opensensor) or the fork's default branch (Lu-Fi); not the tested stack |
| `next` | integration branch in the Lu-Fi forks: tracks the tested aggregate; fast-forward only |
| `aperto` | the released open stack (opensensor repositories, mirrored in the Lu-Fi forks): fast-forward only from `next`; every commit was flashed and checked on cameras |
| tags `vYYYY.MM.DD` (and `-rcN`) | date tags, so thingino can pin a tag instead of a SHA on a moving branch |

## Current state: RC3 tagged and released

The newest tag is the release candidate **`v2026.11.07-rc3`** (2026-11-07), the same tag in OpenIMP and open-tx-isp, RC3 gate green (2017 of 2017 streamer-function cells on T10, T20, T21, T23, T30, T31, T40 and T41). Release note: [docs/releases/RC3.md](https://github.com/Lu-Fi/openimp/blob/next/docs/releases/RC3.md); GitHub releases on Lu-Fi and opensensor. thingino-firmware: upstream `aperto` and `ciao` (and the Lu-Fi `aperto`) pin both packages to `v2026.11.07-rc3` (timps v1.12.1 since RC3, v1.12.0 at the release); pull request [#1945](https://github.com/themactep/thingino-firmware/pull/1945) was merged on 2026-11-07.

The previous tag is **`v2026.10.25-rc2`** (2026-10-25): OpenIMP `e4d11eee` (code next 7c30aa99 plus documentation), open-tx-isp `e4c2b1da` (code next 1bf4549d plus documentation); 278 and 636 commits since RC1; the code ran on all 19 test cameras. Release note: [RELEASE_NOTES_RC2.md](https://github.com/Lu-Fi/openimp/blob/next/docs/RELEASE_NOTES_RC2.md). Use matching tags of both repositories.

Next steps are gates, not dates ([Release Gates](Release-Gates)):

- **RC3 (reached, tagged 2026-11-07):** every vendor function a streamer calls works on T10, T20, T21, T23, T30, T31, T40 and T41 (2017 of 2017 cells).
- **Release 1:** RC3 published, then the image built from the RC3 tag runs 3 days (72 h) on the fleet (at least one camera per SoC, 0 unplanned reboots, 0 oopses) and every gate SoC has one green light-box run (since 2026-11-21, #760; before: 14 days).

**Upgrade notes RC1 to RC2** (changed defaults, full table in the release note): `t41_defog=1`; T41/T40 bring-up parameters only with `TX_ISP_T41_BRINGUP_PARAMS=y` / `TX_ISP_T40_BRINGUP_PARAMS=y` (scripts that set such parameters must be updated); `t31_awb_impl=2`; `fcrop_upscale_pct=100` (T31); `t40_dmsc_follow=1`; T40/T41 default stream-buffer count 4 to 2; `OpenIMPEncoderTelemetry` is versioned (rebuild streamers built against the unversioned layout); T23 OEM Helix bridge off; `OPENIMP_LOG_LEVEL` default 5. Module and library must come from the same tag. **Known RC2 limitations:** T31 long-term stability (one unexplained reboot 2026-10-17), T40 manual CCM effect small and sharpness 4-5 % below the vendor, T21 VIC quiesce QEMU-tested only.

## RC1 state (history)

The first tag is the release candidate **`v2026.10.11-rc1`** (2026-10-11), set on both repositories:

| Repository | Tag points at | Branch |
|---|---|---|
| OpenIMP | `fe9307c` (agg-35 687a68e4 + RC1 documentation) | `next` (Lu-Fi) and `aperto` (opensensor) are at the tag |
| open-tx-isp | `191be6c5` (driver 6e464ac7 + RC1 documentation) | `next` (Lu-Fi) and `aperto` (opensensor) are at the tag |

Release pages: [openimp](https://github.com/Lu-Fi/openimp/releases/tag/v2026.10.11-rc1), [open-tx-isp](https://github.com/Lu-Fi/open-tx-isp/releases/tag/v2026.10.11-rc1). Supported SoCs: release T10, T20, T21, T23, T31; experimental T30, T40, T41. After RC1 the next work (agg-36: T40 rate control and H.265, further vendor-API gaps, T41 mask/zoom) goes through `next` and reaches `aperto` after its own soak.

Development and the device-test campaign run in the Lu-Fi forks (integration branch `next`, topic branches `claude/<topic>`); tested work reaches `aperto` after a clean soak.

## For packagers

- Pin `OPENIMP_VERSION` and `OPEN_TX_ISP_VERSION` in the thingino package files (`package/openimp/openimp.mk`, `package/open-tx-isp/open-tx-isp.mk`) to the tag (or a full commit SHA on `aperto`).
- Always pin both packages to matching revisions of the same release: the driver and the library share ABI details (control IDs, ioctl layouts, rmem handling).
- Flash complete OTA images when changing either revision.

## Aggregates

During the test campaign, tested combinations were named "all-N" and later "agg-N" (RC1 is agg-35). An aggregate is a set of branches merged into one commit per repository, flashed on the test cameras and soak-tested before it was released.
