🚀 DATA TRANSFORMER

Advanced SQL Project | MySQL Workbench

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=24&duration=3000&pause=1000&color=36BCF7&center=true&vCenter=true&width=650&lines=Welcome+to+Data+Transformer;Advanced+SQL+Operations;Joins+%7C+Subqueries+%7C+Window+Functions;Transforming+Data+into+Insights!" />
</p><p align="center">
  <img src="https://img.shields.io/badge/SQL-Advanced-blue?style=for-the-badge&logo=mysql" />
  <img src="https://img.shields.io/badge/Database-MySQL-orange?style=for-the-badge&logo=mysql" />
  <img src="https://img.shields.io/badge/Tool-MySQL_Workbench-blue?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Queries-17-success?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge" />
</p>---

📌 1. Project Overview

Data Transformer is an advanced SQL project designed to demonstrate practical database management, data transformation, and data analysis using MySQL.

This project simulates a Corporate Data Analysis System with three major modules:

1. Customer Information Management
2. Sales Transaction Processing
3. Employee Performance Data

The project demonstrates how SQL can be used to retrieve, manipulate, transform, and analyze relational data for reporting and business analysis.

🎯 2. Project Objectives

- Understand relational database management.
- Create and manage multiple related tables.
- Perform different JOIN operations.
- Retrieve information using Subqueries.
- Manipulate dates using SQL Date Functions.
- Transform text using String Functions.
- Calculate running totals using Window Functions.
- Rank transactions using RANK().
- Categorize information using CASE Expressions.
- Develop practical SQL problem-solving skills.

🛠️ 3. Technologies Used

Technology| Purpose
MySQL 8.0+| Database management
MySQL Workbench| SQL development and execution
SQL| Data manipulation and analysis
GitHub| Project hosting
Markdown| Project documentation
Mermaid| Database and process flowcharts

---

🏗️ 4. Project Architecture

The project contains three main database tables:

- Customers
- Orders
- Employees

Database Architecture Flowchart

### Database Architecture Flowchart

```mermaid
flowchart TD
    A["Data Transformer"] --> B["DataTransformer Database"]

    B --> C["Customers Table"]
    B --> D["Orders Table"]
    B --> E["Employees Table"]

    C --> F["CustomerID Primary Key"]
    D --> G["OrderID Primary Key"]
    D --> H["CustomerID Foreign Key"]
    E --> I["EmployeeID Primary Key"]

    H --> C
```
Database Relationship


   ### Database Relationship Flowchart

```mermaid
flowchart TD
    A["Customers Table"] -->|CustomerID| B["Orders Table"]
    B -->|CustomerID Foreign Key| C["Customers.CustomerID Primary Key"]

    D["Employees Table"]
    E["EmployeeID Primary Key"] --> D

    style A fill:#dbeafe,stroke:#2563eb
    style B fill:#dcfce7,stroke:#16a34a
    style D fill:#fef3c7,stroke:#d97706
```

🗄️ 5. Database Design

Database Name: "DataTransformer"

5.1 Customers Table

Stores customer information.

Column| Data Type| Description
CustomerID| INT| Primary Key
FirstName| VARCHAR(50)| Customer first name
LastName| VARCHAR(50)| Customer surname
Email| VARCHAR(100)| Customer email
RegistrationDate| DATE| Registration date

Sample Data

CustomerID| FirstName| LastName
1| Dhara| Zala
2| Khushi| Shah

5.2 Orders Table

Stores customer sales transactions.

Column| Data Type| Description
OrderID| INT| Primary Key
CustomerID| INT| Foreign Key
OrderDate| DATE| Order date
TotalAmount| DECIMAL(10,2)| Order amount

Sample Data

OrderID| CustomerID| OrderDate| TotalAmount
101| 1| 2023-07-01| 150.50
102| 2| 2023-07-03| 200.75

5.3 Employees Table

Stores employee and salary information.

Column| Data Type| Description
EmployeeID| INT| Primary Key
FirstName| VARCHAR(50)| Employee first name
LastName| VARCHAR(50)| Employee surname
Department| VARCHAR(50)| Department
HireDate| DATE| Hiring date
Salary| DECIMAL(10,2)| Employee salary

