# SURFACE.md — PaySpyre Vendor Portal Surface

## Surface Identity

| Field | Value |
|-------|-------|
| Surface name | Vendor / Partner Portal |
| Repository | dmdwebster-collab/payspyre-vendor-portal-demo |
| Visibility | Public (demo) |
| Primary audience | Integration partners, dental supply vendors, financing providers |
| Authentication role | `vendor`, `partner` |
| URL pattern | `partners.payspyre.com` (prod) / `localhost:3004` (dev) |

---

## What This Surface Does

The Vendor Portal is the B2B-facing hub for PaySpyre's partner ecosystem. Dental supply vendors, financing partners, and technology integrators use this portal to manage their relationship with PaySpyre and connected dental practices.

Key features:
- **Partner dashboard** — aggregate analytics on co-marketed practices, transaction volumes (no patient PHI)
- **Deal management** — track dental practice leads, referrals, and commissions
- **Integration management** — configure and monitor API webhooks, view integration health status
- **Co-marketing tools** — access shared marketing assets, practice referral links
- **Financing partner flows** — (for financing providers) manage instalment plan configurations offered to patients
- **API key management** — generate and rotate integration API keys

---

## How It Relates to Other Surfaces

```
PaySpyre Platform
├── Admin                         — Operators + practice admins
├── Consumer                      — Patients making payments
├── Patient Portal                — Patients: full account + history
└── Vendor Portal (this surface)  — Partners, vendors, integrators
```

All surfaces share:
- Supabase backend (same database, per-surface RLS policies)
- Supabase Auth (role-scoped JWTs)
- Tailwind + shadcn/ui design system
- Zod validation library
- GitHub Actions CI/CD

---

## Vendor Portal-Specific Data Access

- Vendors see **only** their own `vendor_id`-scoped data
- Analytics are aggregate only — no individual patient records or identifiers
- Practice data is abstracted — vendors see `partner_id` references, not `practice_id`
- Webhook payloads from vendors are validated with signature verification before processing
- API keys are hashed before storage — never log raw keys

---

## Key Files in This Surface

```
/app                              — Next.js App Router
  /app/(vendor)/                  — Vendor-authenticated routes
  /app/api/vendor/                — Vendor API routes
  /app/api/webhooks/              — Inbound webhook endpoints
/components/vendor/               — Vendor-specific UI
/components/shared/               — Shared PaySpyre components
```

---

## Environment Variables Required

```bash
# See .env.example for full list
NEXT_PUBLIC_SUPABASE_URL=REPLACE_ME
NEXT_PUBLIC_SUPABASE_ANON_KEY=REPLACE_ME
SUPABASE_SERVICE_ROLE_KEY=REPLACE_ME     # server-side only
WEBHOOK_SIGNATURE_SECRET=REPLACE_ME     # server-side only
NEXT_PUBLIC_APP_URL=REPLACE_ME
```

*Never commit real values. Set in Digital Ocean App Platform environment dashboard.*
