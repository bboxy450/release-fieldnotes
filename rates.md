# How much does averaging decode rates matter?

[Liquid AI](https://www.liquid.ai/blog/lfm3-dflash2) reports the mean of five text benchmark rates for LFM3-1.7B with DFlash2. What if each benchmark had to produce the same number of tokens, one after another?

| Device | Published mean | Published range | Equal output per set | Largest reduction |
| --- | ---: | ---: | ---: | ---: |
| Apple M5 Max | 1,353 | 1,172–1,482 | 1,336.06–1,345.08 | 1.25% |
| Galaxy S26 Ultra | 178 | 164–190 | 177.20–177.61 | 0.45% |

Rates are tokens per second with recommended sampling. The last two columns are conditional estimates. I treated the displayed means and endpoints as exact and assumed integer rates for each set.

## Reproduce the range

For equal output, divide total tokens by total time. With five constant rates this gives five divided by the sum of their reciprocals.

Fix one minimum and one maximum. Enumerate sorted triples within the range whose sum completes five times the mean. I found 9,351 possible triples for the Mac and 94 for the phone. The most uneven feasible triple gave the lowest rate, and the most balanced gave the highest. Five identical rates of 100 returned exactly 100.

## What remains unknown

The published sampling baselines are 400 and 40 tokens per second. The phone baseline used 50 prompts per text set. The drafted greedy rates of 1,596 and 214 use different decoding settings. Neither those greedy rates nor this calculation establishes a matched speedup for a user workload.

This is a sensitivity check using published aggregates. It excludes prompt processing, variable output lengths and hardware replication. For a replay, log generated tokens and elapsed decode time per request for both engines on the same prompts.

[Counts and bounds](rates.csv) · [Release Fieldnotes](./) · [Credits](https://github.com/bboxy450/release-fieldnotes/blob/main/ATTRIBUTION.md)
