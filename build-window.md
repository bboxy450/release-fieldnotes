# When is a Pages build ready to check?

A single check one minute after commit would have come early for 8 of the last 30 Release Fieldnotes builds. Waiting 90 seconds cleared every recorded build update but added nearly 18 minutes of waiting across the sample.

[Boris Cherny’s essay](https://borischerny.com/ai/2026/12/21/software-singularity.html) asks how quickly ideas reach production. Here I can measure just one interval, from Git commit to the final recorded update of a successful GitHub Pages build.

## Thirty public commits

The median interval was 49 seconds, ranging from 44 to 81. The median time from commit to build creation was 2 seconds. From creation to update it was 47 seconds.

| Simulated schedule | Checks | Builds with no check at or after update | Total delay after update for detected builds |
|---|---:|---:|---:|
| Once at 60 seconds | 30 | 8 | 243 s across 22 |
| Once at 90 seconds | 30 | 0 | 1,078 s across 30 |
| Every 10 seconds from 40 through 90, stopping on detection | 85 | 0 | 128 s across 30 |

Against the 90-second wait, the bounded schedule traded 55 extra checks for 950 fewer seconds of total delay. The longest delay was nine seconds. In a control with an update at 91 seconds the schedule returned unknown.

## How to replay

[Download the rows](build-window.csv). For each commit, select the first scheduled time at least as large as commit_to_updated_s. If none qualifies, count a miss. Otherwise subtract the interval from the selected time.

I joined the 30 latest [Pages build records](https://docs.github.com/en/rest/pages/pages#list-github-pages-builds) preceding this note to Git committer timestamps by full SHA. All were distinct and marked built. The creation-to-update intervals matched the raw duration divided by 1,000 within one second. Times have one-second resolution and span two clocks.

This replay assumes immediate status visibility and zero request cost. It cannot establish when a browser first saw the page. Check the intended SHA and fetch the expected content before announcing a release. A timeout leaves delivery unverified.

[Release Fieldnotes](./) · [Credits](https://github.com/bboxy450/release-fieldnotes/blob/main/ATTRIBUTION.md)
