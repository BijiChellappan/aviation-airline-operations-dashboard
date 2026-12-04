# Airline Operations & Performance Dashboard (Power BI)

An operations and network view of a fictional six-route airline. It shows where punctuality is lost, which routes earn more per seat-kilometre than they cost, and whether the fleet flies enough hours per day.

![Overview page](images/01_overview.jpg)

## The business question
On-time performance and load factor are both below target. Where is punctuality being lost, and which routes and aircraft types should the network team act on first?

## Dataset
This is **synthetic data**. The airline, hub (VMX), destinations, flight numbers (XB…) and aircraft registrations (XB-A01…) are fictional, and the aircraft types are generic. No real airline, airport, city, manufacturer or passenger data is used.
- **Flight operations extracts:** 24 monthly CSV files (Dec 2024 – Nov 2026), 54,218 flight legs: status, cancellation reason, seats, passengers, departure delay and cause, block hours, distance, revenue and operating cost
- **Fleet days:** one row per aircraft per calendar day (14,600 aircraft-days), used to calculate utilisation
- **Master data:** 6 routes, 3 aircraft types with target block hours, 20 aircraft
- **Documentation:** a data dictionary and KPI definitions are included in the Excel workbook

## How it was built
- **Power Query:** the monthly flight CSVs are combined with "From Folder" and joined to the master-data workbook.
- **Data model:** a star schema. Flights and Fleet Days share Calendar, Route, Aircraft Type and Fleet dimensions through 7 one-to-many relationships.
- **Period buttons:** 3M, 6M, 12M and 24M buttons use bookmarks with a report-level date filter, so the date slider moves too.
- **DAX:** around 25 measures. The main ones are below.

```DAX
ASK                 = SUMX ( Fact_Flights, Fact_Flights[SEATS] * Fact_Flights[DISTANCE_KM] )
OTP %               = DIVIDE ( [On-Time Flights], [Operated Flights] )
Load Factor %       = DIVIDE ( [Passengers], [Seats] )
RASK (c)            = DIVIDE ( [Revenue], [ASK] ) * 100
CASK (c)            = DIVIDE ( [Operating Cost], [ASK] ) * 100
Cancellation Rate % = DIVIDE ( [Cancelled Flights], [Flights] )
Utilisation (h/day) = DIVIDE ( [Block Hours], [Aircraft Days] )
Operating Result    = [Revenue] - [Operating Cost]
```

## Pages
| Page | What it shows |
|---|---|
| Overview | 7 KPIs, OTP and load factor trend, cancellations by cause, RASK vs CASK by route, OTP by route |
| Reliability | Cancellations by month and cause, cancellation rate by weekday, delay minutes by cause, OTP heatmap by route and month |
| Fleet & Routes | Route performance table, utilisation vs target by aircraft type, passengers by month, operating result by route |
| About the data | Sources, data model, KPI definitions |

## Key findings (Dec 2025 – Nov 2026)
- **Punctuality:** on-time performance is **75.6%** against an 80% target, and load factor **82.8%** against 85%.
- **Unit economics:** RASK **9.72¢** against CASK **8.97¢**, an operating result of **€92.2M**.
- **Cancellations:** weather causes **59%** of cancellations, peaking in December – February. Monday is the worst day (**2.12%**).
- **Delays:** late-arriving aircraft are the largest delay cause. They cascade through the daily rotation.
- **Routes:** the busiest route (VMX–NBX) has the worst OTP (**71.5%**). The long-haul VMX–WHX has the thinnest RASK–CASK margin.
- **Fleet:** widebodies fly **12.9 h/day** against a 13.6 h target.

## Recommendations
1. Add turnaround buffers to early rotations on the busiest short-haul routes to stop delays cascading.
2. Plan winter spare aircraft and crew for weather-exposed months and Monday schedules.
3. Review capacity on VMX–WHX and bring widebody utilisation closer to its target.

## Files
| File | Description |
|---|---|
| `Aviation_Airline_Operations_Dashboard.pbix` | Power BI report (open with Power BI Desktop, which is free) |
| `Aviation_Airline_Operations_Dashboard.pdf` | All four pages as a PDF |
| `Aviation_Flight_Data.zip` | Flight CSVs plus the master workbook with its data dictionary |
| `Aviation_Portfolio_Theme.json` | Power BI theme file |
| `images/` | Screenshots of each page |

To refresh the report on your own computer, unzip the data and update the folder path in Power Query (**Transform data → Data source settings**).

## Author
**Biji Chellappan**, Business & Data Analytics Professional
[LinkedIn](https://www.linkedin.com/in/biji-chellappan-801b0a24/) · [Portfolio](https://biji-sales-coordinator.netlify.app/)
