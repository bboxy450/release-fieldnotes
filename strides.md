# A transpose that shape checks miss

A 4×4 matrix stays 4×4 when transposed. Its rows become columns. A reader that assumes rows are contiguous can return four plausible numbers and get every one wrong.

| Input | Strides | Expected row results | Reader assuming strides (4, 1) |
|---|---|---|---|
| Original | (4, 1) | 16, 48, 80, 112 | Correct |
| Transposed view | (1, 4) | 52, 60, 68, 76 | 16, 48, 80, 112 |
| Contiguous copy of the view | (4, 1) | 52, 60, 68, 76 | Correct |

## Reproduce the check

Fill a float32 matrix row by row with 0 through 15. Double each element, add one, then sum each row. Run the original, its transposed view and the original again. Compare each output exactly with eager execution.

On an arm64 Mac using PyTorch 2.15.0 on CPU, I used [torch.compile](https://docs.pytorch.org/docs/stable/generated/torch.compile) with fullgraph enabled and reset the compiler between cpp_wrapper settings. Both false and true matched eager execution on all three calls. [Six measured results](strides.csv).

For the broken control I reinterpreted the same 16 elements with fixed strides (4, 1) using torch.as_strided. Only the transposed view failed. Making a contiguous copy first would hide the bug in this reader.

Keep the view intact when testing a tensor importer. Compare values before conversion and after import. This checks one layout error. It measures neither speed nor which native code ran.

[PyTorch’s conference post](https://x.com/PyTorch/status/2134921869149016223) led to [Bin Bao’s talk](https://www.youtube.com/watch?v=70LtV7cdCoY). [PyTorch 2, section 4](https://docs.pytorch.org/assets/pytorch2-2.pdf#page=8) explains why strides matter.

[Release Fieldnotes](./) · [Credits](https://github.com/bboxy450/release-fieldnotes/blob/main/ATTRIBUTION.md)
