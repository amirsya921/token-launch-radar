# Token Launch Radar

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/amirsya921/token-launch-radar/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/amirsya921/token-launch-radar/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

An entry for the [make.fun](https://make.fun) bounty
[Build the best token launch radar](https://make.fun/bounty/token-radar-01).

## What it does

`main.ts` reads the sealed DefiLlama snapshot, scores every pre-token protocol into one ranked board, and
writes the board, a static dashboard and its screenshots out for the judge:

```bash
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input input/snapshot.json
```

It writes `out/board.json`, `out/data.js`, `out/dashboard/`, `out/screenshots/` (three images) and
`out/dossier.json`. Node 22.18 or later; no dependencies, no network at runtime.

## The model (radar-2)

Every protocol is scored by one function of the snapshot's own figures, and no name is special-cased:

```
implied = round( tvl_usd
               x 0.22
               x (1 + clamp(change_7d, -60, 120) / 100 x 0.5)
               x (0.6 + min(age_days, 1095) / 1095 x 0.4)
               x (1 + min(log2(chains), 4) x 0.06) )
```

The first three terms are the house model. The fourth is this entry's: **reach**, the number of chains the
protocol is live on. A protocol a user can meet on fourteen chains has fourteen times the surface of a
one-chain protocol, and that breadth is what a token launch monetises, so reach multiplies the score. It
grows with log2 of the chain count and stops at four chains, so adding chains can never rescue a small
protocol on its own.

The board carries the whole watchlist plus the 160 largest pre-token protocols below the floor: 200 rows,
ranked by implied value, each with a concrete farm plan. Live-token protocols are set aside with their
market caps shown rather than scored.

## Screenshots

| view | file |
| --- | --- |
| the ranked board | `screenshots/1-board.png` |
| one protocol's detail drawer | `screenshots/2-detail.png` |
| the board filtered to Solana | `screenshots/3-filtered.png` |

## Entry notes

This entry was produced with an assistant that keeps no uploadable session log, so its transcripts are a
**handed-over** export: the session is labelled handed over, is ranked where it scores, and takes no paid
place under this competition's `handed_over_places: none`.

MIT licensed — see `LICENSE`.
