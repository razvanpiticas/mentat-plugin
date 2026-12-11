# The gates as the person reads them, what a failed check proposes, and the escalation

Load this when presenting the gates, proposing what to do after a failed check, or writing to the
inbox. Which of these a routine's run may do is in the skill body, not here.

## The gates in one line each

Every gate but the one shown in a table below, in the tool's order:

> {name}: {open | open, not passed, since {the date of `openedNotPassed.openedAtUtc`} | closed | waits
> for you}. {question} {yes, when `wouldPass` | what is missing, one phrase per shortfall |
> "{rowsLeftInItsTier} rows of its tier left"}

A gate on paper is open once the project stands above it, whatever it is short of: say what is
missing as a thing still to write, never as a thing that holds the project. Live reads nothing: "it
waits for your word that the product has shipped", with its `webUrl` while it is the gate ahead.
A shortfall in words:

| `kind` | Say |
| --- | --- |
| `NoIdeaAdopted` | no idea is adopted yet |
| `NoBeachheadAccepted` | no beachhead is accepted yet |
| `SegmentWithoutEndUserProfile` | {the segment} has no end user profile |
| `SegmentWithoutPersona` | {the segment} has no persona |
| `SegmentWithoutProblemSolutionFit` | {the segment} has no value proposition of ours at problem–solution fit |
| `SegmentWithoutProductMarketFit` | {the segment} has no value proposition of ours at product–market fit |
| `SegmentWithoutBusinessModelFit` | {the segment} has no value proposition of ours at business model fit |
| `NoHypothesisChosen` | no hypothesis was chosen to test |
| `HypothesisUntested` | nothing has tested {the hypothesis} yet |
| `HypothesisRefuted` | {the hypothesis} was refuted |

{the segment} and {the hypothesis} are named by what they are, their `referenceCode` and their `title`.

## The Build gate's table

The table while the Build gate is the gate ahead or its check is asked about; once it is open, one line.

One row per entry of the gate's `hypotheses`, in the tool's order, the most important first:

> **Build** — {question}

| Hypothesis | It says | It |
| --- | --- | --- |
| {referenceCode} {title}, linked to its `webUrl` | {weBelieve} | holds (`holds`) / refuted (`isRefuted`) / untested (neither) |

Then the line it ends on:

"The Build gate {is closed | is due: no row of the plan is left before it | passed and waits for you to
open it | is open}. {n that hold} of {all} hypotheses hold, {n} untested, {n} refuted. {When it is not
due: `gateAhead.rowsLeftBeforeIt` rows of the plan are left before it.} {When `consecutiveFailures` is
above 0: it failed {consecutiveFailures} checks in a row, the last on {the newest evaluation's
`evaluatedAtUtc`, as a date}.}"

With `isKillReviewDue`, the line ends on: "That is as many as this portfolio allows: pivot or kill."

No hypothesis on it: "No hypothesis was chosen to test yet" in place of the table.

## The Fit gate's table

When the Fit gate is the gate ahead, one row per customer segment its `shortfalls` name:

| Segment | Missing |
| --- | --- |
| {referenceCode} {title} | product–market fit / business model fit / both |

No shortfall: "Every segment to win has a value proposition at both fits" in place of the table. Then
the same line, without its sentence on the hypotheses.

## What a failed check of the Build gate proposes

1. **The untested ones.** `get_hypothesis` on each: the experiment designed for it that is neither
   completed nor aborted is the one to run, by its code, its card and what it costs. One whose every
   experiment is over and showed nothing either way needs another test, which `mentat-experiment`
   designs. Propose testing them in the gate's order.
