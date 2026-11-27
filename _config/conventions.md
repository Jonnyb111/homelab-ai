# Conventions

## Note IDs and names
- `R##-topic.md`: research (facts with sources). `M##-topic.md`: mapping (our interpretation).
  `B##-machine.md`: build runbooks. `E#`: experiments (defined in 06-benchmark).
- Numbers are never reused. A superseded note gets `Status: superseded by R##` at the top and stays put.

## Every R-note starts with
```
# R##: Title
Researched: YYYY-MM-DD · Status: current | stale | superseded
Provenance: direct (read the source) | second-hand (summary/press) | vendor claim
```

## Facts
- Prices: `$X (source, date)`. During the 2026 memory shortage, prices older than ~30 days are **stale**.
- Benchmarks: name the machine, model, quantization and engine, and mark them *vendor* / *community* / *ours*.
- Links are mandatory for any external fact.

## Privacy
No device IDs, product keys, serials, emails or credentials in any file.
