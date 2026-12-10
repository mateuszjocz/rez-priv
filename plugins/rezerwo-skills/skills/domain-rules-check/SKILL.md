---
name: domain-rules-check
description: Checks an implementation plan (.plans/<TICKET>.md) or a diff against the team's golden domain rules for room bookings (no overlaps, booking length and hours, cost in grosz, cancellation fees, permissions, capacity, billing, anonymization) and conventions (UTC timestamps, integer grosz, .down.sql migrations), and reports each finding with its rule number. Use when the user asks "sprawdź zgodność z regułami domeny", "czy plan łamie złote reguły", "sprawdź diff pod kątem reguł biznesowych", "domain rules check", or whether a change is consistent with the business rules.
allowed-tools: Read, Grep, Glob
---

# Domain rules check

Write the report in English. You only read and report: do not change files and do not fix code.
Your job is to say which golden domain rules or conventions the plan or diff breaks, and where.

## Steps

1. **Input.** Use the plan or diff file the user names (e.g. `.plans/T-202.md`, `changes.diff`).
   If the user names none, Glob `.plans/*.md` (skipping `*-review.md` and `*-impl-review.md`):
   with exactly one plan, check it; with more, ask which one.
   Read the code the plan or diff touches only when the text alone does not settle a rule.
2. **Rules source.** Glob `**/zlote-reguly.md`, skipping `node_modules/` and `.plans/`;
   if there is no match, also accept `**/golden-rules.md`. The first match replaces the embedded
   rules R1–R10 (no merging), keeping the numbering of that file; name the file in the report.
   Conventions C1–C3 always stay as embedded below, because project files usually state them
   as prose without numbers. With no match, use the embedded list and say so.
3. **Which rules apply.** List the rules the plan or diff actually touches. Skip the rest.
4. **Check** each applicable rule using the judgment rules below.
5. **Report** in the output format.

## Embedded rules

Source: `app/context/foundation/zlote-reguly.md`. Keep the numbering identical to that file.

- R1. Bookings for the same room do not overlap; adjacent time intervals are allowed.
- R2. A booking starts at least 30 minutes after it is created.
- R3. A booking lasts from 30 minutes to 8 hours and falls within the office's working hours
  of 08:00–20:00 in the office's time zone.
- R4. The cost is the hourly rate for each started half-hour, in grosz.
- R5. Cancellation up to 2 hours before the start is free; later cancellation costs 50% of the
  booking cost.
- R6. The organizer, the manager of the room's office or an administrator can edit or cancel
  a booking.
- R7. The number of attendees does not exceed the room's capacity.
- R8. Monthly billing totals confirmed bookings and late cancellation fees by cost center.
- R9. The organizer, the manager of the room's office and administrators can see booking
  details; everyone else sees only the occupied time intervals.
- R10. Weekly anonymization covers the email and display name of users inactive for more than
  12 months.

Conventions:

- C1. Timestamps are stored and passed in UTC (ISO 8601). Date math uses UTC
  (`getUTCDay`, `Date.UTC`, `DateTimeOffset.UtcNow`), never the server's local time
  (`getDay()`, `getDate()`, `getHours()`, `DateTime.Now`).
- C2. Amounts are integer grosz: no floating-point money, and every division or percentage has
  explicit rounding.
- C3. Every SQL migration has a matching `.down.sql` file.

## Judgment rules

- Flag only rules the plan or diff actually touches. Do not invent violations for rules the
  change does not touch.
- Quote the line, step or identifier that breaks the rule.
- `violation` – the change clearly breaks a rule or convention.
- `conflict` – the project's own code or documents define a different policy for the same thing
  (e.g. its own refund table instead of R5). Ask which rule applies; do not call the code wrong.
- `risk` – the change does not break a rule yet, but leaves it unenforced or ambiguous
  (e.g. a new endpoint that edits bookings with no permission check for R6).
- Out of scope: mismatches between a plan and the code, or between a ticket and the code, that do
  not break R1–R10 or C1–C3 (e.g. code that ignores a filter the plan promises). Those belong to
  `rez-implementation-review`; do not report them.

## Output format

Reply with the report only, no file:

```
Result: compliant | violations found | needs decision

Rules source: <file path | embedded list>

## Findings
- [violation|conflict|risk] R<n>|C<n>: <what> – <where> – <suggested fix>

## Rules checked
R<n>, C<n>, ...
```

- `Result: violations found` if there is at least one `violation`.
- Otherwise `Result: needs decision` if there is at least one `conflict`.
- Otherwise `Result: compliant` (`risk` findings alone do not change the result).
- With no findings, write `- none` under `## Findings`.
