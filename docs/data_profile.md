\# Source Inventory — Kijiji Commerce Dataset



Synthetic teaching dataset for Kijiji Commerce (01 Jan 2024–31 Dec 2025; currency: KES).



| File Name | Row Count | Columns | Grain | Key Fields | Date / Number Data Types |

| :--- | :--- | :--- | :--- | :--- | :--- |

| `stores.csv` | 12 | `StoreID`, `StoreName`, `Region`, `StoreType` | One row per store | PK: `StoreID` | Text fields (`StoreID`, `StoreName`, `Region`, `StoreType`); no date/number fields |

| `products.csv` | 120 | `ProductID`, `ProductName`, `Category`, `Subcategory`, `UnitCostKES`, `ListPriceKES`, `Brand` | One row per product | PK: `ProductID` | Numbers: `UnitCostKES` (Whole/Decimal Number), `ListPriceKES` (Decimal Number); no date fields |

| `customers.csv` | 2,200 | `CustomerID`, `CustomerSegment`, `County`, `JoinDate`, `AcquisitionChannel` | One row per customer | PK: `CustomerID` | Date: `JoinDate` (Date); no number fields |

| `orders.csv` | 12,000 | `OrderID`, `OrderDate`, `CustomerID`, `StoreID`, `SalesChannel`, `PaymentMethod`, `OrderStatus` | One row per order | PK: `OrderID`; FKs: `CustomerID`, `StoreID` | Date: `OrderDate` (mixed `YYYY-MM-DD` and `DD/MM/YYYY` strings in raw CSV, parsed to Date); no number fields |

| `order\_lines.csv` | 36,073 | `LineID`, `OrderID`, `ProductID`, `Quantity`, `UnitPriceKES`, `DiscountPct`, `ShippingKES` | One row per order line | PK: `LineID`; FKs: `OrderID`, `ProductID` | Numbers: `Quantity` (Whole Number), `UnitPriceKES`, `DiscountPct` (blanks treated as 0), `ShippingKES` (Decimal Number); no date fields |

| `returns.csv` | 2,353 | `ReturnID`, `LineID`, `ReturnDate`, `ReturnQty`, `ReturnReason` | One row per return | PK: `ReturnID`; FK: `LineID` | Date: `ReturnDate` (Date); Number: `ReturnQty` (Whole Number) |

| `monthly\_targets.csv` | 288 | `TargetID`, `StoreID`, `MonthStart`, `RevenueTargetKES` | One row per store and calendar month | PK: `TargetID`; FK: `StoreID` | Date: `MonthStart` (Date); Number: `RevenueTargetKES` (Decimal/Whole Number) |

```\[cite: 7, 12]





