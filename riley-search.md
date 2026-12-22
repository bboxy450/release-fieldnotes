# What a missing search call tells us

In 158 of 200 Riley tasks, the Mem0 run logged no explicit session search. Of those, 155 had starting memory recorded and 105 passed. A dashboard that labels every silent trace “no memory” would hide that distinction.

I compared the [built-in](https://github.com/mem0ai/dolphinbench/tree/81cb6f8405b40a9e76089cef650806a80af06ea2/results/hermes/gpt-5.6-luna/builtin/riley) and [Mem0](https://github.com/mem0ai/dolphinbench/tree/81cb6f8405b40a9e76089cef650806a80af06ea2/results/hermes/gpt-5.6-luna/mem0/riley) traces from the same Hermes and GPT 5.6 Luna runs as the [paired analysis](dolphin-pairs.html).

| Riley tasks | Built-in | Mem0 |
| --- | ---: | ---: |
| Search logged | 190 | 42 |
| No search logged, starting memory recorded | 9 | 155 |
| No search logged, starting memory unknown | 1 | 3 |
| Total passed across all groups | 152 | 136 |

Of the 36 tasks only built-in passed, 29 logged a search only on the built-in side. In 28 of those 29, Mem0 still had starting memory recorded. The other seven of 36 logged searches on both sides.

## Audit the counts

In each tests.json file, pair tests by id. Count only memory_calls events with tool session_search and type call. Counting results as requests doubles the totals from 1,288 to 2,576 and from 139 to 278. The [aggregate CSV](riley-search.csv) separates calls from tasks.

Both files contain a nonempty memory_at_start field. I counted that context as recorded except for IDs listed in memory_at_start_not_recorded_for. An absent memory_calls field means no logged call. The traces cannot establish whether the model attended to a useful fact, what other retrieval occurred, or whether requesting another search would have changed an outcome.
