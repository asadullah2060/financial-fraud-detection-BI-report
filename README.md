# Financial Fraud Detection: Card Fraud Monitoring Dashboard

A Power BI report built from the perspective of fraud analysts at a card issuer. Our manager wants to know **where, when and how fraud happens** so the team can reduce losses and protect customers' funds, without making every legitimate payment harder.

Built by Lara, Abby and Asad as Assignment 2.

![Fraud Overview dashboard](images/01-fraud-overview-dashboard.png)

## Contents

| File | Description |
|---|---|
| `Fraud_Dashboard---Asad.pbix` | The Power BI report (two pages: Fraud Overview and Fraud Ring) |
| `Fraud Detection report by Asad.pdf` | The full 16-page written report: data prep, data model, DAX, design, justifications and recommendations |
| `images/` | Screenshots used in this README |

To explore the dashboard yourself, download the `.pbix` file and open it in [Power BI Desktop](https://www.microsoft.com/power-platform/products/power-bi/desktop) (Windows).

## Dataset

[Financial Fraud Detection Dataset: 1M Transactions](https://www.kaggle.com/datasets/sergionefedov/fraud-detection-1m-transactions-7-fraud-types) by sergionefedov on Kaggle. Five CSV files were provided, and three were used in the model:

| Table | Rows | Used for |
|---|---|---|
| `Transactions` | 1,000,000 | Amount, time, merchant category, device, location, fraud flag and fraud pattern |
| `Accounts` | 50,000 | Account type, 2FA status, risk score |
| `Network_Edges` | 7,411 | Links between accounts and fraud rings |

## Tools and techniques

- **Power Query**: loading the CSVs, removing unneeded columns, setting data types, replacing blank fraud patterns with `Not Fraud`, removing duplicates and checking column quality
- **Data model**: a star schema with a `DimDate` table marked as the date table and one-to-many relationships from `DimDate` and `Accounts` to `Transactions`

  ![Star schema in Model view](images/09-star-schema.png)

- **DAX**: measures using `CALCULATE`, `SUMX`, `REMOVEFILTERS`, `SAMEPERIODLASTYEAR` and `TOTALYTD`, plus calculated columns such as `Time Band`, `Amount Band`, `Device Status` and `Location Type`
- **Report design**: navy for comparisons, red for fraud, grey for supporting information, Segoe UI throughout

Example measures:

```DAX
Fraud Rate % = DIVIDE([Fraud Transactions], [Total Transactions])

Fraud Rate LY =
CALCULATE([Fraud Rate %], SAMEPERIODLASTYEAR(DimDate[Date]))

Night Fraud Rate =
CALCULATE([Fraud Rate %], Transactions[hour_of_day] <= 5)
```

## Dashboard walkthrough

### 1. Headline KPIs

Four cards give the size of the problem at a glance: **1M** transactions, **17K** fraud transactions, a **1.71%** fraud rate and **$12.52M** in fraud amount.

![KPI cards](images/02-kpi-cards.png)

### 2. Is fraud getting better or worse?

The yearly fraud rate is compared with the previous year. It was 1.73% in 2022, 1.70% in 2023 and 1.71% in 2024, so it stayed close to 1.7%. The vertical axis is narrow, which makes the movement look larger than it is. The chart can be drilled down by quarter and month.

![Fraud rate trend](images/03-fraud-rate-trend.png)

### 3. Fraud rate by merchant category

Crypto (5.34%), money transfers (4.13%) and gambling (3.57%) sit well above the overall rate of 1.71%. Groceries and pharmacies are lowest at about 1.4%.

![Fraud rate by merchant category](images/04-fraud-rate-by-merchant-category.png)

### 4. When does fraud peak?

Fraud is highest overnight, between midnight and 5:59 a.m., at about 2.8%, compared with roughly 1.3% in the morning, afternoon and evening.

![Fraud rate by time of day](images/05-fraud-rate-by-time-of-day.png)

### 5. Fraud by pattern

Card-not-present fraud is the largest pattern at 34.89%, followed by account takeover at 20.02% and stolen card-present fraud at about 18.2%. Together these make up about 73% of fraud cases.

![Fraud transactions by pattern](images/06-fraud-by-pattern.png)

### 6. Risk heatmap

Combining device and location shows where risk concentrates. Foreign transactions on an unknown device have a **16.13%** fraud rate, against 0.51% for domestic transactions on a known device. Unknown-device foreign transactions on accounts without 2FA reach 18.98%.

![Risk heatmap matrix](images/07-risk-heatmap.png)

### 7. Fraud rings

The second page, Fraud Ring Investigation, shows 200 rings of connected accounts. A table ranks the largest rings so investigators know where to start, and a bar chart shows which shared detail (IP address, device, email domain or phone) links the accounts.

![Fraud Ring page](images/08-fraud-rings.png)

### Interactivity

Filters for date, year, merchant category, account type and device type, cross-filtering between visuals, drill-down on the trend chart, a **Reset Filters** button and page navigation buttons let the team answer different questions from one report.

## Key findings and recommendations

| Who | Decision the dashboard supports | Evidence |
|---|---|---|
| Fraud operations manager | Ask for extra verification (for example a one-time passcode) on foreign transactions from an unknown device | 16.13% vs 0.51% for known-device domestic |
| Risk and policy manager | Apply stricter rules to crypto, money transfer and gambling | 5.34%, 4.13% and 3.57% vs 1.71% overall |
| Monitoring team lead | Schedule more analysts and tighten alerts overnight | About 2.8% overnight vs roughly 1.3% in the daytime |
| Fraud strategy manager | Build controls first for card-not-present fraud, account takeover and stolen card-present fraud | About 73% of fraud cases |
| Investigations team | Review the rings with the most shared connections first | 200 rings identified |
| Senior management | Track the yearly trend and fraud amount to judge whether controls are working | 1.73%, 1.70% and 1.71% from 2022 to 2024; $12.52M fraud amount |

**Takeaway:** fraud is concentrated in a few risk factors and is highest when they combine, so targeted controls should cut losses with less inconvenience than blanket rules.

**Limitations:** these patterns come from historical data and do not mean every transaction in a group is fraudulent. The data is a public Kaggle dataset, so findings should be checked against an issuer's own data before rules are changed.

## Authors

Lara, Abby and Asad (Asad Ullah, [@asadullah2060](https://github.com/asadullah2060))
