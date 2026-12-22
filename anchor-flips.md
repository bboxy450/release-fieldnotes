# Same score, eight different verdicts

Suppose a grader passes A through D and fails E through H. Replay the same saved answers. This time only E through H pass. Both reports say **50%**. Every verdict changed.

[Sage Evolve §3](https://arxiv.org/html/2612.24800v1) describes fixed questions and reference models alongside a changing test bank. What can a fixed score alone tell us?

## All possible replays with four passes

Keep the first four passes fixed as the baseline. Choose every four-element subset of A through H as the replay passes. Pair verdicts by question ID.

| Verdicts changed | Passes lost | Passes gained | Possible replays |
|---:|---:|---:|---:|
| 0 | 0 | 0 | 1 |
| 2 | 1 | 1 | 16 |
| 4 | 2 | 2 | 36 |
| 6 | 3 | 3 | 16 |
| 8 | 4 | 4 | 1 |

The score-only check accepts all 70 cases as unchanged. Only one preserves every verdict. For an independent check, choose which k of the four passes to lose and which k of the four failures to gain. Multiply the two counts.

## What to record

Keep the old and new grader versions with counts of losses and gains. Reordering identical rows gave zero changes. Replacing H with Z failed the ID check before comparison. Keep item details inside the evaluator.

This is a synthetic enumeration. The counts describe possibilities, not frequencies in a real system. A changed verdict merits investigation. It does not identify a regression or establish that Sage Evolve overlooks such changes.
