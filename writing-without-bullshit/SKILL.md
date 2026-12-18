---
name: writing-without-bullshit
description: Rewrite or review prose so it is clear, brief, direct, source-honest, and useful to the reader. Use when prose smells corporate, padded, evasive, jargon-heavy, overqualified, passive, unsupported, generic, AI-shaped, or optimized for sounding smart instead of being understood.
---

# Writing Without the Bullshit

Use this when the user asks for writing without bullshit, direct writing, plain language, anti-jargon editing, executive-readable prose, sharper emails/docs/announcements, less AI-sounding prose, or a pass that removes padding, evasiveness, passive responsibility, fake certainty, and unsupported authority.

This skill is inspired by Josh Bernoff's public framing of *Writing Without Bullshit*: good writing is `clear, brief, and not boring`; the iron imperative is to treat the reader's time as more valuable than your own; bullshit includes confusing language, jargon that hides meaning, passive voice that hides responsibility, meaningless qualifiers, opinions presented as facts, statistics without source/context, and tiny evidence inflated into universal pattern.

Do not turn this into a generic style polish pass. The goal is not elegance. The goal is reader value: the reader should know what happened, why it matters, who owns it, what evidence supports it, what decision changes, and what to do next.

AI-shaped patterns are editing evidence, not an authorship detector. Do not guess whether a person used AI. Name what the reader can inspect, then make the smallest useful repair.

## Works With

- Use `writing-workflow` first when anti-bullshit clarity is one pass in a larger editorial sequence.
- If reached from `writing-workflow`, preserve the editorial handoff: reader, purpose, facts, claims, evidence, uncertainty, voice, tone, constraints, rules already applied, and next-pass risks.
- Route to `fact-checker` before rewriting when source-dependent claims cannot be verified from the draft.

## JIT References

- Load [references/detectors.md](references/detectors.md) for substantial edits, reviews, or anti-slop audits.
- Load [references/replacement-dictionary.md](references/replacement-dictionary.md) when jargon or corporate language needs concrete alternatives.

## When to Use

Use for:

- emails, memos, PR descriptions, release notes, strategy notes, executive summaries, docs, manuscript passages, posts, pitches, and prompts;
- text that sounds like corporate fog: `leverage`, `drive alignment`, `unlock`, `empower`, `strategic`, `robust`, `seamless`, `stakeholder-centric`, `operationalize`, `transformative`;
- drafts that hide the actor: `mistakes were made`, `it was decided`, `alignment was achieved`, `risks were surfaced`;
- drafts that hedge without reason: `generally`, `usually`, `very`, `deeply`, `arguably`, `somewhat`, `may help`, `could potentially`;
- drafts that claim too much from weak evidence;
- drafts where the main point appears after throat-clearing;
- drafts that use numbers, sources, or authority without context.
- drafts that use formulaic contrasts, faux-insight setups, synonym cycling, stacked fragments, fake-profound endings, or decorative formatting to sound more substantial than the evidence supports;
- requests to audit whether a draft contains AI-slop patterns without rewriting it.

Do not use when:

- the user wants lyrical voice, legal precision, fiction, poetry, or brand copy where atmosphere is the point;
- technical terms are necessary for the intended expert reader and are already defined;
- uncertainty is real and must remain visible;
- the source/evidence is missing and factual rewriting would require inventing support.

## Core Standard

A bullshit-free piece does five things:

1. **Says the point early.** The reader should not have to mine the text for the conclusion.
2. **Names actors and actions.** People, teams, systems, policies, and incentives do things. Abstract nouns do not.
3. **Uses concrete language.** Replace vague virtue words with observable behavior, decision rules, numbers with context, or examples.
4. **Keeps evidence honest.** Distinguish observed facts, sourced claims, interpretation, examples, assumptions, and recommendations.
5. **Respects the reader's next move.** The ending should tell the reader what changes, what to decide, what to inspect, or what remains unresolved.

For an edit, make the minimum effective change. Preserve distinctive vocabulary, cadence, bluntness, humor, uncertainty, digressions, useful fragments, and structure that still works. Do not make every paragraph equally tidy or replace a strong sentence simply because it is less polished than its neighbors.

## Two jobs

**Edit (default).** Make the minimum effective edit, then return the full draft and a short `What changed` note.

**Detect.** If the user asks whether a draft is AI slop, or asks to audit, scan, or flag it without rewriting, name each observed pattern, quote the line, and give the repair in a few words. Do not rewrite, score, or claim to identify AI authorship. Offer the edit as a separate next step.

Detailed clarity detectors and the anti-slop pattern inventory live in [references/detectors.md](references/detectors.md). Use them as an inventory, not a mechanical rewrite list.

## Rewrite Process

### Step 1: Identify the reader and job

Ask, or infer from the artifact:

- Who is reading?
- What do they need to know or do?
- What decision, belief, or action should change?
- What can they ignore?

If audience/goal are absent and style depends on them, ask one concise question. If the likely reader is obvious, proceed.

