# Which agent gets more tasks right per dollar?

Prime Agent wins on a single attempt. Pi leads on expected successes per dollar. Both results come from the same three points in [Prime Intellect’s INTELLECT-4 report, Figure 14](https://www.primeintellect.ai/papers/intellect-4.pdf#page=26).

The researchers held model weights fixed and varied the software running the model on a Terminal-Bench subset. I divided each reported pass fraction by its mean cached episode cost, including failed attempts.

| Harness | Pass rate | Mean episode cost | Expected passes per dollar |
| --- | ---: | ---: | ---: |
| Pi | 63.0% | $0.054 | 11.67 |
| Prime Agent | 71.6% | $0.067 | 10.69 |
| Claude Code | 66.7% | $0.192 | 3.47 |

For 1,000 comparable attempts, switching from Pi to Prime Agent projects 86 more successes for 13 additional dollars. That is about 15 cents per additional success. The choice depends on what an unresolved task costs you.

## Could rounding change the result?

I varied each of three rates by ±0.05 percentage points and each cost by ±0.0005 dollars. All 64 endpoint combinations preserved the order above. As a control, replacing all three costs with 0.054 dollars put Prime Agent first. Ranking by pass rate alone would miss the reversal.

## What remains unknown

This is arithmetic on published averages. I did not rerun the models. The calculation assumes a similar task mix and pricing. Rounding checks tell us nothing about sampling error. These data cannot isolate recursion or predict whether retrying a particular failed task works.

For a direct test, run each harness on the same tasks with the same overall spend limit. Count distinct tasks completed, include retry costs and report unresolved tasks.

[Release Fieldnotes](./) · [Credits](https://github.com/bboxy450/release-fieldnotes/blob/main/ATTRIBUTION.md)
