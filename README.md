# India Digital Financial Fraud Analysis (Power BI Dashboard)

An end-to-end, no-code data analysis and Power BI dashboard examining digital financial fraud patterns in India—comparing high-frequency, lower-ticket **OTP / UPI frauds** against high-ticket **High-Return Investment** and **Digital Arrest** scams.

---

## Project Overview & Business Problem
Digital payments in India have grown rapidly alongside targeted social-engineering and payment frauds. This project analyzes transaction, demographic, temporal, channel, and reporting-delay patterns to answer:
* Which scam typologies drive the **highest number of cases** vs. the **highest total financial loss**?
* Which **age groups** and **payment channels** (`UPI`, `IMPS`, `NEFT/RTGS`, `Card`) are most vulnerable to each scam type?
* When do scams peak during the day, and how does **reporting delay** to the 1930 cybercrime helpline vary across scam categories?

---

## Tools & Workflow
* **Microsoft Excel / CSV:** Dataset preparation and formatting (`dd-mm-yyyy`).
* **Power BI (Power Query):** Data cleaning, deduplication, text trimming, locale-based date parsing (`English (India)`), and conditional columns (`Age Group`, `Time Bucket`).
* **Power BI (DAX & Report View):** Custom KPI measures, synced slicers, interactive 2-page dashboard design, and conditional data-bar formatting.

---

## Dashboard Preview

### Page 1: Executive Overview
![Executive Overview](screenshots/page1_executive_overview.png)
* **Top KPIs:** Total Fraud Loss, Total Fraud Cases, Average Loss Per Fraud, and Fraud Case Rate.
* **Visuals:** Fraud Loss by Scam Type, Fraud Cases by Time Bucket, and Fraud Loss by Age Group & Scam Type.
* **Interactivity:** Slicers for `Scam_Type` and `Age Group`.

### Page 2: Channel & Recovery
![Channel & Recovery](screenshots/page2_channel_recovery.png)
* **Visuals:** Fraud Loss by Payment Channel, State Breakdown Matrix (cases, total loss, average loss, average reporting delay with inline data bars), and Report Delay vs. Fraud Loss scatter chart.
* **Interactivity:** Synced `Scam_Type` slicer linked with Page 1.

---

## Key DAX Measures Created
* **Total Fraud Loss:** `CALCULATE(SUM(Transactions[Amount_INR]), Transactions[Is_Fraud] = 1)`
* **Total Fraud Cases:** `CALCULATE(COUNTROWS(Transactions), Transactions[Is_Fraud] = 1)`
* **Avg Loss Per Fraud:** `DIVIDE([Total Fraud Loss], [Total Fraud Cases], 0)`
* **Fraud Case Rate:** `DIVIDE([Total Fraud Cases], COUNTROWS(Transactions), 0)`
* **Avg Report Delay (Mins):** `CALCULATE(AVERAGE(Transactions[Report_Delay_Mins]), Transactions[Is_Fraud] = 1)`

---

## Key Findings *(Replace with your actual dashboard numbers)*
* **Volume vs. Severity:** `[OTP / UPI Fraud]` accounted for the highest number of fraud cases (`[46]%` of cases), while `[Digital Arrest / High-Return Investment]` drove the largest share of rupee losses (`₹[7.75 crore]`) with an average loss of `₹[8.5 lakh]` per case.
* **Demographic Vulnerability:** The `[60+ / 41-60]` age group experienced the highest average loss in `[Digital Arrest]` cases.
* **Channel & Timing Patterns:** `[NEFT/RTGS]` dominated high-value daytime transfers, while `[UPI]` dominated smaller, round-the-clock incidents.
* **Reporting Delay:** Victims of `[OTP / UPI Fraud]` reported within an average of `[X]` minutes, whereas `[Digital Arrest / Investment]` scams showed a longer average reporting delay of `[X]` minutes.

---

## Business Recommendations
1. **Cooling-off period for high-value first-time transfers:** Add a temporary hold and confirmation prompt on large `NEFT/RTGS` transfers to new beneficiaries—especially for older age groups during banking hours.
2. **Faster behavioral alerts on rapid UPI/OTP activity:** Flag unusual late-night micro-transactions and prompt instant in-app verification.
3. **In-app 1930 quick-report prompts:** Reduce reporting delay on high-value suspicious transfers to improve the chances of freezing funds before they move across accounts.

---

## Repository Structure
```text
├── transaction.csv                        # Cleaned transaction-level dataset
├── India_Cyber_Fraud_Dashboard.pbix       # Power BI Desktop project file
├── screenshots/
│   ├── page1_executive_overview.png       # Screenshot of Page 1
│   └── page2_channel_recovery.png         # Screenshot of Page 2
└── README.md                              # Project documentation
