---
name: anti-rot
description: Audit or clean up developer docs, agent instructions, and tests against current code. Remove stale or redundant content. Preserve hard rules and regression coverage. Requires multiple agents.
---

# anti-rot

Use multiple agents with independent contexts, coordinated by the host. If unsupported, report and stop. Audits are read-only. Clean up only requested docs, instructions, tests, and test support files. Leave production code, configuration, CI, and unrelated work untouched. Commit or push only on request.

Check claims, commands, defaults, APIs, workflows, test preconditions, and assertions against current code and configuration. Correct stale descriptions. If code violates a contract, keep the rule and valid tests. Cite both locations. Leave unverifiable claims intact and flag them.

Cut obsolete steps and needless history from docs and test comments, even if unique. Drop outdated progress notes, completed plans, and superseded workarounds. Keep relevant decisions, rationale, constraints, compatibility needs, and regression risks.

## Documentation and instructions

- Review every in-scope document, including unchanged sections. Prefer one purpose per document and section. Condense passages in place. Preserve paths, headings, structure, language, and conventions unless asked otherwise.
- Compare meaning within and across pages. Cut redundant explanations. Link when sufficient. Repeat what readers need to use each page safely on its own.
- Keep hard rules visible where they apply, preserving scope, exceptions, and force. Recheck consistency across docs, tests, and code. Verify links and anchors.

## Tests

Prefer one behavior per test. Keep related assertions together and retain similar tests that catch different failures. Limit edits to cleanup, deduplication, and necessary corrections. Report coverage gaps. Add cases, parameter rows, or assertions only on explicit request.

Remove a case only with proof of at least one condition.

- A named surviving test catches the same regression under equivalent conditions. Preserve distinct valid assertions with their inputs and preconditions. Skip merges requiring new checks.
- The protected behavior was explicitly retired.
- The case cannot catch a relevant failure and has no useful check.

Similarity, failures, skips, or unchanged coverage alone never justify deletion. Never weaken checks for a pass. Run affected tests before and after test edits using project commands. Verify replacements still run after all edits or defer removal. Preserve discovery. Check references before removing support files.

## Finish

Aim to shrink docs and tests separately. Allow growth only for necessary corrections and explain why. Avoid cosmetic rewrites and deletion quotas. Stop when no justified work remains. Revisit decisions only on new evidence.

Always report briefly in chat in the user's language, even if blocked or unchanged. Include scope reviewed and missed, findings, changes, what stayed and why, check results, skips, and open issues. For docs (including instructions) and tests separately, report lines added and removed, net lines, and net characters against the pre-edit working tree.
