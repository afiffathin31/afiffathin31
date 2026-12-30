<p align="center">
  <img src="./assets/generative-ai-banner.svg" alt="Generative AI Engineering — LLM applications, RAG systems, and document intelligence" width="100%" />
</p>

<p align="center">
  <b>Python &amp; FastAPI</b> &nbsp;·&nbsp; <b>TypeScript &amp; Next.js</b> &nbsp;·&nbsp; <b>PostgreSQL RLS</b> &nbsp;·&nbsp; <b>RAG &amp; Multimodal AI</b> &nbsp;·&nbsp; <b>Document Intelligence</b>
</p>

# Hi, I'm @afiffathin31

I build LLM applications and multi-tenant operational systems that connect structured AI workflows to reliable backend behavior. My work focuses on retrieval quality, document processing, strict data isolation, and interfaces that make evidence easy to inspect.

My projects span multi-tenant enterprise HRIS &amp; Operations Desk software, annual-report intelligence, AI-assisted competitor research, and legal-document extraction research.

## Selected projects

| Project | What it does | Engineering focus |
| :--- | :--- | :--- |
| **[COMPANYKU HRIS & Ops Desk](https://github.com/afiffathin31/companyku-hris-showcase)** <br> Private implementation · public showcase | Multi-tenant B2B HRIS, geofenced PWA attendance, metadata-driven Operations Desk, Indonesian Payroll (`PPh 21 TER`), &amp; ATS. | 37-table PostgreSQL 16 `FORCE RLS`, 3-layer RBAC/ABAC + AES-256-GCM PII encryption, Gemini multimodal OCR/CV scoring with fallback chains &amp; quota tracking, 198 automated tests. |
| **[NashTa AI](./case-studies/nashta-ai.md)** <br> Private implementation · public case study | Annual-report question answering with page citations and a document review workflow. | Hybrid retrieval with Qdrant and BM25/RRF; streaming responses; LLM response validation; recoverable vector indexing. |
| **[Annual Report RAG](https://github.com/afiffathin31/annual-report-rag-nashta)** <br> Public prototype | Document intelligence and an AI copilot for exploring annual reports and business opportunities. | PDF extraction, PDF/printed-page references, evidence inspection, and an executive dashboard. |
| **[Competitor Radar](https://github.com/afiffathin31/competitor-radar)** <br> Public prototype | AI-assisted competitor research, feature-gap analysis, and user-flow comparisons. | Multi-provider LLM adapters, data collection, structured analysis, and report exports. |
| **[SuperChat](https://github.com/afiffathin31/SuperChat)** <br> Public research prototype | Annual-report intelligence with a web chat interface and financial-document evaluation. | Parser benchmarking, financial-fact schemas, source provenance, and deterministic calculations. |
| **[Legal RAG Research](./case-studies/legal-rag.md)** <br> Private research · public case study | Auditable extraction and structure reconstruction for Indonesian legal PDFs. | Source preservation, page coordinates, extraction review, and explicit quality gates before indexing. |

> Private-project case studies contain high-level engineering summaries only. Research and prototype labels describe project scope, not production-readiness claims.

## What I focus on

- **Retrieval and grounding** — semantic and lexical search, source metadata, and page-level citations.
- **Document pipelines** — PDF extraction, table and structure handling, and review before indexing.
- **LLM reliability** — provider integration, streaming, response validation, and clear failure states.
- **Full-stack delivery** — FastAPI services, React interfaces, automated checks, and operational documentation.

## Technical toolkit

| Area | Tools and techniques used across my projects |
| :--- | :--- |
| Backend | Python, FastAPI, Pydantic, HTTPX, TypeScript, Node.js, Drizzle ORM, PostgreSQL 16 (`FORCE RLS`) |
| Retrieval | Qdrant, embeddings, BM25, reciprocal rank fusion |
| LLM integration | Google Gemini Multimodal API, OpenAI-compatible APIs, Qwen, multi-provider &amp; fallback adapters |
| Document intelligence | PyMuPDF, multimodal OCR, PDF provenance, parser evaluation, structured financial facts |
| Frontend | Next.js 15 (App Router), React, TypeScript, Tailwind CSS, PWA, Vite |
| Engineering | Vitest, pytest, Turborepo, Docker, Git, Server-Sent Events |

## Engineering approach

**Evidence first.** Preserve the source and make answers traceable to the document.

**Measure the pipeline.** Evaluate extraction, retrieval, and answer behavior as separate concerns.

**Make failures visible.** Treat empty responses, stale indexes, and fallback behavior as explicit system states.

---

<p align="center">
  <a href="https://github.com/afiffathin31?tab=repositories">Explore my repositories</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/afiffathin31/companyku-hris-showcase">COMPANYKU showcase</a>
  &nbsp;·&nbsp;
  <a href="./case-studies/nashta-ai.md">NashTa AI case study</a>
  &nbsp;·&nbsp;
  <a href="./case-studies/legal-rag.md">Legal RAG case study</a>
</p>
