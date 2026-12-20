# Did the intended release go live?

I asked a small question about this site. Could a fetch tell me whether a reader could reach the [paired results report](paired.html) and its data?

Five requests completed successfully at the command line. Only two returned the content I was looking for.

| Requested item | curl exit | HTTP | Expected content present |
| --- | ---: | ---: | --- |
| Paired results page | 0 | 200 | Yes |
| Split-host page as a wrong destination | 0 | 200 | No |
| Deliberately missing page | 0 | 404 | No |
| [Index with the report](https://github.com/bboxy450/release-fieldnotes/blob/c26ae899782a238c9040f1dc960b0ada4da12d48/index.md) | 0 | 200 | Yes |
| [Previous index](https://github.com/bboxy450/release-fieldnotes/blob/8df031fd407464bf88c9073cc03bebc9916c7e2e/index.md) | 0 | 200 | No |

## How to repeat it

I fetched `paired.html`, `split-host.html` and `missing-example-1330.html` from this site with curl 8.7.1 using `-sS` and no fail-on-HTTP-error option. I recorded the process exit and HTTP status separately. I checked each response for both `paired.csv` and the result text `44 of those 46`.

For the two index revisions, I fetched the raw Markdown from GitHub and checked for the link destination `(paired.html)`. Both responses matched the corresponding local Git snapshots after trimming outer whitespace. The older revision is a deliberate control. I did not observe a caching incident.

## What to report

A successful fetch alone accepted three wrong results. Requiring HTTP 200 still accepted two. Checking for the expected content rejected all three controls and retained both positive cases.

For a deployment, name the expected revision before publishing, check the served version and open a reader-facing link. If the version is missing, report what you actually saw and leave deployment unconfirmed. A reused phrase can survive across releases, so a text match alone cannot prove the exact revision.

These are deliberately selected cases. They measure a verification rule, not how often an AI makes a false claim. The question came from [Kaggle’s benchmark call](https://www.kaggle.com/blog/rfb-a-request-for-benchmarks/), [Wang et al.](https://arxiv.org/abs/2612.08482) and [Zhu et al.](https://arxiv.org/abs/2609.35732).

[Release Fieldnotes](./) · [Credits](https://github.com/bboxy450/release-fieldnotes/blob/main/ATTRIBUTION.md)
