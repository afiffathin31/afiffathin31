<p align="center">
  <img src="./assets/generative-ai-banner.svg" alt="Generative AI Engineering — LLM applications, RAG systems, and document intelligence" width="100%" />
</p>

<p align="center">
  <b>Python &amp; FastAPI</b> &nbsp;·&nbsp; <b>TypeScript &amp; Next.js</b> &nbsp;·&nbsp; <b>PostgreSQL RLS</b> &nbsp;·&nbsp; <b>GraphRAG &amp; Multimodal AI</b> &nbsp;·&nbsp; <b>Document Intelligence</b>
</p>

# Hi, I'm @afiffathin31

I build LLM applications, deterministic verification systems, and multi-tenant operational software that connect structured AI workflows to reliable backend behavior. My work focuses on retrieval quality, document provenance, strict data isolation, and interfaces that make evidence easy to inspect.

My projects span air-gapped Indonesian Legal GraphRAG, multi-tenant enterprise HRIS &amp; Operations Desk software, open-source citation verification (`MCP`), annual-report intelligence, and AI-assisted competitor research.

## Selected projects

| Project | What it does | Engineering focus |
| :--- | :--- | :--- |
| **[Legal GraphRAG App](https://github.com/afiffathin31/legal-graphrag-showcase)** <br> Private implementation · public showcase | 100% offline Indonesian legal consultation, 3-column statutory knowledge graph, &amp; RAM-only HRIS contract compliance checker. | Dual-ID Knowledge Graph (91 laws / 15,263 nodes), Hybrid `SQLite FTS5` + `bge-m3` RRF, pre-LLM Epistemic `ConclusionGate`, deterministic `G6`/`G7` claim verifiers, 393 tests &amp; 17/17 cross-sector benchmark. |
| **[COMPANYKU HRIS &amp; Ops Desk](https://github.com/afiffathin31/companyku-hris-showcase)** <br> Private implementation · public showcase | Multi-tenant B2B HRIS, geofenced PWA attendance, metadata-driven Operations Desk, Indonesian Payroll (`PPh 21 TER`), &amp; ATS. | 37-table PostgreSQL 16 `FORCE RLS`, 3-layer RBAC/ABAC + AES-256-GCM PII encryption, Gemini multimodal OCR/CV scoring with fallback chains &amp; quota tracking, 198 automated tests. |
| **[docprov-mcp](https://github.com/afiffathin31/docprov-mcp)** <br> Open-source Python · MCP server &amp; CLI | Deterministic PDF &amp; Markdown citation provenance verification for RAG pipelines and AI coding agents. | Exact/lexical verification, strict numeric guardrails, page-mismatch detection, SHA-256 fingerprints, stdio MCP tools, and `--strict` CI quality gates. |
| **[NashTa AI](./case-studies/nashta-ai.md)** <br> Private implementation · public case study | Annual-report question answering with page citations and a document review workflow. | Hybrid retrieval with Qdrant and BM25/RRF; streaming responses; LLM response validation; recoverable vector indexing. |
| **[Annual Report RAG](https://github.com/afiffathin31/annual-report-rag-nashta)** <br> Public prototype | Document intelligence and an AI copilot for exploring annual reports and business opportunities. | PDF extraction, PDF/printed-page references, evidence inspection, and an executive dashboard. |
| **[Competitor Radar](https://github.com/afiffathin31/competitor-radar)** <br> Public prototype | AI-assisted competitor research, feature-gap analysis, and user-flow comparisons. | Multi-provider LLM adapters, data collection, structured analysis, and report exports. |
| **[SuperChat](https://github.com/afiffathin31/SuperChat)** <br> Public research prototype | Annual-report intelligence with a web chat interface and financial-document evaluation. | Parser benchmarking, financial-fact schemas, source provenance, and deterministic calculations. |

> Private-project showcases and case studies contain high-level engineering summaries and verified local test/audit metrics only. Research and prototype labels describe project scope, not live customer production claims.

## What I focus on

- **Retrieval and grounding** — hybrid lexical/vector search, knowledge graphs, source metadata, and page-level PDF provenance.
- **Deterministic AI safety** — pre-LLM epistemic gates, numeric &amp; citation verification (`G6`/`G7`, `docprov-mcp`), and explicit failure states.
- **Document pipelines** — PDF extraction, legal/financial structure reconstruction, and review gates before indexing.
- **Full-stack delivery** — FastAPI &amp; Next.js services, PostgreSQL 16 `FORCE RLS`, React/TypeScript interfaces, automated verification, and operational documentation.

## Technical toolkit

| Area | Tools and techniques used across my projects |
| :--- | :--- |
| Backend | Python, FastAPI, Pydantic, HTTPX, TypeScript, Node.js, Drizzle ORM, PostgreSQL 16 (`FORCE RLS`), SQLite (`FTS5`/`WAL`) |
| Retrieval &amp; Graphs | Qdrant, `BAAI/bge-m3`, `SQLite FTS5`, BM25, Reciprocal Rank Fusion (RRF), 2-hop Knowledge Graphs |
| LLM &amp; Agent Safety | Ollama (`qwen2.5:14b`), Google Gemini Multimodal API, OpenAI-compatible APIs, MCP (Model Context Protocol), deterministic claim verification &amp; fallback adapters |
| Document intelligence | PyMuPDF, multimodal OCR, PDF page provenance, parser evaluation, structured legal &amp; financial schemas |
| Frontend | Next.js 15 (App Router), React, TypeScript, Tailwind CSS, PWA, Vite |
| Engineering | pytest, Vitest, Turborepo, Docker, Git, Server-Sent Events (SSE) |

## Engineering approach

**Evidence first.** Preserve the source and make every answer traceable to the exact document page.

**Measure the pipeline.** Evaluate extraction, retrieval, claim verification, and answer behavior as separate concerns.

**Make failures visible.** Treat missing facts, out-of-corpus queries, stale indexes, and fallback behavior as explicit system states.

---

<p align="center">
  <a href="https://github.com/afiffathin31?tab=repositories">Explore my repositories</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/afiffathin31/legal-graphrag-showcase">Legal GraphRAG showcase</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/afiffathin31/companyku-hris-showcase">COMPANYKU showcase</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/afiffathin31/docprov-mcp">docprov-mcp</a>
  &nbsp;·&nbsp;
  <a href="./case-studies/nashta-ai.md">NashTa AI case study</a>
</p>
