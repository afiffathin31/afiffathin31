[← Back to profile](../README.md)

# Legal RAG — Auditable Document Extraction Research

**Scope:** Research into the document pipeline that precedes retrieval and generation. The implementation and review artifacts are private.

## The problem

A legal-document assistant depends on accurate extraction and structure. If clauses, article boundaries, tables, or reading order are damaged, retrieval can surface misleading evidence even when generation is fluent.

## Research focus

- Preserve original PDFs and source hashes as the reference.
- Retain page coordinates, extraction candidates, and provenance for review.
- Evaluate text fidelity and document structure separately.
- Investigate parser and layout failures with reproducible artifacts.
- Keep automated checks distinct from human adjudication and independent review.
- Use explicit quality gates before allowing a corpus into a RAG index.

## Engineering relevance

This work treats document ingestion as a measurable part of the RAG system. The goal is to identify where evidence becomes unreliable, make that failure inspectable, and prevent unreviewed extraction from being treated as trusted context.

## Current boundary

This is extraction and review research, with quality gates still open. It is not presented as a production legal assistant, an index-ready corpus, or a completed human-gold benchmark. Automated checks and visual reviews do not establish legal accuracy.

No source PDFs, legal-review records, or internal project artifacts are published here.
