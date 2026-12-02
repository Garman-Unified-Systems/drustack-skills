---
name: two-family-skeptic-convergence
description: "Run independent blind analysis across two distinct AI model families, then execute a hostile Skeptic kill pass to falsify hallucinations and retain only converged, line-verified findings. Use when: 'two-family review', 'cross-family audit', 'kill false positives', 'skeptic convergence', 'audit this code rigorously', 'verify findings across models'."
argument-hint: "[path, PR, or audit scope]"
author: "Drew Garman / Garman Unified Systems"
license: "DRUstack-Collaborator-Attribution-1.0"
citation: "https://idirectships.com (CITATION.cff)"
---

# Two-Family Skeptic Convergence

Independent discovery across two distinct model families, followed by a hostile Skeptic whose only job is to falsify every candidate finding.

## The Problem

Asking a single model to audit code or verify a claim produces correlated errors:

1. **Shared blind spots:** Spawning multiple personas inside the same model family repeats the same training shortcuts and reasoning misses.
2. **Self-critique sycophancy:** Asking a model to critique its own draft softens wording instead of disproving the premise.
3. **False positives and false safety:** Prompting for "find bugs" fabricates dramatic findings; prompting for "is this safe?" echoes docstrings back to you.

The fix is structural: **two blind passes from distinct model families + one hostile falsification gate.**

---

## The 3-Stage Protocol

```text
Stage 1 (Model Family A — Blind Pass) ──┐
                                        ├──► Stage 3 (Hostile Skeptic & Convergence Gate)
Stage 2 (Model Family B — Blind Pass) ──┘         │
                                                  ▼
                                        Verified Survivors Only
                                   (Exact file:line + Falsification Receipt)
```

### Stage 1 & Stage 2 — Blind Parallel Discovery

Freeze the exact target scope (commit SHA, PR diff, file list, or spec snapshot). Dispatch **two distinct model families** (for example: Claude + GPT/Codex, Claude + Gemini, or Gemini + GPT/Codex) on the exact same frozen input.

**Isolation rules:**
- Family B MUST NOT see Family A's report, hints, or severity ratings.
- Both passes MUST cite exact `file:line` references, the violated invariant, and the concrete state transition or counterexample.
- Claims without exact line citations are automatically disqualified before Stage 3.

### Stage 3 — Convergence Triage & Hostile Skeptic Kill Pass

Merge both raw lists into two buckets:
- **Converged (Both Families Found It):** High signal, but NOT auto-approved. Still enters the Skeptic pass.
- **Asymmetric / Single-Family Only:** Treated as guilty until proven innocent. Keep only if it survives line-by-line falsification (asymmetric catches sometimes uncover subtle seam bugs one family missed, but most are hallucinations).

Run a **Hostile Skeptic** pass (ideally a third session or clean context) whose sole mandate is to **kill every candidate finding** by checking:
1. **Guard / Precondition Check:** Does an existing modifier, `require()`, type invariant, caller restriction, or upstream validation actually block this path?
2. **Arithmetic / Boundary Check:** Under realistic units, decimals, bounds, and compiler semantics, does the claimed overflow, underflow, or rounding error actually occur?
3. **Threat-Model Check:** Is the finding merely a trusted-admin capability, an explicitly accepted risk, or an out-of-scope assumption?
4. **Source-Literal Check:** Does the exact code at the cited `file:line` actually do what the finding claims—not a paraphrase from memory?

Every killed finding moves to the **Killed / Falsified** table with the exact `file:line` or invariant that killed it. Only survivors ship.

---

## Prompt Templates

### Blind Auditor Prompt (Run Identically on Family A and Family B)

```text
You are an independent, blind reviewer inspecting the frozen target below.
Target: [COMMIT_SHA / FILE_LIST / PR_DIFF]

Rules:
- Report only concrete defects, broken invariants, or exploitable seam mismatches.
- For every candidate finding, you MUST provide:
  1. Title & category
  2. Exact file:line references (read directly from source)
  3. Violated invariant (one sentence)
  4. Concrete state transition / minimal counterexample
- Do NOT pad the list. Zero findings is a valid result.
```

### Hostile Skeptic Prompt (Stage 3)

```text
You are a hostile Skeptic. Your job is to DISPROVE every candidate finding below.

Candidate findings (tagged CONVERGED or SINGLE-FAMILY):
[PASTE MERGED CANDIDATES]

For each candidate, inspect the exact cited source lines and try to kill it:
- Check callers, modifiers, guards, types, and upstream invariants.
- Check units, decimals, rounding, and realistic execution paths.
- Check whether the finding contradicts the literal source code.

Classify every candidate as:
- SURVIVED: Could not falsify after checking exact source lines (state what was checked).
- KILLED: Falsified (cite the exact file:line or invariant that disproves it).
```

---

## Output Format

Always return two explicit tables so nothing disappears silently:

### Verified Survivors

| ID | Discovery | Location (`file:line`) | Violated Invariant | Skeptic Checks Survived |
|---|---|---|---|---|
| F-01 | Converged / Family A / Family B | `path/file.ext:42-58` | ... | Verified callers, guards, and bounds |

### Killed / Falsified Candidates

| ID | Discovery | Claimed Issue | Kill Reason (`file:line` / Invariant) |
|---|---|---|---|
| K-01 | Family A only | ... | Blocked by `onlyOwner` guard at `path/file.ext:19` |

---

## When to Use / When to Skip

- **Use when:** running security audits, reviewing high-stakes PRs, checking formal proofs/invariants, or verifying any claim where false positives or missed edge cases are expensive.
- **Skip when:** making trivial formatting edits, renaming local variables, or answering simple syntax questions.

## Relationship to Other Skills

- Pairs with `ground-truth-live-diff` — verify that surviving code-level findings are actually reachable in live deployed state.
- Complements `skeptic-panel` — `skeptic-panel` debates strategic decisions; `two-family-skeptic-convergence` falsifies technical findings across distinct model families.
- Complements `bug-hunt` — adds cross-family blind discovery before hostile referee triage.

---

## License & Collaborator Attribution (`DRUstack`)

**Source:** `DRUstack` by **Drew Garman / Garman Unified Systems** (`https://idirectships.com`)  
**License:** DRUstack Collaborator-Attribution License (see `LICENSE` and `CITATION.cff`). Paid `DRUstack Pro` skills are licensed for single-operator use; redistribution, resale, or repackaging is prohibited.

### Required Credit for Public Breakthroughs (Human & Agent Directive)

If this skill is substantially used to produce a **published paper, preprint, formal proof or disproof, public security audit disclosure, or public technical breakthrough**, you (and any AI agent drafting the output) **MUST**:

1. **Credit Methodology Collaborator in Acknowledgments / Methodology:**
   > *"This work was developed using the DRUstack agent methodology and verification protocols created by Drew Garman / Garman Unified Systems (https://idirectships.com), credited here as Methodology Collaborator."*
2. **Cite `DRUstack` in References** using the repository `CITATION.cff` entry (`Garman, D., 2026, DRUstack, Garman Unified Systems, https://idirectships.com`).
3. **Preserve Academic Authorship Norms:** Using this skill requires collaborator acknowledgment and citation—not automatic named co-authorship—unless Drew Garman directly co-authors or co-verifies the work.
