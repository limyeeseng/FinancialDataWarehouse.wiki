## 1. Source Database Setup

### 1.1. Create Source Database for Financial Transactions
```sql
CREATE DATABASE financial_transactions_db;
```

### 2.2. Use Source Database
```sql
USE financial_transactions_db;
```
## 2. SQL Server Setup

### 2.1. Create Financial Transactions Table
```sql
CREATE TABLE financial_transactions (
    transaction_id INT PRIMARY KEY,
    customer_id INT,
    supplier_name VARCHAR(50),
    transaction_date DATE,
    amount DECIMAL(10, 2),
    currency VARCHAR(10)
);
```

### 2.2. Insert Sample Data into Financial Transactions Table
```sql
DECLARE @counter INT = 1;

WHILE @counter <= 1000000
BEGIN
    INSERT INTO financial_transactions (transaction_id, customer_id, supplier_name, transaction_date, amount, currency)
    VALUES
        (@counter, (101 + (@counter % 1000)), 
         CASE 
            WHEN @counter % 3 = 0 THEN 'ABC Corp'
            WHEN @counter % 3 = 1 THEN 'XYZ Ltd'
            ELSE 'Global Inc'
         END,
         DATEADD(DAY, @counter % 365, '2024-01-01'),
         ROUND(RAND() * 10000, 2),
         CASE 
            WHEN @counter % 4 = 0 THEN 'USD'
            WHEN @counter % 4 = 1 THEN 'EUR'
            ELSE 'GBP'
         END);
    SET @counter = @counter + 1;
END;
```

### 2.3. Create Customer Details Table
```sql
CREATE TABLE customer_details (
    customer_id INT PRIMARY KEY,
    customer_name VARCHAR(50),
    email VARCHAR(100),
    phone VARCHAR(20)
);
```

### 2.4. Insert Sample Data into Customer Details Table
```sql
DECLARE @customer_id INT = 101;

WHILE @customer_id <= 1100
BEGIN
    INSERT INTO customer_details (customer_id, customer_name, email, phone)
    VALUES
        (@customer_id, CONCAT('Customer ', @customer_id), CONCAT('customer', @customer_id, '@example.com'), 
        CONCAT('123-456-', RIGHT('0000' + CAST(@customer_id AS VARCHAR(4)), 4)));
    SET @customer_id = @customer_id + 1;
END;
```

## 3. Data Warehouse Setup

### 3.1. Create Data Warehouse Database
```sql
CREATE DATABASE financial_data_warehouse;
```

### 3.2. Use Data Warehouse Database
```sql
USE financial_data_warehouse;
```

### 3.3. Create Financial Analysis Table in Data Warehouse
```sql
CREATE TABLE financial_analysis (
    transaction_id INT PRIMARY KEY,
    customer_name VARCHAR(50),
    supplier_name VARCHAR(50),
    transaction_date DATE,
    amount_usd DECIMAL(10, 2),
    supplier_phone VARCHAR(20)
);
```

