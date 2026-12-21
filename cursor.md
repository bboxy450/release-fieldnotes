# How a progress feed can skip a review request

Suppose event 2 asks for review. The client stores events 1 and 3, then disconnects. Asking for everything after 3 silently skips the review request. Asking for everything after 1 brings back event 2 and a second copy of 3.

I tested both choices in a synthetic SQLite feed. The client kept one row per event ID.

| Events stored before disconnect | Incomplete histories using highest ID | Incomplete histories using contiguous IDs | Repeat deliveries with contiguous IDs |
| ---: | ---: | ---: | ---: |
| 0 | 0/24 | 0/24 | 0 |
| 1 | 18/24 | 0/24 | 18 |
| 2 | 20/24 | 0/24 | 32 |
| 3 | 18/24 | 0/24 | 36 |
| 4 | 0/24 | 0/24 | 0 |

## Reproduction

Use one run with four consecutive event IDs. For each of the 24 permutations, interrupt after zero through four arrivals. Commit the received rows, close the database and reopen it. Resume after either the largest stored ID or the last ID before the first gap, starting from zero. Replay all later IDs in order from the complete source. Ignore duplicate inserts and compare the resulting IDs with 1 through 4.

Both policies passed all in-order cases. Across all 120 schedules, the highest-ID policy left 56 incomplete histories. The contiguous policy recovered all four events every time, with 86 repeat deliveries across the suite.

This requires a retained source log and consecutive IDs within one stream. A filtered feed with intentional gaps needs its own replay contract. Deduplicating rows alone cannot prevent a repeated external action.

[Antigravity Mobile](https://antigravity.google/docs/mobile/overview/) prompted the question. This fixture does not test Google’s implementation or estimate real-world failure rates.

[Results](cursor.csv) · [Release Fieldnotes](./) · [Credits](https://github.com/bboxy450/release-fieldnotes/blob/main/ATTRIBUTION.md)
