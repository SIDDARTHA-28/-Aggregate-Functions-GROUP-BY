# -Aggregate-Functions-GROUP-BY
Intern can analyze datasets statistically.
-- =============================================
-- Aggregation Queries: COUNT, SUM, AVG, MAX, MIN + GROUP BY
-- Goal: Statistical analysis of datasets
-- Sample DB: classicmodels (scale model cars sales)
-- Run in MySQL Workbench / PostgreSQL / BigQuery
-- =============================================

USE classicmodels;

-- 1. Basic COUNT: How many orders per customer?
-- Shows grouping and basic frequency analysis
SELECT 
    customerNumber,
    COUNT(*) AS order_count
FROM orders
GROUP BY customerNumber
ORDER BY order_count DESC
LIMIT 10;

-- 2. COUNT with HAVING: Customers with more than 5 orders
-- HAVING filters after grouping (WHERE filters before)
SELECT 
    customerNumber,
    COUNT(*) AS order_count
FROM orders
GROUP BY customerNumber
HAVING order_count > 5
ORDER BY order_count DESC;

-- 3. SUM: Total revenue (quantityOrdered * priceEach) per order
-- Useful for total sales analysis
SELECT 
    orderNumber,
    SUM(quantityOrdered * priceEach) AS total_order_value
FROM orderdetails
GROUP BY orderNumber
ORDER BY total_order_value DESC
LIMIT 10;

-- 4. SUM + GROUP BY: Total sales per customer
-- Statistical: Which customers generate the most revenue?
SELECT 
    o.customerNumber,
    c.customerName,
    ROUND(SUM(od.quantityOrdered * od.priceEach), 2) AS total_revenue
FROM orders o
JOIN orderdetails od ON o.orderNumber = od.orderNumber
JOIN customers c ON o.customerNumber = c.customerNumber
GROUP BY o.customerNumber, c.customerName
ORDER BY total_revenue DESC
LIMIT 10;

-- 5. AVG: Average order value per customer
-- Statistical insight: Typical spend per customer
SELECT 
    o.customerNumber,
    c.customerName,
    ROUND(AVG(od.quantityOrdered * od.priceEach), 2) AS avg_order_value
FROM orders o
JOIN orderdetails od ON o.orderNumber = od.orderNumber
JOIN customers c ON o.customerNumber = c.customerNumber
GROUP BY o.customerNumber, c.customerName
HAVING avg_order_value > 50  -- Example filter: higher-value customers
ORDER BY avg_order_value DESC;

-- 6. MIN / MAX: Earliest and latest order date per customer
-- Useful for customer lifecycle analysis
SELECT 
    customerNumber,
    MIN(orderDate) AS first_order,
    MAX(orderDate) AS last_order
FROM orders
GROUP BY customerNumber
ORDER BY first_order;

-- 7. Combined stats: Orders summary per product line
-- Statistical overview: Sales performance by category
SELECT 
    p.productLine,
    COUNT(DISTINCT o.orderNumber) AS num_orders,
    SUM(od.quantityOrdered) AS total_units_sold,
    ROUND(SUM(od.quantityOrdered * od.priceEach), 2) AS total_revenue,
    ROUND(AVG(od.priceEach), 2) AS avg_price,
    MIN(od.priceEach) AS min_price,
    MAX(od.priceEach) AS max_price
FROM orderdetails od
JOIN products p ON od.productCode = p.productCode
JOIN orders o ON od.orderNumber = o.orderNumber
GROUP BY p.productLine
ORDER BY total_revenue DESC;

-- 8. Advanced: Customers with above-average revenue
-- Uses subquery for statistical comparison
SELECT 
    c.customerName,
    ROUND(SUM(od.quantityOrdered * od.priceEach), 2) AS total_revenue
FROM customers c
JOIN orders o ON c.customerNumber = o.customerNumber
JOIN orderdetails od ON o.orderNumber = od.orderNumber
GROUP BY c.customerName
HAVING total_revenue > (
    SELECT AVG(total)
    FROM (
        SELECT SUM(od2.quantityOrdered * od2.priceEach) AS total
        FROM orderdetails od2
        GROUP BY od2.orderNumber
    ) sub
)
ORDER BY total_revenue DESC;
