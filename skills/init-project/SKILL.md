---
name: init-project
description: "Scaffold AI-ready project structure (AGENTS.md, .agent/ledger.md, .claude/settings.json). Use when: 'init this project for AI', 'add AGENTS.md', 'create project scaffold', 'set up AI infrastructure for this repo'."
allowed-tools: [Bash, Write, Read]
---

# /init-project - Initialize AI-Ready Project

Creates the standard AI infrastructure files for a new or existing project.

## What It Creates

```
<project>/
├── AGENTS.md           # LLM-agnostic AI instructions (L2)
├── .agent/
│   ├── ledger.md       # Project-specific continuity state
│   └── learnings/      # Project-specific solutions
└── .claude/            # Claude Code specific (optional)
    └── settings.json   # Project hooks/config
```

## Usage

```bash
/init-project                    # Initialize current directory
/init-project ./path/to/new-project  # Initialize specific path
/init-project --minimal          # Just AGENTS.md, no .agent/
```

## AGENTS.md Template

```markdown
# Project Name - AI Instructions

## Overview
Brief description of what this project does.

## Tech Stack
- Language: [e.g., Python 3.12, TypeScript 5.x]
- Framework: [e.g., FastAPI, Next.js]
- Database: [e.g., PostgreSQL, SQLite]
- Testing: [e.g., pytest, vitest]

## Key Commands
```bash
# Install dependencies
pnpm install  # or: uv sync

# Run tests
pnpm test     # or: uv run pytest

# Start development
pnpm dev      # or: uv run uvicorn main:app --reload

# Build
pnpm build    # or: uv run build
```

## Architecture
Brief description of how the code is organized.

## Conventions
- [Code style, naming conventions]
- [PR/commit conventions]
- [Testing requirements]

## Current Focus
What's actively being worked on.
```

## Ledger Template

```markdown
# Project Ledger

## Goal
[What we're trying to achieve]

## State
- Done: [completed items]
- Now: [current focus]
- Next: [upcoming work]

## Open Questions
- [Unresolved items]

---
**Last Updated:** [timestamp]
```

## Domain Integration

After init, the project inherits from:
1. **L4**: $HOME/.agent/rules/ (global patterns)
2. **L3**: <workspace>/.agent/rules/ (domain patterns)
3. **L2**: <project>/.agent/ (project-specific)

## Existing Project Detection

If AGENTS.md or .agent/ already exists:
- Prompt before overwriting
- Offer to merge/update instead
- Show diff of what would change

## Post-Init

After initialization:
1. Add to .gitignore if needed: `.agent/ledger.md` (optional)
2. Commit the AGENTS.md
3. Run `/at` to load the new ledger
