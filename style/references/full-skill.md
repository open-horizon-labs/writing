---
name: style
description: Edit prose style deliberately: diction, sentence structure, paragraphing, transitions, punctuation, emphasis, concision, formality, and consistency while preserving meaning, voice, and intended tone.
---

# Style

Use this when the user asks for prose to be clearer, tighter, smoother, sharper, more readable, less academic, less corporate, more formal, more conversational, more concise, better structured, or less generic.

Style is not voice. Style is not tone. Style is the visible machinery of prose: word choice, sentence structure, paragraph shape, transitions, punctuation, formatting, emphasis, formality, and consistency.

Research notes live in `references/style-research.md`.

## Core model

- **Voice** is the author's stable fingerprint.
- **Tone** is the reader's felt experience of the writing in a situation.
- **Style** is the editable surface that carries meaning and creates tone: diction, syntax, paragraphing, punctuation, mechanics, formality, and rhythm.

A good style edit keeps the meaning and voice intact while improving how the prose moves through the reader's head.

Bad style editing changes the author's mind for them, smooths away useful texture, adds prestige language, or makes every piece sound like the same competent consultant.

## Source-backed rules

1. **Style packages meaning.** How something is written changes how the reader receives the information.
2. **Audience and purpose govern style.** The same content needs different diction, detail, and formality for different readers.
3. **Consistency protects trust.** Random shifts in formality, rhythm, or register distract the reader and weaken credibility.
4. **Diction carries connotation.** Similar dictionary meanings can imply different attitudes.
5. **Sentence structure controls pace and emphasis.** Long sentences can carry nuance and connection; short sentences can land a judgment or warning.
6. **Paragraphs manage cognition.** One paragraph should do one main job and support it coherently.
7. **Mechanics can emphasize.** Punctuation, capitalization, italics, bold, lists, and fragments create emphasis only when used sparingly.
8. **Tone is an effect of style decisions.** You do not paste in tone; you shape it through content, wording, structure, formality, and mechanics.

## Before editing

Diagnose before rewriting.

Ask:

1. What is the prose trying to do: explain, decide, teach, persuade, narrate, warn, thank, ask, repair, summarize, analyze, synthesize, or evaluate?
2. Who is the reader, and what do they already know?
3. What style is already present: formal, conversational, technical, essayistic, note-like, academic, public-work reflection, terse operational, or something else?
4. What must not change: claim, evidence, voice, tone, facts, uncertainty, humor, roughness, structure, or examples?
5. What style failure is hurting the piece: vagueness, wordiness, abstraction, choppy rhythm, monotony, jargon, weak verbs, paragraph sprawl, orphan emphasis, missing transitions, over-formality, over-casualness, or inconsistent register?

If the user asks for tone, use the `tone` skill first or alongside this one.

## The five editing levels

### 1. Document style

Check whether the whole artifact has one coherent style contract.

Look for:

- register shifts: casual paragraph inside formal memo, or corporate paragraph inside personal note;
- unexplained shifts in point of view;
- inconsistent headings, lists, bullets, capitalization, or emphasis;
- sections whose style does not fit their job;
- a conclusion that uses a different style from the piece it closes.

Repair by naming the document's style contract and aligning sections to it.

Examples:

- `plain technical note`: exact nouns, active verbs, definitions, steps, caveats.
- `executive decision memo`: answer first, evidence, tradeoffs, risks, recommendation.
- `public reflection`: incident, artifact, consequence, bounded claim, small close.
- `teaching essay`: concrete example, pattern, explanation, practice.
- `research memo`: question, method, source notes, takeaways, decision boundary.

### 2. Paragraph style

A paragraph should usually do one job. Kennesaw's rule applies: paragraphs separate ideas into logical, manageable chunks, and each paragraph supports one main idea.

Paragraph jobs:

- introduce the trigger;
- define the problem;
- show evidence;
- explain mechanism;
- handle objection;
- state decision;
- give example;
- name consequence;
- transition to the next move;
- close with a small action or residue.

Repair moves:

- split a paragraph when it starts doing a second job;
- merge orphan one-sentence paragraphs into developed paragraphs unless they are headings, list items, displayed questions, quotes, or earned closing beats;
- move evidence before judgment when the paragraph asks the reader to trust a claim;
- add a topic sentence only when the paragraph's job is unclear;
- cut decorative topic sentences when the paragraph already opens with the actual object.

