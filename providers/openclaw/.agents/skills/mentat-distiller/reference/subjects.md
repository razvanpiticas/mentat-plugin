# The six subjects

Load this when reading a subject's text or recording a distillate. One row per kind
`list_insights` knows.

| Subject | `kind` | Read its current text with | Record with | A proposal replaces | The person rules on it at |
| --- | --- | --- | --- | --- | --- |
| A procedure of the method | `Procedure` | `get_procedure(code)` — the organisation's copy first, the shipped row behind it, under `procedure`; note `procedure.version`, and read every part when `instructionsParts` is above 1 | `record_procedure_insight(procedureId, title, body, proposedText?, runId)` | the whole instructions | the learning's `webUrl`: the procedure's page, opened at that learning |
| An entry kind | `BlockEntryDefinition` (needs `blockDefinitionId`) | `get_block(projectId, blockCode, kindCode)` — the kind whole in `kindWhole`: its description and schema, `definitionId`, `version` | `record_block_entry_definition_insight(blockDefinitionId, kindDefinitionId, title, body, goodExample?, antiPattern?, structuralHeuristic?, proposedText?, runId)` | the whole description | the learning's `webUrl`: the block definition's page, opened at that learning |
| A method card | `ExperimentDefinition` | `get_experiment_definition(experimentDefinitionId)` — the organisation's copy when it customised a shipped card, the card otherwise; the execution instructions, `version` | `record_experiment_definition_insight(experimentDefinitionId, title, body, sampleSizeHeuristic?, budgetLowAmount?, budgetLowCurrency?, budgetHighAmount?, budgetHighCurrency?, confound?, proposedText?, runId)` | the whole execution instructions; on a card the product ships, Apply first takes the organisation's own copy | the learning's `webUrl`: the card's page, opened at that learning |
| A charter document | `Charter` | `list_charter_documents(projectId OR portfolioId, documentIds)` for company writing; `get_agent_document(portfolioId, agentId, documentId)` for employee writing — body and version | `record_charter_insight(documentId, title, body, proposedText?, runId)` | the whole body | the learning's `webUrl`: the charter, where the document's panel lists its learnings |
| One operation | `Operation` | `get_operation_definition(projectId?, operationDefinitionId)` — description, validated-when, if-not | `record_operation_insight(operationDefinitionId, title, body, pitfall?, appliesWhenNiche?, runId)` — no proposal; the text to change is a procedure's, on the procedure | nothing: a distilled statement, a pitfall or a niche | the learning's `webUrl`: the operation's page, opened at that learning |
| The project | `Project` | the brief `mentat-agent` read at boot | `record_project_insight(projectId, title, body, category, runId)` — category `OpenThread`, `Idiosyncrasy`, `Contradiction` or `Decision`; no proposal | nothing: a distilled statement | the learning's `webUrl`: its own page |

`supersede_insight` and `contradict_insight` take the same `kind`, `subjectId` and
`blockDefinitionId` as the list that answered the learning, and `runId`.

A proposal is written against the version the subject's read answered. If the person edits the
text before ruling, Apply refuses the proposal as stale and says so; the next pass writes a new one
against the new text. Do not pre-empt it.
