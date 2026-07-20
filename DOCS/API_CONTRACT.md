# API_CONTRACT — CorpCompass
### REST API surface (FastAPI), grouped by role

Conventions:
- All endpoints require `Authorization: Bearer <jwt>` unless marked **public**.
- Every endpoint re-derives the caller's `company_id`/`branch_id`/`department_ids` from the DB — never from the JWT payload alone.
- Standard error shape: `{"error": {"code": "...", "message": "..."}}`
- Pagination: `?page=1&page_size=20` on all list endpoints.

---

## 1. Auth

| Method | Path | Access | Description |
|---|---|---|---|
| POST | `/auth/signup` | public | create platform user |
| POST | `/auth/login` | public | returns access + refresh token |
| POST | `/auth/refresh` | public (valid refresh token) | rotate access token |
| POST | `/auth/logout` | any | invalidate refresh token |
| GET | `/auth/me` | any | current user + current company role/scope |

---

## 2. Platform Admin

| Method | Path | Access | Description |
|---|---|---|---|
| GET | `/admin/companies` | platform_admin | list all companies + summary stats |
| GET | `/admin/companies/{id}` | platform_admin | company detail (metadata only, no doc content) |
| POST | `/admin/companies/{id}/suspend` | platform_admin | deactivate a company |
| GET | `/admin/analytics/overview` | platform_admin | platform-wide KPIs (from `platform_daily_stats`) |
| GET | `/admin/analytics/timeseries` | platform_admin | growth charts (companies/employees/docs over time) |

---

## 3. Company (Super Admin)

| Method | Path | Access | Description |
|---|---|---|---|
| POST | `/companies` | any authenticated user | register a new company → caller becomes super_admin |
| GET | `/companies/{id}` | super_admin, or member | company profile |
| PATCH | `/companies/{id}` | super_admin | update company profile |
| POST | `/companies/{id}/branches` | super_admin | create a branch |
| GET | `/companies/{id}/branches` | super_admin, or member | list branches (member sees own only — filtered) |
| POST | `/branches/{id}/assign-admin` | super_admin | assign/change branch admin |
| POST | `/companies/{id}/documents` | super_admin | upload company-wide document |
| GET | `/companies/{id}/analytics` | super_admin | company-level analytics (employees, docs, chat volume) |

---

## 4. Branch (Branch Admin)

| Method | Path | Access | Description |
|---|---|---|---|
| GET | `/branches/{id}` | branch_admin (own branch), hr (own branch) | branch detail |
| POST | `/branches/{id}/departments` | branch_admin | create department |
| PATCH | `/departments/{id}` | branch_admin (own branch) | rename/edit department |
| DELETE | `/departments/{id}` | branch_admin (own branch) | delete department |
| POST | `/branches/{id}/assign-hr` | branch_admin | appoint HR for the branch |
| GET | `/branches/{id}/removal-requests` | branch_admin | list pending employee-removal requests |
| POST | `/removal-requests/{id}/decision` | branch_admin | approve/reject |
| GET | `/branches/{id}/analytics` | branch_admin | branch-level analytics |

---

## 5. HR

| Method | Path | Access | Description |
|---|---|---|---|
| POST | `/branches/{id}/documents` | hr (own branch) | upload branch/department document |
| GET | `/branches/{id}/documents` | hr (own branch) | list documents + status |
| POST | `/documents/{id}/readiness-check` | hr (own branch, doc owner scope) | run LLM readiness check, returns notes |
| POST | `/documents/{id}/approve` | hr | approve → triggers chunk/embed/index pipeline |
| POST | `/documents/{id}/unpublish` | hr | remove from vector store |
| POST | `/branches/{id}/employees/invite` | hr | invite employee to branch (email/invite code) |
| GET | `/branches/{id}/employees` | hr | list employees in branch |
| PATCH | `/employees/{membership_id}/departments` | hr | set/change department assignments |
| POST | `/employees/{membership_id}/removal-requests` | hr | request removal (goes to branch admin) |

---

## 6. Employee

| Method | Path | Access | Description |
|---|---|---|---|
| POST | `/companies/join` | employee | join via invite code |
| GET | `/employee/scope` | employee | returns current company/branch/department scope (for frontend UI gating) |
| GET | `/employee/documents` | employee | list documents currently in scope (titles only, for transparency) |

---

## 7. Chat / Agent

| Method | Path | Access | Description |
|---|---|---|---|
| POST | `/chat/sessions` | any authenticated user | start a new chat session |
| GET | `/chat/sessions` | any | list own past sessions |
| GET | `/chat/sessions/{id}/messages` | any (own session only) | message history |
| WS | `/chat/sessions/{id}/stream` | any (own session only) | streaming chat — runs the LangGraph agent per TRD §5 |
| POST | `/chat/tools/send-email` | employee | explicit confirm-and-send after agent drafts an email |

**WebSocket message contract:**
```jsonc
// client → server
{ "type": "user_message", "content": "..." }

// server → client (streamed)
{ "type": "token", "content": "..." }
{ "type": "tool_call", "tool": "draft_leave_application", "args": {...} }
{ "type": "citation", "doc_id": "...", "title": "..." }
{ "type": "done" }
```

---

## 8. Audit

| Method | Path | Access | Description |
|---|---|---|---|
| GET | `/audit-log?target_type=&target_id=` | super_admin, branch_admin (own scope only) | filtered audit trail |
