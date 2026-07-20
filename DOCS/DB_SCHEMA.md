# DB_SCHEMA — CorpCompass
### PostgreSQL schema (system of record) + Qdrant payload spec

---

## 1. PostgreSQL Tables

```sql
-- ==========================================================
-- IDENTITY
-- ==========================================================
CREATE TYPE user_platform_role AS ENUM ('platform_admin', 'user');
CREATE TYPE company_role AS ENUM ('super_admin', 'branch_admin', 'hr', 'employee');

CREATE TABLE users (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email               TEXT UNIQUE NOT NULL,
    password_hash       TEXT NOT NULL,
    full_name           TEXT NOT NULL,
    platform_role       user_platform_role NOT NULL DEFAULT 'user',
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    is_active           BOOLEAN NOT NULL DEFAULT true
);

-- ==========================================================
-- ORG STRUCTURE
-- ==========================================================
CREATE TABLE companies (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name                TEXT NOT NULL,
    super_admin_id      UUID NOT NULL REFERENCES users(id),
    invite_code         TEXT UNIQUE NOT NULL,     -- employees use this to join
    is_active           BOOLEAN NOT NULL DEFAULT true,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE branches (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    company_id          UUID NOT NULL REFERENCES companies(id) ON DELETE CASCADE,
    name                TEXT NOT NULL,
    branch_admin_id     UUID REFERENCES users(id),
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (company_id, name)
);

CREATE TABLE departments (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    branch_id           UUID NOT NULL REFERENCES branches(id) ON DELETE CASCADE,
    name                TEXT NOT NULL,
    description         TEXT,
    manager_user_id     UUID REFERENCES users(id),   -- optional dept manager (Phase 2 role)
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (branch_id, name)
);

-- ==========================================================
-- MEMBERSHIP (a user's role/scope WITHIN a company)
-- Kept separate from `users` because platform_role is global,
-- but company_role is per-company membership.
-- ==========================================================
CREATE TABLE company_memberships (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id             UUID NOT NULL REFERENCES users(id),
    company_id          UUID NOT NULL REFERENCES companies(id) ON DELETE CASCADE,
    branch_id           UUID REFERENCES branches(id),          -- NULL only for super_admin
    role                company_role NOT NULL,
    status              TEXT NOT NULL DEFAULT 'active',         -- active | removed
    joined_at           TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (user_id, company_id)          -- v1: one active company per user
);

CREATE TABLE employee_departments (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    membership_id       UUID NOT NULL REFERENCES company_memberships(id) ON DELETE CASCADE,
    department_id       UUID NOT NULL REFERENCES departments(id) ON DELETE CASCADE,
    assigned_by         UUID NOT NULL REFERENCES users(id),     -- HR user
    assigned_at         TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (membership_id, department_id)
);

-- ==========================================================
-- REMOVAL APPROVAL WORKFLOW
-- ==========================================================
CREATE TYPE removal_status AS ENUM ('pending', 'approved', 'rejected');

CREATE TABLE removal_requests (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    membership_id       UUID NOT NULL REFERENCES company_memberships(id),
    requested_by        UUID NOT NULL REFERENCES users(id),     -- HR
    reason              TEXT,
    status              removal_status NOT NULL DEFAULT 'pending',
    decided_by          UUID REFERENCES users(id),               -- branch admin
    decided_at          TIMESTAMPTZ,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- ==========================================================
-- DOCUMENTS
-- ==========================================================
CREATE TYPE doc_visibility AS ENUM ('company_wide', 'branch_wide', 'department');
CREATE TYPE doc_status AS ENUM ('pending_review', 'approved', 'rejected', 'unpublished');

CREATE TABLE documents (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    company_id          UUID NOT NULL REFERENCES companies(id) ON DELETE CASCADE,
    branch_id           UUID REFERENCES branches(id),           -- NULL if company_wide
    uploaded_by         UUID NOT NULL REFERENCES users(id),
    title               TEXT NOT NULL,
    file_path           TEXT NOT NULL,                          -- original file in object storage
    visibility          doc_visibility NOT NULL,
    status              doc_status NOT NULL DEFAULT 'pending_review',
    readiness_notes     JSONB,                                  -- output of the LLM readiness check
    approved_by         UUID REFERENCES users(id),
    approved_at         TIMESTAMPTZ,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE document_departments (   -- many-to-many: a dept-scoped doc can target >1 dept
    document_id         UUID NOT NULL REFERENCES documents(id) ON DELETE CASCADE,
    department_id       UUID NOT NULL REFERENCES departments(id) ON DELETE CASCADE,
    PRIMARY KEY (document_id, department_id)
);

-- ==========================================================
-- CHAT
-- ==========================================================
CREATE TABLE chat_sessions (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id             UUID NOT NULL REFERENCES users(id),
    company_id          UUID REFERENCES companies(id),          -- NULL if pre-join
    started_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE chat_messages (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    session_id          UUID NOT NULL REFERENCES chat_sessions(id) ON DELETE CASCADE,
    role                TEXT NOT NULL,                          -- user | assistant | tool
    content             TEXT NOT NULL,
    cited_doc_ids       UUID[],                                 -- for citation display
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE employee_memory (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id             UUID NOT NULL REFERENCES users(id),
    company_id          UUID NOT NULL REFERENCES companies(id),
    summary_text        TEXT NOT NULL,       -- also embedded into Qdrant, filtered by user_id
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- ==========================================================
-- AUDIT LOG
-- ==========================================================
CREATE TABLE audit_log (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    actor_id            UUID NOT NULL REFERENCES users(id),
    action              TEXT NOT NULL,          -- e.g. 'document.approved', 'employee.removed'
    target_type         TEXT NOT NULL,          -- 'document' | 'membership' | 'department' ...
    target_id           UUID NOT NULL,
    metadata            JSONB,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- ==========================================================
-- PLATFORM ANALYTICS (materialized/aggregated, refreshed periodically)
-- ==========================================================
CREATE TABLE platform_daily_stats (
    date                DATE PRIMARY KEY,
    total_companies     INT NOT NULL,
    total_branches      INT NOT NULL,
    total_employees     INT NOT NULL,
    total_documents     INT NOT NULL,
    total_chat_messages INT NOT NULL
);
```

