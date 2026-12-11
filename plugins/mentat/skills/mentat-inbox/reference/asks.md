# The asks a run raises under the unattended rule

Each is one escalation, raised by the skill that is at the point, with `runId`, followed by
pause_run in that skill — except a step's question to the founder, which carries the step's
`procedureId`, and a verdict proposal, which carries `proposedVerdict`: each of those two pauses the
run itself. A goal to review and a gate that did not pass pause nothing. The body's last sentence is always
the proposed answer.

Where the proposed answer is one of the person's own calls — the rows below marked **call** — the
escalation also carries that call in `proposedTool` and `proposedRequest`; Mentat writes it under the
body, and the person answers it with Approve or Reject. Approved, the next firing makes exactly that
call, once, with `approvedInInboxItemId`; Rejected, it is never made and the digest says so under
`Decided:` (`SKILL.md`, "Reading the answer").

| Ask | Raised by | Subject | Body, in this order | Proposed answer |
| --- | --- | --- | --- | --- |
| A step that asks the founder | `mentat-operation`, at a step whose founder input applies, before the step is done | none: the step, by its `procedureId` | the step's question whole; where the run stands, by code; the ways to answer the step's instructions give | the way the instructions recommend for this project, in one sentence; the person writes their own answer |
| Checkpoint verdict | `mentat-operation`, after the last step of a Checkpoint operation, sent with `proposedVerdict`; the raise pauses the run and shows the row's item in review | the run (`Runs`) | the operation by slug; what the procedures wrote, by code; what `validatedWhen` says; how the written rows meet it or do not; on the mapping operation, each experiment waiting for the person to start it, with its cost and its `webUrl`, the link that opens it | `Validated` or `Invalidated`, one sentence why |
| A goal to review | `mentat-operation`, after a checkpoint answered the goal under goals to review, or after the mapping operation's `design-the-experiments` handed back an experiment that serves no goal; the run goes on, unpaused | the goal (`Goals`); for an experiment, the goal the objective would go under | the entry the step rewrote, before and after, or the experiment and the hypotheses it tests; what the goal's target rests on and its latest reading; the change you would propose | keep the goal as it is, change a figure from what it was to what it becomes, or add an objective — one sentence why |
| A start that spends, or needs the person's hands | `mentat-experiment`, before start_experiment; never for the mapping operation's experiments, which its verdict proposal names | the experiment (`Experiments`) | the hypothesis by code; the card; the test card as designed; the cost and what it buys; what the person has to do themselves | "start it", or "do not, because …"; **call** start_experiment |
| Hypothesis decision | `mentat-experiment`, after complete_experiment; `mentat-gate-check`, on the firing that finds the answer deciding a refuted hypothesis on "The Build gate did not pass" | the hypothesis (`Hypotheses`) | the learning card; the evidence strength; the judged criteria; the person's note, verbatim, when there is one | one of Persevere, Pivot, Kill, ContinueTesting, with the reasoning; **call** decide_hypothesis |
| The Build gate did not pass, or the Fit gate | `mentat-gate-check`, after the check it recorded failed; the run is not paused, and whoever owns it ends it — the gate check its own run, `mentat-agent` the Heartbeat firing's | the project (no subject) | the hypotheses the gate reads, each holding, untested or refuted — on the Fit gate, the segments short of a fit; on the untested ones, the experiment that tests each and what it costs; on each refuted one, what refuted it and the decision you would take; the gate's `webUrl`. With the Build gate's kill review due: how many checks failed in a row, the pivot or the kill you would choose and why, and the project's `webUrl` | "test them"; with none untested, the decision you would take on each refuted one; with the kill review due, the pivot, or the kill, which is the person's alone to make. A note that decides on a refuted one is raised back as "Hypothesis decision", and one that names a pivot as "A pivot" below, never acted on from this row; a person may also apply a pivot themselves, which is never your call |
| A pivot | `mentat-gate-check`, on the firing that finds a note naming a pivot on "The Build gate did not pass" | the project (no subject) | the person's note, verbatim; the pivot, what it changes and the rows it puts back (list_pivot_definitions); the tier it goes back to | "apply <pivot> to <tier>"; **call** apply_pivot, with the note as its notes. Applied only when the person presses Approve |
| A decision of the business | any skill | the row it concerns, when there is one | what was decided, why, what it cuts across (`list_decisions` first) | the decision as one sentence; **call** record_decision |
| A missing key, tool or access | any skill | the row it concerns, when there is one | what the procedure needed; what was tried; what the run can do without it | "skip this procedure", or "wait for the key" |
| A prerequisite refusal | `mentat-operation`, on start_run | the roadmap row (`RoadmapItems`) | the operations that have not run, by slug; what forcing past them would mean | "run <them> first", or "force past" |
| A row past a closed gate | `mentat-operation`, on start_run of a row in `T7`, `T8` or `T9` above the tier the project stands at | the roadmap row (`RoadmapItems`) | the refusal, naming the first closed gate before the row and where it stands, with that gate's `webUrl`, where the person opens it; what forcing the start would mean | "finish what the gate waits for", or "force the start" |
| Set the mission | `mentat-advance` | the project (no subject) | the project has no mission, and every step is anchored on one | "<what it counts> <target> by <date>", which the front door writes with the person |
| The plan is finished | `mentat-advance` | the project (no subject) | no row of the plan is left | "review the mission and the roadmap with me" |

Never an escalation: a canvas write (an entry, a hypothesis, a question, a test card) — done and
reported; the run report — the summary at end_run; a task's approval — `create_work_item` raises it; a
blocked task — `Blocked` raises it; a learning with proposed text — recording it raises its review; a
change to a goal proposed with propose_goal_change — the decision it writes is what the person accepts.
