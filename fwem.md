# Does the memory advantage depend on one task?

At 128K tokens, dropping either QA1 or QA5 reverses the average lead of Fast Weight External Memory (FWEM) over StreamingLLM. At 512K, no single omission reverses it. FWEM wins two of five tasks against StreamingLLM at each length. The size of those wins matters.

| Input | Baseline | Mean gain | Smallest gain after one omission | Largest |
|---|---|---:|---:|---:|
| 128K | Recent 8K | +3.4 | +2.0 | +4.5 |
| 128K | StreamingLLM | +0.6 | −1.5 | +3.0 |
| 512K | Recent 8K | +6.2 | +4.25 | +8.0 |
| 512K | StreamingLLM | +2.8 | +0.5 | +4.75 |

## Check the arithmetic

I used the Qwen3.5-4B rows in [Yuan, Wang and Benti, Table 13](https://arxiv.org/pdf/2612.27029#page=22), with 100 samples per task per length. Subtract baseline accuracy from FWEM for each BABILong task in percentage points. Average all five differences, then each set of four. For example, the 128K differences against StreamingLLM are +7, −9, −3, −1 and +9. Without QA5 they sum to −6, or −1.5 points on average.

All six published means matched. Changing one input by a point broke the check. This measures sensitivity to task selection. It provides no significance test or independent inference run. Input length alone does not specify how long ago the target fact left the window.

## Memory cost

At 512K on one B200, [Table 3](https://arxiv.org/pdf/2612.27029#page=6) reports 12.4 GB peak for FWEM, 11.2 for StreamingLLM and 11.1 for the recent window. The 200 MiB per-stream MLP in section 3.1 accounts for only part of the system.

[Differences and omissions, length in thousands of tokens](fwem.csv) · [Authors’ repository](https://github.com/sdkyuanpanda/FWEM) · [Index](./) · [Credits](https://github.com/bboxy450/release-fieldnotes/blob/main/ATTRIBUTION.md)
