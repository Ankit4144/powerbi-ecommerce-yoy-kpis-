# E-commerce Sales Dashboard

A comprehensive **Power BI dashboard** analyzing e-commerce sales data. This project visualizes sales performance, product trends, and customer behavior over time, providing actionable insights for business decisions.

---

## Features
- Total sales and revenue trends
- Product-wise and category-wise sales analysis
- Customer segmentation insights
- Interactive visualizations with slicers and filters

---

## Dataset
The dataset used in this project includes sales, product, and customer information.  
You can find it here: [Dataset Link](https://drive.google.com/drive/folders/1PR_znIOhHAErelDmRrIpIJAIWKOMzOGc?usp=drive_link)  

---

## Key DAX Formulas

This project uses several DAX formulas to calculate key metrics, perform time intelligence calculations, and create visual indicators. Similar formulas are grouped for clarity.


### Date Table
```DAX
Calender = CALENDAR(MIN('ECOMMERCE (2)'[ORDER_DATE]), MAX('ECOMMERCE (2)'[ORDER_DATE]))
Creates a calendar table used for all time-based calculations like YTD and YoY measures.


**### DAX Formulas Used
**
YtD_Profit = TOTALYTD(SUM('ECOMMERCE (2)'[PROFIT_PER_ORDER]), Calender[Date])
Previous_YTD_Profit = CALCULATE([YtD_Profit], DATESYTD(SAMEPERIODLASTYEAR(Calender[Date])))
Calculates cumulative profit for the current year and the same period in the previous year.

YoY_Profit_Margin = ([YTD_Profit_Margin] - [PYTD_Profit_Margin]) / [PYTD_Profit_Margin]
Shows the year-over-year profit margin growth.

Profit_Icon = 
VAR positive_icon = UNICHAR(9650)
VAR negative_icon = UNICHAR(9660)
RETURN IF([Profit_Growth] > 0, positive_icon, negative_icon)
Displays an up or down arrow based on profit growth.

Icon_Colour_Sales = IF([YOY_Sales_growth] > 0, "Green", "Red")
Sets the color indicator for sales based on growth.

Profit_Margin = SUM('ECOMMERCE (2)'[PROFIT_PER_ORDER]) / SUM('ECOMMERCE (2)'[SALES_PER_ORDER])
Calculates overall profit margin.

Year_To_Date_Sales = TOTALYTD(SUM('ECOMMERCE (2)'[SALES_PER_ORDER]), Calender[Date])
Calculates cumulative sales for the year.

Related measures:
PYTD_Profit_Margin, PYTD_Quantity, Y_T_D_Quantity, YOY_Sales_growth, YoY_Qty_Growth.


Similar measures:
Sales_Icon, Qty_Icon, Qty_Colour, Icon_Profit_Colour, Icon_P_Margin_Colour.

## Dashboard Preview

![Dashboard Screenshot](images/dashboard.png)  

---

## Technologies Used
- **Power BI Desktop** for data visualization
- **DAX** for calculated measures
- **Power Query** for data transformation

---

## Author
- **Your Name**
- Email: ap1112092@gmail.com
- GitHub: [Your GitHub Profile](https://github.com/Ankit4144)
- LinkedIn: [Your LinkedIn Profile](https://linkedin.com/in/yourprofile)

---

