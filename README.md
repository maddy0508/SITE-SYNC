# SITE-SYNC

> **Governance precedence — 25 December 2026 (draft notice):** The product roadmap and milestone labels below are historical product-direction material. For current milestone sequencing and operative scope, use the [locked Master Blueprint](MASTER_BLUEPRINT/MASTER_BLUEPRINT.md), formally approved execution packages and the reconciled [MMM-158](https://linear.app/mmmck/issue/MMM-158/m3-map-gis-operating-surface-v141-recovered-pending-ep-70-approval) record. The issue records evidence and dependencies; it does not itself approve an execution package.
>
> M2 Projects & Sites was accepted under EP-6.0 on 29 October 2026 ([booked acceptance](https://github.com/maddy0508/SITE-SYNC/commit/a0e9b7fa2ace8dc0bbca5879ed63f1e1d72fc014)). That reference-domain gate is distinct from Android product qualification. M3 Map/GIS remains non-operative: later v1.41 contract recovered, ratification and governing interpretation unresolved, AC-15 amendment/signing evidence outstanding. Do not implement M3 before human approval, verified EP-7.0 freeze/sign/tag and E-01–14 READY. Do not treat the older M2 TODAY / M3 PEOPLE roadmap as operative milestone authority.
>
> Preserve the historical text below. This documentation notice does not approve M3, change production, reopen M2, or modify any locked package.

SITE-SYNC is a native Android, offline-first field-operations platform for construction and solar projects.

It is not an attendance app with extras. The product connects people, work, safety, documents, map/GPS, spatial progress, reporting, analytics, communications and administration into one secure operational record.

## Product direction

The delivery sequence is:

`M1 Trust Foundation → M2 TODAY → M3 PEOPLE → M4 PRE-STARTS/Safety → M5 MAP/GPS + Spatial Progress → M6 Reporting/Analytics → M7 Communications/Notifications → M8 Admin/Hardening/Release`

The site/project and map are central operating surfaces.

## M1 hard gate

M1 proves the trustworthy operational-record foundation:

`Login → company/project context → worker identity → QR → offline attendance → durable command → Supabase effect → reconciliation → timesheet derivation → audit/RLS proof → Android release verification`

M1.7 and M1.8 are the final M1 gate. Do not extend M1 with speculative infrastructure milestones.

## Product development model

After M1 closes, build visible vertical slices end-to-end:

`domain → Supabase/RLS → local projection → repository → service → UI → real data → tests → physical Android verification`

Backend infrastructure exists to support a product slice; it does not become the product itself.

## Project instructions

- `AGENTS.md` — agent operating instructions.
- `.github/copilot-instructions.md` — Copilot/project execution rules.
- `docs/SITE-SYNC-PRODUCT-ROADMAP.md` — complete product roadmap and feature scope.
- `docs/SITE-SYNC-PROJECT-RULES.md` — source-of-truth, security, offline and verification rules.
- `docs/superpowers/specs/2026-09-14-site-sync-product-direction-design.md` — approved product-direction design.
- `docs/superpowers/plans/2026-09-14-site-sync-product-roadmap.md` — implementation plan.

## Platform constraints

- React Native + TypeScript.
- Native Android project.
- React Native Community CLI; no Expo/EAS unless a future decision explicitly changes this.
- Hermes.
- Supabase/PostgreSQL.
- PostgreSQL RLS.
- SQLite local persistence.
- Durable offline commands and deterministic reconciliation.
- Standalone Android verification.

## Definition of done

A feature is not complete because a schema, migration, service, mockup or placeholder screen exists. Completion requires a real end-to-end workflow, persisted data, correct permissions, relevant tests, explicit failure/offline states and physical Android acceptance with evidence recorded in Linear.
