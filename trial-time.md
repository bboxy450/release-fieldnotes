# How often does a short output mean a short run?

Of 26,141 successful trials with at most 64,000 output tokens and known duration, **16,909 (64.7%) took longer than five minutes**. In the other direction, just 17 successful trials finished within five minutes while exceeding 64,000 tokens.

| Model | Effort | Met both | Met only token limit | Met only time limit | Met neither |
|---|---|---:|---:|---:|---:|
| DeepSeek V4.1 Flash | High | 2,322 | 2,414 | 7 | 5,072 |
| DeepSeek V4.1 Flash | Low | 2,744 | 3,706 | 10 | 3,198 |
| GLM 5.3 Flash | High | 1,936 | 5,373 | 0 | 1,803 |
| GLM 5.3 Flash | Low | 2,230 | 5,416 | 0 | 429 |

Report elapsed time separately. Even within one model and effort setting, the token cutoff admits many slow runs.

## Reproduce the comparison

From the [Harness Leaderboard](https://huggingface.co/spaces/harness-hub/harness-leaderboard) [trial export](https://huggingface.co/buckets/harness-hub/harness-leaderboard/resolve/results/trials.csv.gz), exclude infra-excluded rows. Each setting has 25 harnesses × 585 scored trials. Benchmark and task lists match across efforts within each harness. Select pass verdicts and exclude two passes with missing or nonpositive measurements. Split the rest by output_tokens ≤ 64,000 and trial_s ≤ 300. The export may update.

Adding the first two columns recovers each [previous token count](token-window.html). Swapping the first and last counts in the first row fails that check even though the total stays constant.

These thresholds describe recorded runs. No deadline was enforced. Trial duration can include tool, provider and environment delays. This comparison cannot isolate their effects or predict performance on a particular laptop.

[CSV with additional time thresholds](trial-time.csv) · [Index](./) · [Credits](https://github.com/bboxy450/release-fieldnotes/blob/main/ATTRIBUTION.md)
