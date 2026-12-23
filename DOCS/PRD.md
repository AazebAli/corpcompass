# PRD — CorpCompass
### Multi-Tenant Company Knowledge & Onboarding Platform with Scoped RAG Chatbot

**Version:** 1.0
**Team members:** Abdullah Bin Zubair, Aazeb Ali Malik
**Project type:** Joint work of a five-person team
**Status:** Draft for Claude Code build

> Naming note: "CorpCompass" is a placeholder. Find/replace across all docs once you pick a final name.

---

## 1. Problem Statement

New employees joining a company (especially at a mid-size or larger org with multiple branches and departments) have no single place to ask "how does this company work, who do I go to for X, what's our tech stack, how do I file a leave application." That knowledge lives in scattered docs, Slack threads, and tribal knowledge held by HR and managers.

CorpCompass is a platform where:
- Companies register and model their real org structure (branches → departments → employees).
- HR/branch admins feed verified internal documents into a RAG pipeline.
- Every employee gets a chatbot scoped **strictly** to what they're allowed to know — general company knowledge + only their assigned department(s) — and the chatbot can also *do* department-relevant work (draft a leave application, summarize sales data, explain the current tech stack on their project).
- A platform-level admin can see cross-company analytics (registrations, usage, growth).

The single hardest constraint, and the one that must never break: **an employee in Department A must never receive information scoped to Department B, another branch, or another company** — even indirectly, via chatbot hallucination, embedding leakage, or a sloppy filter.

---

## 2. Goals

