# Which speedup saves more time?

GLM-5.2 saved **8.84 more seconds** per uncached million-token prompt than dots3-note Preview, even though dots3 had the larger speedup. The starting times explain the reversal.

## Time to first token

[Fang, Pan and Meng, DoSA++](https://raw.githubusercontent.com/llm-sys/flash-indexer/8d8de537611bc80939d4be08b639805a6e6fc566/dosapp_report.pdf) report these measurements in Figure 4 and §5.1. They compare native DSA with DoSA++ in SGLang on eight GPUs across two nodes, using 16K prefill chunks.

| Model | Native (s) | DoSA++ (s) | Speedup | Seconds saved |
|---|---:|---:|---:|---:|
| GLM-5.2 | 136.39 | 50.06 | 2.72× | 86.33 |
| dots3-note Preview | 102.12 | 24.63 | 4.15× | 77.49 |
| DeepSeek-V3.2 | 470.65 | 77.97 | 6.04× | 392.68 |

Divide the native time by the new time for speedup. Subtract the new time from the native time for savings. Among the first two rows, sorting by ratio gives the wrong answer to the question of seconds saved. The shortest final wait still belongs to dots3.

## A check for benchmark reports

Try applying DeepSeek’s 17.50× indexing speedup to the entire wait. That predicts 26.89 seconds, well below the observed 77.97. Indexing is only one part of prefill. Label the timed operation and keep both raw times beside each ratio.

This is an arithmetic check of published measurements. It does not reproduce the GPU runs or predict performance on shorter or cached prompts.
