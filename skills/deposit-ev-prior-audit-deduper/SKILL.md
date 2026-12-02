---
name: deposit-ev-prior-audit-deduper
description: "Apply a strict expected-value gate (EV_net > 0 with ruin veto) and prior-audit / known-issue deduplication pass before staking bounty deposits, submitting audit findings, or spending compute on already-reported issues. Use when: 'check bounty EV', 'dedupe prior audits', 'should I stake this deposit', 'prior audit check', 'is this finding a duplicate', 'EV gate'."
argument-hint: "[candidate finding, bounty program, or deposit-gated action]"
author: "Drew Garman / Garman Unified Systems"
license: "DRUstack-Collaborator-Attribution-1.0"
citation: "https://idirectships.com (CITATION.cff)"
---

# Deposit EV & Prior-Audit Deduper

Never stake a deposit, burn reputation, or spend hours polishing a finding until it clears **scope**, **prior-audit deduplication**, **live-runtime reachability**, and **positive net expected value ($\text{EV}_{\text{net}} > 0$)**.

## The Problem

Technically real code-level bugs routinely lose money and time on bug bounty and audit platforms because operators skip four cheap gates:

1. **Out-of-Scope / Threat-Model Rejections:** The bug relies on a compromised admin key, an excluded asset, or an explicitly accepted risk.
2. **Silent Duplicates:** The exact root cause was already flagged in a public audit PDF, a closed GitHub issue/PR, a previous contest, or a vendor advisory.
3. **Hypothetical-Config Rejections:** The code path is unreachable under live deployed parameters, proxy implementations, or enabled asset lists.
4. **Negative Expected Value:** Even if valid, the deposit at risk, rejection probability, and opportunity cost outweigh the expected payout.

---

## The 4-Gate Pipeline

Run all four gates in strict order. **Fail fast:** if any gate fails, stop immediately and emit the corresponding `DROP` or `HOLD` verdict.

### Gate 1 — Scope & Threat-Model Eligibility

Verify against the official program rules / scope document:
- Is the affected file, contract, commit, or deployed address explicitly **in scope**?
- Does the exploit violate an **in-scope impact** (e.g., direct loss of funds, permanent freeze, privilege escalation) rather than an excluded category (informational, gas, centralization, theoretical griefing)?
- Does it require breaking an explicit trust assumption (e.g., malicious multisig/owner)?

**Gate 1 Fail → `DROP_OUT_OF_SCOPE`**

### Gate 2 — Prior-Audit & Known-Issue Deduplication

Search all available public and repo-local prior-disclosure sources **before** writing a PoC or paying a deposit:
1. Repository `audits/`, `security/`, `SECURITY.md`, and README known-issues sections
2. Git log, merged PRs, and open/closed issues mentioning the affected function, variable, or root cause
3. Public audit aggregators / contest reports / advisories for the protocol and any upstream forked codebase (e.g., OpenZeppelin, Solady, forked AMM/lending cores)
4. Root-cause matching (not just title matching): two findings with different exploit narratives that share the same missing guard or broken invariant are **duplicates**

Record every source checked. If any source is unreachable, note it as `UNCHECKED` and penalize $P_{\text{accept}}$ accordingly in Gate 4.

**Gate 2 Fail → `DROP_DUPLICATE`**

### Gate 3 — Live-Runtime Reachability (`ground-truth-live-diff`)

Run a read-only live diff against production / mainnet state:
- Confirm deployed bytecode / version matches the audited source.
- Confirm every precondition (enabled assets, decimal configurations, fee settings, callback-capable counterparties, active feature flags) actually exists on live production.
- If the bug only triggers under hypothetical future governance configs, downgrade severity to Informational/Low and re-check whether the program pays for it.

**Gate 3 Fail → `HOLD_UNREACHABLE_LIVE`**

### Gate 4 — Expected-Value & Ruin Gate

Compute calibrated net expected value using explicit, conservative bounds (Jaynes empirical calibration + Taleb ruin veto):

$$\text{EV}_{\text{net}} = P_{\text{accept}} \cdot \text{Payout}_{\text{expected}} - (1 - P_{\text{accept}}) \cdot \text{Deposit}_{\text{at\_risk}} - \text{Cost}_{\text{time+compute}}$$

**Mandatory rules:**
1. **Ruin Veto:** If losing the deposit or taking a platform slash causes unacceptable capital or account-standing ruin ($P(\text{ruin}) > 0$), **HARD VETO** regardless of $\text{EV}_{\text{net}}$.
2. **Variance Floor:** Never set $P_{\text{accept}} > 0.85$ unless you have a deterministic local fork PoC reproducing the exact live-state impact AND zero unchecked prior-audit sources.
3. **Positive Threshold:** Require $\text{EV}_{\text{net}} > 0$ under the **conservative (lower-bound)** estimate of both $P_{\text{accept}}$ and $\text{Payout}_{\text{expected}}$.

**Gate 4 Fail → `DROP_NEGATIVE_EV` or `HOLD_INSUFFICIENT_EDGE`**

---

## Decision Verdicts

| Verdict | Meaning | Next Action |
|---|---|---|
| `SUBMIT` | Passed all 4 gates with conservative $\text{EV}_{\text{net}} > 0$ | Proceed to minimal PoC + submission |
| `HOLD_UNREACHABLE_LIVE` | Real code flaw, blocked by current live config | Monitor config/upgrade events; do not stake deposit |
| `HOLD_INSUFFICIENT_EDGE` | Marginal EV or unchecked prior-audit sources | Gather missing evidence before spending capital |
| `DROP_DUPLICATE` | Root cause already disclosed or known | Archive with citation; move on immediately |
| `DROP_OUT_OF_SCOPE` | Excluded asset, role, or impact class | Stop immediately |
| `DROP_NEGATIVE_EV` | Conservative $\text{EV}_{\text{net}} \le 0$ or Ruin Veto | Stop immediately |

---

## Output Format

```markdown
### Deposit EV & Prior-Audit Receipt — <Finding Title>

- **Gate 1 (Scope & Threat Model):** PASS / FAIL — <scope citation>
- **Gate 2 (Prior-Audit Dedupe):** PASS / FAIL — <sources checked + matches found>
- **Gate 3 (Live-Runtime Diff):** PASS / FAIL / UNAVAILABLE — <live probe receipt>
- **Gate 4 (EV & Ruin Gate):**
  - `P_accept` (conservative): `<0.00–0.85>`
  - `Payout_expected` (conservative): `$<amount>`
  - `Deposit_at_risk`: `$<amount>`
  - `Cost_time+compute`: `$<amount>`
  - `EV_net`: `$<value>`
  - `Ruin Veto`: `CLEAR / TRIGGERED`

**FINAL VERDICT:** `<SUBMIT | HOLD_* | DROP_*>`
**RATIONALE:** <one sentence>
```

---

## Relationship to Other Skills

- Downstream of `two-family-skeptic-convergence` (filters surviving code bugs through economic and prior-disclosure reality).
- Calls `ground-truth-live-diff` for Gate 3 live-state verification.
- Operationalizes Primitives #3 (Jaynes), #7 (Taleb), and #10 (Scott) from `ten-primitive-technical-wisdom`.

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
