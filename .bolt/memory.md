# Project memory

## Product intent & audience

- Project: **AcademyFlow** — school administration app (attendance, parent call tracking, staff management, student records), cloned from GitHub (`rearahad200666-png/acadmy.flow`).
- Audience: school administrators/staff.
- Roadmap direction: phased multi-academy → multi-branch implementation. Phase 1 (schema/auth plumbing) and Phase 2 (data isolation) complete; **Multi-Branch Phase 1 (backend foundation) complete** — neither migration set applied to any deployed DB.

## Brand personality & voice

- Not yet established; existing app UI/copy is the baseline until user requests changes.

## Visual design & UX direction

- Cloned repo styling stands; no UI changes yet (signup/UI work deferred to later phases).

## Decisions, constraints & rationale

- Stack: Vite + React frontend; backend is a Cloudflare Worker with Cloudflare D1 (`worker/` directory, own tsconfig — app and Worker typechecked separately).
- Preview proxies to the deployed Cloudflare Worker; git blocked in workspace (repo via archive download). `DEPLOYMENT.md` covers deploying one's own Worker + D1. User chose Cloudflare over Supabase — do not use Supabase.
- User works from an approved scope; expects exact-scope adherence, typecheck + production build verification, and a report of changed files/gaps. No unrelated refactoring or UI redesign.
- **Multi-academy Phase 1 (complete, unapplied):** migration `0006_academies.sql` (academies table, fixed-id default academy seed, nullable `academy_id` + FK + index on 11 tables, backfilled; `settings`/`login_throttle` unstamped); tokens embed `academyId` re-verified per request; audit events stamped; bootstrap-admin assigns default academy.
- **Multi-academy Phase 2 (complete, Worker only):** all reads/updates/deletes filter by authenticated `academyId`; cross-academy direct-ID access returns 404. New records inherit academyId from the authenticated user, never client input; class/section ownership validated on student create/move. Per-academy class-name uniqueness (409). Settings intentionally global; login/health/login-throttle unscoped. Staff UPDATEs double-filtered (defense-in-depth).
- **Multi-Branch Phase 1 (complete, Worker + migration only, no infra changes, migration unapplied):**
  - Migration `0007_branches.sql`: `branches` table (each branch belongs to exactly one academy, per-academy name uniqueness), deterministic-id "Main Branch" seeded per existing academy, nullable `branch_id` + FK + index added to 10 operational tables (staff, classes, sections, students, attendance sessions/records, verifications, call jobs, call notes, monthly fees), all backfilled to the academy's Main Branch. Existing records and Phase 1 FKs preserved; `audit_events`, `settings`, `login_throttle` remain unstamped.
  - Authenticated CRUD routes: list (optional archived included), create, update, archive/unarchive — all scoped to caller's academy (foreign branch ID → 404). Writes admin-only, reads open to all staff roles (matches class/section pattern). In-academy duplicate name → 409. Archiving an academy's only active branch is refused so records are never stranded. Branch changes audit-logged with academy stamped.
  - No branch delete by design — archive only, mirroring classes/sections (history preserved).
  - Files changed: `migrations/0007_branches.sql` (new), `worker/src/db.ts`, `worker/src/index.ts`. No frontend changes.
- Standing rule: never trust client-supplied academy/class/section/branch IDs for ownership; always validate against the caller's academy.

## Open questions & assumptions

- Migrations 0006 and 0007 not yet applied; until applied, branch endpoints will fail at runtime, and historical rows with NULL `academy_id` are invisible.
- Nothing reads `branch_id` yet — operational routes still scope only by academy; branch-level filtering of students/attendance/fees/staff is the next phase's work.
- Branch name uniqueness is exact-match only (DB constraint); case-insensitive uniqueness ("North" vs "north") is a possible gap.
- Settings are a single global row; per-academy settings need a schema decision in a later phase.
- Email uniqueness is global (login queries by email only) — one account per email across academies.
- Later phases likely include signup, UI work — not yet scoped.
- Is the original owner's deployed Worker reliable for preview/use?
- Any cosmetic or feature changes desired beyond the multi-academy/branch roadmap?