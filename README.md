# JARVIS — Market Intelligence Prototype

JARVIS is a voice-enabled market research and trading-strategy learning workspace built inside Super Duper Robot.

## Current prototype (v0.1)

- Futuristic + professional dark dashboard.
- Overview for Forex, Crypto, Stocks and Commodities.
- Browser voice input where supported (Web Speech API).
- Spoken responses using an available English browser voice, preferring voices with feminine-sounding names where available.
- Strategy library saved locally in the current browser.
- News + market note comparison workspace.
- Learning journal with text export.
- Responsive desktop and mobile layout.

## Run it

Open `index.html` in a modern browser. For microphone access, deploy the site over HTTPS or run it on localhost. If voice recognition is unavailable, use the chat text box.

## Important prototype limits

This version is a front-end demonstration. It does **not** connect to an AI model, real-time market-data provider, financial-news API, database server, or broker. Sample market values are illustrative, not live prices. The news/market lab compares text notes and does not verify sources or infer causation. Strategies and journal entries are stored in browser local storage on that device.

It does not place trades, execute orders, handle deposits, or provide personalised financial recommendations. Keep all use educational and simulation-only.

## Development blueprint

1. **Secure backend:** Python + FastAPI, server-side configuration, input validation and rate limits.
2. **AI conversation:** connect a language model through a server endpoint; add tool calling for reading saved strategies and analysing supplied research.
3. **Voice upgrade:** connect a realtime speech service using short-lived, server-issued credentials; never expose permanent API keys in browser code.
4. **Data integrations:** select reputable market-data and news providers, document licensing, timestamps, delays and coverage for all four asset classes.
5. **Research engine:** normalize timestamps, compare events with market data, cite original sources, label uncertainty and avoid claiming causation from correlation.
6. **Strategy evaluation:** backtesting with fees, spread, slippage, out-of-sample testing and a paper-trading simulator. Avoid overfitting and show drawdowns as well as returns.
7. **Persistence and security:** PostgreSQL, authentication, encrypted secrets, audit logs, backups and privacy controls.
8. **Quality assurance:** automated tests, stale-data checks, source validation, accessibility and mobile testing.

## Suggested stack for later milestones

- Frontend: Next.js / React
- Backend: Python / FastAPI
- Database: PostgreSQL
- Voice: browser speech for prototype; realtime voice API via backend for production
- Charts: TradingView Lightweight Charts
- Hosting: HTTPS-enabled hosting with server-side secrets

## Safety principles

- Start with read-only analysis and paper trading.
- Never treat model output as a guaranteed prediction.
- Show data source, timestamp, market session and whether data is delayed.
- Require human review; do not enable autonomous real-money execution in this learning project.
