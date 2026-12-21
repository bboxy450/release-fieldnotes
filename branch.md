# When does a faster model become slower?

At batch size one, all six comparisons in [Williams et al., Table 7](https://arxiv.org/pdf/2612.04683#page=18) favor branching the final loop over running another sequential loop. At batch size 128, the smaller models lose that advantage.

For the first 150M comparison, branching saves 19% of decoding time at batch one and adds 20% at batch 128. If the original model spends half its decoding time in each setting, the two effects almost cancel. The published ratios imply a 0.5% increase overall.

## Six workload comparisons

Each ratio divides the branching model’s decoding time by the sequential model’s time. Below 1 means branching is faster. The final column gives the share of **baseline decoding time** spent at batch 128 where the two choices tie, assuming the rest runs at batch one.

| Size | Loops | B1 | B8 | B32 | B128 | Break-even share |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| 150M | 2 vs 3 | 0.81 | 0.80 | 0.91 | 1.20 | 48.72% |
| 150M | 3 vs 4 | 0.86 | 0.84 | 0.93 | 1.15 | 48.28% |
| 250M | 2 vs 3 | 0.75 | 0.76 | 0.84 | 1.05 | 83.33% |
| 250M | 3 vs 4 | 0.81 | 0.81 | 0.88 | 1.04 | 82.61% |
| 500M | 2 vs 3 | 0.71 | 0.72 | 0.79 | 0.95 | No crossing |
| 500M | 3 vs 4 | 0.78 | 0.79 | 0.84 | 0.96 | No crossing |

For both 500M comparisons, branching wins at all four measured batch sizes. No mix of the two endpoints reverses that result.

## Check the calculation

Let p be the share of baseline time at batch 128. The combined ratio is (1 − p) × B1 + p × B128. Set that to one and solve for p. I checked each crossing against direct time sums at every whole percentage from zero through 100. A rule that always picks the batch-one winner gets four of six batch-128 choices wrong.

The [data](branch.csv) use rounded CUDA graph ratios. Treat the crossings as estimates. Request counts alone cannot supply the time weights. This calculation assumes unchanged batches and additive decoding times. It excludes prompt processing, queueing and memory limits. I did not run the models.

For a deployment decision, replay the same requests with the actual batch distribution and check end-to-end latency before choosing a default.

[Release Fieldnotes](./) · [Credits](https://github.com/bboxy450/release-fieldnotes/blob/main/ATTRIBUTION.md)
