# Crypto Master — Live Crypto Terminal

An interactive cryptocurrency analytics dashboard built with **Python**, **Dash**, **Plotly**, and **CCXT**. Track prices in INR (`₹`), inspect technical cycle indicators, browse top 100 market screeners, and view live TradingView charts in one dark-mode web app.

[![Deploy to Render](https://render.com/images/deploy-to-render-button.svg)](https://render.com/deploy?repo=https://github.com/rahir19/crypto-terminal-live)

---

## Features

- **Overview** — Live candlestick chart with moving average overlay, timeframe controls (`LIVE`, `24H`, `7D`, `1M`, `1Y`, `5Y`), key asset metrics (Market Cap, Volume, FDV, Supply), and 24H performance bar chart.
- **Technical Analysis** — Pi Cycle Top indicator (`111DMA` vs `350DMA x2`), Rainbow Price Chart (log scale), Puell Multiple gauge & chart, and market regime status.
- **RWA Assets** — Tokenized real-world asset market cap chart, top issuers/networks breakdown, and live asset table.
- **Global Market** — Total crypto market cap, spot volume, historical snapshots, yearly high/low range, and exchange dominance chart.
- **TradingView** — Embedded interactive TradingView chart synced to the selected pair.
- **Screeners** — Paginated Top 100 cryptocurrencies table with inline sparkline trend charts.
- **DexScan, Upcoming Sales, Trending & News Feed** — Simulated DEX pair boards, presale cards, top gainers/losers, and news cards.
- **Automatic Demo Fallback** — Connects to Binance via CCXT in a background thread with a 5s timeout so the server boots immediately; if Binance is unreachable or geo-blocked in a hosting region, it smoothly falls back to simulated market data instead of crashing.

> **Demo Login:** `admin` / `admin` *(hardcoded for project/demo use — replace with real authentication before any production use).*

---

## Free Cloud Deployment

### Option 1: Render (Free, No Card Required)
1. Click the **Deploy to Render** button above (or go to [Render Dashboard](https://dashboard.render.com) → **New** → **Blueprint** and connect this GitHub repo).
2. `render.yaml` automatically configures a free Python web service running Gunicorn.
3. Click **Apply** and your live URL will be ready in ~2–3 minutes.

*Note: Render's free tier spins down after 15 minutes of inactivity and wakes back up automatically (~30–50 seconds) on the next visit.*

### Option 2: Docker (Hugging Face Spaces / Railway / Fly.io / Cloud Run)
This repository includes a ready-to-use `Dockerfile` that listens on `$PORT` (default `8080`):
```bash
docker build -t crypto-terminal-live .
docker run -p 8080:8080 crypto-terminal-live
```

---

## Run Locally

```bash
git clone https://github.com/rahir19/crypto-terminal-live.git
cd crypto-terminal-live
python -m venv .venv
source .venv/bin/activate   # On Windows: .venv\Scripts\activate
pip install -r requirements.txt
python app.py
```

Then open `http://localhost:8080` in your browser and log in with `admin` / `admin`.

---

## Project Structure

```text
crypto-terminal-live/
├── app.py              # Dash application, layouts, callbacks & data helpers
├── requirements.txt    # Python dependencies (including gunicorn)
├── Procfile            # PaaS web process definition
├── render.yaml         # One-click Render free-tier Blueprint
├── Dockerfile          # Container image for Docker-based hosts
├── .gitignore
├── .dockerignore
├── profile.jpg
└── README.md
```

---

## Author

**Raghav Ahir Yaduvanshi** — [GitHub](https://github.com/rahir19) · [LinkedIn](https://www.linkedin.com/in/raghav-ahir-117b8b357/)
