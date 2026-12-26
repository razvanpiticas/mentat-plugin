---
name: "mentat-hypothesis"
description: "Propose hypotheses on a block of a Mentat canvas — write them in the testable form the method asks for, check them, score them with the reason for each score, shortlist the method cards that can test them — from the procedure and the block's definition it fetches at the moment of use, never from anything it remembers. Use when the person asks for a hypothesis on a block, an entry or a note, when an operation reaches the point where its beliefs are written down, when the mapping operation gathers the beliefs nobody wrote, or when the person asks what should be tested next. It writes through the mentat-canvas loop and hands the test itself to mentat-experiment."
argument-hint: "<project> <block code, entry code, or \"from the operation\">"
allowed-tools: "mcp__plugin_mentat_mentat__get_project, mcp__plugin_mentat_mentat__get_block, mcp__plugin_mentat_mentat__get_hypothesis, mcp__plugin_mentat_mentat__get_procedure, mcp__plugin_mentat_mentat__list_experiment_definitions, mcp__plugin_mentat_mentat__get_experiment_definition, mcp__plugin_mentat_mentat__create_hypothesis, mcp__plugin_mentat_mentat__update_hypothesis, mcp__plugin_mentat_mentat__recommend_experiment_definition, mcp__plugin_mentat_mentat__withdraw_experiment_definition, mcp__plugin_mentat_mentat__park_hypothesis, mcp__plugin_mentat_mentat__retire_hypothesis, mcp__plugin_mentat_mentat__link_to_goal, mcp__plugin_mentat_mentat__list_insights, mcp__plugin_mentat_mentat__record_procedure_insight, mcp__plugin_mentat_mentat__record_block_entry_definition_insight, mcp__plugin_mentat_mentat__list_operation_definitions, mcp__plugin_mentat_mentat__get_operation_definition, mcp__plugin_mentat_mentat__get_customer_segment, mcp__plugin_mentat_mentat__get_value_proposition, mcp__plugin_mentat_mentat__get_product"
---

# Mentat hypothesis

A hypothesis is one sentence the business is betting on, written so a test can settle it. This
skill carries none of the method for writing one: the method is the Hypothesise step, the one step
every `Hypotheses` operation shares, a procedure of the catalogue; what must be true for a block is in
that block's definition. Both are fetched when you start and followed as read. What is here is the mechanics: which calls, in what order, what to ask,
what to hand on.

Every read and write goes through the `mentat-canvas` loop — read before you write, write with the
version you read, carry `runId` on every write, report what the tool answered by code, and do what a
refusal says. That skill's text is the reference for versions, ids and refusals; nothing here
repeats it.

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

Here the run is handed to you when `mentat-agent`, `mentat-operation`, `mentat-gate-check` or
`mentat-advance` invokes you, and every `create_hypothesis` and `update_hypothesis` carries its id.

## Invoked with

