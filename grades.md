# How many tasks got all five grades?

Between **113 and 125 of 132 tasks** could have received all five grades in the Opus 5.6 Max effort run on FrontierCode 2.0. The [system card, section 8.4](https://assets.claude.com/7996e9381a207d0a7254bfc3aa6d8a39cb4f5fa9.pdf#page=223) reports 629 graded attempts across 129 tasks. The reported 57.6% best score came from Xhigh effort. These bounds apply only to Max.

## Where the range comes from

Of 660 planned attempts, 31 went ungraded. Three tasks received no grades, accounting for 15 missing attempts. That leaves 16 missing grades across tasks that each have at least one grade.

| Distribution of remaining omissions | No grades | Partial | All five |
| --- | ---: | ---: | ---: |
| One missing on each of 16 tasks | 3 | 16 | 113 |
| Four missing on each of 4 tasks | 3 | 4 | 125 |

I enumerated the nonnegative counts of tasks missing one, two, three or four grades whose weighted sum is 16. There are 64 distributions, covering every integer from 113 through 125 complete tasks. Both extremes reproduce the published totals. Treating all 129 covered tasks as complete would require 645 grades.

## What to report

For repeated evaluations, show how many tasks have zero through five grades, and identify the effort setting next to each score. A missing grade leaves the outcome unknown. These counts cannot establish the effect on accuracy or cost.

The same card’s Terminal-Bench 4.1 comparison used Max effort for both models with ten trials per task in an offline environment. Fallback models participated in different fractions of trials, so matching effort alone does not isolate model performance.

[All 64 distributions](grades.csv) · [Release Fieldnotes](./) · [Credits](https://github.com/bboxy450/release-fieldnotes/blob/main/ATTRIBUTION.md)
