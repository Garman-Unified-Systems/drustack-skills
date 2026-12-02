---
name: debug
description: "Investigate active runtime failures using logs, database state, and git history. Read-only — no file editing. Use when something broke during testing: 'debug this', 'why did this fail', 'something's broken', 'this isn't working', 'figure out why', 'check the logs', 'what changed'. debug owns a SPECIFIC observed runtime failure (read-only diagnosis). Prefer over bug-hunt when there's a specific failure to diagnose, and over code-quality which is the pre-ship pipeline."
context: fork
agent: Explore
---

# Debug — Systematic Root Cause Investigation

## Iron Law

**NO FIXES WITHOUT ROOT CAUSE INVESTIGATION FIRST.**

Fixing symptoms creates whack-a-mole debugging. Every fix that doesn't address root cause makes the next bug harder to find. Find the root cause, then fix it.

## Context

Current branch: !`git rev-parse --abbrev-ref HEAD`
Last 3 commits: !`git log --oneline -3`
Working directory: !`pwd`

---

## Phase 1: Collect Evidence

Gather context BEFORE forming any hypothesis.

1. **Read the error**: Stack traces, log messages, reproduction steps. If user hasn't provided enough, ask ONE question.

2. **Read the code**: Trace the code path from symptom back to potential causes. Use Grep to find all references.

3. **Check recent changes**:
   ```bash
   git log --oneline -20 -- <affected-files>
   ```
   Was this working before? What changed? Regression = root cause is in the diff.

4. **Reproduce**: Can you trigger the bug deterministically? If not, gather more evidence.

**Output**: "Root cause hypothesis: ..." — a specific, testable claim about what is wrong and why.

---

## Phase 2: Pattern Matching

Check against known failure patterns from production systems:

| Pattern | Signature | Where to look |
|---------|-----------|---------------|
| SSH/Remote failure | Timeout, empty output, auth error | ConnectTimeout, BatchMode, exit codes |
| sqlite3.Row misuse | `AttributeError: 'Row' has no attribute 'get'` | Any `.get()` call on Row objects |
| qwen3 think chain | Empty response content, ReadTimeout | `think: false` position in payload |
| LaunchAgent lock | "database is locked", FD leaks | WAL mode + persistent connections |
| Import shadow | "No module named X" when X exists | PYTHONPATH, legacy files in deploy dir |
| Fallback masking | Bot runs but wrong behavior | `_HAS_X = False` fallback guards |
| Deploy drift | Works locally, fails on node | `git log -1` on each node vs main |
| Hook silent fail | Hook registered but no effect | Output schema, guard conditions, stdin |

Also check:
- `git log` for prior fixes in same area — recurring bugs = architectural smell
- `$HOME/.agent/rules/` (or `.agent/rules/`) for known patterns matching this failure class

---

## Phase 3: Hypothesis Testing

Before writing ANY fix, verify your hypothesis.

1. **Confirm**: Add a temporary log/assertion at the suspected root cause. Reproduce. Does evidence match?

2. **If wrong**: Return to Phase 1. Gather more evidence. Do not guess.

3. **3-strike rule**: If 3 hypotheses fail, **STOP**.
   ```
   3 hypotheses tested, none match. This may be architectural, not a simple bug.

   A) Continue investigating — new hypothesis: [describe]
   B) Escalate — needs someone who knows the system
   C) Instrument and wait — add logging, catch it next time
   ```

**Red flags** — slow down if you see:
- "Quick fix for now" — there is no "for now." Fix it right or escalate.
- Proposing a fix before tracing data flow — you're guessing.
- Each fix reveals a new problem — wrong layer, not wrong code.

---

## Phase 4: Report

Structured debug report:

```
DEBUG REPORT
════════════════════════════════════════
Symptom:         [what the user observed]
Root cause:      [what was actually wrong]
Evidence:        [logs, reproduction, test output]
Fix:             [what should change, with file:line]
Related:         [prior bugs in same area, rules]
Status:          DONE | DONE_WITH_CONCERNS | BLOCKED
════════════════════════════════════════
```

---

## Investigation Tools

**Logs**:
```bash
ls -t <repo-or-app-root>/logs/*.log 2>/dev/null | head -3
grep -i "error\|fail\|crash\|traceback" <logfile> | tail -20
```

**Database** (SQLite):
```bash
sqlite3 <db> ".tables"
sqlite3 <db> "SELECT * FROM <table> ORDER BY rowid DESC LIMIT 5;"
```

**Services**:
```bash
pgrep -fl <service>
lsof -i :<port>
launchctl list | grep <prefix>
```

**SSH nodes**:
```bash
ssh -o ConnectTimeout=5 -o BatchMode=yes <node> "command"
```

**Fallback detection** (catches silent degradation):
```bash
grep -i "fallback\|not available\|_HAS_\|ImportError" <logfile>
```

---

## Rules

- **3+ failed fix attempts → STOP and question the architecture.** Wrong architecture, not wrong code.
- **Never apply a fix you cannot verify.** If you can't reproduce, don't ship it.
- **Never say "this should fix it."** Verify and prove it.
- **Read-only by default.** Investigation only — fixes go through the normal edit/review/commit flow.
- **Escalate early.** Bad work is worse than no work. "I don't know" is a valid answer.
