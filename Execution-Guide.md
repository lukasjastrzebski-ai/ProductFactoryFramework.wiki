# Execution Guide

Day-to-day operational manual for task execution.

## Starting a Task

### Step 1: Verify Preconditions

Before any execution:

1. Check `.factory/PLANNING_FROZEN` exists
2. Check `plan/EXECUTION_READINESS.md` shows PASSED
3. Read `docs/execution/state.md` for current state

If any check fails, execution is forbidden.

### Step 2: Request Task Intake

Tell Claude:
```
Run TASK-XXX via the task runner.
```

Claude must respond with:
- Goal
- In-scope items
- Out-of-scope items
- Dependencies
- Expected files to touch
- Commands to run
- Acceptance criteria checklist
- Test Delta (tests to add, update, run)

### Step 3: Verify Intake

Check the intake summary against the task file in `plan/tasks/TASK-XXX.md`.

**Hard blockers (execution cannot proceed):**
- Task file does not exist
- Test Delta missing or empty
- Acceptance criteria not testable
- Dependencies not satisfied

### Step 4: Authorize with GO

Say:
```
GO
```

**GO authorizes:**
- Exactly one task
- Exactly the declared scope

**GO does NOT authorize:**
- Refactors outside scope
- Spec changes
- Plan changes
- Skipping tests

## Expected Claude Code Behavior

### Claude MUST:
- Implement only in-scope items
- Touch only expected files
- Write tests per Test Delta
- Run declared commands
- Execute regression suites
- Persist completion report
- Update execution state

### Claude MUST NOT:
- Invent requirements
- Expand scope
- Skip tests
- Modify frozen artifacts (specs/, architecture/, plan/)
- Declare completion without persisted files
- Bypass GO/NEXT protocol
- Rely on memory over files

If Claude exhibits forbidden behavior, say **STOP** immediately.

## Mandatory Files Per Task

| File | Content |
|------|---------|
| `docs/execution/reports/TASK-XXX.md` | Completion report |
| `docs/execution/state.md` | Updated metadata, recent tasks, blockers |
| `docs/execution/progress.json` | Incremented metrics, feature status |

### Report Required Sections

- Summary
- Scope adherence (in/out of scope)
- Files changed
- Tests (added, updated, executed, regression suites)
- Commands run and results
- Acceptance criteria verification
- Status (COMPLETE or BLOCKED)
- Suggested next tasks

**Hard rule:** If the report file is not written to disk, completion cannot be claimed.

## GO/NEXT Protocol

| Gate | What it authorizes | What it does NOT authorize |
|------|-------------------|---------------------------|
| GO | One task, declared scope | Refactors, spec changes, test skipping |
| NEXT | Continuation to next task | Retroactive acceptance of undocumented changes |
| STOP | Immediate halt | Nothing - full stop |
| BLOCKED | Wait for resolution | Nothing - wait |

## When to Stop and Escalate

### Immediate STOP Conditions

- Scope creep detected
- Edits to files outside declared scope
- Refactors not justified by task
- Test skipping attempted
- Claims of completion without disk files
- Ambiguity in requirements
- Behavior contradicts specs
- Unexpected dependencies
- Missing test plans

### Escalation Paths

| Situation | Route to |
|-----------|----------|
| Fixing incorrect requirements | Change Request flow |
| Adjusting acceptance criteria | Change Request flow |
| Adding net-new feature | New Feature flow |
| Bug with scope impact | Change Request flow |

See [[Change Management]] for details.

## Verification Checklist

Before accepting a task as complete:

- [ ] Report exists at `docs/execution/reports/TASK-XXX.md`
- [ ] Report contains Summary section
- [ ] Report contains Tests section
- [ ] Report contains Acceptance criteria section
- [ ] Tests listed and execution results recorded
- [ ] Acceptance criteria verified against evidence
- [ ] `docs/execution/state.md` updated
- [ ] `docs/execution/progress.json` updated
- [ ] No scope drift occurred

If all pass: **NEXT**
If any fail: **STOP** or **BLOCKED**

## Related Pages

- [[Operator Cheat Sheet]] - Quick reference
- [[Change Management]] - Handle scope changes
- [[Parallel Execution]] - Multi-agent execution
