# Same number of forced stops, different questions

The base model and shuffled control in [NemoSand](https://github.com/RNA4219/NemoSand) each hit a forced stop on 58 of 128 questions. Matching task IDs showed that three stops disappeared and three new ones appeared.

| Configuration vs reference | Stops removed | Stops added | Net |
| --- | ---: | ---: | ---: |
| Full vs base | 12 | 6 | −6 |
| Full vs shuffled | 11 | 5 | −6 |
| Shuffled vs base | 3 | 3 | 0 |

## What the accuracy comparison shows

The full configuration answered 71 questions correctly, compared with 60 for base and 64 for shuffled. Against base, 13 answers improved and two regressed (exact paired p = 0.0074). Against shuffled, ten improved and three regressed (p = 0.0923). The second comparison leaves the contribution of the memory mapping uncertain.

## Reproduction

From the [pinned results](https://github.com/RNA4219/NemoSand/tree/35dce27f992ad457e1e25479c3fb25f7f99a99ab/results/mxfp4_aaii_bf), join each metadata TSV on task_id. Count forced changes from 1 to 0 and 0 to 1 separately. Each file had 128 unique matching IDs. Reversing row order preserved every count. Removing one ID caused the check to reject the comparison.

I recomputed all six two-sided exact McNemar tests using the published discordant counts and a binomial distribution with probability 0.5. The CSV reports unadjusted p-values. The metadata lacks per-item correctness labels, so these results cannot link a particular stop change to an improved answer. I did not rerun inference.

[Six comparisons](nemo.csv) · mx0 base, mx1 full, mx1_pf prefill only, mx2 shuffled · [Release Fieldnotes](./) · [Credits](https://github.com/bboxy450/release-fieldnotes/blob/main/ATTRIBUTION.md)
