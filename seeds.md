# Five more steps make the result less sensitive to missing seeds

[Fermion’s open submission](https://github.com/KellerJordan/modded-nanogpt/pull/434) passes the Track 3 loss rule at 2,265 steps with all 16 seeds. Remove any two seeds and recompute. At 2,265 steps, 80 of 120 subsets pass. At 2,270, all 120 pass.

| Step | Full margin | Omit one | Omit two | Omit three |
| --- | ---: | ---: | ---: | ---: |
| 2260 | 0.00307 | 0/16 | 0/120 | 3/560 |
| 2265 | 0.00449 | 13/16 | 80/120 | 300/560 |
| 2270 | 0.00591 | 16/16 | 120/120 | 552/560 |
| 2275 | 0.00730 | 16/16 | 120/120 | 560/560 |

I read the logged val_ema_loss for seeds 0–15 from the [pinned logs](https://github.com/fermionresearch/modded-nanogpt/tree/edb2f49e5ca7b2f1f1c296cba626b25e45344b03/records/track_3_optimization/results/20261220_mlp_teleport_eigen_swa_2265/). The [rule](https://github.com/fermionresearch/modded-nanogpt/tree/edb2f49e5ca7b2f1f1c296cba626b25e45344b03/records/track_3_optimization/) requires (3.28 − mean loss) × √n ≥ 0.004. Checking only whether the mean beats 3.28 would incorrectly accept step 2,260.

I enumerated all 2,784 subsets across four checkpoints. A second check using integer loss units of 0.00001 agreed throughout. The one-seed counts match the submission.

These overlapping subsets measure sensitivity to missing runs. They cannot estimate the probability of success on a fresh run. Keep every seed in the official result. This checks recorded values only. I did not retrain the model or verify eligibility for a record.

[Data and worst margins](seeds.csv) · [Release Fieldnotes](./) · [Credits](https://github.com/bboxy450/release-fieldnotes/blob/main/ATTRIBUTION.md)
