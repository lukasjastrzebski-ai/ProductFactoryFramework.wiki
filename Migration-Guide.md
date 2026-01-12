# Migration Guide

This guide covers adopting the Product Factory Framework on existing projects with working code.

## When to Use This Guide

Use this guide when:
- You have an existing codebase with working features
- You want to adopt factory discipline without rewriting code
- You need to establish quality baselines for existing code
- You want to bring structure to an ad-hoc development process

For new projects with no existing code, use the [[Getting Started]] and [[Planning Guide]] instead.

## Migration Philosophy

The factory migration follows three core principles:

### 1. Document What Exists
Do not invent requirements or idealize the system. Document the actual current state.

### 2. Preserve Working Code
Migration should NOT require code changes. The goal is to wrap factory discipline around existing code.

### 3. Establish Baseline
Create a defensible starting point for future development. Current test coverage becomes the floor, not the ceiling.

**Migration is documentation, not transformation.**

## Migration Phases

| Phase | Name | Purpose | Time |
|-------|------|---------|------|
| 0 | Assessment | Evaluate current state | 1-2 hours |
| 1 | Structure | Set up factory files | 30-60 min |
| 2 | Artifacts | Create specifications | 2-4 hours |
| 3 | Quality | Establish baseline | 1-2 hours |
| 4 | Activation | Enable factory mode | 30-60 min |

**Total time estimate: 5-13 hours** (varies by project size)

## Phase 0: Assessment

Evaluate your project to determine migration scope:

1. **Inventory documentation** - Find all existing docs
2. **Catalog features** - Identify MVP vs secondary features
3. **Map architecture** - Document current tech stack
4. **Assess test coverage** - Measure current metrics
5. **Identify stakeholders** - Who knows what
6. **Choose scope** - Minimal, Standard, or Full adoption

Use the [Migration Assessment Template](https://github.com/lukasjastrzebski-ai/ProductFactoryFramework/blob/main/docs/migration/templates/migration_assessment.md).

## Phase 1: Structure

Set up the factory directory structure:

1. Copy framework files (CLAUDE.md, docs/ai.md, etc.)
2. Create required directories
3. Configure .claude/settings.json
4. Handle file conflicts

See [Phase 1 Details](https://github.com/lukasjastrzebski-ai/ProductFactoryFramework/blob/main/docs/migration/phase_1_structure.md).

## Phase 2: Artifacts

Create retroactive specifications:

1. Fill `docs/ai.md` product context
2. Create `specs/features/index.md`
3. Document MVP features with acceptance criteria
4. Create `architecture/system.md`
5. Write retroactive ADRs for past decisions

Templates available:
- [Existing Feature Spec](https://github.com/lukasjastrzebski-ai/ProductFactoryFramework/blob/main/docs/migration/templates/existing_feature_spec.md)
- [Retroactive ADR](https://github.com/lukasjastrzebski-ai/ProductFactoryFramework/blob/main/docs/migration/templates/retroactive_adr.md)

## Phase 3: Quality

Establish a quality baseline:

1. Measure current test coverage
2. Create `docs/quality/quality_baseline.md`
3. Define quality targets and regression policy
4. Configure CI workflows

Use the [Quality Baseline Template](https://github.com/lukasjastrzebski-ai/ProductFactoryFramework/blob/main/docs/migration/templates/quality_baseline.md).

## Phase 4: Activation

Enable factory execution mode:

1. Initialize `docs/execution/state.md` and `progress.json`
2. Create factory markers (KICKOFF_COMPLETE, PLANNING_FROZEN, RUN_MODE)
3. Run validation
4. Execute first GO/NEXT cycle

## Adoption Levels

| Level | Time | Best For |
|-------|------|----------|
| **Minimal** | 3-5 hours | Small projects, quick adoption |
| **Standard** | 5-8 hours | Most production projects |
| **Full** | 8-13 hours | Regulated/complex projects |

## Post-Migration

After completing migration:

1. **Start using the Task Runner** - Follow [[Execution Guide]]
2. **Create tasks** - Use [[Templates Index]]
3. **Know escape hatches** - Review [[Change Management]]

## Full Documentation

For complete migration instructions, see:
- [Migration Guide](https://github.com/lukasjastrzebski-ai/ProductFactoryFramework/blob/main/docs/migration/migration_guide.md) - Complete walkthrough
- [Phase 0: Assessment](https://github.com/lukasjastrzebski-ai/ProductFactoryFramework/blob/main/docs/migration/phase_0_assessment.md)
- [Phase 1: Structure](https://github.com/lukasjastrzebski-ai/ProductFactoryFramework/blob/main/docs/migration/phase_1_structure.md)
- [Phase 2: Artifacts](https://github.com/lukasjastrzebski-ai/ProductFactoryFramework/blob/main/docs/migration/phase_2_artifacts.md)
- [Phase 3: Quality](https://github.com/lukasjastrzebski-ai/ProductFactoryFramework/blob/main/docs/migration/phase_3_quality.md)
- [Phase 4: Activation](https://github.com/lukasjastrzebski-ai/ProductFactoryFramework/blob/main/docs/migration/phase_4_activation.md)

## Related Pages

- [[Getting Started]] - For new projects
- [[Planning Guide]] - Full planning process
- [[Templates Index]] - All factory templates
- [[Execution Guide]] - GO/NEXT protocol
