# When a replay learns before feedback arrives

A replay can make delayed feedback look just as useful as instant feedback. In a synthetic SQLite test, changing one timestamp in the lookup gave a learner four correct answers before any labels were available.

[NeoCognition’s ApprenticeBench](https://neocognition.io/blog/apprentice-bench) switches from feedback after each bill to feedback at month end. That schedule inspired this test. I did not test the benchmark implementation.

## Six bills, two vendors

Each vendor appears three times with a fixed private label. A lookup returns the latest available label for the vendor and abstains if none exists. I tested all 20 distinct vendor orders. After the sixth bill, I replayed the same sequence as a second batch without new feedback.

| Schedule | First six correct | Second six correct | Premature reads across 20 orders |
| --- | ---: | ---: | ---: |
| Immediate feedback | 4 | 6 | 0 |
| Batch-end feedback | 0 | 6 | 0 |
| Batch-end, incorrectly backdated | 4 | 6 | 80 |
| No feedback at any point | 0 | 0 | 0 |

The scores held for every order. With immediate feedback, the learner misses each vendor once. The broken replay gets the same score by treating each bill’s submission time as the time its label arrived.

## Reproduce the check

Number decisions 1 through 12. Store the first six labels with release step equal to the bill number for immediate feedback, or 6 for batch-end feedback. Only read labels released strictly before the current decision. For the broken control, filter by bill number instead. For the no-feedback control, leave the table empty.

A second-batch score alone would miss this error. Record when each label became available and check every lookup against the decision time. This example assumes stable labels and no prior knowledge.

[Results](feedback-clock.csv) · [Release Fieldnotes](./) · [Credits](https://github.com/bboxy450/release-fieldnotes/blob/main/ATTRIBUTION.md)
