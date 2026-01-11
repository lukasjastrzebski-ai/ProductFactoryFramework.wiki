# Parallel Execution

Multi-agent execution protocol for teams considering parallel work.

## Default Mode

**Single-agent execution is the default.** Parallelism is optional and risky.

Parallel work is allowed only if it reduces time without increasing rework risk. If you cannot prove safety, do not parallelize.

## Preconditions for Parallel Execution

ALL must be true:
- Work can be split into independent slices with minimal shared files
- Interfaces and acceptance criteria are defined before coding starts
- One Integrator agent owns merges and correctness
- One QA reviewer agent performs adversarial checks
- Each slice is small (target 0.5 to 2 days of work)
- A written parallel plan exists under `docs/execution/parallel/`

If any condition fails, run single-agent.

## Required Artifact: Parallel Plan

Create: `docs/execution/parallel/PRL-YYYYMMDD-<slug>.md`

Must include:
- Goal
- Slice list and boundaries
- File ownership per slice
- Interfaces and contracts
- Acceptance criteria per slice
- Test requirements per slice
- Merge and integration checklist
- Rollback plan if integration fails

**No parallel plan, no parallel execution.**

## Roles

### Integrator (Single Authority for Merges)

- Decomposes work into slices
- Assigns slices to agents
- Enforces file ownership boundaries
- Resolves conflicts
- Runs full test suites
- Writes integration report

### Contributor Agents

- Implement only their assigned slice
- Do not change specs or scope
- Write slice report and list tests executed
- Do not merge to main

### QA Reviewer

Validates each slice against:
- Feature specs
- Acceptance criteria
- Feature Test Plans
- Task Test Delta

Blocks merges if:
- Tests missing
- Acceptance criteria not verified
- Scope drift detected
- Regressions introduced

## Process

1. Integrator writes the parallel plan
2. Contributors execute slices and produce slice reports
3. QA reviews slice outputs and approves or blocks
4. Integrator merges slices in controlled order
5. Integrator runs full regression suites
6. Integrator writes integration report

## Git Worktrees

Git worktrees provide isolated working directories for each agent.

### Creating Worktrees

```bash
# From main repository
git worktree add ../worktrees/contributor-TASK-001 main
git worktree add ../worktrees/contributor-TASK-002 main
git worktree add ../worktrees/integrator main
```

### Naming Convention

```
worktrees/<ROLE>-<TASK_ID>/
```

Examples:
- `worktrees/contributor-TASK-001/`
- `worktrees/integrator/`
- `worktrees/qa-review/`

### Integrator Workflow

1. Contributors work in their own worktrees, committing to feature branches
2. Integrator pulls feature branches into integrator worktree
3. Integrator runs full test suite
4. Integrator merges to main only after all tests pass

### Cleanup

```bash
git worktree remove ../worktrees/contributor-TASK-001
git worktree remove ../worktrees/contributor-TASK-002
git worktree prune
```

## When to Stop Parallelism

Return to single-agent if:
- Repeated merge conflicts
- Unclear ownership
- Failing tests with unclear cause
- QA cannot verify acceptance criteria

**Parallelism is a tool, not a goal.**

## Quality Bar

Parallel execution does not reduce quality requirements. All standard rules still apply:
- GO gate per task or slice
- Persisted reports
- Tests executed and recorded
- State updated

## Conflict and Drift Policy

- If two slices need to edit the same file, do not parallelize unless file ownership can be partitioned cleanly
- If interfaces are not stable, do not parallelize
- If work reveals a scope change, stop and route to CR/New Feature flows

## Related Pages

- [[Execution Guide]] - Single-agent execution
- [[Change Management]] - Handling scope changes
- [[Factory Reference]] - Quality requirements
