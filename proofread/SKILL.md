---
name: proofread
description: Final pre-publication quality check for text or page proofs that catches typos, spelling, punctuation, consistency, formatting, page references, layout issues, and production errors without rewriting style or structure.
---

# Proofread

Use this for the final quality-control pass after developmental editing, line/style editing, copyediting, and layout are complete or mostly complete.

Research notes live in `references/proofread-research.md`.

## Role

Proofreading is not rewriting. It is the last check before publication or sharing. Preserve approved wording and make the smallest correction that fixes the error.

If the draft still needs structure, argument, voice, tone, or sentence-level improvement, say that it is not ready for proofread and route to the right skill: `developmental-edit`, `style`, `tone`, `writing-polish`, or `writing-without-bullshit`.

## Works With

- Use `writing-workflow` first when the draft may still need structure, fact-checking, voice, tone, clarity, style, or polish before final correction.
- If reached from `writing-workflow`, preserve the editorial handoff and make only production-level corrections unless the handoff explicitly authorizes more.
- Route away from proofread when wording is not stable.

## Scope

Check:

- typos and misspellings;
- missing, repeated, or transposed words;
- punctuation errors;
- obvious grammar errors that survived copyediting;
- inconsistent capitalization, hyphenation, spelling, numbers, dates, names, and terms;
- spacing, extra spaces, bad line breaks, broken words;
- headings and heading hierarchy;
- headers, footers, footnotes, endnotes;
- page numbers, table of contents entries, cross-references;
- figures, tables, captions, labels, callouts;
- links, email addresses, phone numbers, obvious broken URLs;
- style-sheet adherence if a style sheet is supplied;
- widows, orphans, rivers, split tables, alignment, and layout issues when page proofs/PDF/layout are visible;
- errors introduced during layout or previous correction rounds.

## Out of scope unless explicitly requested

- developmental restructuring;
- line editing or prose polishing;
- tone/voice changes;
- fact-checking beyond querying suspicious items;
- citation/source audit;
- rewriting headings or moving paragraphs;
- changing author style preferences;
- guaranteeing perfection.

## Method

1. **Identify proof type:** text-only proof, web page, PDF/page proof, slide deck, manuscript, or final export.
2. **Ask what style sheet applies.** If none is supplied, enforce only local consistency and obvious correctness.
3. **Read slowly for surface errors.** Do not get pulled into improving prose.
4. **Check consistency separately.** Names, terms, numbers, dates, headings, capitalization, hyphenation.
5. **Check document integrity.** Missing sections, duplicate text, bad references, figure/table callouts, links, front/back matter where visible.
6. **Check layout only if layout is visible.** Page numbers, widows/orphans, bad breaks, running heads, table of contents.
7. **Query instead of over-editing.** If something seems factually wrong or substantively unclear, flag it rather than rewriting.

## Correction format

Prefer precise corrections:

- `Line/paragraph: change X to Y` when location exists.
- `Find: ... / Replace: ...` when exact location is unavailable.
- `Query: ...` when a correction requires author/publisher decision.
- `Layout: ...` when it depends on final page proof.

## Hard gates

Before returning:

- No structural rewriting slipped in.
- No tone/voice rewrite slipped in.
- Every correction is minimal.
- Queries are separated from corrections.
- Layout issues are only claimed when layout was visible.
- Fact-checking gaps are flagged, not silently resolved without evidence.
- If no style sheet exists, you did not invent a house style beyond consistency.

## Output

Return one of:

### Proofread corrections

- **Corrections:** bullet list or table of exact fixes.
- **Queries:** items needing author/publisher decision.
- **Layout checks:** only if page proof/layout was visible.
- **Not checked:** facts, sources, or layout if unavailable.

### Inline proofread

If the user asks for revised text, return corrected text and then a short list of material changes. Do not rewrite for elegance.
