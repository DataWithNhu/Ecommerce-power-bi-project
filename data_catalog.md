# Data Catalog

## Overview

This catalog describes the Power BI data model behind the **Ecommerce Performance & Promotion Review** report. The model is a **star schema**: one **fact table** of order lines and nine **dimension tables** that filter it one-to-many on their keys. In Power BI each table carries a `tbl` prefix (e.g., `tblDimPromotion`).

- **Period:** orders from 2024-01-01 to 2025-12-31.
- **Currency:** all monetary values are EUR.
- **Source:** ecommerce profitability challenge dataset (Excel). Descriptions come from the dataset's data dictionary; columns it does not cover are described from the data.

| Table | Type | Rows | Key |
|---|---|---|---|
| [FactOrderLine](#1-factorderline) | Fact | 9,109 | `LineID` |
| [DimDate](#2-dimdate) | Dimension | 1,096 | `DateKey` |
| [DimProduct](#3-dimproduct) | Dimension | 60 | `ProductKey` |
| [DimCustomer](#4-dimcustomer) | Dimension | 2,200 | `CustomerKey` |
| [DimGeography](#5-dimgeography) | Dimension | 24 | `GeographyKey` |
| [DimPromotion](#6-dimpromotion) | Dimension | 10 | `PromotionKey` |
| [DimFulfillment](#7-dimfulfillment) | Dimension | 6 | `FulfillmentKey` |
| [DimSalesChannel](#8-dimsaleschannel) | Dimension | 5 | `SalesChannelKey` |
| [DimReturnReason](#9-dimreturnreason) | Dimension | 7 | `ReturnReasonKey` |
| [DimCohortAge](#10-dimcohortage) | Dimension | 25 | `CohortAgeKey` |

---

## 1. FactOrderLine

- **Purpose:** Stores every order line with quantities, prices, costs and contribution margin. Grain: one row per product line on one order.
- **Rows:** 9,109
- **Columns:**

| Column Name | Data Type | Aggregation | Description |
|---|---|---|---|
| LineID | Text | No | Unique requested order-line identifier. Primary key. |
| OrderID | Text | Distinct count | Order identifier; multiple lines can share one order. |
| OrderDateKey | Whole number | No | Active date foreign key. Joins to `DimDate`. |
| ShipDateKey | Whole number | No | Inactive role-playing date key. |
| DeliveryDateKey | Whole number | No | Inactive role-playing date key; blank for unfulfilled lines. |
| ReturnDateKey | Whole number | No | Inactive role-playing date key; blank when not returned. |
| ProductKey | Text | No | Product foreign key. Joins to `DimProduct`. |
| CustomerKey | Text | Distinct count | Customer foreign key. Joins to `DimCustomer`. |
| GeographyKey | Text | No | Delivery geography foreign key. Joins to `DimGeography`. |
| PromotionKey | Text | No | Promotion foreign key. Joins to `DimPromotion`. |
| FulfillmentKey | Text | No | Fulfillment foreign key. Joins to `DimFulfillment`. |
| SalesChannelKey | Text | No | Sales channel foreign key. Joins to `DimSalesChannel`. |
| ReturnReasonKey | Text | No | Return reason foreign key. Joins to `DimReturnReason`. |
| CohortAgeKey | Whole number | No | Months since first purchase, capped at 24. Joins to `DimCohortAge`. |
| OrderStatus | Text | No | Delivered, partial, or cancelled due to stockout. |
| OrderedQuantity | Whole number | Sum | Customer-requested quantity. |
| FulfilledQuantity | Whole number | Sum | Quantity fulfilled. |
| ReturnedQuantity | Whole number | Sum | Quantity returned; never exceeds fulfilled quantity. |
| OpeningStockUnits | Whole number | Do not sum | Available units at order event; use average/min or status. |
| StockStatus | Text | No | In stock, low stock, partial availability, or backorder. |
| UnitListPrice | Currency | Do not sum | Observed list price at transaction time. |
| UnitCost | Currency | Do not sum | Historical cost per unit at transaction time. |
| AppliedDiscountPct | Percentage | Do not sum | Actual line discount rate. |
| ReturnRecoveryPct | Percentage | Do not sum | Share of returned inventory cost recoverable. |
| GrossSales | Currency | Sum | Fulfilled quantity × unit list price. |
| DiscountAmount | Currency | Sum | Gross sales × applied discount rate. |
| SalesBeforeReturns | Currency | Sum | Gross sales less discounts. |
| RefundAmount | Currency | Sum | Discounted selling price refunded on returned units. |
| NetSales | Currency | Sum | Sales before returns less refunds. |
| ShippingRevenue | Currency | Sum | Customer-paid shipping allocated to line. |
| ProductCost | Currency | Sum | Product cost net of recoverable returned inventory. |
| OutboundShippingCost | Currency | Sum | Allocated outbound shipping cost. |
| ReturnShippingCost | Currency | Sum | Reverse-logistics shipping cost. |
| FulfillmentCost | Currency | Sum | Pick, pack, and fulfillment provider cost. |
| PaymentFee | Currency | Sum | Channel/payment fee. |
| AllocatedMarketingCost | Currency | Sum | Acquisition or repeat marketing cost allocated to line. |
| ReturnProcessingCost | Currency | Sum | Inspection and processing cost for returned units. |
| ContributionRevenue | Currency | Sum | Net sales plus shipping revenue. |
| ContributionMargin | Currency | Sum | Contribution revenue less product and variable costs. |
| LostSalesValue | Currency | Sum | Estimated discounted value of unfulfilled quantity. |
| ReturnLoss | Currency | Sum | Refund plus reverse logistics, processing, and nonrecoverable cost. |
| PromisedDeliveryDays | Whole number | Average | Promised transit days. |
| ActualDeliveryDays | Whole number | Average | Actual transit days; blank if not delivered. |
| OnTimeFlag | 0/1 | Average | 1 when delivered within promise; blank if not delivered. |
| IsPromoted | 0/1 | Average | 1 for any promotion other than PR00. |
| Currency | Text | No | All monetary values are EUR. |

## 2. DimDate

- **Purpose:** Calendar table for time analysis. Grain: one row per day.
- **Rows:** 1,096
- **Columns:**

| Column Name | Data Type | Description |
|---|---|---|
| DateKey | Whole number | Primary key in YYYYMMDD format (e.g., 20250314). |
| Date | Date | Calendar date, 1 Jan 2024 to 31 Dec 2026. |
| Year | Whole number | Calendar year (e.g., 2025). |
| Quarter | Text | Quarter label (e.g., 'Q1'). |
| YearQuarter | Text | Year and quarter (e.g., '2025-Q1'). |
| MonthNumber | Whole number | Month number, 1–12; used to sort Month. |
| Month | Text | Month name (e.g., 'January'). |
| YearMonth | Text | Year and month (e.g., '2025-03'). |
| WeekNumber | Whole number | Week of the year, 1–53. |
| YearWeek | Text | Year and week (e.g., '2025-W11'). |
| Day | Whole number | Day of the month, 1–31. |
| DayOfWeekNumber | Whole number | Day of the week, 1 = Monday to 7 = Sunday; used to sort DayOfWeek. |
| DayOfWeek | Text | Weekday name (e.g., 'Monday'). |
| DayType | Text | 'Weekday' or 'Weekend'. |

## 3. DimProduct

- **Purpose:** Stores product details: category, brand, price and cost references. Grain: one row per product.
- **Rows:** 60
- **Columns:**

| Column Name | Data Type | Description |
|---|---|---|
| ProductKey | Text | Primary key identifying each product (e.g., 'P001'). |
| SKU | Text | Stock-keeping unit code (e.g., 'SKU-ELE-001'). |
| Department | Text | Top-level grouping: 'Personal & Lifestyle' or 'Home & Living'. |
| Category | Text | Product category (5): Electronics, Fashion, Home & Living, Beauty, Sports & Outdoors. |
| Subcategory | Text | Product subcategory (15, e.g., 'Audio', 'Activewear'). |
| ProductName | Text | Product name (e.g., 'Tech Audio Pro'). |
| Brand | Text | Brand name (10, e.g., 'Tech', 'Style Premium'). |
| BrandTier | Text | Price tier: 'Value', 'Core' or 'Premium'. |
| ListPrice | Currency | Reference list price; fact price is the historical value. |
| StandardUnitCost | Currency | Reference cost; fact cost is the historical value. |
| WeightClass | Text | Shipping weight class: 'Light', 'Medium' or 'Bulky'. |
| ReturnRisk | Percentage | Baseline product return propensity used in generation. |
| ReorderLeadDays | Whole number | Days to restock from the supplier (18–35). |
| Seasonality | Text | Demand pattern (e.g., 'Q4', 'Steady', 'Jan + Summer'). |

## 4. DimCustomer

- **Purpose:** Stores customer details: segment, loyalty, acquisition and cohort. Grain: one row per customer.
- **Rows:** 2,200
- **Columns:**

| Column Name | Data Type | Description |
|---|---|---|
| CustomerKey | Text | Primary key identifying each customer (e.g., 'C00001'). |
| CustomerLabel | Text | Anonymised customer name (e.g., 'Customer 00001'). |
| CustomerSegment | Text | Synthetic current segment with intentionally different order frequency. |
| LoyaltyTier | Text | Loyalty programme tier: 'Silver', 'Gold' or 'Platinum'; blank for non-members (1,166 customers). |
| AcquisitionChannel | Text | Original acquisition channel; correlated with CAC and repeat behavior. |
| FirstPurchaseDateKey | Whole number | Date of the first purchase, YYYYMMDD. |
| CohortMonth | Text | First-purchase month used for acquisition cohort analysis. |
| CohortYear | Whole number | Year of the first purchase. |
| CohortQuarter | Text | Quarter of the first purchase (e.g., '2025-Q1'). |
| HomeGeographyKey | Text | Customer's home city, matching GeographyKey (e.g., 'G021'). |
| PreferredCategory | Text | Category the customer buys most. |
| AgeBand | Text | Age group (e.g., '25–34', '55+'). |
| Acq Promotion Key | Text | Calculated column. PromotionKey of the customer's first order line. |
| Lifetime CM | Currency | Calculated column. Sum of ContributionMargin across all the customer's order lines. |
| Lifetime Orders | Whole number | Calculated column. Number of orders the customer placed. |

## 5. DimGeography

- **Purpose:** Stores delivery locations with market and logistics factors. Grain: one row per city.
- **Rows:** 24
- **Columns:**

| Column Name | Data Type | Description |
|---|---|---|
| GeographyKey | Text | Primary key identifying each city (e.g., 'G001'). |
| Region | Text | European region (6, e.g., 'Western Europe', 'Nordics'). |
| Country | Text | Country (12, e.g., 'Germany'). |
| City | Text | City (24, e.g., 'Berlin'). |
| AOVIndex | Decimal | Synthetic market price/AOV factor. |
| ShippingCostIndex | Decimal | Synthetic logistics cost factor. |
| ExpectedOnTimeRate | Percentage | Synthetic service baseline. |

## 6. DimPromotion

- **Purpose:** Stores campaigns and their discount mechanics; PR00 is the no-promotion baseline. Grain: one row per campaign.
- **Rows:** 10
- **Columns:**

| Column Name | Data Type | Description |
|---|---|---|
| PromotionKey | Text | Primary key identifying each campaign; 'PR00' = no promotion. |
| PromotionObjective | Text | Business goal of the campaign (e.g., 'Retention', 'Basket growth', 'Traffic'). |
| Campaign | Text | Campaign name (e.g., 'Bundle & Save', 'Weekend Flash 25%'). |
| DiscountType | Text | 'Percentage', 'Bundle' or 'Shipping'; blank for no promotion. |
| DefaultDiscountRate | Percentage | Planned discount rate of the campaign (0–25%). |
| FreeShippingFlag | 0/1 | 1 when the campaign gives free shipping. |
| TrafficQuality | Text | Quality of traffic the campaign attracts: 'High', 'Medium', 'Low' or 'Baseline'. |
| Verdict | Text | Calculated column. 'Keep', 'Fix', 'Cut' or 'Baseline', from the verdict rules in the write-up. |

## 7. DimFulfillment

- **Purpose:** Stores fulfilment options: model, warehouse, carrier and service level. Grain: one row per fulfilment option.
- **Rows:** 6
- **Columns:**

| Column Name | Data Type | Description |
|---|---|---|
| FulfillmentKey | Text | Primary key identifying each fulfilment option (e.g., 'F01'). |
| FulfillmentModel | Text | 'Owned network', '3PL' or 'Marketplace'. |
| FulfillmentCenter | Text | Warehouse or hub (e.g., 'Berlin FC', 'Madrid Hub'). |
| Carrier | Text | Delivery carrier (e.g., 'DHL', 'DPD', 'GLS'). |
| ServiceLevel | Text | 'Economy', 'Standard', 'Express' or 'Marketplace Standard'. |
| BasePromisedDays | Whole number | Standard promised delivery time in days (2–5). |
| CostIndex | Decimal | Relative fulfilment cost factor (1.00 = baseline). |

## 8. DimSalesChannel

- **Purpose:** Stores where the order was placed and the payment fee rate. Grain: one row per channel.
- **Rows:** 5
- **Columns:**

| Column Name | Data Type | Description |
|---|---|---|
| SalesChannelKey | Text | Primary key identifying each channel (e.g., 'SC01'). |
| ChannelGroup | Text | 'Owned commerce', 'Marketplace' or 'Social commerce'. |
| SalesChannel | Text | 'Website', 'Mobile App', 'Marketplace' or 'Social Shop'. |
| DeviceType | Text | 'Desktop', 'Mobile', 'App' or 'Mixed'. |
| PaymentFeeRate | Percentage | Payment fee as a share of the order value (2.1–8.2%). |

## 9. DimReturnReason

- **Purpose:** Stores why items were returned and how much stock is recoverable. Grain: one row per reason.
- **Rows:** 7
- **Columns:**

| Column Name | Data Type | Description |
|---|---|---|
| ReturnReasonKey | Text | Primary key identifying each reason; 'R00' = not returned. |
| ReturnReasonGroup | Text | Reason group (e.g., 'Fit / preference', 'Product quality'). |
| ReturnReason | Text | Detailed reason (e.g., 'Size or fit issue', 'Damaged in transit'). |
| InventoryRecoveryRate | Percentage | Share of returned stock that can be resold (0–100%). |

## 10. DimCohortAge

- **Purpose:** Stores customer age in months since first purchase, for cohort and lifecycle analysis. Grain: one row per month, 0–24.
- **Rows:** 25
- **Columns:**

| Column Name | Data Type | Description |
|---|---|---|
| CohortAgeKey | Whole number | Primary key: months since the first purchase, 0–24. |
| MonthsSinceFirstPurchase | Whole number | Months between the order and the first purchase, 0–24. |
| CohortAgeLabel | Text | Label (e.g., 'Month 0', 'Month 12'). |
| LifecycleStage | Text | 'Acquisition', 'Early repeat', 'Developing' or 'Mature'. |

---

## Relationships

| From (many) | To (one) | Active |
|---|---|---|
| FactOrderLine[OrderDateKey] | DimDate[DateKey] | Yes |
| FactOrderLine[ProductKey] | DimProduct[ProductKey] | Yes |
| FactOrderLine[CustomerKey] | DimCustomer[CustomerKey] | Yes |
| FactOrderLine[GeographyKey] | DimGeography[GeographyKey] | Yes |
| FactOrderLine[PromotionKey] | DimPromotion[PromotionKey] | Yes |
| FactOrderLine[FulfillmentKey] | DimFulfillment[FulfillmentKey] | Yes |
| FactOrderLine[SalesChannelKey] | DimSalesChannel[SalesChannelKey] | Yes |
| FactOrderLine[ReturnReasonKey] | DimReturnReason[ReturnReasonKey] | Yes |
| FactOrderLine[CohortAgeKey] | DimCohortAge[CohortAgeKey] | Yes |
| FactOrderLine[ShipDateKey] | DimDate[DateKey] | No (role-playing date) |
| FactOrderLine[DeliveryDateKey] | DimDate[DateKey] | No (role-playing date) |
| FactOrderLine[ReturnDateKey] | DimDate[DateKey] | No (role-playing date) |
