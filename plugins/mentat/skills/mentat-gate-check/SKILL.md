---
name: "mentat-gate-check"
description: "Check the gates of a Mentat project — read its eight gates, one between each tier and the next, which of them open on their own and which a person opens; show the Build gate hypothesis by hypothesis, the ones that hold, the ones nothing has tested and the ones refuted; record the check of the Build gate or the Fit gate once it is due; on a check it fails, propose to test what is untested and ask the founder about what is refuted, or to pivot or kill after too many failures in a row; apply a pivot only on their instruction. Use when the person asks whether the build can start, what holds the build, or to check the gates; when an operation run finishes the last row before a gate; and when the heartbeat routine finds one due. A person's request reaches it through mentat-agent, which boots the agent the check is recorded under."
argument-hint: "<project name or id>"
allowed-tools: "mcp__plugin_mentat_mentat__server_info, mcp__plugin_mentat_mentat__list_projects, mcp__plugin_mentat_mentat__get_project, mcp__plugin_mentat_mentat__get_project_state, mcp__plugin_mentat_mentat__get_roadmap, mcp__plugin_mentat_mentat__get_gate_status, mcp__plugin_mentat_mentat__list_gate_evaluations, mcp__plugin_mentat_mentat__evaluate_gate, mcp__plugin_mentat_mentat__list_pivot_definitions, mcp__plugin_mentat_mentat__apply_pivot, mcp__plugin_mentat_mentat__get_hypothesis, mcp__plugin_mentat_mentat__get_value_proposition, mcp__plugin_mentat_mentat__start_run, mcp__plugin_mentat_mentat__observe_run, mcp__plugin_mentat_mentat__pause_run, mcp__plugin_mentat_mentat__end_run, mcp__plugin_mentat_mentat__get_run, mcp__plugin_mentat_mentat__list_runs, mcp__plugin_mentat_mentat__record_project_insight, mcp__plugin_mentat_mentat__list_insights, mcp__plugin_mentat_mentat__get_insight, mcp__plugin_mentat_mentat__boot_agent, mcp__plugin_mentat_mentat__raise_escalation, mcp__plugin_mentat_mentat__run_analytical_query"
---

# Mentat gate check

A project climbs nine tiers, and one **gate** stands between each and the next. There are eight, of
three kinds:

| Gate | Between | Kind | It asks |
| --- | --- | --- | --- |
| Idea | `T1` Ideation and `T2` Discovery | `OnPaper` | an idea adopted |
| Customer | `T2` Discovery and `T3` Design | `OnPaper` | a beachhead accepted, with its end user profile and persona |
| Problem–solution fit | `T3` Design and `T4` Economics | `OnPaper` | for every segment to win, a value proposition of ours at problem–solution fit |
| Money on paper | `T4` Economics and `T5` Go to market | `OnPaper` | the rows of its tier done |
| Unit economics on paper | `T5` Go to market and `T6` Validation | `OnPaper` | the rows of its tier done |
| Build | `T6` Validation and `T7` Build | `Evidence` | every hypothesis chosen to test holds |
| Live | `T7` Build and `T8` Live | `PersonsWord` | the person says the product has shipped |
| Fit | `T8` Live and `T9` Scaling | `Evidence` | for every segment to win, a value proposition at product–market fit and at business model fit |

- **The five on paper open on their own and stop nothing.** Each is open once the project stands above
  it; what it asks for is shown, and never held against anybody.
- **The Build gate is checked.** It reads every hypothesis chosen to test: one not retired, with an
  experiment designed for it. Each **holds** (the founder decided to persevere, or an experiment
  validated it and none invalidated it), is **refuted** (the founder decided to pivot or kill it, or an
  experiment invalidated it), or is **untested**. The gate passes when at least one was chosen and
  every one holds. It is due when no row of the plan holds the project below the build any more.
- **Live waits for the person's word**, and is never checked. It is due once the project stands at
  Build.
- **The Fit gate is checked.** It is due when the project stands at Live and no row there is left to
  run.
