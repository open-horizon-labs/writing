---
name: window-shift
description: Reorder technically novel arguments by mapping their conceptual dependencies and bridging from an audience's current mental model to a target proposition. Use when readers cannot accurately represent a sound idea, terminology arrives before its need, a conclusion depends on unfamiliar categories, or the same technical claim needs audience-specific sequencing without dilution.
---

# Window Shift

Operate on the dependency graph of an argument, not primarily its wording. Reduce conceptual distance without making the proposition more conventional, vague, or agreeable.

## Core rule

Do not lead with the furthest conclusion. Begin from a premise already inside the audience's model, expose a concrete inadequacy in that model, introduce the smallest distinction that resolves it, and repeat until the target claim follows.

Aim for **adjacent inevitability**: establish premises from which the target becomes difficult to avoid. Preserve the idea; move its entry point.

## Diagnose before editing

Infer from the artifact and context before asking the user. Identify:

1. Audience and the concepts they use comfortably.
2. Their likely model of the system or problem.
3. The exact target proposition and whether it is bounded enough to support.
4. The prerequisite claims needed to represent that proposition.
5. The first edge in that dependency chain the audience cannot cross.
6. The nearest accepted concept and a concrete failure that creates demand for the missing distinction.
7. The evidence needed after each new category becomes legible.

Use accurate paraphrase as the gate. If the audience cannot restate the claim without mapping it onto a different category, treat the problem as comprehension or category formation before disagreement.

Classify the situation:

- **Inside the window:** the audience already has the categories and prerequisites. Explain normally; say window shifting is unnecessary.
- **At the edge:** the audience has most prerequisites. Supply one or two bridges.
- **Outside the window:** the proposition is not yet representable. Establish prerequisite distinctions before arguing for it.
- **Category failure:** the audience translates the proposition into a familiar but wrong category. State the operational contrast that breaks the mapping.
- **Incentive rejection:** the audience can paraphrase the idea but resists its cost, authority, ownership, status, risk, timing, workflow, or commitments. Stop window shifting and name the incentive conflict.

Also stop when the target itself contains unsupported jumps. Better sequencing cannot repair an overbroad claim.

## Build the claim ladder

Construct the shortest dependency path:

1. **Familiar premise:** use accepted vocabulary and concerns.
2. **Observed failure:** show a failure the current model cannot adequately explain or prevent.
3. **Missing distinction:** introduce one new distinction that resolves that failure.
4. **Operational consequence:** show what someone would do differently if the distinction were real.
5. **Minimal example:** expected behavior -> failure -> naive fix -> lost knowledge -> repaired model.
6. **Evidence:** present evidence only after the reader understands what it evidences.
7. **Term:** name the concept after the category exists.
8. **Next adjacent claim:** repeat only if the target still needs another bridge.
9. **Target proposition:** state the full claim without dilution.

One new distinction per step is usually enough. Each rung must be both:

- acceptable or evaluable from the prior rung; and
- necessary for the next rung.

Remove a rung if the audience already accepts it. Add one if a transition smuggles in a new ontology, causal claim, or scope expansion.

## Choose audience-specific bridges

Do not equate sophistication with abstraction. Start from what this audience already needs:

- Platform engineer: reproducibility, provenance, versioning, rollback, configuration drift.
- CTO: operating risk, lifecycle, leverage, institutional knowledge, ownership.
- Product leader: repeated failure patterns, user intent, adaptability, exception cost.
- ML/AI researcher: counterexamples, representation, hypothesis refinement, evaluation, policy improvement.
- Enterprise architect: interfaces, controls, dependency boundaries, auditability, change propagation.
- Agent developer: tool permissions, context assembly, traces, deterministic inputs, regression behavior.

## Audit terminology

Classify every specialized term as:

- already inside audience vocabulary;
- understandable by a bounded analogy;
- requires definition now;
- premature; or
- likely to trigger a wrong category.

Delay premature terms. For wrong-category terms, contrast operations: `not merely X; Y changes Z`. Never rely on stacked new labels to explain each other.

Use bridge analogies only to map one relevant dimension. State where each analogy stops. An analogy reduces category distance; it does not replace the concept.

## Detect sequencing failures

- **Ontology dump:** identify the first necessary distinction; defer the rest.
- **Naming before need:** establish the phenomenon, then name it.
- **Conclusion first:** reconstruct prerequisites from the target backward.
- **Evidence without category:** define the measured phenomenon before showing benchmarks or demos.
- **Familiar-word trap:** expose the operational difference hidden by terms such as `memory`, `agent`, `workflow`, `test`, `spec`, `eval`, or `context`.
- **Analogy as identity:** mark the exact boundary where the analogy fails.
- **Excessive abstraction:** insert one concrete failure, its consequence, and the repaired model.
- **Premature universality:** demonstrate a local mechanism before generalizing.
- **Incentive mistaken for comprehension:** stop explaining once the audience can accurately paraphrase the claim.

Distinguish the operations: translation changes vocabulary, sequencing changes dependency order, reframing changes the entry concern, simplification removes detail, and dilution weakens the claim. Prefer translation and sequencing; reframe only when the audience's accepted concern is genuinely relevant. Never flatten a novel claim into a familiar but false analogy. Terminology should compress understanding, not substitute for it.

## Operations

### Analyze

Return the target claim, audience model, classification, first discontinuity, premature or misleading terms, missing prerequisites, recommended entry point, and claim ladder. State explicitly when the problem is incentives, unsupported scope, or already inside the window.

### Rewrite

Reorder the artifact around the claim ladder. Preserve the target claim and technical precision. Change phrasing only where needed to make each dependency legible. Do not merely make the prose friendlier.

### Outline

Return the nine-stage claim ladder, omitting stages the audience does not need.

### Compress

Return four parts: inside-window premise, adjacent claim, bridge example, target proposition.

### Audience variants

Keep the target proposition fixed. Change the entry premise, failure, vocabulary, and evidence sequence for each audience. Note any audience for whom the target requires different evidence, not just a different bridge.

## Canonical example

Avoid opening with:

> Fenced writes use monotonically increasing lease tokens to enforce write ownership across worker failover.

This introduces several new terms before the reader knows how two workers might end up writing to the same record.

Instead sequence the dependencies:

> A worker claims a job. If it pauses for too long, its claim expires and another worker takes over. The first worker may wake up and try to save a result without realizing it lost the job. Give each claim a higher number than the last and have the store record the new number when the job changes hands. Each worker includes its claim number when it saves. The store rejects any write with an older number. That claim number is a fencing token.

The reader sees why an expiring claim is not enough before learning the name of the mechanism that rejects the old worker's write.

## Hard gates

Before returning:

- Verify that the audience can plausibly paraphrase each rung before encountering the next.
- Verify that the rewrite changes dependency order, not only tone or diction.
- Verify that evidence follows the category it supports.
- Verify that terminology arrives after need and preserves technical content.
- Verify that no bridge analogy silently becomes the target's identity.
- Distinguish comprehension failure from substantive disagreement and incentive rejection.
- Say when window shifting is unnecessary or cannot rescue the underlying claim.
