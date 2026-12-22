# Two parts, right dimensions, wrong colors

A red block on the left and a blue block on the right occupy exactly the same space after their colors are swapped. Every file in this test reopened with 24 triangles and bounds from (0, 0, 0) to (20, 6, 4). Only the part assignment check caught the swap.

| File | Declared units | Left and right in file | Trimesh geometries with defined visuals |
|---|---|---|---:|
| Plain binary STL | Unspecified | No color attributes used | 0 |
| 3MF with assigned materials | Millimeters | Red, blue | 0 |
| 3MF with swapped materials | Millimeters | Blue, red | 0 |

The intended colors survived in the first 3MF package. Trimesh 5.2.6 exposed no defined visuals on reload in this test. A preview built from that reader alone could therefore miss a correct assignment as well as a broken one.

## Reproduce

Create two boxes spanning x = 0 to 10 and 12 to 20, both spanning y = 0 to 6 and z = 0 to 4. Export a combined binary STL and a two-object 3MF scene with millimeter units. In the 3MF model XML add a base material group with red and blue display colors. Assign each object by pid and pindex. Make a second package with the indices exchanged.

Reopen with Trimesh. Separately decode STL vertices and attribute fields from the binary records, and parse the 3MF package directly. Order objects by minimum x, resolve each material reference, then compare colors by position. Checking only the palette would miss this change.

The [3D Builds export guide](https://support.claude.com/en/articles/19151300-get-started-with-claude-3d-builds) prompted this synthetic test. It did not exercise Claude, a slicer or a printer. Display colors do not establish physical filament selection.

[3MF Core specification](https://github.com/3MFConsortium/spec_core/blob/master/3MF%20Core%20Specification.md) · [Measurements](part-colors.csv) · [Index](./) · [Credits](https://github.com/bboxy450/release-fieldnotes/blob/main/ATTRIBUTION.md)
