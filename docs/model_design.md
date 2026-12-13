\# Part B — Star-Schema Data Model \& Granularity Architecture



\## 1. Star-Schema \& Date Dimension

\- \*\*Dimensions:\*\* `Calendar` (01 Jan 2024 – 31 Dec 2025, marked as Date table, `Month Name` sorted by `Month Number`), `stores (2)` (12 rows), `products (2)` (120 rows), and `customers (2)` (2,200 rows).

\- \*\*Facts:\*\* `orders (2)` (12,000 rows), `order\_lines (2)` (36,073 rows), `returns (2)` (2,353 grouped lines), and `monthly\_targets (2)` (288 rows).

\- \*\*Active Order Date Relationship:\*\* `Calendar\[Date] -> orders (2)\[OrderDateParsed]` (`1:\*`, Single cross-filter direction) is active so commercial revenue and metrics follow the order date rather than `ReturnDate`, preventing later returns from rewriting past sales dates.



\## 2. Three Granularity Safeguards \& Proof

1\. \*\*Return-Multiplication Safeguard:\*\* Grouping `returns (2)` by `LineID` (`2,353` unique lines) ensures each order line across `36,073` lines (`34,780` completed lines) matches at most one grouped return record without multiplying line revenue.

2\. \*\*Order-Counting Safeguard:\*\* `DISTINCTCOUNT('orders (2)'\[OrderID])` filtered to `OrderStatus = "Completed"` counts each completed order once (\*\*11,564\*\* orders) rather than counting each line item (\*\*34,780\*\* completed lines).

3\. \*\*Store-Month Target Grain Safeguard:\*\* `monthly\_targets (2)` stays at its native `StoreID + MonthStart` grain (\*\*288\*\* rows, \*\*1,588,090,278.00 KES\*\* total) connected via `stores (2)\[StoreID]` (`1:\*`, Single) and month context—never joined to `order\_lines (2)`—preventing targets from duplicating across line items.