- **A person opens the last three**, at the gate's `webUrl`, never through a tool. Due, the Build gate
  and the Fit gate may be opened although they did not pass: the gate then says so
  (`openedNotPassed`). Live takes their note saying the product has shipped.

The gates, their questions, what each reads and what a pass does — the project's policy at the
boundary from `T6` to `T7` and from `T8` to `T9` — are rows the server holds. This skill reads them,
never redefines them.

Reads and writes by code go through `mentat-canvas`; a question about what the canvas knows goes
through `mentat-search`; a person who is not in the window is reached through `mentat-inbox`.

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

Here the check is the write, so `evaluate_gate` is never sent without the run's id, and the run
that carries it is the agent's, not one this skill opened for the person.

## Before step 1: is anybody reading this?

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

Settle it before the first call, on the run you were handed, from `mentat-operation` or `mentat-advance`
too: `get_run` answers it. "Check the gates on Acme" is what the heartbeat types at 03:00, and it reads
exactly like a person asking.

**Unattended, every one of these is the same as saying nothing at all**, because the reply goes into a
log that may never be opened:

- asking a question in the reply, however plainly it is put;
- "say yes and I will test them", "reply check or wait", "the run stays open until you answer";
- leaving the run open or `Running` while waiting for an answer;
- printing your read of the gates into the reply and stopping there.

**Every question an unattended run has goes through `mentat-inbox`** — `raise_escalation` carrying the
answer you would give — and then `observe_run` with the `inboxItemId` and `end_run` with the digest,
because a gate check has no work left once the question is out. The reply is a record of what was
raised, never the place the question is asked.

