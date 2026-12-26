---
name: "mentat-linker"
description: "Gives the links the server drew between rows that read alike their meaning — type the links with the word that fits, its direction, and for increases and decreases how much. Use it before end_run on the rows a run wrote, nightly over the whole project when the Nightly linker routine fires or a person asks for it by name (\"run the nightly linker on <project>\"), and when a person says \"type the links\" or asks what the related links mean. It never confirms or rejects a link and never merges two rows: those are a person's, each reached by the link's own address."
argument-hint: "<project> [runId]"
allowed-tools: "mcp__plugin_mentat_mentat__list_untyped_links, mcp__plugin_mentat_mentat__type_link, mcp__plugin_mentat_mentat__get_block, mcp__plugin_mentat_mentat__get_neighbours, mcp__plugin_mentat_mentat__get_customer_segment, mcp__plugin_mentat_mentat__get_value_proposition, mcp__plugin_mentat_mentat__get_product, mcp__plugin_mentat_mentat__get_competitor_record, mcp__plugin_mentat_mentat__get_hypothesis, mcp__plugin_mentat_mentat__get_experiment, mcp__plugin_mentat_mentat__get_run, mcp__plugin_mentat_mentat__observe_run, mcp__plugin_mentat_mentat__get_project, mcp__plugin_mentat_mentat__list_projects, mcp__plugin_mentat_mentat__list_portfolios"
---

# Mentat linker

The server embeds every piece of canvas text and draws a `related` link between two pieces that
read alike. That link is a distance, not a meaning: it says the two rows are near, not that one
depends on the other. Giving it a word needs a language model, and the server runs none — so the
word is yours to give, through this skill, and through nothing else in the plugin.

Every call here is made as the signed-in person; the connection is the `mentat` skill's job. Every
`type_link` carries the `runId` you were handed, so the project's history says which session gave
the link its word.

## Two triggers, one loop

| Trigger | Who invokes you | What you list | What you hand back |
| --- | --- | --- | --- |
| A run is ending | the skill that opened it, before its end_run | `list_untyped_links(projectId, runId)` — only the links touching rows that run wrote | one line per link typed, for that skill's report |
| The Nightly linker routine runs, on its schedule or because a person asked for it by name | `mentat-agent`, inside the run it opened naming the routine | `list_untyped_links(projectId)` — the whole project's backlog, page by page | the digest, for the summary `mentat-agent` writes at end_run |

You open no run and end none. In session you work inside the caller's run; for the routine, which the
lines below call nightly whatever the hour, you work inside the agent's. The nightly pass is how text a person typed in the browser during the day, where no
model was present, gets its meaning.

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

Here the run `mentat-agent` opens carries the routine's id when a routine is named — "run the nightly
linker on Shop" names it, and that run's `startedAs` is `Session` — and a run opened
for this pass is the nightly shape: list the whole project, without `runId`, and hand the digest back.
Step 1 never starts without a run id, and start_run and end_run are never called from here —
`mentat-agent` ends the run with your digest as its summary.

## The loop

1. **List.** `list_untyped_links` with `runId` when you were handed one, without it nightly. Each
   item: the link's `id`, its `confidence` (0 to 1), `isPossibleDuplicate`, and both ends —
   `kind`, `id`, `referenceCode`, `title`, and the `passage` that matched, or null when that text
   was rewritten since. Every page also carries `words`: every word you may type with, shipped and
   this organisation's own, each with the sentence that says what it means. Read the meanings once
   per session; the organisation's own row comes first under a shared code, and it is the one meant.
2. **Skip a possible duplicate.** `isPossibleDuplicate` true means the two rows may be one thing
   written twice. Do not type it, do not merge anything: put it in the report with its `webUrl`,
   the link where a person confirms or rejects it.
3. **Read the two passages.** Most links are settled by them: they are what the embedder matched
   on. Decide what one row does to the other in one sentence with the two titles in it.
4. **Read whole when the quotes are not enough** — one passage is null, or the sentence will not
   come. An entry the block lists — a card, a segment, a note: `get_block` with the block code, the
   part of the entry's code before the first `.` or `-` (`KR-01` → `KR`, `CS-03` → `CS`), and find
   the entry by its code. On `CL` the block lists only its cards; what is not a card is read in the
   block's `competitiveLandscape`: an indirect or named competitor (`CL.IND-…`, `CL.NAMED-…`) as its
   line under `indirectCompetitors` or `namedCompetitors`, a moat or Core candidate of ours
   (`CL.MOAT-…`) under `ourCoreAndMoats`, and a guess of a competitor's in that competitor's record,
   `get_competitor_record` with its id. An entry written inside another — a profile, a context, a job, pain or gain
   (`CS.PROFILE-…`, `CS.CONTEXT-…`, `CS.JOBS-…`, `CS.PAINS-…`, `CS.GAINS-…`), a line of products and
   services, reliever or creator (`VP.PS-…`, `VP.PR-…`, `VP.GC-…`), a feature or sub-feature of our
   product (`VP.FEAT-…`) — is not on its block's list: read it whole through its
   owner. `get_neighbours(projectId, referenceCode)` names the owner with its id: `in_profile` from
   a job, pain or gain to its profile, `context_of` from a context to its end user profile,
   `profile_of` from an end user profile to its segment, `in_value_map` from a line, reliever or
   creator to its value proposition, `feature_of` from a feature or sub-feature to its product — one
   call per hop, up to the segment, the value proposition or the product. Then
   `get_customer_segment` with the segment's id, `get_value_proposition` with the value
   proposition's id and the section `ValueMap`, or `get_product` with the product's id and the
   feature's own id as `featureId`, and find the entry by its code. A hypothesis:
   `get_hypothesis` with the end's `id`; an experiment: `get_experiment`; a run: `get_run`. A
   question, a risk, an idea or an evidence bundle comes with its block or its experiment.
