# Extension Guide

How to extend the factory safely without breaking its discipline.

## Adding New Skills

### Where to Add

Location: `docs/skills/skill_XX_<name>.md`

Naming convention: Two-digit number, underscore, descriptive name

### Skill Structure

```markdown
# Skill XX - <Name>

Purpose:
<One sentence describing what this skill accomplishes>

Steps:
1) <First step>
2) <Second step>
...

Output:
- <What this skill produces>
```

### Rules for New Skills

1. **Skills cannot expand scope** - A skill cannot introduce new work
2. **Skills cannot bypass GO/NEXT** - All authorization flows remain
3. **Skills cannot override files** - File authority hierarchy is preserved
4. **Skills must be documented** - Add to skills/README.md index

## Adding New CI Checks

### Where to Add

Location: `.github/workflows/`

Options:
- Add step to existing workflow (`factory-guardrails.yml` or `quality-autopilot.yml`)
- Create new workflow file

### Guidelines

1. **Non-destructive** - Checks should validate, not modify
2. **Clear failure messages** - Echo specific error before `exit 1`
3. **Consistent with factory philosophy** - Enforce discipline, not convenience
4. **Document what the check enforces** - Comment in workflow file

### Example: Task File Structure Check

```yaml
- name: Validate task file structure
  run: |
    for task in plan/tasks/TASK-*.md; do
      [ -f "$task" ] || continue
      if ! grep -q "## Test Delta" "$task"; then
        echo "ERROR: Task $task missing Test Delta section"
        exit 1
      fi
    done
    echo "Task file structure validation passed"
```

## Modifying Quality Rules

### Source Files

| Rule type | Location |
|-----------|----------|
| Pass/fail criteria | `docs/quality/quality_gate.md` |
| Minimum standards | `docs/quality/quality_baseline.md` |
| Regression handling | `docs/quality/quality_regression_rules.md` |
| Test strategy | `docs/testing/test_strategy.md` |
| Test plan rules | `docs/testing/test_plan_rules.md` |

### Change Process

1. **Document the reason** - Why is the change needed?
2. **Assess impact** - What existing processes are affected?
3. **Update source file** - Modify the relevant quality document
4. **Update enforcement** - Modify CI checks if needed
5. **Bump factory version** - Material changes require version bump

## Adding Lifecycle Stages

**Do NOT add stages lightly.** The existing stages are designed to be complete.

If a new stage is truly needed:

1. **Identify the gap** - What cannot be accomplished within existing stages?
2. **Define outputs** - What files must be produced?
3. **Define exit criteria** - When is the stage complete?
4. **Position in sequence** - Where does it fit?
5. **Update ideation_playbook.md** - Add the stage definition
6. **Update EXECUTION_READINESS_TEMPLATE.md** - Add validation
7. **Update CI** - Add any necessary checks
8. **Bump MAJOR version** - Stage changes are breaking

## What MUST NOT Be Changed Lightly

### Critical Contracts

| File | Impact of change |
|------|-----------------|
| docs/ai.md | Changes what Claude may do. MAJOR version bump. |
| docs/execution/task_runner.md | Changes execution protocol. MAJOR version bump. |
| docs/ideation_playbook.md | Changes planning process. MAJOR version bump. |

### Authority Hierarchy

Changes to authority order require:
- Comprehensive impact analysis
- Update across all referencing documents
- MAJOR version bump

### Claude Code Permissions

Changes to `.claude/settings.json` affect:
- What Claude can read/write
- What operations are blocked
- Must be tested carefully

## Version Bump Rules

According to `docs/factory_versioning.md`:

| Change Type | Version Bump |
|-------------|--------------|
| Execution/planning/quality gate changes | MAJOR |
| New skills, automation, optional flows | MINOR |
| Documentation, typos, clarifications | PATCH |

## Version Bump Checklist

- [ ] Changes documented in relevant source files
- [ ] CI updated if enforcement needed
- [ ] CHANGELOG.md updated
- [ ] FACTORY_VERSION updated
- [ ] factory_versioning.md rules followed

## Related Pages

- [[Factory Reference]] - Current factory structure
- [[Known Limitations]] - What cannot be extended
