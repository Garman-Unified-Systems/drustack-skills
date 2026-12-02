---
name: hop-map-audit
description: "Given a system or pipeline, enumerate its handoff hops and for each ask: can failure here be distinguished from success without external knowledge? Emits a hop table with YES/NO/VOID discriminability verdict and the smallest fix per NO. Triggers: 'hop map', 'audit the handoffs', 'can this fail silently', 'enumerate the seams'."
argument-hint: "[system name or scope — e.g. 'the message-bus dispatch rail', 'the ticket→issue pipeline']"
allowed-tools: [Read, Bash, Grep]
---

# Hop Map Audit

A **hop** is a seam where one component stops being responsible for something and another starts. Not a layer or a service — the *handoff between* them. A hop is worth naming when it has a failure mode that produces its own distinct wrong answer.

Reference run: 31 hops measured, 20 not distinguishable.

## Why this matters

Every defect in the 26.8.10.1 shift was a hop where failure resembled success. H12 (merge → deploy) had no firing mechanism at all — it was hit five times in one shift. The distribution of NOT-DISTINGUISHABLE hops is the finding; a layer diagram cannot express it.

## The three verdict states

- **YES** — failure is loud and distinct (rc=1 with reason, file missing, SHA mismatch)
- **NO** — failure resembles success (self-reporting exit code, empty set that reads as "nothing to do," delivery that confirms its own success)
- **VOID** — the hop cannot currently be observed at all

## Steps

### Step 1 — Name the scope

If no argument provided, ask: "Which system or pipeline should I map?"

Read or inspect the relevant code, plists, scripts, or architecture docs to understand what components exist. Do NOT proceed with a scope you cannot verify.

### Step 2 — Enumerate the hops

For each seam between components, record:

| field | what to fill in |
|---|---|
| **fires** | what event causes this handoff to happen |
| **drains** | what is on the receiving end, actually consuming it |
| **artifact** | what crosses the seam (file, JSON, exit code, label, webhook) |
| **failure** | what does it look like when THIS hop breaks |

A hop collapses into its parent if it can only fail together with it. The rule keeps this from becoming an org chart.

### Step 3 — Ask the discriminability question for each hop

For each hop: **"Can an observer tell failure from success at this seam, without external knowledge?"**

Patterns that produce NO:
- The component reports on itself (a delivery that logs `sent=true` unconditionally)
- An empty result is indistinguishable from "nothing to do" (filter returns 0; query returns 0)
- The artifact is a certificate the producing side writes (free-text `--verified-by`)
- Exit code 0 regardless of outcome (rc=0 + error text on stdout)
- A label applied without read-back verification

Patterns that produce YES:
- File either exists or does not (SHA comparison, `ls` existence check)
- Explicit claim/lease/ACK with a distinct failure path (rc=1 with reason)
- Separate-source read-back that can return a different value

### Step 4 — Emit the hop table

```
| # | hop | fires | drains | DISTINGUISHABLE? | evidence / basis |
|---|---|---|---|---|---|
| H1 | ... | ... | ... | YES / NO / VOID | ... |
```

Count totals: X hops total, Y NOT DISTINGUISHABLE.

### Step 5 — For each NO, name the smallest fix

Ask exactly one question per NO hop: **"What would make failure here look different from success?"**

Usually small:
- A **third outcome** instead of two (VOID is a reportable state)
- A **count** instead of an exit code (0 items vs error)
- A **read-back** instead of a report (verify the store received the thing, not just that the sender sent it)
- A **separate-source measurement** (SHA both sides, not just the sender's hash)

Emit as a fix row per NO:

```
| H# | current failure shape | smallest fix |
|---|---|---|
```

Order fixes by blast radius, not ease. A missing hop (VOID) is worse than a lying one (NO).

### Step 6 — Report

Lead with: total hops, count per verdict (YES/NO/VOID), and the single worst hop (highest blast radius NO).

State what the map is missing: which subsystems were not touched, whether timing was measured, and that the DISTINGUISHABLE verdicts are themselves claims (each deserves an executed three-arm probe to confirm).

## Known instrument traps

- A component that self-reports success can only ever return YES on its own health — that reading is structurally VOID. Check whether the instrument was ever observed returning the other answer on the real object.
- An empty result from a filter is NOT "nothing to do" unless you can show the filter with a known-matching input returns a result. Verify with a positive control.
- The hop map is built from evidence of one window. Hops that did not break are under-represented. Claim the window, not completeness.

## Receipt-output contract

Deliver:
1. The hop table (all hops in the scope, three-column verdict).
2. The fix table (one row per NO, smallest fix, blast-radius order).
3. A "what this map is missing" paragraph.
4. Total counts (X total / Y YES / Z NO / W VOID).
