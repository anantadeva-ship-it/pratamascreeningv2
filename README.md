# PRATAMA SCREENING

Static market screener for GitHub Pages. No Python server, build tools, or TradingView dependency. Files in this folder can be uploaded directly to the root of a GitHub repository.

## Publish on GitHub Pages

1. Create a GitHub repository, for example `pratama-screening`.
2. Upload `index.html`, `styles.css`, `app.js`, `pratama-logo-icon.png` and `pratama-screening-logo.png`, and this README to the repository root.
3. Open **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/(root)`, then save.
4. Open the Pages URL GitHub shows after deployment.
5. In the site, click **Data & API**, enter a Twelve Data API key, then choose **Simpan & sambungkan**.

Crypto uses Binance's public market data endpoints and does not need a key. Stocks and XAU/USD use Twelve Data. The key is saved only in the browser's local storage and is not embedded in these files. Anyone using a public deployment must enter their own API key. Never commit a personal key into this repository.

## Markets and timeframes

- Indonesia stocks: BBCA, BBRI, BMRI, TLKM, ASII, ANTM, GOTO, BREN · D1.
- US stocks: AAPL, MSFT, NVDA, AMZN, GOOGL, META, TSLA, AMD · D1.
- China: Shanghai (XSHG) and Shenzhen (XSHE) · D1; choose an exchange or view both.
- Singapore: SGX (XSES) · D1.
- South Korea: KRX (XKRX) and KOSDAQ (XKOS) · D1.
- Malaysia: Bursa Malaysia (XKLS) · D1.
- India: NSE (XNSE) and BSE (XBOM) · D1; choose an exchange or view both.
- Australia: ASX (XASX) · D1.
- Crypto: BTC, ETH, BNB, SOL, XRP against USDT · M15.
- XAU/USD: M5 only, for the requested scalping workflow.

International starter symbols are examples for lookup, not a promise that each ticker is entitled on a given account. For international stocks, use the exchange selector and type at least two characters in the search field; matches come from Twelve Data `/symbol_search` and are filtered to the selected exchange. Choose a result to add it to that market's list. `/stocks` and `/symbol_search` can show reference symbols even when price data for that exchange is outside the account plan.

The screener calculates EMA 9/21, RSI 14, and ATR 14 from returned candles. Click an instrument row to select it in the built-in canvas candlestick chart. The chart overlays EMA 9/21 and the active entry, stop, and TP1/TP2/TP3 levels. Live ticks update the active candle; new M5/M15 candles are created at interval boundaries. WebSocket connections retry after disconnect. Auto update is enabled by default: if an individual symbol receives no stream tick for 45 seconds, the site refreshes one stale symbol's latest price through the provider API at most once every 30 seconds, rotating through the current market list. This is a fallback; the provider's entitlement and delay still determine how current the returned price is. On phones, the market switcher stays at the bottom for thumb access, the screener uses readable asset cards instead of a wide table, and tapping an asset opens its chart and signal plan. All desktop screener fields remain available in those cards. No charting library or TradingView component is used.

When EMA/RSI conditions produce BUY or SELL, the entry reference is the latest feed price. The indicative stop is 1.5 × ATR(14) from entry. TP1, TP2, and TP3 are set at 1R, 2R, and 3R respectively, where 1R is the entry-to-stop distance. The signal panel explains the EMA/RSI condition, the ATR stop distance, and the mathematical target levels. These targets are not verified support/resistance zones. WAIT shows no trade levels. ATR is a volatility measure derived from true range, which includes high/low and the previous close. These are example rule-based levels, not personalized trade instructions. See [True Range formula](https://chartschool.stockcharts.com/table-of-contents/technical-indicators-and-overlays/technical-indicators/true-range).

The fundamental context panel lists asset-specific factors to check (such as USD and yields for gold, or issuer results for stocks). The site does not currently fetch live news, earnings, or macro calendars, so fundamental catalysts are explicitly unverified and must not be treated as confirmation. Price, chart, and signal rows remain empty when a provider cannot return data; the page never substitutes generated/demo prices.

For streaming markets, the REST fallback checks only one stale instrument every 30 seconds. International equities use REST candles and price fallback only, with a visible EOD/delay label; they are not represented as real-time. Twelve Data credits, exchange entitlements, and symbol availability vary by endpoint and plan. Keep the watchlist small on low-credit plans and check `/api_usage` or the Twelve Data dashboard if requests fail.

## Real-time and licensing notes

Real-time availability depends on the provider, account plan, symbol, exchange, and data permissions. Twelve Data's current exchange listings mark Shanghai, Shenzhen, Korea, NSE/BSE, and Indonesia as EOD, and ASX as 20-minute delayed with an ASX data add-on. Singapore and Bursa Malaysia also require higher-tier exchange access. These new international markets therefore use D1 REST candles and are labeled EOD/delayed; the app does not claim that they are real-time. Twelve Data's current individual plan page lists real-time US equities on Basic, global EOD equities on Grow, delayed AU data on Pro, and the Basic plan as personal/internal use. Public display on a website may need a business plan and exchange redistribution licenses. Confirm account and licensing terms before publishing market data. Public IDX display also has licensing restrictions; this site does not claim public IDX real-time data.

Binance crypto streaming is real-time exchange data for those Binance spot pairs, not a consolidated price across all crypto exchanges. XAU/USD is the provider's gold spot quote and may differ from a broker's CFD quote. Real-time updates require an active WebSocket subscription and available provider quota/entitlements. A static GitHub Pages site cannot keep provider API credentials secret from the browser user; the key is stored locally per browser, not included in the public site files. For production public use, route requests through a server you control and apply the correct market-data licenses.

Sinyal bersifat informasional, bukan rekomendasi atau jaminan hasil trading. Perhatikan spread, slippage, jam perdagangan, lisensi data, dan risiko.
