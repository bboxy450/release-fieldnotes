# Which question comes back first?

A missing field can change which question a person sees after reopening a workspace. I ran [River Pilot’s pending-question query](https://github.com/riverai-org/river-pilot/blob/6d3d8461e082921a24fa3b3602533e757e5dd298/crates/core/src/questions.rs#L112-L138) against a temporary SQLite database. The original query selected the expected question in all 12 cases before and after reopening.

## Three questions per thread

Insert questions in reverse sequence order, 3, 2, 1. Questions 2 and 3 are pending and explicitly blocking. For question 1, vary three properties independently.

- Leave the blocking field absent, set it true or set it false.
- Mark the question pending or resolved.
- Include or omit a matching dismissal record.

A pending, undismissed question 1 comes first when blocking is true or absent. Question 2 comes first in the other ten cases. The source describes the missing field as an older storage format.

| Comparison on the extracted flag | Correct after reopen | First eligible legacy question |
|---|---:|---|
| `IS NOT 0` | 12/12 | Returned |
| `!= 0` | 11/12 | Skipped |
| `= 1` | 11/12 | Skipped |

SQLite returns NULL for the absent JSON field. Both ordinary comparisons with NULL yield an unknown result, which the filter drops. The original condition accepts NULL.

## What this checks

The test used SQLite 3.53.1, a minimal schema, a committed file and a fresh connection. The two modified queries are deliberately broken controls. The published implementation passed. A test that checks only whether *some* question survives would miss both substitutions.

[River Pilot’s own dismissal test](https://github.com/riverai-org/river-pilot/blob/6d3d8461e082921a24fa3b3602533e757e5dd298/crates/core/src/questions_tests.rs#L65-L143) also checks that a resolved question stays dismissed. I reviewed its source. I did not run the application, its migrations or its desktop restore tests. Nonblocking decisions have a [separate display path](https://github.com/riverai-org/river-pilot/blob/6d3d8461e082921a24fa3b3602533e757e5dd298/apps/desktop/src/dockDecisions.ts).
