# llmbox catalog

The model catalog that llmbox reads: the open models their makers released, the files that run them, and a quality
estimate per use (coding, general) with its interval and the scores it rests on.

- `catalog.json`: the catalog.
- `catalog.sig`: its Ed25519 signature. llmbox checks it before it uses a catalog, and keeps the last one that passed.
- `rejected.json`: the uploads left out, each with the reason.
- `backtest.json`: how well the quality scale predicts scores it was not given.
- `diff.md`: what changed since the previous day.

Public key: `bc22927920d9d84766c787ece40d124f53988dded963834494b034e9f4da08a2`

A job rebuilds it every day from Hugging Face, Epoch AI, LMArena, BFCL and the scores the makers publish. A day whose
changes are too large to publish unread waits here as a pull request (branch `held/<day>`) until someone reviews it.
