# Does the ranking survive a different learning rate?

In [Wu et al., Tables 2 and 3](https://arxiv.org/pdf/2606.01155#page=14), the 75% sparse configuration had lower perplexity than dense training, and dense training beat 87.5% sparsity. This ordering held for all 27 ways to pick one reported rate per configuration. The narrowest lead was 0.01 perplexity at the printed precision.

| Sparsity | Nominal active parameters | Center rate relative to dense | Perplexity range | Relative nonzero FLOPs |
|---|---:|---:|---:|---:|
| Dense | 1,920M | 1× | 17.40–17.79 | 1 |
| 75% | 480M | 4× | 17.19–17.39 | 0.25 |
| 87.5% | 240M | 8× | 18.26–18.32 | 0.125 |

## What was held fixed?

These rows use the 1.92B architecture and 5.2B training tokens. The authors changed the learning-rate range with sparsity. Under the paper’s 6ND approximation, counting active weights gives the last column. Counting dense-equivalent weights gives the same cost for all three. Neither estimate measures elapsed GPU time.

## Check

Take the three reported perplexities in each row group and enumerate their Cartesian product. The 27 comparisons reuse nine measurements. They provide no estimate of variation across seeds. As a negative control, changing 17.39 to 17.40 introduces a tie and breaks the strict ordering check.

This narrow sweep cannot establish when repeated data stops helping. That requires comparing training trajectories over epochs. The [authors’ fitting notebook](https://github.com/boqian333/sparse-dc-scaling/blob/94414a83665d80bf15d3e081bbdf02c1a64118c1/fitting/fitting.ipynb) refers to CSV inputs I could not locate at that revision.

[Pairwise results](sparse-sweep.csv) · [Index](./) · [Credits](https://github.com/bboxy450/release-fieldnotes/blob/main/ATTRIBUTION.md)
