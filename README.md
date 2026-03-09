# Probability Edge Scanner

Python application for detecting mispriced contracts in prediction markets. Scans order books and market probabilities to surface trades where bid-ask spreads or probability sums deviate from fair value.

## What It Does

Two opportunity types are supported:

**Probability arbitrage** – When the combined YES and NO prices exceed or fall short of 100%, creating a theoretical edge. The scanner ranks these by implied profit per day until expiration.

**Cross-book spreads** – Cases where a bid is above the ask, allowing a buy-low sell-high sequence. These are evaluated for net profit after fees before being reported.

## Requirements

- Python 3.8 or newer  
- Kalshi API credentials  
- pip  

## Installation

Clone or download the repository and install dependencies:

```bash
pip install -r requirements.txt
```

Copy the example environment file and add your credentials:

```bash
cp .env.example .env
```

Edit `.env` with your API key and secret:

```
KALSHI_API_KEY=your_api_key_id_here
KALSHI_API_SECRET=your_private_key_here
KALSHI_API_BASE_URL=https://api.elections.kalshi.com/trade-api/v2
MIN_PROFIT_PER_DAY=0.1
MAX_POSITION_SIZE=1000
```

Use the API Key ID for `KALSHI_API_KEY` and the Private Key for `KALSHI_API_SECRET`.

## Running the Scanner

One-time scan (both opportunity types):

```bash
python bot.py
```

Show all opportunities instead of top 10:

```bash
python bot.py --all
```

Scan more markets:

```bash
python bot.py --limit 500
```

Continuous mode (repeats every 5 minutes):

```bash
python bot.py --continuous
```

Custom interval in seconds:

```bash
python bot.py --continuous --interval 60
```

Automatic trade execution (use with caution):

```bash
python bot.py --auto-execute
```

Scan only immediate trades or only arbitrage:

```bash
python bot.py --trades-only
python bot.py --arbitrage-only
```

## Command Reference

| Option | Description |
|--------|-------------|
| `--continuous` | Run in continuous scanning mode |
| `--interval N` | Interval between scans in seconds (default: 300) |
| `--limit N` | Max markets to scan (default: 100) |
| `--all` | Show every opportunity, not just top 10 |
| `--auto-execute` | Execute trades automatically |
| `--trades-only` | Scan only immediate trade opportunities |
| `--arbitrage-only` | Scan only arbitrage opportunities |
| `--min-liquidity N` | Minimum liquidity in cents (default: 10000) |
| `--max-scans N` | Max scans in continuous mode |

## Project Structure

| Module | Purpose |
|--------|---------|
| `bot.py` | Entry point and orchestration |
| `kalshi_client.py` | Kalshi API access, rate limiting, retries |
| `arbitrage_analyzer.py` | Probability-based arbitrage detection |
| `trade_executor.py` | Order book analysis and execution |
| `fee_calculator.py` | Fee estimation and net profit calculation |

## Fee Assumptions

Fee estimates follow Kalshi-style pricing: higher percentage near mid prices, lower near extremes. Maker orders are assumed to receive a fee discount. Check the official fee schedule for exact figures.

## Configuration Options

- `MIN_PROFIT_PER_DAY` – Minimum daily profit for arbitrage (default: 0.10)
- `MAX_POSITION_SIZE` – Max contracts per trade (default: 1000)
- `MIN_PROFIT_CENTS` – Min profit in cents for immediate trades (default: 2)

The scanner uses actual fee logic to decide profitability; any positive net profit after fees is eligible.

## Risks and Limitations

- Requires valid API credentials and adequate liquidity
- Market conditions change quickly; opportunities may vanish
- Auto-execution places real trades; test with small size first
- Default order type is limit; market orders may fill at worse prices

## Disclaimer

For educational use only. Trading involves risk. No guarantee of profitability. Comply with Kalshi terms of service and use at your own risk.

## License

MIT – see LICENSE file.

---

**Do not run this project.** This software is provided for reference and educational purposes only. Use of this code for actual trading or automated execution is discouraged and done entirely at your own risk.
