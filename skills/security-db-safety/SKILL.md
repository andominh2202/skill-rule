---
name: security-db-safety
description: "OWASP security audit, secrets leak prevention, PostgreSQL optimization, and destructive DB/migration locks. Use for auth, SQL, or migrations."
license: MIT
---

# Security & Database Safety

Hard safety gates for application security, secrets hygiene, and zero-data-loss database operations.

## Hard Safety Locks (Non-Negotiable)

1. **Secrets & `.env` Protection:**
   - Never hardcode API keys, passwords, JWT secrets, or connection strings in source code, tests, or logs.
   - Never print, echo, commit, or upload `.env*`, credential files, or private keys. Ensure `.env*` is in `.gitignore`.
   - Redact tokens/PII from error responses and structured logs.
2. **Destructive Database Lock:**
   - **NEVER execute** `DROP TABLE`, `DROP COLUMN`, `DROP DATABASE`, `TRUNCATE`, `DELETE` without `WHERE`, `prisma migrate reset`, `prisma db push --force-reset`, or irreversible data migrations without explicit user confirmation.
   - Before any schema migration: inspect the current schema, assess lock duration (`ACCESS EXCLUSIVE`), table-rewrite risk, data-loss impact, and document rollback/recovery steps.
   - Never edit already-deployed migrations; keep schema DDL and large data backfills in separate steps.

## Quick Audit Gates

### Application Security (OWASP)
- **Input & Injection:** Validate all external input with strict schemas (allowlists); always use parameterized queries; sanitize HTML/URLs to prevent XSS/SSRF/path traversal.
- **Auth & Authz:** Enforce authentication AND object-level authorization (IDOR/RLS checks) on every endpoint/server action; use `httpOnly`/`Secure`/`SameSite` cookies and constant-time comparisons for secrets/signatures.
- **Uploads & Dependencies:** Enforce file size, MIME, and extension allowlists; avoid unsafe deserialization and dynamic code execution.

### Database & PostgreSQL
- **Indexes & Queries:** Index foreign keys and `WHERE`/`JOIN` columns; use `CREATE INDEX CONCURRENTLY` on existing large tables; prefer cursor pagination over `OFFSET`; avoid N+1 queries and `SELECT *`.
- **Types & RLS:** Prefer `bigint`/`UUIDv7`, `text`, `timestamptz`, `numeric`; wrap auth helpers in RLS as `(SELECT auth.uid()) = user_id`; keep transactions short (no external API calls inside locks).
- **ORM Traps (Prisma):** Remember `updateMany`/`deleteMany` return `{ count }` and skip `@updatedAt`; watch `$transaction` timeouts and serverless connection limits; never run `migrate dev` against production.

## Progressive References (Read Only What Applies)

- PostgreSQL indexes, RLS, locking, diagnostics: [postgres-patterns.md](references/postgres-patterns.md)
- Zero-downtime migrations (expand-contract, backfills, SQL examples): [database-migrations.md](references/database-migrations.md)
- Detailed OWASP & auth/payment security patterns: [owasp-security.md](references/owasp-security.md)
- Cloud & infrastructure hardening: [cloud-infrastructure-security.md](references/cloud-infrastructure-security.md)
- Prisma ORM patterns & traps: [prisma-traps.md](references/prisma-traps.md)
