# Global-Software-Retailer-Analysis

## Overview
The analysis focuses on customer purchasing patterns and marketing performance within a global multi-category software marketplace. By leveraging historical transaction logs, acquisition data, and promotional metrics, the project maps the complete customer journey from first-touch attribution to repeat software adoption.

---

## About the Dataset
The dataset is an e-commerce customer journey dataset from Kaggle and was designed to analyze customer acquisition, purchasing behavior, retention, and churn across a SaaS marketplace. The dataset contains customer transaction records, product information, acquisition channels, and promotional campaigns from a global software retailer.  Which enables tracking of customers throughout their journey—from sign-up and first purchase to repeat purchases and loyal customer status.

##### A.	Number of Rows before cleaning: The Dataset contains a total of the following rows:
- (i). Events Table = 480361 Rows; Valid rows 48000, Blank rows 361.
- (ii). Product Table = 101
- (iii). Customers = 4000
- (iv). Data Dictionary = 40
##### B.  Number of Columns before cleaning: The Dataset contains a total of the following columns:
- (i).   Events Table = 23
- (ii).  Products = 4
- (iii). Customers = 10
- (iv). Data Dictionary = 2
##### The Dataset is made up of four (4) tables (Thus; Events, Products, Customers and Data Dictionary) with Headers, Rows and Columns.
##### The following are the key columns: 
- a). Customer ID
- b). Event ID, Event Type
- c). Chanel 
- d). Product ID
- e). Region
- f). Event Type.
- g). Product Name
- h). Acquisition Channel.

---

## The business questions

-	Which software category acts as the best "hook" for long-term customer loyalty?
-	At what specific point in the customer journey do we experience the highest drop-off (churn) rate?
-	Which marketing acquisition channel yields the highest Customer Lifetime Value (CLV) relative to its cost.
-	Do promotional discounts successfully convert buyers into full-paying repeat customers, or do they just attract "one-and-done" bargain hunters. 
-	What are the most common software product combinations bought together?

## Tools Used
- Excel (Data Cleaning).
- Power BI: Dashboard visualization and interactive analysis.
-	Power Query (Data extraction and transformation)
-	DAX-created calculated columns and measures.

---

## Methodology
- Imported raw multi-region Excel/CSV transactional files containing the customer profiles, and marketing campaign performance.
- Identified the core business questions that needed answers.
- Standardized date/time formats, handled missing values and removed duplicates and corrected data types.
- Created a central Fact Table containing purchase transactions and revenue logs.
- Created calculated columns and measures using Dax in Power BI for the Analysis.
- Connected Dimension Tables for Customers, Products, and Marketing Campaigns.
- Built relationship paths to perform Cross-Category Purchasing Trends and cohort modeling without ambiguity.
- Built measures and calculating the average customer life time value, as well as repeat customers by product category.
- Calculated overall campaign revenue uplift, and revenue generated per acquisition channel (e.g., Organic, Paid Search, Email, Affiliate).
- Built an executive overview of KPIs showing total revenue, active customers, repeat purchase rate, and total customer drop-offs.
- Created cohort matrix visualization showing promotional discounts vs repeat purchase behavior.
- Identified high-performing channels/promotions driving high-retention users and translated findings into strategic recommendations.

---

## Data Visualization/Dashboard

##### Page - 1 Headline: Global Software Retailer: Sales, Customer Loyalty & Purchase Behavior Analysis
- KPI Cards: Total Net Revenue, Total Orders, Total Co-Purchases Transactions, Avg Customer Lifetime Value.
- Slicer: Region

Charts:
1.	Column Chart - Customers Loyalty 
2.	Donut Chart - Share of Cross-Category Purchases 
3.	Funnel Chart - Customer Drop-Off by Software Category 

##### Page - 2 Headline: Global Software Retailer: Revenue & Customer Retention Drivers
- KPI Cards: Total Discounts Granted, Total Customer Drop-Offs.
- Slicer: Channel

Charts:
1.	Line Chart - Revenue by Acquisition Channel 
2.	Matrix - Promotional Discounts vs. Customer Repeat Purchases Metrics
3.	Column Chart - Repeat Customers by Category.


## Insights & Recommendations

#### Chart 1: Customers Loyalty:
* **Insight 1:** Add-on is the strongest initial category for customer progression.
Add-on has the highest number of customers at the measured loyalty stage (488), followed by Design (471) and Analytics (415).
* **Recommendation:**  The product Management Team should Leverage the Add-on category as the primary entry/onboarding driver for new customers, while establishing immediate cross-sell pathways into Design and Analytics.
* **Insight 2** Project Management and AI Productivity have comparatively fewer loyal customers.
Project Management (277 or 6.9%) and AI Productivity (288 or 7.2%) have the lowest customer counts among the displayed categories.
* **Recommendation:** The product Management Team should conduct a retention audit to identify drop-off barriers, launch targeted re-engagement campaigns, and integrate Project Management and AI Productivity features directly into high-traffic core workflows (such as Add-on, Design, or Analytics).

