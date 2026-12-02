---
name: continuity_ledger
description: "Create or update a CONTINUITY_CLAUDE ledger file to preserve session state across /clear commands. INTRA-session checkpoint only — NOT for ending sessions. Activate when user says 'save state before clearing', 'checkpoint before I clear', 'preserve this context', 'ledger update', 'context checkpoint', or context is approaching 70%+. Also the quick-status read mode (folded from /at): 'where were we', 'where did I leave off', 'what was I working on', /at; and tagged milestone entries (folded from ledger-update). For end-of-session ritual use /session-end. For cross-session handoff use create_handoff."
---

<!-- ROUTING: /continuity_ledger vs /shift-start
     /continuity_ledger when: intra-session checkpoint before /clear — same conversation,
                              context approaching 70%+, preserving state to survive /clear.
     /shift-start when: at the TOP of a shift — the opening ledger read (§1) is part of
                        /shift-start; creating a new ledger is NOT the session-open act.
     Rule: saving state to survive /clear within this conversation → /continuity_ledger.
           Opening a shift → /shift-start.
-->

## Session State (pre-loaded)
- Current ledger: !`ls -t thoughts/ledgers/CONTINUITY_*.md 2>/dev/null | head -1 || echo "none"`
- Branch: !`git branch --show-current 2>/dev/null || echo "not a git repo"`
- Last commit: !`git log -1 --format='%h %s' 2>/dev/null || echo "no commits"`
- Open tasks: !`git status --short 2>/dev/null | wc -l` uncommitted changes

# Continuity Ledger

Maintain a ledger file that survives `/clear` for long-running sessions. Unlike handoffs (cross-session), ledgers preserve state within a session.

**Why clear instead of compact?** Each compaction is lossy compression—after several compactions, you're working with degraded context. Clearing + loading the ledger gives you fresh context with full signal.

## When to Use

- Before running `/clear`
- Context usage approaching 70%+
- Multi-day implementations
- Complex refactors you pick up/put down
- Any session expected to hit 85%+ context

## When NOT to Use

- Quick tasks (< 30 min)
- Simple bug fixes
- Single-file changes
- Already using handoffs for cross-session transfer

## Process

### 1. Determine Ledger File

Check if a ledger already exists:
```bash
ls thoughts/ledgers/CONTINUITY_CLAUDE-*.md 2>/dev/null
```

- **If exists**: Update the existing ledger
- **If not**: Create new file: `thoughts/ledgers/CONTINUITY_CLAUDE-<session-name>.md`
  - First ensure directory exists: `mkdir -p thoughts/ledgers`
  - Use kebab-case for session name (e.g., `auth-refactor`, `api-migration`)

### 2. Create/Update Ledger

Use this template structure:

```markdown
# Session: <name>
Updated: <ISO timestamp>

## Goal
<Success criteria - what does "done" look like?>

## Constraints
<Tech requirements, patterns to follow, things to avoid>

## Key Decisions
<Choices made with brief rationale>
- Decision 1: Chose X over Y because...
- Decision 2: ...

## State
- Done: <completed items>
- Now: <current focus - ONE thing only>
- Next: <queued items in priority order>

## Open Questions
- UNCONFIRMED: <things needing verification after clear>
- UNCONFIRMED: <assumptions that should be validated>

## Working Set
<Active files, branch, test commands>
- Branch: `feature/xyz`
- Key files: `src/auth/`, `tests/auth/`
- Test cmd: `npm test -- --grep auth`
- Build cmd: `npm run build`
```

### 3. Update Guidelines

**When to update the ledger:**
- Session start: Read and refresh
- After major decisions
- Before `/clear`
- At natural breakpoints
- When context usage >70%

**What to update:**
- Move completed items from "Now" to "Done"
- Update "Now" with current focus
- Add new decisions as they're made
- Mark items as UNCONFIRMED if uncertain

### 4. After Clear Recovery

When resuming after `/clear`:

1. **Ledger loads automatically** (SessionStart hook)
2. **Review UNCONFIRMED items**
3. **Ask 1-3 targeted questions** to validate assumptions
4. **Update ledger** with clarifications
5. **Continue work** with fresh context

## Template Response

After creating/updating the ledger, respond:

```
Continuity ledger updated: thoughts/ledgers/CONTINUITY_CLAUDE-<name>.md

Current state:
- Done: <summary>
- Now: <current focus>
- Next: <upcoming>

Ready for /clear - ledger will reload on resume.
```

## Comparison with Other Tools

| Tool | Scope | Fidelity |
|------|-------|----------|
| CLAUDE.md | Project | Always fresh, stable patterns |
| TodoWrite | Turn | Survives compaction, but understanding degrades |
| CONTINUITY_CLAUDE-*.md | Session | External file—never compressed, full fidelity |
| Handoffs | Cross-session | External file—detailed context for new session |

