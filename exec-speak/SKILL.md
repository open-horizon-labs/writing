---
name: exec-speak
description: Rewrite or draft CFO-facing executive summaries with the headline first, quantified business impact, explicit trade-offs, risk and control clarity, details pushed to backup, and one focused call to action.
---

# Exec Speak

Use this for executive summaries, CFO updates, board-prep blurbs, investment asks, budget/risk memos, project status summaries, and decision notes for a very busy executive who wants the headline first and the details somewhere else.

Research notes live in `references/exec-speak-research.md`.

## Works With

- Use `writing-workflow` first when the artifact may need factual verification, voice preservation, anti-bullshit clarity, tone, style, polish, or proofreading in addition to executive compression.
- If reached from `writing-workflow`, preserve the editorial handoff: reader, purpose, facts, claims, uncertainty, voice, tone, constraints, rules already applied, and next-pass risks.
- Use `fact-checker` before this skill when numbers, claims, dates, sources, or public assertions materially affect the recommendation.

## Operating rule

Lead with the decision-relevant headline. Put the detail in backup. End with one clear ask.

This is not generic executive polish. It is decision compression for a CFO-style reader: clear, concise, quantified, risk-aware, and action-oriented.

## Reader model

Assume the reader:

- is busy;
- skims first;
- wants the answer before the context;
- expects details to exist, but not in the first paragraph;
- cares about cash, margin, revenue, cost, control, risk, timing, and accountability;
- wants to know what changed, why now, what you recommend, what it costs, what could go wrong, and what decision is needed;
- will distrust vague benefits, unquantified urgency, hidden trade-offs, and unfocused asks.

## The required shape

Use this order unless the user supplies a different executive template:

1. **Headline / recommendation:** the answer in one sentence.
2. **Decision ask:** what the CFO should approve, decide, fund, stop, escalate, or guide.
3. **Why now:** what changed and what happens if no decision is made.
4. **Financial / business impact:** the numbers that matter and what they mean.
5. **Trade-offs:** recommended option vs. credible alternatives.
6. **Risks and controls:** key risks, mitigations, assumptions, guardrails.
7. **Next step:** owner, date, decision forum, or requested response.
8. **Backup:** details, analysis, tables, history, methodology, and evidence elsewhere.

## Headline formula

Use one of these:

- `Recommendation: Approve [action] by [date] to deliver/protect [financial or business outcome], with [main risk] managed through [control/mitigation].`
- `Decision needed: [approve/fund/stop/de-scope/escalate] [specific action] because [what changed], with [financial impact] and [primary trade-off].`
- `Headline: [metric moved] because [driver]; recommend [action] to [outcome] by [date].`
- `Bottom line: [answer]. The ask is [specific decision].`

Bad:

```markdown
This memo provides an overview of recent progress and outlines several considerations for leadership alignment.
```

Better:

```markdown
Recommendation: Approve the $450K implementation budget by July 15 to reduce manual invoice review cost by $1.2M annually, with rollout gated on error-rate controls staying below 0.5%.
```

## CFO filters

Before returning, force the draft through these questions:

### 1. What is the decision?

If the reader cannot tell whether they are being asked to approve, fund, stop, choose, escalate, or advise, the summary fails.

### 2. What number matters?

Name the decision metric:

- revenue;
- gross margin;
- EBITDA;
- cash flow;
- burn/runway;
- cost reduction;
- working capital;
- payback;
- ROI/IRR;
- budget variance;
- downside exposure;
- customer retention;
- risk exposure;
- control failure rate;
- cycle time if tied to cost/cash/risk.

If a number is unavailable, say what must be measured and by when.

### 3. What changed?

A CFO summary needs the trigger:

- forecast miss;
- cost overrun;
- new risk;
- deadline;
- vendor change;
- customer impact;
- regulatory/control issue;
- market change;
- implementation blocker;
- opportunity window;
- prior assumption failed.

### 4. What is the trade-off?

Do not present only the preferred option. Name the real choice:

- spend now vs. pay more later;
- speed vs. control;
- margin vs. growth;
- automation vs. judgment;
- build vs. buy;
- scope vs. date;
- short-term cost vs. long-term operating leverage;
- risk reduction vs. opportunity cost.

### 5. What could go wrong?

Name the top risks and controls:

