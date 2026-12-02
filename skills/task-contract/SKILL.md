---
name: task-contract
description: "Define unambiguous completion criteria before starting implementation. Writes TASK_CONTRACT.md with locked tests, functional checks, and screenshot verifications. Two hooks enforce automatically. Use when: 'define done', 'set acceptance criteria', 'create a contract', 'lock the requirements'."
argument-hint: "[task name or description]"
allowed-tools: [Write, Read, Bash]
---

# Task Contract — Define Done Before Starting

Creates a TASK_CONTRACT.md that specifies the exact conditions under which a task is complete. Agents cannot stop until ALL contract items are satisfied.

## Why This Exists

Agents know how to start tasks. They don't know how to end them. Without a contract:
- Agents implement stubs and call it done
- "Done" is ambiguous and agent-defined
- You accept work that doesn't meet your actual requirements

With a contract: done is deterministic. Either the tests pass or they don't.

## Execution

### Step 1: Gather Requirements

Ask the Director if not provided:
- What is the task name?
- What is the primary deliverable?
- Are there existing tests, or will new ones be written?
- Are there UI/visual components that need screenshot verification?

### Step 2: Create Contract File

Write `TASK_CONTRACT.md` to the relevant project directory (or `.agent/contracts/` if no project context).

Use this template:

```markdown
# Task Contract: [TASK_NAME]

**Created:** [DATE]
**Status:** OPEN
**Owner:** Director

---

## Objective

[One sentence: what must exist when this task is done]

---

## Completion Criteria

A task is NOT complete until ALL of the following are satisfied:

### Tests
- [ ] [Test name / file] passes with zero failures
- [ ] [Test name / file] passes with zero failures
- [ ] No tests may be modified to make them pass (tests are locked)

### Functional Verification
- [ ] [Specific behavior]: [How to verify it]
- [ ] [Specific behavior]: [How to verify it]

### Screenshot / Visual Verification (if applicable)
- [ ] [Component/page] matches expected layout at [viewport]
- [ ] [Specific UI state] renders correctly

### Integration Checks
- [ ] [Service/API] responds correctly to [input]
- [ ] No regressions in [related area]

---

## Out of Scope

The following are explicitly NOT required for this contract:
- [Item]
- [Item]

---

## Failure Conditions

If any of the following are true, the task is FAILED and must be retried:
- Tests pass only because they were modified
- Stubs or TODOs remain in implemented code
- Contract items are skipped or marked "not applicable" without Director approval

---

## Sign-off

- [ ] All criteria above verified by agent
- [ ] Director reviewed and approved
```

### Step 3: Confirm with Director

Present the contract and ask:
- "Does this capture what done looks like?"
- "Should I add a stop-hook to prevent session termination until this is satisfied?"

### Step 4: Stop-Hook Enforcement (Automatic)

One hook enforces contract completion at session termination — registered globally, no manual setup needed:

**`contract-enforcer.sh`** — fires on every **Stop** (session termination) event:
1. Looks for `TASK_CONTRACT.md` in the cwd or `.agent/contracts/`
2. Counts unchecked `- [ ]` items
3. Blocks session termination (exit 2) if any remain, feeding unchecked items back to Claude
4. Skips enforcement if contract Status is marked COMPLETE or no contract exists

Create the contract file — enforcement activates automatically on session end.

To bypass: set `**Status:** COMPLETE` in the contract header, or delete the file.

## Notes

- One contract per task — don't bundle unrelated deliverables
- Contracts live with the code when possible (in the repo), not just in thoughts/
- Lock tests explicitly — agents will edit tests to make them pass without this rule
- Screenshot verification requires Playwright or similar; skip if not available
