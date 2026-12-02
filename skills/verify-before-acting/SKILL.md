---
name: verify-before-acting
description: "Audit a claimed state against the live system before taking action — read the dossier/memory/spec, run a read-only probe against reality, diff claimed-vs-actual, then act adjusted to what is actually true. Use when: 'before I run this', 'is this still true', 'let me check the current state', 'verify before acting', 'what does the dossier say', 're-verify', 'is this stale', 'sanity-check the assumption', 'confirm before I do this', 'double-check the premise'."
---

# Verify Before Acting

Stop. Read what you believe. Probe what is real. Act on the diff — not on the assumption.

## The Problem

Agents (and humans) plan against a snapshot — a dossier, MEMORY.md entry, a prior handoff, a
last-known-state — then execute as if that snapshot is still live. When the world moved, the
action is wrong from the first step.

### Production case studies that crystallised this rule

| Claimed state | Reality (probed) | Consequence if not caught |
|---|---|---|
| "The merge queue has open PRs to merge" | All PRs already merged — queue was empty | Would have tried to re-merge already-merged PRs |
| "Disk is at 97%, critical" | `df -h` showed 28% used | Triggered emergency cleanup on a healthy disk |
| "Cost-monitor is dead/broken" | Process was running fine, never fed live data | Would have rebuilt a working system |
| "Nightly bookmark-sync worker is broken" | Loop was healthy; local research DB was intact too | Would have clobbered a working pipeline |

The failure mode is not laziness — it is trusting cached state. The snapshot looked authoritative.

## The Three-Step Protocol

### Step 1 — Read the claimed state

Collect the assertion you are about to act on:
- Where did this state come from? (MEMORY.md, a handoff, a dossier, prior output, the operator's prompt?)
- What exactly is claimed? (PR #N is open; disk is at X%; daemon Y is dead; file Z is missing?)
- How old is the snapshot? (session-fresh vs. archived weeks ago)

If the source is older than this session, treat it as a hypothesis, not a fact.

### Step 2 — Run the right read-only probe

Pick the probe that matches the claim type. Never skip this step.

| Claim type | Verification command |
|---|---|
| PR / GitHub state | `gh pr view <number> --json state,merged,title` (one call, no polling) |
| Branch / commit | `git log --oneline -5 origin/<branch>` or `git status` |
| Process / daemon | `launchctl list \| grep <label>` or `pgrep -fl <name>` |
| Disk / storage | `df -h /` or `du -sh <path>` |
| DNS / network reachability | `dig +short <domain>` or `curl -sI <url> \| head -3` |
| File / dir presence | `ls -la <path>` or `test -f <path> && echo EXISTS` |
| Port / service | `lsof -i :<port>` or `curl -sf http://localhost:<port>/health` |
| Fleet / node health | `ssh <alias> "uptime && df -h /"` (single composite) |
| Local model inventory | `ssh <alias> "ollama list"` (always live-check) |
| DB / table record count | a single COUNT query (read-only) |

Keep probes read-only. No state mutation in this step.

### Step 3 — Diff claimed vs. actual, then act

Compare what you expected with what you found:

- **Match:** proceed as planned.
- **Partial mismatch:** adjust the action to the real state. Note the delta in your report.
- **Complete mismatch:** stop. Surface the discrepancy to the operator before taking any action.
  Do not improvise a workaround; the premise of the action is broken.

Narrate the diff out loud before acting:

> "Dossier said PR #184 is open. `gh pr view` shows it was merged 2h ago. Skipping the merge step — moving to post-merge actions instead."

## When to invoke

Invoke this protocol any time you are about to:

- Execute a destructive or hard-to-reverse action (rm, force-push, DB write, service restart)
- Act on state from a prior session or a document older than this conversation
- Chain an action off another agent's output without independent verification
- Act on a claim the operator stated from memory (they may have stale context too)

The cost of a 5-second probe is always less than the cost of undoing a wrong action.

## When NOT to invoke

- The claim is self-evident from code just written this turn (you are the source of truth)
- The probe would itself be disruptive or rate-limited (one GitHub API call is fine; 10 in a loop is not — batch probes into a single call)
- The action is trivially reversible and low-stakes (editing a local draft file)

## Output format

Report before acting:

```
CLAIMED: <what the dossier/memory/spec said>
PROBED:  <command run> → <actual result>
DELTA:   <match | mismatch — describe difference>
ACTION:  <what I will now do, adjusted for reality>
```

If the delta is a complete mismatch, substitute:

```
DELTA:   MISMATCH — <description>
BLOCKED: Premise is wrong. Surfacing to operator before proceeding.
```

## Working principles

Adapted from pstack principle skills by Lauren Tan (poteto), MIT, github.com/cursor/plugins/tree/main/pstack @ 4dd1d05.

- **Fix root causes.** Reproduce first. Ask why until the answer is a wrong decision in code. If the state that broke is legitimate, handle it where it broke. If it should never exist, find what produced it. Guards, retries, swallowed errors and clamps hide bugs. Fix every instance of the pattern.
- **Prove it works.** Check the real artifact: the live process, the actual value, the diff. Not mtimes, self-reports or "it compiles". Script the check when you can so a reviewer can rerun it. When a check fails, suspect the observation method first.
- **Never block on the human.** Reversible work proceeds and gets shown after. One-way doors still stop.
- **Migrate callers, then delete the legacy API.** Same wave, no alias or compatibility shim, tests assert the new contract.
- **Subtract before you add.** Remove dead code, stub references and redundant guards first, then build on the smaller base. No speculative validators.

## Relationship to other skills / rules

- Pairs with `neutral-audit` — audit what's there before forming a plan.
- Complements `recall-reasoning` — recall tells you what was done; verify-before-acting confirms it's still true.
- Enforces live inventory checks — host/model inventory must always be checked live, not from memory.
- Enforces honest failure reporting — broken tools are reported; do not improvise workarounds based on stale state.
- Enforces API budget discipline — probes must be batched, single-call, never polling loops.
