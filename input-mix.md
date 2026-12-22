# Slower on every input, faster on average

Build B takes 50 ms longer on both text and voice commands. Its average still drops by 250 ms when the test shifts toward text.

| Synthetic input | Build A | Build B |
| --- | ---: | ---: |
| Text | 400 ms × 2 | 450 ms × 8 |
| Voice | 900 ms × 8 | 950 ms × 2 |
| Mean across ten commands | 800 ms | 550 ms |
| Mean at a fixed 50/50 mix | 650 ms | 700 ms |

The example illustrates Simpson’s paradox. It came from reading [Parachute’s timing code](https://github.com/yiss/parachute/blob/cba2982426a94e95490001f5e9b81b791bb638df/app/Sources/Parachute/Engine/CommandTiming.swift). The logger distinguishes text, voice and hold. For text the clock starts at final input. For voice it can start at speech end, before final input. The milestones share an origin, so use the verified timestamp directly for elapsed time to confirmation.

## Reproduce the comparison

Use the synthetic times above. Give each build one through nine voice commands out of ten, independently. Subtract A’s mean from B’s in each of the [81 cases](input-mix.csv). The pooled comparison makes B look faster 28 times and hides the slowdown in eight ties. All nine equal-mix controls show the 50 ms slowdown. Giving each input type half the weight recovers it in every case.

Keep the observed mean to describe a particular workload. For a release comparison, show counts by input and use the same weights across builds. Track missing confirmations separately.

These are invented test durations. The grid demonstrates a failure mode and gives no estimate of its frequency in use. I did not benchmark either app or verify [the comparative speed claim](https://x.com/ilias_yahia/status/2135131719804289329).
