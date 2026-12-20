# What a gain of 15 solved tasks leaves out

A release can improve its score while breaking tasks that used to work. How much can the totals alone tell us?

[Local AI Lab’s preliminary study S4](https://shivamkalakaar.github.io/local-ai-lab-agents/research/#s4) gives a concrete example. The researchers held the model fixed and ran three coding harnesses on the same 219 scored exercises. Local Coder solved 197 and mini-swe-agent solved 182.

Here are two hypothetical ways to get those exact scores. Imagine switching from mini-swe-agent to Local Coder.

| Scenario | Both solve | Newly solved | Previously solved, now missed | Neither solves |
| --- | ---: | ---: | ---: | ---: |
| Every prior success retained | 182 | 15 | 0 | 22 |
| Every new miss was a prior success | 160 | 37 | 22 | 0 |

Both add 15 solves. A user who depends on one of the 22 exercises could experience quite a different change.

## Check the arithmetic

For each possible overlap from 0 through 219, subtract it from each score to get the two exclusive counts. Subtract the overlap and both exclusive counts from 219 to get the number neither solves. Discard any negative count.

The [complete table](paired.csv) has 23 feasible overlaps against mini-swe-agent and 23 against Pi, which solved 158. As a negative control, a rule that treats any net gain as proof of zero losses fails in 44 of those 46 constructed cases. That fraction is not an estimate of regression risk.

These bounds use only the totals. The lab’s [protocol](https://github.com/shivamkalakaar/local-ai-lab-agents/blob/main/products/local-coder/bench/README.md) uses paired comparisons. Its reported confidence intervals carry additional information. I did not fit those intervals, rerun the models or observe actual regressions.

## A useful release report

Pair attempts by task ID. Show new wins and losses beside the total, link each loss to a replay, and separate missing attempts from failures. That lets a reader check the tasks they rely on first.

[Release Fieldnotes](./) · [Credits](https://github.com/bboxy450/release-fieldnotes/blob/main/ATTRIBUTION.md)
