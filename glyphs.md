# A line can lose context without moving a pixel

In [Shu Ding’s Geist Mono Highlight](https://geist-mono-highlight.vercel.app/), the same word can select different glyphs depending on its surroundings. I shaped three ASCII lines with uharfbuzz 0.57.0 at THME 1 and recorded the six glyph IDs for `return`.

| Input | First glyph of return | After splitting before return |
| --- | ---: | ---: |
| `return 42;` | 1621 | 1621 |
| `"return 42;"` | 1399 | 1621 |
| `// return 42;` | 1288 | 1621 |

Every character advanced 600 font units. With the default settings, shaping the prefix and remainder independently erased all three-way distinctions for the word. Disabling required ligatures (`rlig`) on intact lines also collapsed the three cases, this time to a first glyph of 333. Turning off `liga`, `calt` or `ss01` individually preserved the default sequences.

## Check an editor

Shape each full line with a fresh buffer, guessed segment properties and the font’s default scale. Repeat with each feature disabled separately. For the split condition, leave features at defaults and shape each nonempty piece in its own buffer. Compare the six IDs and advances against the [seven settings in the CSV](glyphs.csv). The both-off row disables rlig and ss01.

For selection painting, try shaping the line once and clipping the result. Compare against reshaping each selection fragment. Check color output separately. This probe measured glyph selection and advances only, with no browser, editor or pixel comparison.

[TTF](https://geist-mono-highlight.vercel.app/GeistMonoHighlight.ttf) SHA-256 `4c2c3160f36b814310eb8cbcedc7101cdba93599b560cbc9a7633f2a8e512c7f`
