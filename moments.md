# Eight rows, two workers

One worker gets a single +1. The other gets three +1s and four −1s. Their means are 1 and −1/7. Averaging those gives 3/7 even though the eight values sum to zero.

[LeJEPA](https://arxiv.org/abs/2511.08544) uses characteristic functions to check projected samples. [Stable Pretraining PR 518](https://github.com/galilai-group/stable-pretraining/pull/518) explicitly assumes equal local batch sizes when averaging [worker moments](https://raw.githubusercontent.com/galilai-group/stable-pretraining/15c7503d8f40d669401aaec26f2673919cc2ee19/stable_pretraining/methods/lejepa.py). How far can a result move outside that assumption?

At frequency one, take four phases of zero and four of π. Map each phase x to exp(ix). Assign each nonempty proper subset of the eight indexed rows to worker A and the remainder to B. Compare each aggregate with the full complex mean at absolute tolerance 1e-12.

| Split | Assignments | Errors averaging means | Errors pooling sums and counts |
|---|---:|---:|---:|
| 4 and 4 | 70 | 0 | 0 |
| Unequal | 184 | 152 | 0 |

All 254 constant-phase controls (0.7 radians) passed even with equal worker weighting. Identical fixtures can hide a weighting error. For a per-row mean, keep sums and counts until the final division. Include a partial final shard in the test.

This synthetic Python check covers one moment only. It measures neither the full loss and gradients nor GPU performance. The balanced cases agree with the documented assumption.

[Results by split](moments.csv) · [Release Fieldnotes](./) · [Credits](https://github.com/bboxy450/release-fieldnotes/blob/main/ATTRIBUTION.md)
