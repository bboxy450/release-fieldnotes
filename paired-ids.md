# The average survived a bad join

Run 8 lost 0.61 points. Match the same results by starting score and that loss can move to run 1 or disappear. The mean gain stays exactly the same.

[Xin Yu and colleagues, Table 3](https://arxiv.org/html/2611.18856v1) report ten independent source runs. Each produced a starting harness for two continuations, one with self-improvement memory and one without. The paper identifies each pair by run. I deliberately removed that protection to test a reporting failure.

## Three rows explain the difference

Runs 1, 4 and 8 all start at 18.18. Their no-memory scores are 20.61, 18.18 and 20.00. Run 8 finishes at 19.39 with memory. Assign that 19.39 to the second row of this trio and it becomes a gain. Assign it to the first and it becomes a larger loss.

## Test every order within tied starts

Hold the no-memory column fixed. Shuffle the memory column only within equal printed starting scores. The five groups have sizes 1, 2, 3, 1 and 3 in ascending score order. Their factorials multiply to 72 assignments, including distinct runs with equal final scores.

| Apparent regression | Assignments |
|---|---:|
| Run 8 | 24 |
| Run 1 | 24 |
| None | 24 |

These are possible assignments, not estimated probabilities. All 72 retain the same column totals, so all yield +2.363 points from the printed scores. They produce 36 different ordered lists of paired differences. Restoring the original run IDs recovered all ten differences for every shuffle.

For a paired evaluation, require one result per source ID per condition. Reject missing and duplicate IDs. Shuffle the completion order and compare individual differences, including the losing run. Checking the average alone cannot detect this mistake.

[Counts](paired-ids.csv) · [Release Fieldnotes](./) · [Credits](https://github.com/bboxy450/release-fieldnotes/blob/main/ATTRIBUTION.md)
