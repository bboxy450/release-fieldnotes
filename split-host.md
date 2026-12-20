# A threefold speedup that still loses the race

In a published NeuralSplice transcription test, splitting work across two computers took 29.51 seconds. The receiving computer needed 89.89 seconds on its own. That makes the split look 3.05 times faster. But the sending computer could finish the entire job in 18.50 seconds.

If either computer can run the job alone and both are free, the split adds **11.01 seconds**.

## Which machine would you actually use?

I recalculated two comparisons from Joshua Warren’s [NeuralSplice v1.0.0 benchmark notes](https://github.com/joshuaswarren/neuralsplice/blob/v1.0.0/docs/BENCHMARKS.md). The [release paper, page 15](https://github.com/joshuaswarren/neuralsplice/releases/tag/v1.0.0) includes transfer and installation in elapsed time. Both trials report matching output tokens.

| Qwen3 workload | CUDA alone | Vulkan alone | Split | Extra time vs fastest |
| --- | ---: | ---: | ---: | ---: |
| 32B, 128 output tokens | 18.50 s | 89.89 s | 29.51 s | 59.5% |
| 14B, 512 output tokens | 31.66 s | 29.44 s | 36.71 s | 24.7% |

The Vulkan machines differ across rows. Compare within a row only.

## Repeat the calculation

Divide split time by the smaller standalone time, subtract one and multiply by 100. For each row vary all three times independently by half a hundredth of a second in either direction. The split loses at all eight corners per row. As a deliberately weak control, compare against the slower machine instead. The 32B result flips at all eight corners.

Rounding is only one source of uncertainty. These two published workloads cannot predict performance under queueing or memory pressure. They also do not measure repeated turns with a warm cache.

For a new routing test, run the same prompt on each feasible endpoint and the split path. Verify output agreement. Time from submission through the last token, then repeat with a warm prefix and label that result separately.

[Release Fieldnotes](./) · [Credits](https://github.com/bboxy450/release-fieldnotes/blob/main/ATTRIBUTION.md)
