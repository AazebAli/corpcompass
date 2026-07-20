# CLAUDE.md — CorpCompass

This file orients Claude Code when working in this repo. Read the docs below in this order before making changes.

## Docs
1. `docs/PRD.md` — what we're building and why, roles, user flows.
2. `docs/TRD.md` — architecture, the multi-tenant isolation strategy (§2 is the most important section in this repo), RAG pipeline, LLM provider choice, agent design.
3. `docs/DB_SCHEMA.md` — Postgres schema + Qdrant payload spec.
4. `docs/API_CONTRACT.md` — REST/WebSocket API surface.
5. `docs/BUILD_PLAN.md` — phased build order; work phase by phase, don't skip ahead.

## Non-negotiable rules for this codebase
- **Retrieval scope is always computed server-side from Postgres, never trusted from a JWT claim or client input.** Every chat/retrieval code path must call the scope-derivation function fresh (see TRD §2.1).
- Every Qdrant query against `company_documents` must include the mandatory `company_id` filter plus the visibility `should`/`min_should_match=1` block from TRD §2.2 — no exceptions, no "just for testing" bypasses left in.
- The `employee_memory` Qdrant collection is always filtered by a single mandatory `user_id` match — never combined into a broader OR filter.
- RBAC checks happen in a shared dependency (`require_role`/`get_retrieval_scope`), not copy-pasted per-endpoint.
- Documents only get embedded after `status = approved` — never embed on upload.
- Employee removal always goes through `removal_requests` (HR proposes, Branch Admin decides) — never a direct delete/deactivate by HR.

## Stack
FastAPI · PostgreSQL + Alembic · Qdrant · LangChain/LangGraph · React/Vite + Tailwind (Sawad design system: near-black background, `#f46c38` accent, Poppins) · Grok API (xAI) for generation, local Ollama (`bge-m3`) for embeddings.

## Working style
- Build phase by phase per `BUILD_PLAN.md`; each phase should be independently testable.
- Phase 5 (retrieval isolation) gets an explicit adversarial test suite before moving to Phase 6 — this is the one area where "looks like it works" is not good enough.
- Paste-ready, complete files preferred over partial diffs.
