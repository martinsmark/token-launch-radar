# Token Launch Radar

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/martinsmark/token-launch-radar/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/martinsmark/token-launch-radar/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

A static, offline token launch radar for the Make.fun bounty. The Node 22 entry reads the sealed protocol snapshot, ranks pre-token protocols by an explicit implied-value model, and produces a filterable dashboard with detail views and derived farm plans.

Run it locally:

```sh
MAKEFUN_OUTPUT_DIR=out node main.ts --input ../input/snapshot.json
```

The generated dashboard is available in `out/dashboard/`.

## Implementation notes

- TVL, seven-day growth and protocol age feed the implied-value model.
- The watchlist is always covered before the early-radar extension is added.
- The dashboard keeps live-token protocols outside the pre-token ranking.
- Search and category filters operate entirely in the browser.
- Protocol detail includes the model inputs and a concrete farm sequence.
- The entry writes only static data and copies no network resources.
- Output validation rejects undersized boards and incomplete screenshot sets.

## Validation

- Run the entry with the supplied sealed snapshot.
- Verify that it produces a 200-row ranked board.
- Confirm that all 40 watchlist protocols are covered.
- Open the generated dashboard without network access.
- Check board sorting and protocol detail navigation.