### Indexing notes
```sql
CREATE INDEX idx_membership_user ON company_memberships(user_id);
CREATE INDEX idx_membership_company ON company_memberships(company_id);
CREATE INDEX idx_empdept_membership ON employee_departments(membership_id);
CREATE INDEX idx_documents_company_branch ON documents(company_id, branch_id, status);
CREATE INDEX idx_chatmsg_session ON chat_messages(session_id);
CREATE INDEX idx_audit_target ON audit_log(target_type, target_id);
```

---

## 2. Qdrant Collections

### 2.1 `company_documents` (main knowledge collection)
Vector: embedding of chunk text (dim depends on embedding model, e.g. 1024 for `bge-m3`).

Payload:
```json
{
  "doc_id": "uuid",
  "company_id": "uuid",
  "branch_id": "uuid | null",
  "department_ids": ["uuid", "..."],
  "visibility": "company_wide | branch_wide | department",
  "status": "approved",
  "chunk_index": 0,
  "source_title": "string"
}
```

### 2.2 `employee_memory` (per-employee long-term memory)
Payload:
```json
{
  "user_id": "uuid",
  "company_id": "uuid",
  "memory_id": "uuid",
  "created_at": "iso8601"
}
```
Every query against this collection **must** include `must=[FieldCondition(key="user_id", match=MatchValue(value=current_user.id))]` — no `should`, no optional — this is the one place a filter mistake is most dangerous, so keep it structurally simple (single mandatory match, not part of a compound OR).

### 2.3 Payload indexing (Qdrant)
Create payload indexes on `company_id`, `branch_id`, `department_ids`, `status`, and `user_id` (on the memory collection) for fast filtered search at scale.
