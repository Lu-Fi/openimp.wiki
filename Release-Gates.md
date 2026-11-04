# Release gates

Since 2026-10-26 the rules for the next releases are machine-readable (`docs/status/release.yaml` in OpenIMP `next`) and the generated feature matrix shows their state. The user decision behind them: a release is not a date, it is a state that is measured.

Where to look:

- **Generated matrix with the gate section:** https://lu-fi.github.io/openimp/feature-matrix.html (hover or click a cell for state, evidence and issue) and `docs/FEATURE_MATRIX.md` in the repository.
- **Project board:** https://github.com/users/Lu-Fi/projects/1 (gaps, bugs and progress are public GitHub issues in Lu-Fi/openimp; milestones **RC3** and **Release 1**; an open issue labelled `type:wip` is a construction sign in the matrix). Tracking issue: [#107](https://github.com/Lu-Fi/openimp/issues/107).
- **Rule files:** `docs/status/release.yaml` (gates), `docs/status/features.yaml` (45 features x SoCs), `docs/status/issues.json`, `docs/status/soak.json`; `make status-check` validates them.

## Gate SoCs

T10, T20, T21, T23, T30, T31, T40, T41. T32 and T33 are not part of RC3 or Release 1. T30 joined the gate on 2026-11-03 (a T30X lab camera exists now; every T30 cell must be verified on the device).

## RC3

**Every vendor function that a streamer (timps, prudynt, raptor) calls works on every gate SoC.** "Works" means the API matrix cell is `dev`, `dev+`, `run`, `rt` or a vendor no-op that OpenIMP matches (see [Testing](Testing) for the evidence levels). The streamer call sets are the "Used by" data of `docs/api_evidence.json`; fleet runs are in `docs/api_run.json`.

State of `next` on 2026-11-04 (afternoon): with T30 in the gate, 1921 of 2017 streamer-function cells work and 96 are missing, all on T30 (device-verified so far: 134 of 230; on 2026-11-03 evening it was 1907 of 2017); the other seven SoCs are complete. Before T30 joined: all 1787 streamer-function cells worked (T40 `SetScalerLv` #169 and `SetGammaAttr` #167 passed again in the agg59 and agg60 device runs; the blockers left are #84 (paused until the light measurement box exists) and the unexplained resets #94 and #108), and since 2026-10-30 the RC3 gate has two more conditions: **no open issue with severity critical or high and no open issue in the RC3 milestone. The gate is RED (3 blocking issues (2 critical, 1 high; as of 2026-11-03))**; the generated list is in the "Release gates" section of the [feature matrix](https://github.com/Lu-Fi/openimp/blob/next/docs/FEATURE_MATRIX.md).

| SoC | works | missing |
|---|--:|--:|
| T10 | 228/228 | 0 |
| T20 | 228/228 | 0 |
| T21 | 252/252 | 0 |
| T23 | 290/290 | 0 |
| T31 | 319/319 | 0 |
| T40 | 217/217 | 0 |
| T41 | 253/253 | 0 |

**RC3 is not tagged yet.** Next steps: build an RC3 candidate image, run it for one night of soak, then tag RC3. Some cells count as working at the evidence level "API round trip" (for example `DMIC_*` on T31, T40 and T41) or as a matched vendor no-op; the matrix shows which. The ISP bypass is one of the matched cases: on T21, T23 and T31 `SetISPBypass(ENABLE)` (full ISP, the streamer's start-up call) is a no-op returning 0 and `DISABLE` (the real bypass) is refused with -1 like the vendor T21 library (issues 119 and 126); on T10 and T20 the mode goes to the driver like the vendor library (camera-proven); on T41 Set 0 works and Set 1 is refused with -1 (issue 125). A working real bypass on T21, T23 and T31 is issue 129: a vendor reference from a T31L camera shows it works there (raw frames bypass the ISP core when `DISABLE` precedes the channel setup), the bypass graph is an optional, large, long-term item without a consumer. State 2026-11-02: #65 and #76 (AE / AWB algorithm callbacks on T40 and T41) are closed.

## Board statuses

The project board (https://github.com/users/Lu-Fi/projects/1) has the statuses Todo, In progress, **Monitoring**, **Waiting**, Review and Done. **Monitoring** means diagnostics are running and the issue waits for the next event of its kind (for example the unexplained resets #94 and #108). **Waiting** means the issue is blocked from outside, for example on test hardware or a measurement setup (a light box A/B for #82 and #84, a board with a running RTC for #80); the issue comment says what it waits for. Both kinds stay open and still count for the gates above.

## Release 1

RC3 is green (reached) **and published (tag)**, and the image built from that tag then runs for at least **14 days without a reset on the fleet**:

- at least 1 camera per gate SoC reaches the 14 stable days (a SoC is as good as its best camera),
- 0 unplanned reboots and 0 kernel oopses in the counted window,
- a reset is an unplanned reboot, an oops or a new image, and restarts the counter,
- planned flashes and tests are excluded only if the camera's status log marks the line as "planned".

Release 1 = RC3 tag + 14 days on the fleet. The 14-day counter starts only when RC3 is published. State on 2026-10-29: not started (0 of 7 SoCs). The soak data is refreshed daily (`make status-soak`).

## How a user can help

Run the device test app on a camera of your SoC ([Testing](Testing)) and attach `apitest.json` to an issue: a PASS on a camera turns a cell from "implemented, not device-tested" into evidence.
