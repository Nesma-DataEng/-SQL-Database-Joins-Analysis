# SQL Database Joins Analysis 📊

Welcome to my third SQL project! In this project, I demonstrate how to use **SQL JOINs** to combine data from multiple tables based on a related column.

## Project Scenario 🛒
We have two related tables in our database:
1. `SALES`: Contains product info, amounts, and `Customer_ID`.
2. `CUSTOMERS`: Contains customer personal data and `Customer_ID`.

The goal is to retrieve a combined report showing the **Customer Name, Product, and Amount** together.

## SQL Query 💻
```sql
SELECT 
    SALES.PRODUCT, 
    SALES.AMOUNT, 
    CUSTOMERS.Customer_Name
FROM SALES
INNER JOIN CUSTOMERS 
ON SALES.Customer_ID = CUSTOMERS.Customer_ID;
