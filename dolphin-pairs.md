# A gain of 30 passes hides 186 disagreements

In [DolphinBench’s published runs](https://github.com/mem0ai/dolphinbench/tree/81cb6f8405b40a9e76089cef650806a80af06ea2/results), Hermes with GPT 5.6 Luna passed 394 of 600 tests with built-in memory and 424 with Mem0. Pairing the outcomes shows the trade-off. Mem0 alone passed 108 tests. Built-in memory alone passed 78.

| Persona | Both pass | Built-in only | Mem0 only | Both fail | Net for Mem0 |
| --- | ---: | ---: | ---: | ---: | ---: |
| Morgan | 116 | 15 | 40 | 29 | +25 |
| Alex | 84 | 27 | 48 | 41 | +21 |
| Riley | 116 | 36 | 20 | 28 | −16 |
| All | 316 | 78 | 108 | 98 | +30 |

Riley is the exception. Built-in memory passed 152 tests there, compared with 136 for Mem0. A reviewer investigating the difference could start with the 36 Riley cases only the built-in configuration passed.

## Reproduce the pairing

Open the [built-in](https://github.com/mem0ai/dolphinbench/tree/81cb6f8405b40a9e76089cef650806a80af06ea2/results/hermes/gpt-5.6-luna/builtin) and [Mem0](https://github.com/mem0ai/dolphinbench/tree/81cb6f8405b40a9e76089cef650806a80af06ea2/results/hermes/gpt-5.6-luna/mem0) result directories. Read the three persona tables in each. Match on persona and test number. Each side must cover 001 through 200 once per persona. Group by the two pass flags and compare with the [aggregate CSV](dolphin-pairs.csv).

As a negative control, indexing by number alone left only 200 keys because numbering restarts for every persona. The paired counts recover both published totals.

These are existing run records. No model was rerun. Differences between two runs cannot establish what caused a miss, whether memory was queried or how often the same outcome would recur.
