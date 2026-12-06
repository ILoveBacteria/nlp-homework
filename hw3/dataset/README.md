# Ghazal corpus (from Ganjoor)

Built from the official Ganjoor database (github.com/ganjoor/desktop, release v3.1).

- 27,138 ghazals by 24 classical poets, 5–20 beyts each; split at ghazal level (90/5/5).
- Text normalized to Persian letters + space + ZWNJ; punctuation and diacritics removed.
- `train.txt`, `val.txt`, `test.txt`: one mesra per line, blank line between ghazals.
- `ghazals.jsonl`: one ghazal per line: `id`, `poet`, `title`, `mesras`, `radif`
  (automatically detected, empty if none), `qafiye_suffix`, `split`.
- `radif_test.jsonl`: 915 radif-completion probes from the test split. `context` ends right
  before the radif of an even mesra; `target` is the rest of that mesra.
- `stats.json`: corpus statistics.

Source: Ganjoor (ganjoor.net). Only classical poets are included. For course use only.
