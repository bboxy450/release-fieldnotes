# When 50,257 rows pass the wrong test

A loader that checks only table size accepted all six exports. Sorting the vocabulary by token string before appending rows silently misplaced **50,255 of 50,257** entries. Writing each row at its declared token ID preserved every lookup.

| Input order | Wrong when appended | Wrong when placed by ID |
| --- | ---: | ---: |
| Original | 0 | 0 |
| Unicode sort | 50,255 | 0 |
| Reverse of original | 50,256 | 0 |

The original file hides the bug because its entries already appear in ID order. A reserialized dictionary can break that coincidence.

## Reproduce

Load the pinned [GPT-2 vocabulary](https://huggingface.co/openai-community/gpt2/resolve/607a30d783dfa663caf39e06633721c8d4cfcd7e/vocab.json) as an ordered JSON mapping. Check that IDs cover 0 through 50,256 exactly once. Represent each token by the first 16 bytes of SHA-256 over its UTF-8 string. Check that all tags are distinct.

For each order above, fill one table sequentially and another by numeric ID. Concatenate the rows. Check the byte count, then compare the 16 bytes at offset 16 × ID against the original token tag for every mapping. [Six results as CSV](vocab.csv)

Source file SHA-256 `196139668be63f3b5d6574427317ae82f612a97c5d1cdaf36ed2256dbf636783`

## What to check before shipping

Reorder the input keys in a fixture and require identical lookups after export and reload. Reject missing or duplicate IDs before building a dense table.

[Jack Ziyang Cai’s proposal](https://x.com/jackcai1206/status/2134765725508411769) prompted this test. [Zero-Shot Tokenizer Transfer](https://arxiv.org/html/2405.07883v1) gives a related example of predicting embeddings. The tags here are synthetic. This experiment measures row alignment only. It says nothing about model accuracy, speed or a defect in either project.

[Release Fieldnotes](./) · [Credits](https://github.com/bboxy450/release-fieldnotes/blob/main/ATTRIBUTION.md)
