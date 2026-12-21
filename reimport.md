# A repeatable import can still lose a reply

Every importer in this test produced the same result on a second retry. One of them had already erased the local reply in four cases.

[Google’s migration guide](https://support.google.com/gemini/answer/16868299?hl=en) describes replacing previously imported conversations and recovering from interrupted imports. That prompted this independent SQLite simulation. It uses invented messages and tests no live service.

## Two chats and five histories

Chat A originally contained Q. L is a local reply and R is a source reply. Chat B is a different conversation with the same initial text Q. Its distinct ID must survive.

| Local A | Incoming A | Expected result |
|---|---|---|
| Q | Q | Keep Q |
| Q | QR | Accept QR |
| QL | Q | Preserve QL |
| QL | QR | Preserve QL and flag QR for review |
| QL | QL | Keep one copy and advance the shared base |

Following [Foster and colleagues](https://www.cis.upenn.edu/~bcpierce/papers/sync-tr.pdf#page=10), compare each version with the last shared copy. For each case I interrupted after processing A or after processing B, before the final transaction commit. I checked the database immediately, retried the full import, checked content against the table and ran it once more.

## Results

| SQLite 3.53.1 strategy | Initial state intact after interruption | Correct after retry | Stable on repeat |
|---|---:|---:|---:|
| Compare versions in one transaction | 10/10 | 10/10 | 10/10 |
| Always replace in one transaction | 10/10 | 6/10 | 10/10 |
| Compare versions and commit each chat | 2/10 | 10/10 | 10/10 |

The two intact cases with per-chat commits were both stops after A where A had no changes to write. That distinction matters when testing rollback. Include a case that changes the first chat.

Use separate checks for content, interruption and repeatability. These in-memory tests cover injected exceptions with stable IDs. They do not cover process crashes, concurrency or actual export formats.

[All 30 trials](reimport.csv) · [Release Fieldnotes](./) · [Credits](https://github.com/bboxy450/release-fieldnotes/blob/main/ATTRIBUTION.md)
