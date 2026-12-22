# A theme switch can invalidate cached glyphs

A renderer that keeps glyph IDs and only repaints them on a theme change will reuse the wrong IDs for [Geist Mono Highlight](https://geist-mono-highlight.vercel.app/). In this probe every letter of `return` changed its glyph ID while keeping its advance of 600 font units.

| Context | Theme 1 | Off (0) | Theme 2 | Back to 1 |
| --- | ---: | ---: | ---: | ---: |
| Code | 1621 | 2509 | 3397 | 1621 |
| String | 1399 | 2287 | 3175 | 1399 |
| Comment | 1288 | 2176 | 3064 | 1288 |

The table shows the first letter. The [24-row CSV](themes.csv) compares all six positions with the original theme 1 sequence. All 18 nonbaseline cases differed at all six positions. All three return trips recovered the initial sequence.

## Reproduce the cache failure

Use the [previous probe’s TTF and shaping setup](glyphs.html) with uharfbuzz 0.57.0. Keep default features and shape each full line independently at THME values 1, 0, 2, 3, 4, 5, 6, 1 in that order. Cache the first result by text alone. Compare the cached IDs for `return` with freshly shaped IDs at each step. Count unequal positions.

[Evan Bacon’s iOS view](https://github.com/EvanBacon/geist-mono-highlight-expo/blob/main/ios/GeistMonoHighlightView.swift#L511-L515) marks a variation change for reshaping. An editor can include variation settings in its cache key and compare cached results against fresh shaping on every switch.

The test covers one font and three ASCII lines. It measures glyph identity and advance. It does not establish a visible color difference or test the iOS app.