Sample Data

EmployeeID| FirstName| LastName| Department| HireDate| Salary
1| Dhara| Zala| Sales| 2020-01-15| 50000
2| Khushi| Shah| HR| 2021-03-20| 55000

---

💻 6. SQL Queries Implementation

This project implements all 17 SQL requirements.

PART A — JOIN OPERATIONS

Query 1: INNER JOIN

Objective: Retrieve all orders and customer details where matching records exist.

SELECT
    Customers.CustomerID,
    Customers.FirstName,
    Customers.LastName,
    Orders.OrderID,
    Orders.OrderDate,
    Orders.TotalAmount
FROM Customers
INNER JOIN Orders
ON Customers.CustomerID = Orders.CustomerID;

Explanation:

- INNER JOIN combines matching records from both tables.
- CustomerID is the common column.
- Only matching customers and orders are returned.

Query 2: LEFT JOIN

Objective: Retrieve all customers and their corresponding orders, if any.

SELECT
    Customers.CustomerID,
    Customers.FirstName,
    Customers.LastName,
    Orders.OrderID,
    Orders.OrderDate,
    Orders.TotalAmount
FROM Customers
LEFT JOIN Orders
ON Customers.CustomerID = Orders.CustomerID;

Explanation:

- LEFT JOIN returns every record from Customers.
- Matching orders are displayed.
- Customers without orders would have NULL order values.

Query 3: RIGHT JOIN

Objective: Retrieve all orders and their corresponding customer details.

SELECT
    Orders.OrderID,
    Orders.OrderDate,
    Orders.TotalAmount,
    Customers.CustomerID,
    Customers.FirstName,
    Customers.LastName
FROM Customers
RIGHT JOIN Orders
ON Customers.CustomerID = Orders.CustomerID;

Explanation:

- RIGHT JOIN returns all records from Orders.
- Matching customer details are displayed.
- Orders without matching customers would still appear.

Query 4: FULL OUTER JOIN

Objective: Retrieve all customers and all orders regardless of matching records.

MySQL Note: MySQL does not directly support FULL OUTER JOIN. We use LEFT JOIN and RIGHT JOIN with UNION ALL to achieve equivalent behavior.

SELECT
    Customers.CustomerID,
    Customers.FirstName,
    Customers.LastName,
    Orders.OrderID,
    Orders.OrderDate,
    Orders.TotalAmount
FROM Customers
LEFT JOIN Orders
ON Customers.CustomerID = Orders.CustomerID

UNION ALL

SELECT
    Customers.CustomerID,
    Customers.FirstName,
    Customers.LastName,
    Orders.OrderID,
    Orders.OrderDate,
    Orders.TotalAmount
FROM Customers
RIGHT JOIN Orders
ON Customers.CustomerID = Orders.CustomerID
WHERE Customers.CustomerID IS NULL;

Explanation:

- LEFT JOIN retrieves all customers.
- RIGHT JOIN retrieves orders.
- WHERE condition selects unmatched orders.
- UNION ALL combines both results.

---

PART B — SUBQUERIES

Query 5: Customers with Above-Average Orders

Objective: Find customers who have placed orders worth more than the average order amount.

SELECT
    Customers.CustomerID,
    Customers.FirstName,
    Customers.LastName,
    Orders.OrderID,
    Orders.TotalAmount
FROM Customers
INNER JOIN Orders
ON Customers.CustomerID = Orders.CustomerID
WHERE Orders.TotalAmount > (
    SELECT AVG(TotalAmount)
    FROM Orders
);

Explanation:

- AVG() calculates the average order amount.
- The subquery executes first.
- The outer query returns orders greater than the calculated average.

Expected Result: Khushi Shah — 200.75.

Query 6: Employees with Above-Average Salary

Objective: Retrieve employees whose salaries are greater than the average employee salary.

SELECT
    EmployeeID,
    FirstName,
    LastName,
    Department,
    Salary
FROM Employees
WHERE Salary > (
    SELECT AVG(Salary)
    FROM Employees
);

Explanation:

- The subquery calculates average salary.
- The main query compares employee salaries against the average.
- Only above-average salaries are returned.

Expected Result: Khushi Shah — 55000.

---

