# Invocation modes and project records

Apply the preflight in [SKILL.md](../SKILL.md) in every mode. A single artifact may serve multiple roles. Identify its sections and reuse them. Project constraints govern where and whether writes are permitted.

## Project initialization

1. Determine operational setting, decision makers, active or proposed questions, research method, stage, evidence, constraints, and existing commitments. Map current files to record roles before creating anything. Mark unknowns, conflicts, and proposed decisions explicitly.
2. For a new project, establish minimal versions of the five context records and a status checklist, reusing equivalents. For an existing project, fill only useful gaps within scope and keep its locations, formats, names, and ownership rules. The [project record templates](../assets/project-records.md) are starting points.
3. Prioritize the literature review, applicable empirical foundations, and meeting continuity where relevant (P0). Develop operational context, mechanisms, design, and validation (P1). Add extra project-management scaffolding only where it serves a need (P2). A serious measurement or identification threat takes precedence. Mark genuinely inapplicable items `N/A` with rationale. Populate checklist items from actual evidence where available.

## Research audit

Define the claim and applicable gates. Compare written claims and status against source evidence, code, and outputs. Verify material counts and decisions when possible. Record discrepancies, impact on claims, evidence or missing inputs, and ordered remedies. Use the [audit findings table](../assets/design-results.md#audit-findings) when a table is useful. Keep the audit read-only unless the user explicitly scopes edits. Audit authorization alone does not authorize rerunning a mutating pipeline or changing an agreed design.

## Module execution

Execute only the requested module and its necessary authorized dependencies. Use the [gates](quality-gates.md) to decide whether a dependency is missing or a claim must be narrowed. Reuse project scripts and locations. Preserve raw inputs, prior runs, and fixed design elements. Record version or run date, inputs, analysis population or parameter domain, entry point, and outputs. Update project records within scope once evidence is verified.

## Meeting preparation

Use actual notes or written researcher feedback for previous alignment. For substantive advisor meetings prepare two opening slides using the [meeting templates](../assets/meetings.md). Slide 1 covers Previous Alignment with source and date. Slide 2 covers Open Questions & Progress with work since the meeting, evidence, resolution status, blockers, and specific decisions needed. Mark unresolved or inconclusive work as such. If records are missing, flag prior alignment as unverified and request confirmation only where necessary. Include additional technical slides when useful. Update decisions after the meeting only from actual notes or researcher feedback.

## Project records

Use stable paper, RQ, and issue IDs, project-relative links, explicit source paths or locators, units, and reproducible run references. Prefer existing records and formats over new files. Typical roles and equivalent contents:

| Record | When to update |
| --- | --- |
| `AGENTS.md` | Only for explicitly established or revised project instructions and coding rules. Proposed conventions belong in a planning record. |
| `RESEARCH_CONTEXT.md` | When background or approved design changes. Mark proposed questions and assumptions with their status. |
| `RESEARCH_LOG.md` | Append substantive work, actual methods and versions, results, nulls, failed approaches, decisions, rationale, and revisit conditions. Decision and action logs may live here or in meeting records. |
| `RESULTS.md` | Update current verified findings and interpretations, preserving historical outputs and decisions. Record limitations and claim strength. |
| `NEXT_STEPS.md` | Record remaining questions, blockers, priorities, and concrete follow-ups when project rules permit. |
| `RESEARCH_CHECKLIST.md` | Track applicability, next action, and evidence of completion. |

For read-only requests, report any proposed changes. Standalone files for literature, operational context, data quality, research design, analysis, or meetings are optional. Existing sections, sheets, or directories can serve these roles.

Use `Not started`, `In progress`, `Template ready`, `Blocked`, `Verified complete`, or `N/A` with a reason. Checkboxes indicate `Verified complete` and require an actual source, script, or output. Preserve the distinction between verified findings and empty or populated planning artifacts.
