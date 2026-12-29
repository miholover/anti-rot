# anti-rot

[English](README.md) · 简体中文

多 Agent 协作精简开发文档、项目指令和自动化测试。每个章节或用例尽量只承担一项职责。

## 使用示例

- **只读审计**　用 anti-rot 核对发布文档和测试，列出依据，不改文件。
- **直接清理**　用 anti-rot 原位精简发布文档和测试，汇报结果。

两种模式都对照当前代码和配置，逐份核对文档和相关测试。清理默认保留路径、标题和文档结构。尊重 `AGENTS.md` 和 `README.md` 的实际职责，保留有效导航、索引、必要上下文和文档间的关联。

## 哪些内容会保留

| 职责 | 处理方式 | 保留内容 |
| --- | --- | --- |
| 清理 | 清除过时步骤、临时记录和历史说明中已无用途的内容。合并重复项时保留有效信息和测试覆盖。 | 决策依据、兼容原因和能捕获不同故障的测试。 |
| 矫正 | 纠正错误描述，修复失效引用。确认测试已过时后再修正。 | 有效断言及其前提。存疑内容保留并在汇报中说明。 |
| 约束保护 | 禁止修改、删除或弱化硬性约束。实现与约束冲突时，仅汇报冲突及双方位置。 | 约束原文、适用范围、生效条件、例外、强制程度及相关有效测试。 |

测试去重后，须确认保留的用例实际运行。覆盖缺口只汇报，明确要求后才新增用例或断言。生产代码、配置和 CI 保持不变。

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
