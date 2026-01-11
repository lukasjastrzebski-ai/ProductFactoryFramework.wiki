# Known Limitations

Radical honesty about what this factory does and does not do.

## What is Manual

### Planning Stages (0-7)

- Populating idea intake, vision, strategy documents
- Making product decisions
- Writing feature specifications
- Defining acceptance criteria
- Designing architecture
- Creating implementation tasks
- Validating readiness

Claude may assist, but the Product Owner must validate all outputs.

### Gate Decisions

- GO/NEXT/STOP/BLOCKED responses are human decisions
- Change Request approvals are human decisions
- New Feature approvals are human decisions
- Quality gate pass/fail is ultimately human judgment

### Signal Interpretation

- Deciding what signals mean
- Prioritizing based on signals
- Overriding automated recommendations

## What is Not Automated

### Test Generation

The factory requires tests but does not auto-generate them:
- Test quality depends on Task Test Delta clarity
- Test coverage is not automatically measured
- Flaky test detection is not automated

### Report Verification

CI checks that reports exist and have required sections, but:
- Report accuracy is not automatically verified
- Acceptance criteria claims are not automatically validated
- Scope adherence is not automatically confirmed

### Planning Artifact Validation

CI checks that files exist, but:
- Spec quality is not automatically assessed
- Acceptance criteria testability is not automatically verified
- Architecture soundness is not automatically evaluated

## Where Human Judgment is Required

| Area | Why |
|------|-----|
| Is this acceptance criterion testable? | Requires understanding of test feasibility |
| Is this task atomic enough? | Requires estimation experience |
| Is this scope change a CR or NF? | Requires product judgment |
| Is this regression critical? | Requires business context |
| Should this signal drive action? | Requires strategic context |
| Is this report complete? | Requires domain knowledge |

## Known Structural Gaps

### Empty Directories (Template State)

| Directory | Purpose | Status |
|-----------|---------|--------|
| `signals/` | Signal snapshot data | Empty - populated during operation |
| `specs/features/` | Feature specifications | Empty - populated during Stage 3 |
| `specs/tests/` | Feature test plans | Empty - populated during Stage 3 |
| `plan/tasks/` | Task files | README only - populated during Stage 5 |
| `plan/phases/` | Phase definitions | README only - populated during Stage 5 |
| `docs/execution/reports/` | Completion reports | Empty - populated during execution |

### Missing Product Artifacts

The ideation_playbook.md references outputs in `docs/product/` which does not exist in the template. These must be created during Stages 0-2.

## Assumptions Baked In

| Assumption | Implication |
|------------|-------------|
| Claude Code as executor | Other AI tools may work but are not explicitly supported |
| File-based discipline | External tools (Jira, Linear) are not integrated |
| Git-based version control | CI, freeze validation depend on git |
| Markdown as primary format | No other formats supported |
| Single Product Owner | Multi-stakeholder governance not built in |
| English language | Localization not supported |
| GitHub CI | Adaptation to other CI systems requires manual effort |

## What the Factory Cannot Prevent

### Operator Mistakes

- Operators can merge broken PRs
- Operators can accept incomplete reports
- Operators can approve scope changes without proper analysis

### Claude Hallucination

Despite constraints, Claude may:
- Make incorrect claims about test results
- Miss edge cases in implementation
- Misinterpret specifications

Human verification remains essential.

### External Failures

The factory does not handle:
- Third-party service outages
- Hardware failures
- Network issues
- External dependency changes

### Planning Errors

If planning is incomplete or incorrect, execution will be flawed. The factory enforces that planning exists, not that planning is correct.

## Risk Acknowledgments

| Risk | Mitigation | Residual |
|------|------------|----------|
| Scope creep | GO gate, frozen artifacts | Operator may accept unauthorized changes |
| Test gaps | Test Delta requirement, CI | Test quality not auto-assessed |
| Report fraud | Report checks, signatures | Report accuracy not auto-verified |
| Memory conflicts | File authority rule | Requires operator vigilance |
| Planning gaps | Readiness checklist | Checklist is checkbox, not validation |

## Improvement Process

The factory tracks improvements via:
- `docs/lessons_learned.md` - Process for capturing lessons
- `docs/factory/lessons/` - Individual lessons
- `CHANGELOG.md` - Version history

Factory evolution is evidence-driven, not impulsive.

## Related Pages

- [[Extension Guide]] - How to extend safely
- [[Factory Reference]] - Current capabilities