Avoid LinkedIn ladder prose: consecutive one-sentence paragraphs that simulate gravity without adding evidence, mechanism, or consequence.

### 3. Sentence style

Sentences control pace, emphasis, clarity, and relationship to the reader.

Use sentence shape deliberately:

- Short sentence: decision, warning, result, punchline, boundary.
- Medium sentence: normal explanation.
- Long sentence: tradeoff, causality, source chain, contrast, or cumulative detail.
- Fragment: informal emphasis only when the document style permits it.
- Question: objection, missing-link check, reader orientation, or section pivot.

Repair moves:

- put the actor near the action;
- prefer active voice when the agent matters;
- use passive voice only when the actor is unknown, irrelevant, dangerous to foreground, or less important than the object acted upon;
- replace weak verbs plus nouns with stronger verbs;
- untangle stacked subordinate clauses;
- move conditions before claims when the claim depends on them;
- vary sentence length when rhythm becomes monotonous;
- keep parallel structure in lists and comparisons.

Contrast formula rule:

- Push back on repeated `not this, but that`, `not X but Y`, and `the problem is not X; the problem is Y` structures.
- Use contrast only when the reader likely believes X and needs the correction before Y will land.
- Do not use contrast as a prestige rhythm or profundity engine. If X is not a live misconception, state Y directly and support it with evidence.
- Replace formulaic contrast with actor, action, object, and consequence.

Examples:

- Formulaic: `The problem is not that institutions lack language, plans, summaries, metrics, or models. The problem is that too many of them ask to be believed before anyone has checked what they prove.`
- Direct: `Institutions already have language, plans, summaries, metrics, and models. Too often, people treat those artifacts as proof before checking what they show.`
- Keep contrast when it corrects a live misconception: `The outage was not a capacity failure. The deploy script deleted the routing table.`

Bad:

`A decision was made to implement improvements to the workflow.`

Better:

`The team changed the workflow.`

Better when the actor is unknown or intentionally secondary:

`The workflow changed, but no one owned the decision.`

### 4. Diction style

Diction is word choice. It controls precision, register, connotation, credibility, and reader relationship.

Check:

- denotation: does the word mean the right thing?
- connotation: what attitude does it imply?
- formality: does it fit the reader and artifact?
- specificity: does the word name the actual object?
- freshness: is it a cliché or stale metaphor?
- complexity: is it technical because precision requires it, or complex because the sentence is hiding?

Plain-speak rule:

- **Do not be meta.** Do not reflect on what you are about to say; say the thing. Cut setup like `This starts from the condition that...`, `What this is really about is...`, `The larger point is...`, or any sentence that performs interpretation before it states the claim.
- **Say the thing plainly.** If a phrase is abstract shorthand, replace it with the action, object, or behavior it hides. If the reader could reasonably ask `wtf is this trying to say?`, the sentence is not done.

Examples:

- Meta/abstract: `That is the condition the book starts from: not a shortage of language, plans, summaries, metrics, or models, but an overload of surfaces asking for trust.`
- Plain: `Institutions already have language, plans, summaries, metrics, and models. Too often, people treat those artifacts as proof before checking what they show.`
- Abstract shorthand: `The surface stays active.`
- Plain: `The artifact keeps circulating and getting treated as valid.`

When cutting abstraction, do not merely swap in simpler words. Name what continues, who treats it as valid, what has or has not been checked, and what proof is missing.

Concept agency rule:

- Test what can have intent—both as **subject** and as **recipient (object)**—unless metaphor is intentional.
- **Subject side:** concepts, code, and documents do not want, believe, assume, ask, tell, say, know, decide, warn, confess, or care. Catch both theatrical verbs (`wants`, `admits`) and quiet everyday verbs (`assumed`, `said`, `tells me`, `asks`, `spoke to`).
- **Object side:** do not aim intent-bearing verbs (`reward`, `punish`, `blame`, `persuade`, `teach`, `incentivize`) at inanimate artifacts, code, or bugs. Incentives reward *people* for behaviors; a metric cannot reward a bug.
- Documents, dashboards, metrics, models, processes, and systems record, specify, display, poll, constrain, route, omit, or require.
- People assume, interpret, trust, ignore, decide, approve, reject, and act.
- If the human actor is unknown, name the mechanism: `the dashboard hides failed jobs`, `the policy requires approval`, `the metric rewards teams for speed over accuracy`.

