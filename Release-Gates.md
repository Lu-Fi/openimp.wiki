# Release gates

Since 2026-10-26 the rules for the next releases are machine-readable (`docs/status/release.yaml` in OpenIMP `next`) and the generated feature matrix shows their state. The user decision behind them: a release is not a date, it is a state that is measured.

Where to look:

- **Generated matrix with the gate section:** https://lu-fi.github.io/openimp/feature-matrix.html (hover or click a cell for state, evidence and issue) and `docs/FEATURE_MATRIX.md` in the repository.
- **Project board:** https://github.com/users/Lu-Fi/projects/1 (gaps, bugs and progress are public GitHub issues in Lu-Fi/openimp; milestones **RC3** and **Release 1**; an open issue labelled `type:wip` is a construction sign in the matrix). Tracking issue: [#107](https://github.com/Lu-Fi/openimp/issues/107).
- **Rule files:** `docs/status/release.yaml` (gates), `docs/status/features.yaml` (45 features x SoCs), `docs/status/issues.json`, `docs/status/soak.json`; `make status-check` validates them.

## Gate SoCs

T10, T20, T21, T23, T31, T40, T41. T30 (no camera), T32 and T33 are not part of RC3 or Release 1.

## RC3

**Every vendor function that a streamer (timps, prudynt, raptor) calls works on every gate SoC.** "Works" means the API matrix cell is `dev`, `dev+`, `run`, `rt` or a vendor no-op that OpenIMP matches (see [Testing](Testing) for the evidence levels). The streamer call sets are the "Used by" data of `docs/api_evidence.json`; fleet runs are in `docs/api_run.json`.

State of `next` on 2026-10-27 (generated): **1713 of 1787 streamer-function cells work, 74 missing**, so RC3 is not reached.

| SoC | works | missing | what is missing (summary) |
|---|--:|--:|---|
| T10 | 227/228 | 1 | `ISP_Tuning_SetISPBypass` |
| T20 | 227/228 | 1 | `ISP_Tuning_SetISPBypass` |
| T21 | 252/252 | 0 | nothing |
| T23 | 289/290 | 1 | `ISP_Tuning_SetISPBypass` |
| T31 | 296/319 | 23 | `ISP_Tuning_SetISPBypass`, `DMIC_*` |
| T40 | 195/217 | 22 | `DMIC_*` (issue 61) |
| T41 | 227/253 | 26 | `DMIC_*` (issue 74), `FrameSource_Get/SetPool` (issue 72), `ISP_Get/SetISPBypass` |

## Release 1

RC3 is green **and published (tag)**, and the image built from that tag then runs for at least **14 days without a reset on the fleet**:

- at least 1 camera per gate SoC reaches the 14 stable days (a SoC is as good as its best camera),
- 0 unplanned reboots and 0 kernel oopses in the counted window,
- a reset is an unplanned reboot, an oops or a new image, and restarts the counter,
- planned flashes and tests are excluded only if the camera's status log marks the line as "planned".

The 14-day counter starts only when RC3 is published. State on 2026-10-27: not started (0 of 7 SoCs). The soak data is refreshed daily (`make status-soak`).

## How a user can help

Run the device test app on a camera of your SoC ([Testing](Testing)) and attach `apitest.json` to an issue: a PASS on a camera turns a cell from "implemented, not device-tested" into evidence.
