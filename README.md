# anti-rot

English · [简体中文](README.zh-CN.md)

A multi-agent skill that cleans up developer docs, project instructions, and automated tests. It edits in place, keeps hard rules intact, and checks which bugs would go undetected if a test were removed.

## Try it

> Use anti-rot to audit the pagination docs and tests. Show the evidence for each finding. Leave files unchanged.

> Use anti-rot to clean up the pagination docs and tests. Keep the existing structure and summarize the changes.

An **audit** is read-only. A **cleanup** applies justified fixes within the requested scope. Either can cover a single file, a feature, or the whole repository.

By default, test edits are limited to cleanup, deduplication, and necessary corrections. Merges preserve existing valid assertions. The skill reports coverage gaps and adds cases or assertions only on explicit request.

## What it keeps

Suppose a page size defaults to 20 and the contract sets a maximum of 100.

| Finding | Cleanup |
| --- | --- |
| A guide still describes the current default as 10. | Correct the value in place after checking the implementation and tests. |
| Two tests check the same default under identical conditions. | Keep one, verify it runs, and remove the duplicate. |
| A test that rejects 101 fails because the implementation accepts it. | Keep the test and the limit. Report the implementation defect. |

The skill leaves production code, configuration, and CI untouched. It preserves document paths and headings unless you ask for a restructure. It reports what it reviewed, changed, preserved, and verified, including any unresolved issues. Finding nothing to change is a valid outcome.

## Install

Use a host that supports multiple agents with independent contexts. The host handles coordination. If that capability is missing, the skill reports the limitation and stops.

Place [SKILL.md](SKILL.md) in an `anti-rot` directory under your host's skills folder. If your host reads `~/.agents/skills` for all projects, you can clone the repository there.

```sh
git clone https://github.com/miholover/anti-rot.git "$HOME/.agents/skills/anti-rot"
```

Only `SKILL.md` is required. The skill uses your project's existing test tools and adds no runtime dependencies.

## Credits

Inspired by [doc-cleanup](https://github.com/aka-luan/doc-cleanup/blob/main/skills/doc-cleanup/SKILL.md) and [Paperclip's test-audit](https://github.com/paperclipai/paperclip/blob/master/.agents/skills/test-audit/SKILL.md).

[MIT License](LICENSE)
