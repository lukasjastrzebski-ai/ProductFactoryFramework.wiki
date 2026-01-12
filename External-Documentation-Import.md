# External Documentation Import

Import existing documentation from Notion, Figma, Linear, and other tools into the Product Factory workflow.

## Overview

Many teams already have documentation in external tools before adopting the factory. Rather than starting over, this system lets you:

1. **Import** - Parse exported documentation into factory format
2. **Analyze** - Identify gaps against stage requirements
3. **Resolve** - Fill gaps through PO conversation
4. **Generate** - Create factory artifacts from resolved content

## Quick Start

```bash
# 1. Place exports in source directories
docs/import/sources/
├── notion/    # Notion exports (.md, .json)
├── figma/     # Figma exports (.json, .md)
├── linear/    # Linear exports (.csv, .json)
└── other/     # Any other formats

# 2. Parse the imports
./scripts/import/parse_docs.sh

# 3. Analyze for gaps
./scripts/import/analyze_gaps.sh

# 4. Resolve gaps with Claude
"Help me resolve the planning gaps"
```

## Supported Formats

| Tool | Export Format | Content Types |
|------|---------------|---------------|
| **Notion** | Markdown, JSON | Vision, strategy, features, specs, user stories |
| **Figma** | JSON, Markdown | UI specs, design documentation |
| **Linear** | CSV, JSON | Tasks, issues with acceptance criteria |
| **Other** | Any text-based | Varies |

## Gap Analysis

The analyzer checks for content required at each planning stage:

| Stage | Required Content |
|-------|------------------|
| Stage 0 | Problem statement |
| Stage 1 | Vision, strategy, success metrics |
| Stage 2 | Target users, MVP scope |
| Stage 3 | Feature list, feature details |
| Stage 4 | Architecture decisions, data model |
| Stage 5 | Task breakdown, acceptance criteria |

### Gap Severity Levels

| Severity | Meaning |
|----------|---------|
| **BLOCKING** | Must be resolved before execution |
| **HIGH** | Important for quality, resolve before execution |
| **MEDIUM** | Should be addressed, may defer |
| **LOW** | Nice to have, optional |

## Gap Resolution Commands

During resolution conversation with Claude:

| Command | Action |
|---------|--------|
| `FILL: [id] [content]` | Provide content for a gap |
| `SKIP: [id] [reason]` | Skip gap with justification |
| `STATUS` | Show current progress |
| `PROCEED` | Attempt to continue to next stage |

## Related Skills

The import system uses three dedicated skills:

- **Skill 11**: External Documentation Import - Parsing and metadata extraction
- **Skill 12**: Gap Analysis - Validation against stage requirements
- **Skill 13**: Gap Resolution - Interactive PO conversation to fill gaps

## Directory Structure

```
docs/import/
├── README.md                    # Full documentation
├── config.json                  # Tool mappings and stage requirements
├── sources/                     # Place exports here
│   ├── notion/
│   ├── figma/
│   ├── linear/
│   └── other/
├── parsed/                      # Parser output (JSON)
├── validation/
│   ├── gap_analysis.md          # Generated analysis report
│   ├── gap_analysis_guide.md    # User guide
│   └── resolution_progress.json # Progress tracking
└── templates/
    ├── notion_export_guide.md   # How to export from Notion
    ├── figma_export_guide.md    # How to export from Figma
    └── linear_export_guide.md   # How to export from Linear

scripts/import/
├── parse_docs.sh                # Main parser orchestrator
├── analyze_gaps.sh              # Gap analysis engine
└── parsers/
    ├── notion_parser.sh
    ├── figma_parser.sh
    └── linear_parser.sh
```

## Example Workflow

### 1. Export from Notion

Export your workspace as Markdown with subpages. Place in `docs/import/sources/notion/`.

### 2. Parse

```bash
./scripts/import/parse_docs.sh
# Output: Parsed 5/5 files. See docs/import/validation/import_report.md
```

### 3. Analyze

```bash
./scripts/import/analyze_gaps.sh
# Output: Found 3 gaps (1 BLOCKING, 2 HIGH). See docs/import/validation/gap_analysis.md
```

### 4. Resolve

Tell Claude: "Help me resolve the planning gaps"

Claude will:
1. Present BLOCKING gaps first
2. Ask specific questions to fill each gap
3. Validate your responses
4. Generate factory artifacts

### 5. Proceed to Execution

Once all BLOCKING gaps are resolved:
- Planning artifacts are generated in `specs/`, `architecture/`, `plan/`
- Use [[Execution Guide]] to begin implementation

## Tips

- **Partial imports are normal** - Most external docs don't have all factory content
- **Focus on BLOCKING first** - These prevent execution
- **Be specific in responses** - Vague answers create more gaps
- **Review generated artifacts** - Ensure they match your intent

## Testing

The import system includes 42 tests:

```bash
./tests/import/run_all_tests.sh
```

| Suite | Tests | Coverage |
|-------|-------|----------|
| Structure | 23 | Directory, config, templates |
| Parsers | 13 | Notion, Figma, Linear, edge cases |
| Gap Analysis | 6 | Detection, severity, report format |

## See Also

- [[Getting Started]] - New project setup
- [[Migration Guide]] - Existing project adoption
- [[Planning Guide]] - Full planning stages documentation
