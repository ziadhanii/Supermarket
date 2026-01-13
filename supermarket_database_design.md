# Supermarket Database Design

## Overview

This document outlines the database design for a supermarket management system, covering inventory, sales, customers, employees, and suppliers.

---

## Entity-Relationship Diagram (ERD)

```
┌─────────────┐       ┌─────────────┐       ┌─────────────┐
│  Supplier   │───────│   Product   │───────│  Category   │
└─────────────┘       └─────────────┘       └─────────────┘
                            │
                            │
                      ┌─────────────┐
                      │ OrderItem   │
                      └─────────────┘
                            │
┌─────────────┐       ┌─────────────┐       ┌─────────────┐
│  Customer   │───────│    Order    │───────│  Employee   │
└─────────────┘       └─────────────┘       └─────────────┘
                            │
                      ┌─────────────┐
                      │   Payment   │
                      └─────────────┘
```

---

## Tables

### 1. Categories

Stores product categories for organization.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| category_id | INT | PRIMARY KEY, AUTO_INCREMENT | Unique identifier |
| name | VARCHAR(100) | NOT NULL, UNIQUE | Category name |
| description | TEXT | NULL | Category description |
| created_at | DATETIME | DEFAULT CURRENT_TIMESTAMP | Record creation date |

```sql
CREATE TABLE Categories (
    category_id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100) NOT NULL UNIQUE,
    description TEXT,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

---

### 2. Suppliers

Stores information about product suppliers.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| supplier_id | INT | PRIMARY KEY, AUTO_INCREMENT | Unique identifier |
| name | VARCHAR(150) | NOT NULL | Supplier name |
| contact_person | VARCHAR(100) | NULL | Contact person name |
| email | VARCHAR(100) | NULL | Email address |
| phone | VARCHAR(20) | NULL | Phone number |
| address | TEXT | NULL | Full address |
| city | VARCHAR(50) | NULL | City |
| country | VARCHAR(50) | NULL | Country |
| is_active | BOOLEAN | DEFAULT TRUE | Active status |
| created_at | DATETIME | DEFAULT CURRENT_TIMESTAMP | Record creation date |

```sql
CREATE TABLE Suppliers (
    supplier_id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(150) NOT NULL,
    contact_person VARCHAR(100),
    email VARCHAR(100),
    phone VARCHAR(20),
    address TEXT,
    city VARCHAR(50),
    country VARCHAR(50),
    is_active BOOLEAN DEFAULT TRUE,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

---

### 3. Products

Stores all product information.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| product_id | INT | PRIMARY KEY, AUTO_INCREMENT | Unique identifier |
| barcode | VARCHAR(50) | UNIQUE | Product barcode |
| name | VARCHAR(200) | NOT NULL | Product name |
| description | TEXT | NULL | Product description |
| category_id | INT | FOREIGN KEY | Reference to category |
| supplier_id | INT | FOREIGN KEY | Reference to supplier |
| unit_price | DECIMAL(10,2) | NOT NULL | Selling price |
| cost_price | DECIMAL(10,2) | NOT NULL | Purchase cost |
| quantity_in_stock | INT | DEFAULT 0 | Current stock |
| reorder_level | INT | DEFAULT 10 | Minimum stock alert |
| unit | VARCHAR(20) | DEFAULT 'piece' | Unit of measurement |
| expiry_date | DATE | NULL | Expiration date |
| is_active | BOOLEAN | DEFAULT TRUE | Active status |
| created_at | DATETIME | DEFAULT CURRENT_TIMESTAMP | Record creation date |
| updated_at | DATETIME | ON UPDATE CURRENT_TIMESTAMP | Last update date |

```sql
CREATE TABLE Products (
    product_id INT PRIMARY KEY AUTO_INCREMENT,
    barcode VARCHAR(50) UNIQUE,
    name VARCHAR(200) NOT NULL,
    description TEXT,
    category_id INT,
    supplier_id INT,
    unit_price DECIMAL(10,2) NOT NULL,
    cost_price DECIMAL(10,2) NOT NULL,
    quantity_in_stock INT DEFAULT 0,
    reorder_level INT DEFAULT 10,
    unit VARCHAR(20) DEFAULT 'piece',
    expiry_date DATE,
    is_active BOOLEAN DEFAULT TRUE,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (category_id) REFERENCES Categories(category_id),
    FOREIGN KEY (supplier_id) REFERENCES Suppliers(supplier_id)
);
```

---

### 4. Customers

Stores customer information for loyalty programs.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| customer_id | INT | PRIMARY KEY, AUTO_INCREMENT | Unique identifier |
| first_name | VARCHAR(50) | NOT NULL | First name |
| last_name | VARCHAR(50) | NOT NULL | Last name |
| email | VARCHAR(100) | UNIQUE | Email address |
| phone | VARCHAR(20) | NULL | Phone number |
| address | TEXT | NULL | Full address |
| loyalty_points | INT | DEFAULT 0 | Accumulated points |
| membership_date | DATE | DEFAULT CURRENT_DATE | Registration date |
| is_active | BOOLEAN | DEFAULT TRUE | Active status |
| created_at | DATETIME | DEFAULT CURRENT_TIMESTAMP | Record creation date |

```sql
CREATE TABLE Customers (
    customer_id INT PRIMARY KEY AUTO_INCREMENT,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    email VARCHAR(100) UNIQUE,
    phone VARCHAR(20),
    address TEXT,
    loyalty_points INT DEFAULT 0,
    membership_date DATE DEFAULT (CURRENT_DATE),
    is_active BOOLEAN DEFAULT TRUE,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

---

### 5. Employees

Stores employee information.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| employee_id | INT | PRIMARY KEY, AUTO_INCREMENT | Unique identifier |
| first_name | VARCHAR(50) | NOT NULL | First name |
| last_name | VARCHAR(50) | NOT NULL | Last name |
| email | VARCHAR(100) | UNIQUE | Email address |
| phone | VARCHAR(20) | NULL | Phone number |
| position | VARCHAR(50) | NOT NULL | Job position |
| hire_date | DATE | NOT NULL | Employment start date |
| salary | DECIMAL(10,2) | NULL | Monthly salary |
| is_active | BOOLEAN | DEFAULT TRUE | Employment status |
| created_at | DATETIME | DEFAULT CURRENT_TIMESTAMP | Record creation date |

```sql
CREATE TABLE Employees (
    employee_id INT PRIMARY KEY AUTO_INCREMENT,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    email VARCHAR(100) UNIQUE,
    phone VARCHAR(20),
    position VARCHAR(50) NOT NULL,
    hire_date DATE NOT NULL,
    salary DECIMAL(10,2),
    is_active BOOLEAN DEFAULT TRUE,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

---

### 6. Orders

Stores sales transaction headers.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| order_id | INT | PRIMARY KEY, AUTO_INCREMENT | Unique identifier |
| customer_id | INT | FOREIGN KEY, NULL | Reference to customer |
| employee_id | INT | FOREIGN KEY | Reference to cashier |
| order_date | DATETIME | DEFAULT CURRENT_TIMESTAMP | Transaction date |
| subtotal | DECIMAL(12,2) | NOT NULL | Total before tax |
| tax_amount | DECIMAL(10,2) | DEFAULT 0 | Tax amount |
| discount_amount | DECIMAL(10,2) | DEFAULT 0 | Discount applied |
| total_amount | DECIMAL(12,2) | NOT NULL | Final total |
| status | ENUM | DEFAULT 'completed' | Order status |
| created_at | DATETIME | DEFAULT CURRENT_TIMESTAMP | Record creation date |

```sql
CREATE TABLE Orders (
    order_id INT PRIMARY KEY AUTO_INCREMENT,
    customer_id INT,
    employee_id INT NOT NULL,
    order_date DATETIME DEFAULT CURRENT_TIMESTAMP,
    subtotal DECIMAL(12,2) NOT NULL,
    tax_amount DECIMAL(10,2) DEFAULT 0,
    discount_amount DECIMAL(10,2) DEFAULT 0,
    total_amount DECIMAL(12,2) NOT NULL,
    status ENUM('pending', 'completed', 'cancelled', 'refunded') DEFAULT 'completed',
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (customer_id) REFERENCES Customers(customer_id),
    FOREIGN KEY (employee_id) REFERENCES Employees(employee_id)
);
```

---

### 7. Order_Items

Stores individual items in each order.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| order_item_id | INT | PRIMARY KEY, AUTO_INCREMENT | Unique identifier |
| order_id | INT | FOREIGN KEY | Reference to order |
| product_id | INT | FOREIGN KEY | Reference to product |
| quantity | INT | NOT NULL | Quantity purchased |
| unit_price | DECIMAL(10,2) | NOT NULL | Price at time of sale |
| discount | DECIMAL(10,2) | DEFAULT 0 | Item discount |
| line_total | DECIMAL(12,2) | NOT NULL | Total for this item |

```sql
CREATE TABLE Order_Items (
    order_item_id INT PRIMARY KEY AUTO_INCREMENT,
    order_id INT NOT NULL,
    product_id INT NOT NULL,
    quantity INT NOT NULL,
    unit_price DECIMAL(10,2) NOT NULL,
    discount DECIMAL(10,2) DEFAULT 0,
    line_total DECIMAL(12,2) NOT NULL,
    FOREIGN KEY (order_id) REFERENCES Orders(order_id),
    FOREIGN KEY (product_id) REFERENCES Products(product_id)
);
```

---

### 8. Payments

Stores payment information for orders.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| payment_id | INT | PRIMARY KEY, AUTO_INCREMENT | Unique identifier |
| order_id | INT | FOREIGN KEY | Reference to order |
| payment_method | ENUM | NOT NULL | Payment type |
| amount | DECIMAL(12,2) | NOT NULL | Amount paid |
| payment_date | DATETIME | DEFAULT CURRENT_TIMESTAMP | Payment date |
| reference_number | VARCHAR(100) | NULL | Transaction reference |

```sql
CREATE TABLE Payments (
    payment_id INT PRIMARY KEY AUTO_INCREMENT,
    order_id INT NOT NULL,
    payment_method ENUM('cash', 'credit_card', 'debit_card', 'mobile_payment') NOT NULL,
    amount DECIMAL(12,2) NOT NULL,
    payment_date DATETIME DEFAULT CURRENT_TIMESTAMP,
    reference_number VARCHAR(100),
    FOREIGN KEY (order_id) REFERENCES Orders(order_id)
);
```

---

### 9. Inventory_Transactions

Tracks stock movements.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| transaction_id | INT | PRIMARY KEY, AUTO_INCREMENT | Unique identifier |
| product_id | INT | FOREIGN KEY | Reference to product |
| transaction_type | ENUM | NOT NULL | Type of movement |
| quantity | INT | NOT NULL | Quantity changed |
| reference_id | INT | NULL | Related order/purchase ID |
| notes | TEXT | NULL | Additional notes |
| created_by | INT | FOREIGN KEY | Employee who recorded |
| created_at | DATETIME | DEFAULT CURRENT_TIMESTAMP | Transaction date |

```sql
CREATE TABLE Inventory_Transactions (
    transaction_id INT PRIMARY KEY AUTO_INCREMENT,
    product_id INT NOT NULL,
    transaction_type ENUM('purchase', 'sale', 'return', 'adjustment', 'damage') NOT NULL,
    quantity INT NOT NULL,
    reference_id INT,
    notes TEXT,
    created_by INT,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (product_id) REFERENCES Products(product_id),
    FOREIGN KEY (created_by) REFERENCES Employees(employee_id)
);
```

---

### 10. Purchase_Orders

Tracks orders made to suppliers.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| purchase_order_id | INT | PRIMARY KEY, AUTO_INCREMENT | Unique identifier |
| supplier_id | INT | FOREIGN KEY | Reference to supplier |
| order_date | DATE | NOT NULL | Order date |
| expected_delivery | DATE | NULL | Expected delivery date |
| total_amount | DECIMAL(12,2) | NOT NULL | Total order value |
| status | ENUM | DEFAULT 'pending' | Order status |
| created_by | INT | FOREIGN KEY | Employee who created |
| created_at | DATETIME | DEFAULT CURRENT_TIMESTAMP | Record creation date |

```sql
CREATE TABLE Purchase_Orders (
    purchase_order_id INT PRIMARY KEY AUTO_INCREMENT,
    supplier_id INT NOT NULL,
    order_date DATE NOT NULL,
    expected_delivery DATE,
    total_amount DECIMAL(12,2) NOT NULL,
    status ENUM('pending', 'approved', 'received', 'cancelled') DEFAULT 'pending',
    created_by INT,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (supplier_id) REFERENCES Suppliers(supplier_id),
    FOREIGN KEY (created_by) REFERENCES Employees(employee_id)
);
```

---

## Relationships Summary

| Relationship | Type | Description |
|--------------|------|-------------|
| Category → Products | One-to-Many | One category has many products |
| Supplier → Products | One-to-Many | One supplier provides many products |
| Customer → Orders | One-to-Many | One customer can have many orders |
| Employee → Orders | One-to-Many | One employee can process many orders |
| Order → Order_Items | One-to-Many | One order contains many items |
| Product → Order_Items | One-to-Many | One product can be in many orders |
| Order → Payments | One-to-Many | One order can have multiple payments |
| Supplier → Purchase_Orders | One-to-Many | One supplier receives many purchase orders |

---

## Indexes (Recommended)

```sql
-- Performance indexes
CREATE INDEX idx_products_category ON Products(category_id);
CREATE INDEX idx_products_supplier ON Products(supplier_id);
CREATE INDEX idx_products_barcode ON Products(barcode);
CREATE INDEX idx_orders_customer ON Orders(customer_id);
CREATE INDEX idx_orders_employee ON Orders(employee_id);
CREATE INDEX idx_orders_date ON Orders(order_date);
CREATE INDEX idx_order_items_order ON Order_Items(order_id);
CREATE INDEX idx_order_items_product ON Order_Items(product_id);
CREATE INDEX idx_inventory_product ON Inventory_Transactions(product_id);
```

---

## Sample Queries

### Get Low Stock Products

```sql
SELECT product_id, name, quantity_in_stock, reorder_level
FROM Products
WHERE quantity_in_stock <= reorder_level AND is_active = TRUE;
```

### Daily Sales Report

```sql
SELECT DATE(order_date) as sale_date,
       COUNT(*) as total_orders,
       SUM(total_amount) as total_sales
FROM Orders
WHERE status = 'completed'
GROUP BY DATE(order_date)
ORDER BY sale_date DESC;
```

### Top Selling Products

```sql
SELECT p.name, SUM(oi.quantity) as total_sold, SUM(oi.line_total) as revenue
FROM Order_Items oi
JOIN Products p ON oi.product_id = p.product_id
GROUP BY p.product_id
ORDER BY total_sold DESC
LIMIT 10;
```

---

## Notes

- All monetary values use DECIMAL(10,2) or DECIMAL(12,2) for precision
- Timestamps are automatically managed for auditing
- Soft delete (is_active) is preferred over hard delete
- Barcode field supports various formats (UPC, EAN, etc.)
- Customer_id in Orders is nullable for walk-in customers
