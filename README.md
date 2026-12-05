# SpendDNA — Your wallet's six-month story

SpendDNA is a transaction analytics project for Week 2 of The Unlox Academy. It turns a synthetic Indian bank/UPI export for the fictional Rahul Sharma into an interpretable, text-based financial report. The analysis covers January–June 2024 and demonstrates how ordinary Python, Pandas and NumPy can be used for a repeatable exploratory data analysis workflow without plotting or machine-learning libraries.

## Run the notebook

1. Open `SpendDNA_YourName.ipynb` in Google Colab or Jupyter Notebook.
2. Upload `rahul_transactions.csv` to the Colab session (or place it beside the notebook locally).
3. Run every cell from top to bottom. Pandas and NumPy are the only imported libraries.
4. Review the parser audit, vendor mapping, final report and validation results. The reflection is a draft to personalise after testing. The notebook contains disclosure comments for AI-assisted reference code; adapt the implementation and documentation before assessment.

## Core features

- Four explicit date formats, currency string conversion, standardised transaction types and duplicate removal.
- Literal keyword merchant normalisation, prioritising service-specific names over parent brands.
- Twelve core spending categories, special transfer and cash-withdrawal categories, plus rent and income.
- Cash-flow totals, vendor rankings, category shares and monthly trends.
- A NumPy category-by-hour heatmap rendered with text blocks.
- Category-level z-scores and independent spending archetype rules.
- Data-specific findings and a consolidated console report.

## Results and methodology

The supplied CSV contains 1,328 records, of which 18 are duplicates. The resulting 1,310 transactions have zero unmapped descriptions using this mapping. Credits total Rs. 509,774 and debits total Rs. 1,678,901. E-commerce accounts for 35.4% of total debit outflows. The analysis flags 24 transactions with z > 2. These results differ materially from the illustrative debit total and spending shares in the brief; thresholds have not been changed to force matches. All debit outflows, including investments, rent, transfers and withdrawals, are counted for the cash-flow denominator. Savings rate is a cash-flow metric, not a measure of net worth. Anomalies are review signals, not evidence of fraud. Subscription services are grouped by provider, and Prime is counted as one provider. All nine listed archetype rules are tested, plus a multi-modal commuter bonus rule. The late-night interval is 21:00 to 01:59, excluding 02:00. Bonus sections also include vendor cleanup and day-of-week analysis.

## Output preview

![SpendDNA executed report excerpt](report_preview.png)

See `report.txt` for the complete text report. No private financial data is required or included.
