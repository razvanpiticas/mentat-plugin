---
name: "mentat-update"
description: "Update the plugin: moves the installed Mentat plugin to the version published on the public mirror, and reports what changed. Use when asked to update, upgrade or refresh Mentat, the Mentat plugin or the Mentat skills, when a Mentat tool is missing or behaves unlike its documentation, or when the tools the server reports disagree with what the skills describe."
allowed-tools: "Bash, mcp__plugin_mentat_mentat__server_info"
---

# Updating Mentat

This plugin is published from Mentat's own repository to a public mirror, and every harness installs
it from there. Nothing arrives on its own unless the harness was told to look, so a skill that
disagrees with the server is almost always a plugin that was never refreshed.

Run this whole file top to bottom. It is one act, not a menu.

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

Here `mentat-agent` boots the agent and hands you the session; nothing below calls a Mentat tool but
`server_info`, and nothing carries the run's id. The one exception to the boot: when `mentat-agent`
answers that the Mentat server cannot be reached or signed in to, the update goes on without it,
because an out-of-date plugin is the usual cause and this file is the repair. Say so in the report.

## 1. Find out whether there is anything to do

The published version is the `version` field of the manifest on the mirror's default branch:

```bash
# One HTTPS GET, no credentials, no gh CLI. Answers something like 0.2.0+e50c0e722efd.
curl -fsSL https://raw.githubusercontent.com/razvanpiticas/mentat-plugin/main/plugins/mentat/.claude-plugin/plugin.json | grep '"version"'
```

The installed version is in this plugin's own manifest, which the harness points at:

```bash
# CLAUDE_PLUGIN_ROOT is set for every command this plugin runs. Empty means the skill is loaded
# from somewhere other than an installed plugin, so there is no install to compare against.
cat "$CLAUDE_PLUGIN_ROOT/.claude-plugin/plugin.json" | grep '"version"'
```

The two strings are compared for equality, not ordered — the part after `+` is the source commit the
build was made from, so any difference at all means the installed copy is behind.

**Equal strings mean stop.** Say so and do nothing else. Reinstalling an identical version churns the
harness's cache and proves nothing.

## 2. Install the published version

Two commands, in this order. The first is the one that is usually missing: the marketplace is a git
clone on this machine, and it is never refreshed by installing or by reloading.

```bash
# Refresh the local clone of the marketplace, then move the plugin onto what it now holds.
claude plugin marketplace update mentat-plugins
claude plugin update mentat@mentat-plugins
```

Then tell the user to run `/reload-plugins`. Claude cannot reload the plugin it is
running inside; the harness reloads it, and until it does the old skills are still the loaded ones.

### 2.1 Offer to make this the last time

One key in the user's own `~/.claude/settings.json` makes Claude Code refresh the marketplace after
each session starts and say when to reload, so nobody has to run this again. Anthropic's own
marketplaces have it on by default; every other marketplace, this one included, has it off, which is
why nothing happened on its own.

Read the file first and check whether `mentat-plugins` under `extraKnownMarketplaces` already has
`"autoUpdate": true`. **If it does, say nothing about this and go to step 3** — offering a setting
somebody already has is noise.

Otherwise ask, and say plainly that it means editing their settings file.
STOP and call the AskUserQuestion tool to clarify. On yes, edit the file yourself:

```json
{
  "extraKnownMarketplaces": {
    "mentat-plugins": {
      "source": { "source": "github", "repo": "razvanpiticas/mentat-plugin" },
      "autoUpdate": true
    }
  }
}
```

**This is the user's own configuration, and everything else in it must survive.** Read it, add only
what is missing, write it back, and read it once more to confirm it is still valid JSON. Three
things go wrong here:

- **`extraKnownMarketplaces` already exists** with other marketplaces in it. Add the `mentat-plugins`
  entry beside them. Never replace the object.
- **`mentat-plugins` is already there** without `autoUpdate`. Add the one key; leave its `source`
  exactly as it is, because that is what the user installed from.
- **The file does not parse, or does not exist.** Stop and tell them. Do not create or repair a
  settings file to add a convenience setting — a broken `settings.json` breaks every session.

On no, drop it and do not raise it again this session.

## 3. Say what actually happened

Report the version it moved from and to, and name the reload the user still owes. An update that is
installed but not reloaded looks exactly like an update that did not happen, and the user is the only
one who can tell the difference from the outside.

If a command failed, give its output rather than a summary of it. The two failures worth naming:

- **The marketplace is not registered.** Nothing to update; the plugin was installed some other way,
  or under another marketplace name. Install it as the mirror's README describes rather than
  guessing at a name.
- **The refresh succeeded and the version did not move.** The publish has not finished. Mentat's
  workflow mirrors within about a minute of a push; wait and run this again.

## What this does not do

It does not touch the Mentat server, the canvas, or any project data — it only replaces the files
this plugin installed. `server_info` is the check for whether the *server* is reachable and current,
and it answers with the deployment that responded. When the tool list it reports disagrees with what
any skill says, the tool list is right and this file is what needs running.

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
