# anti-rot

[English](README.md) · 简体中文

多 Agent 协作精简开发文档、项目指令和自动化测试。每个章节或用例尽量只承担一项职责。为方便独立操作或捕获不同故障，可以保留必要的重复。

## 使用示例

- **只读审计**　用 anti-rot 核对发布文档和测试，列出依据，不改文件。
- **直接清理**　用 anti-rot 原位精简发布文档和测试，汇报结果。

两种模式都会对照现有代码和配置，逐份核对文档，并检查测试的前提和断言。清理时纠正过时描述，默认保留路径、标题和结构。若实现违反约定，保留约束和有效测试，指出冲突位置。

## 哪些内容会保留

| 发现 | 清理方式 |
| --- | --- |
| 已完成的上线记录中夹着仍然有效的约束。 | 删除过程记录，保留约束及其原因。 |
| 两页用不同措辞解释同一上传流程。 | 发布指南保留完整步骤，排查页引用指南并保留特有的例外。 |
| 两页都写着“校验失败必须停止”。 | 两处都保留，确保读者单看任一页也能安全操作。 |
| 两个用例在相同条件下捕获同一回归。 | 确认保留的用例实际运行后再去重，合并时保留已有的独立有效断言。 |
| 两个用例相似，但能捕获不同故障。 | 两者都保留。 |

覆盖缺口只汇报，明确要求后才新增用例或断言。生产代码、配置和 CI 保持不变。

文档和测试分别统计净行数和净字符数。必要纠错导致内容增加时会说明原因，不强制删减比例。

## 安装

宿主负责协调多个拥有独立上下文的 Agent。缺少这项能力时，技能会说明原因并停止。验证使用项目已有工具，无需额外运行时依赖。

将 [SKILL.md](SKILL.md) 放入宿主技能目录下的 `anti-rot/`。如果宿主从 `~/.agents/skills` 加载技能，也可直接克隆仓库。

```sh
git clone https://github.com/miholover/anti-rot.git "$HOME/.agents/skills/anti-rot"
```

## 致谢

设计参考了 [doc-cleanup](https://github.com/aka-luan/doc-cleanup/blob/main/skills/doc-cleanup/SKILL.md) 和 [Paperclip 的 test-audit](https://github.com/paperclipai/paperclip/blob/master/.agents/skills/test-audit/SKILL.md)。

[MIT 许可证](LICENSE)
