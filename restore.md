# Which layer gets its precision back?

Two ways of choosing one layer disagreed in 80 of 200 paired comparisons. In 65 of those 80, starting from the compressed network picked the layer that better preserved the original predictions on fresh inputs. The other method won 15 times.

[Liu Liu’s quantization notes](https://engineering.drawthings.ai/p/llm-and-quantization) prompted this check. The isolated method compresses one layer at a time in the original network and protects the layer whose compression does the most damage. The restoration method starts fully compressed and tries restoring each layer. It keeps the one that reduces the error most.

| Levels | Picks differ out of 100 | Restoration wins | All compressed | Isolated choice | Restoration choice |
|---|---:|---:|---:|---:|---:|
| 7 | 48 | 41 | 0.027649 | 0.018740 | 0.017867 |
| 15 | 32 | 24 | 0.005156 | 0.003444 | 0.003372 |

The last three columns show mean held-out KL divergence in nats from original to candidate, across all seeds. Lower is better. Each choice restores one equally sized matrix.

## Reproduce the comparison

Use NumPy 2.3.5 and default_rng for seeds 0 through 99. Draw four 16 × 16 standard normal matrices in order and divide by four. Then draw 128 calibration rows and 512 test rows, each with 16 standard normal inputs. Use the same draws for both settings. Multiply row vectors by each matrix in turn, applying tanh after the first three and softmax after the fourth. No biases or training.

For each matrix divide its largest absolute value by 3 or 7 to get the step. Round weights to the nearest multiple of that step. Score choices on calibration rows only. Evaluate both selected restorations against the original on the test rows. Layer numbers start at zero.

A repeat produced identical rows. A deliberately omitted restoration failed the one-matrix budget check. These toy networks test whether the starting point can change a decision. They cannot predict language model quality, packed memory use or speed. [Related work on layer interactions](https://arxiv.org/abs/2306.04879).

[All paired trials](restore.csv) · [Index](./) · [Credits](https://github.com/bboxy450/release-fieldnotes/blob/main/ATTRIBUTION.md)
