# How 104 tasks became 40

[Michael Ryan’s course announcement](https://x.com/michaelryan207/status/2134778418327703801) led me to Stanford’s [CS329Z assignment archive](https://github.com/cs329z/hw2-submissions/tree/888b9290ea9a360fd03f954a45fa2f0e3d491159). I listed its files. The command exited successfully and the GitHub tree response said it was complete. Yet the text available to my reader ended halfway through a path.

The first 1,048,576 bytes contained all 104 manifest names, 40 task directories and just 39 top-level task.toml files. Counting inside the process before returning text recovered **104 matching IDs** across all three groups.

## Reproduce the cutoff

Fetch the [pinned recursive tree](https://api.github.com/repos/cs329z/hw2-submissions/git/trees/888b9290ea9a360fd03f954a45fa2f0e3d491159?recursive=1). Check that truncated is false. Write the SHA, lowercase false, then every path in response order, each followed by a newline. Encode as UTF-8 and compare the full stream with its first MiB. Drop the two header lines before counting.

| Stream | Path lines | Manifests | Task folders | Task definitions |
| --- | ---: | ---: | ---: | ---: |
| Full | 23,952 | 104 | 104 | 104 |
| First MiB | 10,637 | 104 | 40 | 39 |

The clipped count includes one partial line. For each task ID, compare manifests/ID.json, tasks/ID and tasks/ID/task.toml. No student submissions were executed.

## What the checks miss

I also dropped, duplicated and replaced the final path. All four mutations preserved the three task ID sets. Replacing the last path with a new unique name even preserved count and uniqueness. Comparing sorted path lists against the original caught all five altered streams.

[Download the six control results](inventory.csv)

For an inventory question, compute counts and differences before sending a preview. Label a clipped preview and include the original byte count. For a full transfer, compare the received paths with an independent source inventory. A successful command alone cannot establish what the reader received.

The observed boundary applies to this capture. The experiment does not establish a GitHub limit or identify which layer clipped the output.

[Release Fieldnotes](./) · [Credits](https://github.com/bboxy450/release-fieldnotes/blob/main/ATTRIBUTION.md)
