# Change Management

How to handle scope changes during execution using gated flows.

## Overview

When planning is frozen (`.factory/PLANNING_FROZEN` exists), you cannot directly modify:
- `specs/`
- `architecture/`
- `plan/`

Instead, use one of the gated flows below.

## Change Request Flow

### When to Use

- Fixing incorrect requirements
- Adjusting acceptance criteria
- Modifying existing feature behavior
- Responding to bugs with scope impact

**Do NOT use for:** Adding net-new features (use New Feature Flow)

### Required Artifacts (in order)

1. **Change Intake** - `docs/requests/change_<id>_intake.md`
2. **Impact Analysis** - `docs/requests/change_<id>_impact.md`
3. **Specification Updates** - Update affected `specs/features/*`
4. **Test Plan Updates** - Update impacted Feature Test Plans
5. **Plan Updates** - Update or add tasks with Test Delta
6. **Regression Plan** - `docs/requests/change_<id>_regression.md`
7. **Execution Gate** - `docs/requests/change_<id>_gate.md` (must be APPROVED)

### Execution Rules

Execution on the change may begin ONLY if:
- All artifacts above exist
- Gate decision is APPROVED
- Test coverage is updated

## New Feature Flow

### When to Use

- A critical feature was missed during planning
- Market, legal, or platform constraints require new functionality
- Signals or PO insight indicate high-impact opportunity

**Do NOT use for:** Fixing bugs or changing existing behavior (use Change Request)

### Required Artifacts (in order)

1. **Feature Intake** - `docs/requests/feature_<id>_intake.md`
2. **Impact Analysis** - `docs/requests/feature_<id>_impact.md`
3. **Feature Specification** - `specs/features/<feature_slug>.md`
4. **Feature Test Plan** - `specs/tests/feature_<feature_slug>_test_plan.md`
5. **Architecture Updates** (if required) - Files under `architecture/` and ADRs
6. **Plan Updates** - roadmap, phases, new task files with Test Delta
7. **Regression Plan** - `docs/requests/feature_<id>_regression.md`
8. **Execution Gate** - `docs/requests/feature_<id>_gate.md` (must be APPROVED)

### Execution Rules

Execution on the new feature may begin ONLY if:
- All artifacts above exist
- Gate decision is APPROVED
- Test plans and Test Delta exist

**Without an APPROVED gate, execution is forbidden.**

## Gate Approval Process

1. Product Owner reviews all artifacts
2. Product Owner verifies completeness
3. Product Owner creates gate file with APPROVED status
4. CI validates gate exists before allowing execution

## Templates

| Template | Purpose | Location |
|----------|---------|----------|
| Change Intake | CR intake form | `docs/requests/templates/change_intake.md` |
| Feature Intake | NF intake form | `docs/requests/templates/feature_intake.md` |
| Impact Analysis | Change impact | `docs/requests/templates/impact_analysis.md` |
| Regression Plan | Regression tests | `docs/requests/templates/regression_plan.md` |
| Execution Gate | Gate approval | `docs/requests/templates/execution_gate.md` |

## After Execution

### For Change Requests
- Update release notes
- Monitor regressions
- Capture lessons learned if planning error occurred

### For New Features
- Include feature in release notes
- Update signals if applicable
- Capture lessons learned if planning failed to anticipate this feature

## Related Pages

- [[Planning Guide]] - Original planning process
- [[Execution Guide]] - Task execution
- [[Factory Reference]] - Frozen directory rules
