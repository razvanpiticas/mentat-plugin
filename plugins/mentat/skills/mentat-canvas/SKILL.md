---
name: "mentat-canvas"
description: "Reads and writes a Mentat project's business model canvas through the Mentat MCP tools — entries on blocks and inside other entries; the customer segments with their parts, end user and context profiles, gaps, high-value jobs and personas; our product and its features; value propositions with their value maps, fit, concept, use case, drawing, quantified value, promise and landing page copy; our business as it is today; the Competitive Landscape's competitors, records, coverage rows and Strategy Canvases; the project's idea, hypotheses, experiments, evidence, questions, risks, ideas, contradictions and project insights — and the mechanics of a project's plan and runs: its rows and tier dates, the run tools and the work items they move, the gates and pivots. The low-level skill every other Mentat skill reads and writes the canvas through: it knows the write loop, the versions, the run id and the refusals, and nothing of the method. Use it for any read or write by code on a canvas or a plan."
argument-hint: "<project name or id> <what to read or write>"
allowed-tools: "mcp__plugin_mentat_mentat__server_info, mcp__plugin_mentat_mentat__list_portfolios, mcp__plugin_mentat_mentat__list_projects, mcp__plugin_mentat_mentat__get_project, mcp__plugin_mentat_mentat__get_canvas, mcp__plugin_mentat_mentat__get_block, mcp__plugin_mentat_mentat__get_neighbours, mcp__plugin_mentat_mentat__get_hypothesis, mcp__plugin_mentat_mentat__get_experiment, mcp__plugin_mentat_mentat__list_experiment_definitions, mcp__plugin_mentat_mentat__get_experiment_definition, mcp__plugin_mentat_mentat__create_project, mcp__plugin_mentat_mentat__record_project_insight, mcp__plugin_mentat_mentat__add_entry, mcp__plugin_mentat_mentat__update_entry, mcp__plugin_mentat_mentat__retire_entry, mcp__plugin_mentat_mentat__delete_entry, mcp__plugin_mentat_mentat__choose_beachhead, mcp__plugin_mentat_mentat__create_hypothesis, mcp__plugin_mentat_mentat__update_hypothesis, mcp__plugin_mentat_mentat__recommend_experiment_definition, mcp__plugin_mentat_mentat__withdraw_experiment_definition, mcp__plugin_mentat_mentat__park_hypothesis, mcp__plugin_mentat_mentat__unpark_hypothesis, mcp__plugin_mentat_mentat__retire_hypothesis, mcp__plugin_mentat_mentat__decide_hypothesis, mcp__plugin_mentat_mentat__delete_hypothesis, mcp__plugin_mentat_mentat__design_experiment, mcp__plugin_mentat_mentat__rewrite_test_card, mcp__plugin_mentat_mentat__add_metric, mcp__plugin_mentat_mentat__add_criterion, mcp__plugin_mentat_mentat__start_experiment, mcp__plugin_mentat_mentat__record_observation, mcp__plugin_mentat_mentat__judge_criterion, mcp__plugin_mentat_mentat__complete_experiment, mcp__plugin_mentat_mentat__abort_experiment, mcp__plugin_mentat_mentat__record_spend, mcp__plugin_mentat_mentat__delete_experiment, mcp__plugin_mentat_mentat__record_evidence, mcp__plugin_mentat_mentat__update_evidence, mcp__plugin_mentat_mentat__add_data_point, mcp__plugin_mentat_mentat__delete_evidence, mcp__plugin_mentat_mentat__add_question, mcp__plugin_mentat_mentat__update_question, mcp__plugin_mentat_mentat__resolve_question, mcp__plugin_mentat_mentat__add_what_was_learned, mcp__plugin_mentat_mentat__add_risk, mcp__plugin_mentat_mentat__update_risk, mcp__plugin_mentat_mentat__resolve_risk, mcp__plugin_mentat_mentat__add_idea, mcp__plugin_mentat_mentat__update_idea, mcp__plugin_mentat_mentat__resolve_idea, mcp__plugin_mentat_mentat__record_contradiction, mcp__plugin_mentat_mentat__rule_contradiction, mcp__plugin_mentat_mentat__get_roadmap, mcp__plugin_mentat_mentat__get_operation_package, mcp__plugin_mentat_mentat__get_procedure, mcp__plugin_mentat_mentat__get_gate_status, mcp__plugin_mentat_mentat__list_gate_evaluations, mcp__plugin_mentat_mentat__get_run, mcp__plugin_mentat_mentat__list_runs, mcp__plugin_mentat_mentat__list_operation_definitions, mcp__plugin_mentat_mentat__get_operation_definition, mcp__plugin_mentat_mentat__list_pivot_definitions, mcp__plugin_mentat_mentat__set_roadmap_thesis, mcp__plugin_mentat_mentat__place_roadmap_item, mcp__plugin_mentat_mentat__skip_roadmap_item, mcp__plugin_mentat_mentat__include_roadmap_item, mcp__plugin_mentat_mentat__annotate_roadmap_item, mcp__plugin_mentat_mentat__append_roadmap_operation, mcp__plugin_mentat_mentat__add_roadmap_move, mcp__plugin_mentat_mentat__remove_roadmap_move, mcp__plugin_mentat_mentat__set_roadmap_tier_date, mcp__plugin_mentat_mentat__apply_pivot, mcp__plugin_mentat_mentat__start_run, mcp__plugin_mentat_mentat__checkpoint_run, mcp__plugin_mentat_mentat__observe_run, mcp__plugin_mentat_mentat__pause_run, mcp__plugin_mentat_mentat__end_run, mcp__plugin_mentat_mentat__cancel_run, mcp__plugin_mentat_mentat__evaluate_gate, mcp__plugin_mentat_mentat__get_customer_segment, mcp__plugin_mentat_mentat__get_value_proposition, mcp__plugin_mentat_mentat__get_product, mcp__plugin_mentat_mentat__get_entry, mcp__plugin_mentat_mentat__get_ideation, mcp__plugin_mentat_mentat__set_customer_segment_state, mcp__plugin_mentat_mentat__split_customer_segment, mcp__plugin_mentat_mentat__rate_customer_segment, mcp__plugin_mentat_mentat__test_market_conditions, mcp__plugin_mentat_mentat__write_comparison, mcp__plugin_mentat_mentat__write_gathering_places, mcp__plugin_mentat_mentat__write_customers_today, mcp__plugin_mentat_mentat__write_total_addressable_market, mcp__plugin_mentat_mentat__write_turned_away_segments, mcp__plugin_mentat_mentat__write_adjacent_markets, mcp__plugin_mentat_mentat__describe_end_user, mcp__plugin_mentat_mentat__write_purchasing_criteria, mcp__plugin_mentat_mentat__write_gaps, mcp__plugin_mentat_mentat__score_high_value_job, mcp__plugin_mentat_mentat__write_persona, mcp__plugin_mentat_mentat__request_picture_upload, mcp__plugin_mentat_mentat__upload_svg_picture, mcp__plugin_mentat_mentat__remove_picture, mcp__plugin_mentat_mentat__erase_persona, mcp__plugin_mentat_mentat__move_end_user_profile, mcp__plugin_mentat_mentat__rerank_entries, mcp__plugin_mentat_mentat__aim_value_proposition, mcp__plugin_mentat_mentat__connect_value_map_entry, mcp__plugin_mentat_mentat__disconnect_value_map_entry, mcp__plugin_mentat_mentat__add_what_they_use_today, mcp__plugin_mentat_mentat__reach_fit, mcp__plugin_mentat_mentat__add_our_business_as_it_is_today, mcp__plugin_mentat_mentat__write_concept, mcp__plugin_mentat_mentat__write_use_case, mcp__plugin_mentat_mentat__draw_product, mcp__plugin_mentat_mentat__quantify_value_proposition, mcp__plugin_mentat_mentat__write_promise, mcp__plugin_mentat_mentat__write_landing_page_copy, mcp__plugin_mentat_mentat__get_landing_page_document, mcp__plugin_mentat_mentat__write_top_item_coverages, mcp__plugin_mentat_mentat__get_competitor_record, mcp__plugin_mentat_mentat__promote_to_competitive_position, mcp__plugin_mentat_mentat__record_competitor_observation, mcp__plugin_mentat_mentat__read_the_field, mcp__plugin_mentat_mentat__draw_strategy_canvas, mcp__plugin_mentat_mentat__correct_strategy_canvas_score, mcp__plugin_mentat_mentat__read_strategy_canvas_lead, mcp__plugin_mentat_mentat__make_core, mcp__plugin_mentat_mentat__lock_core, mcp__plugin_mentat_mentat__write_environment_force, mcp__plugin_mentat_mentat__write_environment_change, mcp__plugin_mentat_mentat__decide_environment_change, mcp__plugin_mentat_mentat__write_environment_impacts, mcp__plugin_mentat_mentat__write_environment_card, mcp__plugin_mentat_mentat__correct_environment_impact, mcp__plugin_mentat_mentat__remove_environment_impact, mcp__plugin_mentat_mentat__take_environment_row_off, mcp__plugin_mentat_mentat__put_environment_row_back, mcp__plugin_mentat_mentat__ask_environment_scan, mcp__plugin_mentat_mentat__propose_ideation_revision, mcp__plugin_mentat_mentat__write_starting_point, mcp__plugin_mentat_mentat__add_ideation_candidate, mcp__plugin_mentat_mentat__update_ideation_candidate, mcp__plugin_mentat_mentat__drop_ideation_candidate, mcp__plugin_mentat_mentat__add_ideation_signal, mcp__plugin_mentat_mentat__update_ideation_signal, mcp__plugin_mentat_mentat__raise_escalation"
---