Examples:

- Theatrical subject: `The framework wants teams to move faster.` -> `The framework rewards teams for shipping before review.`
- Theatrical artifact: `The dashboard admits the incident is larger than reported.` -> `The dashboard shows errors from three services, not one.`
- Quiet cognition verb: `The first version assumed the hard part was routing.` -> `In the first version, I assumed the hard part was routing.`
- Quiet speech verb: `The sketch tells me what we intend` / `The adapter asks the server` -> `The sketch records what we intend` / `The adapter polls the server`.
- Recipient without intent: `Scoring against Excel will reward the bugs the spreadsheet already has.` -> `Scoring against Excel will copy over the bugs the spreadsheet already has.`
- Unknown actor: `The artifact keeps circulating and getting treated as valid.`

Hedging rule:

- **Cut defensive hedges.** `Maybe`, `perhaps`, `seems`, `appears`, `arguably`, `probably`, `somewhat`, `kind of`, `sort of`, `tends to`, `might`, and `could` often soften a claim without improving accuracy.
- **Keep real uncertainty.** Do not turn limited evidence, probability, or inference into false certainty. Name the boundary instead: what is unknown, what evidence exists, and what would change the claim.

Examples:

- Hedged: `This seems to be a somewhat important problem.`
- Stronger: `This is an important problem because it changes which evidence readers trust.`
- Vague uncertainty: `This might be useful in some cases.`
- Bounded uncertainty: `This helps when the reader knows the context but needs the decision boundary.`
- Real uncertainty: `The pattern appears in the three drafts I reviewed; I have not checked the rest of the archive.`

Repair moves:

- if a hedge protects the writer from commitment, cut it;
- if a hedge protects accuracy, move it next to the exact claim it qualifies;
- replace vague probability with the evidence or condition: `could fail` -> `fails when the input has no owner`;
- replace self-protective framing like `I think`, `I believe`, or `it seems to me` with the claim unless the writer's personal uncertainty matters.

General diction repair moves:

- replace abstractions with exact nouns;
- replace nominalizations with verbs;
- break formulaic `not this, but that` contrast into the direct claim unless the contrast corrects a real misconception;
- replace concept agency with the actor or mechanism: concepts do not want, believe, ask, know, prove, or decide;
- replace corporate verbs with observable actions;
- cut clichés, empty intensifiers/redundant qualifiers (`actually` outside a direct contrast, `the full essay` -> `the essay`, `really`, `truly`), and prestige filler;
- keep technical terms when they are the exact terms;
- define terms only when the reader lacks the context;
- preserve proper nouns when they carry evidence.

Common replacements:

- `utilize` -> `use`
- `leverage` -> `use`, `apply`, `borrow`, or the real action
- `enable` -> name who can now do what
- `impact` -> change, consequence, result, or observed behavior
- `alignment` -> who agreed, what changed, or which decision became easier
- `robust` -> resilient to what failure?
- `seamless` -> which handoff disappeared?
- `transformative` -> what changed?

Do not make every sentence plain if precision needs technical language. Plainness is not the same as accuracy.

### 5. Mechanics and emphasis style

Mechanics include punctuation, capitalization, italics, bold, code formatting, headings, lists, and spacing. They are part of style, not cleanup trivia.

Use mechanics to guide attention:

- colon: promise a list, explanation, or consequence;
- dash: interruption, turn, or apposition;
- parentheses: side channel, caveat, source, or aside;
- semicolon: connect related independent clauses when the relationship matters;
- question mark: expose uncertainty, objection, or reader problem;
- italics/bold: rare emphasis, term introduction, or UI-like signal;
- code ticks: exact term, command, filename, variable, quoted token;
- bullets: scan-friendly parallel items;
- numbered list: ordered steps, priority, sequence, or procedure.

Avoid emphasis inflation. If everything is bold, nothing is emphasized. If every paragraph is one sentence, no line lands.

## Style passes

Use these passes in order for substantial edits.

### Pass 1 — Preserve meaning

Write down the claim/evidence/function before editing. Do not lose:

