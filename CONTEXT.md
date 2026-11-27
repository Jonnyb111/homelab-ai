# CONTEXT.md: Layer 1 ("Where do I go?")

| If the task is… | Go to | Reads | Writes |
|---|---|---|---|
| Research a new product, video, repo, model or price | `stages/01-research/` | `_config/conventions.md` | new `R##-*.md` + update `INDEX.md` |
| "Does X fit our goals or hardware?" / design an architecture | `stages/02-mapping/` | R-notes, `_config/owner-profile.md` | `M##-*.md` |
| Price an option or refresh prices | `stages/03-budget/` | R-notes (prices), M-notes | `budget.md` |
| Make or revisit a decision | `stages/04-decision/` | budget, M-notes, `setup/questionnaire.md` | `recommendation.md`, `decision-log.md` |
| Set up a machine / install software | `stages/05-build/` | decision, M02 | `B##-*.md` runbook |
| Run or record a benchmark | `stages/06-benchmark/` | B-runbook | `results-log.md` (+ feed facts back to 02/04) |
| Owner answered a question | `setup/questionnaire.md` → update `_config/owner-profile.md` | | |

Feedback loop: benchmark results that contradict research or vendor claims become a new R-note
(e.g. `R07-our-inferssd-strix-results.md`), and mapping/decision get revisited from there.
