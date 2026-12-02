# Stage 02: Mapping

**Job:** map research facts onto *our* goals and hardware: fit, architecture, trade-offs. No prices beyond what's needed to compare (full pricing is stage 03).

## Inputs
| Source | Location | Scope | Why |
|---|---|---|---|
| Research | `../01-research/output/R##-*.md` | only the notes named in the task | facts |
| Owner profile | `../../_config/owner-profile.md` | hardware + goals | what we're mapping onto |
| Glossary | `../../shared/glossary.md` | as needed | terms |

## Process
1. State which R-notes the M-note builds on (first line).
2. Label estimates as estimates; anything measured belongs in 06-benchmark.
3. End with the experiments (E#) that would confirm or refute the mapping.

## Outputs
| Artifact | Location |
|---|---|
| M01 colibri fit · M02 owned hardware · M03 WiCi variations · M04 critic loop · M05 model plan · M06 Jarvis architecture · M07 self-review retraining loop · M08 ≤ $3k hardware · M09 tiered-memory fit · M10 training while you sleep · M11 target architecture · M12 phased roadmap · M13 machine roles + Hermes coordinator | `output/` |
