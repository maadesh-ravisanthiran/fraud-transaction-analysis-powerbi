# Fraud Transaction Analysis (Power BI)

A 4-page Power BI dashboard on 6.3 million mobile-money transactions. It shows where fraud happens and which warning signs a bank could use to catch it.

![Overview page](page1-overview.png)

## Key findings

| Finding | Numbers |
|---|---|
| Fraud is rare | 8,213 of 6,362,620 transactions (0.13%) |
| It happens in only two transaction types | TRANSFER (0.77% are fraud) and CASH_OUT (0.18%) |
| Most frauds send the full account balance | 8,018 of 8,213 (98%). No legitimate TRANSFER or CASH_OUT did |
| The existing 200,000 rule misses almost everything | It flagged 16 of 8,213 frauds (0.2%) |
| The fraud rate rises at night | 4.5% from midnight to 7am, against 0.09% for the rest of the day |
| Large amounts are riskier | About 2% of transactions of 1M and above are fraud |

## Suggested alert rules

1. **Hold any TRANSFER or CASH_OUT that sends the full account balance.** In this data it catches 98% of frauds with no false alerts.
2. **Add extra checks between midnight and 7am.** Normal activity almost stops, but fraud does not.
3. **Give amounts of 1M and above a second look.**
4. **Replace the current 200,000 rule.**

## Dashboard pages

### Transaction types
![Transaction types page](page2-fraud-by-type.png)

### Time and amount
![Time and amount page](page3-time-and-amount.png)

### Warning signs
![Warning signs page](page4-warning-signs.png)

## How I built it

- **Data:** [PaySim dataset on Kaggle](https://www.kaggle.com/datasets/ealaxi/paysim1), simulated mobile-money transactions over 31 days
- **Added columns:** day, hour of day, amount band, account emptied, sent full balance, large amount, receiver type
- **DAX:** 10 measures, including fraud rate, average fraud amount and share of fraud caught by the bank's rule

## Limitations

- The data is simulated, so patterns are cleaner than in a real bank. The full-balance rule would give false alerts on real customers and would need testing first.
- Hour of day is approximated from the simulation step (1 step = 1 hour).
- Fraud amounts may count the same money twice, when it is transferred and then cashed out.

## Files

- `PaySim_Fraud_Dashboard.pdf`: all 4 pages
- The `.pbix` file is about 250 MB, which is over GitHub's file size limit, so it is not included.

**Tools:** Power BI, Power Query, DAX
