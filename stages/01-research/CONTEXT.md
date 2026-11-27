# Stage 01: Research

**Job:** turn a question or link into a sourced, dated fact note. No recommendations here; those belong in 02/04.

## Inputs
| Source | Location | Scope | Why |
|---|---|---|---|
| Conventions | `../../_config/conventions.md` | all | note format, dating, provenance |
| Research method | `references/research-method.md` | all | how to search and verify |
| Existing tree | `output/INDEX.md` | all | avoid duplicates, pick next R## |

## Process
1. Check `INDEX.md`: if a note on this topic already exists, update it (and its date) instead of creating a new one.
2. Gather sources (primary first: repo/vendor docs, then measured reviews, then press).
3. Write `output/R##-topic.md` with a provenance line, and label vendor vs measured numbers.
4. Add the note to the `INDEX.md` tree with a one-line summary and its downstream consumers.

## Outputs
| Artifact | Location | Format |
|---|---|---|
| Research note | `output/R##-topic.md` | markdown, header per conventions |
| Research tree | `output/INDEX.md` | tree + table |

## Audit before saving
- [ ] Every number has a link and a date
- [ ] Vendor claims are labeled
- [ ] No opinions or recommendations
