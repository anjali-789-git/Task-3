
🌐 Basic SELECT Queries – Detailed Description

These queries are used to retrieve specific data from a single table or apply filters and sorting using clauses like WHERE, ORDER BY, and LIMIT.


---

✅ 1. Basic SELECT All Columns

SELECT * FROM Customers;

🔍 Explanation:

Fetches all columns and all rows from the Customers table.

* is a wildcard for "all columns."

Use case: Quickly inspect full data in a table.



---

✅ 2. SELECT Specific Columns

SELECT Name, City FROM Customers;

🔍 Explanation:

Retrieves only the Name and City columns from Customers.

More efficient than using * when only a few columns are needed.



---

✅ 3. SELECT with WHERE Clause

SELECT * FROM Customers WHERE City = 'Mumbai';

🔍 Explanation:

Filters results to include only those customers who live in Mumbai.

WHERE clause is used for filtering.



---

✅ 4. SELECT with AND / OR Conditions

SELECT * FROM Customers WHERE City = 'Mumbai' AND Age > 25;

SELECT * FROM Customers WHERE City = 'Hyderabad' OR City = 'Delhi';

🔍 Explanation:

AND: Both conditions must be true (Mumbai and Age > 25).

OR: Either condition can be true (Hyderabad or Delhi).



---

✅ 5. SELECT with LIKE (Pattern Matching)

SELECT * FROM Customers WHERE Name LIKE 'S%';

🔍 Explanation:

Fetches customers whose names start with 'S'.

% is a wildcard: S% means any name starting with "S".



---

✅ 6. SELECT with BETWEEN

SELECT * FROM Customers WHERE Age BETWEEN 20 AND 30;

🔍 Explanation:

Returns customers with Age between 20 and 30, inclusive.



---

✅ 7. SELECT with ORDER BY

SELECT * FROM Customers ORDER BY Name ASC;

SELECT * FROM Customers ORDER BY Age DESC;

🔍 Explanation:

ORDER BY is used to sort the result.

ASC = ascending (default), DESC = descending.

Can be sorted by any column.



---

✅ 8. SELECT with LIMIT

SELECT * FROM Customers LIMIT 5;

🔍 Explanation:

Retrieves only the first 5 rows from the result set.

Useful for previewing or pagination.



---


Here is a detailed explanation of all the SQL SELECT queries provided above, each describing how data is retrieved from multiple tables using different types of JOINs.


---

✅ Query 1: Get Customer Name, Order ID, and Order Date

SELECT 
    Customers.Name AS CustomerName,
    Orders.OrderID,
    Orders.OrderDate
FROM 
    Customers
JOIN 
    Orders ON Customers.CustomerID = Orders.CustomerID;

🔍 Explanation:

Tables Involved: Customers, Orders

Join Type: INNER JOIN (default JOIN)

Purpose: Fetch the name of the customer along with their order ID and order date.

JOIN Condition: Matches rows in Orders where Orders.CustomerID = Customers.CustomerID.

AS is used to rename the output column (Customers.Name as CustomerName).


💡 Result:

Each row in the result shows which customer placed which order and on what date.


---

✅ Query 2: Get Product Name, Quantity Ordered, and Order ID

SELECT 
    Products.ProductName,
    OrderDetails.Quantity,
    OrderDetails.OrderID
FROM 
    OrderDetails
JOIN 
    Products ON OrderDetails.ProductID = Products.ProductID;

🔍 Explanation:

Tables Involved: OrderDetails, Products

Purpose: Show each product in every order along with the quantity.

JOIN Condition: Combines data where the product in OrderDetails matches a product in the Products table.


💡 Result:

Each row represents a product that was ordered, showing its name, quantity, and order ID.


---

✅ Query 3: Full Order Info (Customer Name, Product Name, Quantity, Total Price)

SELECT 
    Customers.Name AS CustomerName,
    Orders.OrderID,
    Products.ProductName,
    OrderDetails.Quantity,
    (OrderDetails.Quantity * OrderDetails.Price) AS TotalPrice
FROM 
    Customers
JOIN 
    Orders ON Customers.CustomerID = Orders.CustomerID
JOIN 
    OrderDetails ON Orders.OrderID = OrderDetails.OrderID
JOIN 
    Products ON OrderDetails.ProductID = Products.ProductID;

🔍 Explanation:

Tables Involved: Customers, Orders, OrderDetails, Products

Purpose: Provide detailed information for each order:

Who ordered

What they ordered

How many

Total cost per item


Calculation: (Quantity * Price) calculates the total price for each product in the order.


💡 Result:

A comprehensive table showing all the necessary data about each order.


---

✅ Query 4: Category-wise Product List

SELECT 
    Categories.CategoryName,
    Products.ProductName
FROM 
    ProductCategory
JOIN 
    Categories ON ProductCategory.CategoryID = Categories.CategoryID
JOIN 
    Products ON ProductCategory.ProductID = Products.ProductID;

🔍 Explanation:

Tables Involved: ProductCategory, Categories, Products

Purpose: List all products along with their respective category names.

Many-to-Many Handling: Since a product can belong to multiple categories and vice versa, a junction table ProductCategory is used to map them.

JOINs:

ProductCategory to Categories on CategoryID

ProductCategory to Products on ProductID



💡 Result:

Shows each product with the category or categories it belongs to.


---

🧠 Final Notes

🔗 Types of Joins Used:

All examples use INNER JOIN, which means only matching records from both tables are shown.

If you wanted all customers even if they haven't ordered, you’d use LEFT JOIN.


🧰 Tools You Can Use:

DB Browser for SQLite

MySQL Workbench

phpMyAdmin

Online platforms like SQL Fiddle or db-fiddle.com



---


🎯 Outcome :

> “Clear understanding of how to retrieve data”



✅ Learn to extract data using SELECT.

✅ Understand filters (WHERE, AND, OR, LIKE, BETWEEN).

✅ Learn sorting and limits.

✅ Progress to JOINs for working with relational tables.



