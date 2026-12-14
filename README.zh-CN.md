[English](README.md) · **简体中文**

# OM 研究工作流

`om-research-workflow` 是一个可复用的 Codex 技能，适用于运营管理、运筹学和管理科学领域的学术研究。它帮助你把研究问题和实际运营场景与已有文献、实证或建模证据、管理启示联系起来。

## 主要功能

- **文献综述。** 设计为两层机制。第一层筛选与研究问题最相关的种子论文，第二层追踪种子论文中直接引用的相关文献。需要了解近期进展时，可补充前向引文检索。用empirical和analytical两类模板记录论文，再综合已有发现和机制证据。[文献综述流程](references/literature.md) · [文献评审模板](assets/literature.md)
- **研究设计与验证。** 根据证据类型选择实证、解析建模、仿真、实验或混合方法。检查变量测量、识别条件或模型假设、结果可复现性，以及结论的适用范围。[方法选择](SKILL.md#select-the-invocation-mode) · [质量检查项](references/quality-gates.md)
- **项目记录与导师会议。** 沿用已有项目记录，整理证据、待解决的问题和研究者决策。用会议模板回顾已达成的共识、汇报进展，并列出需要讨论或决定的事项。[项目记录模板](assets/project-records.md) · [导师会议模板](assets/meetings.md)

## 安装到 Codex

拥有此仓库的访问权限后，可以运行以下命令完成首次用户级安装。

```sh
git clone https://github.com/LongFang018/om-research-workflow.git
cd om-research-workflow
om_skill_dir="${CODEX_HOME:-$HOME/.codex}/skills/om-research-workflow"
mkdir -p "$om_skill_dir"
cp -R SKILL.md agents assets evals references "$om_skill_dir/"
```

## 使用示例

在你的研究仓库中打开 Codex 对话，输入以下任一指令。

| 模式 | 示例指令 |
| --- | --- |
| 初始化项目 | 用 `$om-research-workflow` 根据仓库里已有的记录初始化这个研究项目。 |
| 审查研究 | 用 `$om-research-workflow` 检查支撑主要结论的证据。只读审查。 |
| 执行模块 | 用 `$om-research-workflow` 为 RQ 做文献综述，综合支持和质疑所提机制的证据。 |
| 准备会议 | 用 `$om-research-workflow` 为下一次导师会议准备开场两页幻灯片 - 1.上次align了什么 2.这次解决什么问题 |

技能会在开展实质性工作前查阅适用的项目说明和研究记录，记录证据和不确定性。修改已商定的研究问题、目标估计量、主要分析样本、模型设定、实验方案或关键模型假设前，需要研究者明确批准。[技能说明](SKILL.md) · [评估用例](evals/cases.md)
