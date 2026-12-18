---
name: writing-workflow
description: Route writing work across argument dependency order, tone, style, anti-bullshit, anti-slop pattern audits, polish, proofreading, fact-checking, developmental editing, and executive communication skills.
---

# Writing Workflow

Use this when a writing request could involve multiple passes, when the right writing skill is unclear, or when prior edits are drifting because voice, tone, facts, clarity, style, polish, and AI-shaped pattern cleanup are being handled out of order.

This skill routes work. It is not a super-editor. Do the minimum diagnosis needed to choose the next skill or sequence, preserve constraints in an editorial handoff when chaining skills, then use the focused skill for the actual edit.

## When to Use

- The user asks for a broad edit: `make this better`, `tighten`, `polish`, `review`, `fix this`, `make this sound right`, or similar.
- More than one writing skill could apply.
- A draft needs ordered passes: structure, conceptual sequencing, fact, voice, clarity, tone, style, engagement, proofread.
- A draft sounds generic or AI-shaped and needs either a minimum edit or a pattern audit.
- A technically novel argument may be failing because readers lack a prerequisite concept.
- Prior edits are fighting each other or losing constraints.
- Repeated guardrails need to carry across multiple writing passes.

Do not use when the user explicitly asks for one narrow skill and the stage is obvious, such as `proofread this` or `fact-check this`.

## JIT References

- Load [references/skill-map.md](references/skill-map.md) when choosing which writing skill should lead.
- Load [references/pass-order.md](references/pass-order.md) when sequencing multiple passes.
- Load [references/editorial-handoff.md](references/editorial-handoff.md) when preserving constraints across skills or turns.
- Load [references/shared-guardrails.md](references/shared-guardrails.md) when recurring writing rules matter.

## Core rule

Do not perform later-stage polish before earlier-stage risk is retired:

- factual instability before style;
- structural or conceptual-dependency weakness before line polish;
- missing voice evidence before voice imitation;
- tone mismatch before engagement polish;
- AI-shaped patterns before engagement polish, while preserving real voice and useful roughness;
- proofreading only after wording is stable.

## Process

### Step 1: Diagnose the job

Identify:

1. Artifact type: email, essay, memo, post, manuscript, proof, executive summary, transcript rewrite, or other.
2. Reader: who reads it and what they need next.
3. Desired change: what belief, decision, action, or feeling should change.
4. Stage: early, middle, late, final, or unknown.
5. Highest active risk: structure, conceptual dependency order, fact, voice, clarity, tone, style, engagement, production quality, executive decision fit, or AI-shaped patterning.

When the request is about whether prose reads as AI, distinguish an observable pattern audit from a claim about authorship. Patterns are evidence the writer can inspect; they are not proof that AI wrote the piece.

If the highest active risk is unclear and materially changes the first pass, ask one concise question. Otherwise choose the safest first pass.

### Step 2: Choose the lead skill

Use the skill map. Pick the earliest skill that can retire the highest active risk. Do not start with a later pass because it is easier or more familiar.

Default routing:

- Whole-work problem -> `developmental-edit`
- Novel claim readers cannot accurately paraphrase -> `window-shift`
- Source or factual risk -> `fact-checker`
- Padded, evasive, jargon-heavy, unsupported, generic, or AI-shaped prose -> `writing-without-bullshit`
- Asked whether prose is AI slop, or asked to audit/flag it without rewriting -> `writing-without-bullshit` in detect mode; report named patterns and stop
- Reader felt experience mismatch -> `tone`
- Sentence, diction, paragraph, transition, mechanics problem -> `style`
- Correct and clear but flat -> `writing-polish`
- Final production cleanup -> `proofread`
- CFO or executive decision artifact -> `exec-speak`

### Step 3: Sequence only necessary passes

Use the pass order. Skip any pass that does not change the artifact's risk. Never run every skill by default.

### Step 4: Preserve the handoff

When chaining skills, carry an editorial handoff with:

- reader and purpose;
- desired action or belief change;
- facts, claims, evidence, and uncertainty boundaries;
- voice and tone constraints;
- structure and examples to preserve;
- rules already applied;
- risks remaining;
- recommended next skill and why.

### Step 5: Return routing or execute the requested pass

If the user asks what to do, return the route and rationale. If the user asks for an edit and the route is clear, perform the first necessary pass and include the next-pass recommendation only when useful.

## Hard gates

Before returning:

- The selected first skill matches the highest active risk.
- Later-stage polish has not hidden earlier-stage uncertainty.
- Any chained pass has an editorial handoff.
- Shared guardrails are preserved unless the user explicitly overrides them.
- The recommendation names what to skip as well as what to do.
- An anti-slop edit is proportional to the actual problem and does not flatten voice, cadence, useful fragments, uncertainty, or structure that still works.
- An anti-slop audit names observable patterns with quoted evidence; it does not score the prose or guess its authorship.

## Output

For routing:

```markdown
## Writing Workflow

### Diagnosis
- Artifact:
- Reader:
- Desired change:
- Stage:
- Highest active risk:

### Recommended sequence
1. `[skill]` — [why first]
2. `[skill]` — [why next, if needed]

### Skip
- `[skill]` — [why not needed now]

### Editorial handoff
[Use the handoff fields when chaining.]
```

For an edit: return the edited prose in the lead skill's expected output format, then add only the next-pass note needed to preserve workflow.
