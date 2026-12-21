# A returning view can accept an old save

Switch from view A to B and back to A. A delayed save from the first A still has the right name. In a small SQLite test it overwrote the current draft in four of twelve delivery orders.

[Pi Roam](https://docs.earendil.com/pi/latest/roam) describes applying plugin edits. [Shopify Shell](https://shell.app) describes shared business data. Those features prompted this test. I tested a separate fixture and make no claim about either product’s implementation.

| Check before writing | Stale writes accepted | Duplicate writes accepted | Wrong final draft |
| --- | ---: | ---: | ---: |
| None | 24 | 12 | 6/12 |
| View name | 12 | 12 | 4/12 |
| View instance | 0 | 12 | 0/12 |
| Instance and document revision | 0 | 0 | 0/12 |

## Reproduce the test

Start with one draft at revision zero. Mount A, B, then A again, assigning instance numbers 1, 2 and 3. Persist the active view separately from the draft. Close and reopen the database.

Queue a different replacement text from each instance, all based on revision zero. Deliver the third save twice. Try all 12 distinct orders from a fresh starting state for each check. Apply each condition in the update itself and increment the revision on every accepted write. Count affected rows, then reopen and compare the draft with the third instance’s text.

Checking the final text alone missed every duplicate in the instance-only case. Checking the revision too kept the count at one accepted save per order.

This assumes a single active editor and one intended save. It does not cover simultaneous authors, crash recovery or merging independent edits.

[Counts](reload.csv) · [Release Fieldnotes](./) · [Credits](https://github.com/bboxy450/release-fieldnotes/blob/main/ATTRIBUTION.md)
