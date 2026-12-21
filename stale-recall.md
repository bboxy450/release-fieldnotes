# The last answer can hide a stale one

Write A at step 1, correct it to B at step 5, then restore A at step 6. With a four-step window and two-step evictions, the first A moves into the archive at step 5. A reader that trusts the archive first gives A when it should give B. At step 6 it looks right again.

[Fast Weight External Memory](https://arxiv.org/html/2612.27029v1) by Samuel Yuan, Hongning Wang and Kaku Benti motivated this test of evaluation timing. This toy reader uses exact records. It does not run their model or estimate its error rate.

## What a final check misses

For two-step evictions, each row covers all 220 ways to place three writes in twelve steps.

| Values written | Wrong at least once | Wrong at the end | Missed by final check |
|---|---:|---:|---:|
| A → A → A | 0 | 0 | 0 |
| A → B → A | 204 | 112 | 92 |
| A → B → C | 216 | 160 | 56 |

Even three distinct values can hide a failure. Once the newest value reaches the archive, the broken reader can recover.

## Reproduce

Use one key. All other steps are padding. Append each step to a recent window. Whenever it exceeds four steps, move its oldest chunk into an ordered archive. Query after each step. Expect the last write anywhere so far, or no answer before the first write.

The deliberately broken reader returns the newest archived value if available, then falls back to the recent window. Reverse that priority for the control. Both readers ignore padding. For chunk sizes 1, 2 and 4, the control matched the full history on all 23,760 queries. These are repeated checks of synthetic traces, not independent samples.

For a replay evaluation, keep the first wrong step alongside the final answer. Include corrections that revert and corrections that persist.

[All counts](stale-recall.csv) · [Release Fieldnotes](./) · [Credits](https://github.com/bboxy450/release-fieldnotes/blob/main/ATTRIBUTION.md)