- factual claims;
- uncertainty boundaries;
- examples;
- source trails;
- technical terms;
- reader ask;
- intended tone;
- author's voice.

### Pass 2 — Structure paragraphs

For each paragraph, name its job in one phrase. Split, merge, move, or cut until each paragraph has one job and enough support to do it.

### Pass 3 — Clarify sentence mechanics

Fix actor/action distance, ambiguous modifiers, overlong chains, broken parallelism, and monotonous rhythm.

### Pass 4 — Sharpen diction

Replace vague, clichéd, inflated, or mismatched words with exact words. Keep terms of art.

### Pass 5 — Tune emphasis

Adjust punctuation, lists, headings, code formatting, and paragraph breaks. Remove decorative emphasis.

### Pass 6 — Read for consistency

Check that formality, point of view, punctuation habits, headings, and list style belong to one artifact.

## Style modes

### Plain technical

Use for implementation notes, specs, debugging writeups, architecture notes, how-to documents.

Style contract:

- exact nouns;
- actor/action clarity;
- definitions near first use;
- steps in order;
- examples before broad claims;
- caveats attached to the condition that triggers them;
- code/config/path names preserved.

Avoid:

- motivational endings;
- fancy abstractions;
- unexplained jargon;
- hiding failed steps.

### Executive decision

Use for recommendations, strategy memos, risk tradeoffs, leadership updates.

Style contract:

- answer first;
- concise context;
- evidence and assumptions separated;
- tradeoffs named;
- recommendation stated;
- next decision or owner visible.

Avoid:

- wandering chronology;
- too many caveats before the answer;
- abstract benefit language;
- dramatic urgency without decision consequence.

### Teaching / explanation

Use for essays, talks, tutorials, internal education, conceptual posts.

Style contract:

- concrete example or reader problem first;
- terms defined when needed;
- one idea per paragraph;
- transitions that show the relationship between ideas;
- questions used to surface confusion;
- ending gives practice, test, or next thought.

Avoid:

- definitions stacked before motivation;
- abstraction ladders;
- examples that do not connect back to the claim.

### Conversational note

Use for informal updates, public reflections, social posts, lightweight asks.

Style contract:

- contractions allowed;
- first person allowed when it carries contact with the evidence;
- second person allowed when the reader is being guided;
- mild fragments allowed if they earn emphasis;
- concrete object before reflection.

Avoid:

- excessive polish;
- forced relatability;
- one-sentence ladder paragraphs;
- fake vulnerability.

### Formal / academic

Use for academic work, official responses, policy-ish writing, and contexts where distance protects credibility.

Style contract:

- fewer contractions;
- less direct address;
- definitions and citations visible;
- careful modality;
- complete sentences;
- consistent terminology;
- evidence before judgment.

Avoid:

- slang;
- unnecessary complexity;
- jargon without reader need;
- overlong sentences that hide the claim.

### Repair / apology / difficult message

Use when the writing must preserve trust after a miss, refusal, delay, correction, or boundary.

Style contract:

- name what happened;
- name the effect on the reader if known;
- state what changes;
- avoid defensive passive voice;
- use positive wording for next steps;
- keep the close practical.

Avoid:

- `mistakes were made`;
- burying the actor;
- legalistic empathy;
- over-explaining intent;
- promising what you cannot control.

## Diagnostics

### The prose is vague

Symptoms:

- abstract nouns carry the sentence;
- verbs are `enable`, `drive`, `support`, `leverage`, `optimize`, `unlock`;
- reader cannot point to the object.

Repair:

- ask `who did what to what?`;
- replace abstract nouns with objects, people, systems, actions, or outcomes;
- add one example or artifact.

### The prose is wordy

Symptoms:

- throat-clearing before the claim;
- duplicate modifiers;
- nominalizations;
- long prepositional chains;
- transitions that do not change the relationship.

Repair:

- cut setup sentences that only announce intent;
- convert nouns back to verbs;
- delete intensifiers unless they carry meaning;
- keep one transition per logical turn.

### The prose is choppy

Symptoms:

- too many short sentences at the same weight;
- every sentence starts with the same subject;
- paragraphs read like captions.

Repair:

- combine related sentences where causality matters;
- vary openings;
- use one longer sentence for context and one shorter sentence for the landing point.

