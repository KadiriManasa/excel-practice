Dataset Structure
🧾 Orders Sheet
Order_ID
Customer_ID
Product_ID
Quantity
Price
👤 Customers Sheet
Customer_ID
Name
City
📦 Products Sheet
Product_ID
Product_Name
Category
🔗 Relationships
Orders → Customers (using Customer_ID)
Orders → Products (using Product_ID)
🔧 Skills Practiced
VLOOKUP
XLOOKUP
Creating relational datasets
📈 Example Formula Used

Customer Name:
=VLOOKUP(TRIM([@[Customer_id]]), Customers!A, 2, FALSE)