1. Strict, provably-correct multi-tenant data isolation (company → branch → department).
2. A RAG chatbot whose *retrieval scope* is a hard filter, not a prompt instruction — the model should be architecturally incapable of retrieving out-of-scope chunks, not just "asked nicely" not to use them.
3. A document ingestion pipeline with a human-in-the-loop verification step before anything reaches the vector store.
4. An agentic chatbot (LangGraph) that goes beyond Q&A: drafts documents/emails, does light data analysis over department data, and explains org structure/routing ("who do I go to for X").
5. Clean RBAC with a defined approval chain (e.g., HR can't unilaterally remove employees — needs branch admin sign-off).
6. Per-employee conversational memory that persists and personalizes over time, without leaking across employees.
7. A platform admin dashboard with real analytics (companies, branches, active users, chatbot usage, document counts, etc.).

## 3. Non-Goals (Phase 1)

- Payroll, attendance, or full HRIS functionality (this is a knowledge/onboarding layer, not an HRIS — it may *integrate* with one later).
- Native mobile apps (responsive web only for v1).
- Real-time chat/collaboration between employees (this is a 1:1 employee↔chatbot product, not Slack).
- Fine-tuning custom models (v1 uses RAG over a general-purpose LLM, not fine-tuning).
- Multi-language support beyond English (add later if needed).

---

## 4. Roles & Hierarchy

```
Platform Admin (Anthropic-style super view)
   │  sees all companies, cross-platform analytics — no access to any company's internal documents/content
   │
   └── Company Super Admin (the person who registers the company)
          │  exactly one per company at creation; can transfer ownership
          │  defines branches, appoints Branch Admins
          │  uploads GENERAL / company-wide knowledge (allies, top-level architecture, company-wide policy)
          │
          └── Branch Admin (one per branch, appointed by Super Admin)
                 │  scoped to their branch ONLY — cannot see other branches
                 │  defines departments within their branch
                 │  appoints/removes HR for their branch
                 │  approves employee removal requests raised by HR
                 │
                 └── HR (appointed by Branch Admin, scoped to their branch)
                        │  uploads branch-level documents (structure, posts, managers, department docs)
                        │  runs each document through the "LLM-readiness" verification step before it's indexed
                        │  invites/onboards employees into the branch
                        │  assigns/changes which department(s) an employee can see
                        │  can request employee removal (requires Branch Admin approval)
                        │
                        └── Employee (registers on platform, then joins a company)
                               before joining any company → chatbot answers PLATFORM questions only
                               after joining, before HR assigns departments → general company knowledge only
                               after department assignment → general company knowledge + assigned department(s) only
```

**Hard rule:** every permission check walks this chain. A Branch Admin token can never touch another branch's rows, even via a crafted request — this is enforced at the query layer (see TRD §5), not just hidden in the UI.

---

## 5. Core User Flows

### 5.1 Company Registration
1. User signs up on the platform (becomes a plain platform user).
2. User registers a company → becomes **Company Super Admin** for that company.
3. Super Admin creates one or more **Branches** (e.g., "Lahore HQ", "Karachi Office").
4. Super Admin assigns a **Branch Admin** to each branch (existing platform user, invited by email).
5. Super Admin uploads **general company documents**: overall mission, top-level org chart, allied/partner companies, company-wide policies. These are visible to *every* employee in *every* branch once they've joined the company (but not before joining).

### 5.2 Branch Setup
1. Branch Admin logs in, sees only their branch.
2. Branch Admin defines **Departments** for the branch (e.g., "AI Engineering", "Sales", "Finance", "Legal") — free-form, admin-defined, not a fixed platform enum.
3. Branch Admin appoints an **HR** for the branch (invited by email, existing platform user).
4. Branch Admin can view branch-level analytics (employee count, chatbot usage, department distribution) but does not manage documents directly (HR does).

### 5.3 HR Document Ingestion & Verification
1. HR uploads a document (org chart, department SOP, manager list, project/tech-stack notes, company posts, etc.) and tags it: **scope** (branch-wide or specific department(s)), **type** (structure / policy / tech-stack / contact / other).
2. Document enters `pending_review` state. The system runs an **LLM readiness check** (see TRD §6.3) — flags issues: contradictions with existing docs, missing context, PII that shouldn't be embedded, garbled OCR, etc. — and shows HR a pass/fail + notes.
3. HR reviews the check, edits or confirms, and **approves**. Only then does it enter the chunk → embed → index pipeline.
4. HR can revoke/unpublish a document at any time (removes it from the vector store; doesn't retroactively erase chat history where it was cited, but marks it as "source removed").

### 5.4 Employee Onboarding
1. Employee signs up on the platform. Chatbot at this stage answers **platform-only** questions ("what is CorpCompass", "how do I join a company").
2. Employee requests to join a company (via company code/invite link, or HR sends an invite). Once joined but before department assignment: chatbot answers **general company** questions only (from Super Admin's docs + branch's public/branch-wide docs, if HR marked any as branch-wide-visible-to-all).
3. HR assigns the employee to one or more **Departments** within the branch.
4. From this point the chatbot scope for that employee = general company docs + branch-wide docs + only the specific department docs HR assigned. HR can change this at any time; the chatbot's available knowledge updates immediately (no re-login required).
5. HR can remove an employee from the company — this requires Branch Admin approval (a request/approve workflow, not a unilateral action).

### 5.5 Employee ↔ Chatbot
The chatbot, once scoped, can:
- Answer "how does the company work", "what does department X do", "who's the manager of Y", "what allied companies do we work with".
- Explain what tech stack / architecture / current project work is happening in the employee's own department(s) — **not** other departments.
- Draft work artifacts: leave application (using known HR contact/email pulled from branch data), generic emails, meeting notes, simple reports.
- Do lightweight analysis over department data the employee has access to (e.g., "summarize this quarter's numbers from the sales doc I uploaded" or structured data connected to that department).
- Maintain **per-employee memory**: remembers the employee's role, past questions, preferences (e.g., tone for emails) across sessions — memory is strictly private to that one employee, never shared or used for another employee's context.

---

## 6. Platform Admin (Top Level)

- Read-only, cross-company view: total companies, branches, departments, employees, documents ingested, chatbot query volume, growth over time, top active companies.
- **No access to any company's actual document content or chat transcripts** (privacy boundary — this is a meta-analytics role, not a super-user role over tenant data). This should be explicit in the product and in the ToS.
- Can suspend/deactivate a company (e.g., abuse, non-payment if you add billing later).

---

## 7. Key Non-Functional Requirements

| Requirement | Target |
|---|---|
| Retrieval isolation | Zero cross-tenant / cross-department leakage — enforced at query layer, tested with adversarial prompts |
| Chatbot response latency | < 4s to first token for a scoped RAG answer |
| Document ingestion → searchable | < 2 minutes after HR approval, for docs under ~20 pages |
| Uptime | 99.5% (reasonable for a portfolio-grade but production-style app) |
| Auth | JWT-based, short-lived access token + refresh token, role+scope embedded in claims but **re-validated against DB on every request** (never trust stale claims for scope-sensitive actions) |
| Audit trail | Every document upload/approval/removal, every role assignment, every employee add/remove is logged with actor, timestamp, before/after |

---

## 8. Success Metrics

- Time-to-first-answer for a new employee (from signup to first useful chatbot response).
- % of documents that pass HR verification on first try (signal for how good the readiness-check tool is).
- Chatbot containment rate: % of employee questions answered without escalation to a human.
- Zero isolation-boundary incidents in adversarial testing (§5 red-team checklist in TRD).

## 9. Phase 2 (explicitly out of scope for v1, but design for it)

- Billing/subscription tiers per company.
- Slack/Teams integration for the chatbot.
- Department-manager role (between HR and Employee) with its own scoped edit rights.
- Fine-grained document versioning/diffing.
- Multi-language.
