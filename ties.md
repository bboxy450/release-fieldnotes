# When both pages mention C++

You want the C++ reference. One entry reads `C++ vs C#`, the other `C# vs C++`. Searching either snippet for `C++` gives two hits. Checking the original title gives one.

I replayed the five pairs that collapsed in the [RACINE-late normalization test](racine.html). Each original label served as a query in both candidate orders. I treated the normalized titles as tied and defined success as returning the requested title first.

| First result correct | Title alone | Both titles in snippet |
| --- | ---: | ---: |
| Keep input order | 10/20 | 10/20 |
| Prefer a literal substring anywhere | 20/20 | 10/20 |
| Prefer a case-sensitive full title match | 20/20 | 20/20 |

To reproduce the [40 trials](ties.csv), use the first and second fields as titles. For the cross-reference condition append ` vs ` and the other title to each snippet. Give matches one point, preserve order on equal points, then compare the winning title with the query. The substring rule loses its advantage as soon as each entry mentions its neighbor.

This is a synthetic known-title lookup. The exact rule has the answer by construction. No model ran and these scores say nothing about prose relevance. Try this only within ties for explicit identifier searches. Keep the original order when neither title matches, then measure ordinary queries separately.

[Source pairs](racine.csv) · [RACINE paper](https://arxiv.org/abs/2612.31336)
