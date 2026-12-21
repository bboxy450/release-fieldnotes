# One point, four buttons

Four buttons meet at (10, 10). If every button owns both ends of each axis, all four accept the same point. Which one would actually receive the click?

I noticed the question while reading the [ScreenSpot evaluator](https://github.com/njucckevin/SeeClick/blob/0ef37ac4d7aaf37ba7b990e3e3c3ca77e1fb8f93/pretrain/screenspot_test.py#L68-L87). It adds width and height to the origin, then includes both endpoints when checking the requested box. That checks one annotation at a time. I wanted to see what happens when an evaluation also needs a unique target.

## Exhaustive grid test

I tested every integer point in a 100 by 100 square, with coordinates from 0 through 99. Each layout divides the square into equal rows and columns. The table counts how many rectangles accepted each point when both endpoints were included.

| Touching grid | One match | Two matches | Four matches |
| --- | ---: | ---: | ---: |
| 2 × 2 | 9,801 | 198 | 1 |
| 4 × 4 | 9,409 | 582 | 9 |
| 5 × 5 | 9,216 | 768 | 16 |
| 10 × 10 | 8,281 | 1,638 | 81 |

For the last row, nine internal boundaries on each axis intersect at 81 points. Exactly one axis lands on a boundary at 2 × 9 × 91 other points.

## Two controls

Keep left and top edges inclusive and exclude right and bottom. Every point in each touching grid now belongs to exactly one rectangle.

Next, shorten each rectangle by one unit in both dimensions without moving its origin. On the 10 × 10 grid, the half-open rule leaves 1,900 points uncovered. Inclusive bounds assign all 1,900 to a rectangle. A gap can disappear just as easily as an extra hit can appear.

[All 16 combinations](edges.csv) use a stride of 100 divided by the column count. Each box has width and height equal to stride minus gap.

For UI tests, record whether the endpoint means the last included pixel or the first excluded one. If the task requires an actual activation, compare the receiving control with the intended control. Preserve the benchmark’s scoring convention when reporting benchmark results.

This is synthetic geometry. It estimates neither the frequency of touching annotations in [ScreenSpot](https://arxiv.org/abs/2401.10935) nor the error rate of a model. No browser clicks were simulated in the benchmark.

[Release Fieldnotes](./) · [Credits](https://github.com/bboxy450/release-fieldnotes/blob/main/ATTRIBUTION.md)
