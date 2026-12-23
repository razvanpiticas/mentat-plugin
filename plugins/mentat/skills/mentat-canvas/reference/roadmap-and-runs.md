# The roadmap, its rows and the runs of its operations

What the tool schemas cannot say: the exact words each vocabulary accepts, the rules
BusinessIntelligence enforces about the order of a run, and two worked examples. The skill body has the
loop; this file has the detail you need before the first run of a session.

## Tiers

Every row of a plan sits in a tier band, and the project itself stands on one. The nine names are
exact — send the member name, not the label:

| Name | What it is called | What the project is doing there |
| --- | --- | --- |
| `T1` | Ideation | The project's idea, and the market it sits in |
| `T2` | Discovery | Talking to people: segmentation, beachhead, end user, jobs, pains, gains, market size, persona |
| `T3` | Design | Shaping the offer: value proposition, our product, competitive position |
| `T4` | Economics | The money on paper: who pays and decides, revenue, price, cost, what each customer is worth |
| `T5` | Go to market | Channels and customer relationships, and what winning a customer costs |
| `T6` | Validation | The hypotheses and the experiments on every block: the business is tested before it is built |
| `T7` | Build | The first product: what goes in it, specified and built |
| `T8` | Live | The stronger tests on the real product, the fits, the product plan |
| `T9` | Scaling | The next markets, more channels, the way to grow |

To the person, a tier is said by its name, never by its code alone.

## Where the project stands, and its gates

