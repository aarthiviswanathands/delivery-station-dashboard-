# Delivery Station Operations Performance Dashboard

An Excel dashboard that tracks the daily performance of a parcel delivery station: volumes, on-time delivery, scan accuracy, delays and pending parcels, broken down by month, shift and team.

## Highlights

| KPI | Value |
|---|---|
| Total parcels received | 127,662 |
| Total parcels dispatched | 102,727 |
| On-time delivery % | 77.20% |
| Delayed parcels | 23,417 |
| Scan accuracy % | 92.47% |
| Pending parcels | 24,935 |

Period covered: **1 Aug 2026 – 31 Oct 2026** (3 months, 3 shifts, 4 teams, 1,104 records).

## What's inside the workbook

| Sheet | Purpose |
|---|---|
| `RAW DATA` | Shift-level records: date, month, shift, team, parcels received / dispatched, on-time and delayed deliveries, scanned correctly, pending |
| `KPI CALCULATIONS` | Formula-driven KPIs (`SUM`, `IFERROR` ratios) |
| `PIVOT ANALYSIS` | Pivot tables by team, shift and month |
| `DASH BOARD` | KPI cards (linked to `KPI CALCULATIONS`), 3 charts (monthly, shift-wise, team-wise) and key insights |
| `INSIGHTS` | Detailed findings by overall, shift, month and team, with recommendations |

## KPI definitions

- **On-time delivery %** = On-time deliveries ÷ Parcels dispatched
- **Scan accuracy %** = Parcels scanned correctly ÷ Parcels dispatched
- **Delayed parcels** = Sum of delayed deliveries
- **Pending parcels** = Parcels received − parcels dispatched, summed across all records

## Key findings

- **Overall:** 77.2% on-time delivery, so about 22.8% of parcels were late. 80.5% of received parcels were dispatched.
- **Shift:** Morning is the weakest (75.9% on-time, 8,310 delays, 35.5% of all delays). Night dispatched the most (34,510) and had the best scan accuracy (92.7%).
- **Month:** Delays fell from 8,170 in August to 7,600 in September and stayed near that level in October (7,647).
- **Team:** Team A had the most delays (6,119); Team B had the fewest (5,663) and the best on-time rate (77.8%).
- **Recommendation:** Review Morning shift handover and staffing, and share Team B's practices with Team A.

## Skills demonstrated

Excel formulas, pivot tables, pivot charts, KPI design, dashboard layout, data analysis and reporting.

## How to use

1. Download `Delivery_Station_Operations_Performance_Dashboard.xlsx`.
2. Open in Microsoft Excel and start from the `DASH BOARD` sheet.
3. Right-click the pivot tables and choose **Refresh** after editing `RAW DATA`.

## Screenshots
![Monthly Delivery](screenshots/monthly-delivery.png)
![Shift-wise Delays](screenshots/shift-wise.png)
![Team-wise Performance](screenshots/team-wise.png)
## Data note

The data is sample/practice data created for portfolio purposes and does not come from a real company.

## Author

**Aarthi K** — M.Sc. Artificial Intelligence & Data Science, Alagappa University
