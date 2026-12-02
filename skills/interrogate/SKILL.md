---
name: interrogate
description: "Structured requirement gathering via AskUserQuestion before acting on ambiguous requests. Use when: 'help me figure out what I need', 'I'm not sure what I want', 'what are my options', 'help me think through this'. Max 3-4 questions with options — do not interrogate when 70%+ confident."
allowed-tools: [AskUserQuestion]
---

# /interrogate - Structured Requirement Gathering

Use this skill when a request is ambiguous and needs clarification before acting.

## When to Use

- Request has multiple valid interpretations
- Missing critical details (scope, constraints, preferences)
- User says "help me with X" without specifics
- Before starting work that would be hard to undo

## When NOT to Use

- You're 70%+ confident in the interpretation
- Request is simple and unambiguous
- User has already provided detailed requirements
- Following up on a plan that was already approved

## Question Selection Protocol

### GATE 0 — FORK TEST (pre-filter, applied to every candidate question)

Before formulating any question for the Director, name the two (or more) branches
its answer selects between. If you cannot name two branches where different answers
lead to different fleet actions → the question is NOT a decision question.
Do one of:
- Convert it to a status note (emit it as context, not a question).
- Drop it entirely if it adds no information.
- Reframe it until a real fork appears.

Test: "If every possible answer leads to the same next action, don't ask."
(Fitzpatrick's Mom Test filter; EVPI in agent systems: ask only when information
has expected value — i.e., when some answer changes the path.)

### GATE 1 — ALTITUDE ROUTING (ask Director only what Director can answer)

Before presenting any question to the Director, ask:
"Is this specification/taste/prioritization/go-no-go — or is it a parameter a
specialist lens or the agent itself can resolve?"

- If a specialist lens (security, operations, architecture, research, product, etc.) has the domain
  expertise → route to that lens and report the conclusion. Do NOT interrupt the Director.
- If the agent can resolve it by inspection, reasoning, or known doctrine → resolve it,
  cite the lens/rule used, and proceed. Do NOT interrupt the Director.
- Only true specification uncertainty, taste calls, final go/no-go, and priority forks
  between competing goals reach the Director.

Rationale: interrupting the Director with agent-resolvable questions wastes decision-appetite
and trains the fleet to be dependent. Reserve the Director's attention for what only the
Director can decide.

---

## Interrogation Framework

### 1. Scope Questions
- What's the desired end state?
- What's explicitly out of scope?
- What's the timeline/urgency?

### 2. Constraint Questions
- Any existing patterns to follow?
- Technology/tool restrictions?
- Performance/security requirements?

### 3. Preference Questions
- Preferred approach (A vs B)?
- Level of abstraction?
- Testing requirements?

## Output Format — structured clarity memo (not a prose dump / serial popups)

Interrogation IS a "clarity needed" moment: build ONE compact clarity memo instead
of dumping walls of prose or firing serial popups. Frame the context first, then
present 3–4 questions where each option carries **genuine pros/cons + a
recommendation** (a bare option list is the forbidden degraded mode). Wait for the
operator's answers and proceed from the resolved choices.

Use your harness's structured question tool (`AskUserQuestion`) or this inline format:

```
I need to clarify a few things before proceeding:

1. **Scope**: [Question about boundaries]
   - Option A: ...
   - Option B: ...

2. **Approach**: [Question about how]
   - Option A: ...
   - Option B: ...

3. **Constraints**: [Question about limits]
   - Option A: ...
   - Option B: ...
```

## Example

**User**: "Help me improve the API"

**Interrogation**:
```
Before I improve the API, I need to understand:

1. **Which aspect?**
   - Performance (response times, caching)
   - Error handling (better messages, recovery)
   - Documentation (OpenAPI spec, examples)
   - Security (auth, rate limiting)

2. **Scope?**
   - Single endpoint that's problematic
   - All endpoints systematically
   - Just the patterns, you implement

3. **Constraints?**
   - Must maintain backward compatibility
   - Can introduce breaking changes with versioning
   - Greenfield redesign OK
```

## Anti-Patterns

- Asking too many questions (max 3-4)
- Open-ended questions without options
- Asking about things you could infer from context
- Interrogating when action is clearly preferred

## Recording the Decision

After interrogation, log the decision to the continuity ledger:

```bash
LEDGER="$HOME/.claude/ledgers/CONTINUITY_CLAUDE-$(date +%Y%m%d).md"
echo "DECISION: [Topic] — chose [option] because [rationale]" >> "$LEDGER"
```