- **A block** ("propose hypotheses on Customer Segments"), **an entry or a note** ("a hypothesis
  for CS-04", "for this note"), or **a subject in words** ("about whether gym-goers will pay").
- **From an operation**: `mentat-operation` hands over the run id, the canvas version, the row of
  the plan, the Hypothesise step's code, and the hand-over its last own step's checkpoint answered:
  "Hypothesise now", the "validated when" sentence, the operation's own instruction, and the test
  orders — the open ones with the entries to write hypotheses about, the others waiting. A hand-over
  with no test order comes with the target slots and the entries the run's own steps wrote
  (`writtenEntryIds`), by id and code, instead. The contract is in
  [reference/handoffs.md](reference/handoffs.md). Everything below is the same, step 3's
  `mentat-search` invocation per belief included. With test orders, the beliefs are one per entry of
  an open test order and the blocks are those entries' blocks. With none, the beliefs are the ones the
  "validated when" sentence depends on, about the entries the run wrote, and the blocks are the target
  slots' blocks and those entries' blocks. Either way, at the end you hand back what you wrote instead
  of asking what to test.
- **From the mapping operation**: `mentat-operation`, at the step `gather-the-hypotheses` of
  `hypotheses-mapping-and-experiments-design`, hands over the run id, the canvas version, the row of
  the plan and the beliefs that step found nobody wrote, each with its block and the entry it is
  about, when it is about one. Everything below is the same, step 3's `mentat-search` invocation per
  belief included: a belief a hypothesis already says is not written twice, and the hand-back names
  that hypothesis by code, so the run's note can name it. No experiment is designed here.
- **From a move's job**: `mentat-advance` hands over the run id, the block, the adopted idea by code
  and title, and the job's description. The beliefs are what the idea bets on; everything below is
  the same, and at the end you hand back what you wrote, found and shortlisted, so the job's comment
  can name it.

## The loop

1. **Fetch the method.** `get_procedure` with the Hypothesise step's code. From an operation, the
   code is handed over, and the read carries the operation's `runId`, so it lands in the run's log
   before the step's checkpoint. Otherwise read it where every `Hypotheses` operation lists the steps it
   shares: `list_operation_definitions` with the project, any operation whose `validationLevel` is
   `Hypotheses` and whose `publicationState` is `Published` (a `ComingSoon` one is refused when it is
   opened, so it is never chosen), `get_operation_definition` on it, and in its `sharedSteps` the one named
   Hypothesise. Never type a code from memory. Read the step whole before anything else; its steps
   are what you do, and its words for the checks, the scores and the map are the words you use.
   When the organisation has taken its own copy, that is what you get.
2. **Fetch the block.** People name a subject, not a code, and are never asked for one. When the
   request names a block, an entry or a target slot, the block is that one. When it names a subject
   only — "pricing strategy X", "whether gym-goers will pay" — invoke the `mentat-search` skill on the
   subject first ("what do we know about <the subject>"): the hits are the rows it is written in, and
   an entry's code names its block before the first `.` or `-`. With no hit, choose the block the
   subject belongs to by its name, read it, and say which and why; when its description says the
   subject belongs elsewhere, read that block instead. Then
   `get_block` with the block's code — the one the person named, the hits' block, the entry's
   block, the block of each entry the hand-over names, or, from a hand-over with no test order, every
   target slot's block and the block of each entry the run wrote. Its `description` says what must be true
   for the block to hold; those sentences are the beliefs the procedure's first step sends you to.
   The same answer lists the block's entries and every hypothesis already on it. An entry written
   inside another — a job, pain or gain inside a profile, a reliever or creator inside a value
   proposition, a feature inside our product — is read with `get_customer_segment` on its segment,
   `get_value_proposition` on its value proposition with the section `ValueMap`, or `get_product` on
   the product with the feature as `featureId`.
3. **Find what is already there — through the `mentat-search` skill, never the search tool.**
   If you are about to call the search tool, or to load it with ToolSearch, stop and invoke `mentat-search`
   instead. For each belief, invoke the `mentat-search` skill once, on the block's project, with the
   question "a hypothesis that <the belief in one sentence>": the duplicate check by meaning — one
   invocation per belief, never one search for several. Which instrument answers is that skill's
   rule, and it reads the glossary before its first search; a search sent from here skips the
   glossary. Inside an operation's run this step is the same, word for word: the handover changes
   where the beliefs come from, never how they are checked. The call is made even when step 2's
   block holds no hypothesis: the check is by meaning over the whole project, and an empty block is
   not an empty project. Its answer says yes or no with the nearest hit quoted and its similarity; that
   is what this step reports. A yes is not written again: name the hit by code and move on. When
   the person named a subject and not a code, the entries it is about are step 2's hits, on step 2's
   block.
4. **Draft.** Follow the procedure: one sentence per belief in its form, its short title, the entry
   it is about, its polarity, its concern, the three checks answered, the two scores with the reason for each — one
   line that says where the number comes from — and which you would test first. From an operation, the beliefs are the hand-over's: one hypothesis
   about each entry of an open test order, as the operation's instruction says, and none about an
   order that waits. An entry that carries a `signedOffSentence` is written with that sentence, its
   numbers as signed off: the founder signed it off when the operation chose it, so it is not
   redrafted. A hand-over with no test order: the beliefs the "validated when" sentence
   depends on and the ones the target blocks' descriptions name, each about the entry the run wrote
   that it bets on (`aboutEntryId`), or about no entry when it bets on none of them.
   Every draft stands on its own step-3 invocation: a belief that
   comes up while drafting goes back through `mentat-search` before it joins the list, and "none
   of them exists yet" is said only of beliefs that were searched. Put the drafts in front of the person as a list — the title, the
   sentence, the concern, the scores and why, one line each — with your recommendation, not a menu.
   **Every hypothesis gets a title: a name of a few words, at most 80 characters, never the
   sentence.** It is what every list, the opened item and the evidence rows show the hypothesis
   under; the sentence sits under it. "Founders pay for a second opinion" names the hypothesis
   "We believe that at least 6 of 10 solo founders pay for a second opinion before they launch".
   Never a clause cut off the sentence, never "We believe…", never a code. A hand-over's
   `signedOffSentence` still gets its own title; the sentence is not redrafted.
5. **Ask.** The person confirms, edits or drops each draft. STOP and call the AskUserQuestion tool to clarify. Nothing is written
   before this answer. Unattended, see below.
6. **Write, one hypothesis at a time.** `create_hypothesis` with `title`, `weBelieve`, `polarity`,
   `businessConcern`, `aboutEntryId` when it is about one entry, `canvasVersion` and `runId`; then
   `update_hypothesis` with the three checks and the two scores, each with its reason
   (`importance`, `importanceReason`, `evidence`, `evidenceReason` — all four or none), in the same
   call — the tool applies wording, then checks, then scores, and refuses scores while a check is
   false, so a sentence that failed a check is rewritten before it is scored, not scored anyway. The
   reasons are stored with the scores: the person reads them on the hypothesis. Carry the version
   each answer gives into the next write. A hypothesis that reads with a null `title` was written
   before titles; when you work on one, give it a title with `update_hypothesis` sending `title`
   alone, which renames it whatever its status. A rewrite of the wording sends `title`, `weBelieve`,
   `polarity` and `businessConcern` together. **A hypothesis an experiment already tested keeps what the
   experiment showed**: its confidence comes from that evidence, and a score never stands in for it.
   **Which way the two scores run is fixed and easy to send backwards.** `importance` is −5 when
   the business model barely depends on the sentence and 5 when it rests on it. `evidence` is −5
   when there is no evidence at all, or what there is points against the hypothesis, and 5 when
   there is strong, recent evidence for it. So "nothing on this canvas says anything about it" is
   −5, never 5, and a score of 5 must be able to name the evidence it stands on. The Hypothesise step says how
   to judge the two; this is only which way they run, and it holds whatever a fetched copy of the
   procedure does or does not say.
7. **Shortlist.** For each hypothesis to be tested — the ones the person picked attended, every one
   you wrote unattended: `list_experiment_definitions`
   narrowed to its concern, and of it only the cards whose `publicationState` is `Published` — a
   `ComingSoon` card is never shortlisted, because it cannot be designed against;
   `get_experiment_definition` on the few that look right, for what each
   is best for, its requirements and its four ratings; then `recommend_experiment_definition` for
   the one or two the procedure's last step picks — cheapest and fastest first for a hypothesis
   with no evidence. A card the tool refuses produces evidence for another concern: choose again.
   One it refuses as coming soon is not released: choose a published one, never retry it.
8. **Hand on, or report.** Attended: say what was written by code, which existed already, what is
   shortlisted for each, and ask whether to test one now; "yes" hands the hypothesis and the card
   to the `mentat-experiment` skill with the run id and the version you hold. From an operation:
   hand back the codes and ids you wrote, the ones you found and left, the shortlists and the
   version, and stop — the operation checkpoints the Hypothesise step; you do not. Unattended: report and
   stop; the shortlist waits.

A hypothesis that serves one of the project's goals is put behind it with `link_to_goal(projectId,
itemKind: "Hypotheses", itemId, goalId, relation: "ServedBy", runId)`, once per goal, on the person's
word or when the operation's context names the goal.

## Unattended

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

Unattended, step 5 is skipped: the drafts are written as drafted, the checks record
what your own check found, and the reason for each score goes in what you hand back to the skill
that invoked you — that skill owns the run and writes the note, the checkpoint and the report; you
never call observe_run yourself, as [reference/handoffs.md](reference/handoffs.md) says. The
person reads the reasons in the run report and retires or rewrites each hypothesis from its `webUrl`
there — the audit says an agent wrote them.
Step 7 still runs: every hypothesis you wrote gets its shortlist, because choosing a card costs
nothing and is what the person wakes up to. Nothing here is a person's call, so nothing escalates:
decide_hypothesis is never yours, and **you** do not invoke `mentat-experiment` — that is what
"the shortlist waits" means here. The experiments are designed later, from every hypothesis on one
map, by the mapping operation, `hypotheses-mapping-and-experiments-design`, and it reads the
shortlists then. Say in what you hand back which hypotheses are new and which card you ranked first,
so the report can name them.

## After the run

When the run hit blockers — a refusal you could not get past, a block description that misled
you, a procedure step that did not fit — report them by code and ask whether any is worth
recording. Only on the person's word: `record_procedure_insight` on the Hypothesise step for a step that misled
(the whole rewritten text as `proposedText` only when you know what it should say), or
`record_block_entry_definition_insight` on the kind whose description was wrong. `list_insights`
on the subject first; a draft that already says it is not repeated. Never on your own initiative,
and never unattended: the blockers go in the run report and the person decides in the morning.

## Reading a refusal

`mentat-canvas`'s table, plus:

- `CONFLICT` quoting "fails a quality check" — a score was sent while a check is false. Rewrite the
  sentence until the three checks pass, then score; do not set a check true to get past it.
- `CONFLICT` quoting "produces evidence for" — the card's concern is not the hypothesis's. Pick from
  `list_experiment_definitions` narrowed to the right concern.
- `CONFLICT` saying the wording cannot change — the hypothesis is scored. A different sentence is a
  different hypothesis: write a new one and retire the old with the reason.
- `NOT_FOUND` on `get_procedure` for the Hypothesise step — the catalogue is missing the step every
  `Hypotheses` operation shares; say so and stop. Do not write hypotheses from memory of the method.
- `INVALID_ARGUMENT` naming the scores and their reasons — a score was sent without its reason, or
  one of the four alone. Send the two scores with both reasons, each one line.
- `INVALID_ARGUMENT` naming `title` — it is blank, over 80 characters or over one line. Name the
  hypothesis in a few words; the sentence goes in `weBelieve`.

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

- **Fetch first, every session.** The procedure and the block's description change when a person
  approves a rewrite; what you remember from last week is stale on purpose.
- **A duplicate is reported, not written.** The block's list is the truth; read it.
- **The person confirms before the first write**, and confirms each draft, not the batch.
- **Never decide_hypothesis**, never evaluate_gate, never a verdict. The decision is a person's;
  you lay out the evidence when `mentat-experiment` has produced some.
- **Write the entry you are about first.** A hypothesis about a segment nobody has written is a
  hypothesis about nothing; `mentat-canvas` writes the entry, then you write the hypothesis.
- **Report by code**: `H-CS-004`, `T-3`. What the tool answered, not what you meant.
- **A title is a name, never the sentence.** At most 80 characters, on one line; a hypothesis with
  no title is named by its code until you give it one, never by its sentence cut short.
