# anti-rot

English · [简体中文](README.zh-CN.md)

A multi-agent skill for keeping developer docs, project instructions, and tests consistent with current code. Aim for one purpose per section or test.

## Try it

- **Audit**  Use anti-rot to check the release docs and tests. Show evidence. Leave files unchanged.
- **Cleanup**  Use anti-rot to trim the release docs and tests in place. Summarize the changes.

Both modes check docs and tests against current code and configuration. Cleanup favors deletion, merging, and in-place fixes. Findings, defects, and follow-ups stay in the report unless requested otherwise.

## What it keeps

| Area | Cleanup |
| --- | --- |
| Docs | Keep structure, decisions, and essential context. Merge repeated explanations by meaning. Add links only to replace substantial repetition, fill a navigation gap, or meet project rules. Respect the roles of `AGENTS.md` and `README.md`. |
| Hard constraints | Keep wording, scope, conditions, and exceptions intact. If code conflicts, preserve valid tests and report both locations. |
| Tests | Remove only what demonstrably adds no verification value. Fix stale tests for active behavior in place. Keep uncertain items and report them along with coverage gaps. Add cases or assertions only on request. |

Production code, configuration, and CI stay untouched. Reports separate docs from tests, show line and character changes, count links added and removed, and explain necessary growth. No deletion quota applies.

## Install

The host must coordinate agents with independent contexts. Otherwise the skill reports the limitation and stops. The skill uses project tools and adds no runtime dependencies.

Place [SKILL.md](SKILL.md) in your host's skills folder under `anti-rot/`. For hosts that load `~/.agents/skills`, you can also clone the repository.

```sh
git clone https://github.com/miholover/anti-rot.git "$HOME/.agents/skills/anti-rot"
```

## Credits

Inspired by [doc-cleanup](https://github.com/aka-luan/doc-cleanup/blob/main/skills/doc-cleanup/SKILL.md) and [Paperclip's test-audit](https://github.com/paperclipai/paperclip/blob/master/.agents/skills/test-audit/SKILL.md).

[MIT License](LICENSE)
