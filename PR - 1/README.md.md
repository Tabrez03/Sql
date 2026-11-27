# E-Commerce Database Management System (SQL)

This repository contains SQL scripts for creating, populating, and querying a relational database for an e-commerce system. The database consists of four interconnected tables: `Customers`, `Orders`, `Products`, and `OrderDetails`.

---

## Database Schema Overview

* **Customers**: Stores customer profile information (`CustomerID`, `Name`, `Email`, `Address`).
* **Orders**: Tracks customer orders (`OrderID`, `CustomerID`, `OrderDate`, `TotalAmount`).
* **Products**: Manages product catalog and inventory (`ProductID`, `ProductName`, `Price`, `Stock`).
* **OrderDetails**: Links orders to specific products with quantities and subtotals (`OrderDetailID`, `OrderID`, `ProductID`, `Quantity`, `SubTotal`).

---

## Question 1: Customers Table

### Create Table
```sql
CREATE TABLE Customers (
    CustomerID INT PRIMARY KEY,
    Name VARCHAR(100),
    Email VARCHAR(100),
    Address VARCHAR(255)
);
```

### 1. Insert Sample Customers
```sql
INSERT INTO Customers (CustomerID, Name, Email, Address)
VALUES
(1, 'Tabrez', 'tabrez@gmail.com', 'Ahmedabad'),
(2, 'Chirag', 'chirag@gmail.com', 'Mumbai'),
(3, 'Dev', 'dev@gmail.com', 'Delhi'),
(4, 'Aakash', 'aakash@gmail.com', 'Surat'),
(5, 'Gaurang', 'gaurang@gmail.com', 'Rajkot');
```

### 2. Retrieve All Customer Details
```sql
SELECT * FROM Customers;
```

### 3. Update a Customer's Address
```sql
UPDATE Customers
SET Address = 'Bhavnagar'
WHERE CustomerID = 1;
```

### 4. Delete a Customer Using CustomerID
```sql
DELETE FROM Customers
WHERE CustomerID = 5;
```

### 5. Display All Customers Named 'Dev'
```sql
SELECT * FROM Customers
WHERE Name = 'Dev';
```

---

## Question 2: Orders Table

### Create Table
```sql
CREATE TABLE Orders (
    OrderID INT PRIMARY KEY,
    CustomerID INT,
    OrderDate DATE,
    TotalAmount DECIMAL(10,2),
    FOREIGN KEY (CustomerID) REFERENCES Customers(CustomerID)
);
```

### 1. Insert Sample Orders
```sql
INSERT INTO Orders (OrderID, CustomerID, OrderDate, TotalAmount)
VALUES
(101, 1, '2026-11-01', 1500.00),
(102, 2, '2026-11-05', 2500.00),
(103, 3, '2026-11-10', 3500.00),
(104, 4, '2026-11-15', 1200.00),
(105, 1, '2026-11-20', 4500.00);
```

### 2. Retrieve All Orders Made by a Specific Customer
```sql
SELECT *
FROM Orders
WHERE CustomerID = 1;
```

### 3. Update an Order's Total Amount
```sql
UPDATE Orders
SET TotalAmount = 3000.00
WHERE OrderID = 101;
```

### 4. Delete an Order Using OrderID
```sql
DELETE FROM Orders
WHERE OrderID = 105;
```

### 5. Retrieve Orders Placed in the Last 30 Days
```sql
SELECT *
FROM Orders
WHERE OrderDate >= CURDATE() - INTERVAL 30 DAY;
```

### 6. Retrieve Highest, Lowest, and Average Order Amount
```sql
SELECT
    MAX(TotalAmount) AS Highest_Amount,
    MIN(TotalAmount) AS Lowest_Amount,
    AVG(TotalAmount) AS Average_Amount
FROM Orders;
```

---

## Question 3: Products Table

### Create Table
```sql
CREATE TABLE Products (
    ProductID INT PRIMARY KEY,
    ProductName VARCHAR(100),
    Price DECIMAL(10,2),
    Stock INT
);
```

### 1. Insert Sample Products
```sql
INSERT INTO Products (ProductID, ProductName, Price, Stock)
VALUES
(1, 'Laptop', 55000.00, 10),
(2, 'Mobile', 15000.00, 20),
(3, 'Headphones', 1200.00, 15),
(4, 'Keyboard', 800.00, 0),
(5, 'Mouse', 500.00, 25);
```

### 2. Retrieve All Products Sorted by Price (Descending)
```sql
SELECT *
FROM Products
ORDER BY Price DESC;
```

### 3. Update the Price of a Specific Product
```sql
UPDATE Products
SET Price = 18000.00
WHERE ProductID = 2;
```

### 4. Delete Out-of-Stock Products
```sql
DELETE FROM Products
WHERE Stock = 0;
```

### 5. Retrieve Products Priced Between ₹500 and ₹2000
```sql
SELECT *
FROM Products
WHERE Price BETWEEN 500 AND 2000;
```

### 6. Retrieve Most Expensive and Cheapest Product Prices
```sql
SELECT
    MAX(Price) AS Highest_Price,
    MIN(Price) AS Lowest_Price
FROM Products;
```

---

## Question 4: OrderDetails Table

### Create Table
```sql
CREATE TABLE OrderDetails (
    OrderDetailID INT PRIMARY KEY,
    OrderID INT,
    ProductID INT,
    Quantity INT,
    SubTotal DECIMAL(10,2),
    FOREIGN KEY (OrderID) REFERENCES Orders(OrderID),
    FOREIGN KEY (ProductID) REFERENCES Products(ProductID)
);
```

### 1. Insert Sample Records
```sql
INSERT INTO OrderDetails (OrderDetailID, OrderID, ProductID, Quantity, SubTotal)
VALUES
(1, 101, 1001, 2, 110000.00),
(2, 102, 1002, 3, 45000.00),
(3, 103, 1003, 2, 2400.00),
(4, 104, 1004, 5, 4000.00),
(5, 105, 1005, 4, 2000.00);
```

### 2. Retrieve All Order Details for a Specific Order
```sql
SELECT *
FROM OrderDetails
WHERE OrderID = 101;
```

### 3. Calculate Total Revenue Generated from All Orders
```sql
SELECT SUM(SubTotal) AS Total_Revenue
FROM OrderDetails;
```

### 4. Retrieve Top 3 Most Ordered Products
```sql
SELECT ProductID, SUM(Quantity) AS Total_Quantity
FROM OrderDetails
GROUP BY ProductID
ORDER BY Total_Quantity DESC
LIMIT 3;
```

### 5. Count How Many Times a Specific Product Has Been Sold
```sql
SELECT ProductID, COUNT(*) AS Times_Sold
FROM OrderDetails
WHERE ProductID = 1001
GROUP BY ProductID;
```

---

## Notes & Execution Tips
* **Execution Order**: Run `CREATE TABLE` statements in the order presented (`Customers` $\rightarrow$ `Orders` $\rightarrow$ `Products` $\rightarrow$ `OrderDetails`) to satisfy foreign key constraints.
* **Foreign Key Alignment**: Note that in `OrderDetails`, the sample `ProductID` values (`1001`–`1005`) and deleted `OrderID` (`105`) must exist in `Products` and `Orders` respectively when executing with active foreign key enforcement.