# What happens if one dataset is missing?

[Leo Segre’s TracksTo4DGS](https://x.com/LeoSegre/status/2134920169718009936) leads MoVieS on all three published averages when both methods receive 13 input frames. I removed each dataset in turn. Eleven of twelve comparisons kept the same leader. The exception was perceptual distance after removing DyCheck.

## The six sequences that change the result

[Table 7 in Appendix E.1](https://arxiv.org/pdf/2612.00210#page=19) reports results on common targets. Each sequence counts equally. Lower LPIPS means less perceptual distance from the reference.

| Dataset | Sequences | MoVieS LPIPS | TracksTo4DGS LPIPS |
| --- | ---: | ---: | ---: |
| ADT | 4 | 0.042 | 0.051 |
| Aria | 7 | 0.138 | 0.147 |
| TUM | 3 | 0.185 | 0.157 |
| DyCheck | 6 | 0.419 | 0.348 |
| All | 20 | 0.21015 | 0.18960 |
| Without DyCheck | 14 | 0.12064 | 0.12171 |

DyCheck contributes 6 × 0.071 = 0.426 to the sum of differences in favor of TracksTo4DGS. The other 14 sequences together favor MoVieS by 0.015. Dividing by 14 leaves a narrow margin of about 0.00107.

## Check the arithmetic

For each method, multiply the dataset means by their sequence counts, sum and divide by the retained count. Before dropping anything, all six reconstructed averages agree with the published values to within one unit of the last printed digit. Then drop one group at a time. [All 15 rows](omit.csv) use positive differences for a TracksTo4DGS lead, reversing the subtraction for LPIPS.

PSNR and SSIM retain their leader under every omission. The LPIPS reversal is small. Rounding the input means to three decimals can move their difference by up to 0.001 under nearest rounding. Raw sequence scores would be needed to assess sampling uncertainty.

A benchmark report should show the included groups and counts beside its score. When a group fails to load, mark the run incomplete and compare both methods on the same remaining inputs.

This is a sensitivity check using rounded published values. I did not rerun either reconstruction model. The full result remains the appropriate comparison for the complete suite.

[Project](https://research.nvidia.com/labs/par/projects/tracks-to-4dgs/) · [4DGT](https://arxiv.org/abs/2506.08015) · [Release Fieldnotes](./) · [Credits](https://github.com/bboxy450/release-fieldnotes/blob/main/ATTRIBUTION.md)
