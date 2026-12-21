# Twelve perfect clicks can hide three different strategies

An interface has twelve buttons. One selector remembers coordinates. Another remembers each button’s place in the list and adjusts to the window width. A third looks up the requested label in the current layout. All three hit 12 out of 12 on the original screen.

[Paige Bailey’s Gemma demo](https://x.com/DynamicWebPaige/status/2134842960038744230) prompted a question about evaluation design. Which changes separate these strategies? I tested synthetic rectangles, without running Gemma or interacting with a website.

| Layout change | Fixed coordinates | Original slot, current width | Current label lookup |
| --- | ---: | ---: | ---: |
| Original | 12/12 | 12/12 | 12/12 |
| Change width only | 5/24 | 24/24 | 24/24 |
| Rotate labels only | 0/132 | 0/132 | 132/132 |
| Change both | 10/264 | 0/264 | 264/264 |

The ten hits in the last row are coincidences. For example, in a three-column grid rotated by eleven slots, button 4 moves to slot 3. Both occupy the first column of the second row in their respective grids. A stale coordinate succeeds even though the target moved in the list.

## Reproduce all 432 targets

Number the buttons 0 through 11. Start with four columns. Use rectangles 80 units wide and 40 high, with horizontal and vertical strides of 100 and 60. Test four, three and two columns. For each width shift every label forward by 0 through 11 slots modulo 12. Fill rows left to right.

Score a hit when the chosen rectangle’s center falls inside the requested button’s current rectangle. The label lookup has perfect layout information and serves as a positive control. The other two selectors deliberately ignore changes. [Download the 36 layout rows](layout.csv).

## A practical test

Keep the command fixed. First change only the width, then only the order, then both. Report the four scores separately. Log the actual hit target so accidental hits are visible.

This fixture measures geometry. It cannot identify the strategy used in the original demo, test language understanding or establish whether the edited model generalizes.

[Weight-space programming](https://rikiyat.github.io/blog/weight-space-programming/) · [SeeClick paper](https://arxiv.org/abs/2401.10935) · [Release Fieldnotes](./) · [Credits](https://github.com/bboxy450/release-fieldnotes/blob/main/ATTRIBUTION.md)
