**# Abbvie Sales Performance Dashboard #**

A multi-page Power BI report analyzing sales against targets (2017-2022) across clusters, reps, and products. It has role-based pages for the sales director, management, product manager, cluster managers, HR, and C-level execs, plus a price-change simulator. Every page has Date, Cluster, and Rep slicers and page navigation.

**## Core Pages ##**

**@@ the landing page @@**

<img width="1529" height="816" alt="image" src="https://github.com/user-attachments/assets/25832ece-d1e3-48f3-921b-2caa9e1b385b" />
# Abbvie Sales Performance Dashboard

A multi-page Power BI report analyzing sales against targets (2017-2022) across clusters, reps, and products. It has role-based pages for the sales director, management, product manager, cluster managers, HR, and C-level execs, plus a price-change simulator. Every page has Date, Cluster, and Rep slicers and page navigation.


### 1. Overview

<img width="1496" height="814" alt="image" src="https://github.com/user-attachments/assets/681d4ab0-403b-48e9-8e26-262326233227" />

- **KPIs:** Total sales $15.14M vs a target of $17.15M (88.32% achievement), YTD $3.45M vs $3.28M last year, 6 clusters, 4 reps, 92 groups.
- Gauge for actual vs target variance and a sales-vs-target trend by year.
- **Achievement by Rep:** Shared 90.16%, Khaled 89.34%, Sara 81.64%, Shamel 6.98%.
- Parameter toggles let users switch visuals between Cluster, Group, and Rep.

### 2. Cluster Page

<img width="1483" height="814" alt="image" src="https://github.com/user-attachments/assets/a23b770c-4955-4fe8-bb74-d3be1f09dad3" />

- **KPIs:** Sales vs previous month, MoM quantity change (0.97%), YoY sales growth (29.53%), and target growth (19.98%).
- A decomposition tree drills from Year to Cluster to Rep.
- **Cluster table:** Co-Op is the only cluster above target (108.45%), while Semi is lowest (74.99%). Chain is the largest cluster at $8.6M.

### 3. Representative Page

<img width="1488" height="811" alt="image" src="https://github.com/user-attachments/assets/03e4a604-c1fd-4083-bca0-e4c1c6491fad" />

- Average sales per rep of $3.79M against an average target of $4.29M.
- Sales share by rep and a ribbon chart of the top 5 products per rep.
- Rep table with sales, targets, achievement %, variance, and YoY change.

### 4. Product Page

<img width="1479" height="813" alt="image" src="https://github.com/user-attachments/assets/7be901a9-d2c9-4313-96d6-8123c2a8f5dd" />

- 19 products with an average selling price (ASP) of 3.54, rising from 3.36 in 2017 to 3.64 in 2022.
- Product rank funnel, led by Gx3 ($2.79M), followed by C2 ($1.94M).
- Product table with ASP, achievement %, and prior-period sales.

**## Scenario Pages**


### Scenario 1: Sales Director (Sales Drop Investigation)

<img width="1478" height="813" alt="image" src="https://github.com/user-attachments/assets/a3cc84b7-7fa1-45f7-888a-f2d06723421f" />

Variance MoM by product, variance YoY by group, and waterfall charts of sales by year that can be switched between Cluster, Group, and Rep.

### Scenario 2: Management (Target Strategy)

<img width="1498" height="815" alt="image" src="https://github.com/user-attachments/assets/3ea2e131-9853-453b-bd78-ee27b7e7c608" />

- Achievement % by year, from a dip of 42.88% in 2018 to 120.90% in 2022.
- A rep-by-cluster heat map, plus a matrix flagging reps as Overachieving, On Target, or Underperforming each year.

### Scenario 3: Product Manager (Pricing and Demand)

<img width="1491" height="814" alt="image" src="https://github.com/user-attachments/assets/cc835d48-502c-4a34-95d3-952623c0eded" />

A bubble chart of ASP vs quantity by product code, a table of price change, YoY, and MoM quantity change, and a monthly quantity vs ASP combo chart.

### Scenario 4: Cluster Managers (Regional Seasonality)

<img width="1491" height="813" alt="image" src="https://github.com/user-attachments/assets/1e8c5c19-67d0-4ee3-b2ce-322dcc7ac442" />

Sales trend by cluster, a next-quarter forecast, and a seasonal split by cluster. Spring is the strongest season in every cluster.

### Scenario 5: HR Dashboard (Rep Efficiency)

<img width="1488" height="810" alt="image" src="https://github.com/user-attachments/assets/08ad8d61-93cc-4257-b3b1-3d856758fce1" />

Per-rep sales, working days, achievement, and targets, with sales broken down by rep experience level.

### Scenario 6: C-level Execs (Growth Trajectory)

<img width="1494" height="815" alt="image" src="https://github.com/user-attachments/assets/b54ed9b0-30e1-4833-b3f6-07eeb96c7144" />

Cumulative sales YTD vs last year, sales with YoY growth by year, and actual vs target variance by year. 2022 is the first year above target (+$0.60M).

### Scenario 7: What-If Price Change

A price change slider (%) that recalculates simulated revenue and profit per product, using total cost as a fixed cost.

## Key Insights
- Sales reached 88.32% of target overall, with 29.53% YoY growth.
- About 69% of sales ($10.48M) sit under a "Shared" rep, so individual rep rankings should be read with that in mind.
- Price change is 0% for every product, which means price is fixed per product in this data, so price elasticity can't be measured.

- **Galaxy schema**

- <img width="1788" height="795" alt="image" src="https://github.com/user-attachments/assets/8570d380-4065-4a27-ae2e-4b879e24eec3" />

## Tools
Power BI, DAX , Excel 
