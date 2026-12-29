# anti-rot

[English](README.md) · 简体中文

多 Agent 协作精简开发文档、项目指令和自动化测试。每个章节或用例尽量只承担一项职责。

## 使用示例

- **只读审计**　用 anti-rot 核对发布文档和测试，列出依据，不改文件。
- **直接清理**　用 anti-rot 原位精简发布文档和测试，汇报结果。

两种模式都对照当前代码和配置核查文档与测试。清理优先删除、合并和原位矫正。审查发现、实现偏差和待办默认只在结果中汇报。

## 哪些内容会保留

| 范围 | 清理原则 |
| --- | --- |
| 文档 | 保留结构、决策依据和必要上下文，按语义去重。尊重 `AGENTS.md` 和 `README.md` 的实际职责。仅为替代大段重复说明、补足必要导航或满足项目要求新增链接。 |
| 硬性约束 | 禁止修改、删除或弱化。保留原文、适用范围、生效条件和例外。实现冲突时保留有效测试，汇报双方位置。 |
| 测试 | 仅清理确认无实际验证价值的用例、初始化、模拟、断言和实现细节检查。被测行为仍有效时优先原位矫正。存疑时保留并汇报。覆盖缺口只汇报，明确要求后才新增用例或断言。 |

生产代码、配置和 CI 保持不变。文档与测试分别统计增删行数、净行数和净字符数，汇报新增和移除的链接数，说明必要增长的原因，不设删减配额。

## 安装

宿主负责协调多个拥有独立上下文的 Agent。缺少这项能力时，技能会说明原因并停止。验证使用项目已有工具，无需额外运行时依赖。

将 [SKILL.md](SKILL.md) 放入宿主技能目录下的 `anti-rot/`。如果宿主从 `~/.agents/skills` 加载技能，也可直接克隆仓库。

```sh
git clone https://github.com/miholover/anti-rot.git "$HOME/.agents/skills/anti-rot"
```

## 致谢

设计参考了 [doc-cleanup](https://github.com/aka-luan/doc-cleanup/blob/main/skills/doc-cleanup/SKILL.md) 和 [Paperclip 的 test-audit](https://github.com/paperclipai/paperclip/blob/master/.agents/skills/test-audit/SKILL.md)。

[MIT 许可证](LICENSE)
