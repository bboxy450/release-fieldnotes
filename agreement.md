# Does the 4K winner hold up at 32K?

At 4K tokens the ParaTTT model trained with a randomized iteration count had the highest agreement between two ways of processing the same document. At 32K and ten prefill iterations, that model ranked last.

[The Turing Post](https://x.com/TheTuringPost/status/2134641238381125785) highlighted training speed. I used a different result from [Loo, Tumma and colleagues, Appendix F.4, Table 9](https://arxiv.org/pdf/2610.38255). How often do parallel prefill and exact recurrent processing pick the same next token?

## A selection test

Choose the training recipe with the highest 4K agreement separately at two and ten prefill iterations. Freeze each choice and compare it with the best observed recipe at the longer lengths. The Poisson recipe wins both 4K comparisons.

| Tokens | Iterations | Frozen choice | Highest observed | Gap in points |
| --- | ---: | ---: | --- | ---: |
| 16K | 2 | 91.7% | Poisson 91.7% | 0.0 |
| 16K | 10 | 93.0% | Standard 93.7% | 0.7 |
| 32K | 2 | 88.1% | Late N=5 88.5% | 0.4 |
| 32K | 10 | 89.2% | Standard 92.3% | 3.1 |

The frozen choice retained the lead in one of four longer settings. As a control, holding the model and length fixed while increasing prefill iterations from two to ten improved agreement in all nine comparisons. The model ranking still changed.

[Six rows with all 18 source scores](agreement.csv). Each row compares three 1.3B models. Late N=5 means the last 20,000 training steps used five iterations. The gap is the row maximum minus the frozen choice.

## What to check

Before using a short prompt as a proxy for a long session, replay the same reference tokens through both paths at the target length. Report agreement separately from quality. Two paths can agree on a wrong answer.

This reanalysis uses rounded paper values. The differences have no uncertainty estimates here. I did not run the models or measure latency.

[Author walkthrough](https://ntumm120.github.io/blog/parattt/) · [Code](https://github.com/ntumm120/paraTTT) · [Release Fieldnotes](./) · [Credits](https://github.com/bboxy450/release-fieldnotes/blob/main/ATTRIBUTION.md)
