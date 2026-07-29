## PrimeTradeAI Logical Trade Analytics Report

# 1. Problem Statement

The objective of this analysis was to understand the characteristics of logical trades executed on Hyperliquid, identify recurring trade archetypes, detect unusual trading behavior, and evaluate whether trade characteristics can be used to predict trade profitability.

# 2. Data Understanding

The original dataset contained approximately 217,000 trade executions. Since a single logical trade can consist of multiple executions (partial fills), I first reconstructed logical trades by aggregating executions using the Order ID.

This reduced the dataset to approximately:

- 50,000 logical trades
- Each logical trade represents one complete trading decision rather than individual execution events.

# 3. Feature Engineering

For each logical trade I computed:

- Net PnL
- Total trading fee
- Total tokens traded
- Average execution price
- Average start position
- Average USD trade size
- Dominant trading direction
- Dominant side
- Dominant traded coin
- Earliest execution timestamp

These features summarize the overall characteristics of each logical trade.

# 4. Logical Trade Segmentation

I applied HDBSCAN to identify natural groups of logical trades.

After tuning:

- 35 meaningful trade clusters
- Noise trades identified separately

Rather than assuming predefined categories, HDBSCAN discovered recurring order archetypes directly from the data.

Examples include:

- Large high-value orders
- Small frequent orders
- High-fee orders
- Orders with consistently positive profitability
- Orders with volatile outcomes

# 5. Anomaly Detection

Isolation Forest was applied to identify unusual logical trades.

Unlike clustering, anomaly detection focuses on identifying trades that deviate significantly from normal trading behavior.

I further categorized anomalies into:

- Positive PnL anomalies
- Negative PnL anomalies

This helped distinguish unusually successful trades from unusually unsuccessful ones.

# 6. Predictive Modeling

I evaluated three regression models:

- Linear Regression
- LightGBM
- CatBoost

using TimeSeriesSplit cross-validation.

Average performance:

Linear Regression ≈ 0
LightGBM negative R²
CatBoost ≈ 0.07 R²

Although the R² is modest, trade-level PnL is inherently noisy, and CatBoost consistently outperformed the linear baseline, indicating that nonlinear relationships exist within the trade characteristics.

# 7. Model Interpretation

SHAP analysis was performed on the CatBoost model to explain which trade-level features most influenced predicted PnL.
This improves model interpretability by explaining predictions rather than treating the model as a black box.

# 8. Business Insights

The analysis revealed that:


Individual Trade Analysis:
- Logical trades naturally form distinct behavioral groups.
- Not all unusual trades are unprofitable; some anomalies correspond to exceptionally profitable trades.
- Nonlinear machine learning models capture trade behavior more effectively than linear regression.
- Trade characteristics provide predictive information about profitability, although prediction remains difficult because market movements introduce significant uncertainty.