# Mentat canvas

The canvas is a project's business model: eleven blocks, each holding entries of the kinds it
accepts, plus the hypotheses made about it, the experiments that test those hypotheses, the evidence
they produce, and the questions, risks and ideas pinned alongside. Every tool call is made as the signed-in
person inside their own organisation — the connection and sign-in are the `mentat` skill's job; this
skill is about what to write and how.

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

Here the run is handed to you by `mentat-agent` or by the skill that invoked you inside it, and every
write carries its id.

## The loop every write follows

1. **Find the project.** `list_portfolios`, then `list_projects` with the portfolio's id, or
   `get_project` when you hold the project id. `get_project` also answers the current canvas version.
   A new one is `create_project`, and it needs `isExistingBusiness`: ask the person "New idea or
   existing business?" and send their answer, true for a business that sells today; never guess it
   from the name or the description. An existing business starts on the `ExistingBusiness` route,
   and every later session maps the business as it is first.
2. **Read before you write.** `get_block` with the block's code answers the block's id, the kinds of
   entry it accepts (each with the `kindDefinitionId`, code and `storage` a write needs, never its
   description or schema), everything already written on it, and the canvas version. Reading first is how you avoid writing a duplicate of an
   entry that already exists and how you learn which ids to address. On Customer Segments it answers
   the trees under `customerSegments`, not in `block.entries`: an `outline` row per live segment, the
   `beachheads` in full with their adjacent markets in short, the `shortlisted` segments of a tree with
   no beachhead in short, and `retiredCount`. It leaves out the retired segments
   unless `includeRetired: true`, and every segment as a whole entry unless `allInFull: true`. On Value Proposition `block.entries` lists only the cards —
   our product and each value proposition of ours — and the notes; it leaves out what is retired or
   rejected unless `includeRetired: true`, counting it in `leftOut`. On every block the kinds are read
   apart, in a second call: `includeSchemas: true` answers every kind's description and schema in
   short (`schemas`), `kindCode` one kind whole (`kindWhole`), and neither answers what is written — `block.entries` is empty and
   `writtenLeftOut` counts it. On Competitive Landscape `block.entries` lists only the
   cards, and `competitiveLandscape` answers everything the block holds, a card or not: every
   competitor, every Strategy Canvas, our Core and moats. `get_customer_segment` reads one segment whole,
   `get_value_proposition` one value proposition by the `sections` named, at least one, as many as
   fit in one answer (`sectionsLeftOut` names the rest, to read in another call),
   `get_product` our product with its features, `get_entry` one entry whole, `get_ideation` the idea.
