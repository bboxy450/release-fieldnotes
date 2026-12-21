# Which run reused more prompt tokens?

Run A reused every token in a short prompt and none in a long prompt. Run B reused 30% of each. Which would you pick for cache reuse?

| Synthetic run | Short prompt | Long prompt | Scored tokens reused |
|---|---|---|---|
| A | 100 of 100 | 0 of 900 | 100 of 1,000 (10%) |
| B | 30 of 100 | 270 of 900 | 300 of 1,000 (30%) |

**B reused three times as many tokens.** The [TokenSpeed AgentX recipe](https://github.com/lightseekorg/tokenspeed/blob/bdd7c929cd6ba39e3e794278d3447179ab72fb74/test/agentic_benchmark/kimi_k3.1/tokenspeed_agentx/README.md#outputs-and-reporting) counts only profiling rows. Add their cache-read tokens and divide by their total prompt tokens.

## Reproduce two reversals

Download the [six synthetic rows](reuse.csv). Group by run and try two changes separately.

1. Average each profiling request’s percentage. A leads 50% to 30%. This answers a different question because a 100-token prompt now counts as much as a 900-token prompt.
2. Restore token weighting but include warmup. Each run adds 1,000 prompt tokens, all reused for A and none for B. A leads 55% to 15%.

Reordering A or splitting its long prompt into nine equal misses preserved 10%. A warmup-only sample returned no score.

## What to show

Display the phase and both token counts alongside the percentage. Keep time to first token separate. The recipe’s P90 user speed excludes that wait. Measuring queue delay requires timestamps tied to the same request and worker.

This checks a reporting rule with invented inputs. It cannot establish a latency gain or reproduce [LightSeek’s benchmark](https://x.com/lightseekorg/status/2134941526136586453).

[Release Fieldnotes](./) · [Credits](https://github.com/bboxy450/release-fieldnotes/blob/main/ATTRIBUTION.md)
