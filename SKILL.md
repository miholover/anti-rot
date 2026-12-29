---
name: anti-rot
description: Multi-agent audit and cleanup of developer docs, agent instructions, and tests against current code.
---

# anti-rot

Use multiple agents with independent contexts, coordinated by the host. If unsupported, report and stop. Audits are read-only. Only clean up, deduplicate, or correct in-scope docs, instructions, tests, and test support files. Leave production code, configuration, CI, and unrelated edits untouched. Commit or push only on request.

- Prefer deletion, merging, and in-place fixes. Reuse existing content before adding anything. Cut obsolete steps, temporary notes, and history with no lasting value. Keep relevant decisions, rationale, compatibility needs, and regression risks.
- Verify claims, commands, defaults, APIs, workflows, test preconditions, and assertions against code and configuration. Fix proven errors and broken references. Leave uncertain items intact and flag them.
- Never modify, remove, or weaken hard constraints. Preserve original wording, scope, conditions, and exceptions. If code conflicts, keep valid tests and report both locations.

## Documentation and instructions

Review each in-scope document fully. Prefer one purpose per document and section. Deduplicate by meaning within and across files. Preserve paths, headings, structure, language, and conventions unless asked otherwise.

Preserve the roles of `AGENTS.md` and `README.md`, including navigation, indexes, and essential context. Add links only to replace substantial repetition, fill a navigation gap, or meet project rules. By default, report audit findings, implementation gaps, and follow-ups only in chat.

## Tests

Find stale, temporary, duplicate, or ineffective tests. Group checks by behavior and compare the failures they catch. Prefer in-place fixes for behavior still in use. Report coverage gaps. Add cases, parameter rows, or assertions only on explicit request.

Remove cases, setup, mocks, assertions, or checks of implementation details only if proven to add no verification value. Preserve isolation, contracts, distinct regression coverage, and valid assertions with their inputs and preconditions. If unsure, keep and report.

Case deletion also requires evidence for at least one condition.

- A named surviving test catches the same regression under equivalent conditions. Skip merges requiring new checks.
- The behavior was explicitly retired.
- The test cannot catch a relevant failure and has no useful check.

Similarity, failures, skips, or unchanged coverage alone never justify removal. Never weaken checks to pass. Run affected tests before and after test edits using project commands. Verify replacements still run after all edits or defer removal. Preserve discovery and check references before removing support files.

## Finish

Recheck consistency across docs, tests, and code. Verify links and anchors. Aim to shrink docs and tests separately without quotas or cosmetic edits. Grow only for necessary corrections. Stop when no justified change remains. Revisit decisions only on new evidence.

Always report briefly in chat in the user's language, even if blocked or unchanged. Include scope, omissions, changes, what stayed and why, check results, skips, and open issues. Measure this run against the pre-edit working tree. Report lines added and removed, net lines and characters separately for docs (including instructions) and tests. Count links added and removed. Explain any growth.
