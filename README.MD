## Commerce SQL  Queries

This project contains essential SQL queries for generating reports from a commerce/sales database.  
The database includes the following tables: `Category`, `Product`, `Customer`, `Order`, `Order_Details`.

### ERD
 ![ERD](./images/ERD.png)

### 1. Daily Revenue Report  
Generate the total revenue for a specific date.

```sql
SELECT 
    order_date,
    SUM(total_amount) AS daily_revenue
FROM `Order`
WHERE order_date = '2025-01-15'   -- Replace with the desired date
GROUP BY order_date;
```


### 2. Monthly Top-Selling Products

Retrieve the best-selling products in a specific month.

```sql
SELECT 
    p.product_id,
    p.name AS product_name,
    SUM(od.quantity) AS total_quantity_sold
FROM Order_Details od
JOIN Product p ON od.product_id = p.product_id
JOIN `Order` o ON od.order_id = o.order_id
WHERE MONTH(o.order_date) = 1      -- Month
  AND YEAR(o.order_date) = 2025    -- Year
GROUP BY p.product_id, p.name
ORDER BY total_quantity_sold DESC;
```
### 3. Customers Spending More Than $500 in the Past Month

Retrieve customers who placed orders totaling more than $500 in the last 30 days.
```sql

SELECT 
    c.customer_id,
    CONCAT(c.first_name, ' ', c.last_name) AS customer_name,
    SUM(o.total_amount) AS total_spent
FROM Customer c
JOIN `Order` o ON c.customer_id = o.customer_id
WHERE o.order_date >= DATE_SUB(CURDATE(), INTERVAL 1 MONTH)
GROUP BY c.customer_id, customer_name
HAVING SUM(o.total_amount) > 500
ORDER BY total_spent DESC;
