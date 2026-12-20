# A new task can come from a familiar repository

A lookup table guessed the programming language of **48 out of 80 tasks**. When I removed every example from the target repository, the same rule got **21 out of 80**. That matched the baseline of always guessing TypeScript.

The 27 extra correct guesses came from access to other tasks in familiar projects. This is a demonstration of how to choose a test split. No coding model ran.

## Two questions, the same 80 targets

| What did I hide before each prediction? | Targets with a repository match | Correct guesses |
| --- | ---: | ---: |
| Just the target task | 44 | 48 |
| Every task from the target repository | 0 | 21 |
| All repository memory, using only the most common language | 0 | 21 |

I used the [pinned SWE-Bench-ProMax V2 task list](https://github.com/key4127/SWE-Bench-ProMax/blob/75143399d5d02ec0239b2411b54a03afa20d260e/data/v2/swe-bench-promax.json). Its 52 repositories include 36 with just one task. For the remaining 44 tasks, the lookup rule got 41 right. Two repositories contain multiple language labels.

## Repeat the check

For each unique task ID, hide the target label and remove the rows specified above. Give the predictor only the repository name. Guess the most frequent language among remaining rows from that repository, breaking ties alphabetically. If none remain, use the most common language across all remaining rows. TypeScript led in every fold.

I checked the [counts](holdout.csv) a second way by grouping tasks first and subtracting each target from its group. The scores weight each task equally.

## What to ask before a release

If users return to familiar projects, keep the task split. If the claim concerns a new project, hold out whole repositories. Show both scores and how often memory matched. This test says nothing about the benchmark authors’ training data or a model’s ability to fix code.

The [behavioral tests in Sampling Is Not Curiosity, page 9](https://arxiv.org/pdf/2611.10501#page=9) inspired the comparison. A lookup table can improve predictions without deciding what to investigate. A stronger test would also check whether the agent chooses an informative observation.

[Release Fieldnotes](./) · [Credits](https://github.com/bboxy450/release-fieldnotes/blob/main/ATTRIBUTION.md)