The project stands at the lowest tier from `T1` to `T6` that still holds it — `T6` when none does — and
it moves there on its own as rows finish, and back when a row is sent back to an earlier tier: a tier
with no row is passed over. A tier holds the project while a released row of it is neither finished nor
skipped, or while its first rows are coming soon ([A row that is coming soon](#a-row-that-is-coming-soon)).
The bands are where the rows sit, and a plan may hold rows for tiers the project has not reached.

One gate stands between each tier and the next, eight in all. The first five — Idea, Customer,
Problem–solution fit, Money on paper, Unit economics on paper — open on their own as the project moves
up, and stop nothing. A person opens the other three: the **Build gate**, between `T6` and `T7`, which
passes when every hypothesis chosen to test holds and is due once no tier below the build holds the
project any more; **Live**, between `T7` and `T8`, on the person's word that the product has shipped;
and **Fit**, between `T8` and `T9`, which passes when every segment to win has a value proposition at
product–market fit and at business model fit, and is due once no row of `T8` is left to run. No tool
opens one: the person does, at the gate's `webUrl` (`get_gate_status`), the Build gate and the Fit gate
even when they did not pass. A row of `T7`, `T8` or `T9` above the tier the project stands at is held
until the gates before it are open: it does not start unless a person forces it (`forcePastTheGate`).

`get_roadmap` answers the gate a person opens next (`gateAhead`: its `code`, `name`, `fromTier` and
`toTier`, its `standing` — `Closed` or `AwaitingUnlock` — `isDue` and `rowsLeftBeforeIt`; null once
every gate a person opens is open) and, per tier, its date and how many days it is past it while it
holds a row the project can run (`tiers`). `get_gate_status` answers all eight.

## Tier dates

A tier needs no date. `set_roadmap_tier_date(projectId, roadmapVersion, tier, dueOn, runId)` gives one
the day its work is due by (`dueOn`, yyyy-MM-dd), moves it, or takes it off with `dueOn` null; it
answers the plan in short with the next `roadmapVersion`, as every change to the plan does. A tier
past its date while it holds a row the project can run reads overdue by that many days; a tier whose
rows are all finished or skipped is never overdue, and neither is one that waits for a release.

## Row statuses

`get_roadmap` answers a status on every operation row.

| Status | What it means |
| --- | --- |
| `NotStarted` | No run of this row has ever begun |
| `Running` | A run is open now |
| `Paused` | A run was paused and can be resumed |
| `Validated` | The last run completed with a `Validated` verdict |
| `Invalidated` | The last run completed with an `Invalidated` verdict; the operations it goes back to stand right after it |
| `Completed` | The last run completed on an operation whose validation level is `Hypotheses` or `None`, so the run carries no verdict |
| `Failed` | The last run could not be carried out |
| `Cancelled` | A person stopped the last run and chose not to resume it |
| `Skipped` | The project decided the row does not apply; the reason is on the row |

A skipped row cannot be run. Put it back with `include_roadmap_item` first.

## A row that is coming soon

Every operation row carries `publicationState`, and every operation `list_operation_definitions` answers
carries it too. `Published` is run like any other. `ComingSoon` is shown and is not released: its package,
its definition, a run of it, a customisation of it and appending it are each refused, saying it is coming
soon, and nothing forces past that. A `ComingSoon` operation is never chosen, appended or run; asked
for it, say it is coming soon and stop. A draft is never shown to a customer, and one named by its key is
not found.

A coming soon row holds nothing that is released. The plan's next row is the first released row not done
yet, whatever stands before it: coming soon rows are passed over. Such a row holds the project in its
tier only while no released row comes before it there, so one at the end of a tier holds nothing, and a
tier whose first rows are coming soon holds the project until they are released. `get_roadmap` then names
the row it waits for (`waitsForReleaseRowId`), and the next row, when there is one, is a released row
further down the plan.

## A row a routine repeats

A row that carries `repeatsByRoutine` in `get_roadmap`, such as `environment-scanner`, is released and
never done: the account's routine repeats it. Whatever its status, it is never the next row, holds no
tier and stands in no other row's way. It is run when a person asks for it by name.

## Validation level decides whether a verdict is allowed

Each operation definition carries one, and `get_operation_package` answers it before the run starts.
**Exactly one of the three levels takes a verdict**, and sending one where it does not belong is
refused as firmly as omitting one where it does:

| Validation level | What `end_run` takes on a completed run |
| --- | --- |
| `Checkpoint` | **A verdict is required**: `Validated` or `Invalidated`, judged against what the definition's "validated when" says |
| `Hypotheses` | **Send no verdict.** The run hands what it wrote over to be written as hypotheses and designs no experiment; the verdict lives on the experiment that tests them later (`complete_experiment`), not on the run |
| `None` | **Send no verdict.** The operation produces work rather than a conclusion |

Most operations the method ships are `Checkpoint`, a few are `Hypotheses` and some are `None` — so
most rows take a verdict and a good few do not. Read the level from the package rather than assuming: a verdict on a `Hypotheses` or a `None` operation comes back
"A `<level>` operation carries no verdict on its run. Pass null.", the run stays `Running`, and a
missing verdict on a `Checkpoint` operation comes back "A checkpoint operation ends with a verdict".

`Invalidated` is a real conclusion: the thing the operation set out to establish did not hold.
BusinessIntelligence sends the project back: the operations the ending names, or the first on the
operation's list when it names none, go on the plan right after the row; report them. A run that could
not be carried out — no interviews could be booked, the tool was down — concluded nothing and is
`end_run` with `outcome: "Failed"` and the reason instead, at any level.

## Going back

`get_operation_package` answers `revisits`: the earlier operations this one may send the project back
to, in order. `revisitOperationIds` names the ones to run again, in the order to run them, on
`checkpoint_run` (mid-way, when a step says the work before it no longer holds) or on `end_run`. The
server inserts them right after the run's row, each with the row's tier and marked "Revisit, from
<slug>" (`operation.revisitOfSlug` on the row, in short and whole); every later row moves down.
`get_roadmap` with the run's row's position as `fromPosition` reads them. A revisit off the list is refused — "customer-profile goes back
only to beachhead-selection, end-user-profile or beachhead-tam; persona is not one of them." — and so
is any revisit on a `Validated` ending: "A validated run sends the project back nowhere." A run of a
revisit row is opened with `revisitOfRunId`, the run that sent the project back.

## A step's outcome

`checkpoint_run` takes `stepOutcome` with `completedProcedureId`: one line of at most 160 characters
saying what came of the step it finishes ("Five researched in full; nothing left waiting on a fix."),
kept on the step of the operation's item and shown under it once the step is done (the step's
work item answers it as `step.stepOutcome`). Sent with no `completedProcedureId`, blank, over 160 characters or over one line,
it is refused; so is one on a run worked under no item. The item's `statusHistory` says, on each
spell the server moved the item into, why (`serverMoveReason`: "run again", "step 3 asks you",
"Validated", a failed run's reason); null where a person or an agent moved it.

## An operation's own In short

`checkpoint_run` and `end_run` take `inShortReadings`: one to four boxes of what the operation found,
each `{ label, value, note?, isWarning? }` — a label of at most 40 characters, a value of at most
60, a note of at most 160, each on one line, each label once; `isWarning` true on a box that says
something still waits that should not ("Founder checks" / "None run yet"), drawn in the warning ink,
false when left out. The latest set sent replaces the set the
operation's item holds, whole; left out, the set is kept. The operation's item answers it as
`inShortReadings`, empty until a run writes one, when the item's page shows general readings.
Refused on a run that is not an attempt at a row of the plan ("… has no In short of its own"),
and on a run worked under no item; four readings or more, or a label twice, are refused before
anything is sent.

## The founder's answers

Each step the package lists carries `founderInputNeeded` — `None`, `Always`, or `WhenInstructionsSay`,
when its instructions say when — `founderInputPurpose`, why it asks, written for the agent, and
`founderQuestion`, the question in the founder's own words, second person, which is what the agent
asks and what the step shows under "It asked you" (null on a step that asks nothing, and on one
whose founder-facing words were never written: ask in the purpose's words then). `get_procedure`
answers both. The answer goes on the step's checkpoint as `founderAnswer`. An `Always` step checkpointed without one is
refused with its question: "Step choose-how-the-persona-is-made asks the founder: … Send their answer as founderAnswer." A
step that asks nothing refuses an answer. An unattended run raises the question with the person instead:
`raise_escalation` with the step's `procedureId` and an `answerHint` — one line of at most 160
characters saying what a good answer holds, shown in the empty answer field; refused on a verdict
proposal and on a message — pauses the run, the person's answer becomes the step's
answer on the run, `get_run` shows it under the step, and the run that resumes carries it, so the step
is checkpointed without `founderAnswer`.

## The hand-over of a `Hypotheses` operation

The checkpoint of a `Hypotheses` operation's last own step answers the hand-over: "Hypothesise now",
the "validated when" sentence, the operation's instruction, and its test orders — each `Open` with the
entries to write hypotheses about, or waiting for an earlier order to hold. A line hands over the first
entries of a kind by rank (`EntryKind`), the entries of a kind the run chose (`ChosenEntries`), or the
value proposition. The step that chooses sends them on its `checkpoint_run` as `chosenHypotheses`, each
`entryId` with the hypothesis sentence as signed off; the hand-over carries that sentence on the entry as
`signedOffSentence`, and an order whose lines pick nothing holds at once. Every checkpoint that sends
`chosenHypotheses` sends the whole set: an entry left out is no longer chosen, one sent again takes its new
sentence. An entry no line hands over (a job, a pain, another value proposition) is refused by name. An order opens once every
entry of the orders before it has a validated hypothesis; `get_run` on the run answers the hand-over as
the canvas stands. An operation that names no hand-over lines answers "Hypothesise now" and the
"validated when" sentence with no test order: its hypotheses are the ones that sentence depends on,
about the entries the run wrote. The one step every `Hypotheses` operation shares, Hypothesise, is
not among the operation's own steps: the package lists it in `sharedSteps` with the `procedureId` its
checkpoint names, and a run of any other level refuses it. A `Hypotheses` operation writes its
hypotheses and designs no experiment: the mapping operation, `hypotheses-mapping-and-experiments-design`,
maps every hypothesis on one map and designs the experiments from it.

## Prerequisites

An operation may wait on others, `Mandatory` or `Recommended`. `get_roadmap` and
`get_operation_package` answer each prerequisite with a state: whether it has run on this plan.
`start_run` refuses when a mandatory one has not. The refusal names them.

That refusal is not an error to work around. Report which operations it names and ask whether to run
them first or to start anyway; `forcePastPrerequisites: true` is recorded on the run for whoever reads
it later, which is why it is never yours to set. A row of `T7`, `T8` or `T9` is refused the same way
while a gate before it is closed, naming the first closed one and where it stands;
`forcePastTheGate: true` starts it anyway, recorded on the run as started while its gate was closed, and
is a person's too.

## The work item a run moves

Every operation row worked has its item on the board, of type `Operation`, and every experiment its
item of type `Experiment`. The server writes them and moves them with their runs: `start_run` on a row
answers the row's item, its id and code, and writes a sub-item per step; a checkpoint closes the step's
sub-item; a step's question or a verdict proposal waiting for the person shows the item `Blocked` or in
review; the ending puts it in `Done`. Nobody moves such an item by hand, and no run is opened on it as a
task. A person or an agent may add a task under it — create_work_item with `parentOperationId` the
row, even before it is started — and comment on it.

## Goals to review

A goal may rest on entries and hypotheses (link_to_goal with `relation: "RestsOn"`). An entry the
goal's target is reached through — revenue through the price — is drawn with the figure the target
uses of it: `figure: { magnitude: 39, unit: "USD a month", meaning: "the launch price" }`. The number is
above zero; the unit is the goal's own, character for character, the period with it; `meaning` names
which figure it is, the launch price or the founding price, as the founder says the target is reached.
A figure is refused on `ServedBy`, on a hypothesis, on a goal with no target and in any other unit.
list_goals answers it as the entry's `figureUsed` under `restsOn`, and `worksOutTo` what the target
works out to beside each beachhead TAM the goal rests on: "Works out to 129 customers at $39 a month ·
0.5% of the beachhead". No figure, no target or no market: no line. A link drawn without its figure is
taken off with unlink_from_goal and drawn again with it.

When a step rewrites an entry or a hypothesis a goal rests on, its `checkpoint_run` answers that goal under `goalsToReview`, with the entry and
the operation as the reason, and the goal is marked to review. A write that moves a figure there
sends `whatChanged: { from: "1,330 developers", to: "25,000" }`, each one line: the reason reads
"… changed: 1,330 developers became 25,000." and the row under Rests on "Changed on 31 Oct: it was 1,330
developers." Nothing changes on the goal: a
change to it is a decision a person accepts (propose_goal_change, through `mentat-agent` or the operation that hit it), or the person says it stands.

## The checkpoint payload

`checkpoint_run` and `observe_run` take an optional `payload`: any JSON object. The
service stores it as sent and never reads it. Use it for what has no column — the interview's question
list, the search terms that worked, a count. Keep it small and keep it the same shape across a run, so
the person reading the run's events can follow it.

`writtenEntryIds` and `producedHypothesisIds` are not free-form: send the ids `add_entry` and
`create_hypothesis` answered, so the run points at the rows it actually produced. Send empty lists
rather than omitting them when a checkpoint produced none.

## A worked run, on an operation that takes no verdict

The plan's row `customer-profile` is `NotStarted` at `T2`, and the project stands at `T2`.

1. `get_operation_package(projectId, operationId)` → the definition with **validation level
   `Hypotheses`**, five own steps (`map-jobs`, `map-pains`, `map-gains`, `check-one-kind-of-people`,
   `rank-jobs-pains-and-gains`), target slots on `CS` (`CS.JOBS`, `CS.PAINS`, `CS.GAINS`, `CS.PROFILE`, `CS`),
   its revisits `beachhead-selection`, `end-user-profile`, `beachhead-tam`, its hand-over and the one
   shared step, Hypothesise, one mandatory prerequisite `beachhead-tam` in state `Met`, no resumable run. It is the
   package in short: the steps by code without their instructions, and the description in one part
   (`descriptionParts: 1`); a description in two parts has its second read with `descriptionPart: 2`.
2. The description's "Read first:" reads: `get_customer_segment` on the beachhead `CS-08` — its end
   user profile `CS.PROFILE-02` — and on the shortlisted segment it was split from; `get_ideation`.
3. `start_run(projectId, operationId, forcePastPrerequisites: false)` → a run, status `Running`, with
   the same package in short beside it, and the row's work item.
4. `get_procedure(code: "map-jobs", runId)` → `procedure.instructions`, `instructionsPart: 1`,
   `instructionsParts: 1`; a step in two parts is read whole with `part: 2` before it is done.
   Do `map-jobs`: `add_entry` with the `CS.JOBS` kind for each job, `ownerId` the profile's
   id. `checkpoint_run(runId, completedProcedureId: <the id of map-jobs>, writtenEntryIds:
   [those ids], producedHypothesisIds: [], note: "Four jobs from the five transcripts.",
   stepOutcome: "Four jobs; getting to the gym before work is the one all five named.")`.
5. Do `map-pains` from five interviews. `observe_run(runId, payload: {
   "interviews": 5 }, note: "Two people said the opposite of the third.")`, then `add_entry` with the
   `CS.PAINS` kind inside the profile and `checkpoint_run(runId, completedProcedureId: <the id of
   map-pains>, …)`.
6. Do `map-gains` the same way; `check-one-kind-of-people` and `rank-jobs-pains-and-gains` correct the
   profile and rank the items with `rerank_entries`. The checkpoint of `rank-jobs-pains-and-gains` answers the hand-over: "Hypothesise now", order 1 open with
   the top job `CS.JOBS-03`, order 2 waiting for order 1.
7. `mentat-hypothesis` writes the hypothesis about `CS.JOBS-03`; `checkpoint_run` on the Hypothesise
   step, its `procedureId` from `sharedSteps`, with the hypothesis's id in `producedHypothesisIds`.
8. `end_run(runId, outcome: "Completed", summary: "Five interviews with gym-goers. …")` — **no
   `verdict`**. The level is `Hypotheses`, so the run only records what was written; whether the top
   job holds is settled later by an experiment, and sending a verdict here is refused.
9. Report the row's new status — `Completed` — the reference codes the entries answered, the
   hypothesis, and the order still waiting.

On a `Checkpoint` row the same loop ends differently: `persona` is one, so its last call is
`end_run(runId, outcome: "Completed", verdict: "Validated", summary: "…")`, judged against its "validated
when" sentence, and `"Invalidated"` there sends the project back to `customer-profile`, the first on its
list.

## A worked resume

A run was paused mid-way yesterday.

1. `get_roadmap(projectId)` → the row's status is `Paused`; `get_roadmap(projectId, itemId)` reads the row
   whole, and its `latestRun` names the run.
2. `get_run(projectId, runId)` → the run, and in its attempt the steps already checkpointed, the
   founder's answers and what they wrote.
3. `get_operation_package(projectId, operationId)` → the same package, with `resumableRun` naming that
   run.
4. `start_run(projectId, operationId, forcePastPrerequisites: false, resumedFromRunId:
   runId)` → a new run that continues the old one.
5. Carry on from the first procedure the old run did **not** checkpoint. Do not repeat the ones it did;
   repeating a write is how a canvas ends up with duplicate entries.

## Moves

A move is an adopted idea given a place in the plan. Only an idea a person has adopted
(`resolve_idea` with `Adopted`) may become one, and adopting is their decision rather than yours. A
move has no run and no verdict: it is work to do. `remove_roadmap_move` takes the row off the plan and
leaves the idea on the canvas.
