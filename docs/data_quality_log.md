\# Part A — Data Quality \& Power Query Transformation Log



\## 1. Transformation Entries (Issue -> Method -> Result)



\### Entry 1: Mixed OrderDate Formats (`orders (2)`)

\- \*\*Issue:\*\* 292 of 12,000 rows in `orders.csv` used `DD/MM/YYYY` slash dates while 11,708 used `YYYY-MM-DD`, initially imported as text (`ABC`).

\- \*\*Method:\*\* Created custom column `OrderDateParsed` handling slash (`DD/MM/YYYY`) and standard dates safely, then converted to Date type.

\- \*\*Applied Step:\*\* `Added Custom` / `Parsed Mixed OrderDate Safely`

\- \*\*Result:\*\* 12,000 valid dates (01 Jan 2024 – 31 Dec 2025), 0% errors, 0% empty.



\### Entry 2: Blank DiscountPct Values (`order\_lines (2)`)

\- \*\*Issue:\*\* 539 of 36,073 rows in `order\_lines.csv` had blank/null `DiscountPct` values and text type (`ABC`).

\- \*\*Method:\*\* Replaced `null` with `0` and set type to Decimal Number (`1.2`).

\- \*\*Applied Step:\*\* `Replaced DiscountPct null with 0` / `Changed Type`

\- \*\*Result:\*\* 36,073 numeric rows with 0% blanks and 0% errors.



\### Entry 3: Whitespace \& Casing in SalesChannel (`orders (2)`)

\- \*\*Issue:\*\* 226 rows had leading/trailing spaces and lowercase variants (`' in-store '`, `' web '`, `' mobile app '`, `' marketplace '`).

\- \*\*Method:\*\* Trimmed whitespace, cleaned non-printable characters, and applied proper casing.

\- \*\*Applied Step:\*\* `Trimmed SalesChannel` -> `Cleaned SalesChannel` -> `Capitalized Each Word in SalesChannel`

\- \*\*Result:\*\* Standardized to 4 channels (`In-Store`, `Web`, `Mobile App`, `Marketplace`) across 12,000 rows.



\### Entry 4: Whitespace \& Lowercase in Product Category (`products (2)`)

\- \*\*Issue:\*\* 3 of 120 rows in `products.csv` (`' home '`, `' lifestyle '`, `' office '`) had extra spaces/lowercase.

\- \*\*Method:\*\* Trimmed, cleaned, and capitalized `Category`.

\- \*\*Applied Step:\*\* `Trimmed Category` -> `Cleaned Category` -> `Capitalized Each Word` / `Normalized Product Category`

\- \*\*Result:\*\* Normalized to 4 categories (`Electronics`, `Home`, `Lifestyle`, `Office`) across all 120 products.



\### Entry 5: Data Type Enforcement Across All 7 Queries

\- \*\*Issue:\*\* Numeric and date fields imported initially as text (`ABC`).

\- \*\*Method:\*\* Assigned Whole Number (`123`), Decimal Number (`1.2`), and Date types across all tables.

\- \*\*Applied Step:\*\* `Changed Type`

\- \*\*Result:\*\* All columns typed properly with 0 errors.



\### Entry 6: Line Net Sales Before Returns \& Validity Check (`order\_lines (2)`)

\- \*\*Issue:\*\* Needed a line-level net sales column before returns and a validity check on quantity/discount.

\- \*\*Method:\*\* Added custom column `LineNetSalesBeforeReturns` (`Quantity \* UnitPriceKES \* (1 - DiscountPct/100)`) and `Add Quantity/Rate Validity Check`.

\- \*\*Applied Step:\*\* `Added Custom LineNetSalesBeforeReturns` / `Checked Quantity And Discount`

\- \*\*Result:\*\* Populated across all 36,073 order lines with `"Valid"` status.



\### Entry 7: Grouping Returns by LineID (`returns (2)`)

\- \*\*Issue:\*\* Multiple return rows for the same `LineID` could multiply order-line revenue when joined.

\- \*\*Method:\*\* Grouped `returns (2)` by `LineID` and summed `ReturnQty` (`Group Returns by LineID`).

\- \*\*Applied Step:\*\* `Grouped Returns By LineID`

\- \*\*Result:\*\* 2,353 unique `LineID` rows totaling 4,067 returned units.



\## 2. Validation Tests \& Retained Anomalies

\- \*\*Validation 1 (OrderDateParsed):\*\* 0 null or unparseable dates across all 12,000 rows (`2024-01-01` to `2025-12-31`).

\- \*\*Validation 2 (Primary Keys \& Grain):\*\* 1 cleaned row per unique primary key across master tables (`12` stores, `120` products, `2,200` customers) and `1` grouped row per `LineID` (`2,353` lines) in `returns (2)`.

\- \*\*Retained Anomalies:\*\* No rows were arbitrarily deleted; cancelled orders (`436` orders / `1,293` lines) are retained and filtered out in commercial DAX measures (`OrderStatus = "Completed"`).

