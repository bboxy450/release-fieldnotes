# Three fine-tuning runs can share one warm-up

How much extra data did abstract pretraining use? In [Shinnick et al.](https://arxiv.org/pdf/2609.38764#page=3), the authors matched language pretraining and downstream fine-tuning. The STACK phase added work before both.

## Count each checkpoint once

[Appendix A.2](https://arxiv.org/pdf/2609.38764#page=13) describes 5,000 steps of 64 examples. Each contains 128 operations and one separator before the answer. That gives **41,280,000 input and separator positions** per warm-up. The variable answers add more. The loss is applied only to answers, so this count cannot tell us how many tokens contributed directly to the loss.

| Model | Language tokens per checkpoint | Extra positions as share of language tokens | Checkpoints | Fine-tuning runs |
|---|---:|---:|---:|---:|
| 135M | 2,693,726,208 | ≥1.53% | 3 | 9 |
| 360M | 7,199,981,568 | ≥0.57% | 1 | 3 |

I multiplied the step counts in [Table 3](https://arxiv.org/pdf/2609.38764#page=15) by 96 sequences and 2,048 tokens. Both totals reproduce the rounded language budgets. [Appendix B.3](https://arxiv.org/pdf/2609.38764#page=16) specifies three fine-tuning seeds per checkpoint for MuSiQue.

## Test a reporting tool

Make one record per fine-tuning run and include the parent checkpoint ID. For the 360M setting, summing inherited warm-up counts across the three rows gives 123,840,000 positions. Counting the shared checkpoint once gives 41,280,000.

I varied the number of child runs per checkpoint from one to three to six. Only three reflects the paper. The naive total scaled with the number of children. The distinct-parent total stayed fixed. Report both levels of replication so readers can see which variation the results cover.

This is a reconstruction from the paper and synthetic run IDs. It does not estimate compute or establish what would happen at equal total training cost.

[Six checks](parents.csv) · [Author announcement](https://x.com/ZacharyShinnick/status/2134908259446469052) · [Release Fieldnotes](./) · [Credits](https://github.com/bboxy450/release-fieldnotes/blob/main/ATTRIBUTION.md)
