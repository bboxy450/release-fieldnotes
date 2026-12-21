# When four names start the same way

A [Vals AI report](https://www.vals.ai/research/hand-built-language-model) measures the cost of predicting a fictional name again after seeing the first letter. How well could a simple lookup do when several names share a prefix?

Give both predictors the initial T. Score the remaining eight ASCII bytes in bits, lower is better. Both see the correct prefix before each prediction.

| Names in history | Target | Latest match | All matches |
|---:|---|---:|---:|
| 0 | New | 64.00 | 64.00 |
| 1 | Repeat | 0.59 | 0.59 |
| 2 | Repeat | 6.71 | 1.59 |
| 4 | Repeat | 9.78 | 2.59 |
| 4 | New | 20.76 | 20.76 |

The single repeat barely tests which name to choose. With four possibilities, the latest match bets on one ending. When it guesses wrong, the unlikely byte is expensive. Sharing probability across matches costs about two extra bits over the single repeat. Neither rule anticipates a new ending.

## Reproduce the comparison

Use every ordered selection of zero, one, two or four distinct names from Talvoriax, Talvoriby, Talvoricz and Talvoridw. Score each selected name equally as a repeat. Separately score Talvoriev as unseen.

At each byte, collect past names beginning with the observed prefix. Allocate 95% probability to the next byte of the latest match or split it equally among all matching names. Spread the other 5% uniformly over 256 bytes. With no matches use a uniform distribution. Sum negative base-two log probabilities and average across cases. A uniform predictor always spends 64 bits.

This is a synthetic lookup baseline with known word boundaries and a chosen smoothing rate. It cannot explain the reported model's internals. For a recall evaluation, vary history order and include unseen endings before drawing conclusions from a cheap repeat.

[Full results](name-recall.csv) · [Release Fieldnotes](./) · [Credits](https://github.com/bboxy450/release-fieldnotes/blob/main/ATTRIBUTION.md)
