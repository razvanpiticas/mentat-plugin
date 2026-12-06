# Hypotheses: writing, scoring, shortlisting, deciding

A hypothesis is a sentence about the business model that an experiment can settle. It lives on one
block, may be about one entry of that block, and carries a polarity and a business concern. The
reference code is `H-<block code>-<n>`, such as `H-CS-002`.

## Write it well

`create_hypothesis` takes `title`, `weBelieve`, `polarity`, `businessConcern` and optionally `aboutEntryId`.

- **A short title**, sent as `title`: a name of a few words, at most 80 characters, on one line,
  never the sentence. Every list, the opened item and the evidence rows show the hypothesis under it.
  A blank, longer or multi-line title is refused. A hypothesis written before titles reads with
  `title: null` and is named by its code until it gets one.
- **One sentence, "We believe that …"**, sent as `weBelieve`.
- **Polarity** — `Positive` or `Negative`.
- **Business concern** — `Desirability`, `Feasibility` or `Viability`. It is a hard filter on which
  method cards can test the hypothesis.

What each of these means, and how a hypothesis is written, is the Hypothesise step the
`mentat-hypothesis` skill fetches; this file says only what the call takes.

Example: on CS, about the pain `CS.PAINS-04`, Desirability, Positive, titled "Hourly designers lose
billable time to tracking": "We believe that freelance designers who bill by the hour lose at least
two billable hours a week to tracking their time by hand."

## Score it and pass the quality checks

`update_hypothesis` applies four groups, each sent whole:

| Group | Arguments | What BusinessIntelligence enforces |
| --- | --- | --- |
| Wording | `title`, `weBelieve`, `polarity`, `businessConcern` | Refused once the hypothesis is scored: rewrite before scoring. |
| Title alone | `title` | Renames the hypothesis at any status, scored and tested included: how a hypothesis with `title: null` gets one. |
| Quality | `isTestable`, `isPrecise`, `isDiscrete` | All three true is what allows scoring. |
| Scores | `importance`, `importanceReason`, `evidence`, `evidenceReason` | All four or none: each score with its reason in one line. Refused while a quality check fails. |

Both run −5 to 5, and the direction of each is fixed by the domain, not chosen by the sender:
`importance` is −5 when the business model barely depends on the sentence and 5 when it rests on
it; `evidence` is **−5 when there is no evidence at all, or what there is points against the
hypothesis**, and **5 when there is strong, recent evidence for it**. A hypothesis nobody has
found anything out about is scored −5 on evidence, never 5. The Hypothesise step says how to judge the two;
this file says only which way the numbers run. A reason says where its number comes from — "three of five interviewees named it unprompted last week", "nothing on the canvas speaks to it" — and `get_hypothesis` answers both reasons beside the scores. Send the groups in one call when you have them
all; the tool applies them in the order above. `get_hypothesis`, `get_block` and `get_experiment` answer
`title` beside `weBelieve`.

## Shortlist a method

`list_experiment_definitions` with the hypothesis's `businessConcern` answers the cards that can
test it, each with its evidence strength, cost, setup time and run time on a 1 to 5 scale;
`get_experiment_definition` shows one whole, `bestFor` among it.
`recommend_experiment_definition` puts a card on the hypothesis's shortlist;
`withdraw_experiment_definition` takes it off. A card whose concerns do not include the
hypothesis's is refused.

Each card carries `publicationState`: `Published`, `ComingSoon`, or `Draft`, which only a platform
administrator is shown. A `ComingSoon` card is listed so the person knows it is coming and is
never recommended or designed against: `get_experiment_definition`,
`recommend_experiment_definition` and `design_experiment` refuse it with a `CONFLICT` saying it is
coming soon, which is never retried. A copy the organisation took carries the state of the card it
copies; a card the organisation wrote is always `Published`. A customer's pairings
(`recommendedPredecessorIds`, `recommendedSuccessorIds`) never name a draft.

## Statuses and the calls that move them

| Status | Reached by |
| --- | --- |
| `Drafted` | `create_hypothesis`; `unpark_hypothesis` |
| `Prioritized` | scoring through `update_hypothesis` |
| `Testing` | `start_experiment` on an experiment that tests it |
| `Validated` / `Invalidated` | completed experiments and the confidence they roll up |
| `Parked` | `park_hypothesis` (refused while an experiment that tests it is running) |
| `Retired` | `retire_hypothesis` with a reason (refused for a hypothesis under test) |

Confidence is computed from the completed experiments that judged the hypothesis `Validated` or
`Invalidated`, over the evidence bundles that bear on it: a weighted average of evidence strength by
data-point count, plus a small bonus per extra experiment, on a 1 to 5 scale. Evidence an experiment
recorded for another of its hypotheses only is not counted. It is never written directly, and a later
score of the hypothesis never overwrites what its experiments showed.

## The decision is the founder's

`decide_hypothesis` records `Persevere`, `Pivot`, `Kill` or `ContinueTesting` with the reasoning, and
is refused until an experiment that tests it has started. It is the person's call across the experiments that ran. Lay out
the learning cards and the confidence, ask, then record what they said — in their words for the
reasoning. `Pivot` or `Kill` sends every goal that rests on the hypothesis to review.
