# One predictable step can change which example scores better

In a synthetic example, a sequence with one difficult step scores worse than a steady alternative at length 12 and better at length 13. The hardest step stays exactly the same.

[Chakraborty, Ziems and colleagues](https://noahziems.com/pedagogical-rl) use the gap between the log probability of the student’s preferred token and that of the demonstrated token. Their penalty gives extra weight to large gaps. I tested the penalty in isolation at β = 5, as in their maze illustration.

| Steps | One gap of 2, others zero | Every gap 1.5 |
| ---: | ---: | ---: |
| 8 | 1.5842 | 1.5000 |
| 12 | 1.5031 | 1.5000 |
| 13 | 1.4871 | 1.5000 |
| 32 | 1.3071 | 1.5000 |

Lower penalties give higher learnability scores at a fixed positive reward scale. For the single spike, the penalty is `ln((exp(10) + T − 1) / T) / 5`. It drops below 1.5 when T exceeds `(exp(10) − 1) / (exp(7.5) − 1)`.

## Controls and limits

Direct evaluation agreed with the algebraic form to within 1e−12. Repeating the entire sequence twice preserved the penalty. Adding only predictable steps changed the fraction of difficult steps.

For a trace comparison, show the maximum gap and length beside the aggregate score. Compare similar lengths before concluding that a difficult step became easier. This example uses invented gaps and tests no trained model. It cannot establish how often this occurs in real training.

[Seven lengths](spike.csv) · [Release Fieldnotes](./) · [Credits](https://github.com/bboxy450/release-fieldnotes/blob/main/ATTRIBUTION.md)
