---
name: "mentat"
description: "The front door to Mentat and the connection under every other Mentat skill. Invoked with nothing, it signs in, wakes the venture's Chief Executive, says where the venture stands and what happened last, proposes the one thing that should happen next, and offers everything else Mentat can do. Use when the person types the Mentat command alone, asks \"where do we stand\", \"what's next\", \"what can you do\", or for a menu; when a Mentat tool refuses a call; or when connecting a harness to the Mentat server."
argument-hint: "[nothing — the menu] or [what to do]"
allowed-tools: "mcp__plugin_mentat_mentat__server_info, mcp__plugin_mentat_mentat__list_portfolios, mcp__plugin_mentat_mentat__list_projects, mcp__plugin_mentat_mentat__create_project, mcp__plugin_mentat_mentat__create_goal, mcp__plugin_mentat_mentat__record_goal_measurement, mcp__plugin_mentat_mentat__get_project, mcp__plugin_mentat_mentat__get_roadmap, mcp__plugin_mentat_mentat__get_ideation, mcp__plugin_mentat_mentat__list_agents, mcp__plugin_mentat_mentat__boot_agent, mcp__plugin_mentat_mentat__get_project_state, mcp__plugin_mentat_mentat__get_gate_status, mcp__plugin_mentat_mentat__list_work_items, mcp__plugin_mentat_mentat__list_runs, mcp__plugin_mentat_mentat__list_activity, mcp__plugin_mentat_mentat__get_block, mcp__plugin_mentat_mentat__start_run, mcp__plugin_mentat_mentat__get_canvas, mcp__plugin_mentat_mentat__record_project_insight, Bash(node -p *), PowerShell(node -p *)"
---

# Mentat

Mentat's MCP server fronts the product's BusinessIntelligence service. It holds no database of its
own: every tool call is an HTTP call to a service that already enforces the product's own rules,
made **as the person using Claude** rather than as a service account.

That is the fact everything else follows from. The server never sees more than the caller does, so
a tool that refuses is usually reporting the caller's own access rather than a fault.

