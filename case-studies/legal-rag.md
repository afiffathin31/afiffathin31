[← Back to profile](../README.md)

# Legal GraphRAG App — Offline Indonesian Legal AI & Contract Compliance

> **Full Public Showcase:** This early extraction research has matured into a full 100% offline Legal GraphRAG & HRIS contract compliance platform. View the complete architecture, live UI screenshots, Mermaid diagrams, and PDF portfolio dossiers at **[github.com/afiffathin31/legal-graphrag-showcase](https://github.com/afiffathin31/legal-graphrag-showcase)**.

**Scope:** Air-gapped Indonesian statutory consultation, interactive legal knowledge graph exploration, and ephemeral RAM-only HRIS contract compliance checking. Source code, official PDF archives, and compiled databases remain private.

## Key Engineering Highlights

- **Dual-ID Legal Knowledge Graph:** Maps 91 statutory documents (77 cross-sector Laws, 15,263 norm nodes, 9,891 edges) separating printed provenance (`source_uid`) from canonical norm identity (`canonical_norm_id`) to handle Omnibus amendments and repeals accurately.
- **Hybrid Retrieval + 2-Hop Expansion:** Combines `SQLite FTS5` and `BAAI/bge-m3` (`14,151` vectors) via RRF with per-issue quota protection and topical mismatch quarantine (**17/17** cross-sector benchmark).
- **Deterministic AI Safety:** Pre-LLM Epistemic `ConclusionGate` blocks premature legal verdicts when decisive facts are missing; offline `G6`/`G7` claim verifiers check figures, multipliers, statutory subunits, deontic polarity, and party direction with `0` extra LLM calls.
- **Air-Gapped & RAM-Only Privacy:** Runs strictly on `127.0.0.1` (`Ollama` `qwen2.5:14b-instruct` + `bge-m3`), with 4 offline React/TypeScript SPA portals and `0`-persistence RAM-only contract inspection.
- **Verification Discipline:** Locked `v2` release freeze (**62/62** independent forensic audit findings verified, **233/233** `pytest`) and active Stage `2A–2B` branch (**393/393** `pytest`).

For live screenshots, full diagrams, and downloadable PDF dossiers, visit **[afiffathin31/legal-graphrag-showcase](https://github.com/afiffathin31/legal-graphrag-showcase)**.
