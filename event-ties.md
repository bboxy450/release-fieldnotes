# Sorted events, wrong final state

A log records **on** and then **off** at the same timestamp. A page break separates them. The second page loads first. Merging by time with that page first gives **off** and then **on**. Every record survives, timestamps are sorted, and the switch ends up on.

[Zerolang’s experimental proof guide](https://github.com/vercel-labs/zerolang/blob/v0.14.3/docs/experimental/prove.md) separates specification review from proving code against a specification. Here is a small example of what a reviewer can catch.

## Which checks notice?

Across 8,960 synthetic two-page replays, the deliberately incomplete merge passed the timestamp and record checks every time. It changed the order in 6,720 cases. The final value differed in 1,760. Checking the final value alone missed the remaining 4,960 ordering errors.

| Split after event | Cases | Changed order | Wrong final value |
|---|---:|---:|---:|
| 1 | 1,792 | 1,344 | 96 |
| 2 | 1,792 | 1,344 | 192 |
| 3 | 1,792 | 1,344 | 320 |
| 4 | 1,792 | 1,344 | 480 |
| 5 | 1,792 | 1,344 | 672 |

## Reproduce

Give six writes to one switch distinct log positions. Enumerate all 28 nondecreasing timestamp sequences over 0, 1 and 2, all 64 on/off sequences and five page cuts. Feed the later page first to Python’s heapq.merge. Compare a timestamp key with a (timestamp, original log position) key.

A stable merge respects the input order it receives. That order can differ from the source log. The timestamp-only result changed exactly when equal timestamps crossed the cut. The composite key restored the original sequence in every case.

This bounded Python test assumes one authoritative log and monotone timestamps. It does not establish ordering across independent writers or measure a production error rate. No Zerolang proof was run.

[Results](event-ties.csv) · [Related paper on stable mergesort](https://arxiv.org/abs/2403.08173) · [Release Fieldnotes](./) · [Credits](https://github.com/bboxy450/release-fieldnotes/blob/main/ATTRIBUTION.md)
