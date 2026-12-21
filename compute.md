# A tenfold gap in one Chinchilla projection

[Arthur Mensch’s post](https://x.com/arthurmensch/status/2134902728568774739) led me back to [Hoffmann et al., Training Compute-Optimal Large Language Models](https://arxiv.org/abs/2203.15556v1). I compared all 27 projections in Tables 3 and A3 with the paper’s rough estimate of training work, six times the parameter count times the token count.

For 175 billion parameters and 12 trillion tokens, that estimate is **1.26 × 10²⁵ FLOPs**. [Table A3, Approach 3](https://arxiv.org/pdf/2203.15556v1#page=26) prints **1.26 × 10²⁴**. I kept the published value intact.

| Approach at 175B | Tokens, trillions | Reported FLOPs | Reported divided by estimate |
| --- | ---: | ---: | ---: |
| 1 | 3.7 | 3.85 × 10²⁴ | 0.991 |
| 2 | 4.3 | 4.54 × 10²⁴ | 1.006 |
| 3 | 12.0 | 1.26 × 10²⁴ | 0.100 |

## Could rounding explain it?

Allow half a unit in each last printed digit. Use 174.5–175.5 billion parameters, 11.95–12.05 trillion tokens and a reported coefficient of 1.255–1.265. Even the extreme ratios span only 0.0989 to 0.1011.

## Reproduce the check

[All 27 rows](compute.csv) pair nine sizes with three approaches. Convert labels to decimal counts, multiply parameters by tokens and six, then divide reported FLOPs by that estimate. The other 26 ratios range from 0.955 to 1.043 when rounded outward.

As a control, shift the reported exponent up and down one place on each of those 26 rows. All 52 mutations fall outside a 5% review band. This band describes this table. It is unsuitable as a universal accuracy requirement for the approximation.

A useful table importer would preserve the source value, show the independent estimate and link to the row for review. This check cannot determine which field caused the discrepancy. It says nothing about the actual compute consumed by a training run.

[Table 3](https://arxiv.org/pdf/2203.15556v1#page=8) · [Release Fieldnotes](./) · [Credits](https://github.com/bboxy450/release-fieldnotes/blob/main/ATTRIBUTION.md)
