---
name: "mentat-routines"
description: "Routines: switch on, run now. The routines menu — what a Mentat project has scheduled, switching a routine on or off in both places it lives (the server row and this machine's scheduler), adding a new one, rescheduling one, and running one now by hand. Use when the person asks what runs on its own, wants the Heartbeat, the Nightly distiller or the Nightly linker switched on or off, wants a new scheduled job, or wants a routine run right now."
argument-hint: "[switch on | switch off | reschedule | new | run now] [routine name]"
allowed-tools: "mcp__plugin_mentat_mentat__list_portfolios, mcp__plugin_mentat_mentat__list_projects, mcp__plugin_mentat_mentat__get_project, mcp__plugin_mentat_mentat__list_agents, mcp__plugin_mentat_mentat__list_routines, mcp__plugin_mentat_mentat__get_routine, mcp__plugin_mentat_mentat__create_routine, mcp__plugin_mentat_mentat__update_routine, mcp__plugin_mentat_mentat__enable_routine, mcp__plugin_mentat_mentat__disable_routine, mcp__plugin_mentat_mentat__start_run, Bash(node *), Bash(pnpm *)"
---

# Mentat routines

A routine is a row on the server: a name, a five-field cron line, the zone it is read in, the agent
it boots, and instructions written to that agent. **The server never fires one.** This machine
does, and only if an entry for it exists in a scheduler here. So a routine lives in two places, and
switching it on means writing both — one without the other is a routine that never fires, or a
schedule the product shows as off.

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
routine — name · cron line · read in · who does it · on or off · last fired · installed here or
not — then offer: switch one on, switch one off, reschedule one, add one, run one now.

