# CRM Reporting Demo

Pipeline numbers lie when nobody checks them. This demo checks them. Synthetic data, real QA habits.

Synthetic data only. 120 fictional companies, fictional owners, invented amounts and ages. No client or employer data.

## Question
Where is pipeline sitting, which sources close, and how much open pipeline has gone stale?

## Method
Live Excel formulas (COUNTIFS / SUMIFS / AVERAGEIF) over the Data sheet in `crm_reporting_demo.xlsx`. No typed totals on the Dashboard. The QA sheet reconciles every table back to the 120 Data rows: record counts, pipeline dollars, blank stages, duplicate ids. All checks PASS.

Definitions: open means stage is not Closed Won or Closed Lost. Stale means open with `age_days` over 45. Win rate is Closed Won divided by all closed deals.

## Findings on the synthetic set
- 81 open deals, $1,401,000 open pipeline. 45 of the 81 open deals are stale, 55.6%.
- Closed win rate 56.4% (22 won, 17 lost). Average Closed Won amount $15,500.
- By source, closed win rate: Event 80.0% (8 of 10 closed), Partner 55.6%, Inbound 50.0%, Outbound 37.5%. Small closed counts, so these are flags to investigate, not proof a source is better.
- Qualified holds the most stale open deals (15 of 23), ahead of Proposal (13 of 25). That is where a follow-up queue would start.
- By owner, stale open deals run 12 to 20 while open counts run 25 to 30. Workload alone does not explain the stale gap in this set.

## Limits
Snapshot by current stage, not a cohort. Stage counts are not stage-to-stage conversion. Amounts and ages are invented, so the findings show reporting method, not market facts.

## Files
- `synthetic_crm.csv` — source data, 120 rows
- `crm_reporting_demo.xlsx` — Dashboard, Data, QA, README sheets
