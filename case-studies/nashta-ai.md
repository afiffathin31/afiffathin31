[← Back to profile](../README.md)

# NashTa AI — Annual Report Intelligence

**Scope:** LLM application with a private implementation. This page provides a public engineering overview.

## The problem

Annual reports are long, and a useful answer needs more than fluent text: users need to inspect the source page and understand which documents support the response.

## The application

NashTa AI combines an annual-report chatbot with a document review portal. Users can inspect citations, while a review and approval workflow controls which extracted documents enter the knowledge base.

## Engineering highlights

- **Hybrid retrieval:** Qdrant vector search and BM25 lexical retrieval, combined with reciprocal rank fusion.
- **Traceable evidence:** document identity, PDF pages, and chunk metadata retained through the retrieval flow.
- **Streaming chat:** a FastAPI API and React interface exchange incremental responses through Server-Sent Events.
- **Response validation:** empty or truncated LLM responses are handled as failures rather than successful answers.
- **Index recovery:** rebuilding the vector index retains the previous collection to support recovery.
- **Review workflow:** extraction, page review, approval, and indexing are distinct steps.

## Stack

Python · FastAPI · Pydantic · HTTPX · Qdrant · React · Vite · OpenAI-compatible model APIs

## Validation and scope

The implementation includes backend and frontend tests, response-failure regression coverage, lint/build checks, and operational documentation. These checks support application behavior; answer accuracy remains a separate evaluation concern. This overview makes no production deployment or accuracy claim.

Source code, documents, configuration, and internal infrastructure details remain private.
