# monte-carlo-portfolio-risk
Monte Carlo simulation in Python to estimate and backtest the risk of a stock, bond and gold portfolio.

# Monte Carlo Portfolio Risk
*Simulating and backtesting the risk of a stock, bond and gold portfolio in Python*

## About this project
This is my first finance project and my first real step into the world of finance. I wanted to learn how investment risk can be measured, and to test my results instead of simply trusting them.

## Key findings
- Among the mixes I tested, 20% stocks, 20% bonds and 60% gold met my risk limit with the highest typical result.
- Compared with stocks only, it had a much lower simulated risk for a somewhat lower typical gain (10 years of data).
- For the stock fund, a bell curve model clearly underestimated how often very bad days occur.

## Research question
How risky is a mix of stocks, bonds and gold, and how much typical gain is given up to lower that risk?

## Data
Ten years of daily prices, downloaded with `yfinance`:

- `EUNL.DE`: MSCI World stocks
- `EUNH.DE`: euro government bonds
- `4GLD.DE`: gold (Xetra-Gold)

## Method
- I simulated 10,000 possible years for an investment of €1,000.
- Each year is built from 12 randomly drawn blocks of 21 consecutive trading days (**block bootstrap**). This keeps some of the short-term patterns, such as turbulent days coming together.
- The portfolio is assumed to be rebalanced daily.
- **Value at Risk (VaR 95%)** is the loss exceeded in only 5% of simulated years.

## Results (all 10 years of data, one-year horizon)

| Portfolio (stocks / bonds / gold) | Typical value after 1 year | VaR 95% |
|---|---|---|
| 100 / 0 / 0 | €1,131 | €156 |
| 20 / 20 / 60 | €1,097 | €58 |

The mix gives up €34 of typical gain and lowers the VaR by €98. The assets had low correlations (0.07 to 0.26), so they often did not move together. Holding fewer stocks also explains part of the lower risk.

## Portfolio selection and backtest
**Rule:** highest typical result with a yearly VaR of at most €100, among the mixes I tested.

Using only the earlier data (until 20 December 2023), this selected 20 / 20 / 60, with a typical result of €1,066 and a VaR of €72.

**Backtest on the later data:** the model predicted that only 5% of months would lose more than about 3.0%. In 36 test months this happened 3 times, compared with 1.8 expected. This is no clear evidence that the model is wrong, but the test period is too short to confirm that it is right.

## Testing the normal distribution assumption
For the stock fund, a simulation based on a normal distribution produced only about a tenth as many very bad days as the real data. Real markets have **fat tails**.

## Limitations
- The results depend on the past, which may not repeat. Gold in particular performed very well in this period.
- The backtest was not fully blind: I had seen results for all 10 years, and chose some candidate mixes, before splitting the data.
- I made my selection rule precise after seeing the training results.
- Only a few mixes were tested, and costs and taxes are ignored.

## What I learned
- Basic technical terms of trading and risk
- How different numbers are connected, for example return, volatility and risk of loss
- Setting priorities: deciding what to maximise and which limit must be met
- Recognising **opportunity cost**: lower risk can mean giving up possible gains

## Next steps
- Backtest over a longer period that includes more market crises
- Test more portfolio mixes, choosing them from the training data only
- Include costs and taxes
