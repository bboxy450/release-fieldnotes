# Same mismatch count, different weights

After switching from adapter A to B and back, I counted how many weights differed from a fresh A. The totals were identical after one and 100 cycles. A direct comparison of those two snapshots still found hundreds of differences.

This tests repeated in-place subtraction and addition with synthetic low-rank updates. [oMLX’s adapter release](https://github.com/jundot/omlx/pull/6361) prompted the question. It selects adapters using wrappers. I did not run its inference engine.

| Precision | Scale | Different from fresh A after 1 | After 100 | Different between 1 and 100 | Largest absolute error after 1 |
|---|---:|---:|---:|---:|---:|
| FP16 | 1/64 | 3,234 | 3,234 | 185 | 2.44e−4 |
| FP16 | 1/8 | 11,292 | 11,292 | 438 | 2.44e−4 |
| FP32 | 1/64 | 3,313 | 3,313 | 175 | 2.98e−8 |
| FP32 | 1/8 | 11,261 | 11,261 | 458 | 5.96e−8 |

Each row covers 131,072 entries. At scale 1/8, FP16 and FP32 have similar mismatch counts, but their peak absolute errors differ by a factor of 4,096. Compare actual values and error magnitudes when testing repeatability. These measurements say nothing about task accuracy or whether errors keep increasing.

## Reproduce

With NumPy 2.3.5, initialize default_rng separately for seeds 0 through 31. Draw a 64 × 64 standard normal base divided by eight. For each adapter in turn, multiply fresh 64 × 4 and 4 × 64 standard normal matrices and divide by 16. Apply the scale and cast the base and both updates to the target precision before the additions.

Start with base plus A. Subtract A, add B, subtract B, add A, rounding after every operation. Save cycles 1 and 100. Count unequal entries against the start and between snapshots. The CSV also reports differences from the base after subtracting A at the end.

Zero updates and fresh reconstruction from the unchanged base passed exact equality. Requiring exact recovery after arithmetic reversal failed, as did assuming equal counts imply equal snapshots.

[Per-seed CSV](adapter-return.csv) · [LoRA paper](https://arxiv.org/abs/2106.09685) · [Index](./) · [Credits](https://github.com/bboxy450/release-fieldnotes/blob/main/ATTRIBUTION.md)
