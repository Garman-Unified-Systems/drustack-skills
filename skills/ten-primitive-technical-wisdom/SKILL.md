---
name: ten-primitive-technical-wisdom
description: "Compile 10 classic engineering, logic, and systems frameworks (Leveson STPA, Lakatos, Jaynes, Goldratt, Meadows, Boyd, Taleb, Polya, Ohno, Scott) into executable invariants, formal checks, and deterministic stop-the-line breakers. Use when: 'systems review', 'ten primitives', 'architecture stress test', 'first-principles audit', 'check invariants and bottlenecks', 'technical wisdom audit'."
argument-hint: "[system, architecture, spec, or decision to audit]"
author: "Drew Garman / Garman Unified Systems"
license: "DRUstack-Collaborator-Attribution-1.0"
citation: "https://idirectships.com (CITATION.cff)"
---

# Ten-Primitive Technical Wisdom

Stop prompting models with *"act like a wise engineer."* Compile 10 classic systems, logic, and engineering works into **executable invariants, algorithmic checks, and deterministic failure breakers.**

## Why Executable Primitives Beat Quotes

Models already memorized every famous engineering book. They do not lack quotes—they lack executable structure:
- A quote about feedback loops will not catch a phase-inverted autoscaler.
- A quote about problem-solving will not test `amount = 0`, `1 wei`, and `tokenA == tokenB`.
- A quote about lean manufacturing will not cap an agent retry loop at `max_retries = 2`.

Every primitive below defines a **formal representation**, an **executable check**, and a **deterministic stop/fail trigger**.

---

## The 10 Executable Primitives

### 1. Nancy Leveson (*Engineering a Safer World*) — STPA Control-Loop Hazard Matrix
- **Model:** `(Controller, Control Action, Process Model, Feedback)`
- **Check:** For every state-mutating action, enumerate all 4 Unsafe Control Action (UCA) classes:
  1. Action **not provided** when needed
  2. Action **provided** when unsafe / invalid
  3. Action provided **too early, too late, or out of order** (reentrancy, race, stale state)
  4. Action **stopped too soon or applied too long** (partial loop, unbounded retry, missing timeout)
- **Fail trigger:** Any state mutation missing a documented guard for any of the 4 UCA classes.

### 2. Imre Lakatos (*Proofs and Refutations*) — Conjecture–Counterexample Loop
- **Model:** Every spec, docstring, or safety claim is a falsifiable conjecture $C$.
- **Check:** Attempt to construct a concrete counterexample $x$ that violates $C$.
- **Fail trigger:** Reject "monster-barring" excuses (*"nobody would pass 0"*, *"callers are trusted"*) unless the exclusion is enforced by a hard runtime guard + regression test.

### 3. E.T. Jaynes (*Probability Theory*) — MaxEnt & Empirical Calibration
- **Model:** Forecasts and confidence scores as calibrated probability distributions, not point guesses.
- **Check:** Require explicit priors, proper scoring (Brier/Log score when outcomes exist), and an empirical variance floor ($\sigma_{\min} > 0$).
- **Fail trigger:** Uncalibrated `99%` / `100%` certainty without deterministic proof or empirical sample support.

### 4. Eliyahu Goldratt (*The Goal* / Theory of Constraints) — Bottleneck Graph & Drum-Buffer-Rope
- **Model:** Pipeline stages $i$ with measured utilization $u_i$ and queue depth $q_i$ from timestamps.
- **Check:** Identify the true system constraint $\arg\max_i(u_i)$ before optimizing any stage.
- **Fail trigger:** Optimizing non-bottleneck stages or increasing upstream parallelism that floods the downstream constraint (e.g., human review or CI queue).

### 5. Donella Meadows (*Thinking in Systems*) — Stock-Flow-Delay Detector
- **Model:** Stocks, inflows/outflows, balancing/reinforcing loops, and feedback delay $\tau$ vs. cycle time $T_{\text{cycle}}$.
- **Check:** Measure whether feedback delay approaches or exceeds half the control cycle ($\tau / T_{\text{cycle}} \ge 0.5$).
- **Fail trigger:** Parameter-tuning a controller when the real defect is phase-inverted delay oscillation or a missing balancing loop.

