# Steps (Power BI Desktop)

1. Load the 4 CSV files in `data/` and set up the star schema (relationships: ProductID, RegionID, Date). Mark `dim_date` as the date table.
2. **Calculated column**: select fact_sales, **New column**, paste `Order Size`. Add it to a table visual and see the Large/Small labels.
3. **Measures**: **New measure** for each measure in `dax-measures.txt`. Format Sales % of Total as Percentage.
4. **Test each measure in a visual:**
   - Cards: Total Sales, Total Orders, Average Order, Electronics Sales
   - Table: Region with Total Sales and Sales % of Total
   - Table: MonthName with Total Sales, Sales Previous Month and Sales Change vs Previous Month
5. Screenshots (Win + Shift + S): the DAX formula bar for 2 measures, the cards, and both tables.

## Check your numbers
| Measure | Expected |
|---|---|
| Total Sales | 114,670 |
| Total Orders | 60 |
| Average Order | 1,911.17 |
| Electronics Sales | 67,500 |
| South Sales % of Total | 34.98% |
| Orders marked Large | 28 |
| Sales in Jan / Feb / Mar | 19,080 / 8,780 / 22,610 |
| Feb Sales Previous Month | 19,080 |

## Column or measure?
- A **calculated column** is worked out row by row and stored in the table (Order Size).
- A **measure** is worked out when a visual asks for it, and it changes with filters (Total Sales).
