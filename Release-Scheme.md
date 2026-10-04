# Release scheme

Both repositories (OpenIMP and open-tx-isp) use the same scheme.

| Ref | Purpose |
|---|---|
| `main` | upstream default branch |
| `next` | integration branch; tracks the tested aggregate; fast-forward only |
| `release` | planned: fast-forward only from `next` after a clean soak |
| tags `vYYYY.MM.DD` | planned: date tags on `release`, so thingino can pin a tag instead of a SHA on a moving branch |

Status at the time of writing: `next` exists in both repositories. The `release` branch and the first date tag were planned to follow after a clean soak and were not yet present when this page was written; check the repositories.

## For packagers

- Pin `OPENIMP_VERSION` and `OPEN_TX_ISP_VERSION` in the thingino package files to a tag (or, until tags exist, a full commit SHA on `next`).
- Always pin both packages to matching revisions of the same aggregate: the driver and the library share ABI details (control IDs, ioctl layouts, rmem handling).
- Flash complete OTA images when changing either revision.

## Aggregates

During the test campaign, tested combinations were named "all-N" (for example all-21). An aggregate is a set of branches merged into one commit per repository, flashed on the test cameras, soak-tested, then fast-forwarded into `next`.
