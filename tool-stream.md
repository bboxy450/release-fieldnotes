# A complete tool call can belong to a failed message

A client receives a complete tool call, then part of a second one. The response ends with `schema_enforcement_failed`. The first call parsed cleanly. Should the client run it?

[Anthropic’s recovery guidance](https://platform.claude.com/docs/en/build-with-claude/structured-outputs/output-that-never-matches) says to discard the response, including earlier calls that survived. This matters for client tools. Server tools may already have run.

## A synthetic replay

Compare the ordered list of calls a client would dispatch against the expected list after each event. An eager client dispatches at each block close. A buffered client waits for a message stop, a tool_use reason and no open block. For this fixture the only eligible lists are the three complete successful messages.

| Intended ending | Prefixes tested | Eager mismatches | Buffered mismatches |
|---|---:|---:|---:|
| tool_use | 27 | 15 | 0 |
| schema_enforcement_failed | 33 | 24 | 0 |
| max_tokens | 33 | 24 | 0 |
| Disconnect | 27 | 18 | 0 |

Even a stream that eventually succeeds has intermediate states where the eager client has already acted. The 81 mismatches count those states, including repeated prefixes. They do not estimate the frequency of failed API calls.

## Reproduce

Construct one, two or three complete blocks. Each has a start, one JSON object containing its integer id and a close. Check each object against its expected id. For each unsuccessful ending append another start and an unfinished opening brace. Append a reason and a message stop except on disconnect. Replay every prefix from empty to complete as a fresh test.

Only record proposed ids. No tools execute. This checks simplified event ordering, without network calls, provider billing, SDK internals or retries.

[Counts by block](tool-stream.csv) · [Release Fieldnotes](./) · [Credits](https://github.com/bboxy450/release-fieldnotes/blob/main/ATTRIBUTION.md)
