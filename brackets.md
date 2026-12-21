# What did the bracket warm-up save?

[Joël Niklaus](https://x.com/joelniklaus/status/2134673127364022776) reported a 21 billion token gap on Marin at 3B parameters. [Table 15](https://arxiv.org/pdf/2609.39827#page=25) compares 63 billion regular pretraining tokens after a synthetic warm-up with 84 billion from scratch. Including the roughly 1.05 billion warm-up tokens gives a gap of about **19.95 billion total tokens** between these checkpoints.

## Where the average comes from

| Category | Warm-up + 63B | Plain 84B | Plain 63B |
|---|---:|---:|---:|
| Reading comprehension | 59.1 | 60.0 | 58.2 |
| Science QA | 64.5 | 64.3 | 62.8 |
| Commonsense reasoning | 64.4 | 64.9 | 63.5 |
| Language modeling | 61.1 | 58.7 | 58.6 |
| Published average | 62.3 | 62.0 | 60.8 |

The warm-up run beats plain 63B in all four categories at the same regular pretraining budget. Against plain 84B it leads in two. The largest win is language modeling, represented by LAMBADA alone.

I averaged the rounded category scores with equal weight, reproduced all three averages to one decimal place, then omitted each category in turn. Only removing language modeling reverses the comparison with plain 84B. The remaining three categories average 0.4 points lower for the warm-up run.

This sensitivity check changes the question. Keep the full score and show the breakdown. The checkpoint gap cannot establish exact time to a target, compute savings or statistical significance. I did not train a model.

[Four omission tests](brackets.csv) · [Authors’ repository](https://github.com/gucci-j/verify-ppt-at-scale) · [Release Fieldnotes](./) · [Credits](https://github.com/bboxy450/release-fieldnotes/blob/main/ATTRIBUTION.md)