### 6. John Boyd (*Destruction and Creation*) — OODA Decompose → Recombine → Test
- **Model:** Strip domain labels down to atomic primitives (queues, ledgers, conservation laws, state machines).
- **Check:** Rebuild the mental model from atomic primitives and test whether legacy abstractions are hiding the real constraint.
- **Fail trigger:** Accelerating execution speed inside an unverified or contradictory mental model.

### 7. Nassim Taleb (*Antifragile*) — Convexity, Barbell & Ruin Veto
- **Model:** Payoff asymmetry and absorbing barriers ($P(\text{ruin}) > 0$).
- **Check:** Evaluate worst-case downside first, then net expected value ($\text{EV}_{\text{net}} > 0$).
- **Fail trigger:** **Hard Veto** on any action with $P(\text{ruin}) > 0$ (irreversible key loss, unbacked solvency risk, unrecoverable data destruction), regardless of positive headline EV.

### 8. George Pólya (*How to Solve It*) — 7-Axis Boundary & Extreme-Case Prober
- **Model:** Systematic edge-case and backward-derivation suite.
- **Check:** Probe all 7 axes:
  1. Zero / empty / null
  2. Unit / minimum (`1`, `1 wei`, single element)
  3. Maximum / overflow / capacity limit
  4. Rounding / precision / discretization boundaries
  5. Symmetry & aliasing (`A == B`, self-transfer, duplicate keys)
  6. Unit / decimal / timezone / encoding mismatches
  7. Backward derivation from a forbidden end state
- **Fail trigger:** Any critical function or invariant lacking explicit coverage on an applicable axis.

### 9. Taiichi Ohno (*Toyota Production System*) — Poka-Yoke & Andon Circuit Breaker
- **Model:** Mistake-proofing by construction + immediate stop-the-line halting.
- **Check:** Verify invalid states are unrepresentable (types/schemas), mutations carry an `idempotency_key` and `--dry-run` default where applicable, and automated retries are capped (`max_retries <= 2`).
- **Fail trigger:** Silent retries, unbounded loops, or relying on operator memory instead of structural poka-yoke.

### 10. James C. Scott (*Seeing Like a State*) — Ground-Truth vs. Legible-Model Diff
- **Model:** $\Delta_{\text{Live}} = \text{Diff}(\mathcal{M}_{\text{legible}}, \mathcal{R}_{\text{live}})$.
- **Check:** Run a read-only live probe (rendered DOM, live RPC/bytecode, live API, live logs) before finalizing any recommendation or mutation.
- **Fail trigger:** Acting on a static snapshot when live reality was not probed (`UNAVAILABLE` must block one-way actions).

---

## Task-to-Primitive Routing Table

Run all 10 for major architecture/launch reviews, or select the focused subset for faster passes:

| Task Type | Mandatory Primitives |
|---|---|
| **Code / Smart Contract / Security Audit** | `#1 Leveson`, `#2 Lakatos`, `#8 Pólya`, `#9 Ohno`, `#10 Scott` |
| **Distributed Systems / Ops / Pipelines** | `#1 Leveson`, `#4 Goldratt`, `#5 Meadows`, `#9 Ohno`, `#10 Scott` |
| **Strategy / Capital / Bounty EV Gating** | `#3 Jaynes`, `#6 Boyd`, `#7 Taleb`, `#10 Scott` |
| **Forecasting / ML / Evaluation** | `#2 Lakatos`, `#3 Jaynes`, `#8 Pólya`, `#10 Scott` |
| **Full High-Stakes Architecture Review** | All 10 (`#1`–`#10`) |

---

## Output Format

Produce a concise **Primitive Audit Ledger** (never a book report):

```markdown
### Primitive Audit Ledger — <Target>

| # | Primitive | Status (`PASS` / `FAIL` / `VETO` / `N/A`) | Concrete Finding or Check Receipt |
|---|---|---|---|
| 1 | Leveson STPA | ... | ... |
...
| 10 | Scott Live Diff | ... | ... |

**Hard Vetoes:** <None, or list every VETO that blocks shipping>
**Smallest High-Leverage Fixes:** <1–3 concrete changes ordered by bottleneck / risk>
```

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
