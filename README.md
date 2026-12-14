# Loan Portfolio Dashboard

An interactive Power BI dashboard analysing a 30-loan portfolio over 60 days (1 Sep to 30 Oct 2025), built from an Excel analysis.

## Walkthrough video
[Watch the walkthrough](https://github.com/chizzimuzo/Loan-portfolio-dashboard/releases/download/v1.0/Loan_dashboard_walkthrough.mp4)

## Key findings
- Recovery is strong: 76.6% of the 385,180 lent has been recovered, and 13 of 30 loans are fully repaid.
- Lateness is frequent but shallow: about 47% of live loan-days are late, never by more than 8 days.
- Risk band does not predict lateness: late rates are 47% (Low), 50% (Medium) and 45% (High).
- Larger loans repay more slowly and hold most of the remaining balance.

## Dashboard features
- KPI cards: Total Lent, Outstanding Now, % Recovered, Loans Fully Repaid, Late Rate, Excess Principal
- Slicers: Date range, Risk Band, Loan Size, Loan ID
- Charts: outstanding balance over time, late rate by risk band, % recovered by loan size
- Loan-level table

## Data issues handled
- Repayments continued after some loans were cleared (33,768 excess principal), so rows were flagged.
- Some fully repaid loans were still marked late, so late rates use live loans only.

## Files
- `loan_data_set_analysis.xlsx`: data checks, analysis, insights and recommendations
- `loan_portfolio_dashboard.pbix`: Power BI dashboard
- Walkthrough video: see the Releases section

## Tools
Excel, Power BI (DAX, Power Query)
