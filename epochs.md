# Fifteen training schedules, eleven token totals

Two passes over 1.3 billion tokens and one pass over 2.6 billion tokens both process 2.6 billion tokens. A results table that uses total tokens as its only key would overwrite one of them.

I reconstructed the schedule grid from [Wu and colleagues’ paper](https://arxiv.org/html/2606.01155v1). Cross the three data budgets of 520 million, 1.3 billion and 2.6 billion tokens with 1, 2, 4, 8 and 16 passes. Four totals occur twice.

| Total tokens | Passes over 1.3B | Passes over 2.6B |
| --- | ---: | ---: |
| 2.6B | 2 | 1 |
| 5.2B | 4 | 2 |
| 10.4B | 8 | 4 |
| 20.8B | 16 | 8 |

## Reproduce the check

Load the [15 schedules](epochs.csv) into a dictionary keyed by total tokens. Count the entries, then reverse the input and repeat. Both orders keep 11 entries. Keying by total and unique tokens keeps all 15 in either order. For actual runs, also retain the run ID, model configuration and seed.

The authors’ [fitting notebook](https://github.com/boqian333/sparse-dc-scaling/blob/94414a83665d80bf15d3e081bbdf02c1a64118c1/fitting/fitting.ipynb) already separates total and unique tokens. The overwrite is a deliberately broken control. I could not find the referenced result CSVs in that revision, so this checks the schedule design only. I did not refit the loss curves.