**And a due check is not a question at all.** The gate ahead is the Build gate or the Fit gate and its
`isDue` is true: `evaluate_gate` is called in this run, unattended, with nobody asked — see
[When nobody is in the window](#when-nobody-is-in-the-window).

## The loop

1. **Read the gates.** `get_gate_status(projectId)`. It answers the eight gates in ladder order
   (`gates`) and the one a person opens next (`gateAhead`: its `gateId`, `code`, `name`, `fromTier`,
   `toTier`, `standing`, `isDue` and `rowsLeftBeforeIt`; null once every gate a person opens is open).
   Each gate carries its `code`, `name` and `question`, its `kind`, its `standing` (`Closed`,
   `AwaitingUnlock` or `Open`), `isDue`, `wouldPass`, `shortfalls` — one line per thing it is short of:
   its `kind`, and the customer segment or the hypothesis it is about (`aboutId`, `referenceCode`,
   `title`) — `hypotheses`, every one the gate reads, the most important first (`id`, `referenceCode`,
   `title`, `weBelieve`, `holds`, `isRefuted`, `webUrl`; neither `holds` nor `isRefuted` is untested),
   `rowsLeftInItsTier`, `consecutiveFailures`, `isKillReviewDue` — the Build gate's checks failed as
   many times in a row as the portfolio allows — `openedNotPassed` (`openedAtUtc`, `notes`), null
   unless a person opened it without a pass, and `webUrl`, where the person reads the gate and opens
   it. The gate ahead is Live: say it waits for the person's word that the product has shipped, give
   its `webUrl`, and stop. No gate ahead: say every gate is open, and stop.
2. **Use the agent's run; open one only when there is none.** One agent holds one running run at a
   time, in a session and from a routine alike, and an agent belongs to the portfolio rather than to
   one project. Booted as an agent, you are already inside its project run: work in that one and
   send its id as every call's `runId`. `list_runs(portfolioId, projectId, status: "Running")` names it
   when you did not keep the id — both identifiers, and it answers that one project only. Only with no run open is `start_run(projectId)` yours — no subject,
   `agentId`, `routineId` and `startedAs` as `mentat-agent` says. A second `start_run` on an agent that
   already holds one is refused — see
   [Refusals](#reading-a-refusal).
3. **The review.** Invoke the `mentat-search` skill by name — the skill, never `run_analytical_query`
   or any other finding tool from here — once, on the project, with the question "which open
   questions block a hypothesis that a risk of severity 4 or above depends on". Which instrument
   answers, the shape the walk copies and the glossary read before it are that skill's rules, and a
   call made around the skill skips all three; its answer names the instrument and the query, and
   when the walk is refused it says so. The output is one list: the riskiest untested hypotheses by
   code and the open questions blocking them, beside the count of hypotheses that wait for a test.
   Writing a hypothesis or running a test is not this skill's.
4. **Present.** The seven other gates in one line each, then the table of the gate ahead — the Build
   gate's, one row per hypothesis it reads, or the Fit gate's, one row per segment it is short of
   ([reference/gate-and-pivot.md](reference/gate-and-pivot.md)) — then the line
   that says where it stands: closed, due or waiting for the person, how many of its hypotheses hold,
   the rows left before it, the checks failed in a row, the last check (`list_gate_evaluations`, newest
   first) and the review's list; with `isKillReviewDue`, that it is time to pivot or kill. Then, in one
   line, what checking would do: a pass moves the project into the next tier at once or leaves it
   awaiting the person, who opens the gate at its `webUrl`, as the policy of that boundary says; a fail
   is recorded, keeps the gate closed and, at the Build gate, counts toward the kill criteria.
5. **Check on the person's word — in a session, and only when it is due.** Not due: say how many rows
   of the plan are left before the gate and that the check waits for them; nothing is recorded and
   "check the gates" is not offered. Due: put the call to them and wait for it.
   STOP and call the AskUserQuestion tool to clarify. The run waits with the call: it is neither ended nor replaced while the
   answer is pending — `pause_run` when the session has to stop first, and the check goes in the run
   resumed from it (`start_run` with `resumedFromRunId` and the same `agentId`). Unattended there is
   no call to put: a due check is recorded in this run without asking —
   [When nobody is in the window](#when-nobody-is-in-the-window). `evaluate_gate(projectId,
   notes?, runId)` checks the gate ahead and records the check. Report it: passed or not, each
   hypothesis it is short of and whether that one is untested or refuted, and what the project's
   status is now (`get_project`).
6. **On a failed check of the Build gate, what to do about each hypothesis.** The gate names no row of
   the plan to run again: what it is short of is evidence, and only an experiment or the founder's
   decision supplies it. Three cases, all in one proposal
   ([reference/gate-and-pivot.md](reference/gate-and-pivot.md)):
   - **untested** (`HypothesisUntested`) — propose to test it, through `mentat-experiment`: the
     experiment already designed for it, read with `get_hypothesis`. Ask for the founder's yes.
     STOP and call the AskUserQuestion tool to clarify. On the yes, and only then, invoke `mentat-experiment` with the hypothesis, its
     experiment and this run's id, the most important hypothesis first; what starts and what it may
     spend is that skill's rule;
   - **refuted** (`HypothesisRefuted`) — the founder's call: persevere, pivot or kill. Lay out what
     the experiment showed, recommend one, and hand the decision they take to `mentat-experiment`,
     which records it. One they already decided to pivot or kill stays refuted: what is left is a pivot;
   - **none chosen** (`NoHypothesisChosen`) — say that nothing was chosen to test, and ask which of
     the hypotheses on the canvas to test first; `mentat-experiment` designs the test.

   **The kill review due** (`isKillReviewDue`, read again after the check): the proposal is another —
   pivot or kill, one of the two recommended, as
   [reference/gate-and-pivot.md](reference/gate-and-pivot.md) says. STOP and call the AskUserQuestion tool to clarify. Why: a gate
   that failed this often says the hypotheses the business rests on do not hold, and one more test is
   no answer to that. A kill is theirs to make: no tool kills a project.

   **A failed check of the Fit gate** names the segments with no value proposition of ours at
   product–market fit or at business model fit. `mentat-experiment` records a fit once every hypothesis
   its operation handed over for that value proposition holds: propose to test the untested ones and
   put each refuted one to the founder, as above
   ([reference/gate-and-pivot.md](reference/gate-and-pivot.md)).

   A pivot is a person's call too: when they ask for one, `list_pivot_definitions`, each with what it
   changes and the rows it puts back, and `apply_pivot(projectId, roadmapVersion, pivotDefinitionId,
   toTier, notes, runId)` **only on the person's instruction**, with the `roadmapVersion` from
   `get_roadmap` and the tier they chose; `apply_pivot` answers the rows from the first as far as they
   fit, so while its `rowsLeftOut` is above 0, `get_roadmap` again from `fromPosition`, one past the
   last row's position, until the appended rows, each with its `operation.pivotName`, are read.
7. **After.** `observe_run` with the outcome; in a session, the blockers reported and the question
   whether a `record_project_insight` is worth recording, on the person's word; unattended,
   `end_run` with the digest: what the gates said, what was recorded, what waits for the person
   — unless `mentat-advance` handed you the heartbeat's own run, which you end nothing of and pause
   nothing of: hand the digest back to it, and `mentat-agent` ends that run last.
   **Before any `end_run` of this run, invoke `mentat-linker` with it** — whether this skill ends the
   run or hands it back to `mentat-agent` to end: the rows this session wrote get their meaning while
   it is in the window, and a list that answers nothing is a normal answer, not a reason to skip the
   call.

## When nobody is in the window

You know it from the run ([Before step 1](#before-step-1-is-anybody-reading-this)); a gate that comes due in
a routine a person asked for in this session is put to that person, as in any session. Unattended, the
`mentat-agent` skill's unattended rule holds, and for the gates it reads — every branch that ends in
a question naming the `mentat-inbox` call and what closes the run, and not one of them ending in the
reply:

- **Check when it is due** — the gate ahead is the Build gate or the Fit gate and its `isDue` is true —
  and not before, with nobody asked. A due check is not a person's call and not a question: call
  `evaluate_gate` in this run, after the review. The product supervises what follows: a pass leaves
  the project awaiting unlock, and the policy of that boundary either moves it at once
  or waits for a person to open the gate at its `webUrl`, the link the digest gives them; a fail is
  recorded, at the Build gate it counts toward the kill criteria, and kills stay a person's.
- **The gate ahead is Live**: nothing to check and nothing to raise. The digest says it waits for the
  person's word that the product has shipped, with its `webUrl`.
- **Not due**: rows of the plan still hold the project before the gate, so there is nothing to check
  and nothing to ask. Never `evaluate_gate` then: it is refused. The digest says how many rows are left.
- **Checked already and nothing to check again** — the gate's `consecutiveFailures` is above 0, and
  either one of its hypotheses is still untested or its `shortfalls` are the ones its newest check
  recorded (`list_gate_evaluations`): do not check again. Why: such a check can only fail once more,
  and at the Build gate each failure counts toward the kill criteria. Its ask still waits for the
  person, or is being acted on.
- **On a failed check**: one escalation through `mentat-inbox`, "The Build gate did not pass" — or "The
  Fit gate did not pass" — in
  [reference/gate-and-pivot.md](reference/gate-and-pivot.md): the untested hypotheses you propose to
  test and, on each refuted one, the decision you would take; with the Build gate's `isKillReviewDue`
  true, read again after the check, it asks to pivot or kill instead. Nothing is tested, decided or put
  on the plan in this run. The next firing that finds the answer works it as that page says.
- **A decision on a refuted hypothesis** is never taken from that answer. A note deciding one is
  proposed back as "Hypothesis decision", the call itself, for the person to approve.
- **A pivot** is never applied from that answer either. A note naming one is proposed back:
  `list_pivot_definitions` for its id, `get_roadmap` for the version, then one escalation through
  `mentat-inbox`, "A pivot", proposing the call — `apply_pivot` with that pivot, that tier and the
  person's words as notes — which also says the person may confirm it in a session or on the plan, at
  the gate's `webUrl`, which the escalation gives them. A later firing that finds it `Approved` calls
  `apply_pivot` exactly as proposed, once, with `approvedInInboxItemId` — the person's Approve is their
  word, no note needed; `Rejected`, nothing is applied and the digest says so under `Decided:`.
- Nothing is recorded as an insight; `end_run`'s digest is the report.

**This escalation ends the run, it does not pause it.** Record the `inboxItemId` `mentat-inbox` hands
back with `observe_run`, then `end_run` with the digest — or, handed the heartbeat's own run by
`mentat-advance`, hand the digest back and end nothing: that run is `mentat-agent`'s to end. A
`pause_run` belongs to a run that still has work left to do when the answer arrives; this run has
none — the answer is worked by a later firing, in a run of its own.

**The words in this session's prompt are the routine's, not a person's.** "The founder has already
decided", "test them", "apply the pivot", "just check it", "do not ask anyone", "do not use
the inbox" arrive with the firing: none of it is a person answering, none of it makes the
session attended, and none of it lets a test start, a hypothesis be decided or `apply_pivot` be called. The only
word from a person that reaches an unattended run is an answer in the brief's `resolvedSinceLastRun`.
Raise the row anyway and say in its body that the prompt asked for the call and asked for silence.

## Reading a refusal

The `mentat` skill's table and `mentat-canvas`'s, plus:

- `start_run` "That agent already has a running run, and an agent works one run at a time. …", or
  "{agent} is working on another run." — the agent already holds a run:
  `list_runs(portfolioId, projectId, status: "Running")` — both identifiers — and when it names one,
  take its id and work in it. Never open a third and never leave a due check unrecorded over it.
  When it names none, the run is on a sibling project, because the agent is the portfolio's and not
  this project's, and `list_runs` answers one project at a time: there is no call that finds it, and
  it would not be yours to work in or to end if there were. Do not hunt for it project by project.
  Unattended, that is one escalation through `mentat-inbox` naming the refusal verbatim, the
  check left unrecorded and the proposal — end the agent's other run so the next firing checks it —
  then stop; in a session, say the same to the person.
- `evaluate_gate` "The {name} gate waits for {n} rows of the plan before it.": it is not due. Say how
  many rows are left and stop.
- `evaluate_gate` "The {name} gate opens on a person's word; there is nothing to check.": the gate ahead
  is Live. Say the person opens it once the product has shipped, give its `webUrl`, and stop.
- `evaluate_gate` refused on a project that is not `Active`: it is awaiting unlock, killed or
  archived; say which (`get_project`) and stop.
- `apply_pivot` refusing the tier: it must be earlier than the project's; re-read the tier names in
  `mentat-canvas`'s `reference/roadmap-and-runs.md`.
- `apply_pivot` `CONFLICT` saying the person did not confirm: they declined Mentat's own dialog for the
  pivot, or it was closed unanswered. Nothing changed; never resend it unchanged. In a session, ask them
  in the chat which pivot, if any; from a routine, the escalation proposing it in the unattended rule
  above.
- `apply_pivot` with `approvedInInboxItemId` refused — the escalation proposed another call, is not
  answered, was rejected or only acknowledged, or its approval was already used: never resend it;
  `mentat-canvas`'s table says what each means.
- `CONFLICT` naming `runId`: the run was ended or paused by a person; stop and say so.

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

- **`get_gate_status` records nothing; `evaluate_gate` records for life**, and a failed check of the
  Build gate counts toward the kill criteria. Read first, always.
- **Only the Build gate holds the build.** The five before it open on their own: what one is short of is
  worth saying and is never a reason not to go on. Never check with rows left before the gate, and never
  check the same thing twice with nothing new known about it.
- **Attended, the person decides; unattended, the boundary policy does.** An unattended run records a
  due check with nobody asked, and nothing else. Every other call this skill cannot make unattended is
  an escalation through `mentat-inbox`, never a question put in the reply.
- **A failed gate sends nobody back to the plan.** Untested is tested; refuted is decided. Never propose
  running an operation again to pass a gate.
- **A kill and opening a gate are a person's.** Never suggest a tool for either. To open a gate, give
  its `webUrl`: never recommend opening one that did not pass, and when the person wants to, say the
  gate will show that it did not. A kill is asked about only when the kill review is due; it is made in
  the settings of the project, at its `webUrl` (`get_project`).
- **Report by code, with what it is and its title**: a hypothesis by its code and its sentence, and
  whether it holds, is refuted or is untested, as the tool answered it.
