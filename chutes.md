# Ten requests can hide a twelvefold difference in work

For one Kimi K2.5 serving instance receiving ten requests in ten seconds, the 90th percentile of uncached input was 219,796 tokens. The 10th percentile was 17,839. An hourly average also misses much of this variation. In 4,927 of 11,366 windows, measured work was at most half the estimate based on that instance’s hour. In 254 it was at least double.

## Which requests count?

[Jinyang Su’s study](https://susun-blog.com/blog/prefill-parallelism/) reports 11,874 windows. Counting ten requests with token measurements reproduces that number, including 508 windows with extra arrivals missing token counts. Restricting the analysis to exactly ten arrivals, all measured, changes the count but leaves the spread intact.

| Ten-second selection | Windows | p10 | Median | p90 |
|---|---:|---:|---:|---:|
| Ten measured requests | 11,874 | 18,016.5 | 94,374.5 | 220,248.5 |
| Ten arrivals, all measured | 11,366 | 17,839 | 93,825.5 | 219,796 |

## Reproduce the comparison

Derived from [Chutes metadata](https://huggingface.co/datasets/harvardMadsys/chutes_metadata/tree/85722e694bf7bb8a5a5ccdf70424fa5998372467) by [William Nixon, Jon Durbin, Florian Standhartinger, Haryadi S. Gunawi and Juncheng Yang](https://arxiv.org/abs/2608.13573), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). I aggregated the last trace shard (00044) over its eleven complete normalized days, December 22 through January 1 inclusive. Joining chute_models on chute_id yielded moonshotai/Kimi-K2.5-TEE as the only matching Kimi 2.5 variant in that period.

Group by instance and clock-aligned ten-second start interval. Of 5,634,587 arrivals, 223,978 lacked token counts. Sum input minus cached prefix tokens for measured requests. Compute continuous percentiles across qualifying windows. As a negative control, counting ten arrivals without checking measurement coverage produced 13,223 windows and failed the published count check.

For each window, compare its sum to ten times the mean uncached tokens per measured request across the same instance and hour, including the window itself. This is a retrospective comparison. Token counts alone cannot establish latency or which GPU scheduling strategy wins.

[Aggregated counts](chutes.csv) · [Index](./) · [Credits](https://github.com/bboxy450/release-fieldnotes/blob/main/ATTRIBUTION.md)
