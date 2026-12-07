# TradeEdge Lab

**TradeEdge Lab — Position Sizing, Prop-Firm Drawdown & Strategy Simulator** is a free, mobile-first educational workspace for exploring position size, percentage-based drawdown and randomized strategy outcomes.

**Live demo:** [mmumubashir1-cmd.github.io/tradeedge-lab](https://mmumubashir1-cmd.github.io/tradeedge-lab/)

## Features

- **Multi-market position sizing:** Forex standard, mini and micro lot denominations; crypto and stock units/shares; and indices/gold contracts with a user-supplied contract multiplier.
- **Risk and reward snapshot:** cash-risk budget, rounded-down position size, potential profit and risk-to-reward ratio, with long/short validation.
- **Drawdown survival meter:** estimated consecutive losses to cross simplified 5% daily and 10% account drawdown thresholds.
- **Monte Carlo strategy simulator:** randomized trade sequences, responsive equity curve, ending return, maximum drawdown, theoretical expected value and longest losing streak.
- **Shareable scorecard:** one-click copy of the current simulation summary.
- **Client-side by design:** no account, backend, API key, paywall, pricing tier, external market-data feed or automated execution.

## Run locally

Open `index.html` in a modern browser. The app uses the Tailwind CSS CDN and native browser JavaScript, HTML5 Canvas and Clipboard APIs. An internet connection is needed to load Tailwind from its CDN; the calculations themselves run locally in the page.

## Calculation notes

### Position sizing

The cash-risk budget is:

`account balance × risk percentage ÷ 100`

The stop-distance size is calculated from that budget and the entered cash value per 1.00 price move. Forex uses 100,000 / 10,000 / 1,000 base units per standard / mini / micro lot respectively. Forex sizing assumes the account currency matches the pair's quote currency; there is no FX conversion. Crypto and stock sizes are units/shares. Indices and gold require the user to enter the cash-value multiplier for one contract. Position sizes are rounded down to avoid exceeding the risk budget.

The selected currency changes the display symbol only. It does not convert balances, contract values, or profit and loss between currencies. Confirm instrument specifications and account-currency treatment independently.

### Drawdown estimate

The meter compounds each losing trade against then-current equity and reports the first whole number of losses that crosses the selected threshold. It is a simplified model and does not reproduce any particular firm's rules, daily reset convention, floating loss calculation, fees, slippage or other exceptions.

### Monte Carlo simulation

Each randomized trade risks the selected percentage of then-current equity. A win earns the configured reward-to-risk multiple; a loss loses 1R. The theoretical expected value per trade is calculated as:

`(win probability × reward multiple − loss probability) × initial cash risk`

The chart is one randomized path, not a forecast. Outcomes vary between runs. Fees, slippage, gaps, liquidity and execution constraints are not modeled.

## License

This project is released under the MIT License. See [`LICENSE`](LICENSE).

## Disclaimer

Educational risk-management & mathematical simulation tool only. Not financial advice, brokerage services, or automated trade execution.
