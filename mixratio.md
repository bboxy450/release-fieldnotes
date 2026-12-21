# Does a mixed workload clear 1.5×?

At 35% retrieval tokens and 65% code tokens, averaging two speedups gives **1.502×**. Comparing total decode times gives **1.493×**. That small difference changes the decision at an illustrative 1.5× target.

## Inputs

[Joshua Warren’s engineering article](https://joshuawarren.com/blog/neuralsplice-1-0-deep-dive/) gives these rounded RTX 3090 rates for Qwen4-35B-A3B Compact at 240K context, in tokens per second.

| Workload | Plain | Production | Strata Q4Lite + DFlash2 |
|---|---:|---:|---:|
| Code | 113 | 176 | 257 |
| Retrieval | 114 | 236 | 373 |

## Reproduce the comparison

For 650 code tokens and 350 retrieval tokens, divide each count by its rate, then add the two durations. Divide production time by candidate time. Repeat for retrieval shares from 0% to 100% in one-point steps.

The time ratio first reaches 1.5× at **42%** retrieval. The control averages workload speedups weighted by output token share and crosses at **34%**. Tokens take different amounts of time, so token share and baseline time share differ. Switching to plain decode as the baseline gives more than 2× across the entire grid.

This is a serial decode estimate using rounded published rates. Near the cutoff, rounding matters. No hardware rerun, prompt processing, concurrency or transfer costs are included. The separate 83.3× follow-up claim in the [launch post](https://x.com/JoshuaSWarren/status/2134722922992353757) is outside this test.

[101 workload mixes](mixratio.csv) · [Release Fieldnotes](./) · [Credits](https://github.com/bboxy450/release-fieldnotes/blob/main/ATTRIBUTION.md)
