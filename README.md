# Ecommerce Performance & Promotion Analysis

Power BI report showing how a European online retailer grew in 2025 and which promotions to keep, fix or cut.

<img width="1344" height="1448" alt="data-model" src="https://github.com/user-attachments/assets/2391227b-da98-4f97-ab3f-d953b7bd6c7a" />

## Project Background

The data comes from a European ecommerce challenge dataset: more than 9,000 order lines from 2024 to 2025, The data connects transactions with products, customers, geographic markets, promotions, sales channels, fulfillment providers, return reasons, and customer lifecycle stages.

- **Company:** a mid-sized online retailer selling across five categories (Electronics, Sports & Outdoors, Beauty, Fashion, Home & Living).
- **Stakeholder:** the Marketing team, who plan the promotion calendar.
- **Business problem:** the team needs an overview of business performance and to know whether its promotions are working: which to keep, fix or cut, and how much margin the fixes would recover.
- **My role:** Data Analyst. I scoped the questions, modelled the data, wrote the DAX, designed the report and wrote the recommendations.

## Business Questions

| # | Question | Page | Visual |
|---|---|---|---|
| 1 | How did sales, orders and margin grow in 2025 vs 2024? | Business Performance | KPI cards with year-on-year change |
| 2 | Which categories drove the sales growth? | Business Performance | Net sales bridge (waterfall) 2024 → 2025 |
| 3 | Which campaigns earn their margin, and which lose it? | Promotion | Margin gap vs no-promotion scatter + Keep/Fix/Cut table |
| 4 | Which customer segments depend most on promotions? | Promotion | Promo order share by segment |
| 5 | How much margin could we win back, and with which actions? | Promotion | Lost margin and win-back KPI cards, Annual Impact column |

## Dataset Description

