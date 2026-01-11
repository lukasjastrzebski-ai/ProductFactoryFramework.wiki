# Planning Guide

This guide covers Stages 0-7 of the Product Factory planning process.

## Overview

Each stage has mandatory outputs. You cannot skip stages.

| Stage | Goal | Key Outputs |
|-------|------|-------------|
| 0 | Idea Intake | docs/product/idea_intake.md |
| 1 | Vision & Strategy | docs/product/vision.md, strategy.md, metrics.md, risks.md |
| 2 | Product Definition | docs/product/definition.md, personas.md, journeys.md |
| 3 | Feature Discovery | specs/features/*.md, specs/tests/*_test_plan.md |
| 4 | Architecture | architecture/*.md, architecture/decisions/ADR-*.md |
| 5 | Implementation Planning | plan/roadmap.md, plan/phases/*.md, plan/tasks/*.md |
| 6 | Readiness Check | plan/EXECUTION_READINESS.md (PASSED or FAILED) |
| 7 | Contract Finalization | docs/ai.md finalized, planning frozen |

## Stage Details

### Stage 0 - Idea Intake

**Goal:** Capture the raw idea without solution bias.

**Output:** `docs/product/idea_intake.md`

**Content requirements:**
- Problem statement
- Target user
- Why now
- Assumptions
- Constraints
- Open questions

**Exit criteria:**
- Problem clearly stated
- No solution commitments

### Stage 1 - Vision, Strategy, Metrics, Risks

**Goal:** Define why this product should exist and how success is measured.

**Outputs:**
- `docs/product/vision.md`
- `docs/product/strategy.md`
- `docs/product/metrics.md`
- `docs/product/risks.md`

**Exit criteria:**
- Coherent vision
- Explicit tradeoffs
- Measurable success metrics
- Documented risks

### Stage 2 - Product Definition

**Goal:** Define what the product is and is not.

**Outputs:**
- `docs/product/definition.md`
- `docs/product/personas.md`
- `docs/product/journeys.md`
- `docs/product/non_goals.md`

**Exit criteria:**
- Clear scope boundaries
- Explicit non-goals
- Primary user journeys defined

### Stage 3 - Feature Discovery

**Goal:** Enumerate and specify all features.

**Outputs:**
- `specs/features/index.md`
- `specs/features/<feature_slug>.md` (one per feature)
- `specs/tests/feature_<feature_slug>_test_plan.md` (for each MVP feature)

**Rules:**
- Each feature must include acceptance criteria
- Acceptance criteria must be testable
- MVP features MUST have Feature Test Plans

**Exit criteria:**
- All features enumerated
- MVP clearly identified
- No feature without testable AC

### Stage 4 - Architecture

**Goal:** Design a system capable of delivering the features.

**Outputs:**
- `architecture/system.md`
- `architecture/data.md`
- `architecture/security.md`
- `architecture/integrations.md`
- `architecture/decisions/ADR-XXXX-*.md`

**Rules:**
- Major decisions require ADRs
- Architecture must support non-functional requirements

**Exit criteria:**
- All components defined
- Key decisions justified

### Stage 5 - Implementation Planning

**Goal:** Create an exhaustive, executable plan.

**Outputs:**
- `plan/roadmap.md`
- `plan/phases/*.md`
- `plan/tasks/TASK-XXX.md` (exhaustive)

**Task requirements:**
- Scope
- Dependencies
- Acceptance criteria
- Test Delta

**Rules:**
- Tasks must be atomic (1-2 days)
- If plan estimates N tasks, generate N task files
- No TODOs or placeholders

**Exit criteria:**
- Tasks cover all MVP features
- Test Delta present for all tasks

### Stage 6 - Execution Readiness Check

**Goal:** Verify planning completeness.

**Output:** `plan/EXECUTION_READINESS.md`

**Checklist:**
- All prior artifacts exist
- Acceptance criteria testable
- Feature Test Plans exist
- Tasks exhaustive and atomic

**Verdict:** PASSED or FAILED

Execution forbidden if FAILED.

### Stage 7 - AI Contract Finalization

**Goal:** Lock planning and authorize execution.

**Actions:**
- Finalize `docs/ai.md`
- Create `.factory/STAGE_7_COMPLETE`
- Create `.factory/PLANNING_FROZEN`

**Rules:**
- No planning edits after freeze without gated flows

## Critical Rules

- **No placeholders** - Every field must be populated
- **Testable acceptance criteria** - If you cannot test it, it is not a criterion
- **MVP features need test plans** - Located in specs/tests/
- **Tasks need Test Delta** - Every task must specify tests to add/update/run
- **Tasks must be atomic** - Target 1-2 days of work per task

## Planning Freeze

After Stage 7:
- `.factory/PLANNING_FROZEN` marker is created
- `specs/`, `architecture/`, `plan/` become read-only
- Only gated flows (Change Request, New Feature) can modify frozen artifacts

## Related Pages

- [[Templates Index]] - All planning templates
- [[Execution Guide]] - After planning is complete
- [[Change Management]] - Modifying frozen artifacts
