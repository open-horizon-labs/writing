# Shared Writing Guardrails

Load this when recurring writing rules matter across skills.

## Preserve

- Meaning unless the user asks for substantive editing.
- Voice when a voice source exists.
- Factual uncertainty.
- Claim boundaries.
- Reader-relevant specificity.
- Useful roughness when it carries voice.
- Evidence and source context.
- Distinctive vocabulary, cadence, bluntness, humor, uncertainty, and digressions when they belong to the writer.

## Avoid

- Defensive hedging.
- Formulaic `not this, but that` contrast.
- Anthropomorphizing concepts, abstractions, or artifacts.
- Prestige language.
- Corporate fog.
- Unsupported authority.
- Generic polish that makes every piece sound like the same consultant.
- Proofreading before wording is stable.
- Treating a pattern as proof of AI authorship.
- Forcing every paragraph into the same point-detail-background shape.

## Repair patterns

- Replace defensive hedges with the claim, or preserve real uncertainty with a boundary.
- Replace formulaic contrast with the direct claim unless the contrast corrects a live misconception.
- Test what can have intent—both as subject and as recipient. People assume, decide, ask, tell, trust, and respond to rewards; systems, code, sketches, metrics, and bugs do not. Replace quiet artifact speech/cognition (`the first version assumed`, `the sketch tells me`, `the adapter asks`) and misdirected intent (`reward the bugs`) with the human actor or concrete mechanism (`I assumed`, `the sketch records`, `the adapter polls`, `copy over the bugs`; metrics reward *people* for behaviors, not bugs).
- Cut empty intensifiers and redundant qualifiers: `actually` (unless contrasting a live misconception), `full` (`the full essay` -> `the essay`), `really`, `truly`, `literally`; replace vague scale with evidence or delete it.
- Replace abstract shorthand with the action, object, behavior, or proof it hides.
- Preserve roughness when it carries recognizable voice or necessary stance.

## Anti-slop guardrails

Use these as observable editing patterns, not as an authorship detector.

- **Edit mode:** make the minimum effective edit. Leave strong, distinctive sentences alone, preserve the writer's structure unless it hurts the piece, and check the result against the patterns below before returning it.
- **Detect mode:** quote each observed pattern and give a short repair. Do not rewrite, score, or guess whether AI wrote the draft.
- Remove formulaic binary contrasts, negative listings, throat-clearing openers, faux-insight setups, rhetorical setups, and colon reveals when they delay or inflate the point.
- Replace superficial trailing `-ing` analysis, importance puffery, fake-strong verbs, and weasel attribution with the concrete fact, mechanism, or named source.
- Keep the right noun. Do not synonym-cycle the same actor, tool, or concept to create variety.
- Do not manufacture rhythm with stacked fragments, repeated sentence shapes, fake-profound kickers, recap endings, decorative formatting, or default em dashes.
- Keep a phrase, fragment, aside, or rough edge when it carries real uncertainty, cadence, humor, character, or emphasis. A vocabulary blacklist is not a substitute for judgment; preserve technical terms, quoted language, and words that do actual work.
