# AutoTrader 2.0

A 24/7 personal trading desk for Windows. One dark, terminal-style window for live markets, research, risk control and automated execution, backed by an engine that keeps running after you close the window.

> **Status:** version 2.0.0. It starts in **demo mode** (a simulated broker on real market data). Live orders are locked by default.

> **Not financial advice.** Personal research software, provided as is. Trading can lose money, and backtests and model scores do not guarantee future results. Use a paper account first.

## Contents

[Capabilities](#capabilities) · [How it works](#how-it-works) · [Safety](#safety) · [Install](#install) · [Updates](#updates) · [Data and privacy](#data-and-privacy) · [In development](#in-development) · [Licence](#licence)

## Capabilities

### Trading and execution
- **Brokers:** Interactive Brokers (through IB Gateway), Alpaca (US stocks and 24/7 crypto, paper or live), and a built-in simulator.
- **Automated rebalancing** on a schedule, volatility-scaled to a target risk level, with a no-trade buffer to limit turnover.
- **Follow-the-sun sessions:** New York, London, Frankfurt, Paris, India, Singapore, Hong Kong and Tokyo, each with its own sleeve and after-close review.
- **Event trader:** acts only on high-scoring news confirmed by at least two sources, with spread, earnings and borrow checks, position caps, and an exit once the expected edge has decayed.
- **Execution algorithms:** pegged, adaptive and collared limit orders, plus an optional low-latency Rust gateway.

### Research and models
- **Feature Hunter:** turns a keyword into testable ideas. Each feature runs in a separate process and must pass a causality check against look-ahead.
- **Feature Lab:** Ridge, ElasticNet and Bayesian-optimised models, ranked per market regime (hidden Markov and jump models).
- **Overfitting controls:** Benjamini–Hochberg correction, deflated Sharpe ratio, purged splits, and train / validation / test separation.
- **Backtester:** next-open fills, commissions, slippage and market impact, run-all ensembles, and isolated runs for generated strategies.
- **Built-in strategies:** trend, cross-sectional momentum, short-term reversal, low beta, volatility-managed, optimised portfolio, and following disclosed congressional trades.
- **Paper reader:** finds quantitative-finance papers, screens them for quality, and can turn them into testable strategies using the Claude API.
- **Portfolio optimiser**, multi-day forecasts, and forward price-range charts with value at risk.

### Market intelligence
- **News and sentiment** from financial RSS feeds, GDELT and per-ticker headlines, scored by polarity and impact, with a ticker and theme influence web that filters by exchange.
- **Order book:** L3 depth with automatic fallback to L2 and L1, order-flow imbalance, VPIN, Kyle's lambda and iceberg detection.
- **Herding model:** Hawkes-process view of order clustering, used as an execution shield.
- **Volatility:** arbitrage-checked volatility surface and local volatility, with a circuit breaker against the quoted VIX.
- **Macro pages:** Fed and rates (transcripts and prediction markets), gold drivers, and commodities.
- **Congress trades:** disclosure scans and profit-and-loss leaderboards.

### Dashboard
- Tabs that can be dragged, split up to four ways, or popped out to other monitors, with layouts remembered.
- Exchange selector, command bar, news alerts with mute and snooze, and phone or chat notifications.
- **Claude Co-Pilot:** a read-only assistant that explains trades, risk and regimes. It cannot trade or change settings.

### Reliability
- A supervisor checks engine health every 10 seconds and restarts it when needed.
- Point-in-time data lake: new data replaces the old only after every check passes.
- Maintenance log, rotating logs, nightly housekeeping and heartbeat alerts.

## How it works

```
 Desktop window ──── http / websocket ────┐   can be closed at any time
 Supervisor ──── health check, restart ───┤
                                          ▼
 ENGINE (Python, FastAPI, localhost only)
   data lake ─► features ─► models by regime ─► sizing ─► risk checks ─► broker
   news · order book · volatility · macro ─────┘
                                          ▼
           Simulator   |   Interactive Brokers   |   Alpaca
```

## Safety

- **Live orders are off** until you enable them yourself.
- **Kill switch:** halts trading, cancels every order and liquidates positions.
- **Position stops** at 5% (halve) and 10% (close) by default, tightened for volatility.
- **Limits** on names, weight, gross exposure, beta, order size and account drawdown.
- **Sealed safeguards:** risk settings and risk code are hashed. If they change unexpectedly, new entries are blocked while exits still work.
- **Pre-flight check** before the open. If it fails, that day's rebalance is skipped.

## Install

**Needs:** Windows 10 or 11 and an internet connection. Python is bundled with the installer. IB Gateway or an Alpaca account is needed only for a real broker.

1. Run `AutoTrader-2.0-Setup.exe`. The installer is not hosted in this repository yet.
2. Open **AutoTrader 2.0** from the desktop. It starts in demo mode.
3. Optional: add a broker or API keys in **Settings**, and start with a paper account.

To stop the engine, use **Start menu › AutoTrader 2.0 › Stop**. If it gets stuck, use **Repair**.

## Updates

The app can check a GitHub repository for releases under **Settings › Updates**. An update is a `desk_update-<version>.zip` attached to a release. The app:

1. verifies the package's SHA-256 checksum and every file inside it;
2. refuses to start while orders are working;
3. restarts into the new version, and restores the previous one if it is not healthy within two minutes.

Settings, research data and layouts are kept. No releases have been published here yet.

## Data and privacy

- The engine listens on `127.0.0.1` only, so it is not reachable from other computers.
- Broker logins and API keys are encrypted for your Windows user (DPAPI) and kept out of the plain-text config.
- **Never commit** `config.json`, `vault.bin`, `research.db` or log files to this repository.

## In development

Not part of 2.0.0:

- **Causal Engine:** a temporal graph network that traces likely chains of market moves up to six steps, with jump-diffusion price cones and a directional signal.
- **Startup auto-updater:** checks this repository when the app opens, prompts, then installs the newest release.
- **Maintenance scheduler:** recurring jobs that verify system health and keep the app stable.
- **Automated error log monitoring:** scans the logs to flag and summarise exceptions and API timeouts.
- **LLM continuity (`README_forLLMs.txt`):** a maintenance guide, hardened against prompt injection, so future AI assistants can safely maintain the project if session history is lost.

## Licence

[CC0 1.0 Universal](LICENSE)
