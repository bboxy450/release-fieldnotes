# Six views missed 216 deletions

Remove the center cell of a solid 3 × 3 × 3 cube. Look from the front, back, left, right, top and bottom. Every surface is intact. Even an exact depth comparison passes. Open the middle slice and the missing cell appears.

[World Labs’ Martel report](https://worldlabs.ai/blog/martel) prompted a question for editors that preserve hidden state. How much can a visual round trip verify? This independent fixture uses opaque voxel grids. It does not test Martel.

## Single deletions detected

| Cube side | Cases | Six silhouettes | One depth map | Six depth maps | All slices |
|---:|---:|---:|---:|---:|---:|
| 2 | 8 | 0 | 4 | 8 | 8 |
| 3 | 27 | 0 | 9 | 26 | 27 |
| 5 | 125 | 0 | 25 | 98 | 125 |
| 8 | 512 | 0 | 64 | 296 | 512 |

A silhouette only asks whether each ray hits anything. Every ray through the cube still hits at least one cell. Depth also records the nearest cell, so the six maps detect any deletion on the outer shell. A cube of side n hides exactly (n − 2)³ cells behind that shell.

## Reproduce

For each integer side from two to eight, start with all integer triples from zero through side minus one. Remove one cell at a time, restoring it before the next trial. Project along each signed axis. Group cells by the other two coordinates and retain the smallest signed coordinate per ray. Compare the occupied ray sets for silhouettes and the complete maps for depth. Separately compare the occupied coordinate pairs in every horizontal slice. Unchanged copies passed and detection counts matched the shell formula at every size.

For a canvas rebuild test, put a mark behind an opaque layer. Compare the visible canvas after rebuilding, then hide the cover and check the mark. This catches lost content even when the first image is identical.

[All seven sizes](occlusion.csv) · [Release Fieldnotes](./) · [Credits](https://github.com/bboxy450/release-fieldnotes/blob/main/ATTRIBUTION.md)
