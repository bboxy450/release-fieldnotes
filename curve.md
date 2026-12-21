# When does an 18% peak gain clear a 40% target?

Suppose a team needs 40% more throughput per GPU while maintaining a specified speed per user. At 100 tokens/s/user the reported improvement clears that bar. At 150 it falls short.

[LightSeek’s announcement](https://x.com/lightseekorg/status/2134941526136586453) points to [InferenceX’s December 15 and 21 comparison](https://inferencex.semianalysis.com/news/2026-12-21-kimi-k31-pro-gb300-tokenspeed) of [TokenSpeed](https://github.com/lightseekorg/tokenspeed) on Kimi K3.1 Pro, GB300 NVL72, AgentX. Peak input plus output throughput rose from 61,029 to 71,992 tokens/s/GPU. Dividing the peaks gives 1.1796×. Holding P90 user speed fixed gives different ratios.

| P90 tokens/s/user | Reported throughput ratio | 10% target | 40% target | 60% target |
|---|---|---|---|---|
| 100 | 1.54× | Pass | Pass | Fail |
| 150 | 1.32× | Pass | Fail | Fail |

## Two ways to get the decision wrong

Compare each ratio with 1 plus the required gain. Replacing both rows with the peak ratio gives one false rejection in six decisions, at 100 and 40%. Replacing both with 1.54× gives one false acceptance, at 150 and 40%. Moving each reported ratio by ±0.005 leaves all six decisions unchanged.

Record the requested speed, percentile and workload alongside the throughput comparison. If the requested point is missing, show it as unavailable.

These are illustrative targets applied to published ratios. I checked the arithmetic and decision rule only. I did not rerun the hardware, reconstruct the curves or estimate measurement uncertainty.

[Six comparisons as CSV](curve.csv) · [Release Fieldnotes](./) · [Credits](https://github.com/bboxy450/release-fieldnotes/blob/main/ATTRIBUTION.md)