3. **Write with the version you read.** Every write takes `canvasVersion` and answers with the new
   one. Carry the answered version into the next write. Two writes in a row against the same version
   means the second is refused as stale — that is the canvas protecting itself from a decision made on
   old state, not a fault. The idea keeps its own number: `get_ideation` answers it as the idea's
   `version`, its writes send it as `ideationVersion` and answer the next `version`; the plan's
   take `roadmapVersion`.
4. **Report what the tool answered**, by reference code with what it is and its title ("the customer segment (CS-04) …", as "A code is never said alone" says), never
   what you intended. A refusal changed nothing unless its message says otherwise. Every write's answer
   carries `webUrl`, the page of the item it created or changed: that is the link to give the person.

**`runId` on every write.** Every write tool on this server but `start_run` takes `runId`: the run
the call is being made from inside. When you are working inside a run, send the id `start_run` answered
on every write until that run ends, so the project's history records which session wrote each row. A
write without it is recorded as the person's own, not the agent's, so it is never left out. A write refused with a `CONFLICT` naming `runId` means the
run was ended, paused or opened by somebody else — nothing was written, every other call carrying it
will be refused the same way, and the fix is a new `start_run`, never a retry.

## Addressing

`get_block` and `get_neighbours` take **codes**. `get_customer_segment` takes `segmentId` and
`get_value_proposition` takes `valuePropositionId`: the ids `get_block` answered for that code or,
for a value proposition of what they use today, the id `get_value_proposition` answered under
`whatTheyUseToday`. `get_product` takes `productId`, our product's id from `get_block` `VP`, and
`featureId` to read one feature or sub-feature whole. `get_entry` takes `entryId`, any entry's id a
read answered. `get_competitor_record` takes the entry id of a Competitive Position or an
indirect competitor, from `competitiveLandscape` on `get_block` `CL`. A
block's code comes from `get_canvas`, which lists every block with its code,
or from a refusal of `get_block`, which lists the codes that exist; never from memory, because a
project may hold custom blocks with codes of their own. Writes take **ids** a read answered:
`blockId`, `kindDefinitionId`, `entryId`, `hypothesisId`, `experimentId`, `evidenceId`, `metricId`,
`criterionId`. Never guess an id.

## Which kind, which shape

Every kind has a `schema`: the columns a write of that kind takes, each with its type, whether it is
required, what it points at and the words it accepts with what each word means; a competitor kind's
also carries its `observationForms`. On every block `get_block` alone answers the kinds without their
descriptions and schemas; they come only in a read of the kinds: `includeSchemas: true` answers every
kind's schema in short — each column's name, type, whether it is required, where it is written, what
it points at and its words, without the column's description or what each word means — and `kindCode`
answers one kind whole, with both, nothing of it left out. Before writing an entry of a kind, read that
kind with `kindCode`; it is the only source of its columns, words and forms. Neither answers what is written on the block:
read that with `get_block` alone.

- **A title is a name of a few words, at most 80 characters, on every kind of every block.** The
  sentence that explains it goes in `body`. A longer title is refused: "A title names it in a few
  words, at most 80 characters. Put the sentence in the body." A title written longer before the
  limit stays until it is rewritten.
- A kind whose schema has no columns is free-form: `add_entry` takes `title` and `body` (markdown)
  only.
- A kind whose storage is `Custom` takes `attributes`: a JSON object keyed by the schema's column
  names.
- Every other kind takes `fields`: a JSON object whose `kind` property is the kind's `storage` name,
  exactly as `get_block` spells it, plus one property per schema column whose `writtenThrough` is
  `Fields`. A column whose `writtenThrough` is `OwnAction` or `ReadOnly` is never sent; its
  description says where it is written — a segment's ratings, its beachhead part, a persona are
  written by tools of their own, below.
- **A kind written inside another entry takes its owner's id as `ownerId`** on `add_entry`: a segment
  under its parent segment (none for the root of a tree, the market), an end user profile
  (`CS.PROFILE`) inside a segment, a context profile (`CS.CONTEXT`) inside an end user profile, a
  job, pain or gain inside a profile, end user or context, a line of products and services, reliever
  or creator inside a value proposition, a feature (`VP.FEAT`) inside our product, a sub-feature
  inside its feature. Sent without one: "CS.PAINS is written inside a profile: send the profile's id
  as ownerId." A kind written on the block itself refuses an `ownerId`.