## Example

```markdown
# Session: auth-refactor
Updated: 2025-01-15T14:30:00Z

## Goal
Replace JWT auth with session-based auth. Done when all tests pass and no JWT imports remain.

## Constraints
- Must maintain backward compat for 2 weeks (migration period)
- Use existing Redis for session storage
- No new dependencies

## Key Decisions
- Session tokens: UUID v4 (simpler than signed tokens for our use case)
- Storage: Redis with 24h TTL (matches current JWT expiry)
- Migration: Dual-auth period, feature flag controlled

## State
- Done: Session model, Redis integration, login endpoint
- Now: Logout endpoint and session invalidation
- Next: Middleware swap, remove JWT, update tests

## Open Questions
- UNCONFIRMED: Does rate limiter need session awareness?

## Working Set
- Branch: `feature/session-auth`
- Key files: `src/auth/session.ts`, `src/middleware/auth.ts`
- Test cmd: `npm test -- --grep session`
```

## Scope: Continuity Ledger vs Handoff

These are **different tools for different scopes**. Do not confuse them.

| | Continuity Ledger | Handoff (create_handoff) |
|---|---|---|
| **Scope** | **INTRA-session** — within a single conversation | **CROSS-session** — between different conversations |
| **Survives** | `/clear` commands (same session) | Session end (new session picks up) |
| **Purpose** | Preserve working state when clearing context | Transfer complete work context to next agent/session |
| **Trigger** | Context >70%, before `/clear`, mid-session checkpoint | "done for today", session ending, agent handoff |
| **Location** | `thoughts/ledgers/CONTINUITY_CLAUDE-*.md` | `thoughts/shared/handoffs/{name}/YYYY-MM-DD_*.md` |
| **Format** | Compact: Goal, State (Done/Now/Next), Working Set | Detailed: Tasks, Changes, Learnings, Artifacts, Post-Mortem |
| **External sync** | None (local only, speed matters) | Optional sync to shared project tracker for cross-agent visibility |

**Rule of thumb:** If you're staying in the same conversation, use continuity_ledger. If the conversation is ending, use create_handoff.

## Read mode: quick status

`/at`, "where were we", "where did I leave off", and "what was I working on" land
here. This mode only reads; it does not load a full handoff (use `resume_handoff`
for cross-session restore).

1. Find the newest ledger: project-local `thoughts/ledgers/CONTINUITY_CLAUDE-*.md`
   first, then `$HOME/.agent/thoughts/ledgers/CONTINUITY_CLAUDE-*.md` (`ls -t … | head -1`).
   Open it with the Read tool rather than shell command substitution.
2. Check freshness. The ledger is read once at session start, so a later write is
   invisible. If your project maintains an append-only continuity journal in
   `thoughts/journal/`, check recent entries from the last 120 minutes before
   dispatching duplicate work.
3. Add `git status --short | head -10`, `git log --oneline -5`, and the newest
   `thoughts/shared/handoffs/*/task-*.md`.
4. Report:

```
## Session: <name>
**Goal:** <one-liner>
**State:** Done: <summary> · Now: <current focus> · Next: <upcoming>
**Open Questions:** <UNCONFIRMED items or "None">
**Handoffs:** <count> available (run /resume_handoff to continue a task)
```

No ledger found: offer (1) create one with this skill, (2) list
`thoughts/ledgers/`, or (3) start fresh. Concurrent sessions should record
state append-only rather than overwriting a shared file simultaneously.

## Milestone entries

Task agents (and any advisor) append a tagged entry after each
milestone, decision, blocker, or learning so sibling agents can find it:

```markdown
### [YYYY-MM-DD HH:MM] [role@node] [TAG]
**Context**: brief situation
**Detail**: what happened / was decided / was learned
**Why**: reasoning or cause
**For Siblings**: what other agents should take from this
```

Tags: `DECISION:` (choice between approaches) · `PATTERN:` (repeatable) · `BLOCKED:` ·
`LEARNING:` · `TIP:` · `IMPROVE:` (self-improvement) · `SKILL_USED:`. Prefer
append-only entries in your continuity journal or session ledger. Find past entries with
`grep -r "PATTERN:\|LEARNING:\|DECISION:" <ledger dir> | tail -20`.

## Additional Notes

- **Keep it concise** - Brevity matters for context
- **One "Now" item** - Forces focus, prevents sprawl
- **UNCONFIRMED prefix** - Signals what to verify after clear
- **Update frequently** - Stale ledgers lose value quickly
- **Clear > compact** - Fresh context beats degraded context
