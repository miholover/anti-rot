# anti-rot

[English](README.md) · 简体中文

一个用于整理开发文档、项目级 Agent 指令和自动化测试的多 Agent 技能。它在原处纠正过时信息，保留硬性约束。删测试前，先判断删掉它会漏掉什么缺陷。

## 使用示例

> 用 anti-rot 只读审计分页相关的文档和测试，给出每项判断的依据，不修改文件。

> 用 anti-rot 整理分页相关的文档和测试，保持原有结构，最后汇报修改结果。

**审计**只给建议。**清理**会在指定范围内直接修正有充分依据的问题。两种方式都可以针对单个文件、一项功能或整个仓库。

默认只对测试做清理、去重和必要的矫正。合并时保留已有的有效断言。发现覆盖缺口只在结果中汇报，只有明确要求时才新增测试用例或断言。

## 哪些内容会保留

假设每页默认显示 20 条，规范要求最多 100 条。

| 发现 | 清理方式 |
| --- | --- |
| 开发指南仍写着当前默认值为 10。 | 对照实现和测试，在原处改为 20。 |
| 两条测试在完全相同的条件下检查同一默认值。 | 保留其中一条，确认它实际运行后删除重复用例。 |
| 规范要求拒绝 101 条，但实现接受了这个值，导致测试失败。 | 保留上限和失败测试，报告实现缺陷。 |

技能不修改生产代码、配置或 CI。除非明确要求重组，否则保留文档路径和标题。每次都会简报检查范围、实际修改、保留依据、验证结果和未决事项。没有值得修改的内容时，也会如实汇报。

## 安装

宿主需要支持多个具有独立上下文的 Agent。分工与调度由宿主决定。如果缺少这项能力，技能会说明原因并停止。

在宿主的技能目录下创建 `anti-rot` 文件夹，放入 [SKILL.md](SKILL.md)。如果宿主通过 `~/.agents/skills` 为所有项目加载技能，也可以直接克隆仓库。

```sh
git clone https://github.com/miholover/anti-rot.git "$HOME/.agents/skills/anti-rot"
```

技能本身只需要 `SKILL.md`，验证时使用项目已有的测试工具，无需额外运行时依赖。

## 致谢

设计参考了 [doc-cleanup](https://github.com/aka-luan/doc-cleanup/blob/main/skills/doc-cleanup/SKILL.md) 和 [Paperclip 的 test-audit](https://github.com/paperclipai/paperclip/blob/master/.agents/skills/test-audit/SKILL.md)。

[MIT 许可证](LICENSE)
