# Eight readers, one throughput number

At 80 tokens per second, how long does the last reader wait for an answer to start? In this simulation, **100 milliseconds or 8.76 seconds**. Only the order of delivery changes.

## The trade-off

Eight readers ask at the same instant. Each receives 100 tokens. A server emits one token every 12.5 milliseconds and rotates to the next reader after a fixed number of tokens. Every schedule delivers 800 tokens in ten seconds.

| Tokens per turn | Longest wait for first token (ms) | Starts after 1 s | Mean time to finish (ms) |
| ---: | ---: | ---: | ---: |
| 1 | 100.0 | 0/8 | 9,956.25 |
| 2 | 187.5 | 0/8 | 9,912.50 |
| 4 | 362.5 | 0/8 | 9,825.00 |
| 5 | 450.0 | 0/8 | 9,781.25 |
| 10 | 887.5 | 0/8 | 9,562.50 |
| 20 | 1,762.5 | 4/8 | 9,125.00 |
| 25 | 2,200.0 | 4/8 | 8,906.25 |
| 50 | 4,387.5 | 6/8 | 7,812.50 |
| 100 | 8,762.5 | 7/8 | 5,625.00 |

One token per turn gets everyone started quickly. Finishing each response in one turn cuts mean completion time to 5.625 seconds, but seven people wait over a second for any output. A check that only requires 80 tokens per second accepts both schedules.

## Reproduce the comparison

For each turn size in the [data](streams.csv), cycle through readers 1 to 8 until each has 100 tokens. Number emissions starting at 1 and multiply by 12.5 ms. Record each reader’s first and last emission. The last reader starts at emission 7 × turn size + 1. The last finish must always be emission 800.

The one-second cutoff illustrates an interactive target. This simulation omits prompt processing, parallel GPU execution and network delay. It cannot estimate a particular engine’s latency.

## What to measure on a real server

[OXIL’s table](https://github.com/zach0028/oxil/blob/4171665934e4b3886506e0b6865376bcb9578d90/README.md) labels batched throughput as an aggregate. [HybridInference](https://github.com/HarvardMadSys/hybridInference) separates initial wait from time per output token. For a comparison, hold model, prompts, output lengths and cache state fixed. Report each stream’s first and last token alongside total throughput.

[Release Fieldnotes](./) · [Credits](https://github.com/bboxy450/release-fieldnotes/blob/main/ATTRIBUTION.md)
