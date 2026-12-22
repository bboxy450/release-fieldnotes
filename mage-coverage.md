# Where does the 46% depth improvement apply?

The agent accepted **20 of 111 video clips**. On those same 20 clips, its absolute relative error fell 46.4% compared with Depth Anything 3. Across all 111 clips, the reported reduction was 25.9%.

[Guangzhao He’s follow-up](https://x.com/guangzhaohe/status/2135381233899114963) distinguishes the agent from the trained single-image model. The [MAGE paper](https://arxiv.org/html/2612.17342v1) gives the comparison groups in Tables 1 and 3.

| Evaluation | Baseline | Baseline error (%) | New error (%) | Relative reduction |
|---|---|---:|---:|---:|
| Agent, 20 accepted clips | Depth Anything 3 | 11.25 | 6.03 | 46.4% |
| Agent with fallback, 111 clips | Depth Anything 3 | 11.70 | 8.67 | 25.9% |
| Trained model, seven image datasets | MoGe-2 | 14.36 | 10.88 | 24.2% |

Subtract the new error from the baseline and divide by that baseline. The last row compares unweighted dataset averages.

## Can the coverage count recover the full score?

Only under additional assumptions. If each clip weighs equally, errors average linearly, and rejected clips keep their baseline values, the full reduction in error points equals the accepted reduction multiplied by coverage.

A four-clip control starts with errors of 9, 12, 15 and 10. Improving the first two to 6 and 9 lowers the overall mean by 1.5 points, exactly 3 × 2/4.

Applying that rule to the paper gives 11.70 − (11.25 − 6.03) × 20/111 = **10.76**, while Table 3 reports **8.67**. The summary values cannot establish which assumption fails. Reconciliation needs the aggregation weights and paired errors. Keep the published full score separate from any estimate based on coverage.

This checks reported arithmetic. No depth models were rerun.
