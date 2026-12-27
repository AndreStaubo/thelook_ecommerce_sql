# thelook_ecommerce_sql
SQL analysis with thelook_ecommerce dataset in BigQuery

# Q1 - Preview user tables
A1 - Shows first ten
```
SELECT *
FROM `bigquery-public-data.thelook_ecommerce.users`
LIMIT 10;
```

# Q2 - How many users are in the US?
A2 - 22717
```
Select DISTINCT Country
FROM `bigquery-public-data.thelook_ecommerce.users`;

Select COUNT(country)
FROM `bigquery-public-data.thelook_ecommerce.users`
WHERE Country = "United States";
```

# Q3 - What country had the most users?
A3 - China
```
SELECT country, COUNT(*) AS countrynumb
FROM `bigquery-public-data.thelook_ecommerce.users`
GROUP BY country
Order By countrynumb DESC;
```

# Q4 - Which status has the most orders?
A4 - Shipped
```
SELECT DISTINCT (status)
FROM `bigquery-public-data.thelook_ecommerce.orders`;

SELECT status, COUNT(*) AS ordernumb
FROM `bigquery-public-data.thelook_ecommerce.orders`
GROUP BY status
ORDER BY ordernumb DESC;
```

# Q5 - Which country placed the most orders?
A5 - China
```
SELECT
  u.country,
  COUNT(*) AS orders
FROM `bigquery-public-data.thelook_ecommerce.users` u
JOIN `bigquery-public-data.thelook_ecommerce.orders` o
  ON o.user_id = u.id
GROUP BY u.country
ORDER BY orders DESC;
```

# Q6 - What are the top ten products sold?
A6 - Wrangler Men's Premium Performance Cowboy Cut Jean was number 1
```
SELECT
  p.name,
  COUNT(*) AS sold
FROM `bigquery-public-data.thelook_ecommerce.order_items` oi
JOIN `bigquery-public-data.thelook_ecommerce.products` p
  ON oi.product_id = p.id
GROUP BY p.name
ORDER BY sold DESC
LIMIT 10;
```

# Q7 - What category sold the most?
A7 - Intimates
```
SELECT
  p.category,
  COUNT(*) AS cat_sold
FROM `bigquery-public-data.thelook_ecommerce.order_items` oi
JOIN `bigquery-public-data.thelook_ecommerce.products` p
  ON oi.product_id = p.id
GROUP BY p.category
ORDER BY cat_sold DESC
LIMIT 10;
```

# Q8 - Which category brings the most revenue?
A8 - Outwear and Coats
```
SELECT
  p.category,
  SUM(sale_price) AS Rev
FROM `bigquery-public-data.thelook_ecommerce.order_items` oi
JOIN `bigquery-public-data.thelook_ecommerce.products` p
  ON oi.product_id = p.id
GROUP BY p.category
ORDER BY rev DESC
LIMIT 10;
```

# Q9 - What is the average price of sold items?
A9 - $59.49
```
SELECT ROUND(AVG(sale_price), 2) AS avg_sale_price
FROM `bigquery-public-data.thelook_ecommerce.order_items`;
```

# Q10 - Who are the top 10 customers?
A10 - Brain Scott was first
```
Select SUM(oi.sale_price) AS spent, u.id, u.first_name, u.last_name
FROM `bigquery-public-data.thelook_ecommerce.order_items` oi JOIN `bigquery-public-data.thelook_ecommerce.users` u ON oi.user_id = u.id
GROUP BY u.id, u.first_name, u.last_name
ORDER BY spent DESC
LIMIT 10;
```

# Q11 - How does sales split into cheap, mid and pricey?
A11 -
1 mid 91575
2 cheap 47989
3 pricey 41930
```
SELECT
  CASE
    WHEN sale_price < 25 THEN 'cheap'
    WHEN sale_price < 75 THEN 'mid'
    ELSE 'pricey'
  END AS price_group,
  COUNT(*) AS items
FROM `bigquery-public-data.thelook_ecommerce.order_items`
GROUP BY price_group
ORDER BY items DESC;
```

# Q12 - What are the top products for each category?
A12 - Ray Bans was first
```
WITH product_sales AS (
  SELECT
    p.category,
    p.name,
    COUNT(*) AS sold
  FROM `bigquery-public-data.thelook_ecommerce.order_items` oi
  JOIN `bigquery-public-data.thelook_ecommerce.products` p
    ON oi.product_id = p.id
  GROUP BY p.category, p.name
)
SELECT
  category,
  name,
  sold,
  RANK() OVER (PARTITION BY category ORDER BY sold DESC) AS rank_in_category
FROM product_sales
ORDER BY category, rank_in_category;
```
