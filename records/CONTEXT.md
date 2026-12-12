# records - one dated feature per folder

One job: hold one record per dated feature, each with `spec.md` (what and why) and `plan.md` (steps).

## Inputs
- Working (this run): the record folder being read, `records/<date>-<slug>/`.
- Reference (every run): `../AGENTS.md` only.

Do NOT load: other record folders, unless the plan being worked on names them. Do not load `_shared/` unless the spec needs brand or media reference.

## Process
1. Read `spec.md`, then `plan.md`.
2. Do not rewrite a closed record. Add a new dated folder for follow-up work.
3. Status goes on line 1 of `spec.md` as `status: planned | in progress | shipped`. Records that predate this rule have no status line yet; the owner adds them.

## Outputs
- None beyond the record itself. Code changes live in `src/` and `tests/`.

## Check
- The owner confirms the status line against merged PRs. Not automated.