**A task typed after the command is routed before anything else is done**, as
[The front door](#the-front-door) says: every task goes through `mentat-agent`, a question as much as
a write, and nothing goes straight to another skill — not even when that skill's description names
the task, as `mentat-operation`'s names a row of the plan. The first skill invoked for any task is
`mentat-agent`, even when you already know which skill will do the work: that skill is invoked from
inside `mentat-agent`, after the boot, never from here. Nothing is read or written in a session
before the agent is booted, except the portfolios and projects step 2 reads, the new project it
creates when the person asks for one, and that project's mission.

## Connecting

The server ships with this plugin. Enabling the plugin registers it and starts the sign-in flow —
there is nothing to add by hand. A browser opens once; after that the token is refreshed silently.

Sign-in is OAuth against the Keycloak realm at `keycloak.quantarcane.io`, using the public client
`mentat-public-client` and the loopback callback on port `8125`. Both halves are fixed: a different
port is a redirect-uri mismatch, not a preference.

**Call `server_info` first when anything is wrong.** It answers without touching any downstream
service, so it separates "the server is unreachable or I am not signed in" from "the server is fine
and the call was refused".

## The front door

`/mentat:mentat` with nothing after it is the way in for somebody who does not know what to ask.
Named with a task instead — after the command, or as the answer to step 2 or step 7 — the task skips
the status and the menu and goes one way, whatever it is: through `mentat-agent`. Pick the project as
step 2 says when it is not known, boot the CEO as step 3 says, and hand it the task as it was made.
A skill whose description seems to match the task is not the route: that skill is reached from
inside `mentat-agent`. The research tools are still checked after sign-in; the offer to set up the
missing ones waits until the task is done.

- **A question** — "what is KR-01 tied to", "what do we know about pricing", "is there already a
  hypothesis like this" — `mentat-agent` hands to `mentat-search` inside the booted session. Do not
  answer it here from `get_block` or the brief: which instrument answers is that skill's rule, and its
  answer names the one it used.
- **Work that writes** — running a row of the plan, the plan and "advance", the gates, the linker,
  the distiller, a canvas write — `mentat-agent` invokes the skill that does the work; the run —
  opened by `mentat-agent`, or by `mentat-operation` for a row of the plan — carries the agent's id,
  every write carries the run's id, and the run ends with its links typed.
- **The routines menu and the plugin update** — `mentat-agent` hands to `mentat-routines` or
  `mentat-update`; the routine tools take no run id, so switching a routine on stays the person's act.

A skill invoked from here instead works with no agent booted: a write is recorded as the person's,
outside the agent's run, and nothing types its links.

Seven steps, in this order, and every one of them reads before it says anything.

1. **Sign in.** Call `list_portfolios`. A 401 means sign in again, as [Connecting](#connecting) says;
   a 403 is explained, not retried; any other refusal — `server_info` first, then
   [Reading a refusal](#reading-a-refusal). Nothing else is called until this answers. Then check
   which research tools this session has, as [Research tools](#research-tools) says.
2. **Pick the project.** `list_projects` for every portfolio `list_portfolios` answered. Keep both
   identifiers the reads answered: the portfolio's and the project's. `list_runs` takes both.
   - **No portfolio.** Stop here. Say: "Your organisation has no portfolio, and every project lives in
     one. Create it in Mentat in the browser, under Business Intelligence, Portfolios, then run me
     again." The first portfolio is made with the organisation, so this is an organisation made
     before that, or one whose portfolios were all deleted.
   - **Exactly one project in all of them, and the person named none.** Take it, say which, and add
     "Say 'new project' to start another one instead."
   - **Otherwise.** List every project by name with its tier, under its portfolio's name when there is
     more than one portfolio, then "A new project" as the last choice, and ask. With no project at all,
     "A new project" is the only choice. STOP and call the AskUserQuestion tool to clarify.

   Never pick for the person; a status of the wrong venture is worse than a question.

   **A new project**, when the person picks it or asks for one:
   1. **The portfolio.** One portfolio: take it and say which. Several: list them by name with their
      description and project count, and ask which one the project lives in. STOP and call the AskUserQuestion tool to clarify.
   2. **Ask, in one round:** the project's name, unique within the portfolio; what the business is,
      in a sentence or two of the person's own words (they may skip it); "New idea or existing
      business?"; and the time zone its routines run in, offering this machine's zone
      (`node -p "Intl.DateTimeFormat().resolvedOptions().timeZone"`) for them to confirm or change.
      STOP and call the AskUserQuestion tool to clarify. Never guess any of them. Why: the existing-business answer picks the route
      every later session follows, and a routine's cron line means nothing until it says whose
      morning it is.
   3. **The mission**, as [Setting the mission](#setting-the-mission) says: where the business wants to
      be, and by when, and for an existing business where it stands today.
   4. **Create it.** `create_project` with the portfolio's identifier and the four answers, with no
      `runId`: no agent is booted yet, so the project is the person's own write. A refused name is
      asked again; a 403 means the person may not manage projects, which their administrator grants.
      Then write the mission, as [Setting the mission](#setting-the-mission) says.
   5. **Go on** to step 3 with the new project. The brief of a project born a moment ago is mostly
      empty, so the status is short and the next action is the plan's first step.
3. **Boot.** `list_agents` for the project; boot the agent named "CEO" — every organisation is born
   with one — through the `mentat-agent` skill, which calls `boot_agent` and reads the brief in its
   order. When there is no agent called CEO, boot the one shared agent the list answers; when the list
   is empty, say so and continue as the signed-in person with `get_project_state` instead. Do not call
   `get_project_state` as well as `boot_agent`: the brief carries the same section.
4. **Status.** Five lines, each read from the brief or from one more call, never invented — the fields
   are in [reference/front-door.md](reference/front-door.md):
   - where the venture stands: tier, status and overall confidence (`get_project`), the mission's
     latest number against its target and deadline, or "no measurement yet" (the brief);
   - the plan: the row last finished, the one in flight or next, where the gate a person opens next
     stands (the brief's plan position): the Build gate closed with how many rows are left before it
     and how many of its hypotheses hold (`get_gate_status`), due, or passed and waiting for the person
     (the project's status);
   - what happened last: the changes since the CEO's last run, from the brief, in one sentence — who
     wrote what, by reference code — and the last three runs with their one-line summaries
     (`list_runs`, page size 3); `list_activity` only when the brief says its delta was truncated;
   - what waits for the person: the inbox count from the brief, the open work, the answers given since
     the last run;
   - what is open on the canvas: which blocks are still empty, open questions, top risks, hypotheses by
     status, running experiments, open contradictions — counts, from the brief.
5. **The research tools.** When some are missing and not set aside, say what they would add and offer
   to set them up, as [Research tools](#research-tools) says.
6. **The next action.** One sentence, from the next-action rule in
   [reference/front-door.md](reference/front-door.md), naming the skill that does it and asking whether
   to do it now.
7. **The menu.** The lines in [reference/front-door.md](reference/front-door.md), verbatim, then do
   what the person picks the way a named task goes, above: through the CEO booted in step 3, a
   question as much as a write. A line marked "not in this version yet" answers one
   sentence and shows the menu again.

The whole thing is read-only on Mentat, with two exceptions: the project `create_project` makes in step
2 when the person asks for a new one, and the mission of a project that has none, as
[Setting the mission](#setting-the-mission) says. Nothing else is written there, no run is opened, until the
person picks something; then the run is opened through `mentat-agent`, never by a method skill invoked
from here. The one file it may write is the local one that remembers a "not now" on the research tools.

## Setting the mission

Every project needs a mission before its first step runs: the scan and the idea are anchored on it.
It is set when a project is created, and set here when the brief's `mission` is null — then it is the
next action, before any other.

1. **Ask** "Where do you want <project> to be, and by when?" — in the person's words: "$1 million a
   year in three years", "€5,000 a month by the end of 2027". For an existing business, also ask where it
   stands today on that number. STOP and call the AskUserQuestion tool to clarify.
2. **Show it back as a goal that can be checked**, one line: what it counts, the unit, the target, at
   least or at most, the deadline — "Revenue, EUR per month, at least 5,000, by 2027-12-31" — and say
   that the mission and roadmap review refines it once the idea is stated, and again once the money model
   is written. Ask whether it stands. A mission with no number or no date is asked again, never
   guessed.
3. **Write it**, after the yes, as the person's own goal, with no `runId`: `create_goal(projectId,
   title, description?, metric: { name, unit, target, direction }, deadline)` with no parent. For an
   existing business, then `record_goal_measurement` with today's figure, today's date and the person
   as its source.

Why: the mission is the person's ambition, and only they can say it; everything the plan does traces
up to it.

## Research tools

Desk research turns guesses into quoted, linked citations on the statements they back, so canvas
entries can be `Reported` instead of `Inferred`. Seven tools help with it: agent-reach, ScrapeCreators, Firecrawl, Treg,
last30days, and a browser for the pages that refuse every fetch — playwright-cli, and on Claude Code
the Claude in Chrome extension; what each is good for, and the order a blocked page tries them in, is
in `mentat-operation`'s research-tools reference. Research works without
any of them, through the agent's own web search and fetch; they only add depth: quoted posts,
transcripts, comments, counts. Mentat has no affiliation with any of these tools or their providers:
they are third-party options the founder may choose to install and pay for.

1. **Check every session.** Run the check in [reference/front-door.md](reference/front-door.md) and
   look at this session's own tools and skills for the rest. Never store what was found. Why: a tool
   installed or removed since the last session makes a stored answer wrong.
2. **Offer what is missing.** For each missing tool the person has not set aside in the last 30 days,
   one line on what it adds, from [reference/front-door.md](reference/front-door.md); say that
   ScrapeCreators, Treg and Firecrawl spend the person's own credits; offer to set them up.
   STOP and call the AskUserQuestion tool to clarify.
3. **Set up on yes**, with the steps in [reference/front-door.md](reference/front-door.md). A key is
   typed by the person into their own environment or file, never pasted into the chat.
4. **On "not now"**, record the date for each tool offered, and nothing else, in the local file the
   reference names. Ask again about that tool after 30 days, or at once when the person asks.
5. **A session a routine fired never asks.** It uses what is there.

Pass what was found to the skill that does the work, so it does not check again.

## What access means here

Two permissions gate everything:

| Permission | Covers |
| --- | --- |
| `mcp:tools.read` | Every tool that only reads |
| `mcp:tools.write` | Every tool that changes something |

They are granted through Mentat's own roles screen, per tenant, like every other permission in the
product. A session where reads succeed and writes answer 403 is a role problem, not a connection
problem — and re-authenticating does not fix it, because the token has to be minted again *after*
the role is granted.

Project calls use the organisation selected in your token. World findings are shared across
organisations and require current membership. Keep private project details out of world searches.

## The tools

The member catalogue has 226 tools. Six read published world findings and their evidence.
Two read the blog and wiki at mentat.business through Kyiaku's Articles service
(the `mentat-search` skill uses them). One reports your tool inventory.
BusinessIntelligence provides fifty-one reads (portfolios,
projects, where a project stands, the canvas, one block by code, one entry whole, one customer segment, one value
proposition by its sections, our product and its features, one competitor's record, the idea, one hypothesis, one experiment, the method cards, one procedure of the method
catalogue, a project's plan, its runs, its agents, routines and goals, its learnings, its board, its
change log, its decision ledger, what a scan of the world does today, what is new in the world since the last one, what the scans saw and what they watch, and the three ways of finding a row nobody knows the code of) and
one hundred and sixty-five writes (entries — our product, its features and sub-features among them —, segments and their parts, end user profiles and
personas, value maps, the design of our value proposition and fit, competitors, their records and the Strategy Canvas, the idea, hypotheses, experiments, evidence, questions, risks, ideas,
contradictions, insights, the plan's rows, runs, gates, agents, routines and goals, the
board's jobs, escalations, messages and decisions). The full table with permissions and which tools take which version
is in [reference/tools.md](reference/tools.md). **How to use them — which kind, which fields, what
order BusinessIntelligence enforces — is the `mentat-canvas` skill; load it for any read or write on a
canvas or a plan.** Being one of the organisation's agents and working its board is the `mentat-agent`
skill.

`server_info` reports the tool list; when it disagrees with this file or any document, it is right.

## Reading a refusal

A refused call names the arguments at fault and says whether retrying is worth anything. Read it
rather than resending the same call.

- **The refusal names an argument** — fix the argument and retry once.
- **The refusal is a 403** — a permission or tenant problem. Retrying cannot fix it. Tell the user
  which permission is missing.
- **The refusal is a 401** — the token expired or was never minted. Sign in again.
- **The refusal is a CONFLICT naming a canvas version** — the canvas moved under you. Re-read
  and resend with the version it names; the `mentat-canvas` skill explains the version rule.
- **The refusal is a CONFLICT naming a roadmap version** — somebody else changed the project's plan.
  That is a different number from the canvas version: re-read with `get_roadmap` and resend with the
  one it names.
- **The refusal is a CONFLICT naming an ideation version** — somebody else changed the project's idea.
  That is a third number of its own: re-read it with `get_ideation` and resend with the version it
  names.
- **The refusal is a CONFLICT naming `runId`** — the run you are working inside was ended, paused or
  opened by somebody else, so nothing was changed. Every other call carrying that run is refused the
  same way. Stop working it, say so, and `start_run` a new one before writing anything else.
- **The refusal is a CONFLICT quoting a rule of the business model** — the call is not allowed in the
  canvas's current state. Change what you asked for; do not resend.
- **The refusal says a downstream holds nothing at that address** — an id or a code named nothing.
  Read what exists and address it by what the read answered.

A refusal that fits none of these is worth a question rather than a second attempt.
STOP and call the AskUserQuestion tool to clarify.

For symptoms that survive a retry, read
[reference/troubleshooting.md](reference/troubleshooting.md).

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

**Never invent a tenant.** No tool takes a tenant argument, and none should — the tenant comes from
the token. A call that appears to need one is a sign the wrong tool was chosen.

**Do not cache what a read returns across turns.** It is live state that another person in the
same tenant can change between calls, and every write is checked against the canvas version you
last read.

**A write is not confirmed until the tool says so.** Every write returns the row it wrote; if the
call refused, nothing was written unless the message says otherwise, and reporting otherwise to
the user is worse than reporting the failure.
