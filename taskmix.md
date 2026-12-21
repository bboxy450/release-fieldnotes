# A sentiment dip that reverses itself

A team switches models, sees positive ratings fall and switches back. Ratings recover. Could the same thing happen if neither model changed the experience within each task group?

Yes. Here is one synthetic example with 200 ratings per window.

| Window | Routine positives | Complex positives | Overall | Fixed 50/50 mix |
|---|---:|---:|---:|---:|
| Before | 144/160 | 20/40 | 82% | 70% |
| During | 36/40 | 80/160 | 58% | 70% |
| After | 144/160 | 20/40 | 82% | 70% |

Routine tasks stay at 90% positive. Complex tasks stay at 50%. Only the proportions change.

## Can the sign flip?

Raise both rates by five percentage points in the middle window. Now 38 of 40 routine ratings and 88 of 160 complex ratings are positive. The overall score still falls from 82% to 63%, while the fixed mix rises from 70% to 75%.

I varied the routine share from 10% through 90% in ten-point steps. For each mix I shifted both rates by −5, 0 or +5 points. In six of the nine improvement cases the pooled score was below the original 82%. The equal-weight comparison recovered the intended change in all 27 cases.

## What to display

Show the counts and raw rates alongside a comparison using the same task weights in every window. Choose those weights before inspecting the result. Leave the comparison open if a required group has no ratings.

[Zach Lloyd’s observation](https://x.com/zachlloydtweets/status/2134697968104001777) prompted this example. I used no Warp data. Standardizing the mix cannot rule out timing effects, selective feedback or effects that persist after a switch. [Bojinov and colleagues](https://arxiv.org/abs/2009.00148) discuss carryover in randomized switchback experiments.

[27 synthetic cases](taskmix.csv) · [Release Fieldnotes](./) · [Credits](https://github.com/bboxy450/release-fieldnotes/blob/main/ATTRIBUTION.md)
