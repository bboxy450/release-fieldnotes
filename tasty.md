# How many recovered timeouts could change a TastyBench lead?

On MLE-bench, GPT-5.6 Sol averaged 0.31028 and Kimi K3 averaged 0.29591 across 310 generated plans each. If five of Kimi’s zero scores became ones and everything else stayed fixed, Kimi would take the lead. Four would leave it behind.

[Olga Golovneva and colleagues](https://facebookresearch.github.io/RAM/blogs/tastybench/) used a fixed executor. Their [Task 2 summary](https://raw.githubusercontent.com/facebookresearch/RAM/b3930a0b016c55dbc982c339172fc22d95a0a276/projects/tastybench/assets/task2_final_summary.json) counts 293 timeouts across 2,325 plans. The family totals cover all five planners. They cannot tell us whether the runner-up had enough timeouts to recover, or whether changing executors would help.

| Family | Mean-of-five leader | Runner-up | Recoveries at 1.0 | At 0.5 |
| --- | --- | --- | ---: | ---: |
| MLGym | Kimi K3 | GPT-5.6 Sol | 2 | 4 |
| AIRS-Bench | Muse Wonder | Muse Spark 1.2 | 7 | 13 |
| MLE-bench | GPT-5.6 Sol | Kimi K3 | 5 | 9 |

For each family, multiply the unrounded mean gap by plans per planner, divide by the reward gained per recovery, round down and add one for a strict lead. I also counted up from zero. All six crossings agreed. One fewer fell short in every case. Giving both planners equal gains preserved their order.

To measure executor sensitivity, replay the same plans under two executors with identical budgets, graders and audit decisions. Report paired scores and timeouts by planner, including regressions on previously successful plans.

[Data](tasty.csv) · [Release Fieldnotes](./) · [Credits](https://github.com/bboxy450/release-fieldnotes/blob/main/ATTRIBUTION.md)
