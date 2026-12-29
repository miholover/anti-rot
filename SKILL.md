---
name: anti-rot
description: Audit, clean up, and correct developer docs, agent instructions, and tests against current code. Preserve hard rules and regression coverage. Requires multiple agents.
---

# anti-rot

Use multiple agents with independent contexts, coordinated by the host. If unsupported, report and stop. Audits are read-only. Clean up only requested docs, instructions, tests, and test support files. Leave production code, configuration, CI, and unrelated work untouched. Commit or push only on request.

- **Clean up.** Remove content that no longer serves a purpose, including temporary notes, obsolete steps, and needless history in docs or test comments. Merge duplicates without losing information or coverage. Keep relevant decisions, rationale, compatibility needs, and regression risks.
- **Correct.** Check claims, commands, defaults, APIs, workflows, test preconditions, and assertions against current code and configuration. Fix inaccurate descriptions, broken references, and tests proven stale. Flag uncertain items without changing them.
- **Protect constraints.** Never modify, remove, or weaken hard constraints. Preserve their original wording, scope, conditions, and exceptions. If code conflicts with a constraint, keep valid tests and report both locations without altering the constraint.

## Documentation and instructions

Review each in-scope document, including unchanged sections. Prefer one purpose per document and section. Compare meaning within and across files. Condense in place and link to shared details when useful. Preserve paths, headings, structure, language, and conventions unless asked otherwise.

Respect the existing roles of `AGENTS.md` and `README.md`. Preserve useful navigation, indexes, essential context, and links between documents when trimming or merging content.

## Tests

Limit edits to cleanup, deduplication, and necessary corrections. Prefer one behavior per test. Keep related assertions together. Retain tests that catch distinct failures. Report coverage gaps. Add cases, parameter rows, or assertions only on explicit request.

Remove a case only with proof of at least one condition.

- A named surviving test catches the same regression under equivalent conditions. Preserve distinct valid assertions with their inputs and preconditions. Skip merges requiring new checks.
- The protected behavior was explicitly retired.
- The case cannot catch a relevant failure and has no useful check.

Similarity, failures, skips, or unchanged coverage alone never justify deletion. Never weaken checks for a pass. Run affected tests before and after test edits using project commands. Verify replacements still run after all edits or defer removal. Preserve discovery. Check references before removing support files.

## Finish

Recheck docs, tests, and code for conflicts. Verify links and anchors. Aim to shrink docs and tests separately. Allow growth only for necessary corrections and explain why. Avoid cosmetic rewrites and deletion quotas. Stop when no justified work remains. Revisit decisions only on new evidence.

Always report briefly in chat in the user's language, even if blocked or unchanged. Include scope reviewed and missed, findings, changes, what stayed and why, check results, skips, and open issues. For docs (including instructions) and tests separately, report lines added and removed, net lines, and net characters against the pre-edit working tree.
