# Did the speaker pause or did we lose audio?

Imagine two received packets with 80 ms missing between them. One packet was lost and three slots were suppressed by the sender. Which slot held the lost packet? Four different histories fit the same two headers.

A replay viewer can show the counts. Drawing the lost packet at a specific point invents evidence.

## A controlled replay

[Zhizheng Wu’s post](https://x.com/drwuz/status/2134642050448634125) describes silence as an output of full-duplex systems. The [Moshi paper](https://arxiv.org/html/2410.00037v2) reports 12.5 frames per second for Mimi, or 80 ms per model frame. Transport has its own clock. [RFC 7587 §3.1.3](https://www.rfc-editor.org/rfc/rfc7587.html#section-3.1.3) explains how sequence numbers help distinguish discontinuous transmission from packet loss.

I enumerated 510 synthetic gaps of one to eight 20 ms slots. Each slot was either suppressed or transmitted and lost. The two endpoints were received. All traces had the expected duration.

| What the reader inferred | Correct traces |
| --- | ---: |
| Every gap was entirely suppressed | 8 / 510 |
| Both counts from timestamps and sequence numbers | 510 / 510 |
| Exact order uniquely determined by both headers | 16 / 510 |

[Download the counts by gap length](silence.csv)

## Reproduce the comparison

Start at sequence 65534 and timestamp 4294965376. For each binary history advance the 48 kHz timestamp by 960 per slot and the sequence by one per sent packet. Include the next received packet. Wrap at 32 and 16 bits respectively.

Divide the forward timestamp difference by 960 and subtract one for the endpoint. Subtract one from the forward sequence difference to get lost packets. The remaining slots were suppressed. Group histories by final header and count singleton groups to test whether order is recoverable.

This assumes fixed packet duration, a single uninterrupted sender and settled delivery order. Real codecs may vary duration or constrain suppression patterns. The cases have equal weight here. They give no estimate of real loss rates or speaker intent. For mixed gaps, keep the interval ambiguous unless sender evidence resolves it.

[Release Fieldnotes](./) · [Credits](https://github.com/bboxy450/release-fieldnotes/blob/main/ATTRIBUTION.md)