- **Source:** [ZoomCharts Power BI Challenge, September 2026](https://zoomcharts.com/en/microsoft-power-bi-custom-visuals/challenges/zoomcharts-power-bi-challenge-september-2026?_gl=1*1wp34qm*_up*MQ..*_ga*MTk2NjgyMjg2MS4xNzk2OTA2MjU2*_ga_4XDGB09EGV*czE3OTY5MDYyNTUkbzEkZzEkdDE3OTY5MDYyODIkajMzJGwwJGgw): one Excel workbook with 11 sheets, including a 55-row data dictionary.
- **Period:** orders from 1 Jan 2024 to 31 Dec 2025; shipping, delivery and return dates run into January 2026.
- **Size:** 1 fact table and 9 dimension tables: 9,109 order lines, 5,873 orders, 2,200 customers, 60 products, 9 campaigns plus a no-promotion baseline, 24 cities.
- **Grain:** one row = one product line on one order.
- **Key fields:** date, product, customer, promotion, channel and fulfilment keys; quantities ordered, fulfilled and returned; list price, discount %, net sales, cost lines (product, shipping, fulfilment, payment, marketing, returns), contribution margin, and an `IsPromoted` flag.

Full column list: [Data Catalog](docs/data_catalog.md).

| Data-quality issue | What I found | How I handled it |
|---|---|---|
| Missing delivery dates | 142 lines with no delivery recorded (also no delivery days or on-time flag) | Kept for sales and margin; they drop out of delivery-time averages automatically. |
| Missing return dates | 8,063 lines, i.e. every line that was not returned | Expected, not an error. Left blank so return counts stay correct. |
| Missing loyalty tier | 1,166 of 2,200 customers | Treated as "No tier" rather than dropping customers. |
| No-promotion row | `DiscountType` blank for the baseline campaign | Kept as the baseline every campaign is compared against. |
| Duplicates | None in any table | No action. |

## Data Architecture

A star schema (diagram at the top): 1 order-line fact table (`tblFactOrderLine`) and 9 dimensions, each joined one-to-many on its key.

| Foreign key in tblFactOrderLine | Dimension table | Primary key |
|---|---|---|
| OrderDateKey | tblDimDate | DateKey |
| ProductKey | tblDimProduct | ProductKey |
| CustomerKey | tblDimCustomer | CustomerKey |
| PromotionKey | tblDimPromotion | PromotionKey |
| GeographyKey | tblDimGeography | GeographyKey |
| SalesChannelKey | tblDimSalesChannel | SalesChannelKey |
| FulfillmentKey | tblDimFulfillment | FulfillmentKey |
| ReturnReasonKey | tblDimReturnReason | ReturnReasonKey |
| CohortAgeKey | tblDimCohortAge | CohortAgeKey |

### Key DAX

I kept the measure list short: every measure is a real calculation, and colours come from conditional-formatting rules, not colour measures.

| Measure or column | What it does | Why it was needed |
|---|---|---|
| Net Sales, Contribution Margin, CM % | Sum of net sales and margin; margin ÷ sales | The base of every KPI card and table. |
| CM Gap vs No Promo | A campaign's CM % minus the no-promotion CM % (25.8%), in points | Raw CM % hides the cost of discounting; the gap shows what each campaign gives up versus full price. |
| Campaign Sales Share | A campaign's net sales ÷ all net sales | Sizes each campaign so a small loss-maker is not treated like a big one. |
| Acq Promotion Key (column) | The campaign on each customer's first order | Links customers to the campaign that acquired them. |
| Lifetime CM per Acquired Customer | Average lifetime margin of customers acquired by each campaign | Stops acquisition and loyalty campaigns being cut for a low first-order margin when their customers pay back later. |
| Verdict (column) | Keep / Fix / Cut / Baseline per campaign | Turns the analysis into a decision the team can act on. |
| Annual Impact, Margin to Win Back | Margin each action recovers per year, and the total (€8.86K) | Puts a euro value on each recommendation so the team can prioritise. |

```dax
CM Gap vs No Promo =
IF (
    SELECTEDVALUE ( tblDimPromotion[Campaign] ) = "No promotion",
    BLANK (),
    [Contribution Margin %]
        - CALCULATE (
            [Contribution Margin %],
            REMOVEFILTERS ( tblDimPromotion ),
            tblDimPromotion[Campaign] = "No promotion"
        )
)
```

**Verdict rules:** Cut if contribution margin is negative. Keep if the gap is −3 points or better, or if it is a retention or acquisition campaign whose customers earn at least 95% of the baseline lifetime margin. Everything else is Fix.

## Approach

1. **Load:** imported the Excel workbook into Power BI and left the data dictionary out of the model.
2. **Prepare:** renamed tables with a `tbl` prefix, checked data types, and kept blanks where they mean "did not happen" (no return, no delivery).
3. **Model:** related every dimension to the fact table on its key, with the date table on `OrderDateKey`.
4. **Measure:** built the base measures, then the gap vs baseline and lifetime margin per acquired customer.
5. **Decide:** first ranked campaigns by CM %. That flagged Welcome 15% for a cut, which would starve acquisition, so I added lifetime margin and wrote explicit Keep/Fix/Cut rules with a −3 point threshold.
6. **Design:** prototyped the Promotion page as an HTML mock-up to agree the layout, then built both pages in Power BI and published to Power BI Service.

## Analysis & Insights

### 1. Growth was profitable

- Net sales €404.1K (+71%), orders 4K (+67%).
- Contribution margin €85.6K (+104%): margin grew faster than sales.
- AOV flat (+2%): growth came from more orders, not bigger baskets.

![Business Performance KPI cards](assets/business-performance-kpis.png)

### 2. Growth was broad, led by Electronics

- Sales +€167.8K: Electronics +€52.4K, Sports & Outdoors +€33.0K, Beauty +€29.1K, Fashion +€27.7K, Home & Living +€25.6K.
- Full-price orders grew most (+767); only Welcome 15% lost orders (−17).

![Net sales bridge 2024 to 2025](assets/sales-bridge.png)

### 3. Four campaigns lose margin

- Promotions: 62% of sales, 53% of margin.
- €20.9K of 2025 margin lost on loss-making promoted orders.
- Baseline (no promotion): 25.8% CM.

| Campaign | CM % | Gap vs baseline | Verdict | Win-back / yr |
|---|---|---|---|---|
| Bundle & Save | 28.3% | +2.6 pts | Keep | – |
| Loyalty | 26.6% | +0.9 pts | Keep | – |
| Summer Event | 23.0% | −2.8 pts | Keep | – |
| VIP | 22.6% | −3.2 pts | Keep (lifetime margin) | – |
| Welcome 15% | 11.7% | −14.1 pts | Keep (acquisition) | €763 |
| Free Shipping | 22.6% | −3.1 pts | Fix | €1,171 |
| Holiday Event | 8.2% | −17.5 pts | Fix | €1,880 |
| Weekend Flash | 2.4% | −23.4 pts | Fix | €3,355 |
| Clearance | −10.6% | −36.3 pts | Cut | €1,688 |

- Clearance: negative margin and lowest lifetime margin per customer (€31).
- Weekend Flash: biggest single opportunity (€3.4K/yr).

![Promotion page: margin gap scatter and Keep/Fix/Cut table](assets/promotion-verdicts.png)

### 4. Every segment relies on promotions

- Promo order share: Deal Seeker 89.8%, VIP 80.6%, At Risk 78.6%, New 77.7%, Growth 75.8%, Loyal 73.7%.
- Even VIP and Loyal customers buy mostly on promotion, so cuts must be targeted, not blanket.

![Promo order share by segment](assets/promo-share-by-segment.png)

### 5. €8.9K/yr can be won back

- Cut Clearance.
- €50 minimum basket on promoted orders.
- Cap discounts at 15% (deepest Keep discount).
- Exclude Electronics (lowest-margin category) from deep discounts.

## Conclusion

The business grew profitably in 2025 and promotions helped, but four of nine campaigns lose money or give away more margin than they need to. Fixing three, cutting one and adding simple guardrails recovers about €8.9K of margin a year without losing the customers promotions bring in.

**Recommendations**

- Stop Clearance as a campaign and move old stock through bundles instead.
- Rework Weekend Flash and Holiday Event: cap discounts at 15% and add a €50 minimum basket.
- Keep Free Shipping, but only above a basket threshold.
- Keep Welcome 15% and VIP despite their low first-order margin, because their customers pay back over time.
- Exclude Electronics from deep discounts.

**Limitations**

- Synthetic challenge data: the euro values show the method, not a real business case.
- No control group, so the report shows correlation; it cannot prove a promotion caused an order.
- Two years of data limit how far lifetime margin can be judged, especially for 2025 customers.
- The Verdict column is fixed in the model and does not update by itself with new data.

**Next steps**

- A/B test Weekend Flash with and without the 15% cap.
- Turn the Verdict rules into a DAX measure so verdicts update with new data and slicers.
- Add a monthly refresh and an alert when a campaign's gap drops below −3 points.

## Tech Stack

**Tools:** Power BI Desktop, Power Query, DAX, Power BI Service, Excel
**Data model:** star schema (1 fact table, 9 dimensions)
