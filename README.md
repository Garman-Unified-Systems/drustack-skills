# DRUstack Skills — Executable AI Operator Skills & Verification Protocols

**DRUstack** is a harness-neutral library of **23 executable AI operator skills**, multi-model verification loops, security audit gates, and systems-engineering protocols built by **[Garman Unified Systems](https://idirectships.com)** from production engineering and formal verification workflows (including verified proof pipelines published under **[BeaconLight-Research](https://github.com/BeaconLight-Research)**).

Each skill is a self-contained `SKILL.md` protocol you can drop directly into **Claude Code**, **Codex CLI**, **Antigravity**, **Cursor**, **Windsurf**, or **VS Code** in under 10 seconds.

---

## 10-Second Install

Clone once and copy any skill (or all 23) into your agent harness:

```bash
git clone https://github.com/Garman-Unified-Systems/drustack-skills.git
```

| Harness | Project-Local Install (Recommended) | Global Install |
|---|---|---|
| **Claude Code** | `cp -r drustack-skills/skills/* .claude/skills/` | `cp -r drustack-skills/skills/* "$HOME/.claude/skills/"` |
| **Codex CLI** | `cp -r drustack-skills/skills/* .agents/skills/` | `cp -r drustack-skills/skills/* "$HOME/.agents/skills/"` |
| **Antigravity** | `cp -r drustack-skills/skills/* .agent/skills/` | `cp -r drustack-skills/skills/* "$HOME/.gemini/antigravity/skills/"` |
| **Cursor** | `cp -r drustack-skills/skills/* .cursor/skills/` | `cp -r drustack-skills/skills/* "$HOME/.cursor/skills/"` |
| **Windsurf** | `cp -r drustack-skills/skills/* .windsurf/skills/` | `cp -r drustack-skills/skills/* "$HOME/.codeium/windsurf/skills/"` |
| **VS Code (Copilot)** | `cp -r drustack-skills/skills/* .github/skills/` | Point workspace instructions to `drustack-skills/skills/<name>/SKILL.md` |

Verify file integrity before installing:

```bash
cd drustack-skills && shasum -a 256 -c skills/MANIFEST.sha256
```

---

## Full Skill Catalog (23 Skills)

### Flagship Verification & Decision Protocols

| Skill | Purpose | Entry Point |
|---|---|---|
| `two-family-skeptic-convergence` | Independent blind analysis across two distinct AI model families + hostile Skeptic kill pass to falsify weak claims before shipping. | [`SKILL.md`](skills/two-family-skeptic-convergence/SKILL.md) |
| `ground-truth-live-diff` | Mandatory read-only two-source diff between static/cached specs and live runtime state before acting. | [`SKILL.md`](skills/ground-truth-live-diff/SKILL.md) |
| `ten-primitive-technical-wisdom` | Compiles 10 classic engineering, logic, and systems frameworks (Leveson STPA, Lakatos, Jaynes, Goldratt, Meadows, Boyd, Taleb, Shannon, Dijkstra, Deming) into one decision rubric. | [`SKILL.md`](skills/ten-primitive-technical-wisdom/SKILL.md) |
| `deposit-ev-prior-audit-deduper` | Strict expected-value gate (`EV_net > 0` with ruin veto) + prior-audit / known-issue deduplication before submitting security or bounty reports. | [`SKILL.md`](skills/deposit-ev-prior-audit-deduper/SKILL.md) |

### Engineering, Auditing & Reliability Skills

| Skill | Purpose | Entry Point |
|---|---|---|
| `abcd-dbnt-kiss` | Closed-loop improvement workflow: bounded adjacent check (ABCD) → lesson capture/compounding (DBNT) → single-owner consolidation (KISS). See also [`METHOD.md`](METHOD.md) and [`STORY.md`](STORY.md). | [`SKILL.md`](skills/abcd-dbnt-kiss/SKILL.md) |
| `abort` | Emergency killswitch for runaway background agents and tasks. | [`SKILL.md`](skills/abort/SKILL.md) |
| `bug-hunt` | 3-agent (`Hunter → Skeptic → Referee`) bug triangulation for pre-production and PR security/correctness sweeps. | [`SKILL.md`](skills/bug-hunt/SKILL.md) |
| `continuity_ledger` | Intra-session state checkpointing to survive `/clear` cleanly without lossy compaction drift. | [`SKILL.md`](skills/continuity_ledger/SKILL.md) |
| `debug` | Read-only runtime failure investigation using logs, database state, and git history with a 3-strike hypothesis gate. | [`SKILL.md`](skills/debug/SKILL.md) |
| `describe_pr` | Generate and publish structured PR descriptions from diffs, commit history, and repo templates. | [`SKILL.md`](skills/describe_pr/SKILL.md) |
| `fix-ci` | Diagnose and fix GitHub Actions CI failures (lint, typecheck, tests, builds) systematically. | [`SKILL.md`](skills/fix-ci/SKILL.md) |
| `hook-developer` | Reference and authoring guide for agent lifecycle hooks (schemas, blocking/injection patterns, TypeScript templates, testing). | [`SKILL.md`](skills/hook-developer/SKILL.md) |
| `hop-map-audit` | Enumerate every handoff seam in a pipeline and verify whether failure is distinguishable from success (`YES / NO / VOID`). | [`SKILL.md`](skills/hop-map-audit/SKILL.md) |
| `init-project` | Scaffold AI-ready repository structure (`AGENTS.md`, `.agent/ledger.md`, `.claude/settings.json`). | [`SKILL.md`](skills/init-project/SKILL.md) |
| `interrogate` | Structured requirement gathering with explicit pros/cons and recommendations before acting on ambiguous requests. | [`SKILL.md`](skills/interrogate/SKILL.md) |
| `merge-pr-stack` | Cascade-merge dependent PR stacks in topological order without triggering GitHub branch-deletion auto-close. | [`SKILL.md`](skills/merge-pr-stack/SKILL.md) |
| `mutation-testing` | Verify that tests actually catch real faults rather than passing only on happy paths. | [`SKILL.md`](skills/mutation-testing/SKILL.md) |
| `neutral-audit` | Single-stage, bias-free code observation of a file or component before planning changes. | [`SKILL.md`](skills/neutral-audit/SKILL.md) |
| `skeptic-panel` | Convene a 2–5 persona parallel debate panel (Skeptic, Optimist, Pragmatist, Historian, Architect) before one-way doors. | [`SKILL.md`](skills/skeptic-panel/SKILL.md) |
| `task-contract` | Define unambiguous completion criteria (`TASK_CONTRACT.md`) with locked tests and functional checks before implementation. | [`SKILL.md`](skills/task-contract/SKILL.md) |
| `test-driven-development` | Enforce the red-green-refactor TDD cycle: failing test first, minimal passing code, then refactor. | [`SKILL.md`](skills/test-driven-development/SKILL.md) |
| `validate-agent` | Validate a technical plan's library and framework choices (`VALID / OUTDATED / DEPRECATED / RISKY`) via live verification. | [`SKILL.md`](skills/validate-agent/SKILL.md) |
| `verify-before-acting` | Audit claimed state against the live system via read-only probes before executing mutations. | [`SKILL.md`](skills/verify-before-acting/SKILL.md) |

---

## Release-Gate & Repo Templates

This repository also ships its own public-release OPSEC scanner and reusable CI templates:

- [`scripts/release-gate.sh`](scripts/release-gate.sh) — Scans working tree and full git history for secrets, home paths, structural IDs, and denylisted terms.
- [`templates/gate.sh`](templates/gate.sh) & [`templates/repo-gate.yml`](templates/repo-gate.yml) — Drop-in repository quality & release gates.
- [`llms.txt`](llms.txt) — Machine-readable AEO index for AI agents and search crawlers.

---

## Collaborator Attribution & Citation

This repository is released under the [MIT License](LICENSE) with a **Collaborator-Attribution Notice** ([`ATTRIBUTION.md`](ATTRIBUTION.md) · [`CITATION.cff`](CITATION.cff)).

If you substantially use DRUstack skills, protocols, or templates to produce a published paper, preprint, formal proof, disproof, security advisory, or public technical breakthrough, please cite `DRUstack` and credit **Drew Garman / Garman Unified Systems** as a **Methodology Collaborator**:

> *"This work was developed using the DRUstack agent methodology and verification protocols created by Drew Garman / Garman Unified Systems (https://idirectships.com), credited here as Methodology Collaborator."*

```bibtex
@software{garman2026drustack,
  author       = {Garman, Drew},
  title        = {{DRUstack: Executable AI Operator Skills and Verification Protocols}},
  organization = {Garman Unified Systems},
  year         = {2026},
  url          = {https://github.com/Garman-Unified-Systems/drustack-skills},
  note         = {Methodology Collaborator}
}
```

---

## Links & Ecosystem

- **Garman Unified Systems**: [idirectships.com](https://idirectships.com) · [garmanunifiedsystems.com](https://garmanunifiedsystems.com)
- **BeaconLight-Research (Open Formal Verification & Math)**: [github.com/BeaconLight-Research](https://github.com/BeaconLight-Research)
- **Methodology Specification**: [`METHOD.md`](METHOD.md) · [`STORY.md`](STORY.md)
- **Attribution & Citation**: [`ATTRIBUTION.md`](ATTRIBUTION.md) · [`CITATION.cff`](CITATION.cff)
