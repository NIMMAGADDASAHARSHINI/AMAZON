Amazon India Sales Dashboard

An Excel dashboard I built to analyse 10,000 Amazon India orders. It brings sales, profit, products, order status, payment methods, fulfillment and state-wise performance onto one page, so a manager can see how the business is doing at a glance.

Dashboard

Why I made this

This was a project on turning raw business data into something management can actually use. A spreadsheet with 10,000 rows doesn't tell anyone much, so I wanted to answer simple questions quickly:

How much are we selling, and how much of it is profit?
Which products and categories do best?
How many orders get delivered, and how many are returned or cancelled?
How do customers pay?
Which fulfillment type (Amazon FBA, Seller Flex or Merchant FBM) brings in the most?
Which states buy the most?
How are sales and profit changing month to month?
The data

The data is in Amazon_Sales_Data_India.xlsx, which has 10,000 orders with these columns:

Order_ID, Order_Date, Category, Product, Quantity, Unit_Price_INR, Discount_Pct, Total_Sales_INR, Profit_INR, Payment_Method, Fulfillment, Order_Status, Ship_State, Year, Month

Year and Month are not in the original data. I added them with formulas from Order_Date so I could build the monthly trend.

The workbook has four sheets:

data: the raw orders
pivot: the pivot tables behind every chart
Dashboards: the finished dashboard
notes: working notes
Headline numbers
Metric	Value
Total sales	₹15.58 crore (₹15,57,89,894)
Total profit	₹3.32 crore (₹3,31,67,008)
Orders	10,000
Units sold	24,926
Average order value	₹15,578.99
Profit margin	about 21%
What's on the dashboard

At the top are the KPI cards for the numbers above. Below them:

Monthly trend: sales and profit over time
Fulfillment: sales and profit for FBA, Seller Flex and Merchant FBM
Top 10 products: the best sellers by sales
Order status: share of delivered, shipped, returned and cancelled orders
Returns and cancellations by category: how the status mix differs across categories
Payment method: sales and profit by UPI, cards, net banking, COD and Amazon Pay Later
Category performance: sales, profit and units for each category
State performance: sales, profit and order count by state
What I found
Electronics & Mobiles is the biggest category by a wide margin.
Most orders are delivered. Returns and cancellations are a small share.
Amazon FBA brings in the most sales of the three fulfillment types.
UPI is the most used payment method.
Maharashtra is the top state for sales and orders.
Profit margin stays at around 21% through the period.
What I'd suggest
Put more focus on Electronics & Mobiles, since it drives most of the revenue.
Look at why returns and cancellations are higher in some categories.
Keep pushing FBA, since it is the strongest channel.
Check how much COD orders really cost compared with UPI.
Plan stock around the monthly pattern so peak months don't catch us short.
Tools

Microsoft Excel, using pivot tables, pivot charts, slicers and basic formulas (YEAR, TEXT, SUM, COUNT, AVERAGE).

How to use it
Download or clone this repo.
Open Amazon_Sales_Data_India.xlsx in Excel.
Go to the Dashboards sheet.
Use the slicers to filter the data, and the charts will update.
To see how a chart was built, open the pivot sheet.
Folder structure
.
├── README.md
├── Amazon_Sales_Data_India.xlsx
└── images
    └── dashboard.png
