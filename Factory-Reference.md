# Factory Reference

Deep technical reference documentation for the Product Factory.

## Authority Hierarchy

When sources conflict, apply this order:

| Priority | Source | Type |
|----------|--------|------|
| 1 | docs/ai.md | Binding contract |
| 2 | specs/, architecture/, plan/ | Frozen specifications |
| 3 | docs/execution/* | Execution guidance |
| 4 | Memory and chat | Context only |

**Decision rule:** If sources conflict, the lower-numbered source always wins.

## Marker Files

### Location: .factory/

| Marker | Created by | Meaning |
|--------|-----------|---------|
| `KICKOFF_COMPLETE` | Kickoff process | Factory initialized for product |
| `PLANNING_FROZEN` | Stage 7 completion | specs/, architecture/, plan/ are read-only |
| `STAGE_7_COMPLETE` | Stage 7 completion | AI contract finalized |
| `RUN_MODE` | Mode transition | Contains "PLANNING" or "EXECUTION" |
| `LAST_KNOWN_GOOD_SHA` | Various | Git SHA of last validated state |
| `factory_version.txt` | Kickoff | Copied from FACTORY_VERSION |

## Directory Responsibilities

| Directory | Purpose | Frozen after Stage 7? |
|-----------|---------|----------------------|
| `.factory/` | Marker files for factory state | No |
| `.claude/` | Claude Code configuration | No |
| `.github/workflows/` | CI workflow definitions | No |
| `architecture/` | System design and ADRs | **Yes** |
| `docs/` | All documentation | No |
| `docs/execution/` | Execution state, reports | No |
| `docs/execution/reports/` | Task completion reports | No |
| `plan/` | Implementation plan | **Yes** |
| `plan/phases/` | Phase definitions | **Yes** |
| `plan/tasks/` | Task definitions | **Yes** |
| `specs/` | Feature specifications | **Yes** |
| `specs/features/` | Feature specs | **Yes** |
| `specs/tests/` | Feature test plans | **Yes** |
| `tools/` | Validation scripts | No |

## Skills Overview

Skills are structured operating procedures for Claude Code. They do not replace the task runner.

| Skill | Purpose |
|-------|---------|
| 01 - Context Loader | Load authoritative context before execution |
| 02 - Task Intake | Safely ingest a task before execution |
| 03 - Test Alignment | Ensure test discipline before coding |
| 04 - Implementation | Execute scoped implementation after GO |
| 05 - Run Checks | Execute commands and validate outcomes |
| 06 - Write Report | Persist execution outcome to disk |
| 07 - Update State | Keep execution state accurate |
| 08 - Next Task Recommendation | Suggest next action without authorizing |
| 09 - CR/NF Router | Route scope changes to correct flow |
| 10 - Signal Snapshot and Decision | Generate decision inputs from signals |

### Skill Rules

- Skills never expand scope
- Skills never bypass GO/NEXT
- Skills never override files
- If a skill conflicts with docs/ai.md, the skill is wrong

## CI Workflows

### factory-guardrails.yml

**Trigger:** Pull requests and pushes to main

**Validates:**
1. `.factory/KICKOFF_COMPLETE` exists
2. Planning freeze markers exist in execution mode
3. COMPLETE tasks have reports
4. IN_PROGRESS tasks have Test Delta
5. Gate approvals for CR/NF execution
6. MVP features have test plans
7. Report content (Summary, Tests, Acceptance criteria sections)

### quality-autopilot.yml

**Trigger:** Pull requests and pushes to main

**Runs:**
1. Install dependencies (pnpm)
2. Execute test suite (`pnpm test`)

## Signals System

### Signal Contract

Required fields for every signal:
- name
- source
- timestamp
- value
- trend (up / down / flat)
- confidence (high / medium / low)

### Signal Sources

| Category | Examples |
|----------|----------|
| Analytics | activation rate, retention, conversion |
| Errors | CI failure rate, production error rate |
| Performance | p95/p99 latency, timeout rate |
| Revenue | MRR, churn, ARPU |
| Manual PO | strategic pivots, customer feedback |

## Quality Gates

### Pass Criteria

Execution may continue if:
- All required tests pass
- No known regressions exist
- Acceptance criteria met
- Quality baseline respected

### Fail Criteria

Execution must STOP if:
- Critical tests fail
- Regressions detected
- Reports incomplete
- Quality baseline violated

## Validation Tools

| Tool | Purpose |
|------|---------|
| validate_required_files.sh | Check for required factory files |
| validate_planning_freeze.sh | Verify frozen files unchanged |
| validate_factory_links.sh | Check markdown link validity |
| sign_report.sh | Sign/verify execution reports |

## Related Pages

- [[Templates Index]] - All templates
- [[Claude Code Setup]] - Permission configuration
- [[Change Management]] - Gated flows
