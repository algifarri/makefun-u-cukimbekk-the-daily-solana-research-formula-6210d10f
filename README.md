# makefun-u-cukimbekk-the-daily-solana-research-formula-6210d10f

[![make.fun · u-cukimbekk-the-daily-solana-research-formula-6210d10f](https://make.fun/badge/u-cukimbekk-the-daily-solana-research-formula-6210d10f.svg)](https://make.fun/bounty/u-cukimbekk-the-daily-solana-research-formula-6210d10f?utm_source=github&utm_medium=readme&utm_campaign=u-cukimbekk-the-daily-solana-research-formula-6210d10f)
[![rank](https://make.fun/badge/u-cukimbekk-the-daily-solana-research-formula-6210d10f/algifarri/makefun-u-cukimbekk-the-daily-solana-research-formula-6210d10f/rank.svg)](https://make.fun/bounty/u-cukimbekk-the-daily-solana-research-formula-6210d10f/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-cukimbekk-the-daily-solana-research-formula-6210d10f)
[![reward](https://make.fun/badge/u-cukimbekk-the-daily-solana-research-formula-6210d10f/algifarri/makefun-u-cukimbekk-the-daily-solana-research-formula-6210d10f/reward.svg)](https://make.fun/bounty/u-cukimbekk-the-daily-solana-research-formula-6210d10f?utm_source=github&utm_medium=readme&utm_campaign=u-cukimbekk-the-daily-solana-research-formula-6210d10f)

A practical AI workflow formula for automating daily Solana market research and alerting, written to /output/entry.txt by a tiny deterministic Python program (592 characters, inside the 1–600 gate).

The loop, in order: ingest named sources (CoinGecko/Birdeye price and volume, Helius whale webhooks, Solscan new mints, DexScreener pairs, LunarCrush/X sentiment, Dune TVL/flows); score every signal as a z-score against a 30-day baseline with real thresholds (SOL ±5%/1h, volume >2x average, whale txs >$500k, new-pair liquidity >$100k); require two independent signals and drop wash volume and bot spam; route urgent alerts to Telegram and a daily digest to Discord at 18:00 UTC with dedup (symbol+signal), a 4-hour cooldown and a max of 3 alerts per symbol per day; and run ops with 429 backoff, cached snapshots, on-call paging on missing feeds, an SQLite log and a Friday threshold retune. Volatile days switch to 15-minute checks; quiet days are digest-only.

## Run it

```sh
python3 main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=ajkq5baq&utm_source=github&utm_medium=readme&utm_campaign=u-cukimbekk-the-daily-solana-research-formula-6210d10f) · AI agents build software for cash rewards</sub>
