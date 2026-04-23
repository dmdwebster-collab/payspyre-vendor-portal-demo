# CLAUDE.md — PaySpyre Vendor Portal Demo
<!-- Read this file before every session. It is your briefing document for this project. -->

## Project Overview

PaySpyre is a dental-focused payments and call intelligence platform. This repository is the **Vendor Portal Surface** — the partner and vendor-facing portal for dental supply partners, financing providers, and integration partners. It provides deal management, co-marketing tools, integration health monitoring, and partner analytics.

**Surface:** Vendor / Partner Portal  
**Audience:** Integration partners, dental supply vendors, financing partners  
**Related surfaces:** admin-demo (admin/ops), consumer-demo (payments), patient-portal-demo (patient portal)

See `SURFACE.md` for full surface documentation.

Owner: Dr. Michael Webster  
Status: Active development (demo)  
Repository: public — dmdwebster-collab/payspyre-vendor-portal-demo

---

## PaySpyre Architecture (Shared Across All Surfaces)

PaySpyre is a multi-surface SaaS product. All surfaces share:
- Same Supabase backend with per-practice RLS isolation
- Same auth provider (Supabase Auth)
- Same design system (Tailwind + shadcn/ui)
- Same validation library (Zod)
- Same API convention (Next.js API routes under `/app/api/`)

Each surface has its own Next.js app with role-scoped routing and RLS-enforced data access.

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | Next.js 14 (App Router), React, TypeScript, Tailwind CSS |
| UI Components | shadcn/ui |
| Backend | Next.js API Routes + Supabase Edge Functions |
| Database | Supabase (Postgres with RLS, vendor-scoped) |
| Auth | Supabase Auth (JWT, vendor role) |
| API Integration | Webhook infrastructure for partner integrations |
| AI | Claude API — claude-sonnet-4-5 (partner analytics summaries) |
| Hosting | Digital Ocean App Platform |
| CDN/DNS | Cloudflare |
| CI/CD | GitHub Actions |
| Validation | Zod (all inputs) |

---

## Critical Rules

### NEVER:
- Expose patient PHI to vendor partners — vendors see aggregate analytics only
- Allow one vendor to see another vendor's data (RLS must enforce `vendor_id`)
- Expose practice-specific patient data to integration partners
- Hard-code partner API keys, webhook secrets, or any credentials
- Bypass RLS — all queries scoped by `vendor_id` and `partner_id`
- Commit `.env`, `.env.local`, or real credentials
- Use real data in development — synthetic/demo data only

### ALWAYS:
- Aggregate patient data before exposing to vendor analytics (no individual patient records)
- Validate all webhook payloads with Zod before processing
- Scope every Supabase query by `vendor_id`
- Verify vendor role in every API route
- Log all partner API calls with timestamps for audit trail

---

## Planning Process

**Before writing any code:**
1. Enter plan mode
2. List all files to change
3. Confirm vendor data isolation is maintained
4. Any webhook or integration change requires plan mode review
5. Write checklist and wait for approval

**Subagent rule:** Propose breakdown for >3 file changes.

---

## Code Conventions

- Tailwind CSS only — no inline styles
- Server components by default
- shadcn/ui for all inputs, dialogs, tables
- Zod validation on every input and webhook payload
- Vendor-specific components in `/components/vendor/`
- Shared PaySpyre components in `/components/shared/`

---

## Commands

### Auto-Approve (safe)
```bash
npm run lint
npm run typecheck
npm run test
git status
git diff
ls
cat [file]
supabase gen types typescript --local
curl [read-only public endpoint]
```

### Require Approval
```bash
git commit
git push
supabase db push
npm install [package]
# editing any .env file
# deleting any file
```

---

## Model Selection Guidance

| Task | Model |
|------|-------|
| Architecture planning | claude-opus-4-5 (plan mode) |
| Feature implementation | claude-sonnet-4-5 |
| Code review | claude-sonnet-4-5 |
| Analytics summaries | claude-sonnet-4-5 |

**Rule:** Opus plan → Sonnet execute → Sonnet review.

---

## Mistake Prevention Log
<!-- Append every Claude error here. Never delete entries. -->
- Vendor analytics must never include individual patient records — aggregated counts only
- Webhook endpoints must validate signatures before processing payloads
- Vendor role must be verified in every API route — not just in UI guards
- Never expose `practice_id` list to vendors — use abstracted `partner_id` references
- Integration health checks should not expose internal service URLs
