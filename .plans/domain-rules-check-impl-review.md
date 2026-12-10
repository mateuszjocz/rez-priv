# Implementation review: domain-rules-check

Verdict: changes needed

Reviewed the untracked files on branch `skill/mateuszjocz-domain-rules-check` (no commit yet, so there is no `git diff main...HEAD`): `plugins/rezerwo-skills/skills/domain-rules-check/SKILL.md` and `evals/cases.yaml`, against `.plans/domain-rules-check.md`. `npm run lint` passes for all skills and `npm test` passes 31/31. Evals were not run.

## Findings
- [major] `plugins/rezerwo-skills/skills/domain-rules-check/SKILL.md:17` – when a project rules file is found, it "fully replaces the embedded list", but `app/context/foundation/zlote-reguly.md` has numbered rules 1–10 and an unnumbered paragraph for the conventions (line 14: UTC, integer grosz, `.down.sql`). In this repository the skill would therefore have no `C1`–`C3` IDs, while the output format (line 72) requires `R<n>|C<n>`. Fix: say that a project file replaces R1–R10 only, and that C1–C3 stay as embedded unless the project file numbers its own conventions; or map the convention sentences of the file to C1–C3 in order of appearance.
- [minor] `plugins/rezerwo-skills/skills/domain-rules-check/SKILL.md:15` – `**/golden-rules.md` is described as "the agreed name for projects with English file names", but nothing in the repository records that agreement. Either drop the pattern or phrase it as a fallback ("also accepted").
- [minor] `plugins/rezerwo-skills/skills/domain-rules-check/SKILL.md:13` – "Glob `.plans/*.md` and ask which one" can stall a non-interactive run. The eval prompts always name a file, so this does not affect the evals; consider "if there is exactly one, use it" before asking.
- [minor] `plugins/rezerwo-skills/skills/domain-rules-check/evals/cases.yaml:1` – no case exercises the rules-file branch (step 2), because `mini-app` has no rules file. Acceptable under the plan (no fixture changes), but worth a follow-up case once a fixture with `zlote-reguly.md` exists.

## Summary
The skill matches the plan: frontmatter passes lint and preflight's allowed fields, R1–R10 keep the source numbering, the judgment rules separate `violation`, `conflict` and `risk`, and the out-of-scope rule for plan–code mismatches is explicit. The three eval cases match the plan's Tests section exactly, with Polish rubric items and the shared `Result:` format check. One real gap remains: the project-file branch drops the convention IDs that the output format relies on.