### Step 2: Extract the actual claims

Make a scratch list:

- facts observed;
- claims inferred;
- decisions requested;
- evidence available;
- unsupported claims;
- human judgment or source checks needed.

Do not preserve a sentence just because it sounds polished. Preserve meaning, evidence, constraints, necessary tone, and the writer's recognizable texture.

For a substantial edit, note the core point and 3-5 voice signals internally before changing the draft. Keep the note private; use it to prevent generic smoothing.

### Step 3: Front-load the point

Use one of these openers:

- `Decision: ...`
- `Ask: ...`
- `Result: ...`
- `Problem: ...`
- `Recommendation: ...`
- `[Concrete event] happened. Here is what changes.`

Avoid throat-clearing unless context changes the reader's decision.

### Step 4: Replace fog with actors and verbs

Transform:

- `There was a failure to communicate timelines.` -> `Product did not tell Support the launch date.`
- `Alignment was achieved across stakeholders.` -> `Engineering, Support, and Sales agreed that Support can block launch if the migration docs are missing.`
- `The initiative will leverage automation to improve efficiency.` -> `The script will replace the weekly spreadsheet copy/paste step.`

### Step 5: Cut or ground every vague modifier

For each adjective/adverb, ask: does this change the reader's action?

- If no, delete it.
- If yes, make it concrete.

`significant risk` -> `risk that onboarding breaks for existing customers`.

### Step 6: Make evidence visible

For each claim:

- cite the source;
- name the observed artifact;
- give the denominator/baseline/date;
- or downgrade the claim.

Use brackets when evidence is missing:

- `[source needed]`
- `[baseline needed]`
- `[owner needed]`
- `[human judgment]`

Never smooth over missing evidence.

### Step 7: Keep useful structure

Prefer skimmable structure:

- short paragraphs with one job each;
- bullets for parallel items;
- tables only when comparison matters;
- headings that name the point, not the topic.

Do not force every paragraph into the same point-detail-background shape. Keep a detour, fragment, or rough edge when it carries personality or makes the reader understand the point.

Bad heading: `Background`.
Better heading: `The migration broke because Support had no launch date`.

### Step 8: End with the next move

Close with:

- decision requested;
- owner and date;
- unresolved evidence;
- risk accepted;
- stop condition;
- next test;
- what the reader should do now.

The replacement dictionary lives in [references/replacement-dictionary.md](references/replacement-dictionary.md). Use it as a set of defaults, not mandatory substitutions.

## Review Checklist

Before returning, check:

- Is the main point in the first 1-3 sentences?
- Did you cut throat-clearing?
- Did you name actors and actions?
- Did you replace jargon where it hid meaning?
- Did you keep necessary technical terms for expert readers?
- Did you remove unsupported intensifiers and weasel words?
- Did every number have enough source/context to be useful?
- Did you downgrade or mark unsupported claims instead of pretending certainty?
- Did you preserve real uncertainty?
- Did the ending give a next move instead of applause?
- Did the piece get shorter unless missing evidence required visible caveats?
- Did you avoid changing the user's factual claims without evidence?
- Did you inspect the named AI-shaped patterns without treating them as proof of authorship?
- Was the amount of editing proportional to the actual problem?
- Did strong, distinctive sentences, useful roughness, and recognizable cadence survive?
- Did you remove fake-profound or recap endings without replacing them with a new mic-drop line?
- Did formatting and em dashes serve the content rather than decorate it?

## Output Behavior

### For a rewrite

Return:

1. The rewritten prose first.
2. A short `What changed` note with 3-6 bullets naming the main operations: front-loaded point, actors named, jargon cut, passive voice removed, unsupported claim marked, next action clarified.
3. `Needs evidence` only if there are claims that require source, baseline, owner, or human judgment.

### For a review

Return:

```markdown
## Bullshit Review

### Biggest Fix
[One sentence naming the main problem.]

### Line Findings
- `quoted line` — [problem: delayed point / hidden actor / jargon / weasel word / unsupported authority / fake precision / applause ending]. Replacement: [rewrite].

### Rewrite Strategy
[What to change first.]
```

### For an anti-slop audit

Return the named pattern, a quoted line, and a short repair. Stop there unless the user asks for the edit. Do not rewrite, score, or infer AI authorship.

### For new writing

If the user gives audience, purpose, facts, and desired action, draft directly. If not, ask only for the missing item that changes the result. Otherwise infer conservatively and mark assumptions.

## Source Notes

Grounding sources used to create this skill:

- Josh Bernoff, official principles page: `https://bernoff.com/principles`
- Josh Bernoff, official books page/table of contents: `https://bernoff.com/books`
- Josh Bernoff, official Chapter 1 PDF sample: `https://bernoff.com/wp-content/uploads/2023/05/Writing-Without-Bullshit-Chapter-1.pdf`

Keep the skill practical. Do not quote or summarize sources in user prose unless the user asks for a source-grounded discussion of the method.
