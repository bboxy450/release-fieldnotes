# Two histories, one total, different answers

Swap the writes (+1, −1) for (−1, +1). Both end at zero. Ask what was written after the first position and the answer changes from −1 to +1. A cache that remembers the old first position can give a wrong answer even when the new total is correct.

[The AI Timeline](https://x.com/TheAITimeline/status/2134821939621556322) pointed me to [Bidirectional Causal Attention by Bailin Wang and Chong Wang](https://arxiv.org/pdf/2612.22625). Equation 2 gives a way to check this behavior with small integers. For the plain additive case, the writes after position i through t sum to the inclusive prefix at t minus the inclusive prefix at i.

## Replay after an edit

I generated all 64 six-write histories over −1 and +1. Each was replaced with each of the other 63 histories. For every ordered pair I compared all six suffix sums with direct summation on the new history.

| Cache policy | Wrong in 4,032 edits | Wrong in 860 equal-total edits |
| --- | ---: | ---: |
| Use the new total with all old prefixes | 4,032 | 860 |
| Refresh only the last prefix | 3,968 | 860 |
| Keep the common prefix and recompute from the first change | 0 | 0 |

The second policy always passes a check at the last position because that suffix is empty. It gets the whole row right only for the 64 edits that change just the final write.

[Grouped results](prefix.csv). The flags indicate equal totals, any mismatch with stale prefixes, and any mismatch after updating only the last prefix. One means yes. The common-prefix reconstruction matched the direct calculation in every comparison.

## A regression test for replay

Start with the two-write example, branch at the first position and check both suffixes. Then switch back and check again. Comparing only the final total misses the changed intermediate answer.

This is a scalar test of the ungated identity and two deliberately broken reuse policies. It does not test a trained model, establish a bug in BCA, or measure speed. Different internal states can also produce the same model output.

[Release Fieldnotes](./) · [Credits](https://github.com/bboxy450/release-fieldnotes/blob/main/ATTRIBUTION.md)
