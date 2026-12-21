# What got eight times faster?

A [short summary](https://x.com/arXivBangers/status/2134547141356069243) of Yongxian Wei and colleagues’ [Merge Once, Then Distill](https://arxiv.org/pdf/2612.28478#page=11) raised a practical question. Could a reader find the right number in the paper and still attach it to the wrong result?

For SmolLM3-3B the authors start ordinary distillation from merged experts. The same 25-step run has several defensible comparisons. Read each ratio as baseline divided by candidate.

| Measure | Merged start | Open-MOPD | SFT start + ordinary MOPD |
| --- | ---: | ---: | ---: |
| Steps | 25 | 200 (8×) | 100 (4×) |
| Prompts | 3,200 | 204,800 (64×) | 12,800 (4×) |
| Training time | reference | unspecified here | 4.1× reported |

Figure 5 and §5.3 supply the counts. Open-MOPD used 1,024 prompts per step versus 128 for the merged run. That eightfold difference in batch size explains why the prompt ratio reaches 64×. The paper reports the one-time merge separately at under two minutes. These figures do not establish an eightfold reduction in elapsed time.

## A small test for benchmark summaries

I transcribed five comparisons and crossed two baselines, three measures and four distinct ratios (4, 4.1, 8, 64). Of 24 possible statements, five match the selected evidence. All three checks kept those five.

| Required match | Unsupported statements accepted |
| --- | ---: |
| Number appears anywhere | 19 |
| Number and measure | 5 |
| Number, measure and baseline | 0 |

[Inspect all 24 cases](units.csv). A 1 indicates acceptance. Try the row that assigns 4.1× training time to Open-MOPD. The first two checks accept it even though the time comparison used the SFT start.

This tests lookup rules against a hand-built fixture. The full match uses the fixture itself as its reference. It cannot detect transcription errors or measure the performance of a real summarizer. I did not retrain any model.

[Release Fieldnotes](./) · [Credits](https://github.com/bboxy450/release-fieldnotes/blob/main/ATTRIBUTION.md)
