# What one extra solved run can hide

A team that stops by vote solved 35 of 42 runs. A team that kept working until timeout solved 34. Could the vote have lost any successes? The totals alone allow anywhere from zero to seven.

[Haizhou Shi and colleagues, Appendix J.5 and Figure 30](https://arxiv.org/pdf/2612.31265#page=41) compared four GPT-6-Luna workers on 14 TB2.1 tasks, three runs each. Both conditions kept ownership rules. With voting, all active workers had to agree on the same main commit.

| Stopping rule | Solved | Million tokens per run | Million tokens spent per solve |
| --- | ---: | ---: | ---: |
| Time limit | 34/42 | 22.7 | 28.04 |
| Vote | 35/42 | 12.8 | 15.36 |

Using the rounded means, voting saved about 44% per run and 45% per solve. The second measure divides all tokens, including failed runs, by successes.

## Eight possible overlaps

I enumerated nonnegative counts for both solved, vote only, timeout only and neither, keeping the total at 42 and each success count fixed. If 34 slots overlap, voting gains one and loses none. If 27 overlap, it gains eight and loses seven. An overlap of 26 fails the control because it would require 43 slots.

These are hypothetical pairings from aggregate counts. They do not identify actual regressions or prove the runs used matched seeds. The paper separately reports three late fixes among 26 retained timeout runs. Those snapshots answer a different question.

For a rollout, pair runs by task and seed, keep the evaluator fixed, and inspect each timeout-only success before adopting the cheaper policy. Record the agreed commit and its test verdict separately.

[All eight possibilities](vote.csv) · [Release Fieldnotes](./) · [Credits](https://github.com/bboxy450/release-fieldnotes/blob/main/ATTRIBUTION.md)
