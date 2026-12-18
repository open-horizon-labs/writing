# Writing Pass Order

Load this when sequencing multiple writing passes.

## Default order

1. `developmental-edit` — Is this the right piece?
2. `window-shift` — Can this audience represent the argument, and are its conceptual dependencies in the right order?
3. `fact-checker` — Are the claims supportable?
4. `writing-without-bullshit` — Is the point clear, brief, direct, source-honest, and free of observable AI-shaped patterns?
5. `tone` — Does the reader feel the right thing?
6. `style` — Do sentence, diction, paragraph, transition, and mechanics choices carry the meaning?
7. `writing-polish` — Is it engaging and alive?
8. `proofread` — Is it production-clean?

## Skip rules

Skip any pass that does not change the artifact's risk.

Do not polish around unresolved factual, structural, or voice problems.

Do not proofread until wording is stable.

Do not fact-check purely fictional, poetic, or intentionally invented material unless the user asks for internal continuity or real-world references.

Do not run `exec-speak` unless the artifact is for an executive decision context.

Do not run `window-shift` when readers already have the prerequisite categories, can accurately paraphrase the claim, or are rejecting incentives rather than meaning.

## Common chains

### Foggy memo

`writing-without-bullshit` -> `tone` or `style` -> `proofread`

### Technically novel argument

`developmental-edit` if the target claim is unstable -> `window-shift` -> `fact-checker` if evidence is material -> `style` -> `proofread`

### AI-shaped or generic draft

`writing-without-bullshit` in detect mode if the user wants an audit only; otherwise `writing-without-bullshit` minimum edit -> `tone` or `style` -> `proofread`

### Long essay or manuscript

`developmental-edit` -> `fact-checker` if needed -> `style` -> `writing-polish` -> `proofread`

### Source-heavy public post

`fact-checker` -> `writing-without-bullshit` -> `style` -> `writing-polish` -> `proofread`

### CFO update

`fact-checker` if claims or numbers are material -> `exec-speak` -> `writing-without-bullshit` or `style` -> `proofread`

### Final proof

`proofread` only. If the draft still needs structure, voice, tone, or sentence work, say it is not ready for proofread and route to the right skill.
