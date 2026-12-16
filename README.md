## Retail Sales and Profitability Intelligence

An end-to-end analytics project using SQL Server and Power BI to study sales, profit, discounts, products, regions and customers of a retail business from 2024 to 2026.

> The data is synthetic training data. Findings show the analysis approach and do not describe a real company.

</> Markdown

## Dashboard Preview

### Summary Dashboard
![Summary Dashboard](retail_analysis_dashboard.png)

![Dashboard](images/retail_analysis_dashboard.png)

## 1. Business problem
Revenue totals alone do not show where a retailer earns or loses money. This project answers:
- How are revenue and profit changing over time?
- Which categories and products drive revenue, and which drive profit?
- How much do discounts cost in margin?
- Do regions, payment methods or customer groups differ?

## 2. Dataset
| Table | Rows | Contents |
|---|---|---|
| FactSales | 6,000 | Sales lines: quantity, price, cost, discount, sales, profit |
| DimProduct | 40 | Product, category, subcategory, brand |
| DimCustomer | 300 | Segment and customer type |
| DimRegion | 8 | Australian states, territories and cities |
| DimPaymentMethod | 5 | Payment methods |
| DimDate | 1,096 | Calendar for 2024–2026 |

**Model:** star schema, with FactSales joined to the dimensions on ProductID, CustomerID, RegionID, PaymentMethodID and DateKey.

## 3. Approach
1. Stored the tables in SQL Server (RETAILSALESDB).
2. Connected Power BI Desktop to the database.
3. Built measures and an interactive dashboard with a KPI selector and filters.

## 4. Headline results (2024–2026)
| KPI | Value |
|---|---|
| Net revenue | 5.82M |
| Profit | 1.96M |
| Profit margin | 33.71% |
| Orders | 2,928 |
| Average order value | 1.99K |
| Discount given | 622K (about 9.7% of gross sales) |

## 5. Insights

### Yearly trend
| Year | Revenue | Profit | Margin |
|---|---|---|---|
| 2024 | 2.00M | 675K | 33.8% |
| 2025 | 1.92M | 651K | 33.9% |
| 2026 | 1.91M | 637K | 33.4% |

Revenue fell 3.8% in 2025 and 0.8% in 2026. The business is flat to slightly declining. The strongest month was May 2026 (193K) and the weakest November 2025 (123K).

### Categories
| Category | Revenue | Share | Profit | Margin |
|---|---|---|---|---|
| Office Supplies | 1.69M | 29.0% | 497K | 29.4% |
| Home & Kitchen | 1.48M | 25.4% | 599K | 40.5% |
| Accessories | 1.00M | 17.2% | 331K | 33.1% |
| Furniture | 953K | 16.4% | 279K | 29.3% |
| Electronics | 702K | 12.0% | 257K | 36.6% |

Office Supplies sells the most, but Home & Kitchen earns the most profit.

### Products
- **Prime Home Decor 32** leads in revenue (387K) and profit (204K), at a 52.6% margin.
- Core Organisation 33 is second in revenue (378K) but has a much lower margin (29.7%).
- Elite Cables 30 (13.6%), Select Desks 29 (14.8%) and Select Audio 21 (15.3%) have the weakest margins.

### Discounts
| Discount | Margin |
|---|---|
| 0% | 39.9% |
| 5% | 36.7% |
| 10% | 34.1% |
| 15% | 29.6% |
| 20% | 25.0% |
| 25% | 18.8% |

Margin falls at every discount step. At 25% it is less than half the no-discount margin.

### Regions
Victoria is highest (769K) and Northern Territory lowest (683K). All eight sit between 11.7% and 13.2% of revenue, so performance is balanced.

### Customers
- Consumers bring 60.9% of revenue, Small Business 27.0% and Corporate 12.1%.
- Returning customers bring 73.4% of revenue.
- The top 20% of customers bring about 29% of revenue, so dependence on a few buyers is low.

### Payment methods
Each of the five methods holds 19–21% of revenue. Buy Now Pay Later has the highest revenue but the lowest margin (32.7%).

## 6. Conclusions
1. **Growth has stalled.** Revenue has not recovered to its 2024 level.
2. **Sales volume and profit differ.** The biggest category is not the most profitable.
3. **Discounts are the clearest margin lever.**
4. **Retention matters.** Most revenue comes from returning customers.

## 7. Recommendations
- Require approval for discounts above 15%.
- Promote Home & Kitchen and high-margin products such as Prime Home Decor 32.
- Review price and supplier cost for low-margin products.
- Introduce a loyalty programme and target Corporate buyers.

## 8. Limitations
- The data is synthetic.
- Some order IDs cover more than one customer or region, so order counts by group overlap.
- Recommendations would need testing on real sales data.

## 9. Tools
SQL Server Express, SSMS, Power BI Desktop, DAX

## 10. Repository contents
- [Dataset](data/)
- [Power BI dashboard](powerbi/retail_sales_dashboard.pbix)
- [Dashboard image](images/retail_analysis_dashboard.png)

## How to Use
1. Download the .pbix file from the dashboard folder.
2. Open it in Power BI Desktop.
3. Use the filters and page buttons to explore.

## Author 
Sakshi Indurkar
[connect with me on LinkeDIn](https://www.linkedin.com/in/sakshiindurkar/)
