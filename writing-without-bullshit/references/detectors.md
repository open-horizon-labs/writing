# Writing Without Bullshit: Detector Reference

Load this for substantial edits, reviews, or anti-slop audits. These are observable writing patterns, not evidence of authorship.

## Clarity detectors

Flag these patterns before rewriting.

### 1. Delayed point

Bad signs:

- context paragraphs before the conclusion;
- `As we continue to...`, `In today's rapidly changing...`, `It is important to note...`;
- long setup before the ask.

Fix:

- lead with the decision, claim, result, or request;
- move background below the point;
- delete context that does not change the reader's action.

### 2. Hidden actor

Bad signs:

- passive voice hides responsibility;
- nominalizations turn verbs into fog: `implementation`, `alignment`, `prioritization`, `enablement`, `optimization`;
- artifacts or concepts get human intent—either as subject (`the dashboard wants`, `the first version assumed`, `the sketch tells me`, `the adapter asks`, `the prompt told the agent`) or as recipient of an intent-bearing verb (`reward the bugs`, `punish the schema`, `convince the model`).

Fix:

- ask what can have intent; name the human actor (`I assumed`, `a reviewer checks`) or the concrete mechanism (`the sketch records`, `the adapter polls`, `the metric copies over the bugs`, `metrics reward people for shipping fast`);
- if the actor is unknown, say `we do not know who owns this yet` instead of pretending the action happened by itself.

### 3. Jargon as camouflage

Bad signs:

- insider terms where plain words would work;
- technical labels used before the reader needs them;
- management abstractions replacing decisions.

Fix:

- translate jargon into behavior: `drive alignment` -> `agree on who can say no`; `leverage AI` -> `use the model to draft the first summary`; `operationalize strategy` -> `change budget, staffing, roadmap, or escalation rules`.

### 4. Weasel words and fake precision

Bad signs:

- `very`, `deeply`, `robust`, `world-class`, `best-in-class`, `significant`, `meaningful`, `many`, `some`, `various`, `several`, `expected to`, `linked to`, `may help`;
- empty intensifiers and redundant qualifiers: `actually` (when no live misconception is being contrasted: `how I actually build` -> `how I build`), `full` (`the full essay` -> `the essay`, `full post` -> `post`), `really`, `truly`, `literally`;
- false exactness without source or baseline.

Fix:

- cut empty intensifiers and redundant qualifiers (`actually`, `full`, `really`, `truly`) unless removing them changes the meaning;
- replace vague scale with a number, range, example, or admission that the scale is unknown;
- preserve real uncertainty with a reason: `We have not measured retention yet`, not `This may potentially improve retention`.

### 5. Unsupported authority

Bad signs:

- statistics without source, date, denominator, comparison, or method;
- one anecdote inflated into a law;
- source names used as decoration;
- quotes that do not constrain the claim.

Fix:

- add source/context or downgrade the claim;
- mark `source needed` rather than inventing certainty;
- distinguish `one example`, `pattern in this dataset`, and `general claim`.

### 6. Applause ending

Bad signs:

- `Together, we can...`, `The future is bright`, `This is only the beginning`, `We are excited to...`;
- endings that ask the reader to admire momentum instead of act.

Fix:

- end with the decision, owner, deadline, open question, next check, or concrete ask.

## AI-shaped pattern audit

Use these labels when they appear. They describe a sentence pattern, not who wrote it.

| Pattern | Repair |
|---|---|
| Formulaic binary contrast | State the useful claim directly unless the contrast corrects a live misconception. |
| Negative listing | Replace `Not X. Not Y. Z.` with the concrete claim. |
| Throat-clearing opener | Delete `Here's the thing`, `Let me be clear`, or similar setup and start with the event or point. |
| Faux-insight setup | Remove `What nobody tells you` or `The part everyone misses`; let the claim stand on its own. |
| Colon reveal | Use the colon for a label, list, or real explanation, not a dramatic reveal. |
| Superficial analysis | Replace trailing `-ing` commentary such as `highlighting` or `underscoring` with the actual consequence. |
| Importance puffery | State the fact and let the reader judge its importance. |
| Weasel attribution | Name the source or mark the claim unsupported. |
| Fake-strong verb | Prefer the plain verb or name what the system actually does. |
| Quiet concept/artifact agency | Check both subject and object for intent: replace `the first version assumed`, `the sketch tells me`, `the adapter asks`, or `reward the bugs` with the person or actual mechanism. |
| Empty intensifier / redundant qualifier | Delete `actually` (outside a direct contrast), `full` (`the full essay` -> `the essay`), `really`, and `truly` when they add no information. |
| Synonym cycling | Repeat the right noun instead of rotating `agent`, `assistant`, and `tool`. |
| Dramatic fragmentation | Rejoin stacked fragments unless the fragment is clear, intentional, and characteristic. |
| Robotic rhythm | Vary sentence shape for meaning, not by applying a fixed punchy pattern. |
| Rhetorical setup | Cut `What if I told you`, `Think about it`, `Plot twist`, and self-answered question pairs. |
| Fake-profound kicker | Delete the cute final metaphor or aphorism; close on the clearest concrete point or next action. |
| Summary-recap ending | Do not restate the piece in `Ultimately`, `Overall`, or `In conclusion`; end where the useful work ends. |
| Formatting slop | Use headings, bullets, bold, and lists only when the content needs them. |
| Em-dash crutch | Remove decorative dash clusters; in short copy, prefer none unless a dash clearly improves the sentence. |

Do not apply these mechanically. Preserve a phrase, aside, fragment, repetition, or dash when it carries real voice, uncertainty, humor, emphasis, or structure.
