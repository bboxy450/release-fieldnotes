# Sixty screenshots can miss a one-frame glitch

Imagine a 60-frame loop. A glitch appears once per loop. Capture every fourth frame for four loops, starting at frame zero each time. If the glitch stays at frame 17, all 60 screenshots miss it.

What if you start one frame later on each replay? That catches every stationary glitch. But if the glitch also moves one frame later each time, the camera keeps missing it.

## One-frame events detected out of 60 possible starting positions

| Drift per loop | Fixed 0000 | Shift 0123 | Paired 0011 | All frames once |
|---:|---:|---:|---:|---:|
| 0 | 15 | 60 | 30 | 60 |
| 1 | 60 | 15 | 45 | 60 |
| 2 | 30 | 60 | 60 | 60 |
| 3 | 60 | 30 | 45 | 60 |

Every column costs 60 captures. If every run contains the glitch and the recorder supports full speed, spend them on one complete loop. If limited to every fourth frame, the paired schedule doubles the worst-case coverage of the first two schedules here. It sacrifices coverage for stationary glitches.

## Reproduce

Each digit selects the first captured frame in one loop. Continue in steps of four up to frame 59. For loop r starting at zero, the event begins at (start + r × drift) modulo 60. Count a start once if any capture overlaps the event.

Enumerate the 256 four-digit schedules over 0 through 3. For each, take the lowest one-frame hit count over the four drifts. 240 schedules score 30 and 16 score 15. A second check counts distinct values of (offset − r × drift) modulo four, each covering 15 starts. Four-frame events always register.

[Matt Beton's repeated imaging experiment](https://x.com/MattBeton/status/2135094107823300940) prompted this separate sampling question. This is a synthetic coverage calculation. It assumes reliable frame timing and recurring events. It measures neither camera quality nor real app performance.

[Counts including longer events](frame-offsets.csv) · [Release Fieldnotes](./) · [Credits](https://github.com/bboxy450/release-fieldnotes/blob/main/ATTRIBUTION.md)
