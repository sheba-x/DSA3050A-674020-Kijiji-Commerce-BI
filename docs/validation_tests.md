\# Part C — Reproducible Manual Spot-Checks



1\. \*\*Completed Order with Return (`OrderID = O000011`, `LineID = O000011-L2`, `OrderStatus = Completed`):\*\*

&#x20;  - Inputs: `Quantity = 4`, `UnitPriceKES = 18,064.06`, `DiscountPct = 15`, `ReturnQty = 1`, `UnitCostKES = 12,867`, `ShippingKES = 0`.

&#x20;  - Hand Math: Gross Sales = `72,256.24` KES; Discount = `10,838.44` KES; Net Sales Before Returns = `61,417.80` KES; Returns Value = `15,354.45` KES; Net Revenue = `46,063.35` KES; COGS = `(4 - 1) \* 12,867 = 38,601.00` KES; Gross Profit = `7,462.35` KES.

&#x20;  - PBIX Output \& Status: Matches (`46,063.35` KES Net Revenue, `7,462.35` KES Gross Profit) — \*\*Pass\*\*.



2\. \*\*Cancelled Order (`OrderID = O000030`, `OrderStatus = Cancelled`, Lines `O000030-L1`, `L2`, `L3`):\*\*

&#x20;  - Hand Math: `0` completed orders, `0.00` KES sales, `0.00` KES net revenue, `0.00` KES gross profit.

&#x20;  - PBIX Output \& Status: `0` / `0.00` KES — \*\*Pass\*\*.



3\. \*\*Return Valuation (`ReturnID = R00001` on `LineID = O000011-L2`, `ReturnQty = 1`, `ReturnReason = Damaged`):\*\*

&#x20;  - Hand Math: `1 \* 18,064.06 \* (1 - 15/100) = 15,354.45` KES positive return value subtracted once.

&#x20;  - PBIX Output \& Status: `15,354.45` KES — \*\*Pass\*\*.



4\. \*\*Store-Month Target (`TargetID = T202401S01`, `StoreID = S01`, `MonthStart = 2024-01-01`):\*\*

&#x20;  - Hand Math: Target = `8,145,028.00` KES; Jan 2024 S01 Completed Net Revenue = `3,673,254.08` KES; Attainment = `3,673,254.08 / 8,145,028.00 = 45.10%`.

&#x20;  - PBIX Output \& Status: `45.10%` — \*\*Pass\*\*.

