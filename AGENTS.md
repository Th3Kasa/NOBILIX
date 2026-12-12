# NOBILIX

Operations console and public site for the TrapMan mobile game. Next.js 16 App Router on Vercel. Firebase Admin, App Store Connect, TOTP plus passkey sign-in.

## Where things live

| Folder | What it holds |
|---|---|
| `src/` | app code. Console routes under `src/app/console/(dashboard)/trapman/`, legal copy under `src/content/trapman/` |
| `tests/` | `node --test` suite, run with `npm test` |
| `public/` | served assets. `public/assets/generated/` is hashed and checked by tests; do not edit by hand |
| `_shared/` | factory: stable reference loaded by feature work. `_shared/brand/art-direction.md` is the canonical art direction |
| `records/` | product: one folder per dated feature, `spec.md` (what and why) and `plan.md` (steps). Contract in `records/CONTEXT.md` |
| `scripts/` | ops scripts (`seed-admin.mjs`, `create-admins.mjs`, `generate-design-assets.mjs`). Stays here; see below |
| `docs/` | `trapman-ios-receipt.md` only. Unclassified, left in place for the owner |

## Route by task

| If | Go to |
|---|---|
| changing app behaviour or UI | `src/` (find the route, then its components) |
| changing tests | `tests/`; run `npm test` |
| brand, colour, art direction | `_shared/brand/art-direction.md`, then `DESIGN.md` |
| media briefs | `_shared/media/` |
| planning or reviewing a feature | `records/<date>-<slug>/spec.md`, then `plan.md` |
| ops or admin seeding | `scripts/` (usage in each file's header) |

## Deliberate exceptions (ICM rule: breaks are written down)

- `DESIGN.md` and `PRODUCT.md` stay at the root. The impeccable design tooling in `.claude/skills/impeccable/` loads them from there.
- `scripts/` stays at the root. `.env.example` names `scripts/` paths and must not be edited in this pass.
- Tool-bound paths do not move: `.claude/`, `.github/`, `.design-sync/`, `skills-lock.json`, `public/`, and the toolchain files at the root.

## Rules

- New feature specs and plans go to `records/`, not `docs/superpowers/`. Set the status on line 1 of `spec.md` when work starts.
- Do not rewrite a closed record; add a new dated folder instead.

<!-- BEGIN:nextjs-agent-rules -->
# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` before writing any code. Heed deprecation notices.
<!-- END:nextjs-agent-rules -->
