# Release gates

Since 2026-10-26 the rules for the next releases are machine-readable (`docs/status/release.yaml` in OpenIMP `next`) and the generated feature matrix shows their state. The user decision behind them: a release is not a date, it is a state that is measured.

Where to look:

- **Generated matrix with the gate section:** https://lu-fi.github.io/openimp/feature-matrix.html (hover or click a cell for state, evidence and issue) and `docs/FEATURE_MATRIX.md` in the repository.
- **Project board:** https://github.com/users/Lu-Fi/projects/1 (gaps, bugs and progress are public GitHub issues in Lu-Fi/openimp; milestones **RC3** and **Release 1**; an open issue labelled `type:wip` is a construction sign in the matrix). Tracking issue: [#107](https://github.com/Lu-Fi/openimp/issues/107).
- **Rule files:** `docs/status/release.yaml` (gates), `docs/status/features.yaml` (46 features x SoCs), `docs/status/issues.json`, `docs/status/soak.json`; `make status-check` validates them.

## Gate SoCs

T10, T20, T21, T23, T30, T31, T40, T41 for RC3. T32 and T33 joined the Release 1 gate on 2026-11-25 (user decision; both run the open stack on hardware, T32 PRJ007 module and T33L module; light box and 72 h are open for them). T30 joined the gate on 2026-11-03 (a T30X lab camera exists now; every T30 cell must be verified on the device).

## RC3

**Every vendor function that a streamer (timps, prudynt, raptor) calls works on every gate SoC.** "Works" means the API matrix cell is `dev`, `dev+`, `run`, `rt` or a vendor no-op that OpenIMP matches (see [Testing](Testing) for the evidence levels). The streamer call sets are the "Used by" data of `docs/api_evidence.json`; fleet runs are in `docs/api_run.json`.

State of `next` on 2026-11-07 (unchanged on 2026-11-14): **the RC3 gate is GREEN**: 2017 of 2017 streamer-function cells work (T30 230/230 since the T30X lab-camera batches), no open issue with severity critical or high, and the RC3 milestone is empty. The last blockers were closed on 2026-11-07: #84 (T40 fair comparison pass, vendor-equal), #94 and #108 (unexplained resets, closed after 3 h of debug-kernel stress without a reset by user rule; a recurrence re-opens them), #213 and #219. The generated list is in the "Release gates" section of the [feature matrix](https://github.com/Lu-Fi/openimp/blob/next/docs/FEATURE_MATRIX.md).

| SoC | works | missing |
|---|--:|--:|
| T10 | 228/228 | 0 |
| T20 | 228/228 | 0 |
| T21 | 252/252 | 0 |
| T23 | 290/290 | 0 |
| T30 | 230/230 | 0 |
| T31 | 319/319 | 0 |
| T40 | 217/217 | 0 |
| T41 | 253/253 | 0 |

