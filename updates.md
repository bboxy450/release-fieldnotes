# Did the update help?

On HELMET at 64K context, the Delta model beat a separately trained baseline by **0.8 points**. Yet enabling its test-time updates cost **0.9 points** compared with leaving them off in the same model.

[Jiyeon Kim’s thread](https://x.com/jiyeonkimd/status/2134810409530245617) led me to [Table 2 of Kim et al.](https://arxiv.org/pdf/2612.20740#page=4). I checked how often these two comparisons point in different directions.

## The control changes the answer

The paper calls the difference from standard continued pretraining *benefit*. It calls the difference between updates on and off in the same trained checkpoint *effect*. Both use the enabled model as the first score.

| Suite | Positive benefit | Effect positive | Effect zero | Effect negative |
| --- | ---: | ---: | ---: | ---: |
| RULER | 5 | 4 | 1 | 0 |
| HELMET QA and ICL | 16 | 6 | 2 | 8 |
| Total | 21 | 10 | 3 | 8 |

The last three columns partition the positive-benefit cases. A rule that credits the runtime update whenever the trained system beats the baseline would give it credit in eight cases where disabling it scored higher. All eight came from HELMET.

## Reproduce the count

[Download 48 pairs](updates.csv) extracted from the published Benefit and Effect columns for Qwen3-4B-Base. Cross six learning rules with four context lengths and two suites. Exclude average rows. Count positive benefit paired with negative effect. Reverse the signs as well and the total with opposite signs is 17 of 48.

As a sensitivity check, require both magnitudes to exceed 0.1 points. Seven of the eight cases remain, and 13 pairs overall still have opposite signs. This cutoff checks sensitivity to small values. It is unrelated to statistical significance.

The entries are rounded means over three evaluation sets. They share models and tasks. These counts describe this table only. I did not rerun model inference.

For a feature evaluation, keep the same trained checkpoint and inputs, switch the feature off and on, and report that difference beside the comparison with the baseline system.

[Release Fieldnotes](./) · [Credits](https://github.com/bboxy450/release-fieldnotes/blob/main/ATTRIBUTION.md)