- execution risk;
- adoption risk;
- cash impact;
- margin dilution;
- compliance/control risk;
- vendor lock-in;
- data quality;
- customer disruption;
- staffing dependency;
- timeline slip;
- downside scenario.

### 6. What is the CTA?

Use one focused CTA. Good verbs:

- approve;
- authorize;
- fund;
- decide;
- choose;
- stop;
- de-scope;
- escalate;
- review;
- provide guidance;
- confirm risk appetite;
- assign owner.

Weak CTAs:

- `align on next steps`;
- `continue the conversation`;
- `socialize the approach`;
- `consider the opportunity`;
- `support the initiative`;
- `provide feedback` without naming feedback on what.

## Detail discipline

The CFO expects detail to exist. They do not want all of it in the summary.

Move these to backup:

- full methodology;
- meeting history;
- implementation chronology;
- low-level operational detail;
- exhaustive risk register;
- raw survey results;
- technical architecture;
- vendor comparison tables;
- paragraph-length caveats;
- stakeholder narrative;
- generic strategic background.

Keep these in the summary:

- recommendation;
- ask;
- decision deadline;
- financial impact;
- main driver;
- top 2-3 risks;
- mitigation/control;
- owner;
- next step.

## Style rules

- First sentence must contain the headline or recommendation.
- Use bullets or a compact table for options/risks when it improves scan speed.
- Prefer active verbs and concrete nouns.
- Replace adjectives with numbers or observed facts.
- Cut throat-clearing, background tours, and “this memo will” openings.
- Define acronyms once or avoid them.
- Keep caveats, but attach them to the number or assumption they qualify.
- Do not hide bad news. State variance, miss, delay, risk, or exposure plainly.
- Do not use `transformative`, `strategic alignment`, `seamless`, `robust`, `unlock`, `leverage`, or `stakeholder buy-in` unless the sentence names what changed.

## Common rewrites

### Vague update to decision summary

Before:

```markdown
The team has made strong progress on the automation initiative and is seeking continued support to move forward with the next phase.
```

After:

```markdown
Decision needed: Approve $450K for Phase 2 by July 15 or pause the automation rollout. Phase 1 reduced manual review time by 31%, but Phase 2 is the first point where savings exceed run cost.
```

### Detail-heavy context to CFO headline

Before:

```markdown
Over the last several months, the operations, finance, and product teams have collaborated on a detailed review of the billing workflow, including interviews, system analysis, vendor conversations, and several implementation planning sessions.
```

After:

```markdown
Recommendation: Fund the billing workflow fix now. The current process adds $80K/month in manual review cost and creates a control gap on high-value invoices.
```

### Weak CTA to focused ask

Before:

```markdown
We would like leadership feedback on the proposal and alignment on the path forward.
```

After:

```markdown
Ask: Approve Option B and authorize Finance Ops to sign the vendor SOW by Friday, capped at $450K.
```

## Output behavior

For a rewrite:

1. Return the CFO-facing executive summary first.
2. Add a short note naming what changed: `headline first`, `CTA focused`, `financial impact surfaced`, `trade-off clarified`, `risk/control added`, `details moved to backup`.

For a review:

1. Quote the weak line.
2. Name the failure: `no decision ask`, `buried headline`, `unquantified impact`, `missing risk`, `hidden trade-off`, `generic CTA`, `too much detail`, `CFO metric missing`.
3. Provide a replacement.

For new writing:

Use this template:

```markdown
Recommendation: [Approve/stop/fund/choose] [specific action] by [date] to [financial/business outcome], with [main risk] controlled by [mitigation].

Why now: [trigger and consequence of delay].

Impact: [2-4 bullets with metrics and interpretation].

Trade-off: [recommended option vs. alternatives].

Risks/controls: [top 2-3 risks and mitigations].

Ask: [one focused CTA with owner/date/authority].

Backup available: [where details live].
```

## Hard gates

Before returning:

- First sentence contains the headline/recommendation.
- The ask is explicit and singular or clearly enumerated.
- At least one CFO-relevant metric is present, or the missing metric is named as a gap.
- The summary states why now.
- The trade-off is visible.
- Top risks and mitigations are visible.
- Details are not dumped into the summary.
- The CTA says who should do what by when, or what decision is requested.
