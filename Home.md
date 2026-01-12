# Product Factory Framework

Welcome to the Product Factory Wiki - the official documentation for the Product Factory Framework v10.1.

## What is the Product Factory?

The Product Factory is a strict, file-driven framework for building software products using Claude Code as an autonomous implementation agent. It provides a complete Software Development Lifecycle (SDLC) from idea intake through execution, with explicit quality gates and enforcement mechanisms.

## Who is this for?

- Technical founders building products with AI assistance
- Product owners who want reproducible, disciplined execution
- Teams seeking to minimize rework through upfront planning
- Anyone who wants to use Claude Code as a constrained executor rather than an autonomous co-creator

## Core Philosophy

- **Files over chat** - All decisions, plans, and outputs are persisted as Markdown files
- **Contracts over intent** - AI agents operate under explicit constraints
- **Quality over speed** - Tests are mandatory, reports must be persisted, regressions block execution

## Quick Start

Choose your path based on your project's current state:

| Path | Use Case |
|------|----------|
| **[[Getting Started]]** | New projects (greenfield) - no existing code |
| **[[Migration Guide]]** | Existing projects - adopt factory on working codebase |
| **[[External Documentation Import]]** | Have docs in Notion/Figma/Linear? Import them |

## Quick Navigation

| Guide | Description |
|-------|-------------|
| [[Getting Started]] | Prerequisites and mental model for new operators |
| [[Migration Guide]] | Adopt factory on existing projects (5-13 hours) |
| [[External Documentation Import]] | Import existing docs from external tools |
| [[Planning Guide]] | Stages 0-7 of the planning process |
| [[Execution Guide]] | Day-to-day task execution with GO/NEXT protocol |
| [[Operator Cheat Sheet]] | One-page quick reference |
| [[Factory Reference]] | Deep technical reference |
| [[Change Management]] | Change Request and New Feature flows |
| [[Extension Guide]] | How to extend the factory safely |
| [[Known Limitations]] | What the factory does and does not do |

## Key Concepts

### High-Level Lifecycle

```
PLANNING (Stages 0-7)
  Stage 0: Idea Intake
  Stage 1: Vision, Strategy, Metrics, Risks
  Stage 2: Product Definition
  Stage 3: Feature Discovery
  Stage 4: Architecture
  Stage 5: Implementation Planning
  Stage 6: Execution Readiness Check
  Stage 7: AI Contract Finalization & Planning Freeze

EXECUTION (Task Runner Loop)
  1. Product Owner requests task
  2. Claude performs intake and requests GO
  3. Product Owner says GO
  4. Claude implements, tests, and reports
  5. Claude requests NEXT
  6. Product Owner says NEXT, STOP, or BLOCKED

POST-EXECUTION
  Release, monitoring, and lessons learned
```

### Authority Hierarchy

When sources conflict, this order applies:

1. `docs/ai.md` (binding contract)
2. `specs/`, `architecture/`, `plan/` (frozen specifications)
3. `docs/execution/*` (execution guidance)
4. Memory and chat (context only, never authority)

## Repository Links

- [Main Repository](https://github.com/lukasjastrzebski-ai/ProductFactoryFramework)
- [docs/ai.md](https://github.com/lukasjastrzebski-ai/ProductFactoryFramework/blob/main/docs/ai.md) - Binding AI contract
- [docs/execution/task_runner.md](https://github.com/lukasjastrzebski-ai/ProductFactoryFramework/blob/main/docs/execution/task_runner.md) - GO/NEXT protocol
