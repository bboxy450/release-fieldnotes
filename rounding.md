# Why 81.2 minus 29.5 can appear beside a lift of 51.6

The [Parallel Search Capability Leaderboard](https://parallel.ai/leaderboard) reports Mistral 5 Flash at 81.2 with search and 29.5 without. Subtract the displayed scores and you get 51.7. The listed lift is 51.6.

Try 81.17 and 29.53. They round to the displayed scores, and their difference, 51.64, rounds to the listed lift. These are constructed examples. The underlying scores remain unknown.

I checked all 71 ranked rows in the December 18, 2026 table. Direct subtraction matched 55. It came out 0.1 high on eight and 0.1 low on eight. Every row has a possible pair of inputs in the [audit CSV](rounding.csv). The last two columns show examples for verification.

## Reproduce the check

Work in integer tenths. Subtract the second score and the listed lift from the first score. Call that residual d. For each row, subtract 0.03 × d points from the first displayed score and add the same amount to the second. Round each adjusted score and their difference separately to one decimal place. All three must match the published values.

Each of the three numbers can have up to 0.05 points of rounding error. That gives a combined bound of 0.15. Changing the first row’s lift to 51.5 or 51.9 produces a 0.2 gap. Both controls fail.

Use unrounded values for calculations when available. When only rounded figures are available, label a compatible discrepancy before flagging an arithmetic error. This test checks display consistency only. It cannot tell us why a model improved with search.
