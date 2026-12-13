\# Part C — DAX Measures Catalog \& Filter-Context Design



\## 1. Core Measures

\- \*\*Gross Sales (KES):\*\* `CALCULATE(SUMX('order\_lines (2)', 'order\_lines (2)'\[Quantity] \* 'order\_lines (2)'\[UnitPriceKES]), 'orders (2)'\[OrderStatus] = "Completed")` -> \*\*934,376,743.80 KES\*\*

\- \*\*Discount Amount (KES):\*\* `CALCULATE(SUMX('order\_lines (2)', 'order\_lines (2)'\[Quantity] \* 'order\_lines (2)'\[UnitPriceKES] \* ('order\_lines (2)'\[DiscountPct] / 100)), 'orders (2)'\[OrderStatus] = "Completed")` -> \*\*73,114,351.28 KES\*\*

\- \*\*Net Sales Before Returns (KES):\*\* `\[Gross Sales] - \[Discount Amount]` -> \*\*861,262,392.52 KES\*\*

\- \*\*Returns Value (KES):\*\* `CALCULATE(SUMX('returns (2)', 'returns (2)'\[Group Returns by LineID] \* RELATED('order\_lines (2)'\[UnitPriceKES]) \* (1 - RELATED('order\_lines (2)'\[DiscountPct]) / 100)), 'orders (2)'\[OrderStatus] = "Completed")` -> \*\*40,896,212.43 KES\*\*

\- \*\*Net Revenue (KES):\*\* `\[Net Sales Before Returns] - \[Returns Value]` -> \*\*820,366,180.09 KES\*\*

\- \*\*COGS (KES):\*\* Completed-order gross COGS minus returned-unit COGS using `UnitCostKES` -> \*\*591,135,626.00 KES\*\*

\- \*\*Gross Profit (KES):\*\* `\[Net Revenue] - \[COGS]` -> \*\*229,230,554.09 KES\*\*

\- \*\*Gross Margin %:\*\* `DIVIDE(\[Gross Profit], \[Net Revenue])` -> \*\*27.94%\*\*

\- \*\*Completed Orders:\*\* `CALCULATE(DISTINCTCOUNT('orders (2)'\[OrderID]), 'orders (2)'\[OrderStatus] = "Completed")` -> \*\*11,564\*\*

\- \*\*Average Order Value (KES):\*\* `DIVIDE(\[Net Revenue], \[Completed Orders])` -> \*\*70,941.39 KES\*\*

\- \*\*Return Rate % (Unit-Based):\*\* `DIVIDE(CALCULATE(SUM('returns (2)'\[Group Returns by LineID]), 'orders (2)'\[OrderStatus] = "Completed"), CALCULATE(SUM('order\_lines (2)'\[Quantity]), 'orders (2)'\[OrderStatus] = "Completed"))` -> \*\*4.71%\*\* (4,067 / 86,383 units)

\- \*\*Revenue Target (KES):\*\* `1,588,090,278.00 KES` across 288 store-month records

\- \*\*Target Attainment %:\*\* `DIVIDE(\[Net Revenue], \[Revenue Target])` -> \*\*51.66%\*\*

\- \*\*Target Variance (KES):\*\* `\[Net Revenue] - \[Revenue Target]` -> \*\*-767,724,097.91 KES\*\*



\## 2. Unit Return Rate Justification \& Three Filter-Context Choices

\- \*\*Unit-Based Return Rate %:\*\* Uses returned units over ordered units (`4.71%`) to measure physical return incidence cleanly without price/discount distortion.

\- \*\*Filter Choice 1 (`OrderStatus = "Completed"`):\*\* Excludes cancelled orders from commercial KPIs while keeping raw rows intact.

\- \*\*Filter Choice 2 (`OrderDateParsed` Active Relationship):\*\* Ties commercial revenue and returns to the order date rather than `ReturnDate`.

\- \*\*Filter Choice 3 (Store-Month Target Grain):\*\* Evaluates targets at `StoreID + Month` grain so targets are never multiplied across order lines.