PART C — DATE FUNCTIONS

Query 7: Extract Year and Month

Objective: Extract the year and month from OrderDate.

SELECT
    OrderID,
    OrderDate,
    YEAR(OrderDate) AS OrderYear,
    MONTH(OrderDate) AS OrderMonth
FROM Orders;

Explanation:

- YEAR() extracts the year.
- MONTH() extracts the month number.
- Both values are displayed separately.

Expected Result: 2023 and 7.

Query 8: Calculate Difference Between Two Dates

Objective: Calculate the number of days between OrderDate and the current date.

SELECT
    OrderID,
    OrderDate,
    CURDATE() AS CurrentDate,
    DATEDIFF(CURDATE(), OrderDate) AS DaysDifference
FROM Orders;

Explanation:

- CURDATE() returns the current date.
- DATEDIFF() calculates the difference in days.
- The result changes according to the current date.

Query 9: Format Order Date

Objective: Format OrderDate into a readable DD-MMM-YYYY format.

SELECT
    OrderID,
    OrderDate,
    DATE_FORMAT(
        OrderDate,
        '%d-%b-%Y'
    ) AS FormattedOrderDate
FROM Orders;

Explanation:

- DATE_FORMAT() converts date presentation.
- %d represents the day.
- %b represents abbreviated month.
- %Y represents the four-digit year.

Expected Result:

- 01-Jul-2023
- 03-Jul-2023

---

PART D — STRING MANIPULATION FUNCTIONS

Query 10: Concatenate FirstName and LastName

Objective: Combine FirstName and LastName into a FullName column.

SELECT
    CustomerID,
    FirstName,
    LastName,
    CONCAT(
        FirstName,
        ' ',
        LastName
    ) AS FullName
FROM Customers;

Explanation:

- CONCAT() combines strings.
- A space is added between first and last names.
- A new FullName column is generated.

Query 11: Replace Part of a String

Objective: Replace Dhara with Dharani in the FirstName output.

SELECT
    CustomerID,
    FirstName,
    REPLACE(
        FirstName,
        'Dhara',
        'Dharani'
    ) AS UpdatedFirstName
FROM Customers;

Explanation:

- REPLACE() substitutes a specified string.
- Dhara is displayed as Dharani.
- This SELECT statement does not permanently update the table.

Query 12: Convert FirstName to Uppercase and LastName to Lowercase

Objective: Transform names into uppercase and lowercase formats.

SELECT
    EmployeeID,
    FirstName,
    LastName,
    UPPER(FirstName) AS UpperFirstName,
    LOWER(LastName) AS LowerLastName
FROM Employees;

Explanation:

- UPPER() converts text into uppercase.
- LOWER() converts text into lowercase.

Query 13: Trim Extra Spaces from Email

Objective: Remove leading and trailing spaces from the Email field.

SELECT
    CustomerID,
    Email,
    TRIM(Email) AS CleanEmail
FROM Customers;

Explanation:

- TRIM() removes extra spaces from both ends.
- CleanEmail displays the cleaned result.
- Original table data is not modified.

---

PART E — WINDOW FUNCTIONS

Query 14: Calculate Running Total

Objective: Calculate the cumulative total of TotalAmount for each order.

SELECT
    OrderID,
    OrderDate,
    TotalAmount,
    SUM(TotalAmount) OVER (
        ORDER BY OrderDate, OrderID
        ROWS BETWEEN UNBOUNDED PRECEDING
        AND CURRENT ROW
    ) AS RunningTotal
FROM Orders;

Explanation:

- SUM() calculates cumulative order amounts.
- OVER() defines the window.
- ORDER BY arranges transactions chronologically.
- UNBOUNDED PRECEDING starts the calculation from the first row.
- CURRENT ROW includes the current transaction.

Expected Result:

OrderID| TotalAmount| RunningTotal
101| 150.50| 150.50
102| 200.75| 351.25

Query 15: Rank Orders Using RANK()

Objective: Rank orders based on TotalAmount.

SELECT
    OrderID,
    OrderDate,
    TotalAmount,
    RANK() OVER (
        ORDER BY TotalAmount DESC
    ) AS OrderRank
FROM Orders;

Explanation:

