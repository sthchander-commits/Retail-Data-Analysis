Project Description: Online Retail Exploratory Data Analysis (EDA)
This project involves a comprehensive Exploratory Data Analysis (EDA) of an online retail dataset to uncover hidden patterns in customer purchasing habits, seasonal trends, and product performance. The goal is to transform raw transactional data into actionable Business Intelligence that can inform inventory management, marketing strategies, and customer retention programs.
________________________________________
Steps Performed
1. Data Loading & Initial Inspection
•	Imported the dataset from an Excel file using Pandas.
•	Inspected the structure, shape, and first/last few rows to understand the data's dimensions and content.
2. Data Cleaning (The "Prep" Phase)
•	Missing Values: Handled missing data by removing rows where CustomerID was null to ensure accurate tracking of individual buyer behavior.
•	Duplicate Removal: Cleaned the dataset by dropping identical rows to prevent skewed results.
•	Invalid Value Correction: Filtered the data to include only positive values for Quantity and UnitPrice, effectively removing returns or data entry errors.
3. Feature Engineering
•	Temporal Features: Extracted Month, Hour, DayOfWeek, and MonthName from the transaction dates to analyze time-based trends.
•	Calculated Metrics: Created a TotalPrice column ($Quantity \times UnitPrice$) to measure revenue.
•	Categorization:
o	Defined DayType (Weekday vs. Weekend).
o	Binned transactions into OrderSize categories (Small, Medium, Bulk).
o	Segmented customers into Bronze, Silver, and Gold tiers based on their total spending percentiles using pd.qcut.
4. Statistical Analysis & Aggregation
•	Generated descriptive statistics (mean, median, mode, variance, and percentiles) for key numerical columns.
•	Aggregated data by Country, Month, and Product to identify top-performing sectors.
•	Created a Pivot Table to track monthly revenue across the top 5 contributing countries.
5. Data Visualization
•	Line Charts: Used to track the monthly revenue trend and identify the peak sales hour.
•	Bar Charts: Visualized the top 10 most sold products.
•	Distribution Plots: Utilized Histograms for price distribution, Box Plots for identifying quantity outliers, and Violin Plots to compare price densities across countries.
•	Relationships: Created Heatmaps to find correlations between features and Pair Plots to see how customer segments differ in their buying habits.
________________________________________
Tools Used
Tool	Purpose
Python	The core programming language for the analysis.
Pandas	Used for data manipulation, cleaning, and aggregation.
Matplotlib	The primary library for creating static line, bar, and histogram charts.
Seaborn	Used for advanced statistical visualizations like heatmaps, violin plots, and pair plots.
Datetime	Utilized for formatting and extracting temporal data.
________________________________________
Key Insights
 Market Leaders
•	Top Country: The United Kingdom is the dominant market, followed by international leaders like Germany and France.
•	Geographic Behavior: High-value customers are often found in international markets where shipping logistics favor larger, bulk-style orders.
 Timing & Seasonality
•	Best Sales Month: November typically emerges as the peak month, driven by holiday preparations and sales events.
•	Peak Sales Time: Activity spikes significantly at 12:00 PM, suggesting that many customers shop during their midday breaks or business hours.
 Customer Behavior
•	B2B Indicators: The "Saturday Gap" (lack of Saturday transactions) and the high frequency of "Bulk" orders suggest a Business-to-Business (B2B) wholesale model.
•	The 80/20 Rule: A small percentage of "Gold" segment customers contribute to a disproportionately large share of total revenue. On average, a Gold customer spends significantly more than other segments per order.
 Product Performance
•	Top Products: The fastest-moving items (by quantity) are often lower-priced essentials, while the highest revenue is driven by "Core Essentials" that appear consistently across all customer tiers.
•	Price Density: Most items are priced under $20, indicating a high-volume, low-margin retail strategy for the majority of the inventory.

