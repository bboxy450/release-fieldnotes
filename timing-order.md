# A faster candidate can look slower

Suppose B takes three milliseconds less than A. On trial i, both would pay an extra i milliseconds. Running A four times and then B four times adds four milliseconds to the comparison. B now looks one millisecond slower.

[Replit’s benchmark report](https://frontier.replit.com/throwing-headcount-at-the-problem/) describes randomized interleaving. I tested a narrower question with a synthetic clock. Which fixed orders cancel a shared drift exactly in eight slots?

## Error in mean B minus mean A, in milliseconds

| Order | Linear | Quadratic | Cubic | First trial only |
|---|---:|---:|---:|---:|
| AAAABBBB | 4 | 28 | 178 | −3 |
| ABABABAB | 1 | 7 | 52 | −3 |
| ABBAABBA | 0 | −2 | −21 | −3 |
| ABBABAAB | 0 | 0 | 12 | −3 |
| BAABABBA | 0 | 0 | −12 | 3 |

For ABBABAAB, A occupies slots 0, 3, 5 and 6. B occupies 1, 2, 4 and 7. Each set sums to 14 and each sum of squares is 70. Any common additive combination of constant, linear and quadratic terms therefore cancels. Only this order and its label swap passed both drift checks among the 70 balanced orders. The pattern is the first eight symbols of the [Thue–Morse sequence](https://mathworld.wolfram.com/Thue-MorseSequence.html) with zero mapped to A.

## Reproduce

Choose every four-slot subset for A. Set A to 100 ms and B to 97, 100 or 103 ms. Add the same function of slot index to either implementation. Test zero, i, i², i³ and a separate 12 ms penalty at slot zero. Subtract the true difference from the observed difference of means.

The cubic and first-trial controls show where the cancellation fails. For a benchmark harness, inject known drift and verify the reported sign. Save the actual order and raw timings for real runs. This fixture measures no hardware speedup and assumes equally spaced slots with no carryover.

[Selected orders and controls](timing-order.csv) · [Release Fieldnotes](./) · [Credits](https://github.com/bboxy450/release-fieldnotes/blob/main/ATTRIBUTION.md)
