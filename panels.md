# When a real change disappears from a plot

Add one to every value in a heatmap. Now give each panel its own minimum and maximum. The two pictures become identical.

| Row of four cells | Original | After adding one |
| --- | --- | --- |
| Raw values | 0, 1, 2, 3 | 1, 2, 3, 4 |
| Display with a shared scale | 0, 63, 126, 189 | 63, 126, 189, 252 |
| Display with separate scales | 0, 84, 168, 252 | 0, 84, 168, 252 |

[An introduction to MIT’s diffusion course](https://x.com/0xpipimd/status/2134632504753787058) led me to [Lab Three](https://diffusion.csail.mit.edu/2026/labs/lab_three.html). In the [solution notebook](https://github.com/eje24/iap-diffusion-labs/blob/0a9f2e35fae086510d9d507f024abdcf4511ec74/solutions/lab_three_complete.ipynb), visualize_output samples initial conditions inside the guidance loop and rescales each grid separately. That works for browsing samples. Comparing individual cells across settings asks a different question.

## Two independent controls

**Keep positions paired.** I tried all 24 permutations of the four original values without changing their magnitudes. In 23 orders at least one displayed cell moved even though the mean stayed fixed. The identity order was the only exception.

**Keep a common scale.** With a uniform increase of one, the fixed range from 0 to 4 preserved the mean shift under all 24 orders. Local scaling erased it under every order. Only the paired, shared-scale comparison showed the correct shift in every cell.

[Eight grouped results](panels.csv) cover 100 comparisons including the paired controls. To reproduce, map each value linearly to 0–252 using the common range or the panel’s own extremes. The upper limit is divisible by three and four so rounding cannot explain the outcome. Compare each displayed difference with 0 or 63.

For a comparison view, reuse the starting sample and its position, link the color scales and show the raw difference on inspection. Label independently sampled galleries so viewers know what can be compared.

This synthetic test isolates display effects. I did not train a diffusion model or measure the effect of guidance on generated images.

[Release Fieldnotes](./) · [Credits](https://github.com/bboxy450/release-fieldnotes/blob/main/ATTRIBUTION.md)
