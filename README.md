\# Kijiji Commerce — End-Semester Business Intelligence Examination (DSA3050)

\*\*Student:\*\* Sheba Ligeyi | \*\*Student ID:\*\* 674020 | \*\*Course:\*\* DSA3050 Business Intelligence



\## Repository Structure

\- `Kijiji\_Commerce\_BI.pbix` — Complete Power BI Desktop solution (Power Query ETL, Star Schema, DAX Measures, 4-Page Executive Dashboard)

\- `docs/data\_quality\_log.md` — Part A profiling findings, transformation entries (Issue -> Method -> Result), and validation checks

\- `docs/model\_design.md` — Part B star-schema architecture, Calendar dimension, active relationship rules, and 3 granularity safeguards

\- `docs/dax\_measures.md` — Part C complete DAX measure catalog and 3 filter-context design explanations

\- `docs/validation\_tests.md` — Part C four reproducible manual spot-checks comparing hand calculations against PBIX outputs

\- `docs/executive\_summary.pdf` — Examination report covering Parts A–E

\- `screenshots/` — PNG captures of Power Query, Model View, and all 4 dashboard pages



\## Key Business Insights (Jan 2024 – Dec 2025)

1\. \*\*Revenue (Pages 1 \& 2):\*\* Completed Net Revenue reached \*\*820,366,180.09 KES\*\* across \*\*11,564\*\* completed orders (AOV \*\*70,941.39 KES\*\*), up \*\*+1.66%\*\* from 406.80M KES in 2024 to 413.56M KES in 2025, led by Office (\*\*220.15M KES\*\*).

2\. \*\*Profitability (Pages 2 \& 3):\*\* Total Gross Profit is \*\*229,230,554.09 KES\*\* (\*\*27.94%\*\* Gross Margin %), with Office at \*\*30.53%\*\* (67.22M KES) vs. Electronics at \*\*24.03%\*\* (50.63M KES).

3\. \*\*Returns (Page 3):\*\* Eligible completed-order Returns Value is \*\*40,896,212.43 KES\*\* (\*\*4.71%\*\* unit return rate: 4,067 of 86,383 units), led by \*Wrong item\* (\*\*11.13M KES\*\*, 1,076 units).

4\. \*\*Target Attainment (Pages 1 \& 4):\*\* Target Attainment % is \*\*51.66%\*\* against \*\*1,588,090,278.00 KES\*\* in targets (\*\*-767.72M KES\*\* variance), highest at S03 Nairobi Hub 3 (\*\*55.05%\*\*) and lowest at S04 Central Hub 1 (\*\*48.42%\*\*).

5\. \*\*Hub Fulfilment Contrast (Pages 2 \& 4):\*\* S04 Central Hub 1 (Online Fulfilment) recorded \*\*48.42%\*\* target attainment and \*\*5.10%\*\* unit return rate, contrasting with S02 Nairobi Hub 2 (Retail) at \*\*53.12%\*\* attainment and \*\*4.21%\*\* unit return rate.



\## Prioritized Management Actions

1\. \*\*Audit picking/packing accuracy at S04 Central Hub 1\*\* (5.10% return rate, 48.42% attainment, 11.13M KES \*Wrong item\* returns; risk: scan checks may slow dispatch).

2\. \*\*Review Electronics pricing, supplier unit costs, and discounting\*\* (24.03% margin vs. 30.53% in Office; risk: tighter pricing/discounts may affect volume).

3\. \*\*Recalibrate 2026 monthly store targets\*\* using 2024–2025 run rates plus a 10%–15% buffer (51.66% overall attainment; risk: lower targets without operational changes can hide gaps).

4\. \*\*Strengthen pre-dispatch quality checks and delivery SLAs\*\* for \*Damaged\* (10.41M KES) and \*Late delivery\* (10.46M KES) returns (risk: better packaging/couriers may raise `ShippingKES`).