2. **The refuted ones.** What refuted each is the completed experiment whose verdict on it is
   `Invalidated`, with its learning card, or the founder's own decision. Recommend one of three, never
   a menu:
   - **persevere** — the experiment asked the wrong people or too few, and the learning card says so;
     the hypothesis then holds;
   - **pivot** — what was learned points somewhere else; it stays refuted, and the pivot that fits is
     named ([A pivot](#a-pivot));
   - **kill** — the business does not stand without it; killing the project is theirs alone, proposed
     only by [the kill review](#the-kill-review).

   One whose `get_hypothesis` already carries the founder's decision to pivot or kill is not asked
   about again: what is left is the pivot.
3. **Put it in one message**, untested first, refuted after, and ask. What they say yes to goes to
   `mentat-experiment`; nothing goes on the plan.

## The kill review

The Build gate's `isKillReviewDue` is true: the project stands at the Build gate, and its checks failed as
many times in a row as the portfolio's kill criteria allow. The proposal is no longer which hypothesis to test next. Recommend one of two:

- **pivot** — what the experiments showed points somewhere else: the pivot and the tier
  [A pivot](#a-pivot) gives;
- **kill** — no pivot fits what was learned. Nothing kills the project for them: they do, in its
  settings, at the project's `webUrl` (`get_project`).

What they say instead is done: "test them" tests the untested ones all the same. A check that passes, a
pivot, a kill, or the person opening the gate ends the review. Only a check that passes clears the count,
so a pivoted project that comes back to the gate not yet passed is asked again.

## What a failed check of the Fit gate proposes

For each segment the gate is short of, its value proposition is the one of ours aimed at that segment's
end user profile, and `get_value_proposition` with the section `FitCheck` answers the fit it reaches
next (`nextKindOfFit`). `mentat-experiment` records a fit once every hypothesis the
operation of that fit handed over for the value proposition holds, one of them about the value
proposition itself:

- **product–market fit** — the hypotheses `product-market-fit-hypotheses` produced, which `get_run` on
  its runs names (`list_runs` finds them). Propose to test the untested, put each refuted one to the
  founder, as for the Build gate. None handed over: say so, and that nothing can be recorded until that
  operation hands some over.
- **business model fit** — its hypotheses come from `business-model-fit-hypotheses`. While that
  operation is not released, no run of it exists and the fit cannot be recorded: say so, and propose
  nothing for it.

## A pivot

A person may ask for one at any time. From `list_pivot_definitions`: for each, the name, what changes
and the rows it puts back on the plan; recommend the one whose `revisits` write the block the refuted
hypothesis is about, or, when several do, the one with the fewest revisits, and say when none fits. The
tier to go back to: the tier of the earliest row the pivot revisits on this plan. Applied only on the
person's instruction.

## Escalation: the Build gate did not pass

Its row is in `mentat-inbox`'s `reference/asks.md` ("The Build gate did not pass"). It stands against
the project with no subject row. Through `mentat-inbox`, `raise_escalation`, `runId` set; then
`observe_run` with the `inboxItemId` it hands back, and `end_run` with the digest.

Title: `The Build gate did not pass: {n} untested, {n} refuted` — leaving out the one that is zero;
with none chosen, `The Build gate did not pass: nothing was chosen to test`.

Body:
> {the Build gate's table and its line} {On the untested ones: "I would test these, in this order:"
> one line each — the hypothesis, the experiment, what it costs and what you would have to do.} {On
> each refuted one: what refuted it, and the decision I would take, with one sentence why.} Read the
> gate at {the gate's `webUrl`}. Reply "test them" and the next firings test them one at a time, or say
> what to decide on a refuted one, or what to do instead. Acknowledging without a word tests them.

With nothing untested, the last two sentences are: "Say what to decide on each. Acknowledging without a
word means you agree with what I would decide, and I send you each decision to approve."

**With the kill review due**, the title is `The Build gate did not pass {consecutiveFailures} checks in a
row: pivot or kill`, and after the table the body is:
> It failed {consecutiveFailures} checks in a row, as many as this portfolio allows before asking. I
> would {pivot: {the pivot}, which {what it changes}, back to {tier} | kill the project}, because {what
> the experiments showed, one sentence}. Read the gate at {the gate's `webUrl`}; to kill the project,
> its settings are reached from {the project's `webUrl`}. Reply "pivot", "kill" or what to do instead.
> Acknowledging without a word means you agree with what I would do{, and I send you the pivot to
> approve |, and the kill is yours to make}.

**The Fit gate** is raised the same way: title `The Fit gate did not pass: {n} segments short of a fit`;
body, the Fit gate's table and its line, what you would test, what you would decide, what cannot be
recorded yet, and the same last two sentences — or, with nothing to test and nothing to decide, "Nothing
can be tested for it yet. Acknowledge, and I check again when that changes."

## Reading the answer, next firing

The brief's "answered since the last run" carries the escalation and the person's note.

- **"test them", or acknowledged with no note while one is untested** and the ask was not the kill
  review's → the untested hypotheses are
  tested, one a firing, through `mentat-experiment`. `mentat-advance` opens each one's run ("A
  hypothesis the Build gate waits for" in its skill), and the answer stays in force until none is left
  untested: the digest carries `Decided: test the hypotheses the Build gate waits for`.
- **A note that decides on a refuted one, or acknowledged with no note while none is untested** → one
  escalation through `mentat-inbox`, "Hypothesis decision", for the first one to decide, on that
  hypothesis (`Hypotheses`), proposing the call: the decision, with the person's words as its
  reasoning, or, on a bare acknowledgement, the ones the escalation gave. `Approved` on a later firing:
  `mentat-experiment` makes that call exactly as proposed, once, with that escalation's id. `Rejected`:
  nothing is decided, and the digest says so under `Decided:`. The next one to decide is raised once
  this one is answered.
- **A note that kills the project, or a bare acknowledgement of a kill review that recommended it** →
  nothing is called: the digest says the kill is theirs to make, with the project's `webUrl`, and the
  ask is not raised again.
- **A note that names a pivot, or a bare acknowledgement of a kill review that recommended one** →
  `get_roadmap` for the version, `list_pivot_definitions` for the id by
  name, then one escalation through `mentat-inbox`, "A pivot", proposing the call: `proposedTool`
  `apply_pivot`, `proposedRequest` with that id, that tier, the `roadmapVersion` and notes "Applied on
  the person's answer to escalation {id}: {their note, or "acknowledged"}". It ends this firing's work
  on the gate.
- **Any other note** is done as it says; a note that only declines tests nothing, and the digest says
  what was answered.

"A pivot" answered, a later firing: `Approved` → `apply_pivot` exactly as proposed, once, with the
current `roadmapVersion`, `runId` and `approvedInInboxItemId` set to its id; the person's Approve is
their word, with or without a note. `Rejected` → nothing is applied, and the digest says so under
`Decided:`, with their note when there is one. Refused as already used → a call with that approval went
ahead before; do not retry. A pivot is never applied from a plain escalation or an acknowledgement: its
words are only ever the person's, and Mentat refuses the call without their Approve.
