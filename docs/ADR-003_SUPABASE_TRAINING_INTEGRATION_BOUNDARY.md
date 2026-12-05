# ADR-003: Supabase Training Integration Boundary

- **Date:** 2026-11-26
- **Status:** Draft — pending owner architecture decision; implementation defaults are fail-closed
- **Related:** ADR-002 and GitHub issue #2

## Current operating boundary

Until an owner approves a superseding architecture decision, the Django 5.x and
PostgreSQL 16 runtime defined by ADR-002 remains the sole candidate
authoritative system for production tenant, accounting, document, audit,
payment, and fiscal data. A Supabase project is not an authoritative production
database merely because it is connected to the repository, browser, or
deployment provider.

The repository's `supabase/migrations/` schema supports an optional synthetic
workspace mirror for the React training simulator. It is a distinct schema from
the Django migrations and must not be applied to an existing Supabase project
as a substitute for reviewing, provisioning, and operating the Django
PostgreSQL production schema.

## Enforcement

Browser Supabase access is disabled unless both conditions are true:

1. `VITE_APP_MODE=training`; and
2. `VITE_ENABLE_TRAINING_SUPABASE_SYNC=True`.

When enabled, it may use only an approved non-production Supabase project and
synthetic training data. The browser may contain only a public publishable/anon
key. Service-role keys, database URLs, Django secrets, gateway secrets, and
private document credentials are prohibited from `VITE_*` variables, local
storage, source maps, traces, and artifacts.

## Consequences

- Do not apply `supabase/migrations/*` to a connected project until a named
  owner approves that non-production target and its RLS test plan.
- Do not configure the public Vercel training deployment with a production
  Supabase URL or production data.
- A successful browser mirror test is not evidence of Django/PostgreSQL
  production readiness, backup acceptance, or authority to admit real data.
- Any future decision to host Django on Supabase PostgreSQL requires a separate
  approved architecture and operations decision covering restricted roles, RLS,
  migration ownership, private storage, backups, restore evidence, and
  credential custody.
