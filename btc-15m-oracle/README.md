# BTC-15M-Oracle

Autonomous BTC 15-minute prediction bot for Polymarket. Clock-synced live trading via `py-clob-client` SDK.

---

## Run It

```bash
pip install -r requirements.txt

export POLY_PRIVATE_KEY="your_key"       # reveal.polymarket.com
export POLY_FUNDER="0xYourAddress"        # your deposit address
export POLY_SIG_TYPE=1                    # 1=email, 2=browser wallet, 0=EOA

python bot.py --bankroll 100
```

That's it. The bot starts trading immediately with a $100 bankroll, placing real orders on Polymarket's BTC 15-minute UP/DOWN markets.

---

## How It Works

The bot is **clock-synced** to 15-minute boundaries. It wakes up 60 seconds before each `:00`, `:15`, `:30`, `:45` mark, runs one analysis+trade cycle, then sleeps.

```
11:59:00 → wake → oracle → strategy → trade    (12:00 boundary)
12:14:00 → wake → oracle → strategy → trade    (12:15 boundary)
12:29:00 → wake → oracle → strategy → trade    (12:30 boundary)
12:44:00 → wake → oracle → strategy → trade    (12:45 boundary)
```

Between entries the bot just polls the clock every 5 seconds — no wasted API calls.

### Each Cycle

1. **Oracle** — BTC price from Binance, CoinGecko, CoinCap. Median consensus. Rejects stale or divergent prices.

2. **Strategy** — 4 weighted signals on 100 historical 15m candles:

   | Signal | Weight | What it does |
   |--------|--------|-------------|
   | Momentum | 30% | N-candle price delta |
   | RSI | 25% | 14-period overbought/oversold |
   | MACD | 25% | 12/26/9 crossover |
   | EMA Cross | 20% | Fast(5)/Slow(15) crossover |

   Outputs UP / DOWN / HOLD with a confidence score. Needs ≥60% to trade.

3. **Risk** — Checks daily trade cap, loss limits, cooldowns, capital.

4. **Market Discovery** — Gamma API scan for active BTC 15-min binary markets.

5. **Execution** — `py-clob-client` places a signed market order (FOK) on Polymarket.

6. **Resolution** — Tracks open positions, records outcomes, updates bankroll.

---

## CLI

```bash
python bot.py --bankroll 500              # Run with $500 bankroll (24/7)
python bot.py --bankroll 100 --cycles 10  # Run 10 entry windows then stop
python bot.py --bankroll 50               # Start small
```

| Flag | Default | Description |
|------|---------|-------------|
| `--bankroll` | 500 | Starting capital in USD |
| `--cycles` | 0 | Max cycles (0 = unlimited) |

Ctrl+C for graceful shutdown — saves final performance and closes cleanly.

---

## Project Structure

```
btc-bot/
├── bot.py                     # Main — clock-synced loop, CLI
├── config/
│   └── settings.py            # All tuning parameters
├── oracles/
│   └── price_feed.py          # Multi-oracle BTC consensus
├── strategies/
│   └── signal_engine.py       # 4-signal weighted strategy
├── core/
│   ├── polymarket_client.py   # py-clob-client SDK, live orders
│   ├── risk_manager.py        # Kelly sizing, loss limits, cooldowns
│   └── trade_logger.py        # JSONL audit trail
├── .env.example               # Wallet config template
├── requirements.txt
├── logs/                      # trades.jsonl, strategy.jsonl, oracle.jsonl
└── data/                      # performance.json
```

---

## Wallet Setup

### Email Login (most common)

1. Log in to [polymarket.com](https://polymarket.com) with email
2. **Deposit > Deposit Address** → `POLY_FUNDER`
3. **Balance > Export Private Key** → `POLY_PRIVATE_KEY`
4. `POLY_SIG_TYPE=1`

### Browser Wallet (MetaMask etc)

1. Connect wallet to Polymarket
2. Export Polygon private key → `POLY_PRIVATE_KEY`
3. Polymarket proxy address → `POLY_FUNDER`
4. `POLY_SIG_TYPE=2`
5. Must set token allowances first (USDC + CTF on Polygon)

### Direct EOA

1. Raw private key → `POLY_PRIVATE_KEY`
2. No funder needed
3. `POLY_SIG_TYPE=0`

---

## Configuration

Everything in `config/settings.py`:

| Param | Default | What |
|-------|---------|------|
| `entry_lead_secs` | 60 | Seconds before boundary to fire |
| `entry_window_secs` | 30 | Tolerance window |
| `confidence_threshold` | 0.60 | Min confidence to trade |
| `order_type` | "market" | "market" (FOK) or "limit" (GTC) |
| `max_trade_size_usd` | $25 | Hard cap per trade |
| `max_daily_trades` | 20 | Daily trade limit |
| `max_daily_loss_pct` | 15% | Stop-loss circuit breaker |
| `max_consecutive_losses` | 5 | Triggers 60min cooldown |
| `kelly_fraction` | 0.25 | Quarter-Kelly position sizing |
| `min_liquidity_usd` | $50 | Skip illiquid markets |

---

## Safety

- **BTC 15-min only** — hardcoded market filter
- **3 oracle consensus** — median price, rejects divergence >1%
- **15% daily loss breaker** — stops trading for the day
- **5-loss cooldown** — 60min pause after consecutive losses
- **Quarter-Kelly sizing** — conservative, $25 max per trade
- **No key = no trades** — won't execute without `POLY_PRIVATE_KEY`
- **Full JSONL audit** — every action logged

---

## Dependencies

```
aiohttp>=3.9.0
py-clob-client>=0.34.0
web3==6.14.0
python-dotenv>=1.0.0
```

---

## Disclaimer

This bot trades real money. Start with a small bankroll. Past performance doesn't guarantee results. Don't trade what you can't lose.
