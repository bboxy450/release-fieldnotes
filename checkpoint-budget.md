# How early is checkpoint three?

A forecast uses three of 95 checkpoints. How far had training progressed when the last of those three was saved? In these synthetic schedules the answer ranges from 3.16% to 26.32%.

| Schedule | Third checkpoint | Share of 9,500 units | Saves within 23% |
| --- | ---: | ---: | ---: |
| Uniform | 300 | 3.16% | 21 |
| Recording begins at 20% | 2,062 | 21.71% | 4 |
| Sparse early saves | 2,500 | 26.32% | 2 |

A rule that takes the first three saves admits an over-budget point in the last row. Filtering by cumulative compute first excludes it. If the fit requires three points, report insufficient evidence for that schedule.

## What the paper measured

In [Universal scaling law, section 7.1 and Figure 12](https://arxiv.org/html/2611.35517v2), Bu and colleagues used the smaller-model trajectories, a supplied endpoint law and three early MAI-Base-2 checkpoints. The authors say those three came before 23% of training. They held out the other 92, including the final checkpoint. The observed target trajectory covers roughly the last 80% of compute.

## Reproduce the cutoff test

The [285 synthetic rows](checkpoint-budget.csv) use 95 saves per schedule. Save every 100 units for the uniform case. For the late start, space 95 saves evenly from 1,900 through 9,500. For the sparse start, save at 500 and 1,500, then space 93 saves evenly from 2,500 through 9,500. Round to the nearest integer.

Compare the first three rows per schedule against the cutoff of 2,185 units. Only the third sparse save crosses it. These schedules test bookkeeping. They do not reconstruct the paper’s checkpoints or measure forecast accuracy.