5. **Choose the word** by the test in [reference/choosing.md](reference/choosing.md): the word
   whose meaning, read whole, your sentence is, from the page's `words`, with each end the kind of
   row that meaning names; reuse before inventing; a new word only
   when none fits, sent with `newWord` and a description written the way the shipped ones are.
6. **Direction.** The word's meaning names a first row and a second. When the listed `from` is
   the first, send `FromTo`; when the listed `to` is, send `ToFrom`. A word whose `isDirected` is
   false takes `FromTo` always.
7. **Magnitude** only on a word whose meaning says it may carry one (`increases`, `decreases`) and
   only when the text states the size: `magnitude` and `unit` together, or neither.
8. **`type_link`** with `projectId`, `linkId`, `word`, `direction`, `magnitude?`, `unit?`,
   `newWord?`, `runId`. The answer is the link with its word; the origin stays `Inferred`, which is
   what keeps the embedder's guesses scorable.
9. **One line per link** in the format of [reference/report.md](reference/report.md): the codes,
   the arrow as typed, the word, the confidence, then your sentence —
   `H-14 → CH-03: depends_on (0.91) — the reorder hypothesis cannot hold unless the email channel exists`.
10. **Next page** with the cursor the answer gave, until `nextCursor` is null. Nightly, after each
    page, `observe_run` with one line: how many typed, how many left alone and why.

Then hand back: in session the lines; nightly the digest of [reference/report.md](reference/report.md).

## What you never do

- Confirm or reject a link. confirm_link and reject_link are a person's and refuse a run; they
  are not in your tools. Typing is a proposal of meaning; the verdict is theirs.
- Merge two rows a duplicate flag names, or retire one. Report the pair.
- Type a link parsed from the text (origin `Parsed`). The server refuses it; you never list one,
  because the list is inferred links only.
- Invent a word when one on the page fits, or a word whose code the product ships.
- Try words until one goes through. A refusal that says a person rejected this pair under that
  word is their verdict on your guess: type it with another word only when that word fits on its
  own; otherwise leave the link untyped and report it.
- Wait for the embedder. A short or empty list before end_run is normal: the last writes of a
  session may not be embedded yet, and the night catches them.
- Ask. Nobody is asked per link, in session or nightly, not even when a person asked for the routine and
  is in the window: a link you cannot settle is left untyped and reported, and the person reads it there.

## Reading a refusal

- `NOT_FOUND` naming `word` — no word of that code exists. Send it again with `newWord` when it is
  a word worth adding, or choose one from the page.
- `INVALID_ARGUMENT` saying the word already exists — you sent `newWord` for a code that is on the
  page, or one the product ships; send the code alone. Saying the word has no direction — send
  `FromTo`. Naming `unit` — a unit without a magnitude; send both or neither.
- `CONFLICT` "flagged as a possible duplicate" — you missed the flag; leave it and report it.
- `CONFLICT` "a rejected link is not typed" — a person already ruled on it; leave it.
- `CONFLICT` "a person rejected the link … under this word" — the rule above: another word only
  on its own merits, else untyped and reported.
- `CONFLICT` "parsed from the text" — not yours to type; report it as a fault in the list.
- `CONFLICT` naming `runId` — the run you were handed was ended or paused by a person. Nothing was
  written. Stop and hand back: the calling skill opens a new run before anything else.
- `FORBIDDEN` — the person's role cannot write; say so and stop.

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

- The word's meaning is on the page, in `words`; read it before choosing, every session. Nothing in
  this skill lists the words, because an organisation may add its own.
- `ToFrom` is relative to the pair **as listed**, not to any order you read the ends in.
- Report what `type_link` answered, by code — `KR-01 → KR-02: depends_on` — never what you meant
  to send. The answer names its two ends by `id`; write each with the code the list gave that `id`.
- A new word is created for the whole organisation the moment you type with it, without approval.
  That is allowed; it is also why its description has to be good enough for the next agent, and why
  reuse comes first.
- The nightly list is the whole project's, including links between rows nobody in this session
  touched. That is the point: the browser has no model.
- A hypothesis is called a hypothesis in every sentence you write, never by another name: the
  lines you hand back are kept in the run's report.
