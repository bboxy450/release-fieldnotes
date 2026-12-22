# Which passes fit in 64,000 tokens?

High effort produced more passes overall for both models. Count only successful trials that used at most 64,000 output tokens and the ordering flips. For DeepSeek, low effort led on that measure in all 25 harnesses. For GLM it led in 19, tied in one and trailed in five.

| Model | Effort | Within 32k | Within 64k | Within 128k | All passes |
|---|---|---:|---:|---:|---:|
| DeepSeek V4.1 Flash | Low | 3,654 | 6,450 | 9,351 | 9,658 |
| DeepSeek V4.1 Flash | High | 3,130 | 4,736 | 8,827 | 9,816 |
| GLM 5.3 Flash | Low | 6,049 | 7,646 | 8,019 | 8,075 |
| GLM 5.3 Flash | High | 4,286 | 7,309 | 8,860 | 9,113 |

At 128,000 tokens GLM already favors high effort. A single cutoff hides that change.

## How to check

Use the [Harness Leaderboard](https://huggingface.co/spaces/harness-hub/harness-leaderboard) v0.1.20 [trial export](https://huggingface.co/buckets/harness-hub/harness-leaderboard/resolve/results/trials.csv.gz). The live export can change. Exclude infra-excluded verdicts. For each model and effort, pool 585 scored trials from each of 25 harnesses, giving 14,625 per row. Compare benchmark and task lists across settings within each harness. Count pass verdicts with positive output_tokens up to each threshold. One high-effort pass per model had missing or zero output and contributes only to the overall total.

These are raw counts. The leaderboard weights benchmarks differently. This retrospective filter cannot predict how agents adapt to a hard cap. Test that separately by rerunning matched tasks with an enforced budget and recording truncations.

[Counts including 16k](token-window.csv) · [Release Fieldnotes](./) · [Credits](https://github.com/bboxy450/release-fieldnotes/blob/main/ATTRIBUTION.md)
