# When should a nearby invitation appear?

Imagine a shared workspace where a button appears when two people move close enough to talk. Positions arrive as discrete samples. At distances 99, 101, 99, 101, 99 a button with a cutoff of 100 flashes three times.

[Jiordi Kengne’s post](https://x.com/jiordiviera/status/2134943873054965963) about [Noburi](https://noburi.space/) prompted this independent simulation. [Talking in Circles](https://smg.media.mit.edu/papers/Rodenstein/TIC_CHI2000/) explores how distance affects volume. Here we change only the visibility of an invitation. No audio or actual calls were involved.

## Keep the outside edge fixed

Start hidden at distance 110. Try all five-sample sequences drawn from 90, 99, 100 and 101, then return to 110. Count each appearance and disappearance. Every path gets equal weight.

| Rule | Show at or below | Hide above | Changes | Paths visible beyond 100 |
|---|---:|---:|---:|---:|
| Single cutoff | 100 | 100 | 3,072 | 0 |
| Move entry inward | 90 | 100 | 1,776 | 0 |
| Move exit outward | 100 | 105 | 2,046 | 660 |

Moving entry inward reduced changes on 500 paths and increased them on none. But 242 paths lost the invitation entirely. Those paths reach 99 or 100 without reaching 90. On the opening example, moving entry inward removes every flash by never showing the button.

Moving exit outward fails the boundary test. After a sample at 99, the button stays visible at 101.

## What to try with people

Keep a manual invite available. Compare completed invitations and missed approaches alongside flicker before changing the default. These synthetic paths cannot tell us which approaches were intentional or how Noburi works internally.

[All 1,024 paths](nearby.csv) · [Release Fieldnotes](./) · [Credits](https://github.com/bboxy450/release-fieldnotes/blob/main/ATTRIBUTION.md)