- **A customer or value entry that is `Confirmed` or `Reported` carries at least one citation** in
  `citations`: each with its `reference` (the link, the interview, the business's own data), and, for
  a quote, `who`, their `words`, `seenOn` and its counts. A fact inside a part carries its own the
  same way. Without one: "A Reported entry needs at least one citation, so anyone can check it."
- A `Pointer` column takes the id of an entry of the storage its `pointer.targetStorages` names, on
  the same block when `pointer.scope` is `SameBlock` and anywhere on the canvas when it is
  `SameCanvas`. Write the entry pointed at first; the document answers its reference code beside the
  id, under the member `pointer.referenceCodeMember` names.
- A `Choice` or `Rating` column takes one of its `words`, spelled exactly. A misspelt word is refused
  naming the column and the words that would have worked, so it costs a round trip, not a wrong row.

When the kind you want does not exist on the block, write to the block's free-form Notes kind and say
in the body what it is; do not force content into a kind it does not fit. A quote or a source is never
a note: it is a citation on the statement it backs. Worked examples, the
statuses and every tool of the segments, profiles and the idea are in
[reference/entries.md](reference/entries.md); of the value propositions, our product and its features
in [reference/value-propositions.md](reference/value-propositions.md).

## Segments, profiles and the persona

The Customer Segments block holds trees: a market at the root, segments split under it, and on a
beachhead or a shortlisted segment its end user profile with its jobs, pains and gains, its purchasing
criteria, its persona and its context profiles. A segment's parts have tools of their own, each
taking the segment's or the profile's id and `canvasVersion`: `set_customer_segment_state`,
`split_customer_segment`, `rate_customer_segment`, `test_market_conditions`, `write_comparison`,
`write_gathering_places`, `write_customers_today`, `write_total_addressable_market`, `choose_beachhead`,
`write_turned_away_segments`, `write_adjacent_markets`; `describe_end_user`, `write_purchasing_criteria`, `write_persona`,
`erase_persona`, `move_end_user_profile`; on an end user or a context profile, `write_gaps` and
`score_high_value_job`. Each writes its part whole: send everything the part holds,
not the change. Each but `write_gaps` and `write_adjacent_markets` answers the segment with its parts
and its end user profile in short: every job, pain, gain, gap, alternative and criterion by code, the
persona by name; `get_entry` reads an item whole with its marks, `get_customer_segment` the profile. A picture is the exception, the persona's as every other: `request_picture_upload`
names the slot and its owner and answers a link, the file goes to it from disk with one `curl` PUT; an
agent with no shell sends an SVG's markup instead with `upload_svg_picture`, to the same slot and owner,
at most 32,768 characters; and `remove_picture` takes it off, keeping its prompt. `rerank_entries` puts every
entry of one kind inside one owner (`ownerId`) in a new order; the order is the rank. With `blockId`
instead it puts every card of one block in order, retired ones included.

Where a segment's end users gather is one list on the segment, its gathering places, and nowhere else:
not a row of the comparison, not a characteristic of the end user or of the persona. Each segment holds
its own; a split names the places each child keeps (`gatheringPlacesKept`), copied onto the child, and
the persona names the places the person uses (`gatheringPlacesTheyUse`). `write_gathering_places`
replaces the whole list: read it with `get_customer_segment`, send every place back, and add a new count
as a new measurement beside the earlier ones, which are never edited or dropped.

The gaps left by what they use today are one ranked list on each profile, end user or context, and
nowhere else: `write_gaps` replaces the whole list, each gap pointing at a live top-ranked job, pain or
gain of that profile — its top job, its first three pains or gains — that no competitor does well,
whether ours is recommended to be designed for it, and their users' words; once per list, whether
the idea's ten-times-better thing is among the gaps, and why. How well what they use today covers a
gap is never sent: it is read from the coverage rows (below), so write those first. A job is scored
as a high-value job with `score_high_value_job`: four marks of 1 to 4, of which Important is read from
the job's importance and Unsatisfied from the gap that points at it, so only Tangible and Lucrative
are always sent; the sum is worked out, and `get_customer_segment` lists the high-value jobs highest first beside
the gaps and the openings. A pain says when its measure is known and no source gives the number
(`isMeasureNumberMissing`), and an obstacle or a risk the use case step it stops them adopting at
(`barrierToAdoptionAtUseCaseFactor`); the persona carries the last purchase for the top job. The rules
and the refusals are in [reference/entries.md](reference/entries.md).

A beachhead is proposed, never marked: `choose_beachhead` writes its part and its decision, and an
agent's decision waits for a person to accept it: give them `beachhead.decisionWebUrl` from the
answer, the link that opens that decision. A beachhead is replaced by
choosing the one that replaces it; it is never cleared.

## Value propositions and fit

The Value Proposition block holds two kinds of card: our product (`VP.PRODUCT`), written once with
`add_entry` on the block whatever the number of value propositions built on it, and each value
proposition of ours. Our value proposition is aimed at one profile (`aim_value_proposition`); its
lines of products and services, relievers and creators are written inside it, a line of ours naming
our product as `productId` in its fields, and connected to the jobs, pains and gains they address
(`connect_value_map_entry`, `disconnect_value_map_entry`); each answers the entry with its
connections, not the whole value proposition. What they use today is a value proposition of its own
on a competitor, mapped against a profile whether or not ours aims at it yet: `add_what_they_use_today`
takes the profile's id (`profileId`) and names its competitor exactly once — an existing Competitive
Position or indirect competitor by its id (`competitorId`), or a new one (`newCompetitivePosition`) by
its `title`, its `model` (`CompetitivePosition` for a direct competitor, `IndirectCompetitor` with its
`indirectCompetitorKind` for what they do today or an offer from another industry), its
`oneLineSummary` and the segments it targets (`targetsSegmentIds`, empty when none is named yet). It
answers ids only: the value proposition, its competitor and the profile's Strategy Canvas, which the
first competitor mapped against a profile creates. A named competitor holds no value proposition. Once
its value map is written and connected, `write_top_item_coverages` says how well it does each top job,
pain and gain of the profile: `Well`, `Badly` or `NotAtAll`, in its users' words, one row per top item,
the whole list. `get_value_proposition` with the section `FitCheck` answers the fit check; `reach_fit`
records the kind of fit reached, problem–solution fit with the reason to switch from what they use today.

An existing business maps the offer it sells now with `add_our_business_as_it_is_today`: the
profile's id, its title, body and citations, one per profile. Its products, relievers and creators
are written inside it and connected as ours are, and the fit check of ours on that profile shows it
beside what they use today; it is never designed and never reaches a fit. Only a value proposition
whose `isOursToDesign` is true is designed: every design write on what they use today or on our
business as it is today is refused "<code> is not ours to design."

**Our product holds its features.** A feature (`VP.FEAT`) is written with `add_entry` inside our
product (`ownerId` the product's id), and a sub-feature the same way inside its feature, one level
only; neither is a card. Each takes in `fields` its dream outcome headline, what it does, how it works
as a sentence, named steps or both, its built state (`Built`, `PartlyBuilt`, `Planned`) with a note on
it, why it is needed, the use case factors and jobs it serves or why it serves no job, what its status
rests on and the pain relievers and gain creators it produces (`producesIds`), of any value proposition
of ours built on the product. A feature with sub-features holds no link of its own: its built state and
links are read from its sub-features. `get_product` reads the product with its features in short, and
one feature or sub-feature whole by `featureId`; `update_entry` rewrites one with its whole fields as
read, which is how a link is added or taken off. `rerank_entries` orders a product's features and a
feature's sub-features, and with `blockId` the block's cards: our product first.

**Our value proposition's design** is written part by part, each part whole, replacing what was
there: `write_concept` the concept chosen with its napkin sketch, what it goes after and its
assessment, and the concepts set aside inside it, `write_use_case` the ten rows of its full life cycle
use case, `draw_product` the drawing frame by frame, `quantify_value_proposition` the value
quantified, `write_promise` the ad-libs, each the words of its slots and opening with a feature, the
final napkin sketch and the objections, `write_landing_page_copy` the landing page copy, from inside the run of `landing-page-copy`
once the founder approved every part: one Markdown text (`markdown`), each part of the page under
its own heading, exactly as the operation you run says; nothing checks them. Its brochure is a field of the value
proposition, written with `update_entry`: one object, never Markdown — why, the promise, how it works
and one section per feature with its points. The landing page document, `landing-page-{code}.md`, is never
written by hand: `get_landing_page_document` compiles it from the copy and the method, in parts to read
in order and join exactly; write it to the working directory under the `fileName` it answers. A barrier to
adoption that is not the customer's own pain is a risk about the value proposition at a factor of its
use case, `add_risk` with `valuePropositionId` and `arisesAtUseCaseFactor`; it is read on that factor,
never a card. `get_value_proposition` reads only the `sections` named, at least one — `Promise` and
`Features`, say — beside the header; before a part is rewritten, read it, so what is kept is sent back.
The shapes, the pictures each part carries and the refusals are in
[reference/value-propositions.md](reference/value-propositions.md).

## The Competitive Landscape

What the customer can turn to instead of ours is a competitor, one of three models:

| Model | Kind | What it is | A card |
| --- | --- | --- | --- |
| Competitive Position | `CL.POS` | A direct competitor, researched in full | Always |
| Indirect competitor | `CL.IND` | What they do today, or an offer from another industry | Never: a line in the Strategy Canvas card, and a page of its own |
| Named competitor | `CL.NAMED` | A company that could compete later, or a direct competitor that is named and waits. It holds no value proposition | Never: a line in the Strategy Canvas card |

Each carries its one line (`oneLineSummary`, at most 160 characters: what it does for them and where
it stops; on a named one, why it could compete or why it waits), the segments it targets, its threat
to ours and its record. `get_block` on `CL` lists the cards in `block.entries` and answers the block
whole under `competitiveLandscape`: every Strategy Canvas with its readings and each top item against
every competitor; every competitor of the three models as a line with its one line, threat, price
range, counts and value propositions with their coverage rows; our Core and moats; the openings. A
competitor that is not a card is read there, never missed because no card shows it.

Its record is a list of facts appended one at a time with `record_competitor_observation` on any of
the three, each with its `headline` — the fact in one line of at most 100 characters; for an ad, its
hook — and the fact in full through the form of its type, which the kind read whole
(`get_block` CL with `kindCode`) serves as `observationForms` with the models that keep it: a Competitive Position keeps every section, an
indirect competitor the seven `what-they-use-today` writes, a named competitor who it is. Every number
is a figure or a breakdown, never only in the text; each plan of each price list and each release is
its own fact; a section looked into with nothing in it is a known zero (the figure 0 and where it was
looked), and `Unknown` is only for what could not be read. A fact is
never edited or deleted, and the one true on the latest day is its section's latest. `read_the_field`
writes our reading: the threat to ours on all three; where it is going and what works for it on a
Competitive Position only, each a headline of a few words and a fact. An indirect or named competitor the founder chooses to research in full
becomes a Competitive Position with `promote_to_competitive_position`: its facts, value propositions,
segments, one line, threat and scores move to the new one, and the old one is retired as superseded.
`get_competitor_record` reads a Competitive Position's or an indirect competitor's record whole, by
section with history and the numbers worked out from its ads and test purchases, with its record at a
glance (`recordAtAGlance`) and what each band draws (`charts`).

A Strategy Canvas (`CL.SC`) is one per profile the competitors are mapped against, always a card. The
first `add_what_they_use_today` on a profile creates it with no factor; `update_entry` titles it.
`draw_strategy_canvas` gives it ours, its factors and its scores whole, a score naming a competitor of
any of the three models; `correct_strategy_canvas_score` corrects one score from evidence and
`read_strategy_canvas_lead` reads a competitor's lead over ours. Its readings — what nobody does well,
the widest gap, where ours leads — are worked out, never written. Our moat and Core candidates, and our
guesses of a Competitive Position's, are `CL.MOAT` entries, never cards: ours are rows of the one card
"Our core and moats", a guess is read inside its competitor. `make_core` makes one of ours the working
Core, and `lock_core` locks it with the plan for building it when the founder locks it. The rules each
holds, the shapes and the refusals are in [reference/entries.md](reference/entries.md).

## Environment

Environment (`EN`) holds what the world around the business does to it. A force (`EN.FORCE`) is how one
thing stands: written with `write_environment_force`, never `add_entry`, and always with what it does to a
part of this canvas or to a goal. A change (`EN.CHANGE`) is "before X, now Y": `write_environment_change`
writes what is true about it, with its effects, and `decide_environment_change` what we do about it: Act,
Wait or Drop. It stands on the Changes card once that is decided. `write_environment_impacts` writes the
effects of either alone, and `write_environment_card` the conclusion of one of the four force cards, from
inside a scan's run only. What a person wrote or decided there stays theirs. When the person tells you that a
row is wrong or not about this business, write it as theirs, with no `runId`: `correct_environment_impact`,
`remove_environment_impact`, `take_environment_row_off`, `put_environment_row_back`. What they want the next scan
to look into goes first in its line with `ask_environment_scan`. Inside a run these are refused: say it in the brief. The rules are in [reference/entries.md](reference/entries.md).

## The idea

The project's idea is not a block: the founder's starting point, the candidates weighed with their
signals, and every statement of the idea are read with `get_ideation` and written with the idea
tools, each taking `ideationVersion`. Never write the idea as a block entry. The statement names its
riskiest part — `riskiestPart` on `propose_ideation_revision`, the reason in `why` — and no hypothesis is
written for it: the operations that work on that part later write those. An agent's statement is
proposed; a person accepts it at the revision's `decisionWebUrl`, the link you give them.

## Status says how true an entry is, so choose it honestly

`Confirmed` means evidence is in hand. `Reported` means someone said so. `Inferred` means you
reasoned it from other entries. `Hypothesis` means it is a guess to be tested. `Unknown` means the
slot is acknowledged and empty. An entry written from your own reasoning is `Inferred`, not
`Confirmed`; an inflated one misleads the person who relies on the canvas.

## Hypotheses, experiments, evidence

A hypothesis is one testable sentence, "We believe that …", on a block, optionally about one entry,
with a polarity and the business concern it belongs to (Desirability, Feasibility or Viability). Score it
(importance and evidence, −5 to 5) and mark its quality checks with `update_hypothesis`; then
`list_experiment_definitions` narrowed by its concern shows the method cards that can test it, and
`recommend_experiment_definition` puts one on its shortlist. `design_experiment` plans an experiment
in one call on one or more hypotheses: test card, metrics, and criteria, each naming the hypothesis it
judges; `rewrite_test_card` rewrites its plan whole while it is designed. Start it, record observations and judge criteria as it goes, `record_evidence` for each bundle
gathered with the hypotheses it bears on, then `complete_experiment` with the learning card and a
verdict per hypothesis that agrees with that hypothesis's judged criteria. The details, the order BusinessIntelligence
enforces, and worked examples are in [reference/hypotheses.md](reference/hypotheses.md) and
[reference/experiments-and-evidence.md](reference/experiments-and-evidence.md).

Two calls record a person's decision and never yours: `decide_hypothesis` (Persevere, Pivot, Kill,
ContinueTesting) and `rule_contradiction`. When a decision is needed, present the evidence and ask.
STOP and call the AskUserQuestion tool to clarify.

## Questions, risks, ideas, contradictions

When you cannot write an entry with confidence because something is unknown, `add_question` on the
block rather than guessing; what a later step learns towards an open question is appended to it with
`add_what_was_learned`, and the answer that closes it is `resolve_question`. When you notice
something that could go wrong, `add_risk` with likelihood and severity; a risk about one value
proposition of ours also takes its title and `valuePropositionId`, and is read inside it, never as a
card of the block. When you have a thought
that is not yet an entry, `add_idea` with effort and impact.
When two entries cannot both be true, `record_contradiction`; it stays open until a person rules
on it. Verbs and states are in
[reference/ledgers.md](reference/ledgers.md).

## The roadmap and operation runs

A project's **roadmap** is the plan it runs: the operations of the method, in order, banded
by tier, plus the moves it has decided to make. Start with `get_roadmap` — it answers the thesis, the
rows in short (each with its id, tier, status, what it still waits on and the blocks it writes to) as
many as fit from the first or from `fromPosition`, `rowsLeftOut` counting the rest, each tier with its
date (`tiers`), the gate a person opens next (`gateAhead`), and the `roadmapVersion` every change to the plan carries; with `itemId` it answers one row
whole, with its skip reason, notes, latest run and prerequisites by kind. **That version is not the canvas version.** Changing the plan and
writing on the canvas are two different aggregates with two different numbers; send each where it
belongs.

Changing the plan: `set_roadmap_thesis`, `place_roadmap_item` (one row to one position and one tier, in
one call — every row after it is renumbered), `skip_roadmap_item` with a reason and
`include_roadmap_item` to undo it, `annotate_roadmap_item`, `append_roadmap_operation` (an operation
the plan already holds may go on it again; one whose `publicationState` is `ComingSoon` is refused, so it
is never chosen or appended), `add_roadmap_move` for an idea a person has adopted,
`remove_roadmap_move`, `set_roadmap_tier_date` to give a tier a date or take it off.
Each answers the plan in short from its first row with the version it produced; carry that into the next change.

**Running an operation** is `mentat-operation`'s loop; these are the calls it is made of:

1. `get_operation_package` with the row's id, or with `operationSlug` when the operation is named by
   its slug: a slug the plan does not hold, a retired one among them, is refused naming the
   operations it does hold, and the package of a `ComingSoon` row is refused, saying it is coming soon:
   it is never run ([A row that is coming soon](reference/roadmap-and-runs.md#a-row-that-is-coming-soon)). It answers the package in short, as this project has it: the description
   (in parts when `definition.descriptionParts` is above 1, each read with `descriptionPart`), the
   procedures in order with their ids and what each asks the founder but not their instructions, the
   places on the canvas or the idea the operation writes to, the operations it goes back to, on a
   `Hypotheses` operation its hand-over and the steps it shares, what it waits on, and any run left
   paused, in short.
2. `start_run` with `operationId` set to the row. It answers the run and the same package in short. A
   refusal naming operations that have not run is the prerequisite check: report which ones and ask
   whether to run them first or to force past them.
   STOP and call the AskUserQuestion tool to clarify. Never set `forcePastPrerequisites` on your own judgement. Keep the run id it
   answered: every write for the rest of the run carries it as `runId`.
3. Do the procedures, each read first with `get_procedure` by its code and the `runId`: it answers
   `procedure.instructions`, in parts when `instructionsParts` is above 1, each read with `part`.
   Write what they produce with the canvas tools above — `add_entry`,
   `create_hypothesis`, `add_question` — each carrying `runId`, and keep the ids those writes answered.
4. `checkpoint_run` after **each** procedure, naming the procedure and those ids, with the founder's
   words as `founderAnswer` when the procedure asked them, `revisitOperationIds` when it sends the
   project back to earlier operations, and `chosenHypotheses` — each entry chosen with its signed-off
   sentence — on the procedure that chooses hypotheses. A run interrupted between checkpoints resumes from the last
   one; an uncheckpointed procedure is one somebody repeats. `observe_run` records what belongs to no
   procedure.
5. `end_run` with `outcome: "Completed"` and a summary written for whoever reads this project later,
   and a verdict **only when the package says the validation level is `Checkpoint`** — a `Hypotheses`
   operation is judged later, by the experiments that test its hypotheses, and a `None` operation by
   nothing, and a verdict on either is refused. `Invalidated` sends the project back to the operations the package lists, the first of
   them when none is named: the server puts them right after the row; say so when you report it. A run that could not be carried out at all is `end_run` with `outcome: "Failed"` and
   the reason, not an invalidated verdict. `end_run` answers the run and, in `written`, every row the
   session wrote — the runs it resumed included — each with its kind, code, title, change (`Created`,
   `Updated` or `Deleted`) and `webUrl`, read from the server's record of the session: the end-of-work
   list of links.

Pause with `pause_run` and continue by starting the next run with `resumedFromRunId` set to the paused
one. `get_run` reads one run whole and `list_runs` — which takes the portfolio beside the project —
lists a venture's runs of every kind with the summary each left. `cancel_run` abandons a run nobody intends to
finish and is a person's call, not yours.

A run is opened on other subjects too — an experiment, a job off the board, or the project itself —
by sending `experimentId`, `workItemId` or none of the three instead of `operationId`. Only an attempt
at a row of the plan checkpoints; every other shape of run records its progress with `observe_run`.

**The gates and pivots have a skill of their own.** `get_gate_status` answers the project's eight
gates as they would read now — each with its question, where it stands, whether it would pass, what it
is short of and, on the Build gate, every hypothesis chosen to test, holding, refuted or untested — and
records nothing. `evaluate_gate` checks the Build gate or the Fit gate, once it is due, records the
check for life, and moves the project as the outcome and the policy at that gate's
boundary say; no tool opens a gate: a person does, at its `webUrl`. `apply_pivot` sends it back a tier and appends the rows the pivot revisits. The
`mentat-gate-check` skill is what calls them: in a session on the person's word, unattended on the
rule that skill carries. From here, present what they answer and hand over; never check a gate or pivot
on your own judgement.

The exact tier names, row statuses, the verdict rule per validation level, the checkpoint payload
convention and two worked runs are in [reference/roadmap-and-runs.md](reference/roadmap-and-runs.md).

## When Mentat asks the person itself

Fifteen calls are the person's: the six deletions (`delete_entry`, `delete_hypothesis`,
`delete_experiment`, `delete_evidence`, `erase_persona`, and a goal's, which only a person makes),
their own decisions (`decide_hypothesis`,
`apply_pivot`, `cancel_run`, and, through the skills that make them, recording a decision of the
business, customising or changing a method card, and confirming or rejecting a link), and
`start_experiment` when the experiment spends money or needs the person's hands. On a client that can show it, a confirmation dialog from Mentat may appear
before one of them goes ahead: it names what will be deleted, with everything that goes with it, or the
decision as it will be written, and the call goes ahead only when the person ticks it. On a client that
cannot show it, nothing appears and the call goes through as sent.

Your own ask stays. Propose the call in the chat and make it only on the person's word, as every rule
here says: on a client without the dialog it is the only guard there is.

**Approved ahead of the call.** In an unattended run nobody can confirm, so the call is proposed instead:
`raise_escalation` with `proposedTool` and `proposedRequest`, through `mentat-inbox`. The person
answers it Approve or Reject. `Approved` → make the call exactly as proposed, once, with
`approvedInInboxItemId` set to the escalation's id; only `canvasVersion`, `roadmapVersion` and `runId`
are the current ones. Mentat checks with the inbox and asks nobody; the approval is spent by the first
call it lets through that succeeds. `Rejected` → no call, and a `Decided:` line in the digest. Eleven
take it: the six deletions, a goal's sent without `runId` because only a person deletes one,
`decide_hypothesis`, `apply_pivot`, recording a decision of the business, `cancel_run` and
`start_experiment`; a card
change and a link verdict are never made from a run.

When the organisation's plan refuses a call — it may not write, or search by meaning is off — Mentat may
offer the person a link to the billing page. The call comes back on its own; if the plan still refuses
it, you are answered with the usual refusal.

## Reading a refusal

A refused call names its code, what happened, the arguments at fault, and what to do next. Do what
the recovery says rather than resending.

- `INVALID_ARGUMENT` — fix the named arguments. Nothing was read or changed.
- `NOT_FOUND` — an id or code named nothing; read again rather than guessing another.
- `CONFLICT` naming a canvas version — the canvas moved: re-read what you are changing with
  `get_block`, then resend with the version the refusal names.
- `CONFLICT` naming a roadmap version — somebody else changed the plan: re-read it with `get_roadmap`,
  check that the row you meant is still where you thought, then resend with the version the refusal
  names. Row positions may have moved.
- `CONFLICT` naming an ideation version — somebody else changed the idea: re-read it with
  `get_ideation`, then resend with the version the refusal names.
- `CONFLICT` naming `runId` — the run you are working inside cannot be worked any more. Nothing was
  written. Open a new one with `start_run` and send the write again; do not resend it unchanged.
- `CONFLICT` saying the person did not confirm — they declined Mentat's dialog, or it was closed
  without an answer. Nothing was changed. Do not resend it unchanged. With the person in the
  conversation, ask them in the chat what they want and call again only on their word. In an
  unattended run nobody is there to answer — every dialog closes unanswered — so raise one escalation
  through the inbox (`mentat-inbox`) proposing the call (`proposedTool`, `proposedRequest`), then
  `pause_run`.
- `CONFLICT` saying the escalation proposed a different call — the call carrying
  `approvedInInboxItemId` is not the one the person approved. Make exactly the call proposed; for
  another call, a new escalation proposing it. Never resend it unchanged.
- `CONFLICT` saying the escalation is still waiting for a person — leave the run paused; ask nothing
  again.
- `CONFLICT` saying a person rejected the escalation — no call, now or later. Write one `Decided:` line
  in the digest saying it was rejected; ask nothing again.
- `CONFLICT` saying the escalation was answered otherwise than Approved (an acknowledgement) — it
  approves no call. Do not make it; when it is still wanted, one new escalation proposing it.
- `CONFLICT` saying the approval was already used — a call carrying it went ahead before, and an
  approval lets one call through. Do not retry; when the act is still wanted, one new escalation
  proposing it.
- `INVALID_ARGUMENT` naming `approvedInInboxItemId` — that escalation proposed no call, or is another
  project's: send the id of the escalation that proposed this call.
- `CONFLICT` saying the person's answer was given about a different call — the arguments changed after
  they answered. Call again with the arguments you mean; they are asked about exactly that call.
- `CONFLICT` quoting a rule of the business model — the call is not allowed in the canvas's current
  state (a run with no criterion cannot start, a scored hypothesis cannot be reworded). Change what you
  asked for.
- `SERVER_MISCONFIGURED` or `UPSTREAM_UNAVAILABLE` — not about your call; follow the `mentat` skill's
  troubleshooting.

Composed writes (`design_experiment`, `record_evidence`) may be refused part-way: the row created
before the refused part exists. The message says so; read it back with `get_experiment` and finish
with `add_metric`, `add_criterion`, `update_evidence` or `add_data_point` rather than designing again.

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

- Never invent a tenant, a portfolio or a project. Lists answer what exists.
- `get_canvas` is large: every block's cards and the segments in short, never what is written inside
  a segment, a value proposition or our product, which comes through `get_customer_segment`,
  `get_value_proposition` and `get_product`. Reach for `get_block` unless the task spans blocks.
- `get_value_proposition` reads only the `sections` it is sent, at least one; with none it is refused.
  It answers them in order as far as they fit and names the rest in `sectionsLeftOut`.
- Retire what was once believed (`retire_entry`, `retire_hypothesis`); delete only what should never
  have existed. Deletes cascade to hypotheses and contradictions about the entry.
- One `update_*` call per changed thing; each takes the version the previous answered.
- Changes to the plan take `roadmapVersion`; writes on the canvas take `canvasVersion`; writes to the
  idea take `ideationVersion`; writes to a run take none of them. Sending the wrong one is refused, not
  silently accepted.
- A nested kind is added inside its owner, with `ownerId`; a part is written with its own tool,
  never in `fields`.
- A title names the entry in a few words, at most 80 characters; a fact's headline is at most 100,
  a competitor's one line at most 160. The sentence goes in the body or the fact's text.
- `runId` is not a version and is not one of those three: it says which run a write was made from
  inside, and it is sent on every write of a run including the canvas ones.
- Do not cache what a read answered across turns: another person in the same organisation may have
  written since.