#### Chart 2: Share of Cross-Category Purchases:
* **Insight 1** Add-on is the leading first-purchased category in co-purchase activity. 
* **Recommendation:** E-Commerce & Merchandising Team should Position Add-ons as the core "anchor product" in strategic cross-sell strategies, dynamic checkout recommendations, and promotional bundles to maximize multi-product adoption right at the initial purchase point.
* **Insight 2:** Design and Productivity also have strong co-purchase potential.
Design accounts for about 19.18%, while Productivity accounts for approximately 16.83%. Add-on represents approximately 21.58%, the largest share shown.
* **Recommendation:** E-Commerce / Merchandising Team should formulate a multi-tier co-purchase strategy that uses Add-on as the primary driver, paired with targeted Design and Productivity cross-sell pathways at checkout and within the product experience.
  
#### Chart 3: Customer Drop-Off by Software Category:
* **Insight 1:** – Add-on — 97.9%, Productivity — 91.4%, Analytics — 91.1%, Developer Tools — 90.7%, AI Productivity — 79.4%, AI Tools — 72.4% shows very high drop-off percentages across churn rate by category.
* **Recommendation:** Head of Customer Success Team should execute an immediate company-wide Retention & Lifecycle Task Force to overhaul post-purchase onboarding, implement usage-driven re-engagement triggers, and audit product-market fit—prioritizing severe drop-offs in core revenue drivers (Add-on, Productivity, and Analytics
* **Insight 2:** – Security (27.8%) and Services (15.3%) show substantially lower drop-off.
* **Recommendation:** Product Management Team should analyze the core retention drivers of Security and Services, synthesize their best practices across onboarding and feature usage, and leverage them as "anchor retention" categories through product attach programs and cross-category packaging.
   
#### Chart 4: Revenue by Acquisition Channel:
* **Insight 1:** – Organic generates the highest revenue.
Organic contributes approximately $9.0M, substantially higher than the other channels.
* **Recommendation:** Protect, optimize, and expand the high-performing Organic revenue channel by scaling SEO and content infrastructure, doubling down on high-intent search keywords, and creating organic-to-paid feedback loops to lower overall acquisition costs.
* **Insight 2:** – Retail Media generates the lowest revenue.
Retail Media contributes approximately $1.4M, making it the weakest revenue contributor among the displayed channels.
* **Recommendation:** Conduct a comprehensive Return on Ad Spend (ROAS) performance audit on the Retail Media channel to determine whether to pivot, reallocate budget to higher-converting channels (like Organic), or restructure retail media partnerships and targeting strategies.

#### Chart 5: Promotional Discount vs. Customer Repeat Purchases Metrics: 
* **Insight 1:** – Website has the strongest repeat-customer performance.
Website records approximately 3,851 repeat customers out of 3,974 customers, which is a very high repeat-customer proportion.
* **Recommendation:** Treat the Website as the flagship hub for customer retention, account expansion, and portal-driven customer lifetime value (LTV)—while optimizing first-time visitor acquisition to capitalize on this ultra-high repeat conversion rate.
* **Insight 2:** – Website also has the highest discount and revenue values.
It records approximately $566K in discounts and $14.42M in net revenue.
* **Recommendation:** Protect the Website's leading revenue performance while optimizing discounting strategies—shifting from broad margin-eroding promotions to targeted, behavior-driven incentives (such as threshold-based bundles and high-margin product cross-sells).

#### Chart 6: Repeat Customers by Category:
* **Insight 1:** – Design has the highest number of repeat customers.
Design leads with approximately 1,698 repeat customers, followed by Add-on at 1,611.
* **Recommendation:** The Product Management Team should capitalize on Design as the primary engine for long-term customer engagement by creating specialized post-purchase feature expansion tracks, loyalty incentives, and targeted cross-sell workflows into complementary categories like Analytics and Productivity. 
* **Insight 2:** – Support and Project Management have the weakest repeat-customer volumes.
Support has approximately 655, while Project Management has approximately 676 repeat customers. 
* **Recommendation:** Redesign post-purchase engagement workflows and service delivery models for Support and Project Management to bridge the gap between initial adoption and ongoing value realization.

  ---

## SUMMARY

The above analysis focused on four key areas of business performance:
- Sales Volume: Total orders, repeat purchases, and cross-category transactions to understand sales activity and customer buying frequency.
- Revenue: Total net revenue, revenue by acquisition channel, and regional market segmentation to understand where the business generates income.
- Customer Behavior: Customer loyalty, repeat customers, customer lifetime value, purchasing stages, and customer drop-offs to understand customer retention and purchasing patterns.
- Product Performance: Product categories, repeat purchases by category, cross-category purchases, and category drop-offs to identify popular products and areas for improvement.

## Conclusion

 The analysis revealed that the business generated $31.83M in net revenue, with the Website channel contributing the largest revenue in the channel breakdown and Organic acquisition leading the acquisition-channel revenue chart. Design and Add-on categories recorded the highest repeat customer counts, while approximately 4K customer drop-offs highlighted an opportunity to strengthen customer retention. The business also recorded 33K co-purchase transactions and granted $1.27M in discounts.
Based on these findings, the business should prioritize improving website performance, strengthening customer retention, introducing complementary product bundles, investing strategically in effective marketing channels, and evaluating discount effectiveness. These actions could help improve revenue, customer loyalty, purchasing frequency, and overall business profitability.
