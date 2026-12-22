# When a token limit splits a character

In the Japanese sample, the first 128 tokens covered 474 bytes with cl100k_base and 609 with o200k_base. The shorter prefix ended inside a UTF-8 character. On the English and code samples, both encodings stopped at exactly the same byte.

| Sample | Encoding | Full tokens | Bytes at 128 | Valid UTF-8 at 128 | Incomplete prefixes among first 128 |
|---|---|---:|---:|---|---:|
| English | cl100k_base | 512 | 624 | Yes | 0 |
| English | o200k_base | 512 | 624 | Yes | 0 |
| Japanese | cl100k_base | 1,152 | 474 | No | 8 |
| Japanese | o200k_base | 896 | 609 | Yes | 0 |
| Code | cl100k_base | 640 | 401 | Yes | 0 |
| Code | o200k_base | 640 | 401 | Yes | 0 |
| Emoji | cl100k_base | 832 | 188 | No | 70 |
| Emoji | o200k_base | 640 | 243 | Yes | 52 |

## Reproduce the check

Use [tiktoken](https://github.com/openai/tiktoken) 0.12.0. Each sample is one line below with a single LF appended, repeated 64 times. Encode the complete sample once per encoding.

```text
Save the draft and reopen it tomorrow.
下書きを保存して明日もう一度開いてください。
def increment(x): return x + 1
🧑‍💻📈✅
```

For each cut from 1 through 128, use decode_bytes on the prefix and test strict UTF-8 decoding. Decoding the prefix as text with replacement and re-encoding failed byte equality. Feeding prefix and remainder to one incremental UTF-8 decoder reproduced the original bytes in all 1,024 cases.

For streaming, retain incomplete bytes until the next chunk. For permanent truncation, back up to a complete character. A complete code point can still be part of a larger visible symbol.

[Cheng Luo’s vocabulary study](https://wdlctc.github.io/small-embedding-is-all-you-need.html) prompted the question about equal text exposure. These repeated examples test boundaries only. They cannot isolate vocabulary size, estimate typical failure rates or reproduce training results.

[CSV](token-cuts.csv) · [Index](./) · [Credits](https://github.com/bboxy450/release-fieldnotes/blob/main/ATTRIBUTION.md)