Every project is born with three, all switched off until a person reads them: **Heartbeat** (twice
a day: advances the plan by one row), **Nightly distiller** (folds the day's learnings), **Nightly
linker** (gives the day's inferred links their word).

## Switching a routine on

1. `get_routine` and show the instructions whole. The person reads them and says yes; a routine is
   switched on by somebody who has read it. Offer to change what does not fit (reschedule, below).
   STOP and call the AskUserQuestion tool to clarify.
2. **Server first:** `enable_routine`. `CONFLICT` "already switched on" means somebody did it, or
   the entry is what is missing: go on to step 3 either way.
3. **Then this machine.** The entry runs the harness on its own with the boot prompt, in this
   project's directory:

   > Use the mentat-agent skill: boot the agent "<agent name>" on the project "<project name>" and
   > run its routine "<routine name>".

   Two ways, and ask which applies:

   **In the Claude Desktop app** — create a local scheduled task by asking for it in this session:
   name `Mentat <project> <routine>`, the schedule from the cron line, the boot prompt as the
   instructions, this project as the folder, permission mode auto. Desktop fires it while the app is
   open and the machine awake, catches up one missed run on wake, and shows each run under
   *Scheduled* in the sidebar. Afterwards press *Run now* on the task once and answer its permission
   prompts with *always allow*, or the scheduled runs stall on the first tool.

   **In a terminal** — install an operating-system entry:

   ```
   node "${CLAUDE_PLUGIN_ROOT}/cli/bin/mentat.mjs" schedule add --harness claude-code --routine <routineId> --name "<routine name>" --cron "<line>" --zone "<zone>" --project-dir "<this project's directory>" --prompt "<the boot prompt>"
   ```

   It writes a crontab line on macOS and Linux, or a Task Scheduler task on Windows, that runs
   `claude -p "<the boot prompt>" --permission-mode auto --permission-prompts none` in the project
   directory. Not `--bare`: bare mode loads no plugin and reads no sign-in.

   Not a cloud routine (`/schedule`): it runs on a clone with neither this machine's sign-in nor this
   project's server declaration. Not `/loop`: it dies with the session, or in seven days.

   On a harness with no verified way to run a prompt on its own — Cursor, Gemini CLI, OpenCode,
   OpenClaw, Hermes — print the routine's cron line, its zone and the boot prompt, and say: "install
   this in a scheduler of your own that starts <harness> with that prompt; until then, run it by
   hand with *run now*". Do not guess a command.

   The command refuses a zone that is not this machine's: cron and Task Scheduler read the machine's
   clock, and a line cannot be moved between zones honestly. Then offer to set the routine's *Read
   in* to this machine's zone with `update_routine`, and install again.

4. **If step 3 fails**, `disable_routine` and say so: a routine that is on and not installed is one
   nobody notices never fires.
5. **Run it once now** (below) before trusting the schedule. The first run proves the sign-in
   reaches a run nobody started by hand, and on Claude Code it is where the tool approvals are
   saved.

Report: on, installed as `<what>`, next fires at `<time>` in `<zone>`.

## Switching a routine off

This machine first — remove the entry (`schedule remove --routine <routineId>`, or delete the
Desktop task, or tell the person which line to remove on a harness with no command) — then
`disable_routine`. In that order: if the second fails, the routine is on but not installed, which
never fires; the other way round is a schedule the product shows as off and still runs.

## Rescheduling or editing

`update_routine` takes all five fields together — send the current values for what is not changing.
When the routine is switched on and the line or the zone changed, reinstall the entry in the same
breath: `schedule remove` then `schedule add`, or edit the Desktop task. Everything the routine says
is in `get_routine`; rewrite instructions the way the seeded ones are written —
[reference/writing-a-routine.md](reference/writing-a-routine.md).

## Adding a routine

Ask for the five: a name the project has not used; the agent it boots (`list_agents`; or none, to
run as whoever fired it); the five-field cron line — numbers, `*`, lists, ranges and steps only;
the IANA zone it is read in (ask; never take the server's, it has none); the instructions, written
to the agent in the second person, every step naming something that exists. STOP and call the AskUserQuestion tool to clarify.
`create_routine`; it is born switched off. Then the switch-on flow.

## Running a routine now

An agent holds one running run, so the session's own run is closed first: hand back to
`mentat-agent`, which invokes `mentat-linker` on it and ends it. Then use the `mentat-agent` skill
with the agent, the project and the routine's name. It reads the
routine with `get_routine`, opens a run naming the routine, and follows the instructions; the run's
summary lands in the person's inbox as the run report. This is how "run the linker", "run the
distiller" and "run the heartbeat" are done by hand, and how a routine is tested before it is
scheduled.

**A routine run by hand is still the routine's run**, and `start_run` carries its id — a routine that
is switched off still names the work, and this is the one way of running one that the schedule has
never run. What the run files, and where, is the same either way; the person being at the window adds
somewhere else to say it, and takes nothing away.

## Reading a refusal

- `CONFLICT` "already switched on" / "already switched off" — the server is where you wanted it;
  check the entry on this machine instead.
- `CONFLICT` naming the routine's name — the project already has one; pick another.
- `NOT_FOUND` on an agent — not one this project can boot; `list_agents` again.
- `INVALID_ARGUMENT` naming `schedule` or `timeZone` — the line does not parse, or the zone is not
  one the server knows; show the person the field.
- `400` saying only a person sets a project's schedule — the call was made inside a run. It never
  should be: this skill carries no `runId`.
- `schedule add` refusing the zone, or a line Task Scheduler cannot express — the message says
  what to change; [reference/scheduler.md](reference/scheduler.md) has the limits.

**A code is never said alone.** The person has not learnt Mentat's codes. Whenever you name a row to
the person — in the chat, in a question, in an inbox message, in a comment, in a run's summary — say what
it is, then the code in brackets, then its title: the goal (G-02) "20 organisations pay by mid-2027",
the customer segment (CS-04) "Solo founders who build with coding agents", the hypothesis (H-CS-002)
"Founders lose track of work between agent sessions", the task (W-12) "Enter the monthly running
costs". G is a goal (G-01 the mission), H a hypothesis, T an experiment, E a piece of evidence, Q a
question, R a risk, IDEA an idea, W a task or another item on the board, DEC a decision; an entry's
code starts with its block's: CS Customer Segments, VP Value Proposition, CH Channels, CR Customer
Relationships, RS Revenue Streams, CO Cost Structure, KR Key Resources, KA Key Activities, KP Key
Partners, CL Competitive Landscape, MM Market Mechanics, ID Innovation and Dislocation. Name a block by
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

- **Both places or neither.** On: server, then machine. Off: machine, then server.
- **Nobody switches on what they have not read.** `get_routine` first, always.
- **Never inside a run.** These are the person's calls.
- **Never guess the zone.** Ask, and refuse to install a line the machine would read in another.
- **The server never fires anything.** A routine that is on and has no entry here is silent.
- **A first run by hand before a first run by schedule.**
