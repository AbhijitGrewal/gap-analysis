A Dive into gaps and their relevance predicting patterns in the stock market

In this project I wanted to explore patterns across the market using daily gaps to find statistical edges for viable trading strategies.
My motivation for this project is to find statistical edges that will compliment my discretionary trading style. 

Key findings
 - Since 2020, Daily gaps have been closed 62.48% of the time on the next day
 - This closure rate is higher at 65.27% for down gaps - likely because the market has a positive expected return each day, thus if it gaps down there is a higher chance for it to recover and close the gap.
 - Using the rolling closure rate, I discovered that the chance for the market to close gaps is higher during consolidation compared to expansion markets - Pretty much common sense that this would occur however, this does mean that a high gap closure rate could signal periods where mean reversion strategies are more profitable.
 - I also found that bigger gaps are less likely to be closed therefore mean reversion strategies should not be deployed when the daily has big gaps to imporve performance

Charts
![alt text](images/ClosureRate_by_size.png)
![alt text](images/ClosureRate_vs_market.png)


Extra Info
This is an Up gap as the close of the previous day is lower than the next
![alt text](images/up_gap.png)
This is an Down gap as the close of the previous day is higher than the next
![alt text](images/down_gap.png)


Methodology
Data: Daily OHLCV prices from Yahoo Finance (2020–2026) S&P 500
Gaps: Obtained by taking the close of the previous and comparing it to the open of the next
Gap Closures: These were obtained by seeing if the next day's low was less than the previous day close(if there was a gap) and vice versa for down gap closures


Project Structure
```
├── images/
│   └── down_gap.png
│   └── up_gap.png
│   └── ClosureRate_by_size.png
│   └── ClosureRate_vs_market.png
├── gap.ipynb
├── requirements.txt
└── README.md
```



Tech Stack
Python, pandas, NumPy
matplotlib
yfinance (data)

How to Run
```bash
git clone https://github.com/AbhijitGrewal/gap-analysis
cd gap-analysis
pip install -r requirements.txt
jupyter notebook gap.ipynb
```

"# gap-analysis" 
