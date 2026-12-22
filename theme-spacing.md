# A theme switch can change glyphs without moving text

In [Shu’s Geist Mono Highlight](https://geist-mono-highlight.vercel.app/), each of six themes changed 94 of 174 glyph IDs compared with plain text. All 48 line-by-theme comparisons preserved the source clusters, advances and offsets. Even switching from theme 1 to theme 2 changed the glyph sequence on every line.

For an editor, equal line widths alone cannot tell you whether to reuse a shaped run. Include the theme in the shaping cache key or reshape on change. Test layout and glyph identity separately.

| Sample | Glyphs | IDs changed from plain at theme 1 |
|---|---:|---:|
| JavaScript | 22 | 12 |
| Python | 20 | 13 |
| Rust | 29 | 18 |
| SQL | 30 | 14 |
| Comment | 25 | 22 |
| Operators | 16 | 6 |
| Indentation | 18 | 3 |
| Accent | 14 | 6 |

## Reproduce

Shape each line separately using uharfbuzz 0.57.0 with HarfBuzz 15.0.0, default features, guessed segment properties and a fresh font at each integer THME value from 0 through 6. The seventh line starts with four spaces.

```text
const n = x => x + 42;
if done: return "ok"
let xs: Vec<u8> = vec![1, 2];
SELECT id FROM t WHERE x >= 3;
/* note */ foo.bar(false)
a != b && c <= d
    total += 0x2A;
value = "café"
```

No glyph was missing. A control added one font unit to the first advance and removed one from the second in the last sample. Total width stayed constant while the sequence comparison caught the change. This measures shaping only. It does not establish identical outlines, color rendering, syntax accuracy or behavior in other engines.

[Original TTF](https://geist-mono-highlight.vercel.app/GeistMonoHighlight.ttf) SHA-256 `4c2c3160f36b814310eb8cbcedc7101cdba93599b560cbc9a7633f2a8e512c7f`

[All 56 runs](theme-spacing.csv) · [Index](./) · [Credits](https://github.com/bboxy450/release-fieldnotes/blob/main/ATTRIBUTION.md)
