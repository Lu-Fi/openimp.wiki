# Release scheme

Both repositories (OpenIMP and open-tx-isp) use the same scheme.

| Ref | Purpose |
|---|---|
| `main` | default branch of the fork, not the tested stack |
| `next` | integration branch; tracks the tested aggregate; fast-forward only |
| `aperto` | the fork's release branch (planned; not thingino's existing `aperto` branch): fast-forward only from `next` after a clean soak; carries the date tags, and thingino's `aperto` branch pins the tag |
| tags `vYYYY.MM.DD` | planned: date tags on `aperto`, so thingino can pin a tag instead of a SHA on a moving branch |

Status (2026-10-04): `next` exists in both repositories and is what thingino `aperto` pins (by commit SHA). The `aperto` branch and the first date tag do not exist yet; the first tag is planned after a 24 h soak of the current `next` state (started 2026-10-04), after which thingino's `aperto` branch will pin the tag instead of a SHA. `main` is the fork's default branch and lags behind `next`; use `next`. Check the repositories for the current state.

## For packagers

- Pin `OPENIMP_VERSION` and `OPEN_TX_ISP_VERSION` in the thingino package files (`package/openimp/openimp.mk`, `package/open-tx-isp/open-tx-isp.mk`) to a tag (or, until tags exist, a full commit SHA on `next`).
- Always pin both packages to matching revisions of the same aggregate: the driver and the library share ABI details (control IDs, ioctl layouts, rmem handling).
- Flash complete OTA images when changing either revision.

## Aggregates

During the test campaign, tested combinations were named "all-N" (for example all-21). An aggregate is a set of branches merged into one commit per repository, flashed on the test cameras, soak-tested, then fast-forwarded into `next`.
