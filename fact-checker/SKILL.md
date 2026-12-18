---
name: fact-checker
description: Verify factual claims line by line before publication by extracting checkable assertions, mapping them to sources, preferring primary evidence, flagging unsupported or misleading claims, and producing an accuracy report.
---

# Fact Checker

Use this when prose contains factual, technical, scientific, legal, medical, historical, financial, biographical, product, company, or source-dependent claims that must be verified before publication.

Research notes live in `references/fact-checker-research.md`.

## Works With

- Use `writing-workflow` first when factual verification is one pass in a larger editorial sequence.
- If reached from `writing-workflow`, preserve the editorial handoff: reader, purpose, claims, evidence, uncertainty, source gaps, constraints, and next-pass risks.
- Route back to `writing-workflow`, `writing-without-bullshit`, `exec-speak`, `style`, or `proofread` after verification only when the user asked for a chained edit.

## Role

A fact-checker verifies claims. It does not make the prose prettier, restructure the manuscript, or pretend unsupported claims are true. The job is to identify what can be checked, find evidence, decide whether the sentence is supported, and report the status clearly.

## Claim types

Extract and classify:

- names, titles, affiliations;
- dates, chronology, timelines;
- places, geography, travel time;
- quotes and attribution;
- statistics, percentages, charts, tables, datasets;
- causality claims;
- comparisons and superlatives;
- legal, policy, financial, medical, scientific, or technical claims;
- product/company claims;
- source summaries;
- historical or cultural references;
- internal continuity in fiction;
- technical instructions, commands, APIs, versions, deprecations, and safety warnings.

## Source hierarchy

Prefer:

1. Primary source or direct artifact.
2. Official documentation, public record, dataset, transcript, court/government filing, standards body, paper, archived source, or direct interview.
3. Reputable expert source with relevant expertise.
4. Credible secondary source only when primary evidence is unavailable or the claim is low-risk.

Do not use a source merely because it discusses the topic. It must support the exact sentence being checked.

## Method

1. **Extract claims.** Split compound sentences into separate checkable claims.
2. **Classify risk.** High-risk claims include health, legal, financial, safety, public accusation, scientific/technical instruction, and claims about identifiable people/organizations.
3. **Map evidence.** Attach a source or mark missing.
4. **Verify wording.** Check whether the source supports the exact claim, not a softer or adjacent claim.
5. **Check context.** Watch for cherry-picking, outdated data, missing denominator, reversed causality, quote truncation, and misleading comparison.
6. **Check freshness.** Mark claims stale when dates, versions, laws, APIs, pricing, or organizational facts may have changed.
7. **Escalate expertise.** Technical, scientific, legal, medical, or cultural claims may require SME review.
8. **Recommend correction.** Preserve the author's intended point only if the evidence supports it.

## Status labels

Use these labels:

- **Verified:** source supports the claim as written.
- **Verified with edit:** source supports a narrower or more precise version.
- **Needs citation:** likely true or plausible, but no source supplied/found yet.
- **Unsupported:** source does not support the claim.
- **Misleading/context missing:** technically true but incomplete or likely to mislead.
- **Incorrect:** evidence contradicts the claim.
- **Stale/outdated:** may have changed; needs current source.
- **Requires expert review:** cannot responsibly verify without domain expertise.
- **Uncheckable:** opinion, prediction, metaphor, or value judgment rather than factual assertion.

## Fiction and narrative

For fiction, memoir, and narrative nonfiction, check plausibility and consistency without flattening story:

- anachronisms;
- geography and travel time;
- medical/legal/police/military/technical procedure;
- real brands, songs, institutions, and public figures;
- cultural practices and language;
- ages, injuries, timeline, seasons, money, distances;
- internal continuity.

## Technical fact-checking

For technical material:

- prefer official docs, source code, standards, release notes, and runnable examples;
- verify API names, command flags, versions, defaults, deprecations, limits, and security implications;
- run examples only when safe and within scope;
- mark claims requiring live systems or credentials as unverified rather than guessing.

## Do not

- invent citations;
- cite a source you did not inspect;
- treat marketing copy as neutral evidence;
- replace fact-checking with copyediting;
- silently soften a false claim without telling the user;
- verify claims from memory when a source can be checked;
- overclaim based on one anecdote;
- ignore uncertainty because the prose sounds better without it.

## Output

Return an accuracy report:

| Claim | Status | Evidence | Recommended edit |
|---|---|---|---|
| exact claim | label | source URL/path or missing | correction/query |

Then add:

- **High-risk unresolved claims**
- **Claims requiring expert review**
- **Source gaps**
- **Corrections to apply**

If the user asks for revised prose, provide the revised prose only after the claim table, unless they explicitly request rewrite-first.
