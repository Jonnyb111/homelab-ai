# Stage 05: Build

**Job:** a step-by-step runbook per machine, written so it can be followed without re-reading the research.

## Inputs
| Source | Location | Scope |
|---|---|---|
| Accepted decisions | `../04-decision/output/decision-log.md` | Accepted only |
| Owned hardware fit | `../02-mapping/output/M02-owned-hardware-fit.md` | the machine's section |
| Engine install facts | `../01-research/output/R01-colibri.md`, `R04-wici-inferssd.md` | install sections |

## Outputs
| Artifact | Location |
|---|---|
| B01 desktop critic node (3060) | `output/B01-desktop-node.md` |
| B02 laptop client/drafter | `output/B02-laptop-client.md` (todo) |
| B03 128 GB box | `output/B03-*.md` (after purchase) |
