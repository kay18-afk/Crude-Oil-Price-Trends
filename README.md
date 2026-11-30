# Global Crude Oil Prices: 56-Year History & Price Cycles (1970-2026)

![Dashboard preview](dashboard_preview.png)

## What this project is about
How has the price of crude oil changed over 56 years, and how much of that time has it been cheap, expensive or extremely expensive?

I cleaned a monthly oil price file (`fuel prices.csv`, 675 months from January 1970 to March 2026, downloaded from Kaggle) in **Python** and built a dashboard in **Power BI**.

## What I found
- **The price today is high compared with history.** In March 2026 oil cost **$87.84 a barrel**, against a 56-year average of **$39.80**.
- **The peak was $132.83 a barrel.** The lowest price was **$1.21**.
- **Oil has been cheap most of the time.** Of 675 months, **423 (63%)** were under $40 a barrel. Only **47 months (7%)** were above $100.
- **Prices climbed in steps.** The average price per decade was **$10** in the 1970s, **$26** in the 1980s, **$18** in the 1990s, **$49** in the 2000s, **$76** in the 2010s, and **$72** in the 2020s so far.
- **The price is risky.** In **35% of months (234 of 663)** the price was more than 30% above or below the same month a year earlier.

| Price level | Months | Share of all months |
|---|---|---|
| Low (under $40 per barrel) | 423 | 63% |
| Moderate ($40 to $74) | 147 | 22% |
| High ($75 to $99) | 58 | 9% |
| Very high ($100 and above) | 47 | 7% |
| **Total** | **675** | **100%** |

## How risky is the oil price?
For every month I compared the price with the same month a year earlier. The first 12 months have no year-earlier price, so this covers 663 months.

- **1 month in 3 moved by more than 30%** (234 of 663).
- **The 2000s were the wildest decade:** 64 of 120 months (53%). The 1980s and 1990s were calmer, at about 1 month in 4.
- **The biggest falls:**

| Month | Price | Change on a year earlier |
|---|---|---|
| April 2020 | $21.04 | -69% |
| July 1986 | $9.62 | -64% |
| April 1986 | $11.90 | -57% |
| February 2009 | $41.84 | -55% |
| June 1986 | $11.85 | -55% |

- **The biggest rises** were in early 1974, when the price went up about 6 times in a year (January to March 1974, +525%). These percentages look huge because prices in the early 1970s were very low.

**What I would do about it:** if you budget for fuel, do not plan around a single price. With a move of more than 30% in about one month in three, a budget needs a range and a buffer, not one number.

## The dashboard
- **Four number cards:** latest price, highest price, 56-year average and lowest price.
- **A line chart** of the monthly oil price with its 12-month average. The average smooths out the ups and downs so the long-term trend is easier to see.
- **A bar chart** of the average price in each decade.
- **A bar chart** counting how many months fell into each price level.
- **A decade slicer** to look at one decade at a time.

## How I built it
```
Monthly price file  ->  Python (clean + add columns)  ->  Power BI dashboard
```

**Step 1: Clean the dates.** I turned the dates into proper dates, sorted them, and removed any duplicate months.

**Step 2: Add useful columns.** For every month I added the year, month name and decade, the change from the month before (%), the change from the same month a year ago (%), and the 12-month average price.

**Step 3: Put each month into a price level.** Using `np.select()`, each month became Low, Moderate, High or Very High. The $40, $75 and $100 limits are my own choice, not an official standard.

**Step 4: Save two clean files for Power BI:** the full monthly history and a short summary for each decade (months, average, lowest and highest price).

**Step 5: Build the dashboard in Power BI.**

## Things to know when reading the numbers
- **The early data repeats across months.** In 1974, January, February and March all show exactly $13.00, and April and May both show $10.60. The early years look like repeated or posted prices, not true month-by-month prices, so part of the 1974 jump comes from the format of the data.
- **The prices are not adjusted for inflation.** A dollar in 1970 bought far more than a dollar today, so the old prices look lower than they really were. The "Low" level is partly just "long ago".
- **The 2020s are not a full decade.** The file stops at March 2026, so the 2020s average covers about six years.
- **The price levels use fixed limits.** A price of $40 means different things in 1975 and in 2025.
- **It describes the past.** It does not predict future prices.

## Files
- `oil_price_history.ipynb`: the Python notebook that cleans the data and adds the new columns.
- `clean_oil_price_history.csv`: the full monthly history with the added columns.
- `decade_oil_summary.csv`: one row per decade.
- `crude oil prices.pbix`: the Power BI dashboard.
- `dashboard_preview.png`: a picture of the dashboard.

## Data Source
* **Kaggle (Global Crude Oil Dataset)** — 675 monthly global crude oil benchmark observations quoted in USD per barrel from January 1970 through March 2026.

## Tools
Python (pandas, numpy), Power BI.

## Author
**Keitumetse Nkwe** | Junior Data Analyst | [GitHub](https://github.com/kay18-afk)
