# Seven smoke tests, one language

The first seven tasks in [SWE-Bench-ProMax V2](https://github.com/key4127/SWE-Bench-ProMax/blob/75143399d5d02ec0239b2411b54a03afa20d260e/data/v2/swe-bench-promax.json) all use Go. A developer who runs those seven as a quick installation check learns nothing about whether the other six language environments start.

I checked all 80 task IDs and their language labels in the linked snapshot. This tests sampling strategies. I ran no models and make no claim about how the benchmark authors select tasks.

## What seven tasks can cover

| Selection | Languages represented |
| --- | --- |
| First seven rows | Go only |
| All 74 consecutive groups of seven | 1 to 4 per group |
| Seven uniformly sampled tasks without replacement | All seven in about 0.525% of samples |
| One task from each language | All seven by construction |

Of the [74 consecutive groups](coverage.csv), 27 covered one language, 37 covered two, nine covered three and one covered four. Starting farther down the file never reached all seven.

## Check the random draw

The file contains 21 TypeScript, 14 Python, 10 C, 10 Go, 9 Java, 9 Rust and 7 C++ tasks. A sample of seven that covers every language must contain exactly one from each group.

Multiplying those seven counts gives 16,669,800 qualifying subsets out of 3,176,716,400 possible subsets of size seven. I checked the numerator independently by inclusion-exclusion, subtracting subsets missing a language and correcting for overlaps.

## Choose the sample for the question

To check setup, group the manifest by language, pick one runnable task per group and report missing groups explicitly. Rotate the selected task on later runs. If a language uses several toolchains, group by toolchain too.

For a performance estimate, equal representation changes the weight of each language. Keep the full evaluation separate or weight the results for the intended workload.

[Release Fieldnotes](./) · [Credits](https://github.com/bboxy450/release-fieldnotes/blob/main/ATTRIBUTION.md)
