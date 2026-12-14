**English** · [简体中文](README.zh-CN.md)

# OM Research Workflow

`om-research-workflow` is a reusable Codex skill for academic research in operations management, operations research, management science, and supply chain management. It helps connect a research question and its operational setting to the literature, empirical or modeling evidence, and managerial implications.

## What it covers

- **Literature review.** Select the most relevant seed papers in Layer 1, then trace their directly cited papers in Layer 2. Optionally search forward citations for recent work. Use separate review templates for empirical and modeling papers, then synthesize findings and mechanism evidence across research streams. [Literature workflow](references/literature.md) · [Review templates](assets/literature.md)
- **Research design and validation.** Choose the workflow that fits the evidence, whether empirical, analytical, simulation, experimental, or mixed-method. Check measurement, identification or model assumptions, reproducibility, and the scope of the conclusions. [Method selection](SKILL.md#select-the-invocation-mode) · [Quality gates](references/quality-gates.md)
- **Project records and advisor meetings.** Reuse existing project records and document evidence, open questions, and researcher decisions. Use the meeting templates to summarize what was agreed, what has changed, and what needs a decision. [Project templates](assets/project-records.md) · [Meeting templates](assets/meetings.md)

## Install in Codex

With access to this repository, run the following for a fresh user-level installation.

```sh
git clone https://github.com/LongFang018/om-research-workflow.git
cd om-research-workflow
om_skill_dir="${CODEX_HOME:-$HOME/.codex}/skills/om-research-workflow"
mkdir -p "$om_skill_dir"
cp -R SKILL.md agents assets evals references "$om_skill_dir/"
```

## Use the skill

Open a chat in your research repository and address Codex with one of these prompts.

| Mode | Example prompt |
| --- | --- |
| Initialize a project | Use `$om-research-workflow` to set up this project from the records already in the repository. |
| Audit research | Use `$om-research-workflow` to audit the evidence for our main claim. Keep the audit read-only. |
| Run a module | Use `$om-research-workflow` to review the literature for RQ and synthesize evidence that supports or challenges the proposed mechanism. |
| Prepare a meeting | Use `$om-research-workflow` to prepare the two opening slides for my next advisor meeting - 1. What topics did we align on during last discussion? 2. What are the questions addressed in today's meeting. |

The skill checks applicable project instructions and research records before starting substantive work. It documents evidence and uncertainty and requires researcher approval for changes to agreed questions, estimands, primary samples, specifications, protocols, or consequential model assumptions. [Skill instructions](SKILL.md) · [Evaluation cases](evals/cases.md)
