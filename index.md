# Does the example survive copy and paste?

**One indentation change fixed the Python example in [LLM 0.26a0](https://github.com/simonw/llm/releases/tag/0.26a0).** The same function inside the command-line example already parsed. That difference matters to a reader deciding which route to try first.

## What failed

The Python function’s docstring starts two spaces in. Its return statement starts four spaces in, with no new block to justify the extra indentation. Python rejected line 5.

| Input | Python 3.12.14 parser |
| --- | --- |
| Original CLI function | Passed |
| Original Python example | IndentationError on line 5 |
| Python return aligned with docstring | Passed |
| CLI return moved from one space to four | IndentationError on line 4 |

## How much evidence is there?

I checked 77 [LLM releases](https://github.com/simonw/llm/releases) from 0.38 back to 0.1. Three fenced Python examples matched. The two passing examples in 0.17 and 0.17a0 have identical hashes. That leaves **two distinct examples**. This small sample cannot estimate how often documentation fails.

## Repeat the check

1. Fetch the [release bodies](https://api.github.com/repos/simonw/llm/releases?per_page=100) for the [recorded tags](tags.txt). Normalize CRLF to LF. Release text can change.
2. Select unindented triple-backtick blocks labeled exactly lowercase Python (`python`), allowing trailing spaces or tabs on fence lines. Preserve the code's final newline. Compare UTF-8 SHA-256 values with [the observations](observations.csv).
3. Parse each body with Python’s `ast.parse`. For the paired check, split the first bash block of 0.26a0 with `shlex.split` and parse the argument after `--functions`. Repeat with only the return indentation changed as above. The CLI argument starts with a newline.
4. Keep syntax separate from runtime behavior. I ran no downloaded code, installed no dependencies and made no model calls.

## A release check worth trying

Parse examples extracted from the final release text. Point authors to the exact fence and line before publishing. Count false alarms on intentional fragments separately.

[Source and data](https://github.com/bboxy450/release-fieldnotes) · [Credits](https://github.com/bboxy450/release-fieldnotes/blob/main/ATTRIBUTION.md)

## More checks

[Which agent gets more tasks right per dollar?](harness-cost.html)

[A threefold speedup that still loses the race](split-host.html)

[What a gain of 15 solved tasks leaves out](paired.html)

[Did the intended release go live?](live-check.html)

[Eight readers, one throughput number](streams.html)

[When can a twelve-attempt check finish early?](mixed.html)

[Seven smoke tests, one language](coverage.html)

[A new task can come from a familiar repository](holdout.html)

[When does a faster model become slower?](branch.html)

[The write finished. Did the reply arrive?](resume.html)

[When 50,257 rows pass the wrong test](vocab.html)

[Did the speaker pause or did we lose audio?](silence.html)

[Which kernel delivered 5.53×?](variants.html)

[What got eight times faster?](units.html)

[Did the update help?](updates.html)

[When a JSON repair earns the wrong reward](repair.html)

[Two histories, one total, different answers](prefix.html)

[When “Thanks” is a task](receipts.html)

[Does the 4K winner hold up at 32K?](agreement.html)

[How 104 tasks became 40](inventory.html)

[When a real change disappears from a plot](panels.html)

[Eight packets credited, zero audio samples played](playout.html)

[Three search results, one fact](spans.html)

[Twelve perfect clicks can hide three different strategies](layout.html)

[One point, four buttons](edges.html)

[A tenfold gap in one Chinchilla projection](compute.html)

[Which camera views decide the ranking?](views.html)

[What happens if one dataset is missing?](omit.html)

[When does an 18% peak gain clear a 40% target?](curve.html)

[Which run reused more prompt tokens?](reuse.html)

[A transpose that shape checks miss](strides.html)

[When should a nearby invitation appear?](nearby.html)

[A longer file list can still miss two files](pathsets.html)

[Did all 32 rows make it back?](resumeids.html)

[What did the bracket warm-up save?](brackets.html)

[Does a mixed workload clear 1.5×?](mixratio.html)

[Three fine-tuning runs can share one warm-up](parents.html)

[A repeatable import can still lose a reply](reimport.html)

[What if the goal and the clock agree?](stops.html)

[A sentiment dip that reverses itself](taskmix.html)

[When C++ and C# both become c](racine.html)

[When both pages mention C++](ties.html)

[Why rounded search scores can disagree](rounding.html)

[How splitting a line changes glyph selection](glyphs.html)

[Theme switches and cached glyphs](themes.html)

[What the CIFAR-10 clock includes](cifar-clock.html)

[Slower on every input, faster on average](input-mix.html)

[How early is checkpoint three?](checkpoint-budget.html)

[Fifteen training schedules, eleven token totals](epochs.html)

[One difficult step, two different rankings](one-jump.html)

[A gain of 30 passes hides 186 disagreements](dolphin-pairs.html)

[What a missing search call tells us](riley-search.html)

[How many recovered timeouts could change a TastyBench lead?](tasty.html)

[Five more steps make the result less sensitive to missing seeds](seeds.html)

[What one extra solved run can hide](vote.html)

[Same number of forced stops, different questions](nemo.html)

[A perfect fit can miss four out of sixteen matches](align.html)

[A returning view can accept an old save](reload.html)

[How a progress feed can skip a review request](cursor.html)

[One predictable step can change which example scores better](spike.html)

[How much does averaging decode rates matter?](rates.html)

[How many tasks got all five grades?](grades.html)

[When a replay learns before feedback arrives](feedback-clock.html)

[Eight rows, two workers](moments.html)

[Can counting duplicates pass a trace test?](copy-cues.html)

[When four names start the same way](name-recall.html)

[The last answer can hide a stale one](stale-recall.html)

[A complete tool call can belong to a failed message](tool-stream.html)

[Sixty screenshots can miss a one-frame glitch](frame-offsets.html)

[The average survived a bad join](paired-ids.html)

[Six views missed 216 deletions](occlusion.html)

[A faster candidate can look slower](timing-order.html)

[Sorted events, wrong final state](event-ties.html)

[When is a Pages build ready to check?](build-window.html)

[What does first place mean for Goose?](goose-ranks.html)

[Which passes fit in 64,000 tokens?](token-window.html)

[How often does a short output mean a short run?](trial-time.html)

[Does the memory advantage depend on one task?](fwem.html)

[When a token limit splits a character](token-cuts.html)

[Ten requests can hide a twelvefold difference in work](chutes.html)

[Which layer gets its precision back?](restore.html)

[Same mismatch count, different weights](adapter-return.html)

[A theme switch can change glyphs without moving text](theme-spacing.html)

[Could five sessions contain every listed source?](session-coverage.html)

[How much memory fits in one session?](session-budget.html)

[Does the ranking survive a different learning rate?](sparse-sweep.html)

[Two parts, right dimensions, wrong colors](part-colors.html)

[Did the estimate converge or did the budget run out?](sampling-cap.html)

[Same score, eight different verdicts](anchor-flips.html)

[Two files, one skill name, one repository](skill-identity.html)

[Which speedup saves more time?](prefill-seconds.html)

[When one more pass beats five](episode-weights.html)

[Where does the 46% depth improvement apply?](mage-coverage.html)

[Which question comes back first?](pending-after-reopen.html)

[Which model keeps enough of the old skill?](retention-floor.html)
