# Which Signals Actually Survive? Testing Equity Signals on the S&P 500

## Question
Of several well known stock picking signals (reversal, momentum, low volatility, and low beta), which ones really do predict which S&P 500 stocks will beat others after accounting for multiple testing, market exposure and trading costs?

## Data
- Our data consists of around 500 current S&P 500 stocks, with daily adjusted prices from 2015-2024 from Yahoo Finance. In this, we kept every ticker with any data (496 out of 503) and stocks were entered in the ranking once they traded enough for sufficient historical data to become available. 
- We split our data into the training data: 2015-2022 and testing data: 2023-2024.
- Note that there is survivorship-bias since at present time, this data only consists of today's S&P 500 which may bias results.

## Method
- Signals: 5 day reversal, 12 month to 1 month momentum, 21 day low volatility, 63 day low beta (against an equally weighted market proxy (since S&P 500 itself was not tracked in this dataset for beta))
- IC: daily Spearman rank correlation with next-day returns, with mean, std, and t-stat
- Multiple testing: Bonferroni and Benjamini-Hochberg at alpha = 0.05
- Portfolios: daily long top 20%, short bottom 20% with equal weights. Annualized return, volatility, Sharpe, Sharpe SE, max drawdown.
- Market exposure: each portfolio's beta to the market proxy we mentioned earlier
- Costs: turnover * 5 bps (0.0005). Note this is an estimated cost number
- Lookback windows for each signal were chosen in advance rather than finely tuned
- Holdout: everything rerun once on 2023–2024

## Results
- Development ICs: reversal t = 2.23, momentum 1.85, vol 0.68, beta 0.49. None survived multiple testing correction of BH and Bonferroni in both training and testing.
- Portfolio betas: −0.88 to +0.29, so our dollar-neutral strategy was not actually market-neutral.
- Turnover: reversal had the highest of 1.37 per day with a Sharpe ratio going from 0.51 to -0.41 after trading costs, further emphasizing the importance of tracking trading costs. None was profitable after costs in development.
- Holdout: reversal and momentum ICs stayed positive. Momentum was the only strategy positive after costs (Sharpe 0.31, SE 0.71).

![Cumulative long/short returns, development period](cumulative_returns.png)

## Conclusion
Throughout this project, I looked at 4 classic equity signals on roughly 500 S&P 500 stocks from 2015-2024 period. Reversal and momentum both had small positive ICs in both the training and testing data, whereas low volatility and low beta were negative during the testing dataset. However, no signal survived multiple testing correction and none were reliably profitable after the transaction costs for our strategy (which was selecting the top 20% stocks to buy and bottom 20% stocks to sell). The only case where we did have profitable returns was with the momentum strategy on the testing period, and with a Sharpe ratio SE of .709, for a 95% CI, we cannot distinguish that number from noise. Reversal traded too frequently to sustain a profit over a period of time in both our training and testing data. Ultimately, I learned that even though some signals look promising individually, accounting for multiple testing, trading costs and market exposure can significantly alter the results. As a result, these are not signals that I would trade on, and instead I would conduct further investigation to see if alternative equity signals yield strong results across the board.

## Limitations
- Survivorship bias (current S&P list)
- Equal-weighted market proxy, not the real index
- No sector neutralization (sometimes movements come from sectors rather than individual stocks)
- No beta neutralization (our strategy was dollar-neutral, not beta-neutral)
- Daily rebalancing of slow signals inflates their costs
- Short test period of 2 years

## How to run
Uncomment and run the download cells and run the entire notebook.

## Gregory Zhang's Note
I want to take the time to note that this project was purely exploratory for me to learn more about the application of statistics within financial markets. As I continue to learn more, I will try to further fine tune this project by altering lookback windows for each strategy (and re-running multiple testing correction of all variants together), implementing beta-neutral sizing (to roughly negate market exposure to isolate stock-picking), and using point-in-time data to remove survivorship bias from our signals. 