- RANK() assigns ranking to orders.
- DESC sorts the highest amount first.
- The highest order amount receives Rank 1.
- Equal values receive the same rank.

Expected Result:

OrderID| TotalAmount| OrderRank
102| 200.75| 1
101| 150.50| 2

---

PART F — CASE EXPRESSIONS

Query 16: Assign Discount Based on TotalAmount

Objective: Assign discounts according to order amount.

Business Rules:

- Greater than 1000 = 10% discount.
- Greater than 500 = 5% discount.
- Otherwise = 0% discount.

SELECT
    OrderID,
    TotalAmount,

    CASE
        WHEN TotalAmount > 1000
            THEN '10% Discount'
        WHEN TotalAmount > 500
            THEN '5% Discount'
        ELSE '0% Discount'
    END AS DiscountCategory,

    CASE
        WHEN TotalAmount > 1000
            THEN TotalAmount * 0.10
        WHEN TotalAmount > 500
            THEN TotalAmount * 0.05
        ELSE 0
    END AS DiscountAmount

FROM Orders;

Explanation:

- CASE evaluates multiple conditions.
- The first matching condition determines the discount.
- DiscountAmount calculates the actual discount value.

Current Sample Result: Both orders are below 500, so both receive 0% discount.

Query 17: Categorize Employee Salaries

Objective: Categorize employee salaries as High, Medium, or Low.

Assumed Salary Rules:

- Salary greater than or equal to 55000 = High.
- Salary greater than or equal to 50000 = Medium.
- Salary below 50000 = Low.

SELECT
    EmployeeID,
    FirstName,
    LastName,
    Department,
    Salary,

    CASE
        WHEN Salary >= 55000 THEN 'High'
        WHEN Salary >= 50000 THEN 'Medium'
        ELSE 'Low'
    END AS SalaryCategory

FROM Employees;

Explanation:

- CASE evaluates employee salary.
- Employees are assigned a salary category.
- The result helps classify employee compensation.

Expected Result:

Employee| Salary| Category
Dhara Zala| 50000| Medium
Khushi Shah| 55000| High

---

📊 7. SQL Concepts Covered

SQL Concept| Functions / Operations| Queries
JOIN Operations| INNER, LEFT, RIGHT, FULL equivalent| 1–4
Subqueries| AVG()| 5–6
Date Functions| YEAR, MONTH, DATEDIFF, CURDATE, DATE_FORMAT| 7–9
String Functions| CONCAT, REPLACE, UPPER, LOWER, TRIM| 10–13
Window Functions| SUM() OVER, RANK() OVER| 14–15
CASE Expressions| CASE WHEN THEN ELSE| 16–17

Query Execution Flowchart

flowchart TD
    A([Start]) --> B[Select Database]
    B --> C[Verify Tables]
    C --> D[Insert Sample Data]
    D --> E[Execute Query 1 to 4]
    E --> F[Execute Query 5 to 6]
    F --> G[Execute Query 7 to 9]
    G --> H[Execute Query 10 to 13]
    H --> I[Execute Query 14 to 15]
    I --> J[Execute Query 16 to 17]
    J --> K[Verify Results]
    K --> L[Save SQL Script]
    L --> M[Upload to GitHub]
    M --> N([Complete])

---



---

🏆 8. Project Conclusion

The Data Transformer SQL Project successfully covers 17 SQL tasks designed to improve practical knowledge of advanced SQL operations.

Through this project, the following skills are demonstrated:

- Relational database design and management.
- Data retrieval using JOIN operations.
- Advanced filtering using Subqueries.
- Date extraction and formatting.
- String manipulation and transformation.
- Analytical calculations using Window Functions.
- Data ranking using RANK().
- Conditional classification using CASE Expressions.

This project provides practical experience in transforming raw relational data into meaningful information for business reporting and analysis.

---

👩‍💻 Project Information
---

## 👩‍💻 Author

**Dhara padhariya**

- **Project Name:** Data Transformer
- **Repository:** data-transformer-sql
- **Technology:** MySQL
- **Tool:** MySQL Workbench
- **Project Type:** SQL-2 Assignment

---




<p align="center">
  <b>Thank You for Visiting My Project!</b>
</p><p align="center">
  
