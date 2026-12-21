# Which camera views decide the ranking?

[Leo Segre’s demo announcement](https://x.com/LeoSegre/status/2134920169718009936) led me to [TracksTo4DGS, Table 2](https://arxiv.org/pdf/2612.00210#page=8). The authors evaluate two different jobs on DyCheck. One fills in missing frames along the recorded camera path. The other renders the scene from cameras away from that path.

I varied how much the score values each job. **TracksTo4DGS led all 101 mixtures. The runner-up changed near 29% interpolation weight.**

| Interpolation weight | TracksTo4DGS | MoVieS | 4DGT | Runner-up |
| --- | ---: | ---: | ---: | --- |
| 0% | 15.35 | 14.10 | 13.31 | MoVieS |
| 25% | 17.29 | 15.18 | 15.07 | MoVieS |
| 50% | 19.24 | 16.27 | 16.84 | 4DGT |
| 100% | 23.12 | 18.43 | 20.36 | 4DGT |

Scores are weighted averages of reported PSNR values in dB. Higher is better. The three other methods are included in the [full six-method sweep](views.csv).

## Why it flips

MoVieS leads 4DGT by 0.79 dB on new camera angles. 4DGT leads by 1.93 dB on missing frames. With interpolation weight w, the advantage of 4DGT is 2.72w − 0.79. It crosses zero at about 0.2904. The input scores are rounded, so the boundary is approximate.

As a control, both endpoints reproduced all six published component scores. I also checked the sorted results against the crossover formula at each whole percentage. MoVieS placed second 30 times and 4DGT 71 times.

## How to use this

Show both component scores beside a combined ranking. Let readers choose a weight that reflects the views they expect to render. Keep the original result available. For example, the paper’s combined column puts MoVieS ahead of 4DGT by 0.05 dB, while equal weighting reverses that comparison.

This is a sensitivity test of published averages. It does not reconstruct the authors’ sequence weighting, pool pixel errors, measure statistical significance or rerun the models.

[Project and examples](https://research.nvidia.com/labs/par/projects/tracks-to-4dgs/) · [Release Fieldnotes](./) · [Credits](https://github.com/bboxy450/release-fieldnotes/blob/main/ATTRIBUTION.md)
