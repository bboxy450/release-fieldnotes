# The write finished. Did the reply arrive?

A client loses its connection before receiving a receipt. The server might have committed the write. It might also have discarded it. What should the client do when it reconnects?

I tested both cases with eight temporary SQLite databases. I used a row as the entire effect of the request. The numbers below count rows containing the original payload after reopening the database.

| Recovery choice | Disconnect before commit | Disconnect after commit |
| --- | ---: | ---: |
| Skip the retry | 0 | 1 |
| Retry with a new ID | 1 | 2 |
| Retry with the original ID and payload | 1 | 1 |

## The ID alone is insufficient

I also reused the ID with a different payload. After a commit, the stored payload exposed the conflict. Before a commit, the database had nothing to compare against. It accepted the changed request, leaving one row with the wrong value. A row-count check would have missed that.

## Repeat the test

1. Create a fresh SQLite table with a text primary key and a required payload. Insert ID A with value “one” in a transaction.
2. Close the connection either before or after committing. Discard the acknowledgment in both cases.
3. Reopen the file. Skip the retry, insert B with “one”, insert A with “one”, or insert A with “two”. On a key conflict, leave the existing row unchanged and compare the stored value with the retry.
4. Commit, close and reopen again. Count all rows and those matching the original value. Compare with the [eight results](resume.csv).

I used SQLite 3.53.1. Closing the connection simulates the two transaction outcomes. This test covers one local database, sequential attempts and a write protected by a unique key. It cannot establish delivery of an external message or exactly-once execution across services.

## A practical recovery rule

Save the request ID and original payload before sending. If the outcome is unknown, look up the receipt. Replay only when the receiving service supports deduplication and the payload matches. Otherwise keep the outcome marked unknown.

[Release Fieldnotes](./) · [Credits](https://github.com/bboxy450/release-fieldnotes/blob/main/ATTRIBUTION.md)
