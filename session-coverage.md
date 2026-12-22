# Could five sessions contain every listed source?

For **526 of 533** questions with fully mapped sources, yes. Seven require more than five sessions even with perfect selection. Another 25 questions need separate accounting before scoring source coverage.

I checked all 558 questions in the [full Mem2ActBench dataset](https://github.com/Cantaloupe-M/Mem2ActBench/tree/c935c65be9aa19c930b60657c0c4b2b7ea13a34a/Mem2ACTBench). This is a test of the released annotations. It does not measure whether an agent searched or whether it needed every listed source to answer.

| Distinct sessions needed | Questions |
|---|---:|
| 1 | 457 |
| 2 | 50 |
| 3–5 | 19 |
| More than 5 | 7 |
| No source IDs listed | 10 |
| At least one unmatched ID | 15 |

## How to check

Map original_conversation_ids in Mem2ACT_conversation.jsonl to session_id. Each of 14,094 distinct IDs maps to one of 2,029 sessions. For each qa_id in qa_dataset.jsonl, deduplicate source_conversation_ids. Set aside empty lists and lists with any unmatched ID. Count distinct sessions for each remaining question.

An independent minimum set cover calculation agreed with the direct count. A control treating every source as a separate session failed on ten questions. In one case five sources occupy only two sessions.

## What this can tell us

[Mem2ActBench section 5.5](https://arxiv.org/pdf/2601.19935#page=8) distinguishes missing evidence from evidence retrieved but unused. The published categories do not separately count searches never attempted. Record whether a search occurred before assigning a miss. Score source coverage separately from correct tool arguments.

Five whole sessions is an illustrative budget. The paper’s retrieval units can differ, and a matching ID alone does not prove that a session contains sufficient evidence.

[Aggregate CSV](session-coverage.csv) · [Index](./) · [Credits](https://github.com/bboxy450/release-fieldnotes/blob/main/ATTRIBUTION.md)
