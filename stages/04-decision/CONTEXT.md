# Stage 04: Decision

**Job:** turn budget and mapping into a recommendation, and record every decision with its reason (lightweight ADRs).

## Inputs
| Source | Location | Scope |
|---|---|---|
| Budget | `../03-budget/output/budget.md` | all |
| Mapping | `../02-mapping/output/M02–M04` | takeaways |
| Owner answers | `../../setup/questionnaire.md` | answered items |
| Measurements | `../06-benchmark/output/results-log.md` | when available |

## Checkpoint
**Human decides.** The agent proposes; the owner approves before a decision is marked `Accepted`.

## Outputs
| Artifact | Location |
|---|---|
| Current recommendation | `output/recommendation.md` |
| Decision log (D-001…) | `output/decision-log.md` |
