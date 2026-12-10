# Plan review: domain-rules-check

Verdict: ready

Second review, after the plan was updated for the first review's findings. No ticket file exists for this ID; requirements were taken from the plan's Scope and `app/context/foundation/zlote-reguly.md`. Re-checked against `fixtures/mini-app/patches/plan-t202.patch` (`getDate() - getDay()` week start), `refund-change.patch` (70% / 12 h table), `impl-t202.patch` (`isoWeekStartUtc` with `getUTCDay`/`Date.UTC`, no `status` filter), `scripts/eval-preflight.mjs`, `scripts/lint-skill.mjs` and `scripts/run-eval.mjs`.

All five findings of the first review are resolved:
- `impl-t202` case no longer requires `Result: compliant`; step 6 puts plan–code mismatches out of scope, and the rubric checks that the missing cancelled filter is not reported as a domain violation.
- Every case except `impl-t202` checks its expected `Result:` value.
- Rules-file lookup has fixed patterns, order, exclusions (`node_modules/`, `.plans/`) and precedence (first match replaces the embedded list).
- Rubric items are in Polish.
- R1–R10 keep the numbering of `zlote-reguly.md`, which is named as the source.

## Findings
- [minor] Step 4 looks for `**/golden-rules.md`, a file that exists nowhere in the repository or the fixture. It is harmless, but it is a guess; either drop it or say in `SKILL.md` that it is the agreed name for projects with English file names.
- [minor] Step 8 still lists the generic `^Result: (compliant|violations found|needs decision)` regex as a shared check, while cases 1 and 2 now add a stricter `Result:` check. Keep both (the generic one guards the format in case 3), but say so explicitly so the implementer does not drop it as a duplicate.

## What is good
- The skill's boundary is now clear: domain rules and conventions only, with plan–code fidelity left to `rez-implementation-review`.
- Each case tests a different behavior: a real violation (C1), a policy conflict (R5 → `needs decision`), and no false positive (UTC code).
- Checks target the skill's own contribution (rule IDs, `Result:` line, finding categories), which is where CONTRIBUTING says skills win in evals.
- No fixture, script or workflow changes, so no owner review is needed.
- Risks cover rule drift, invocation by `description`, eval noise and the fixture's own refund policy.
