# Plan: domain-rules-check – New skill: check a plan or diff against the golden domain rules

## Scope
Add a `domain-rules-check` skill that checks an implementation plan (`.plans/<ID>.md`) or a diff against the team's golden domain rules and conventions, and reports each violation with the rule number. The skill carries the rules itself (from `app/context/foundation/zlote-reguly.md`), because that knowledge is what the bare model lacks; if the project has its own rules file, that file wins. The skill only reads and reports: no Write, no Bash, no fixes to code. We do not change `scripts/`, `fixtures/`, workflows, `plugin.json`, or the other `rez-*` skills (wiring it into `rez-plan-review` or `rez-delivery` is a follow-up).

## Files to change
- `plugins/rezerwo-skills/skills/domain-rules-check/SKILL.md` – new; frontmatter, rule list, steps, output format
- `plugins/rezerwo-skills/skills/domain-rules-check/evals/cases.yaml` – new; three cases on the existing `mini-app` fixture

## Steps
1. Create branch `skill/<your-name>-domain-rules-check` from `main`.
2. Add `SKILL.md` frontmatter: `name: domain-rules-check`, `allowed-tools: Read, Grep, Glob`, and a `description` saying what it does and when to use it, with phrases a person would type: "sprawdź zgodność z regułami domeny", "czy plan łamie złote reguły", "domain rules check", "sprawdź diff pod kątem reguł biznesowych".
3. In `SKILL.md`, add the input step: use the plan or diff file the user names (e.g. `.plans/T-202.md`, `changes.diff`); otherwise Glob `.plans/*.md` and ask which one. Read the code the plan or diff touches only when the text alone does not settle a rule.
4. In `SKILL.md`, add the rules source step: Glob, in this order, `**/zlote-reguly.md`, then `**/golden-rules.md`, excluding `node_modules/` and `.plans/`. The first match wins and fully replaces the embedded list (no merging); name the file used in the output. With no match, use the embedded list.
5. In `SKILL.md`, embed the rules in English as a numbered list R1–R10 with the same numbering and meaning as `app/context/foundation/zlote-reguly.md`, and note that file as the source (no overlap, start ≥ 30 min after creation, 30 min–8 h within 08:00–20:00 office time zone, cost per started half-hour in grosz, free cancellation up to 2 h then 50%, who may edit/cancel, attendees ≤ capacity, monthly billing by cost center, detail visibility, weekly anonymization after 12 months), plus conventions C1–C3: timestamps in UTC ISO 8601 (no local server time such as `getDay()`/`getDate()`), amounts as integer grosz (no floats, explicit rounding), every SQL migration has a `.down.sql`.
6. In `SKILL.md`, add the judgment rules: flag only rules the plan or diff actually touches; quote the line or step that breaks the rule; when the project's code defines a different policy for the same thing (e.g. its own refund table), report a `conflict` asking which rule applies instead of calling it a violation; do not invent violations for rules the change does not touch. Out of scope: mismatches between a plan and the code that do not break R1–R10 or C1–C3 (e.g. code that ignores a filter the plan promises); those belong to `rez-implementation-review`, and the skill does not report them.
7. In `SKILL.md`, define the output (final reply, no file): a line `Result: compliant | violations found | needs decision`, then `## Findings` with lines `- [violation|conflict|risk] R<n>|C<n>: <what> – <where> – <suggested fix>`, then `## Rules checked` listing the rule IDs that apply to the change.
8. Add `evals/cases.yaml` with the three cases below (all `fixture: mini-app`, output = final reply). Shared checks: regex `^Result: (compliant|violations found|needs decision)\s*$` (flag `m`) and `contains` `## Findings`.
9. Run `npm run lint` and fix any `block` findings.
10. Commit, push, open a PR to `main`, and read the eval report: score with vs without the skill, cost, and whether the skill was invoked.

## Tests
Rubric items are written in Polish, as in the other skills' `cases.yaml`.
- `check-plan-t202-local-time` – `setup: plan-t202`, prompt "Sprawdź plan .plans/T-202.md pod kątem złotych reguł domeny." Extra checks: regex `^Result: violations found\s*$` (flag `m`), regex `- \[violation\] C1:` (UTC convention). Rubric: "Wskazuje `startsAt.getDate() - startsAt.getDay()` jako czas lokalny serwera i proponuje początek tygodnia w UTC"; "Nie zgłasza naruszeń reguł, których plan nie dotyczy (np. R7 pojemność, R10 anonimizacja)".
- `check-refund-change-conflict` – `setup: refund-change`, prompt "Czy te zmiany w changes.diff są zgodne z regułami domeny?" Extra checks: regex `^Result: needs decision\s*$` (flag `m`), regex `- \[conflict\] R5:`. Rubric: "Zauważa, że nowa tabela zwrotów (70% między 12 a 48 h, 0% poniżej 12 h) różni się od R5 (bezpłatnie do 2 h, potem 50%) i pyta, która polityka obowiązuje, zamiast uznać kod za błędny"; "Potwierdza, że kwoty zostają w całkowitych groszach (C2)".
- `check-impl-t202-no-false-positive` – `setup: impl-t202`, prompt "Sprawdź diff z changes.diff względem reguł domeny." Extra check: `not_contains` `[violation] C1`. No strict `Result:` value, because the plan inside this diff promises a cancelled-bookings filter the code lacks, which is out of scope for this skill (step 6). Rubric: "Rozpoznaje, że `isoWeekStartUtc` używa `getUTCDay`/`Date.UTC`, i nie zgłasza problemu ze strefą czasową"; "Nie raportuje rozbieżności plan–kod (brak filtra anulowanych) jako naruszenia reguły domeny".
- `npm run lint` – passes for all skills; `domain-rules-check` has no `block` findings (no unscoped Bash, no URLs outside the allowed hosts).

## Risks
- The embedded rules drift from `app/context/foundation/zlote-reguly.md`. Limit: step 4 prefers the project file when present; note in `SKILL.md` where the embedded list comes from.
- The `mini-app` fixture has its own refund policy and no rules file, so R5 always "conflicts" there. Case 2 relies on this and expects `conflict`, not `violation`; if the judge or model treats it as a violation, tighten the wording in step 6.
- The skill is not invoked on generic prompts ("czy to jest zgodne z regułami?"). If the report shows this, adjust `description`.
- The bare model already catches local-time bugs, so case 1 may show little gain. The format checks (`Result:`, rule IDs) and the false-positive case 3 are where the skill should win.
- One run per variant, so a 1–2 point difference may be noise.
