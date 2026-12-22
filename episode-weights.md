# When one more pass beats five

Suppose two agents start with identical scores. Agent A passes one more MusicBrainz Picard episode. Agent B passes five more Tig episodes. Everything else stays fixed. **A gains more ProgramBench Pro points.**

The [scoring rule](https://github.com/Einsia/ProgramBench-Pro/blob/affb93737a6381a03e82e951175204d22e1b1579/README.md) gives each of the 37 applications equal weight. The [task catalog](https://github.com/Einsia/ProgramBench-Pro/blob/affb93737a6381a03e82e951175204d22e1b1579/docs/tasks.md) lists 48 episodes for Picard and 272 for Tig. Each application can contribute 100/37 points, so a single Picard episode carries 272/48 ≈ 5.67 times the weight of a Tig episode.

| Change | Official gain in points | Gain if all episodes were pooled |
|---|---:|---:|
| A · 1 Picard pass | 0.05631 | 0.02662 |
| B · 5 Tig passes | 0.04968 | 0.13312 |

## Reproduce the comparison

For each catalog row, check that program and GUI counts add to the episode total. All 37 rows passed and their totals summed to 3,756.

Multiply 100/37 by the extra passes divided by that application’s episode count. For the pooled comparison, multiply 100 by the extra passes divided by 3,756. Compare before rounding. Both formulas give 100 for a perfect run, so a perfect-score test alone misses the difference.

Keep the application counts beside the final score. A reader can then check whether an improvement reflects broader application coverage or more successful scenarios overall.

These are hypothetical changes using the published catalog. They establish no change in the [paper’s](https://arxiv.org/abs/2612.33947) model rankings.
