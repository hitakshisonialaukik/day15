# Day 15 — SQL Functions

## Learning Objective

Understand and apply SQL functions to clean, transform, manipulate, and analyse business data. Learn how to handle missing values, work with dates and strings, and perform business calculations using SQL.

---

## 1. What are SQL Functions?

SQL Functions are predefined operations used to perform calculations, manipulate data, and transform query results.

They help Data Analysts:
- Clean messy datasets.
- Format text and dates.
- Handle missing values.
- Calculate business metrics.
- Prepare data for reporting and analysis.

SQL functions are commonly divided into:
- String Functions
- Numeric Functions
- Date Functions
- Aggregate Functions
- NULL Handling Functions

---

## 2. String Functions

String Functions are used to manipulate and transform text data stored in database columns.

### UPPER()

Converts all characters into uppercase.

```sql
SELECT UPPER(customer_name) AS name_upper
FROM customers;
```

**Example:** rahul becomes RAHUL.

**Business Use:** Standardising customer names and text values.

### LOWER()

Converts all characters into lowercase.

```sql
SELECT LOWER(customer_name) AS name_lower
FROM customers;
```

**Business Use:** Making text comparisons consistent.

### LENGTH()

Returns the number of characters in a string. Function names may differ across database systems.

```sql
SELECT customer_name, LENGTH(customer_name) AS name_length
FROM customers;
```

**Business Use:** Identifying unusually short or long text values.

### TRIM()

Removes leading and trailing spaces from text.

```sql
SELECT TRIM(customer_name) AS clean_name
FROM customers;
```

**Business Use:** Cleaning unwanted spaces in customer records.

### CONCAT()

Combines two or more strings into one string.

```sql
SELECT CONCAT(first_name, ' ', last_name) AS full_name
FROM customers;
```

**Business Use:** Combining first and last names into a full name.

---

## 3. Date Functions

Date Functions are used to extract, format, compare, and calculate dates.

They are especially useful for analysing sales trends and customer activity.

### CURRENT_DATE

Returns the current date.

```sql
SELECT CURRENT_DATE;
```

### Extracting Year

```sql
SELECT EXTRACT(YEAR FROM order_date) AS order_year
FROM orders;
```

### Extracting Month

```sql
SELECT EXTRACT(MONTH FROM order_date) AS order_month
FROM orders;
```

### Date Difference

Calculates the difference between two dates. The exact syntax depends on the database.

Example in MySQL:

```sql
SELECT DATEDIFF(CURRENT_DATE, order_date) AS days_since_order
FROM orders;
```

**Business Use:**
- Monthly sales analysis.
- Yearly revenue reports.
- Customer purchase history.
- Identifying inactive customers.
- Analysing order delivery time.

---

## 4. NULL Handling

NULL represents missing, unknown, or unavailable data in a database.

It is different from:
- Zero (0)
- Empty String ('')
- Blank spaces

### IS NULL

Checks whether a column contains NULL values.

```sql
SELECT *
FROM customers
WHERE phone_number IS NULL;
```

### IS NOT NULL

Returns records where a column has a value.

```sql
SELECT *
FROM customers
WHERE phone_number IS NOT NULL;
```

### Why NULL Handling Matters

Real-world business datasets often contain missing information.

For example:
- Missing customer phone numbers.
- Unknown customer locations.
- Unavailable product prices.
- Missing transaction details.

Analysts must identify and handle missing values carefully before performing analysis.

---

## 5. COALESCE()

COALESCE() returns the first non-NULL value from a list of expressions.

### Example:

```sql
SELECT
    customer_name,
    COALESCE(city, 'Unknown') AS customer_city
FROM customers;
```

If the city value is NULL, the query displays Unknown.

### Multiple Values Example:

```sql
SELECT COALESCE(NULL, NULL, 'Indore', 'Bhopal') AS result;
```

Output:

```text
Indore
```

**Business Use:** Replace missing values in query results with meaningful default values.

---

## 6. Conditional Logic Using CASE

CASE applies conditions to data and returns values based on those conditions.

It works similarly to if-elif-else statements in Python.

### Example: Customer Classification

```sql
SELECT
    customer_name,
    age,
    CASE
        WHEN age < 25 THEN 'Young'
        WHEN age BETWEEN 25 AND 40 THEN 'Adult'
        ELSE 'Senior'
    END AS customer_category
FROM customers;
```

**Business Use:**
- Customer segmentation.
- Sales categorisation.
- Employee classification.
- Business reporting.

---

## 7. Numeric Functions

Numeric functions perform mathematical operations on numeric values.

### ROUND()

Rounds a number to a specified number of decimal places.

```sql
SELECT ROUND(125.678, 2) AS rounded_value;
```

Output: 125.68

### ABS()

Returns the absolute value of a number.

```sql
SELECT ABS(-500) AS result;
```

Output: 500

### CEIL() and FLOOR()

- CEIL() returns the smallest integer greater than or equal to a number.
- FLOOR() returns the largest integer less than or equal to a number.

```sql
SELECT CEIL(12.3), FLOOR(12.8);
```

**Business Use:** Financial calculations, price analysis, and numerical data processing.

---

## 8. Business Calculations Using SQL

SQL can calculate important business metrics directly from database records.

### Total Product Revenue

Revenue = Quantity × Unit Price

```sql
SELECT
    product_id,
    quantity,
    unit_price,
    quantity * unit_price AS total_revenue
FROM order_items;
```

### Discount Calculation

```sql
SELECT
    product_name,
    price,
    discount,
    price - (price * discount / 100) AS final_price
FROM products;
```

### Profit Calculation

Profit = Selling Price − Cost Price

```sql
SELECT
    product_name,
    selling_price,
    cost_price,
    selling_price - cost_price AS profit
FROM products;
```

### Profit Margin

Profit Margin = (Profit / Revenue) × 100

```sql
SELECT
    product_name,
    ROUND(
        (selling_price - cost_price) * 100.0 / NULLIF(selling_price, 0),
        2
    ) AS profit_margin
FROM products;
```

NULLIF() returns NULL when its two arguments are equal, helping prevent division by zero.

**Business Use:**
- Revenue analysis.
- Profit calculation.
- Discount analysis.
- Product performance.
- Financial reporting.

---

## 9. Practical Business Analysis Tasks

1. Convert customer names into uppercase and lowercase
