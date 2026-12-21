# Can counting duplicates pass a trace test?

Start with ABCDEFGH. Copy A over C and B over D. The result is ABABEFGH. A detector that flags every repeated symbol catches both edits and falsely accuses both donors. Swap C and D instead and it flags nothing.

[Ethan Mendes and colleagues](https://arxiv.org/html/2612.31328v1) train agents to detect replacements in recorded interactions. Their within-trajectory sampling keeps style similar. Can frequency alone still carry information? This small synthetic test isolates two ways to edit a trace.

| Original | Two copies | Swap |
|---|---:|---:|
| ABCDEFGH | 83.33% | 50% |
| AABBCCDD | 60.26% | 50% |

Each score is the mean of sensitivity and specificity across positions. Flag a position if its symbol occurs more than once in the edited trace. Ignore order, task and meaning.

For copies, enumerate all ordered choices of four distinct positions. Overwrite the first two with values from the last two in order. For swaps, exchange each ordered pair of distinct positions. Discard any case where either target stays unchanged. Count ordered assignments, including equivalent outputs. Both conditions change exactly two positions.

For the unique trace, copying always produces two true positives and two false positives. The swap preserves all counts. On the paired trace a swap makes the rule flag everything, which also scores 50%.

When testing a trace evaluator, report this baseline beside model scores and include swaps with the same number of edits. Check that each edit actually changes task validity before interpreting the comparison. These fixtures have no task semantics. They cannot establish reliance on duplicates in SOLO, whose sampling varies by task and can also use other trajectories.

[Counts and scores](copy-cues.csv) · [Release Fieldnotes](./) · [Credits](https://github.com/bboxy450/release-fieldnotes/blob/main/ATTRIBUTION.md)
