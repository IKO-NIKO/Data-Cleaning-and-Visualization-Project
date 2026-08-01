**Data Cleaning \& Visualization Project:**

Cleaning a raw retail sales dataset and visualizing key insights using Python



**Dataset:**

Retail Store Sales dataset (\[Kaggle]([Retail Store Sales: Dirty for Data Cleaning](https://www.kaggle.com/datasets/ahmedmohamed2003/retail-store-sales-dirty-for-data-cleaning))) - 12,575 transactions across 8 categories, intentionally messy with missing values and outliers for practice.



**Data Cleaning Steps:**

* Item (1,213 missing) - filled with "Unknown" (no sensible average for text)
* Price Per Unit, Quantity, Total Spent (\~604-609 missing each) - filled with median
* Discount Applied (4,199 missing, 33%) - kept as a separate "Unknown" category rather than assumed False, since 33% missing is too large to guess safely
* Duplicates checked - none found
* Total Spent outliers (values above \~$372) capped using the IQR method
* Category, Payment Method, Location checked for inconsistent text formatting - clean, no fixes needed



**Key Insights:**

* Butchers leads all categories in revenue ($215,465).
* Next revenue lead by Electric Household Essentials ($211,566).
* Milk Products, the lowest, still trails the top by only \~13% (revenue is fairly evenly spread)
* Online transactions generate slightly more revenue ($821,037) than In-store ($793,790) - a modest \~3% gap.
* Total Spent correlates more strongly with Quantity (0.71) than Price Per Unit (0.60) - spending is driven more by how much people buy than price.
* Payment methods are fairly balanced, with Cash slightly ahead (\~$530K) over Digital Wallet and Credit Card.



**Limitations:**

* Discount Applied's "Unknown" category (33% of rows) limits confidence in any discount-related conclusions — the missingness pattern itself isn't understood (e.g. whether it's random or tied to a specific time period or system).
* Total Spent outliers were capped at a statistical boundary rather than investigated individually — a production pipeline handling real business data might flag these for manual review instead of automatically adjusting them.
* Item's missing values (9.6%) were filled with "Unknown" rather than investigated for a pattern (e.g. specific categories more prone to missing item names).



**Tools Used:** Python, Pandas, Matplotlib, Seaborn, Google Colab

