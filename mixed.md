# When can a twelve-attempt check finish early?

If the first attempt passes and the second fails, the next ten attempts cannot change one answer. The task has produced both outcomes.

[ArtRL, Appendix F](https://arxiv.org/pdf/2612.21970#page=27) uses this question as one part of an offline evaluation. A separate blind review checks whether a rewrite is valid and substantive. I isolated the binary question and tested when its answer becomes certain.

## How parallel work changes the result

I enumerated every ordered sequence of twelve passes or failures. For each of the 4,096 sequences, I launched simulated attempts in equal groups and checked the results after each group. I stopped only when both outcomes appeared or all twelve attempts were complete.

| Attempts per group | Attempts across all sequences | Mean per sequence | Fewer attempts than running all twelve |
| ---: | ---: | ---: | ---: |
| 1 | 12,284 | 2.999 | 75.01% |
| 2 | 13,648 | 3.332 | 72.23% |
| 3 | 15,792 | 3.855 | 67.87% |
| 4 | 18,560 | 4.531 | 62.24% |
| 6 | 25,344 | 6.188 | 48.44% |
| 12 | 49,152 | 12.000 | 0.00% |

All six schedules agreed with counting passes across the full sequence. Launching all twelve together saved no work. Smaller groups can add waiting time between rounds.

## A shortcut that fails

Always stopping after two attempts misclassified 2,046 sequences. Two passes can still be followed by a failure. Two failures can still be followed by a pass. Only disagreement settles the question early.

## Reproduce the check

Read the integers 0 through 4,095 as twelve binary digits each, including leading zeros. The full answer is yes when the sum is 1 through 11. Compare each group boundary with that answer. Independently, round the position of the first different digit up to the next group boundary, keeping twelve for uniform sequences. The two counts agree in every row of the [data](mixed.csv).

Every sequence has equal weight here. Real tasks can produce long runs of identical outcomes. These percentages describe a simulation, not measured savings on ArtRL. Keep all attempts when estimating a pass rate, collecting training data or reviewing trajectories. Treat missing results separately.

[Release Fieldnotes](./) · [Credits](https://github.com/bboxy450/release-fieldnotes/blob/main/ATTRIBUTION.md)
