---
name: "mentat-routines"
description: "Routines: switch on, run now. The routines menu — what a Mentat project has scheduled, switching a routine on or off in both places it lives (the server row and this machine's scheduler), adding a new one, rescheduling one, and running one now by hand. Use when the person asks what runs on its own, wants the Heartbeat, the Nightly distiller or the Nightly linker switched on or off, wants a new scheduled job, or wants a routine run right now."
argument-hint: "[switch on | switch off | reschedule | new | run now] [routine name]"
allowed-tools: "mcp__plugin_mentat_mentat__list_portfolios, mcp__plugin_mentat_mentat__list_projects, mcp__plugin_mentat_mentat__get_project, mcp__plugin_mentat_mentat__list_agents, mcp__plugin_mentat_mentat__list_routines, mcp__plugin_mentat_mentat__get_routine, mcp__plugin_mentat_mentat__create_routine, mcp__plugin_mentat_mentat__update_routine, mcp__plugin_mentat_mentat__enable_routine, mcp__plugin_mentat_mentat__disable_routine, mcp__plugin_mentat_mentat__switch_project_scan, mcp__plugin_mentat_mentat__start_run, Bash(node *), PowerShell(node *), Bash(pnpm *)"
---

# Mentat routines

A routine is a row on the server: a name, a five-field cron line, the zone it is read in, the agent
it boots, and instructions written to that agent. **Mentat works out when it is due and which computer
runs it.** One computer runs it at a time, through Workbench or through this plugin. Through the plugin a
routine lives in two places: an entry in this computer's scheduler, and the row, which names this
computer. The entry asks Mentat before it does anything, so one that is out of date starts nothing.

Whoever has Workbench can tick the routine there instead. Workbench catches up on times it missed, which an
entry here never does.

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

Here `mentat-agent` boots the agent and hands you the session. The routine tools themselves take no
`runId`, so each call stays the person's: a schedule is set by somebody who has read it, and the
server refuses these calls when they arrive with a run.

## The menu

With no argument: find the project (`list_portfolios`, `list_projects`, or `get_project` when the
id is known), then `list_routines` and, on this machine, what is installed (below). Show one line per
routine — name · cron line · read in · who does it · on or off · next due · where it runs (`runner`: the
computer, and Workbench or plugin) · what came of it last (`last`) · installed here or not — then offer:
switch one on, switch one off, reschedule one, add one, run one now.

A routine that is on, with no `runner`, starts nowhere: "No computer runs this yet". An entry here for one
that is off or runs on another computer is refused every time. Say so on its line when you see either.

