# Stage 05: Build

**Job:** a step-by-step runbook per machine, written so it can be followed without re-reading the research.

## Inputs
| Source | Location | Scope |
|---|---|---|
| Accepted decisions | `../04-decision/output/decision-log.md` | Accepted only |
| Owned hardware fit | `../02-mapping/output/M02-owned-hardware-fit.md` | the machine's section |
| Bring-up facts (MS-S1 MAX, ROCm, kernel, vLLM, Hermes) | `../01-research/output/R29-ms-s1-max-linux-bring-up-facts.md` | all |
| Home network + spare hardware (BE800, Google Fiber, Pi) | `../01-research/output/R30-home-network-and-spare-hardware.md` | B04 P-1 |
| Hermes features + daily-use habits | `../01-research/output/R31-hermes-agent-coordinator-features.md`, `R32-hermes-beginners-guide-video.md` | B04 P10/P10b/P12 |
| Engine install facts | `../01-research/output/R01-colibri.md`, `R04-wici-inferssd.md` | install sections |

## Outputs
| Artifact | Location |
|---|---|
| B01 desktop critic node (3060) | `output/B01-desktop-node.md` |
| B05 Archer BE800 router: reset, staged setup, swap day | `output/B05-archer-be800-router.md` |
| B02 ACEMAGIC buying and vetting checklist (**superseded** by B04) | `output/B02-acemagic-vetting-checklist.md` |
| B03 laptop client/drafter | `output/B03-laptop-client.md` (todo) |
| B04 MS-S1 MAX 128 GB bring-up (pickup → agent platform, gated) | `output/B04-ms-s1-max-bring-up.md` |
