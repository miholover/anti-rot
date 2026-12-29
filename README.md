# anti-rot

English · [简体中文](README.zh-CN.md)

A multi-agent skill for keeping developer docs, project instructions, and tests consistent with current code. Aim for one purpose per section or test.

## Try it

- **Audit**  Use anti-rot to check the release docs and tests. Show evidence. Leave files unchanged.
- **Cleanup**  Use anti-rot to trim the release docs and tests in place. Summarize the changes.

Both modes check each document and relevant tests against current code and configuration. Cleanup preserves paths, headings, and structure by default. It respects the roles of `AGENTS.md` and `README.md`, keeping useful navigation, indexes, essential context, and links between documents.

## What it keeps

| Responsibility | Action | What stays |
| --- | --- | --- |
| Cleanup | Cut temporary notes, obsolete steps, and historical details that no longer serve a purpose. Merge duplicates without losing information or coverage. | Useful rationale, compatibility requirements, and tests that catch distinct failures. |
| Correction | Fix inaccurate descriptions, broken references, and tests proven stale. | Valid assertions and their preconditions. Flag uncertain items and leave them intact. |
| Constraint protection | Never modify, remove, or weaken hard constraints. If code conflicts with a constraint, report both locations. | Original wording, scope, conditions, exceptions, and force, plus valid tests that enforce the constraint. |

After deduplication, verify that retained tests run. The skill reports coverage gaps and adds cases or assertions only on request. Production code, configuration, and CI stay untouched.

Reports show net lines and characters for docs and tests separately and explain any growth. No deletion quota applies.

## Install

The host must coordinate agents with independent contexts. Otherwise the skill reports the limitation and stops. The skill uses project tools and adds no runtime dependencies.

Place [SKILL.md](SKILL.md) in your host's skills folder under `anti-rot/`. For hosts that load `~/.agents/skills`, you can also clone the repository.

```sh
git clone https://github.com/miholover/anti-rot.git "$HOME/.agents/skills/anti-rot"
```

## Credits

Inspired by [doc-cleanup](https://github.com/aka-luan/doc-cleanup/blob/main/skills/doc-cleanup/SKILL.md) and [Paperclip's test-audit](https://github.com/paperclipai/paperclip/blob/master/.agents/skills/test-audit/SKILL.md).

[MIT License](LICENSE)
