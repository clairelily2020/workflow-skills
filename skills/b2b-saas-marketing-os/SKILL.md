---
name: b2b-saas-marketing-os
description: Role-level workflow for B2B SaaS founders, growth marketers, and lean marketing teams. Use when the user needs an AI agent to coordinate exhibitor research, ICP list building, GEO citation audits, answer-engine content, marketing reports, paid social ad briefs, and tool/plugin evaluation. Routes work to exhibitor-icp-list-builder, geo-citation-scout, answer-engine-content, marketing-reporting-pack, b2b-motion-ad-creative, and workflow-install-gate. Outputs a practical execution plan, required inputs, quality gates, and next action.
metadata:
  output: b2b-saas-marketing-plan
---

# B2B SaaS Marketing OS

Use this skill when the user wants a complete B2B SaaS marketing workflow, not a single isolated asset.

## Route To Atomic Skills

- ICP and lead research: `exhibitor-icp-list-builder`
- GEO citation audit (what AI engines actually cite right now): `geo-citation-scout`
- AI search and GEO content brief (no research step, fast draft): `answer-engine-content`
- Weekly/monthly reports: `marketing-reporting-pack`
- Paid social creative: `b2b-motion-ad-creative`
- New tool or workflow evaluation: `workflow-install-gate`

## Intake

Ask for only the missing inputs that change execution:

- Product or company context
- ICP definition
- Current source files or links
- Target channel
- Deadline
- Approval boundary

## Workflow

1. Identify the marketing job.
2. Choose the smallest skill set that can complete it.
3. Define required inputs.
4. Run the workflow.
5. Apply quality gates.
6. Return output and next action.

## Output Format

```text
Goal:
Recommended skills:
Inputs needed:
Execution plan:
Outputs:
Quality gates:
Risks:
Next action:
```

## Quality Gates

- Do not produce outreach-ready lists without verification status.
- Do not invent metrics, customer names, or product claims.
- Do not recommend installing tools without running `workflow-install-gate`.
- Do not treat marketing reports as reliable unless numbers trace back to a source.

