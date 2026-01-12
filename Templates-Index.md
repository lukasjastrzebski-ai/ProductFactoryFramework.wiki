# Templates Index

Quick navigation to all factory templates.

## Planning Templates

| Template | Purpose | Location |
|----------|---------|----------|
| Feature Spec | Feature specification structure | [specs/_templates/feature_spec.md](https://github.com/lukasjastrzebski-ai/ProductFactoryFramework/blob/main/specs/_templates/feature_spec.md) |
| Feature Test Plan | Test plan for features | [specs/_templates/feature_test_plan.md](https://github.com/lukasjastrzebski-ai/ProductFactoryFramework/blob/main/specs/_templates/feature_test_plan.md) |
| Task | Task file structure | [specs/_templates/task.md](https://github.com/lukasjastrzebski-ai/ProductFactoryFramework/blob/main/specs/_templates/task.md) |
| ADR | Architecture Decision Record | [architecture/decisions/ADR-TEMPLATE.md](https://github.com/lukasjastrzebski-ai/ProductFactoryFramework/blob/main/architecture/decisions/ADR-TEMPLATE.md) |
| Execution Readiness | Stage 6 checklist | [plan/EXECUTION_READINESS_TEMPLATE.md](https://github.com/lukasjastrzebski-ai/ProductFactoryFramework/blob/main/plan/EXECUTION_READINESS_TEMPLATE.md) |

## Execution Templates

| Template | Purpose | Location |
|----------|---------|----------|
| Task Report | Completion report | [docs/execution/task_report_template.md](https://github.com/lukasjastrzebski-ai/ProductFactoryFramework/blob/main/docs/execution/task_report_template.md) |

## Request Templates

| Template | Purpose | Location |
|----------|---------|----------|
| Change Intake | CR intake form | [docs/requests/templates/change_intake.md](https://github.com/lukasjastrzebski-ai/ProductFactoryFramework/blob/main/docs/requests/templates/change_intake.md) |
| Feature Intake | NF intake form | [docs/requests/templates/feature_intake.md](https://github.com/lukasjastrzebski-ai/ProductFactoryFramework/blob/main/docs/requests/templates/feature_intake.md) |
| Impact Analysis | Change impact analysis | [docs/requests/templates/impact_analysis.md](https://github.com/lukasjastrzebski-ai/ProductFactoryFramework/blob/main/docs/requests/templates/impact_analysis.md) |
| Regression Plan | Regression test plan | [docs/requests/templates/regression_plan.md](https://github.com/lukasjastrzebski-ai/ProductFactoryFramework/blob/main/docs/requests/templates/regression_plan.md) |
| Execution Gate | Gate approval form | [docs/requests/templates/execution_gate.md](https://github.com/lukasjastrzebski-ai/ProductFactoryFramework/blob/main/docs/requests/templates/execution_gate.md) |

## Migration Templates

| Template | Purpose | Location |
|----------|---------|----------|
| Migration Assessment | Project evaluation for migration | [docs/migration/templates/migration_assessment.md](https://github.com/lukasjastrzebski-ai/ProductFactoryFramework/blob/main/docs/migration/templates/migration_assessment.md) |
| Existing Feature Spec | Retroactive feature documentation | [docs/migration/templates/existing_feature_spec.md](https://github.com/lukasjastrzebski-ai/ProductFactoryFramework/blob/main/docs/migration/templates/existing_feature_spec.md) |
| Retroactive ADR | Past decision documentation | [docs/migration/templates/retroactive_adr.md](https://github.com/lukasjastrzebski-ai/ProductFactoryFramework/blob/main/docs/migration/templates/retroactive_adr.md) |
| Quality Baseline | Quality metrics baseline | [docs/migration/templates/quality_baseline.md](https://github.com/lukasjastrzebski-ai/ProductFactoryFramework/blob/main/docs/migration/templates/quality_baseline.md) |
| Migration Readiness | Migration validation checklist | [docs/migration/templates/migration_readiness_checklist.md](https://github.com/lukasjastrzebski-ai/ProductFactoryFramework/blob/main/docs/migration/templates/migration_readiness_checklist.md) |

## Factory Templates

| Template | Purpose | Location |
|----------|---------|----------|
| Lessons Learned | Factory improvement | [docs/factory/lessons/LL-TEMPLATE.md](https://github.com/lukasjastrzebski-ai/ProductFactoryFramework/blob/main/docs/factory/lessons/LL-TEMPLATE.md) |

## Template Usage

### Feature Spec Template

```markdown
# Feature Specification

Feature ID:
Name:
Status: Proposed / MVP / Deferred / Rejected

## Problem
What user problem does this feature solve?

## Description
High-level description of the feature behavior.

## User Stories
- As a ..., I want ..., so that ...

## Acceptance Criteria
- [ ] Criterion 1
- [ ] Criterion 2

All acceptance criteria MUST be testable.

## Non-Goals
Explicitly excluded behaviors.

## Dependencies
Other features, systems, or decisions.

## Open Questions
Unresolved issues blocking implementation.
```

### Task Template

```markdown
# Task

Task ID:
Phase:
Owner:

## Goal
What this task achieves.

## Scope
What is explicitly in scope.

## Out of Scope
What must NOT be done.

## Dependencies
Tasks or conditions required before starting.

## Acceptance Criteria
- [ ] Criterion 1

## Test Delta
Tests to add, update, or run as regression.

## Commands
Commands that must be executed.

## Notes
Important implementation constraints.
```

### Task Report Template

```markdown
# Completion Report - {{TASK_ID}}

Status: COMPLETE / BLOCKED

## Summary
Brief description of what was done and why.

## Scope adherence
In scope:
- ...

Out of scope:
- ...

## Files changed
- path/to/file.ext

## Tests
Added:
- ...

Updated:
- ...

Executed:
- ...

## Commands run
- command
  - result

## Acceptance criteria verification
- [ ] AC-1
- [ ] AC-2

## Notes and risks
- ...

## Suggested next tasks
- TASK-YYY
```

## Related Pages

- [[Planning Guide]] - Using planning templates
- [[Execution Guide]] - Using execution templates
- [[Change Management]] - Using request templates
- [[Migration Guide]] - Using migration templates
