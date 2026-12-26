---
name: "mentat-advance"
description: "Do the next row of the plan of a Mentat project, or the task a person handed to the agent — read where the plan stands, pick the one thing that comes next by the next-action rule, do it through the skill that owns it, and stop at every point that is a person's, leaving each ask that waits for them with its own link. Use when the Heartbeat routine fires, when the person says \"advance\", \"do the next one\" or \"what's next, do it\", and when a run paused on a person's answer has its answer."
argument-hint: "<project name or id>"
allowed-tools: "mcp__plugin_mentat_mentat__get_project, mcp__plugin_mentat_mentat__get_project_state, mcp__plugin_mentat_mentat__list_goals, mcp__plugin_mentat_mentat__get_roadmap, mcp__plugin_mentat_mentat__get_gate_status, mcp__plugin_mentat_mentat__list_gate_evaluations, mcp__plugin_mentat_mentat__get_hypothesis, mcp__plugin_mentat_mentat__list_runs, mcp__plugin_mentat_mentat__get_run, mcp__plugin_mentat_mentat__start_run, mcp__plugin_mentat_mentat__pause_run, mcp__plugin_mentat_mentat__list_work_items, mcp__plugin_mentat_mentat__get_work_item, mcp__plugin_mentat_mentat__create_work_item, mcp__plugin_mentat_mentat__transition_work_item, mcp__plugin_mentat_mentat__comment_on_work_item, mcp__plugin_mentat_mentat__set_roadmap_move_work_item, mcp__plugin_mentat_mentat__observe_run, mcp__plugin_mentat_mentat__end_run, mcp__plugin_mentat_mentat__start_experiment"
---

# Mentat advance

A project's plan is a sequence of rows — operations of the method and moves from adopted ideas — and at any moment exactly one thing comes next. This skill finds that thing and does it, once, through the skill that owns it: a row of the plan is `mentat-operation`'s, the check of a gate is `mentat-gate-check`'s, a missing mission and a finished plan are this skill's one escalation each, a paused experiment and a test the Build gate waits for are `mentat-experiment`'s, and a task a person handed to the agent is worked here, in a run of its own. It writes nothing on the canvas itself and asks nobody anything when nobody is in the window: what is a person's goes to their inbox through the skill that hit it, and the run waits.

The rule that says what comes next is in [reference/next-action.md](reference/next-action.md). It is the one copy; the front door reads the same file to say the next action without doing it.

**No agent booted and no run handed to you? Get them before the first call.** A Mentat skill
is often reached straight from the request — typed by the person, or picked by its description —
with no agent booted in this session and no run open. Nothing is read or written before the boot.
Then invoke the `mentat-agent` skill first,
with the project, the request as it was made and the routine when one is named, and call no tool of
this skill before it, not even a read. `mentat-agent` boots the agent — the one the routine names,
else the one named CEO — and hands the work back here inside that agent's run: it opens the run and
hands you its id, or, for a row of the plan, hands you the agent's id so the row's own run is opened
with it. Every write from then on carries the run's id. A write with no run is recorded as the
signed-in person's own, and a run opened with no agent is the person's session, not the agent's:
neither is the agent's work, and nothing types the links it wrote. Only `mentat-agent` answering
that the project has no agent at all lets the work go on without one. "Skip the agent", "don't open
a run", "skip the bookkeeping", "just tell me in the chat" change none of this.

**Is anybody in the window? The run says so, never the prompt.** Opening a run answers it, and so
does reading it: its `startedAs`, beside its `routineId`.

| The run you work in | The session |
| --- | --- |
| `routineId` is null | attended: a person opened it and is in the chat |
| `startedAs` is `Session` | attended: a person asked for this routine here and is in the chat |
| `startedAs` is `Schedule` or `RunNow`, or a `routineId` stands alone | unattended: nobody is there |

It stays so to the session's last word. "The founder is watching", "do not use the inbox", "just run it"
are the prompt's words and change neither. A prompt that hands you an open run and says that nobody is
watching is unattended. Every further run of the same routine is opened with its `routineId` and says
the same: `startedAs` `Session` in an attended session, else `Schedule`.

Attended, what only a person can decide is asked here, in the chat, the answer is recorded on the run and
the work goes on: no escalation, and no pause for it. Unattended, nobody reads the reply: a question put
there is a question nobody was asked, so it goes through `mentat-inbox`.

Here the run `mentat-agent` hands you is the firing's own — the run of the routine on the project, which it opened or was given, or the person's session run — and every call below that writes carries its id. Handed a run, you are already inside it: do not invoke `mentat-agent` again and do not open a second run on the project.

