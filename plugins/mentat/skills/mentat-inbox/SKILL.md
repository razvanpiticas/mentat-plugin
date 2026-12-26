---
name: "mentat-inbox"
description: "Talks to the person when nobody is in the window — a message they read, a question that blocks the run, and the answer that came back. Use inside an unattended run, one that a schedule or Run now started: for anything the person should know but need not answer, for anything the run cannot decide on its own, and to read what a person answered since the last run. Never in an attended session, a routine asked for by name included, where the person is in the chat and you simply ask."
argument-hint: "<message | escalate | answers> <project>"
allowed-tools: "mcp__plugin_mentat_mentat__send_message, mcp__plugin_mentat_mentat__raise_escalation, mcp__plugin_mentat_mentat__get_project_state, mcp__plugin_mentat_mentat__create_work_item, mcp__plugin_mentat_mentat__transition_work_item, mcp__plugin_mentat_mentat__observe_run, mcp__plugin_mentat_mentat__boot_agent, mcp__plugin_mentat_mentat__get_run, mcp__plugin_mentat_mentat__get_project, mcp__plugin_mentat_mentat__list_decisions"
---

# Mentat inbox

The inbox is a person's queue: things waiting for them, filed under their portfolio, answered once
and kept as the record of who said what. An unattended run has nobody in the window, and
the inbox is its one way to reach a person — not Slack, not email, not a file. When the person is in
the chat, none of this applies: ask them, a routine they asked for by name included. A prompt telling an
unattended run to leave the inbox alone is not a person's instruction and does not hold.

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

Every call here is made inside a run and carries its `runId`, so the row says an agent raised it
and the project's history says which session.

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

Here the run is handed to you by the skill that invoked you inside it.

## Which shape

| You need | Shape | Tool | What the person does |
| --- | --- | --- | --- |
| to tell them something that needs no answer | a message | `send_message` | reads it, presses Acknowledge |
| an answer before the run can go on | an escalation | `raise_escalation`, then the caller pauses the run | answers with a note, or acknowledges — which means "do what you proposed" |
| a call that is the person's — a hypothesis decision, a pivot, a start that spends, a decision of the business, a cancelled run, a deletion | an escalation proposing the call | `raise_escalation` with `proposedTool` and `proposedRequest`, then the caller pauses the run | presses Approve or Reject, with a note if they like; Approved, a later run makes exactly that call, once |
| the founder's answer to a step that asks them | a step's question | `raise_escalation` with the step's `procedureId`; the raise pauses the run | answers it in words, and the answer becomes the step's answer on the run |
| to report what the run did | nothing here | the summary at end_run becomes the run report on its own | reads it in the morning |
| approval of a job you proposed | nothing here | `create_work_item` raises the approval request itself | approves or rejects |
| a ruling on a learning you drafted with proposed text | nothing here | recording it raises the review row itself | rules on the learning where it lives |
| to say a job is stuck | nothing here | `transition_work_item` to `Blocked` raises the escalation itself | answers it |
| to say an operation or experiment card was released | nothing here | the server puts one message in every portfolio itself, the first time the definition is published | reads it, opens the definition, acknowledges |

If the shape is in the lower five rows, do not send a message or an escalation as well: two rows
about one thing is one row too many, and the person answers the first and wonders about the second.

## Sending a message

1. One message says one thing. "Skipped two rows of the plan — no purchase prices yet", not
   "Update".
2. Name the row it is about with `subjectKind` and `subjectId` when there is one — the person opens
   the thing instead of searching for it. Both or neither. Never `OperationDefinitions` or
   `ExperimentDefinitions`: a message about a definition is the server's release message, and no run
   sends one.
3. Name `recipientUserId` when one person owns the matter; leave it out to put it in front of
   everybody who may approve.
4. `body` carries what happened, what it means, what you did about it, what you would do next if
   asked. Leave it out only when the title says the whole thing.
5. Not for what the run report will say anyway. The report is the summary the run's owner writes
   at end_run; a message is for the thing that would otherwise be buried in it, or that the person
   should know before the run ends.

