---
name: anti-rot
description: Audit or clean up stale, conflicting, or redundant developer docs, agent instructions, and automated tests. Preserve project rules and regression coverage. Requires multiple agents.
---

# anti-rot

Use multiple agents with independent contexts. Leave coordination to the host. If unavailable, report the limitation and stop before editing.

Respect the requested scope. Audits are read-only. For cleanup, make the smallest justified changes to the requested docs, instructions, or tests, including their fixtures and snapshots. Use production code, configuration, and CI as evidence. Leave them and unrelated work untouched. Commit or push only on request.

## Documentation and instructions

- Edit in place. Keep paths, headings, and document structure unless the user asks for reorganization. Preserve the project's language and conventions.
- Check claims against current sources. Code shows what happens. A contract says what must happen. Correct stale descriptions. Preserve hard rules, their scope, exceptions, and strength. Report unresolved conflicts without rewriting requirements to match a defect.
- Remove completed plans, temporary notes, and duplicate explanations when they add no lasting information. Keep decisions that still matter, their reasons, and recurring pitfalls. Give shared details one clear home where a link suffices. Keep mandatory instructions visible where they apply.
- Check the result for contradictions, broken references, and lost constraints. A new reader should understand it without the cleanup conversation.

## Tests

By default, limit test edits to cleanup, deduplication, and necessary corrections to existing checks. Do not add cases (including parameter rows) or assertions unless the user explicitly asks for them. Report coverage gaps in the final summary without filling them.

Identify the failure each test can catch. Remove a case only when evidence establishes at least one of these conditions.

- A named surviving test catches the same regression under equivalent conditions. When merging, preserve each distinct valid assertion with its original inputs and preconditions. Keep the original case if the merge would require a new check. Verify that the replacement survives all edits.
- The protected behavior was explicitly retired.
- The test cannot detect a relevant failure and has no meaningful check to preserve.

Similarity, unchanged coverage, failures, and skips alone never justify removal. Never weaken assertions to make a suite pass. Run affected tests before and after test changes using the project's own commands. Confirm the retained cases actually ran. Defer removals that rely on unverified replacements. Preserve test discovery and check references before removing support files.

## Finish

Stop when no justified change remains. Revisit a decision only if relevant evidence changes. Zero deletions is a valid result.

Always report briefly in the user's language, including on partial, blocked, or unchanged runs. State the scope reviewed, findings and actual changes, what was preserved and why, verification results, and unresolved issues. Distinguish skipped or unrun checks from passes. Keep the report in the conversation unless requested otherwise.
