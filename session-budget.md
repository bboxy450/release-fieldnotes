# How much memory fits in one session?

Among 457 questions whose listed sources occupy one session, the smallest session was 1,252 tokens and the largest was 15,834. A 4,096-token memory allowance excluded 106 of those questions even with perfect session selection.

| Memory allowance | One session (457) | Two sessions (50) | Three or more (26) | Total (533) |
|---|---:|---:|---:|---:|
| 4,096 | 351 | 0 | 0 | 351 |
| 8,192 | 448 | 45 | 2 | 495 |
| 16,384 | 457 | 50 | 17 | 524 |

These counts describe whether all annotated sessions fit in full. A shorter excerpt may suffice. They do not measure retrieval quality, tool accuracy, or how often agents search.

## How to reproduce

Use the [pinned Mem2ActBench release](https://github.com/Cantaloupe-M/Mem2ActBench/tree/c935c65be9aa19c930b60657c0c4b2b7ea13a34a/Mem2ACTBench) and the [previous source mapping](session-coverage.html). Exclude ten questions with empty source lists and fifteen with unmatched IDs. For each remaining question, map source_conversation_ids to session_id through original_conversation_ids. Sum token_count once per distinct session and compare with each inclusive budget. No prompt or tool overhead is included.

The 2,029 published session counts sum to 6,569,928. Scanning all sessions independently for each question reproduced every sum. A control charging once per source instead of once per session overcounted ten questions and incorrectly rejected three at each budget.

For memory evaluation, report both the number of sessions and their combined token count. Flag cases where the annotated sessions exceed the budget before judging the retriever.

[Counts by session total](session-budget.csv) · [Paper](https://arxiv.org/abs/2601.19935) · [Index](./) · [Credits](https://github.com/bboxy450/release-fieldnotes/blob/main/ATTRIBUTION.md)