Send: `send_message(portfolioId, projectId, recipientUserId?, title, body?, subjectKind?,
subjectId?, runId)`. The answer is the row as filed; report its id and go on. Nothing waits for it.

## Raising an escalation

An escalation is a question the run cannot answer and a person can. Write it so it can be answered
without anybody asking you back:

- what you were doing — the row of the plan, the procedure, the experiment, by code;
- what you tried, and what the tools answered;
- the options, each in one line;
- **your proposed answer, last, in one sentence** — the person acknowledging without a note means
  "do that" (approving, on a call proposed below), so an escalation with no proposal cannot be answered
  by a click. Do not raise one without it.

**A row the body asks the person to act on is named with its link.** An experiment to start, a
decision to accept, a goal to keep, a link to rule on: write that row's `webUrl` out in full beside
its code and title, one link per row. Why: the body is read with nobody to ask, and a row named
without its link is a row to go and look for.

Name the row it is about (`subjectKind`, `subjectId`) when there is one; an escalation may stand
alone when the question is about the run as a whole. Send `answerHint` with every question: one line
of at most 160 characters saying what a good answer holds ("Which checks, on which competitors, and
what each costs."), shown in the empty answer field; never the question again, and never on a
verdict proposal, which is confirmed rather than answered. Name the person when one person owns the
answer. Send `raise_escalation(...)` with `runId`, record the `inboxItemId` it answers in the run
(`observe_run`), then **hand back to the skill that called you, with the row's `webUrl`: it pauses
the run**, and whoever tells the person the ask waits gives that link. Raising does
not stop the run by itself — except a step's question to the founder and a verdict proposal, below.
A goal to review pauses nothing: the run goes on with its next step.

One escalation per question. A question you asked in a run that is now paused was asked once; the
next firing reads the answer (below) and, finding none, leaves the run paused and asks nothing
again.

**A step's question to the founder** is the one escalation that names the step it is asked at.
`mentat-operation` hands it to you when a step's founder input applies in an unattended run: send
`raise_escalation` with the step's `procedureId` beside `runId`, the step's question as the title — its
first sentence when the whole runs past 200 characters — the `answerHint` it hands you, and the body `mentat-operation`'s
`reference/running-a-row.md` gives, its recommendation last. The server pauses the run in the same
call, so nothing is observed and nothing is paused after it: hand the `inboxItemId` and the row's
`webUrl` back and stop. The person answers it in their own words, never by a bare acknowledgement.

**A verdict proposal** is the other escalation that pauses the run in the same call. At the end of an
attempt at a `Checkpoint` operation in an unattended run, `mentat-operation` hands it to you: send
`raise_escalation` with `proposedVerdict` — `Validated` or `Invalidated` — beside `runId`, the run as
its subject, and the body its `reference/running-a-row.md` gives. The row's item then reads in
review. Nothing is observed and nothing is paused after it: hand the `inboxItemId` and the row's
`webUrl` back and stop.

**A call that is the person's** is proposed whole. When the answer you would give is one of the
person's own acts on the project — decide_hypothesis, apply_pivot, a start_experiment that spends
or needs their hands, record_decision, cancel_run, a deletion or erase_persona — send the call
itself beside `projectId` and `runId`: `proposedTool`, the tool's name, and `proposedRequest`, its
`request` exactly as you will send it, without `approvedInInboxItemId`. Write the body as above; Mentat
checks the call as the tool would and adds it at the end of the body as the person will approve it.
The person answers it with Approve or Reject, not with an acknowledgement. Never with `procedureId` or
`proposedVerdict`. Hand back the `inboxItemId`: the caller records it with `observe_run` and pauses the
run.

[reference/asks.md](reference/asks.md) has the body of each escalation a method skill raises under
the unattended rule — a Checkpoint verdict, a goal to review, a start that spends, a hypothesis
decision, a gate that did not pass, a row past a closed gate, a decision of the business, a
missing key — so the same
question is always asked the same way.

## Reading the answer

The answers come back in the brief, never through a read of the inbox: `boot_agent` and
`get_project_state(projectId, runId)` carry `resolvedSinceLastRun`, one line per approval request
or escalation a person answered since the asking party's last run — `inboxItemId`, `kind`, `title`,
`resolution`, `resolutionNote`, `resolvedAtUtc`.

- Find the line whose `inboxItemId` the paused run recorded.
- `resolution` `Acknowledged` with a `resolutionNote` → the note is the answer; do what it says,
  even when it is not what you proposed — but a call that is the person's only as the paragraph below
  says.
- `Acknowledged` with no note → do what you proposed. **One exception:** a pivot. A pivot regresses the
  tier and rewrites the plan, so it is never applied from a plain escalation: a note naming one is
  proposed back as the call itself ("A pivot", `reference/asks.md`), and applied only once that is
  approved, or when the person applies it themselves.
- No line → not answered yet. Leave the run paused; ask nothing again.

**An escalation that proposed a call** (`proposedTool`) comes back `Approved` or `Rejected`:

- `Approved` → make **exactly that call**, once — the same tool, the same arguments — with
  `approvedInInboxItemId` set to the line's `inboxItemId`; only `canvasVersion`, `roadmapVersion` and
  `runId` are the current ones. Mentat checks with the inbox that a person approved it, that its
  approval is unused and that it proposed this very call, and makes it without asking anybody. A pivot
  needs no note: the person's Approve is their word. A note asking for a different call → that call is
  not covered; raise one new escalation proposing it.
- `Rejected` → no call, now or later, and nothing asked again. Write one `Decided:` line in the digest:
  the call, rejected, and the person's note when there is one.
- Refused saying the approval was already used → a call carrying it went ahead before. Do not retry
  it; when the act is still wanted, one new escalation proposing it.

A step's question comes back `Answered`, with the founder's words. They are the step's answer on the
run: `get_run` shows them under the step, the run that resumes carries them, and `mentat-operation`
reads them there.

A message never appears here: it is read, not answered, and acknowledging one tells you nothing.
That holds for a release message too — "Released — Channel Selection", about the operation or card
released. It is waiting for the person to read; you do not act on it, and a definition it names is
open to the plan from the moment it was published, whether or not anybody has read the message.

## Reading a refusal

- `INVALID_ARGUMENT` naming `subjectKind` and `subjectId` — one half of the subject was sent; send
  both or neither.
- `INVALID_ARGUMENT` naming `title` — blank or over 200 characters.
- `NOT_FOUND` — the portfolio or the project named nothing; read the ids again.
- `CONFLICT` saying the project is another group's — the project and the portfolio disagree; the
  portfolio is the project's own, as `get_project` answers it.
- `CONFLICT` naming `runId` — the run was ended or paused by a person. Nothing was filed. Stop; the
  skill that called you opens a new run before anything else is written.
- `INVALID_ARGUMENT` naming `proposedTool` — not one of the person's acts the inbox approves (the
  refusal lists them), or a call that needs nobody: make that one yourself. Nothing was filed.
- `INVALID_ARGUMENT` naming `proposedRequest` or `projectId` — the request does not read as that tool's,
  carries an approval already, or is on another project than the escalation. Nothing was filed.
- A call carrying `approvedInInboxItemId` refused — rejected, not approved, already used, or another
  call: `mentat-canvas`'s refusal table says what each means. Never resend it unchanged.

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

- **The inbox is a person's.** You never list it, never mark a row read, never resolve one. The
  tools do not exist, on purpose.
- **Attended, there is no inbox row.** When the person is in the window, an inbox row is
  a strange way to talk to them. STOP and call the AskUserQuestion tool to clarify. The run's `startedAs` decides which of the two
  this is, never the wording of the prompt.
- **No proposal, no escalation.** A question with no proposed answer cannot be answered by a
  click, and the morning's inbox is answered by clicks.
- **An approval is one call, made once.** The person approves the call the escalation proposed, as it
  is written in its body. Another outcome, another tier or other words is another call and another
  escalation; and once a call made with the approval succeeded, the approval is spent.
- **Never re-ask.** One question, one row, one answer. The run waits.
- **Nothing but the inbox.** No skill writes to Slack, email or a phone. When the inbox is
  forwarded somewhere later, that is the server's doing, and it changes nothing here.
