# Did the estimate converge or did the budget run out?

At 128 successes in 256 tries, the 95% Wilson interval spans **43.92% to 56.08%**. A dashboard that marks every finished evaluation as precise would hide that six-point margin.

[Yizhuo Li and colleagues](https://arxiv.org/html/2609.18708v1) evaluate intermediate reasoning states by sampling independent continuations. They check at 128, 192 and 256 samples and can stop early at a half-width of four percentage points. The final state uses the observed reward directly.

## Which counts reach the target?

| Trials | Successes meeting the target | Half-width at a 50% split |
| --- | --- | --- |
| 128 | 0–6 or 122–128 | 8.53 points |
| 192 | 0–16 or 176–192 | 7.00 points |
| 256 | 0–30 or 226–256 | 6.08 points |

Enumerate every integer success count k from zero through n. Set p = k/n and z = 1.959964. Compute the half-width as z × √(p(1−p)/n + z²/(4n²)) / (1 + z²/n). Compare the unrounded result with 0.04.

At the cap, 30 successes qualify and 31 miss. A rule based only on sample count gives both the same verdict. Save the sample count, successes, interval and stopping reason separately. A reader can then tell which estimates might benefit from more trials.

This arithmetic checks the stopping rule. It cannot tell how many real states hit the cap, establish coverage under repeated looks or reproduce PPO training.
