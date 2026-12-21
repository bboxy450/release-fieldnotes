# What if the goal and the clock agree?

On the sixth move my agent reached the goal just as the step limit expired. Gymnasium returned a reward of 1 with both **terminated** and **truncated** set. On another route, the agent fell into a hole at the limit. Same flags, zero reward.

## Two decisions at the end of a run

Stop collecting the episode when either flag is true. For a one-step learning target, add the discounted next-state estimate only if the task has not terminated. That distinction matters when an external cap interrupts a continuing task.

I ran Gymnasium 1.4.0 on deterministic FrozenLake-v1, 4×4, slippery movement disabled, seed 7. I varied the external cap from one through seven moves on each route.

| Route | Cap | Outcome | Terminated | Truncated | Target |
|---|---:|---|---|---|---:|
| Down, down, right, down, right, right | 5 | One step short | No | Yes | 0.72 |
| Same | 6 | Goal at limit | Yes | Yes | 1 |
| Same | 7 | Goal before limit | Yes | No | 1 |
| Down, right | 2 | Hole at limit | Yes | Yes | 0 |

## Two broken controls

I supplied a fixed next-state estimate of 0.8 and discount of 0.9. That makes an erroneous extra or missing term visible as a difference of 0.72.

- Dropping the estimate whenever collection stopped missed all six nonterminal cutoffs.
- Adding the estimate whenever the time limit fired failed twice. It scored the goal at 1.72 and the hole at 0.72.

Preserve both flags and the reward. A timeout alone cannot tell you whether the task succeeded. This checks target arithmetic with real environment transitions and synthetic estimates. It does not measure learning performance. A deadline built into the task itself requires separate treatment.

[14 runs](stops.csv) · [Gymnasium guide](https://gymnasium.farama.org/tutorials/gymnasium_basics/handling_time_limits/) · [Pardo et al.](https://arxiv.org/abs/1712.00378) · [Release Fieldnotes](./) · [Credits](https://github.com/bboxy450/release-fieldnotes/blob/main/ATTRIBUTION.md)
