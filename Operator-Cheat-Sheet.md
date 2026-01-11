# Operator Cheat Sheet

One-page quick reference for daily operation.

## Before Every Session

1. Open:
   - `docs/execution/state.md`
   - `docs/execution/reports/` (last report)

2. Ask Claude (optional):
   - "What did we do last session?"
   - Then VERIFY against files. Memory never overrides files.

3. Confirm:
   - `.factory/PLANNING_FROZEN` exists
   - You are in EXECUTION mode, not planning

If planning is not frozen, STOP.

## Running a Task (Canonical Loop)

### Step 1 - Request Task

You say:
> Run TASK-XXX via the task runner.

Claude must respond with:
- Goal
- In-scope / out-of-scope
- Dependencies
- Expected files to touch
- Commands to run
- Acceptance criteria
- Test Delta

**If Test Delta is missing → BLOCKED**

### Step 2 - Authorize

You say:
> GO

Nothing happens before GO.

### Step 3 - During Execution (Watch for Red Flags)

**Immediate STOP if you see:**
- Scope creep
- Edits outside declared files
- Refactors not justified by task
- Skipping tests
- Claims of completion without disk files

### Step 4 - Verify Completion (Non-Negotiable)

**A) Report exists:**
`docs/execution/reports/TASK-XXX.md`

**B) Report includes:**
- Summary
- Files changed
- Tests added/updated/executed
- Commands run
- AC verification

**C) State updated:**
`docs/execution/state.md`

**Missing any → reject.**

### Step 5 - Continue

You say:
- `NEXT`
- `NEXT: TASK-YYY`
- `STOP`
- `BLOCKED. Reason: <text>`

## Golden Rules

| Rule | Meaning |
|------|---------|
| No GO → no code | Never implement without authorization |
| No report → no completion | Must be persisted to disk |
| No tests → no acceptance | Test Delta is mandatory |
| Files > memory > chat | Authority hierarchy |
| When in doubt → STOP | Ask, don't guess |

## Quick Commands

| Action | File |
|--------|------|
| Check state | `docs/execution/state.md` |
| Verify freeze | `.factory/PLANNING_FROZEN` |
| View pending tasks | `docs/execution/task_status.md` |
| Report template | `docs/execution/task_report_template.md` |
| Quality gate | `docs/quality/quality_gate.md` |
| Route to CR | `docs/requests/change_request_flow.md` |
| Route to NF | `docs/requests/new_feature_flow.md` |

## Gate Responses

| Response | Meaning |
|----------|---------|
| GO | Proceed with stated task |
| NEXT | Continue to next task |
| NEXT:TASK-XXX | Continue to specific task |
| STOP | Halt execution |
| BLOCKED | Wait for resolution |
