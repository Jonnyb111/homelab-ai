# R21: External brain, memory/knowledge layer for 1 TB+
Researched: 2026-11-28 · Status: current · Provenance: second-hand (2026 comparison articles; several vendor-adjacent). Verify in each project's repo before choosing

| Option | Shape | Self-hosting notes | License (reported) |
|---|---|---|---|
| **Graphiti (Zep)** | Temporal knowledge graph: facts with time validity, good for "what changed, when" | Needs a graph DB (Neo4j or FalkorDB); runs with local models | Apache-2.0 |
| **mem0** | Memory layer added to existing agents; vector store backends incl. **local Qdrant, pgvector** | Easiest to add; sources disagree on whether graph memory remains in the open-source SDK | Apache-2.0 |
| **Letta** | Full stateful agent runtime where the model manages its own memory | Self-hosted Docker path reportedly no longer maintained; riskiest as a stable API | Apache-2.0 |
| Vector stores: **Qdrant / LanceDB / pgvector** | Embedding search | All self-hostable; LanceDB is file-based (good fit for NAS-backed data) | open source |

Sources: [Hindsight: open-source agent memory (2026-08)](https://hindsight.vectorize.io/blog/2026/08/11/open-source-agent-memory-systems) ·
[atlan: memory frameworks 2026](https://atlan.com/know/best-ai-agent-memory-frameworks-2026/) · [dataaspirant: Mem0 vs Letta vs Zep](https://dataaspirant.com/blog/mem0-vs-letta-vs-zep/) ·
[Open Source AI Review: private memory, no telemetry](https://opensourceaireview.com/blog/private-ai-agent-memory-platforms-no-telemetry-2026)

## Sizing thoughts for REQ-06 (estimates)
- **Raw archive** (documents, repos, recordings, logs): on the **NAS** (TBs, RAID).
- **Hot index** (embeddings, graph, recent memory): on the **brain box NVMe**. Embeddings are usually a small fraction of the raw text size, but media (audio/video) needs transcripts or captions first.
- **Local embedding model** runs on the brain box GPU alongside the agents (small, ~1 GB-class models), and must be scheduled with the vLLM workload.

## Link to the self-improving model (REQ-02c / M10)
The memory store is the source of the nightly loop's data: failures, corrections, and new facts. Facts that are used often can be written into weights
(the R17 replication wrote company facts into a 9B model at 96.7% recall), while the rest stays retrievable from memory.
