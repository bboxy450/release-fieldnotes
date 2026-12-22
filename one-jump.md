# One difficult step, two different rankings

At 115 steps, a demonstration containing one difficult jump scores below a steady alternative. At 116 steps it wins. The jump is unchanged.

This constructed example builds on [Chakraborty, Ziems and colleagues, Pedagogical RL](https://oasys-lab.org/papers/pedagogical-rl.pdf), Equation 1 and Figure 10. The authors already describe how adding easy steps dilutes a jump. Here I calculate where the ranking reverses for a specific pair.

## Try the comparison

Assume both answers are correct. At each step the gap is the natural log of the ratio between the student’s top token probability and the probability it assigns to the demonstrated token. Compare two sequences of length n.

- One jump has one gap of 6 and all other gaps zero.
- Steady has a gap of 1.5 everywhere.

Set λ to 1. For positive β, the one-jump score is (1 + (exp(6β) − 1) / n) raised to the power −1/β. The steady score is exp(−1.5), about 0.22313. Higher scores win.

| β | First length where one jump wins |
| ---: | ---: |
| 1 | 116 |
| 2 | 8,528 |
| 4 | 65,823,129 |

Take the integer part of (exp(6β) − 1) / (exp(1.5β) − 1) and add one. I checked each boundary and its predecessor by substitution. The [15-case CSV](one-jump.csv) compares direct sums with the closed form for five sampled lengths and three β values. At length 8 the mean-gap score already favors the jump. The maximum-gap score always favors steady.

For a scoring regression test, record the largest gap, its position, sequence length and β alongside the score. Check the ordering on both sides of the boundary. These are synthetic scores. They do not estimate student accuracy or reproduce the paper’s training runs.
