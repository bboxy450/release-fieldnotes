# Which model keeps enough of the old skill?

Suppose your current model scores 80 on an old task and 60 on a new one. You need at least 75 on the old task. Which additional checkpoint helps?

| Option added | Old score | New score | Overall gain | Best new score at a 75 minimum |
|---|---:|---:|---:|---:|
| A | 70 | 70 | 7.0 | 60 from the current model |
| B | 80 | 68 | 6.4 | 68 from B |

**B is the only upgrade that meets the requirement.** A makes a bigger improvement across the range of possible requirements. These are synthetic scores.

## Reproduce the calculation

[Wu and colleagues](https://arxiv.org/html/2612.34081v1) measure frontier gain by adding a set of candidates to fixed controls. At each old-task minimum, keep the best eligible new-task score and subtract the best eligible control score. Integrate up to the maximum control accuracy and divide by 100.

A raises the score by 10 over 70 points of the range, giving 7. B raises it by 8 over 80 points, giving 6.4. With both candidates, the gain is (70 × 10 + 10 × 8) / 100 = 7.8. Summing over integer minima 1 through 80 gives the same results for these integer scores.

Adding A twice gave 7 again. Adding only a weaker checkpoint scoring 75 and 55 gave zero. A deliberately wrong linear interpolation between A and the current model predicts 65 at the minimum of 75. No eligible checkpoint achieved 65.

## What a comparison should show

Report the eligible checkpoint alongside the overall gain. Keep training work visible too. In §3.2 and Appendix B.1 the proof runs share a task schedule, but preparing one simulated donor adds 2,288 updates. Two 260-update proof runs sharing that donor total 2,808 updates before evaluation. Four merge scales per run give eight evaluations, not eight training runs.

Update counts alone cannot establish equal compute. This checks the scoring rule and schedule arithmetic without reproducing model training.
