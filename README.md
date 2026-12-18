# Writing

Agent skills for drafting, revising, and reviewing prose. Install the skills you need, or use `writing-workflow` to decide which editing pass should come first.

## Install

Install all skills for Claude Code globally:

```sh
npx skills add open-horizon-labs/writing --skill '*' --agent claude-code --global -y
```

Install all skills for Claude Code in the current project:

```sh
npx skills add open-horizon-labs/writing --skill '*' --agent claude-code -y --copy
```

List available skills without installing:

```sh
npx skills add open-horizon-labs/writing --list
```

Install a subset:

```sh
npx skills add open-horizon-labs/writing --skill style --skill tone --agent claude-code --global -y
```

## Included skills

### Style, tone, and line-level writing

- `tone` — adjust reader felt experience while preserving voice.
- `style` — edit diction, sentence structure, paragraphing, transitions, punctuation, emphasis, concision, formality, and consistency.
- `writing-polish` — final engagement pass: live start, tension, detail, pacing, strong verbs/nouns, show/tell balance.
- `writing-without-bullshit` — clear, brief, direct, source-honest writing that respects the reader's next move, including a named anti-slop audit that does not guess authorship.

### Executive communication

- `exec-speak` — CFO-facing executive summaries with headline first, quantified business impact, visible trade-offs, risk/control clarity, details in backup, and one focused CTA.

### Editorial workflow

- `writing-workflow` — route multi-pass writing work across structure, conceptual sequencing, fact-checking, anti-bullshit clarity, tone, style, polish, proofreading, and executive communication.
- `developmental-edit` — big-picture manuscript review before line editing: purpose, audience, structure, plot, character, stakes, conflict, pacing, evidence, genre promise, and revision priorities.
- `window-shift` — reorder the conceptual dependencies of technically novel arguments so an audience can represent each claim before evaluating it.
- `proofread` — final pre-publication quality check for typos, punctuation, consistency, page references, layout issues, and production errors without rewriting style or structure.
- `fact-checker` — line-by-line factual verification with claim extraction, source mapping, primary-source preference, status labels, and accuracy reports.

## How skills compose

Use `writing-workflow` when the right pass or sequence is unclear. It preserves an editorial handoff and routes to focused skills instead of turning every skill into a general-purpose editor.

Default order for multi-pass work:

1. `developmental-edit` — whole-work structure, promise, argument, evidence, pacing, or genre risk.
2. `window-shift` — conceptual dependency order for technically novel claims.
3. `fact-checker` — factual, source-dependent, numerical, technical, or public-claim risk.
4. `writing-without-bullshit` — clarity, directness, source honesty, actor/action, and anti-jargon.
5. `tone` — reader felt experience.
6. `style` — sentence, diction, paragraph, transition, mechanics, hedging, contrast, and concept-agency repair.
7. `writing-polish` — engagement, rhythm, tension, concrete detail, and memorability.
8. `proofread` — final production cleanup after wording is stable.

Skip any pass that does not change the artifact's risk.

When a user asks whether prose reads as AI, route to `writing-without-bullshit` in detect mode. Report observable patterns with quoted lines; do not rewrite, score, or claim to identify AI authorship.

## License

[MIT](LICENSE)
