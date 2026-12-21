# Which kernel delivered 5.53×?

[Yigit’s Muon thread](https://x.com/yigitkxk/status/2134351925860778166) led me to the [Polar-Ozaki-Lite paper](https://github.com/yigitkucuk/polar-ozaki-lite/blob/fe1fe9013b0174d2b8eec1305456a898a697b72f/paper/main.pdf). I could reconstruct all 36 speedups in experiment M19 from the posted timings. The detail that matters for reproduction is which implementation won each row.

## Same matrix, different winners

For the 4096 × 131072 FP16 case, the benchmark divides stock Polar Express time by the faster of two measured candidates. Times below are milliseconds.

| GPU | Stock | pure | triton | Best of two | pure alone |
| --- | ---: | ---: | ---: | ---: | ---: |
| B200 | 34.2541 | 6.2423 | 6.1932 | 5.53× | 5.49× |
| H100 | 67.1406 | 12.7459 | 13.4072 | 5.27× | 5.27× |

On B200 the same 6.1932 ms gives **1.78×** against PS3-55 at 11.0469 ms. The baseline and the winning variant both belong beside the speedup.

## Reproduce the check

Read the bench objects in the [B200 log](https://github.com/yigitkucuk/polar-ozaki-lite/blob/fe1fe9013b0174d2b8eec1305456a898a697b72f/benchmarks/results/exp_m19_pe_tuned_b200.json) and [H100 log](https://github.com/yigitkucuk/polar-ozaki-lite/blob/fe1fe9013b0174d2b8eec1305456a898a697b72f/benchmarks/results/exp_m19_pe_tuned_h100.json). For each of six shapes per GPU, divide each of the three baseline times by the smaller of OzL_s65_pure and OzL_s65_triton. Round to two decimals as in the [benchmark script](https://github.com/yigitkucuk/polar-ozaki-lite/blob/fe1fe9013b0174d2b8eec1305456a898a697b72f/benchmarks/scripts/modal_exp_m19_pe_tuned_circuits.py).

The triton variant won five of twelve rows. Forcing pure for every row changed 13 of 36 displayed ratios. Two rounded ratios concealed the switch. Preserve the variant name and raw timing before rounding.

[All 36 comparisons](variants.csv) · [Project](https://yigitkucuk.com/polar-ozaki-lite/) · [Paper DOI](https://doi.org/10.5281/zenodo.25425274)

These are the authors’ variant labels. This is a check of published arithmetic only. I did not run GPU kernels, measure variance, or test numerical accuracy. M19 alone cannot establish the full sweep.

[Release Fieldnotes](./) · [Credits](https://github.com/bboxy450/release-fieldnotes/blob/main/ATTRIBUTION.md)
