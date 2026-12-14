# MINI-PROJECT---Netflix-User-Engagement-and-Churn-Analytics-Dashboard
Real-world data analysis using Excel for data cleaning and transformation, and Power BI for data visualization and report building.

Step 1: Data Cleaning in Excel
Import the CSV with Data → From Text/CSV, and name the table NetflixData.
Check duplicates with Remove Duplicates on user_id -no duplicates
Check blanks with Ctrl+G → Special → Blanks-no blanks .
Check the each column data type.
monthly_fee doesn't match subscription_type. Basic, Standard and Premium each contain all three fee values (7.99, 12.99, 15.99) in roughly equal shares. Revenue by plan will look odd.
So Replaced Monthly_fee Column to Plan_price .
Power Query (Add Column → Custom Column), named Plan_Price:

if [subscription_type] = "Basic" then 7.99
else if [subscription_type] = "Standard" then 12.99
else if [subscription_type] = "Premium" then 15.99
else null

Saved the file as cleanedNetflixData.xlsx.