Every project is born with three, all switched off until a person reads them: **Heartbeat** (twice
a day: advances the plan by one row), **Nightly distiller** (folds the day's learnings), **Nightly
linker** (gives the day's inferred links their word).

## Switching a routine on

1. **The person reads it.** `get_routine` and show the instructions whole, with its schedule and its zone.
   A routine is switched on by somebody who has read it. Offer to change what does not fit (reschedule,
   below). Ask once whether to switch it on, on this computer. STOP and call the AskUserQuestion tool to clarify.
2. **Another computer runs it already?** The routine is on, its `runner` names a computer, and that is not
   this one as `schedule computer` prints it, or its `kind` is `Workbench`. Say "<computer> runs this now",
   and that its schedule, instructions and earlier runs stay as they are when it moves. Move it only on a
   second yes. Without it, stop: nothing has changed.
3. **The entry first.** `schedule computer` for this computer's id and name, then `schedule add` with this
   boot prompt, on one line, every value filled in:

   > Use the mentat-agent skill: scheduled start of routine <routine id> on computer <computer id>
   > "<computer name>". Boot the agent "<agent name>" on the project "<project name>" and run its routine
   > "<routine name>".

   A routine that names no agent has no agent to boot: end the prompt with `Run the routine "<routine
   name>" on the project "<project name>" as whoever is signed in.` instead.

   ```
   node "${CLAUDE_PLUGIN_ROOT}/cli/bin/mentat.mjs" schedule add --harness claude-code --routine <routineId> --computer <computerId> --name "<routine name>" --cron "<line>" --zone "<zone>" --project-dir "<this project's directory>" --prompt '<the boot prompt>'
   ```

   The entry runs `claude -p "<the boot prompt>" --permission-mode auto --permission-prompts none` in the
   project directory. Not `--bare`: bare mode loads no plugin and reads no sign-in.

   Not a scheduled task of the Claude Desktop app: Mentat cannot tell which computer it runs on. Not a
   cloud routine (`/schedule`): it runs on a clone with neither this machine's sign-in nor this project's
   server declaration. Not `/loop`: it dies with the session, or in seven days.

   On a harness with no verified way to run a prompt on its own — Cursor, Gemini CLI, OpenCode,
   OpenClaw, Hermes — nothing is installed and the routine is not switched on. Say so, and offer
   Workbench, or running it by hand (*run now*). Do not guess a command.

   The command writes a crontab line, or a Task Scheduler task on Windows, in the place of the one the
   routine may already have. It refuses a zone that is not this machine's: cron and Task Scheduler read the
   machine's clock, and a line cannot be moved between zones honestly. Then offer to set the routine's *Read
   in* to this machine's zone with `update_routine`, and install again. Any refusal here ends the switching
   on: Mentat has heard nothing yet, and whatever ran the routine before still does.
4. **Then Mentat.** `enable_routine(projectId, routineId, computerId, computerName, agent: "claude-code" |
   "codex")`, with `replacesComputerId: <the computerId its runner had>` when the person said yes to a move.
   It switches the routine on and gives it to this computer. **If Mentat refuses** with "This routine runs on
   <computer>.", another computer took it meanwhile: ask about the move as in step 2, and only on a yes call
   again with `replacesComputerId`. On a no, and on every other refusal, take the entry back at once with
   `schedule remove --routine <routineId>`, and give the person the sentence as it came. What ran the routine
   before still runs it.
5. **Run it once now** (below) before trusting the schedule. The first run proves the sign-in
   reaches a run nobody started by hand, and on Claude Code it is where the tool approvals are
   saved.

Report: on, installed as `<what the command printed>`, next fires at `<time>` in `<zone>`, with the
routine's `webUrl` as `enable_routine` answered it: it shows "Runs on <computer> · plugin" now. The computer
has to be on, awake and online at that time.

## Switching a routine off

`disable_routine`, then `schedule remove --routine <routineId>` when this computer has an entry. Nothing
starts from the first call on, on any computer: an entry left somewhere asks at its time and is refused
with "This routine is off."

## The Environment Scanner

It is the account's own routine, one for all projects, there from the account's first project on and born off.
The list of every project has it. `projects` names the ones it scans or, while it was never switched on, the ones
it will take when it is: every project with an idea that nobody took out, save the stopped and the archived
ones. `get_routine`, `enable_routine`, `disable_routine` and `update_routine` take it with the id of any project,
and change it for all of them: name `projects` before you ask for the yes.

- **Turn it on** as any routine, above. It names no agent. End its boot prompt with `Run the routine
  "Environment Scanner" on every project it is switched on for, one after another, as whoever is signed in.`
  With no project in `projects` it is not turned on. Say "No project yet.", and what gives it one: a project
  whose idea nobody wrote needs that first (`idea-hypothesis`), and one that was left out is included with
  `switch_project_scan`, on the person's yes. Then turn it on.
- **One project in or out of it**: `switch_project_scan`, not these tools. It never turns the routine on or off,
  and it is refused for a project with no idea, a stopped one and an archived one. A project that is stopped or
  archived later is left out from then on, and a stopped one is in it again once it is brought back. A project
  made after the scanner was switched on is not in it until somebody includes it.

## Rescheduling or editing

`update_routine` takes all five fields together — send the current values for what is not changing.
When the line or the zone changed and this computer runs the routine through the plugin, write its entry
again in the same breath: `schedule add` with the new line, which takes the old entry's place. An entry at
the old time is refused with "No scheduled time of this routine is due now." Workbench needs nothing: it
asks Mentat for the time. Everything the routine says is in `get_routine`; rewrite instructions the way the
seeded ones are written — [reference/writing-a-routine.md](reference/writing-a-routine.md).

## Adding a routine

Ask for the five: a name the project has not used; the agent it boots (`list_agents`; or none, to
run as whoever fired it); the five-field cron line — numbers, `*`, lists, ranges and steps only;
the IANA zone it is read in (ask; never take the server's, it has none); the instructions, written
to the agent in the second person, every step naming something that exists. STOP and call the AskUserQuestion tool to clarify.
`create_routine`; it is born switched off. Then the switch-on flow.

## Running a routine now

An agent holds one running run, so the session's own run is closed first: hand back to
`mentat-agent`, which invokes `mentat-linker` on it and ends it. Then the `mentat-agent` skill with the
project and the routine's name: its section "A routine asked for by name" runs it in this session; the run's
summary lands in the person's inbox as the run report. This is how "run the linker", "run the
distiller" and "run the heartbeat" are done by hand, and how a routine is tested once it is switched on.
Nothing about its schedule or its computer changes.

**A routine run by hand is still the routine's run**, and `start_run` carries its id — a routine that
is switched off still names the work, and this is the one way of running one that the schedule has
never run. What the run files, and where, is the same either way; the person being at the window adds
somewhere else to say it, and takes nothing away.

## Reading a refusal

- "This routine runs on <computer>." — another computer runs it. Say so, and move it only on the person's
  word, with `replacesComputerId`.
- "This routine is off." — an entry still asks for a routine that is off. Nothing started. Switch it on, or
  remove the entry.
- "No scheduled time of this routine is due now.", "This scheduled time already ran." — the entry asked at
  another time than the routine's, or something else ran it. Compare `schedule list` with `get_routine`.
- No refusal, but `last` says again and again "Computer was not available" for this computer while it was on —
  the entry never reached Mentat. One that an earlier version of this plugin wrote can't start under an
  account folder with letters such as `Ș`. Write it again with `schedule add`, and run it once now.
- `CONFLICT` naming the routine's name — the project already has one; pick another.
- `NOT_FOUND` on an agent — not one this project can boot; `list_agents` again.
- `INVALID_ARGUMENT` naming `schedule` or `timeZone` — the line does not parse, or the zone is not
  one the server knows; show the person the field.
- `400` saying only a person sets a project's schedule — the call was made inside a run. It never
  should be: this skill carries no `runId`.
- `schedule add` refusing the zone, a line Task Scheduler cannot express, a harness not on the PATH, or a
  prompt without the routine's and the computer's ids — the message says what to change;
  [reference/scheduler.md](reference/scheduler.md) has the limits.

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

- **Both places or neither.** The entry first, then Mentat; refused by Mentat, the entry goes again.
- **One computer runs it.** Moving it here takes a yes of its own.
- **Nobody switches on what they have not read.** `get_routine` first, always.
- **Never inside a run.** These are the person's calls.
- **Never guess the zone.** Ask, and refuse to install a line the machine would read in another.
- **On is not enough.** A routine that is on and that no computer runs starts nowhere.
- **An entry an earlier plugin wrote** names no computer, so it is refused once a computer runs the routine.
  Switch the routine on again here, and the entry is written over.
- **A first run by hand before a first run by schedule.**
