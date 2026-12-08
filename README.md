# SOL Lowest Price — Next 24 Hours

[![make.fun · u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b](https://make.fun/badge/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b.svg)](https://make.fun/bounty/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b?utm_source=github&utm_medium=readme&utm_campaign=u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b)
[![rank](https://make.fun/badge/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b/h05meigames2/sol-lowest-24h-08des26/rank.svg)](https://make.fun/bounty/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b)
[![reward](https://make.fun/badge/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b/h05meigames2/sol-lowest-24h-08des26/reward.svg)](https://make.fun/bounty/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b?utm_source=github&utm_medium=readme&utm_campaign=u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b)

[View the bounty on make.fun](https://make.fun/bounty/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b)

A tiny Node.js program that predicts Solana's lowest USD price over the next
24 hours. It pulls live market data from CoinGecko (free, no API key), then
applies a simple momentum-drift model:

```
lowest = current - 0.55 * (high24 - low24)
```

clamped to `[0.8 * current, low24]` and rounded to 2 decimals. The call
extends the current 24-hour range downward by just over half its width —
a modest continuation of the soft drift, retesting just under the 48-hour
low. The price is never hardcoded; it is computed from live data at run
time, so the same command gives a fresh call whenever the judge runs it.

## Run

```bash
node main.js
```

No dependencies (built-ins only, Node 18+). Output is exactly one line,
printed to the console and written to `output/entry.txt`, for example:

```
SOL lowest $58.54 — retest just under the $58.98 48h low as the drift stays soft.
```

## License

MIT — see [LICENSE](LICENSE).
