# A perfect fit can miss four out of sixteen matches

What can calibration examples tell us about a change of coordinates? Inspired by [Cheng et al., Plato’s Key](https://hazyresearch.stanford.edu/platos-key), I tested a small synthetic retrieval problem. Every fit had an error below 1e−10 on its calibration examples.

| Calibration rows | Rank after centering | Correct matches | Last two axes |
| ---: | ---: | ---: | ---: |
| 128 | 6 | 12/16 | 0/4 |
| 1,024 | 6 | 12/16 | 0/4 |
| 128 | 8 | 16/16 | 4/4 |

The hidden transformation negates the last two coordinates, doubles the vector and adds three to every coordinate. If every calibration example has zeros in those two positions, skipping the sign change fits equally well. Repeating those examples cannot distinguish the two maps.

## How to reproduce the check

In eight dimensions, stack the first six positive unit vectors, then their negatives. Cycle through those rows to the requested count. For the control use all eight axes. Apply the hidden transformation to make the targets.

Center both matrices. For the singular value decomposition of the source transpose times the target, multiply the left singular vectors by the transposed right singular vectors. Scale by the ratio of target to source centered Frobenius norms and restore the target mean.

For the 16 queries, add 0.1 to every coordinate of each signed unit vector. Match each prediction to the nearest transformed query by Euclidean distance. NumPy 2.5.5 left the two unconstrained directions unchanged here. Other equally valid solutions can give different scores.

This tests ambiguity in a synthetic example. It does not reproduce language model transfer. For a real migration, compare retrieval on held-out items by group before accepting a low calibration error.

[Results](align.csv) · [Release Fieldnotes](./) · [Credits](https://github.com/bboxy450/release-fieldnotes/blob/main/ATTRIBUTION.md)
