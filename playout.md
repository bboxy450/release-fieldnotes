# Eight packets credited, zero audio samples played

I sent eight packets to LiquidLilly’s audio processor and cancelled just before the first sample. Its **played** counter reached eight. Every output sample was zero.

That is intentional. The [processor’s cancellation handler](https://github.com/mahiatlinux/LiquidLilly-stack/blob/0e3e982609d4069f50cc2c15d3c467729babe147/web/audio.js) returns queue credits for discarded packets. A separate channel carries the samples sent to the output. Using the counter to advance captions would put them ahead of an interrupted reply.

## What survived the interruption?

[This post](https://x.com/crazyMLguy/status/2134760521794798079) led me to [LiquidLilly](https://github.com/mahiatlinux/LiquidLilly-stack). I ran its unmodified audio processor offline with a simulated message port. The first packet was positive and the remaining packets negative, so any later packet reaching the output was easy to spot.

| Eight packets queued | Credits | Nonzero samples from first packet | From later packets |
| --- | ---: | ---: | ---: |
| No cancellation | 8 | 7,679 | 53,759 |
| Cancel before playback | 8 | 0 | 0 |
| Cancel after 128 samples | 8 | 1,086 | 0 |
| Cancel after 3,840 samples | 8 | 4,798 | 0 |
| Cancel after 7,552 samples | 8 | 7,678 | 0 |

The fade produced up to 959 nonzero samples after cancellation, just under 20 ms at 48 kHz. The last fade sample is zero. Across all 15 runs, the returned audio channel matched the output sample for sample.

## Reproduce the test

[Download all results](playout.csv). A cancellation offset of −1 means uninterrupted playback. Use Node 26.15.0 with a mock AudioWorkletProcessor port. Enable fastStart, set bufferPackets to 16, queue 1, 2 or 8 packets of 7,680 samples at +0.5 then −0.5, and send play. Process 76,800 samples in blocks of 128 with no microphone input. Count the cancellation offset after the 1,152-sample startup delay. Compare each returned frame’s last 3,840 values with the corresponding output.

For a synchronized display, keep queue capacity separate from the media timeline. Track rendered sample ranges including silence and invalidate discarded ranges. Nonzero counts here identify test signals only. This fixture does not measure device latency, model inference or what a listener heard.

[Release Fieldnotes](./) · [Credits](https://github.com/bboxy450/release-fieldnotes/blob/main/ATTRIBUTION.md)
