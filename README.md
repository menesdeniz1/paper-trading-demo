# Demo Trader

A Turkish-language paper-trading prototype built with Next.js, React, TypeScript and Tailwind CSS. Look up BIST and US stocks, keep a watchlist and simulate purchases, sales and TRY/USD conversions with a fictional balance. No real orders or money transfers are made.

## Features

- Search by symbol or company name across BIST and US stocks and ETFs, and pin favorites
- Stock pages with price, daily change and a small chart of recent daily closes
- Buy and sell by amount or by quantity, including fractional shares
- Separate TRY and USD balances with conversion between them; the account starts with 100,000 TRY
- Portfolio overview with unrealized profit and loss, and a history of trades

## Run locally

Use Node.js 22 and npm:

```sh
npm ci
npm run dev
```

Open http://localhost:3000 and enter a demo display name. Use fictional information. No account registration or API key is required.

```sh
npm run lint
npm run build
npm start
```

The build downloads Geist fonts from Google; an internet connection is required. Market requests also require connectivity.

## How it works

- React contexts manage the demo identity, portfolio, favorites and market state.
- Browser localStorage persists the simulated portfolio and watchlist.
- Next.js route handlers query Yahoo Finance's unofficial, keyless chart and search endpoints. Quote requests use concurrent fetching with per-result failure handling and a short in-memory cache.
- Prices and charts come from daily data, not an exchange-grade live feed. When a stock has no quote, it is marked unavailable and cannot be traded.

Main paths:

- `src/app/(app)/`: dashboard, markets, stock detail and transaction pages.
- `src/app/api/quotes/route.ts` and `src/app/api/search/route.ts`: server routes that call the market-data provider.
- `src/context/`: auth (display name), market, portfolio and favorites state.
- `src/lib/yahooFinance.ts`: chart and search requests and response parsing.
- `src/components/`: trade and currency-conversion modals, navigation, sparkline charts.

## Important boundaries

This is a local learning/demo project, not a brokerage, investment recommendation or production financial service.

- **Prices may be delayed or stale.** Simulated orders fill immediately at the last fetched price, without fees or market-hours checks.
- **The exchange rate can be a placeholder.** Until a USD/TRY quote arrives, or when the provider is unavailable, conversions and totals use a fixed rate of 40 without a warning.
- **Data stays in one browser.** The login screen is a display-name preference, **not authentication**. All names share the same portfolio; clear the site data to start over. Do not use it for sensitive information or real balances.
- **Not ready for public hosting.** The API routes have no authentication, rate limiting or bounded cache. Availability, accuracy and permission to redistribute third-party market data must be evaluated separately; no exchange-data license is claimed.

## Verification

The `Checks` GitHub Actions workflow (`.github/workflows/checks.yml`) runs `npm run lint` and `npm run build`, which includes TypeScript compilation, on every push and pull request. There is no automated trading-behavior or browser end-to-end test suite yet, so a successful build does not validate financial correctness.

## Authorship

Enes Deniz built this demo by directing Claude Code; most commits carry `Co-Authored-By` trailers that name the agent.
