# Getting Started

This guide helps new operators understand the Product Factory and begin using it effectively.

## Choosing Your Path

The factory supports two adoption paths:

| Path | Use Case | Starting Point |
|------|----------|----------------|
| **New Project** | Greenfield development, no existing code | Continue with this guide |
| **Existing Project** | Migrating existing codebase to factory discipline | Go to [[Migration Guide]] |

If you have an existing codebase with working features, use the **[[Migration Guide]]** instead. Migration documents what exists and establishes baselines without requiring code rewrites.

---

## Prerequisites

Before using this factory:

- **Claude Code installed** - You need Claude Code CLI or VS Code extension
- **Git repository initialized** - The factory is file-driven and version-controlled
- **Basic Markdown literacy** - All artifacts are Markdown files
- **Time for planning** - Stages 0-7 require significant upfront investment

## Mental Model

Think of the factory as a **contract between you and an AI executor**.

### You (Product Owner)
- Define what to build (planning stages)
- Authorize work (GO gate)
- Accept or reject outcomes (NEXT gate)
- Make all scope decisions

### Claude Code (AI Agent)
- Implements scoped tasks (after GO)
- Writes and runs tests (per Test Delta)
- Persists reports (mandatory)
- Recommends next steps (without authority)

The AI has **no authority** to expand scope, skip tests, or modify plans. If it tries, STOP execution.

## Kickoff Process

### What happens

Kickoff initializes the factory for your product.

### What you do

1. Populate placeholders in `docs/ai.md`:
   - `{{PRODUCT_NAME}}`
   - `{{CORE_PROBLEM}}`
   - `{{TARGET_USER}}`

2. Verify `.factory/KICKOFF_COMPLETE` marker exists after initialization

## Next Steps

After kickoff, proceed to the [[Planning Guide]] to complete Stages 0-7.

Once planning is complete and frozen, follow the [[Execution Guide]] for task implementation.

## Quick Start Checklist

### Planning
- [ ] CLAUDE.md and docs/ai.md read
- [ ] Product context populated in docs/ai.md
- [ ] Stages 0-7 completed in sequence
- [ ] plan/EXECUTION_READINESS.md is PASSED
- [ ] .factory/PLANNING_FROZEN exists

### Execution
- [ ] Task file exists in plan/tasks/
- [ ] Test Delta present in task
- [ ] GO explicitly given
- [ ] Report persisted to docs/execution/reports/
- [ ] State updated in docs/execution/state.md
- [ ] NEXT given after verification

## Related Pages

- [[Planning Guide]] - Complete planning stages
- [[Execution Guide]] - Run tasks with GO/NEXT
- [[Claude Code Setup]] - Configure Claude Code for the factory