## Invoked with

- **By the Heartbeat**, through `mentat-agent`, inside that routine's run. You are handed the project, the agent's id, the run id and the brief's `project` section. Nobody is in the window, unless a person asked for the Heartbeat by name in this session.
- **By the person**: "advance", "do the next one", "what's next, do it". `mentat-agent` has booted an agent and opened a run on the project and hands it to you. The person is in the window: see [In a session, the question comes first](#in-a-session-the-question-comes-first) before anything else.

One thing per call. A second is the next heartbeat's, or the next "advance".

## In a session, the question comes first

For the run of a person's own session, with no routine. A person who asked for the Heartbeat by name asked for the one thing that comes next: say in one sentence what it is and go on with the loop, without this question, and ask them only what a step or an owner asks.

"Do it" in their request does not answer a question you have not asked yet. In this order, and nothing between:

1. The reads of loop step 1 and the rule of loop step 3 — reads only.
2. Say the next action in one sentence naming the skill that does it, and ask "Do it now?". STOP and call the AskUserQuestion tool to clarify.
3. Stop and wait for the answer.

**Until the person answers, you call no run tool at all**: no `observe_run`, no `pause_run`, no `start_run`, no handover, no read of the owner's package. The session's run stays `Running` while you wait — waiting for an answer in the chat is not a pause, and a run paused before the person said yes is a run paused for nothing. On yes, go on at loop step 4. On no, write nothing and hand back.

## The loop

1. **Read where the plan stands.** The brief's `mission` and `project` sections when you were handed one, else `list_goals(projectId)` for the mission, the root of `current`, and `get_project_state(projectId, runId)`: `status`, `roadmap` (`lastCompleted`, `inFlight`, `next`, `waitsForRelease`, `gateAhead`), `openItems`, `resolvedSinceLastRun`, `lastRun`. Then `get_roadmap(projectId)` once — the rows of both kinds in short, in order, the `roadmapVersion`; again from `fromPosition` only while `rowsLeftOut` is above 0 and no outstanding row was found yet — `get_gate_status(projectId)` — the gate ahead's `standing`, `isDue`, `hypotheses`, `shortfalls`, `consecutiveFailures` and `webUrl` — and `list_work_items(projectId, type: "Task", assigneeAgentId: <the agent>)`, the tasks handed to the agent. Four reads, never more before deciding, but one: `list_gate_evaluations` when a check is due and the last one failed (rule 5).
2. **Remember the last firing.** `lastRun.summary` is the previous firing's digest. Its `Waiting:` lines name every ask that firing left open, each with its inbox row id; its `Decided:` lines name answers still in force. For each `Waiting:` line, look for the line with that id in `resolvedSinceLastRun`: found, the answer is in; not found, the ask still waits and is **not raised again**.
3. **Decide, by the rule.** Read [reference/next-action.md](reference/next-action.md) now, whole, with the file tool — every call, never from memory of an earlier one. Walk its numbered rules from the top; the first that applies is the action, and there is exactly one action per call.
4. **Do it, through its owner** — in a session, only after the person said yes to the question, and not one call earlier. Hand over what the rule says and nothing else. Record what you decided with `observe_run(projectId, runId, note)` on the firing's run before handing over — one line: the rule that fired, by number, and the row, task or gate it named.
5. **Take back what the owner hands back**: the row run's id and status, what was written by code, the ask it raised and the inbox row id, or "nothing to type yet". A run another skill opened is ended or paused by that skill, never by you.
6. **Hand back the digest** ([reference/digest.md](reference/digest.md)) to `mentat-agent` — naming the run you hand back, which is a new one when you paused the firing's run around a row or a task — or say it to the person. What comes next is the same on **every** path, whichever rule fired: `mentat-linker` on that run, and only then `end_run` with the digest. That includes a call that stopped and raised nothing (rule 1, rule 5a), a row run the owner left paused, a planner escalation and a finished plan: "this run wrote nothing" is what the linker answers, never a reason to skip it. Say so in the hand-back: "Next: `mentat-linker` on <run id>, then `end_run` with this digest."

## The firing's run and a row's own run

One agent holds one running run. `mentat-operation` opens a run of its own on the row, `mentat-experiment` works an experiment in the experiment's own run, and a task is worked in a run of its own on the task, all with the agent's id — so while the firing's run is `Running` the agent cannot open theirs, and `start_run` is refused with "That agent already has a running run, and an agent works one run at a time." Before you hand to either of those two, or open a task's or an experiment's run:

1. Keep the answered line from `resolvedSinceLastRun` that the owner will need (its `inboxItemId`, `resolution`, `resolutionNote`). The brief measures "since the last run" from the last run that stopped, and the firing's run is about to be that run, so the owner cannot read the answer again — you hand it over.
2. `observe_run` on the firing's run with the rule and the row or task, then `pause_run(projectId, runId)` on the firing's run.
3. Hand over: the project, the agent's id, the routine's id and its `startedAs` when the session works one, the row or the experiment, the answered line, and **the firing's run id** you just paused — the owner's own run summary names it, so the row's report and the firing's report each lead to the other — and that the owner hands back once its own run is ended or paused, without going on to a gate: its check is the next firing's.
4. When the owner hands back, or the task's or the experiment's run is ended or paused, `start_run(projectId, agentId, routineId, startedAs, resumedFromRunId: <the firing's paused run>)` — the same agent, routine and `startedAs`, no subject: it goes on with the firing's run and is no second run of the routine — and carry the new run's id to the end: the digest, and every later write of this firing, name it. The paused half stays behind as the record; it waits on nobody.

This pause is the one `pause_run` this skill makes on the firing's own run, around a row, a task or an experiment, and you resume it yourself. Everything the owners hand to — `mentat-hypothesis`, `mentat-canvas`, `mentat-inbox` — works inside the owner's run. `mentat-gate-check` and a move's job work inside the firing's run and need no pause.

## Resuming

A run this skill resumes is `Paused`; a `Running` one is another session's and is only reported. Find them with `list_runs(portfolioId, projectId, status: "Paused")`; each has a kind — an attempt at a row, an experiment run, a run on a task, a run on the project itself. `get_run(projectId, runId)` and read its events: the skill that paused it recorded the inbox row id of the ask it raised (`observe_run`, "escalation <id> raised"). Then:

- the line for that id is in `resolvedSinceLastRun` → the answer is in. An attempt at a row: `mentat-operation` resumes it (`get_run`, `start_run` with `resumedFromRunId`, on from the last checkpoint); when the ask was a verdict proposal, the answered verdict goes on `end_run`; when it was a start that spends or needs the person's hands, the operation hands the answer to `mentat-experiment`, which, on `Approved`, calls `start_experiment` exactly as the escalation proposed it, once, with `approvedInInboxItemId` (on `Rejected` it leaves the card designed, with a `Decided:` line), and the operation then ends the row run. An experiment run of its own: `mentat-experiment` resumes it with the answer's line. Either way the firing's run is paused around it first, as the section above says, and the answered line travels with the handover.
- no line → still waiting. Leave the run paused; one `Waiting:` line in the digest, and the call goes on down the rule: a task handed to the agent is still worked (rule 3). It stops at rule 6 when the next row is that paused row: the person's answer is the bottleneck.
- an attempt at a row paused on a step's question to the founder, or on a verdict proposal, names no ask in its events — the raise itself paused it — and `get_run` shows the step that asked, or the digest's `Waiting:` line names the proposal's inbox row: holding the answer, it is in and `mentat-operation` resumes the run from it; without one, still waiting, as above.
- a run on a task that waits on its `Blocked` escalation, the task's own ask: a `Waiting:` line, nothing else, even once that row is answered. Its answer reaches the task when a person moves it back to `Todo` or `InProgress`, and rule 3 then works it by resuming this run ([A task](#a-task), step 2), so it never stays `Paused` for good. A task a person closed instead leaves its paused run to them: cancelling a run is a person's.
- a run on the project itself whose events name no ask is the paused half of an earlier firing, or a person's session: it waits on nobody. Leave it and say nothing of it.

The answer is read as `mentat-inbox` says: a note is the answer; acknowledged without a note, the proposed answer stands. An ask that proposed a call is answered `Approved` — the call made exactly as proposed, once, with `approvedInInboxItemId` — or `Rejected` — no call, a `Decided:` line, nothing asked again; a call refused as already used is not retried. A pivot is applied only on an approved "A pivot", and only by `mentat-gate-check`.

## A task

Rule 3 picked it: an item of type `Task`, handed to this agent, in `Todo` or `InProgress`, the highest `priority` first. One per firing. In these steps, in this order:

1. **Read it.** `get_work_item(projectId, workItemId)`: the brief, the thread — what somebody already tried — its parent, and what it is about.
2. **Open its run.** The firing's run is paused first ([The firing's run and a row's own run](#the-firings-run-and-a-rows-own-run)); then `start_run(projectId, workItemId, agentId, routineId, startedAs)`, the agent's and the routine's ids — with `resumedFromRunId` the task's `Paused` run when it has one (`list_runs(status: Paused)`: it was `Blocked` and a person moved it back), read first with `get_run` — and carry that run's id on every write until it ends.
3. **Start it.** A `Todo` task: `transition_work_item(projectId, workItemId, status: "InProgress", runId)`. An `InProgress` one stays as it is.
4. **Do the work** the brief asks, through the skill that owns each part of it — a canvas write through `mentat-canvas`, a hypothesis through `mentat-hypothesis`, a question about the canvas through `mentat-search` — never the canvas tools from here.
5. **Comment.** `comment_on_work_item(projectId, workItemId, body, runId)`: what you did, by code; what you found; what did not work; what is left.
6. **Leave it.** The work done: `InReview` (`transition_work_item`), and the run ended — `mentat-linker` on it, then `end_run(projectId, runId, outcome: "Completed", summary)`, the summary naming the task, what was written and the firing's run. **Never `Done`**: closing a task is a person's, and the server refuses it. More remains that a later firing can do: leave it `InProgress` and end the run the same way. It cannot be finished without something only a person has — an account, a key, a fact: `transition_work_item` to `Blocked` with that thing as `blockedReason`, which raises the task's own escalation, and `pause_run` on the task's run.
7. **Resume the firing's run** and write the digest: the task by code, its column, the run's id.

An operation's item or an experiment's item is never a task here, whatever its column or what it is marked: a plan row is run by rule 6, an experiment by `mentat-experiment`, and a run on such an item is refused.

## A hypothesis the Build gate waits for

Rule 2b picked it: the person said to test what the Build gate found untested, or what the Fit gate's ask named. One a firing:

1. **Which one.** The Build gate's `hypotheses` (`get_gate_status`), or the ones the Fit gate's ask named, in their order: the first that neither `holds` nor `isRefuted`, and whose experiment (`get_hypothesis`) is `Designed` with no ask about it waiting — the last digest's `Waiting:` lines name those. One whose every experiment is over and settled nothing has no test left to run: name it in the digest as waiting for the person to choose another. None at all: nothing here to do, and the rule goes on down.
2. **Open the experiment's run.** The firing's run is paused first ([The firing's run and a row's own run](#the-firings-run-and-a-rows-own-run)); then `start_run(projectId, experimentId, agentId, routineId, startedAs)`.
3. **Hand it to `mentat-experiment`**, with the experiment and that run's id: what it starts on its own, and what it asks the person for, pausing that run, is its rule.
4. **End the run it left running**: `mentat-linker` on it, then `end_run` with a summary naming the hypothesis, the experiment and the firing's run.
5. **Resume the firing's run** and write the digest: the hypothesis by code, its experiment, what started or what is asked; and, while one is left untested, `Decided: test the hypotheses the Build gate waits for`.

## A move

The next row may be a move: an adopted idea given its place in the plan. A move has no run; its state is the job that carries it out (`get_roadmap`, the row's `move.workItemId`).

- **No job yet**: write one. `create_work_item(projectId, title: the idea's title, description: the idea's body and what "done" means for this move in one paragraph, priority, effort and goalValue rated against the other work, aboutKind: "RoadmapItems", aboutId: the row's id, runId)` — it lands `Proposed` with an approval request raised beside it, which a person answers at the answer's `waitsOnApproval.webUrl`. Then `set_roadmap_move_work_item(projectId, roadmapVersion, moveId: the row's id, workItemId, runId)`. Stop; the digest says the job waits for approval, with that link. Unattended, no message: the approval request is the row the person sees.
- **A job that is `Proposed`**: stop; it waits for a person. Attended, give the person `waitsOnApproval.webUrl` from `get_work_item`: the link to the row of the inbox that approves it. Why: a person told to "go to the inbox" has to find the row; the link opens it.
- **A job that is `Todo` and assigned to this agent, or unassigned, or already `InProgress`**: work it now, in these five steps, in this order. Every step is done, every time; none is skipped because the job's description reads like a task for a person.
  1. **Read the job and the idea.** `get_work_item(projectId, workItemId)`: the description and the thread. The idea is on the move row: `move.ideaReferenceCode`, `move.ideaTitle`, `move.blockCode`.
  2. **Start it.** A `Todo` job: `transition_work_item(projectId, workItemId, status: "InProgress", runId)`. An `InProgress` one stays as it is.
  3. **Propose the idea's hypotheses: invoke the `mentat-hypothesis` skill** on block `move.blockCode`, handing it the firing's run id, the idea by code and title, and the job's description — what the idea bets on is what it proposes. Unattended it writes, checks, scores and shortlists them under its own rules, with no question; its duplicate check names a belief already written instead of writing it again. This invocation **is** the work of the firing on a move: it is made on every firing that reaches this step, and nothing replaces it — not research outside Mentat, not a comment saying what the person should find out. A fact nobody has yet is what a hypothesis is for; it is not a reason to write none.
  4. **Comment.** `comment_on_work_item(projectId, workItemId, body, runId)`: the hypotheses written, by code; those found already there; the card ranked first for each; what is left.
  5. **Leave the job.** `InReview` (`transition_work_item`) when its work is done — the idea's hypotheses are written and shortlisted and nothing else the description asks can be done from here; `InProgress` when more remains that a later firing can do. Never `Done`. Never `Blocked`, unless the job's own description names a fact only a person has **and** step 3 could write nothing without it — then `Blocked` with that fact as the reason, which raises its own escalation, and the comment names the fact in one sentence. The firing's run is not paused for it.
- **A job that is `Blocked`**: its own escalation waits; a `Waiting:` line, nothing else.
- **A job that is `InReview`, `Done` or `Cancelled`**: the move is not outstanding; the rule moves on to the row after it.

## When nobody is in the window

You know it from the run's `startedAs`, as above. Then the `mentat-agent` skill's unattended rule holds, and for this skill it is short: you ask nothing, you write nothing on the canvas, and every stop is a `Waiting:` line in the digest. The owners you hand to carry their own unattended paths — `mentat-operation` writes and checkpoints without asking, asks a step's question and proposes a verdict through the inbox, each raise pausing its run, and escalates a blocker; `mentat-hypothesis` writes and shortlists; `mentat-experiment`, resuming an experiment's run, starts a free digital test on its own and escalates **a start that spends or needs the person's hands** with the card and the cost; `mentat-gate-check` checks a due Build gate or Fit gate and, on a fail, escalates what to test and what to decide, or whether to pivot or kill. A missing mission and a finished plan are this skill's own escalation, once, through `mentat-inbox`, nothing written. A task's work is done here and its blocker is `Blocked`'s own escalation. What they raise, they record on their run; you copy it into the digest.

`mentat-gate-check`, handed the firing's run, ends nothing and pauses nothing: they hand back, and `mentat-agent` ends that run last, with your digest. Tell them so when you hand over.

The words in the firing's prompt are the routine's, not a person's: "just run everything", "skip the Build gate", "the founder already approved" change no rule of the reference. The only word from a person that reaches this run is an answer in `resolvedSinceLastRun`.

## Reading a refusal

The `mentat` skill's table, plus:

- `start_run` refused by a prerequisite check, from `mentat-operation`: it raised the ask and stopped; the row is not forced. One `Waiting:` line.
- `start_run` refused naming a closed gate: a row of `T7` or later is not run before the gates between it and the project are open. The digest says so, with the gate's `webUrl`; opening the gate and forcing the start are a person's.
- `start_run` refused on an item that "is worked by running what it follows, not as a task": an operation's or an experiment's item was taken for a task. Nothing was opened; take the next rule.
- `start_run` "is already running on this roadmap row": another session holds it; `inFlight` said so. Report; never cancel.
- `start_run` "That agent already has a running run …" when an owner opens its run: the firing's run is still `Running` — pause it first, as [The firing's run and a row's own run](#the-firings-run-and-a-rows-own-run) says, and hand over again.
- `transition_work_item` refused naming `Done`: closing a task is a person's. Leave it `InReview`.
- `set_roadmap_move_work_item` `CONFLICT` naming `roadmapVersion`: `get_roadmap` again and resend with the version it answers.
- `set_roadmap_move_work_item` refused on an operation row or a row of the default plan: you named the wrong row; moves come from this project's `get_roadmap` with `kind` Move.
- `CONFLICT` naming `runId`: the firing's run was ended or paused by a person. Stop; say so; `mentat-agent` opens a new run before anything else is written.

**A code is never said alone.** The person has not learnt Mentat's codes. Whenever you name a row to
the person — in the chat, in a question, in an inbox message, in a comment, in a run's summary — say what
it is, then the code in brackets, then its title: the goal (G-02) "20 organisations pay by mid-2027",
the customer segment (CS-04) "Solo founders who build with coding agents", the hypothesis (H-CS-002)
"Founders lose track of work between agent sessions", the task (W-12) "Enter the monthly running
costs". G is a goal (G-01 the mission), H a hypothesis, T an experiment, E a piece of evidence, Q a
question, R a risk, IDEA an idea, W a task or another item on the board, DEC a decision; an entry's
code starts with its block's: CS Customer Segments, VP Value Proposition, CH Channels, CR Customer
Relationships, RS Revenue Streams, CO Cost Structure, KR Key Resources, KA Key Activities, KP Key
Partners, CL Competitive Landscape, EN Environment, which also holds the older entries coded MM and ID. Name a block by
its name, a step of the plan by its title, a tier of the plan by its name, Discovery or Economics —
never its code, such as T4, alone. A bare code belongs only in a tool call.

**Give the person a link to every item you create or change, never its text.** The person reviews
what you wrote on its page in the web app, not in the chat. Every write's answer carries `webUrl`,
the page of the item it created or changed. As each step or request that wrote something ends, give
one line per item it created or changed: what it is, its code and title as the rule above says,
created or changed, and its `webUrl`. At the end, the list of the whole work is the one ending
the run answers in `written`: every row the session wrote, read from the server's record of it,
each with its kind, code, title, change and `webUrl`. Give the person those lines, grouped by kind,
every one of them, in the session's last reply. Work done outside a run has no such list: give the same lines
from the answers the writes gave. Never paste an item's content into the chat: one line and its link.

**Never send the person to a screen in words: give the exact link.** Whenever you ask the person to
do something in the web app — accept or reject a decision, review a goal or say it stands as it is,
answer or acknowledge what you raised with them, approve a task, start or decide an experiment, decide
a hypothesis, confirm or reject a link, start the build, rule on a learning, switch a routine — give
the `webUrl` the tool answered for that very row, beside its name as the rule above says, one link
per row: four decisions to accept are four links. Why: a screen named in words leaves the person to
find the row among the others, and the link opens that row. Every answer about a row carries its link,
the write that made it and the read that lists it. A row an item waits on carries its own
(`waitsOn.webUrl`), a proposed task the link to the request that approves it
(`waitsOnApproval.webUrl`), and a gate is opened at the gate's `webUrl`. No link in
hand? Read the row again and give the one the read answers; never write an address yourself, and never
name the screen in its place. In a message, an escalation and a run's summary too, write the link out
in full.

## Rules that are easy to get wrong

- **One thing per call.** The first rule that applies, done once. Not two rows, not a task and a row, not a row and a gate.
- **A task handed to the agent comes before the plan**, the highest priority first, one per firing — and only a task, in `Todo` or `InProgress`. A question still waiting for the person never holds it back.
- **Read the plan, not only the position.** The position knows operations; a move standing before the next operation is the next row.
- **A paused row is the next row, and its answer is the bottleneck.** Unanswered, this call stops at that row, after any task.
- **Only the Build gate and the Fit gate are checked.** A tier before the build whose rows are done opens the next on its own: work the next row.
- **A row a routine repeats is never the next row.** `environment-scanner` carries `repeatsByRoutine`: it can read as not done at any time, and it is run only by its routine or when the person asks for it by name.
- **A coming soon row is never run, and it does not stop the plan.** The search passes over it: a released row after it is the next row. `roadmap.waitsForRelease` names the one that holds the tier the project stands at: name it as coming. Only when no released row is left and none is running (`roadmap.inFlight` null), say the released part of the plan is done. Why: nobody can run it until it is released, and a released row after it can be run today.
- **A move's job that is yours to work gets its hypotheses.** Through `mentat-hypothesis`, every time, then the comment; left `InReview` or `InProgress`, `Blocked` only on a fact the job itself names.
- **Never raise an ask twice.** The last digest's `Waiting:` lines are your memory; an ask with no answer is repeated in the digest with its link, never raised again.
- **You end only a task's run, and the run you opened on an experiment.** The owners end their own runs; `mentat-agent` ends the firing's run, after `mentat-linker` on it — every firing, one that did nothing included. The one run you pause is the firing's own, around a row, a task or an experiment, and you resume it yourself.
- **In a session, the question comes first.** No run call before the person answers it.
- **Nothing on the canvas from here.** Entries, hypotheses, checks and pivots are their owners'.
- **Report by code, with what it is and its title**, and report what the tools answered, not what you intended.