**RC3 is tagged and released: `v2026.11.07-rc3` (2026-11-07)**, same tag in OpenIMP and open-tx-isp; release note [docs/releases/RC3.md](https://github.com/Lu-Fi/openimp/blob/next/docs/releases/RC3.md), [GitHub release](https://github.com/Lu-Fi/openimp/releases/tag/v2026.11.07-rc3). Release 1 counts 14 days from the image built from the RC3 tag. Some cells count as working at the evidence level "API round trip" (for example `DMIC_*` on T31, T40 and T41) or as a matched vendor no-op; the matrix shows which. The ISP bypass is one of the matched cases: on T21, T23 and T31 `SetISPBypass(ENABLE)` (full ISP, the streamer's start-up call) is a no-op returning 0 and `DISABLE` (the real bypass) is refused with -1 like the vendor T21 library (issues 119 and 126); on T10 and T20 the mode goes to the driver like the vendor library (camera-proven); on T41 Set 0 works and Set 1 is refused with -1 (issue 125). A working real bypass on T21, T23 and T31 is issue 129: a vendor reference from a T31L camera shows it works there (raw frames bypass the ISP core when `DISABLE` precedes the channel setup), the bypass graph is an optional, large, long-term item without a consumer. State 2026-11-02: #65 and #76 (AE / AWB algorithm callbacks on T40 and T41) are closed.

## Light-box gate state (2026-11-27)

Per gate SoC one published light-box report where the open stack is vendor-equal or better with no open-only fail rows (`lightbox_runs` in `docs/status/release.yaml`):

| SoC | Report | Result |
|---|---|---|
| T10 | 2026-11-24..26, 5000 K + 3000 K | GATE PASS (3000 K: one row accepted by the user, #230) |
| T20 | 2026-11-26/27, 5000 K + 3000 K | GATE PASS (5000 K: 9 better incl. 1 beyond the vendor, 146 equal, 0 worse; 3000 K: 8 better, 144 equal, 0 worse) |
| T21 | 2026-11-23/24, 5000 K + 3000 K | GATE PASS |
| T23, T30, T31, T40, T41, T32, T33 | none yet | open |

## Board statuses

The project board (https://github.com/users/Lu-Fi/projects/1) has the statuses Todo, In progress, **Monitoring**, **Waiting**, Review and Done. **Monitoring** means diagnostics are running and the issue waits for the next event of its kind (for example an unexplained reset; #94 and #108 were such issues until they were closed on 2026-11-07). **Waiting** means the issue is blocked from outside, for example on test hardware or a measurement setup (for example a light-box A/B, as for #84 until it was closed on 2026-11-07); the issue comment says what it waits for. Both kinds stay open and still count for the gates above.

## Release 1

RC3 is green (reached) **and published (tag)**, and the image built from that tag then runs for at least **3 days (72 h) without a reset on the fleet**, and every gate SoC has **one green light-box run** (decision 2026-11-21, #760; before it the gate was 14 days):

- per gate SoC one published light-box report under `docs/lightbox/` in which the open stack is vendor-equal or better and has no open-only fail rows (the `lightbox_runs` map in `docs/status/release.yaml`; a row where only the vendor fails does not count against the open stack),

- at least 1 camera per gate SoC reaches the 3 stable days (72 h) (a SoC is as good as its best camera),
- 0 unplanned reboots and 0 kernel oopses in the counted window,
- a reset is an unplanned reboot, an oops or a new image, and restarts the counter,
- planned flashes and tests are excluded only if the camera's status log marks the line as "planned".

Release 1 = RC3 tag + 72 h on the fleet and one green light-box run per SoC, for the eight gate SoCs (changed on 2026-11-21 from 14 days, #760). RC3 was published on 2026-11-07 (`rc3_tag: v2026.11.07-rc3` in `docs/status/release.yaml`); the stable-days counter runs on the image built from that tag once it is entered as `release_image` and the soak sampler logs it. Current state: section "Release gates" of the [feature matrix](https://lu-fi.github.io/openimp/feature-matrix.html). The soak data is refreshed daily (`make status-soak`). **State 2026-11-14 (soak as of 06:59): Release 1 is not started and red**: `release_image` is not set yet (no image built from the RC3 tag is entered), so no camera counts days on it, and 0 of the 8 gate SoCs had reached the stable days then (the threshold is 3 days since 2026-11-21) and no light-box run is entered yet. RC3 itself stays green (2017 of 2017 cells, 0 critical/high issues, RC3 milestone empty).

## State 2026-12-12

- **Soak rule (user decision 2026-12-11):** a completed clean soak (at least 72 h, 0 unplanned reboots, 0 oops) passes for good. Later images or tests on that camera do not reset it and the camera is free for other work.
- **Release 1 per SoC (light-box run + soak of the box camera):** soak passed on T10, T20, T21, T23 and T31; T41 has a green box run and its soak started 2026-12-11; T32 has a green box run (2026-12-11, GATE PASS: better 9 incl. 2 beyond vendor, equal 99, worse 0) and its soak is still to come; T30, T33 and T40 have no green box run yet.
- **RC3 gate:** all streamer-used function cells work on all ten SoCs; the red light is only the open high-severity issues (see the generated matrix).
- The generated tables stay the reference: https://lu-fi.github.io/openimp/feature-matrix.html.

## How a user can help

Run the device test app on a camera of your SoC ([Testing](Testing)) and attach `apitest.json` to an issue: a PASS on a camera turns a cell from "implemented, not device-tested" into evidence.
