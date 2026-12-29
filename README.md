# anti-rot

English · [简体中文](README.zh-CN.md)

A multi-agent skill for keeping developer docs, project instructions, and tests consistent with current code. Aim for one purpose per section or test. Keep useful repetition.

## Try it

- **Audit**  Use anti-rot to check the release docs and tests. Show evidence. Leave files unchanged.
- **Cleanup**  Use anti-rot to trim the release docs and tests in place. Summarize the changes.

Both modes check documentation and test expectations against current code and configuration. Cleanup corrects stale descriptions and preserves paths, headings, and structure by default. If code breaks a contract, the skill keeps the rule and valid tests and reports the conflict.

## What it keeps

| Finding | Cleanup |
| --- | --- |
| A completed rollout log includes a constraint that still applies. | Delete the timeline. Keep the constraint and why it matters. |
| Two pages describe the same upload steps. | Link to the release guide from troubleshooting. Keep local exceptions. |
| Both pages tell readers to stop if a checksum fails. | Keep the warning on both pages so each is safe to follow alone. |
| Two tests catch the same regression under identical conditions. | Verify one still runs before removing the duplicate. Preserve distinct valid assertions. |
| Two similar tests exercise different failure modes. | Keep both. |

The skill reports coverage gaps and adds cases or assertions only on request. Production code, configuration, and CI stay untouched.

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
