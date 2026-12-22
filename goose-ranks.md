# What does first place mean for Goose?

[Jack’s post](https://x.com/jack/status/2135148714008170853) calls Goose number one. In [Harness Leaderboard](https://huggingface.co/spaces/harness-hub/harness-leaderboard) v0.1.20, Goose shares rank one in four of its seven settings. Another harness has a higher point estimate in every setting. The post does not identify which comparison it means.

| Model | Effort | Rank | Sharing that rank | Higher scores | Goose | Best |
|---|---|---:|---:|---:|---:|---:|
| Qwen4 35B-A3B | high | 1 | 18 | 8 | 58.54% | 61.86% |
| Flint | default | 1 | 8 | 4 | 26.73% | 29.31% |
| DeepSeek-V4.1-Flash | high | 21 | 5 | 18 | 65.46% | 73.91% |
| DeepSeek-V4.1-Flash | low | 1 | 15 | 7 | 68.83% | 71.65% |
| Inkling 2 Mini | max | 11 | 8 | 10 | 43.88% | 48.31% |
| GLM-5.3-Flash | high | 1 | 4 | 2 | 67.72% | 70.45% |
| GLM-5.3-Flash | low | 13 | 11 | 15 | 55.64% | 61.68% |

Each row compares 25 harnesses. Rank counts include Goose. The [methodology](https://huggingface.co/spaces/harness-hub/harness-leaderboard/blob/main/README.md) groups results using paired bootstrap comparisons. A shared rank means the board did not resolve a difference. It does not establish identical performance.

## Replaying the scores

I checked the [release index](https://huggingface.co/buckets/harness-hub/harness-leaderboard/resolve/results/index.json) against the [trial table](https://huggingface.co/buckets/harness-hub/harness-leaderboard/resolve/results/trials.csv.gz). Those live paths may advance beyond v0.1.20.

Of 131,631 trials, 16,973 were excluded for infrastructure reasons. Goose had 585 scored trials in each setting and eight exclusions across all seven. Infrastructure exclusions are separate from scored failures.

Group scored attempts by harness, model, effort, benchmark and task. Average the pass indicators within each task, then average tasks within each benchmark, then average the two benchmarks. This reproduced all 196 published scores to within 0.000051 and matched every setup’s exclusion count. Ranks come from the board. I did not rerun its bootstrap.

As a control, pooling attempts within each benchmark missed two scores. Kimi Code with Flint and Oppi with Inkling 2 Mini had uneven attempt counts. Pooling gives tasks with more scored attempts more weight.

When sharing a result, include model, effort, score, rank group size and exclusions. A single rank drops all five.

[Goose snapshot](goose-ranks.csv) · [Release Fieldnotes](./) · [Credits](https://github.com/bboxy450/release-fieldnotes/blob/main/ATTRIBUTION.md)
