# Did all 32 rows make it back?

After a restart, the output still had 32 rows. Three IDs appeared twice and three were missing. The cause in this deliberately broken test was changing the shuffle seed halfway through a replay.

## Three ways to resume

I used Hugging Face Datasets 5.2.0 on Python 3.13. A local generator yielded IDs 0 through 31. Each consecutive pair shared the same text, so deduplicating by text would discard 16 legitimate rows.

For each run I saved the first 1, 8, 16, 28 or 31 rows. I compared the combined output with an uninterrupted run in the same configuration.

| Shuffle buffer | Missing IDs after state restore, in cut order | Exact restores | Exact replays |
|---|---|---|---|
| Off | 0, 0, 0, 0, 0 | 5/5 | 5/5 |
| 4 | 3, 2, 2, 2, 1 | 0/5 | 5/5 |
| 8 | 7, 4, 4, 4, 1 | 0/5 | 5/5 |

**Restore** used state_dict and load_state_dict on a fresh IterableDataset. The [streaming guide](https://huggingface.co/docs/datasets/stream#save-a-dataset-checkpoint-and-resume-iteration) warns that buffered examples can be lost. I saw no duplicate IDs in these restores.

**Replay** rebuilt the same stream from the beginning with seed 42 and discarded the already consumed prefix. This costs another read of that prefix. The test assumes unchanged inputs, library, worker setup and ordering.

**Changed seed control** took 16 rows with seed 42 and the remaining 16 from the same positions with seed 43. With buffer 8, IDs 14, 17 and 18 disappeared while 4, 16 and 19 repeated. With buffer 4, ID 11 replaced 17.

## What to check

Record the input revision and shuffle configuration alongside the checkpoint. Compare ordered row IDs, including multiplicity. If the source cannot replay deterministically, this experiment offers no recovery guarantee.

[All 15 comparisons](resumeids.csv) · [Datasets paper](https://arxiv.org/abs/2109.02846) · [Release Fieldnotes](./) · [Credits](https://github.com/bboxy450/release-fieldnotes/blob/main/ATTRIBUTION.md)