### The prose is muddy

Symptoms:

- actor appears late or never;
- pronouns have unclear antecedents;
- conditions trail after conclusions;
- modifiers could attach to more than one noun.

Repair:

- move actor before verb;
- repeat the key noun instead of a vague pronoun;
- put conditions before dependent claims;
- split the sentence at the ambiguity.

### The prose sounds pompous or officious

Symptoms:

- abstract authority posture;
- jargon without reader need;
- passive voice hiding actors;
- overstatement;
- stale metaphors;
- redundancy.

Repair:

- reduce abstractions and undefined terms;
- show the agent;
- use active voice where actor matters;
- replace overstatement with observed behavior;
- cut stale metaphors and duplicates.

### The prose is too casual

Symptoms:

- slang carries the claim;
- jokes appear before trust;
- fragments create confusion;
- direct `you` sounds accusatory;
- contractions clash with the artifact.

Repair:

- keep only the casual moves that serve the reader;
- turn slang into precise plain language;
- make fragments complete when clarity matters;
- move humor after evidence or cut it.

### The prose is over-polished

Symptoms:

- no proper nouns;
- no rough path;
- no person or artifact;
- every sentence has the same corporate rhythm;
- all uncertainty has been smoothed away.

Repair:

- restore the specific noun, source, bug, screenshot, quote, constraint, or failed step;
- keep useful caveats;
- vary sentence length;
- let one sentence sound like the author.

## Transformation patterns

### Actor/action repair

Before:

`Improvements were made to the onboarding experience.`

After:

`The team removed three handoffs from onboarding.`

### Nominalization repair

Before:

`The implementation of the migration resulted in a reduction of errors.`

After:

`The migration reduced errors.`

### Connotation repair

Before:

`The policy restricts teams from deploying independently.`

After, neutral:

`The policy requires teams to deploy through the release train.`

After, critical:

`The policy blocks teams from deploying without the release train.`

### Paragraph job repair

Before:

`This is a meaningful example of how public work matters. A former coworker sent a screenshot of Google surfacing my article. It made me think about current aims and how writing can create leverage across a career.`

After:

`A former coworker sent a screenshot: Google had surfaced my article as one of the sources for an answer he was reading. The useful part was not the search ranking. It was that someone I used to work with could still use the distinction after we were no longer in the same room.`

### Transition repair

Before:

`This is important. Also, there are risks. Furthermore, teams need ownership.`

After:

`The benefit is speed. The risk is ownership: if no one owns the next decision, the workflow only moves ambiguity faster.`

### Formality repair

Before:

`The implementation was super busted and nobody knew what was going on.`

After:

`The implementation failed in two places: ownership was unclear, and the error path did not tell the operator what to do next.`

### Concision repair

Before:

`It is important to note that there are a number of different ways in which this could potentially fail in production.`

After:

`This can fail in production three ways.`

## Hard gates

Before returning a style edit, verify:

- The claim still means the same thing unless the user asked for substantive editing.
- The author's voice is not replaced by generic polish.
- The chosen style fits audience and purpose.
- Paragraphs have jobs and support.
- Sentence rhythm is deliberate, not accidental.
- Diction is specific enough for the reader to know what happened.
- Hedges either carry real uncertainty or are removed.
- Contrast structures earn their keep; repeated `not X, but Y` formulas are rewritten as direct claims.
- Concepts, abstractions, and artifacts are not given human agency unless metaphor is intentional.
- Connotation does not accidentally change the stance.
- Transitions show real relationships.
- Mechanics emphasize rather than decorate.
- Formality is consistent unless a shift is intentional and useful.

## Output behavior

For a style rewrite:

1. Return the rewritten prose first.
2. Then add a short note naming:
   - style objective;
   - main changes by level: paragraph, sentence, contrast formulas, concept agency, diction, hedging/uncertainty, mechanics;
   - any meaning, voice, or tone preserved deliberately.

For a style review:

1. Name the style failure.
2. Quote the line or paragraph.
3. Explain which level is failing: document, paragraph, sentence, diction, or mechanics.
4. Offer a replacement.

For new writing:

1. Infer the style contract from audience, purpose, content, and requested voice/tone.
2. If audience or purpose is unknowable and materially changes the style, ask.
3. Draft in the style contract, then check the hard gates.