Logical Trade Analysis:
- logical trade is calulated by aggregating account and order id to create unique meaningful trades.
- It classifies data into 35 archetypes.
    1. There are `8440/500567` logical trades are detected as local anomalies. Most of them are coin = `HYPE`, Direction = `Open Long`, Side = `BUY`.
        - Positive PnL = `2594/8448`
        - Neutral PnL = `4888/8440`
        - Negative PnL = `958/84440`
    - `Average Size Tokens`< `Average Size USD` ratio is `~1`.
    - `Min Close PnL`<<`Average PnL`<< `Max Close PnL`. Average PnL is positive.
    - `Average Start Position` to `Average Execution price` is `~-2` a mild gap exists.

    2. 142 logical trades Coin = `HYPE`, Direction = `Open Short`, Side = `SELL` 
    - `Average Size Tokens`>> `Average Size USD`  ratio is `~5`.
    - `Min Close PnL`<<`Average PnL`< `Max Close PnL`.
    - Nearly 50% of trades are anomalies in which Positive PnL is 33% of all anomalies , 61% have Positive PnL due to anomalies and 1/15 trades have negative PnL.
    - Positive PnL to Negative PnL ratio is 4. Average PnL is negative that means negative PnL have higher values.
    - `Average Start Position` to `Average Execution price` is `~-10` a huge gap exists.

    3. 257 logical trades Coin = `@107`, Direction = `Sell`, Side = `SELL` .
    - Although ratio of positive pnl to negative pnl is ~2.5, still the average pnl is negative, showing negative pnl have higher magnitude.
    -`Average Size Tokens`<<<`Average Size USD`  ratio is `~1/20`.
    -`Average Start Position` to `Average Execution price` is `~-3185/22` a huge gap exists.

    4. 1296 logical trades Coin = `ETH`, Direction = `Open Long`, Side = `BUY` 
    - `Average Size Tokens`<< `Average Size USD`  ratio is `~5`.
    - `Min Close PnL`<<`Average PnL`<<`Max Close PnL`. Max to min ratio is `~2`.
    - Average Pnl is much smaller in magnitude than both showing moderate impact of positive PnL.
    - Nearly 25% of trades are  Positive PnL , two anomalies are found and both of them  of them are postive PnL.
    - Positive PnL to Negative PnL ratio is 389/72. Comparatively large number of trades return Positive PnL and almost 30 percent of trades return neutral. pnl
    - `Average Start Position` to `Average Execution price` is `~-2` a mild gap exists.

    5. 103 logical trades Coin = `@107`, Direction = `Sell`, Side = `SELL` .
    -102 out of 103 trades were anomalies.Most of them return positive pnl or neutral pnl , nearly equal. 9 trades return negative pnl and all of them were anomalies.
    - `Min Close PnL`<`Average PnL`<<< `Max Close PnL`. min to max ratio is 500/3 huge gap exists.
    - `Average Size Tokens`<<< `Average Size USD`  ratio is `~40`.
    - `Average Start Position` to `Average Execution price` is `~1` nearly same.

    6.  491 logical trades Coin = `HYPE`, Direction = `Buy`, Side = `SELL` .
    - Nearly 6% trades return negative pnl while positive pnl and neutral pnl trades were equal.
    - `Average Size Tokens`<< `Average Size USD`  ratio is `~17`.
    - `Min Close PnL`<<`Average PnL`<<`Max Close PnL`. Max to min ratio is `~1`.  
    - Average Pnl is much smaller in magnitude than both showing huge impact of negative PnL.
    - `Average Start Position` to `Average Execution price` is `~3` a mild gap exists.

    7. 2244 logical trades Coin = `HYPE`, Direction = `Open Short`, Side = `BUY` .
    - Nearly 63% trades return neutral pnl while 28% positive pnl and 7% negative pnl trades.
    - `Average Size Tokens`> `Average Size USD`  ratio is `~1.5`.
    - `Min Close PnL`<<`Average PnL`<<<`Max Close PnL`. Max to min ratio is `~10`.
    - Average Pnl is much smaller in magnitude than both showing huge impact of negative PnL.
    - `Average Start Position` to `Average Execution price` is `~-35` a huge  gap exists.

    8. 1412 logical trades Coin = `HYPE`, Direction = `Open Short`, Side = `BUY` .
    - Nearly 2/3 trades return neutral pnl while 29% positive pnl and 4% negative pnl trades.
    - `Average Size Tokens`< `Average Size USD`  ratio is `~3.7`.
    - `Min Close PnL`<<<`Average PnL`<<`Max Close PnL`. Max to min ratio is `~1/3`.
    -  Average Pnl is much smaller in magnitude than both showing huge impact of negative PnL.
    - `Average Start Position` to `Average Execution price` is `~-3` a mild gap exists.

    9. 1770 logical trades Coin = `HYPE`, Direction = `Open Long`, Side = `BUY` .
    - Nearly 63% trades return neutral pnl while 28% positive pnl and 8% negative pnl trades.
    - 90 anomalies are there in  where nearly 1.8% trade of total return positive pnl 0.3% return negative pnl.
    - `Average Size Tokens`< `Average Size USD`  ratio is `~6`.
    - `Min Close PnL`<<<`Average PnL`<<`Max Close PnL`. Max to min ratio is `~2.5/3`.
    - Average Pnl is much smaller in magnitude than both showing huge impact of negative PnL.
    - `Average Start Position` to `Average Execution price` is `~-11` a mild gap exists.

    10. 9040 logical trades Coin = `HYPE`, Direction = `Open Long`, Side = `BUY` .
    - Nearly 57% trades return neutral pnl while 33.5% positive pnl and 9.4% negative pnl trades.
    - 136 anomalies are there in  where number of trades with positive, negative and neutral pnl were almost same.
    - `Average Size Tokens`> `Average Size USD`  ratio is `~1`.
    - `Min Close PnL`<<<`Average PnL`<<<`Max Close PnL`. Max to min ratio is `~1/3`.
    - Average Pnl is much smaller in magnitude than both showing moderate neutralising impact of negative PnL.
    - `Average Start Position` to `Average Execution price` is `~-14.17` a mild gap exists.

    11. 5996 logical trades Coin = `HYPE`, Direction = `Open Long`, Side = `BUY` .
    - Nearly 57% trades return neutral pnl while 40% positive pnl and 8.4% negative pnl trades.
    - 129 anomalies are there in  where number of trades with positive, negative and neutral pnl were almost same.
    - `Average Size Tokens`>> `Average Size USD`  ratio is `~5/3`.
    - `Min Close PnL`<<<`Average PnL`<<<`Max Close PnL`. Max to min ratio is `~1/3`. 
    - `Average Pnl is positive` and much smaller in magnitude than both showing moderate neutralising impact of negative PnL.
    - `Average Start Position` to `Average Execution price` is `~-9` a mild gap exists.

    12. 418 logical trades Coin = `kPEPE`, Direction = `Close Long`, Side = `SELL`.
    - Nearly 45% trades return neutral pnl while 40% positive pnl and 15% negative pnl trades.
    - 5/8 anomalies returned positive pnl , 2/8 returned negative and 1/8 returned neutral pnl .
    - `Average Size Tokens`>> `Average Size USD`  ratio is `~17`.
    - `Min Close PnL`<`Average PnL`<<`Max Close PnL`. Max to min ratio is `~20`. 
    - `Average Pnl is positive` and much smaller in magnitude than positive pnl showing moderate neutralising impact of negative PnL. Pnl range is small and close to (0-500).
    - `Average Start Position` to `Average Execution price` is `~9` a small gap exists.

    13. 239 logical trades Coin = `@107`, Direction = `Buy`, Side = `BUY`.
    - Nearly 58% trades return neutral pnl while 32% positive pnl and 9.6% negative pnl trades.
    - `Average Size Tokens`<< `Average Size USD`  ratio is `~5`.
    - `Min Close PnL`<`Average PnL`<<`Max Close PnL`. Max to min ratio is `~1`. 
    - `Average Pnl is positive` and much smaller in magnitude than positive pnl showing moderate neutralising impact of negative PnL.
    - `Average Start Position` to `Average Execution price` is `~-1` a  small gap exists.

    14. 1623 logical trades Coin = `@107`, Direction = `Open long`, Side = `BUY`.
    - Nearly 57% trades return neutral pnl while 34.8% positive pnl and 8.2% negative pnl trades.
    - `Average Size Tokens`<< `Average Size USD`  ratio is `~8`.
    - `Min Close PnL`<<<`Average PnL`<<`Max Close PnL`. Max to min ratio is `~3`. 
    - `Average Pnl is positive` and much smaller in magnitude than positive pnl showing moderate neutralising impact of negative PnL.
    - `Average Start Position` to `Average Execution price` is `~-3` a  small gap exists.

    14. 1623 logical trades Coin = `@107`, Direction = `Open long`, Side = `BUY`.
    - Nearly 57% trades return neutral pnl while 34.8% positive pnl and 8.2% negative pnl trades.
    - `Average Size Tokens`<< `Average Size USD`  ratio is `~8`.
    - `Min Close PnL`<<<`Average PnL`<<`Max Close PnL`. Max to min ratio is `~3`.
    - `Average Pnl is positive` and much smaller in magnitude than positive pnl showing moderate neutralising impact of negative PnL.
    - `Average Start Position` to `Average Execution price` is `~1.5` a small gap exists. 

    15. 107 logical trades Coin = `@107`, Direction = `Sell`, Side = `SELL`.
    - Nearly 28% trades return neutral pnl while 31% positive pnl and 41% negative pnl trades.Negative Pnl is more than positive or neutal Pnl.
    - 94/107 are anomalies which nearly causes all the neutral and negative pnl and significantly contributed to positive as well.
    - `Average Size Tokens`<<<`Average Size USD`  ratio is `~17`.
    - `Min Close PnL`<<<`Average PnL`<<`Max Close PnL`. Max to min ratio is `~3`.
    - `Average Pnl is positive` and smaller in magnitude than positive pnl showing moderate neutralising impact of positive PnL.
    - `Average Start Position` to `Average Execution price` is `~1.5` a small gap exists.

    16. 2277 logical trades Coin = `HYPE`, Direction = `Open Long`, Side = `BUY`.
    - Nearly 64% trades return neutral pnl while 29% positive pnl and 6% negative pnl trades.
    - `Average Size Tokens`>`Average Size USD`  ratio is `~1.3`.
    - `Min Close PnL`<<<`Average PnL`<<<`Max Close PnL`. Max to min ratio is `~1/2`.
    - `Average Pnl is positive` and larger  negative pnl  neutralised by positive PnL.
    - `Average Start Position` to `Average Execution price` is `~-8` a small gap exists.

    17. 165 logical trades Coin = `@107`, Direction = `Sell`, Side = `SELL`.
    - Nearly 34% trades return neutral pnl while 38% positive pnl and 28% negative pnl trades.
    - 28/165 are anomalies with nearly small neutral and positive pnl returns and significantly contributed to negative pnl.
    - `Average Size Tokens`<<<`Average Size USD`  ratio is `~18.4`.
    - `Min Close PnL`<<<`Average PnL`<`Max Close PnL`. Max to min ratio is `~1/7`.
    - `Average Pnl is negative` and closer in magnitude to positive pnl showing moderate neutralising impact of positive PnL.
    - `Average Start Position` to `Average Execution price` is `~1` a small gap exists.

    18. 999 logical trades Coin = `@107`, Direction = `Open Short`, Side = `SELL`.
    - Nearly 53% trades return neutral pnl while 37.7% positive pnl and 9.2% negative pnl trades.
    - `Average Size Tokens`>>`Average Size USD`  ratio is `~3.6`.
    - `Min Close PnL`<`Average PnL`<<`Max Close PnL`. Max to min ratio is `~19`.
    - Impact of postive pnl is almost equal to negative pnl showing small values of positive pnl is most cases.
    - `Average Start Position` to `Average Execution price` is `~-41` a huge gap exists.

    19. 137 logical trades Coin = `HYPE`, Direction = `Close Long`, Side = `SELL`.
    - Nearly 57% trades return neutral pnl while 38% positive pnl and 4% negative pnl trades.
    - `Average Size Tokens`<<<`Average Size USD`  ratio is `~16`.
    - `Min Close PnL`<`Average PnL`<`Max Close PnL`. Max to min ratio is `~1`. 
    - Impact of postive pnl is almost equal to negative pnl showing small values of positive pnl is most cases.
    - `Average Start Position` to `Average Execution price` is `~79` a huge gap exists.

    20. 184 logical trades Coin = `HYPE`, Direction = `Open Short`, Side = `SELL`.
    - Nearly 55% trades return neutral pnl while 39% positive pnl and 6% negative pnl trades.
    - `Average Size Tokens`<<<`Average Size USD`  ratio is `~16`.
    - `Min Close PnL`<`Average PnL`<<`Max Close PnL`. Max to min ratio is `~3`. 
    - `Average Pnl is positive` and close to min pnl showing smaller values of positive Pnl. 
    - `Average Start Position` to `Average Execution price` is `~-30` a huge gap exists.

    21. 2400 logical trades Coin = `HYPE`, Direction = `Open Long`, Side = `BUY`.
    - Nearly 64.5% trades return neutral pnl while 29% positive pnl and 6.3% negative pnl trades.
    - `Average Size Tokens`>`Average Size USD`  ratio is `~1.5`.
    - `Min Close PnL`<<<`Average PnL`<<<`Max Close PnL`. Max to min ratio is `~1`.
    - `Average Pnl is positive` and negative pnl is large neutralising positive pnl. 
    - `Average Start Position` to `Average Execution price` is `~-5` a small gap exists.

    22. 1637 logical trades Coin = `HYPE`, Direction = `Open Long`, Side = `BUY`.
    - Nearly 61.7% trades return neutral pnl while 29.7% positive pnl and 8.6% negative pnl trades.
    - `Average Size Tokens`<`Average Size USD`  ratio is `~1.5`.
    - `Min Close PnL`<<<`Average PnL`<<<`Max Close PnL`. Max to min ratio is `~3/4`.
    - `Average PnL is positive` but tiny relative to both extremes, showing the large negative and positive swings largely cancel out.
    - `Average Start Position` to `Average Execution price` is `~-7` a small gap exists.

    23. 769 logical trades Coin = `WLD`, Direction = `Open Short`, Side = `BUY`.
    - Nearly 55.8% trades return neutral pnl while 37.7% positive pnl and 6.5% negative pnl trades.
    - `Average Size Tokens`>>`Average Size USD`  ratio is `~7.5`.
    - `Min Close PnL`<<<`Average PnL`<<<`Max Close PnL`. Max to min ratio is `~2.5`.
    - `Average PnL is positive` and small relative to both extremes, with positive and negative swings roughly balancing.
    - `Average Start Position` to `Average Execution price` is `~-7` a small gap exists.

    24. 189 logical trades Coin = `SOL`, Direction = `Open Short`, Side = `SELL`.
    - Nearly 48.7% trades return neutral pnl while 41.3% positive pnl and 10.1% negative pnl trades.
    - `Average Size Tokens`<<`Average Size USD`  ratio is `~3.6`.
    - `Min Close PnL`<`Average PnL`<<`Max Close PnL`. Max to min ratio is `~30`.
    - `Average PnL is positive` and small, with positive outcomes clearly dominating in magnitude over the rare negative trades.
    - `Average Start Position` to `Average Execution price` is `~2.5` a small gap exists.

    25. 2147 logical trades Coin = `HYPE`, Direction = `Open Long`, Side = `BUY`.
    - Nearly 67.7% trades return neutral pnl while 26.9% positive pnl and 5.5% negative pnl trades.
    - `Average Size Tokens`<`Average Size USD`  ratio is `~1.2`.
    - `Min Close PnL`<<<`Average PnL`<<<`Max Close PnL`. Max to min ratio is `~1.2`.
    - `Average PnL is positive` but tiny relative to both extremes, showing the large negative and positive swings largely cancel out.
    - `Average Start Position` to `Average Execution price` is `~-1.2` a small gap exists.

    26. 157 logical trades Coin = `WLD`, Direction = `Open Short`, Side = `SELL`.
    - Nearly 66.9% trades return neutral pnl while 7.6% positive pnl and 25.5% negative pnl trades.
    - `Average Size Tokens`>>`Average Size USD`  ratio is `~5`.
    - `Min Close PnL`<<`Average PnL`<`Max Close PnL`. Max to min ratio is `~1/17`.
    - `Average PnL is negative` and small relative to the min, showing the negative trades carry far greater magnitude despite being a minority.
    - `Average Start Position` to `Average Execution price` is `~-50` a huge gap exists.

    27. 1606 logical trades Coin = `PENDLE`, Direction = `Close Long`, Side = `BUY`.
    - Nearly 49.3% trades return neutral pnl while 48.0% positive pnl and 2.7% negative pnl trades.
    - `Average Size Tokens`>`Average Size USD`  ratio is `~1.5`.
    - `Min Close PnL`<`Average PnL`<`Max Close PnL`. Max to min ratio is `~1/3`.
    - `Average PnL is positive` and small, with the negative extreme outweighing the positive extreme despite very few losing trades.
    - `Average Start Position` to `Average Execution price` is `~0.6` a small gap exists.

    28. 172 logical trades Coin = `BTC`, Direction = `Open Long`, Side = `BUY`.
    - Nearly 73.3% trades return neutral pnl while 25.0% positive pnl and 1.7% negative pnl trades.
    - `Average Size Tokens`<<<`Average Size USD`  ratio is `~1/434`.
    - `Min Close PnL`<<`Average PnL`<`Max Close PnL`. Max to min ratio is `~1/5`.
    - `Average PnL is negative` and tiny relative to the min, showing a handful of large losses outweigh the far more common wins.
    - `Average Start Position` to `Average Execution price` is `~0.04` a small gap exists.

    29. 439 logical trades Coin = `PENDLE`, Direction = `Close Long`, Side = `SELL`.
    - Nearly 52.2% trades return neutral pnl while 46.2% positive pnl and 1.6% negative pnl trades.
    - `Average Size Tokens`>>`Average Size USD`  ratio is `~2.2`.
    - `Min Close PnL`<`Average PnL`<`Max Close PnL`. Max to min ratio is `~4/5`.
    - `Average PnL is positive` and small, close to both extremes given the tight PnL range.
    - `Average Start Position` to `Average Execution price` is `~0.8` a small gap exists.

    30. 1402 logical trades Coin = `BTC`, Direction = `Open Short`, Side = `SELL`.
    - Nearly 60.7% trades return neutral pnl while 35.5% positive pnl and 3.8% negative pnl trades.
    - `Average Size Tokens`<<`Average Size USD`  ratio is `~3.8`.
    - `Min Close PnL`<<<`Average PnL`<<<`Max Close PnL`. Max to min ratio is `~1.2`.
    - `Average PnL is positive` but tiny relative to both extremes, showing the large negative and positive swings largely cancel out.
    - `Average Start Position` to `Average Execution price` is `~-0.9` a small gap exists.

    31. 244 logical trades Coin = `HYPE`, Direction = `Close Short`, Side = `BUY`.
    - Nearly 60.7% trades return neutral pnl while 10.7% positive pnl and 28.7% negative pnl trades.
    - `Average Size Tokens`<`Average Size USD`  ratio is `~1.6`.
    - `Min Close PnL`<<`Average PnL`<<`Max Close PnL`. Max to min ratio is `~28`.
    - `Average PnL is positive` and small, with the rare but sizeable positive trades outweighing the more frequent losses.
    - `Average Start Position` to `Average Execution price` is `~-126` a huge gap exists.

    32. 101 logical trades Coin = `POPCAT`, Direction = `Close Short`, Side = `BUY`.
    - Nearly 24.8% trades return neutral pnl while 59.4% positive pnl and 15.8% negative pnl trades.
    - `Average Size Tokens`>>>`Average Size USD`  ratio is `~13`.
    - `Min Close PnL`<`Average PnL`<`Max Close PnL`. Max to min ratio is `~7.4`.
    - `Average PnL is positive` and small, though closer in magnitude to the min, indicating positive trades are individually smaller but far more numerous.
    - `Average Start Position` to `Average Execution price` is `~-395` a huge gap exists.

    33. 153 logical trades Coin = `WLD`, Direction = `Open Short`, Side = `SELL`.
    - Nearly 64.1% trades return neutral pnl while 34.6% positive pnl and 1.3% negative pnl trades.
    - `Average Size Tokens`>>>`Average Size USD`  ratio is `~12.4`.
    - `Min Close PnL`<`Average PnL`<`Max Close PnL`. Max to min ratio is `~20`.
    - `Average PnL is positive` and small, with positive trades clearly dominating given how rare losses are.
    - `Average Start Position` to `Average Execution price` is `~-78` a huge gap exists.

    34. 142 logical trades Coin = `HYPE`, Direction = `Close Short`, Side = `BUY`.
    - Nearly 62.0% trades return neutral pnl while 8.5% positive pnl and 29.6% negative pnl trades.
    - `Average Size Tokens`>>>`Average Size USD`  ratio is `~12.2`.
    - `Min Close PnL`<<`Average PnL`<`Max Close PnL`. Max to min ratio is `~1/3`. 
    - `Average PnL is negative` and small, with the negative extreme outweighing the positive extreme despite fewer losing trades overall.
    - `Average Start Position` to `Average Execution price` is `~-19` a huge gap exists.

    35. 221 logical trades Coin = `FARTCOIN`, Direction = `Close Short`, Side = `BUY`.
    - Nearly 49% trades return neutral pnl while 15% positive pnl and 36% negative pnl trades.
    - `Average Size Tokens`>>`Average Size USD`  ratio is `~6`.
    - `Min Close PnL`<<`Average PnL`<`Max Close PnL`. Max to min ratio is `~1/3`.
    - `Average PnL is negative` and small, with the negative extreme outweighing the positive extreme despite fewer losing trades overall.
    - `Average Start Position` to `Average Execution price` is `~-16` a huge gap exists.

- Most of `Close Short`, `Close Long` trades led to positive and negative pnl while `Open Short` and `Open Long` direction has led to neutal pnl.
- Nearly 50% of trade have returned neutral pnl.
- Order of number of trades returning average pnl in all archetypes accept a few is `Neutral>Positive>Negative'.
- Trade clusters have comparatvily very low percentage of trades contributing to average negative Pnl but nullifies the impact of Positive PnL and bring the average PnL close  to zero irrespective of extremes being large or small.
- Abnormally large or small  Ratio of `Size Tokens` to `Size USD` has returned negative average Pnl .
- `HYPE` was dominant coin contributing to positive and neutal pnl trades in most of the archetypes.
- `@107` was dominant coin contributing to negative pnl trades in most of the archetypes.
- `BTC`, `PENDLE`, `POPCAT`were also seen dominant coin in neutral & positive tradeS where `SOL` was dominant in archetype with highest positive pnl.
- `ZRO`,`BERA` & `ENA` were seen dominant coin in negative pnl trades  only.