# Three search results, one fact

Imagine two facts at positions 20 and 60 in a document. The first matches a query more strongly. With 16-position windows starting every four positions, the three highest scores can all point to the first fact. The second fact never reaches the reader.

[Tom Yeh’s walkthrough](https://x.com/ProfTomYeh/status/2134719054061420697) of [a vector database](https://byhand.ai/vdb) prompted this independent test. I used fixed scores to isolate the effect of overlap. I did not test the demo’s ranking implementation.

## How often did both facts reach the top three?

| Shared positions between regular windows | Raw ranking | Skip candidates overlapping a kept window by more than half |
| --- | ---: | ---: |
| 0 | 3,240 | 3,240 |
| 4 | 3,240 | 3,240 |
| 8 | 3,240 | 3,240 |
| 12 | 612 | 3,240 |

Each row covers the same 3,240 pairs. At high overlap, the filter recovered both facts in 2,628 additional cases. Its success depended on the tie rule.

## Reproduce the comparison

Number positions 0 through 95. Choose every pair a, b with b at least 16 positions after a. Score a window two points for containing a and one for b. Start at zero and advance by 16 minus the overlap. Add a final window starting at 80 if needed. Check that every position is covered. Break ties by earlier start.

For the filtered ranking, scan candidates in order. Keep one if its start is at least eight positions from every kept start. Stop after three. Check whether the selected windows cover both facts.

## Three ways the result can mislead

* **Missing tail.** Without the final window, overlap four leaves positions 88–95 uncovered. Both rankings miss 612 pairs. Fix coverage before tuning ranking.
* **Tie order.** Favor later starts and the filtered score at overlap twelve falls to 3,230.
* **Over-filtering.** Forbid all overlap and the filter loses 86 previously successful pairs at overlap four.

[Sixteen grouped results](spans.csv). The out rows omit the tail correction. Anchored rows include it. Reverse and aggressive change one rule each from anchored.

These counts describe synthetic placements with a fixed ranking rule. Real retrieval needs labeled questions and relevance checks before choosing a threshold.

[Release Fieldnotes](./) · [Credits](https://github.com/bboxy450/release-fieldnotes/blob/main/ATTRIBUTION.md)
