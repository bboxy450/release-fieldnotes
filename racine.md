# When C++ and C# both become c

A search for `x != y` and one for `x == y` give RACINE-late the same normalized text, `x y`. Once the operator disappears, a downstream encoder seeing only that text cannot recover it.

I tested ten hand-picked pairs with the [released normalizer](https://huggingface.co/Linkup-Platform/linkup-racine-late/resolve/420dec117e3178b4bab2e5939ecf6ef63ca5d59b/normalize.py) at [level 5](https://huggingface.co/Linkup-Platform/linkup-racine-late/resolve/420dec117e3178b4bab2e5939ecf6ef63ca5d59b/tokenizer_config.json). Run normalize(text, 5) independently on each CSV input and compare the strings for equality. I used Python 3.13, bm25s 0.3.17 and PyStemmer 3.2.1.

Five pairs collapsed. They differed by language suffix, equality operator, comparison direction, flag case or path punctuation. Five controls stayed distinct, including `user_id` versus `user id` and both negation pairs. Deliberately deleting `not` after normalization made the enabled control fail.

These examples probe preprocessing. They give no estimate of collision frequency or ranking quality. The [RACINE paper](https://arxiv.org/abs/2612.31336) reports 58.7 nDCG@10 on BEIR-15 for its late-interaction model.

For technical search, keep the original query alongside the normalized one. Test exact matches as a tie-breaker on paired snippets in both orders. Retain the change only if it improves symbol-sensitive retrieval without hurting ordinary prose.

[Data](racine.csv) · [Release Fieldnotes](./) · [Credits](https://github.com/bboxy450/release-fieldnotes/blob/main/ATTRIBUTION.md)
