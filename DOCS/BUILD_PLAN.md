# BUILD_PLAN — CorpCompass
### Phased implementation plan for Claude Code

Each phase should end in something runnable/testable before moving on. Reference `DB_SCHEMA.md`, `API_CONTRACT.md`, and `TRD.md` for the details behind each item.

---

## Phase 0 — Project Scaffolding
- FastAPI project structure (`app/api`, `app/services`, `app/models`, `app/schemas`, `app/core` for auth/config).
- React/Vite + Tailwind scaffold, Sawad design tokens set up (colors, fonts).
- Postgres via Docker Compose locally; Alembic for migrations.
- Qdrant via Docker Compose locally.
- `.env` structure for: DB URL, Qdrant URL, Grok/xAI API key, Gemini API key (fallback), Ollama URL (local embeddings), JWT secret.
- Health check endpoints for Postgres, Qdrant, and the LLM provider (mirrors your Omni-Search Phase 1 pattern).

**Exit criteria:** `docker compose up`, backend `/health` green, frontend renders a blank shell that hits `/health`.

---

## Phase 1 — Auth & Identity
- `users` table + signup/login/refresh (JWT).
- `get_current_user()` dependency.
- Platform admin seed account (manual/script, not self-service signup).

**Exit criteria:** can sign up, log in, hit `/auth/me`.

---

## Phase 2 — Org Structure (Company → Branch → Department)
- Company registration → super_admin membership row created.
- Branch CRUD + branch admin assignment.
- Department CRUD (branch-admin scoped).
- `company_memberships` + `employee_departments` tables wired up.
- RBAC dependency: `require_role(company_role, scope_check)` used across all org-structure endpoints — build this once, reuse everywhere, this is the enforcement layer described in TRD §2/§6.

**Exit criteria:** can register a company, create branches, assign branch admins, branch admin can create departments — all with correct 403s when scope is violated (write a test suite for this specifically, it's the highest-risk area).

---

## Phase 3 — HR Flows: Employees & Documents (pre-RAG)
- Employee invite/join via invite code.
- HR employee list + department assignment (`PATCH /employees/{id}/departments`).
- Removal request → branch admin approval workflow.
- Document upload endpoint (file → object storage/local disk, row in `documents` with `status=pending_review`) — **no embedding pipeline yet**, just storage + metadata.
- Audit log writes on every mutating action from this phase onward (bake the habit in early, don't bolt it on later).

**Exit criteria:** HR can invite an employee, assign departments, upload a doc that sits in `pending_review`.

---

## Phase 4 — Ingestion Pipeline (Readiness Check → Approve → Embed)
- Parsing layer (PDF/DOCX/TXT/MD → text).
- Readiness-check LLM call (single prompt, structured JSON output: `{pass: bool, warnings: [...], notes: "..."}`).
- Chunking (`RecursiveCharacterTextSplitter` to start).
- Local embedding via Ollama (`bge-m3`).
- Qdrant write with full metadata payload (TRD §2.2 / DB_SCHEMA §2.1).
- Unpublish → Qdrant payload-filtered delete by `doc_id`.

**Exit criteria:** upload → readiness check → approve → doc is retrievable from Qdrant with correct metadata; unpublish removes it.

---

## Phase 5 — Retrieval & Isolation Hardening
- Implement the scope-derivation function: `get_retrieval_scope(user) -> {company_id, branch_id, department_ids}` pulled fresh from DB.
- Implement the mandatory Qdrant filter builder from TRD §2.2.
- Hybrid search (dense + BM25/sparse) + rerank step.
- **Write the adversarial test suite from TRD §2.6 now, before building the chat UI on top of it.** This is the point where isolation correctness needs to be proven, not assumed.

**Exit criteria:** all adversarial isolation tests pass.

---

## Phase 6 — LangGraph Agent & Chat
- Build the graph from TRD §5.2: `scope_gate → intent_router → {retrieve|draft|analysis|routing} → generate → memory_writer`.
- Wire generation to Grok API (provider-agnostic wrapper, Gemini as configurable fallback).
- WebSocket streaming endpoint per API_CONTRACT §7.
- `draft_leave_application` and generic `draft_email` tools (draft-only, human-confirms-send).
- Citation tracking (`cited_doc_ids` on `chat_messages`).

**Exit criteria:** end-to-end chat works for all three employee states (no company / no department / scoped), draft tools return usable text, citations show up.

---

## Phase 7 — Per-Employee Memory
- `employee_memory` table + Qdrant memory collection (DB_SCHEMA §2.2).
- `memory_writer` node: summarize turn → store.
- Retrieval of relevant memory into the agent's context (mandatory single-match `user_id` filter — no compound OR here, per TRD §2.2 note).

**Exit criteria:** chatbot references something from a prior session correctly, and — critically — never surfaces one employee's memory to another (test this explicitly).

---

## Phase 8 — Analytics Dashboards
- Platform admin dashboard (companies, growth, usage — `/admin/analytics/*`).
- Company super admin dashboard (branches, employees, docs, chat volume).
- Branch admin dashboard (department distribution, removal requests, doc status).
- `platform_daily_stats` aggregation job (cron or scheduled task).

**Exit criteria:** all three dashboard tiers render real data from seeded/test companies.

---

## Phase 9 — Analysis Tool for Departments
- Structured-data ingestion path for department datasets (CSV/table uploads distinct from prose docs).
- Constrained analysis tool: pandas over the specific approved dataset in scope, or a text2SQL tool against a read-only per-department view — never freeform DB access.

**Exit criteria:** employee can ask "summarize this quarter's numbers" and get a grounded answer from their department's uploaded data only.

---

## Phase 10 — Polish & Deploy
- Sawad design pass across all screens.
- Deploy backend to Render, frontend to Vercel (matches your existing pattern).
- Rate limiting on chat endpoint (cost control for LLM calls).
- Final adversarial isolation re-test post-deploy (config drift between local/prod is a common source of the exact bug you most want to avoid here).

---

## Suggested build order rationale
Phases 0–3 are "boring but necessary" scaffolding and CRUD — get through them fast. **Phase 5 (isolation hardening) is the phase to slow down on** — it's the one non-negotiable correctness requirement in the whole PRD, and everything after it (chat, memory, analytics) is much easier to get right if the filter logic underneath is already proven correct with tests, rather than debugged reactively after the chatbot is already answering real questions.
