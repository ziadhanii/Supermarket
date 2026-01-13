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

Stores all product information with support for **weighted** and **piece-based** products.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| product_id | INT | PRIMARY KEY, AUTO_INCREMENT | Unique identifier |
| barcode | VARCHAR(50) | UNIQUE | Product barcode |
| name | VARCHAR(200) | NOT NULL | Product name |
| description | TEXT | NULL | Product description |
| category_id | INT | FOREIGN KEY | Reference to category |
| unit_price | DECIMAL(10,2) | NOT NULL | Selling price |
| cost_price | DECIMAL(10,2) | NOT NULL | Purchase cost |
| **is_weighted** | **BOOLEAN** | **DEFAULT FALSE** | **TRUE = sold by weight (Kg), FALSE = by piece** |
| unit | VARCHAR(20) | DEFAULT 'piece' | Unit of measurement (Kg, Piece, etc.) |
| reorder_level | DECIMAL(10,3) | DEFAULT 10 | Minimum stock alert |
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
    unit_price DECIMAL(10,2) NOT NULL,
    cost_price DECIMAL(10,2) NOT NULL,
    is_weighted BOOLEAN DEFAULT FALSE,  -- Key field for weight/piece
    unit VARCHAR(20) DEFAULT 'piece',
    reorder_level DECIMAL(10,3) DEFAULT 10,
    expiry_date DATE,
    is_active BOOLEAN DEFAULT TRUE,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (category_id) REFERENCES Categories(category_id)
);
```

#### Examples

- **Weighted Product**: Cheese (is_weighted = TRUE, unit = 'Kg')
- **Piece Product**: Oil Bottle (is_weighted = FALSE, unit = 'Piece')

---

### 3a. Stock

**Separated from Products for better design** - tracks current inventory with decimal support.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| stock_id | INT | PRIMARY KEY, AUTO_INCREMENT | Unique identifier |
| product_id | INT | FOREIGN KEY, UNIQUE | Reference to product |
| quantity | DECIMAL(10,3) | DEFAULT 0 | Current quantity (supports decimals for weight) |
| min_quantity | DECIMAL(10,3) | DEFAULT 10 | Minimum stock level |
| last_updated | DATETIME | DEFAULT CURRENT_TIMESTAMP | Last stock update |

```sql
CREATE TABLE Stock (
    stock_id INT PRIMARY KEY AUTO_INCREMENT,
    product_id INT UNIQUE NOT NULL,
    quantity DECIMAL(10,3) DEFAULT 0,  -- Supports 2.5 Kg or 120 pieces
    min_quantity DECIMAL(10,3) DEFAULT 10,
    last_updated DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (product_id) REFERENCES Products(product_id)
);
```

---

### 3b. Product_Suppliers

**Many-to-Many relationship** - one product can have multiple suppliers, and one supplier can provide multiple products.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| product_supplier_id | INT | PRIMARY KEY, AUTO_INCREMENT | Unique identifier |
| product_id | INT | FOREIGN KEY | Reference to product |
| supplier_id | INT | FOREIGN KEY | Reference to supplier |
| purchase_price | DECIMAL(10,2) | NOT NULL | Cost from this supplier |
| is_primary | BOOLEAN | DEFAULT FALSE | Primary supplier flag |
| created_at | DATETIME | DEFAULT CURRENT_TIMESTAMP | Record creation date |

```sql
CREATE TABLE Product_Suppliers (
    product_supplier_id INT PRIMARY KEY AUTO_INCREMENT,
    product_id INT NOT NULL,
    supplier_id INT NOT NULL,
    purchase_price DECIMAL(10,2) NOT NULL,
    is_primary BOOLEAN DEFAULT FALSE,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (product_id) REFERENCES Products(product_id),
    FOREIGN KEY (supplier_id) REFERENCES Suppliers(supplier_id),
    UNIQUE KEY unique_product_supplier (product_id, supplier_id)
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

Stores individual items in each order with **decimal quantity support** for weighted products.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| order_item_id | INT | PRIMARY KEY, AUTO_INCREMENT | Unique identifier |
| order_id | INT | FOREIGN KEY | Reference to order |
| product_id | INT | FOREIGN KEY | Reference to product |
| **quantity** | **DECIMAL(10,3)** | **NOT NULL** | **Quantity (supports 1.75 Kg for weighted items)** |
| unit_price | DECIMAL(10,2) | NOT NULL | Price at time of sale |
| discount | DECIMAL(10,2) | DEFAULT 0 | Item discount |
| line_total | DECIMAL(12,2) | NOT NULL | Total for this item |

```sql
CREATE TABLE Order_Items (
    order_item_id INT PRIMARY KEY AUTO_INCREMENT,
    order_id INT NOT NULL,
    product_id INT NOT NULL,
    quantity DECIMAL(10,3) NOT NULL,  -- Supports 1.75 Kg or 3 pieces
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

Tracks stock movements with **decimal quantity support**.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| transaction_id | INT | PRIMARY KEY, AUTO_INCREMENT | Unique identifier |
| product_id | INT | FOREIGN KEY | Reference to product |
| transaction_type | ENUM | NOT NULL | Type of movement |
| **quantity** | **DECIMAL(10,3)** | **NOT NULL** | **Quantity changed (supports decimals)** |
| reference_id | INT | NULL | Related order/purchase ID |
| notes | TEXT | NULL | Additional notes |
| created_by | INT | FOREIGN KEY | Employee who recorded |
| created_at | DATETIME | DEFAULT CURRENT_TIMESTAMP | Transaction date |

```sql
CREATE TABLE Inventory_Transactions (
    transaction_id INT PRIMARY KEY AUTO_INCREMENT,
    product_id INT NOT NULL,
    transaction_type ENUM('purchase', 'sale', 'return', 'adjustment', 'damage') NOT NULL,
    quantity DECIMAL(10,3) NOT NULL,  -- Supports weight and pieces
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
| Product → Stock | One-to-One | Each product has one stock record |
| Product ↔ Suppliers | **Many-to-Many** | **One product can have multiple suppliers (via Product_Suppliers)** |
| Customer → Orders | One-to-Many | One customer can have many orders |
| Employee → Orders | One-to-Many | One employee can process many orders |
| Order → Order_Items | One-to-Many | One order contains many items |
| Product → Order_Items | One-to-Many | One product can be in many orders |
| Order → Payments | One-to-Many | One order can have multiple payments |
| Supplier → Purchase_Orders | One-to-Many | One supplier receives many purchase orders |

---

## C# Entity Framework Implementation

### Entity Classes

#### Product Entity

```csharp
public class Product
{
    public int Id { get; set; }
    
    [Required, MaxLength(200)]
    public string Name { get; set; } = null!;
    
    [MaxLength(50)]
    public string? Barcode { get; set; }
    
    public string? Description { get; set; }
    
    [Required]
    [Column(TypeName = "decimal(10,2)")]
    public decimal Price { get; set; }
    
    [Required]
    [Column(TypeName = "decimal(10,2)")]
    public decimal CostPrice { get; set; }
    
    // Key field: supports weighted products
    public bool IsWeighted { get; set; } = false;
    
    [MaxLength(20)]
    public string Unit { get; set; } = "piece";  // "Kg" or "Piece"
    
    public int? CategoryId { get; set; }
    public Category? Category { get; set; }
    
    public Stock? Stock { get; set; }
    
    public ICollection<ProductSupplier> ProductSuppliers { get; set; } = new List<ProductSupplier>();
    public ICollection<OrderItem> OrderItems { get; set; } = new List<OrderItem>();
    
    public bool IsActive { get; set; } = true;
    public DateTime CreatedAt { get; set; } = DateTime.Now;
}
```

#### Stock Entity

```csharp
public class Stock
{
    public int Id { get; set; }
    
    public int ProductId { get; set; }
    
    [Column(TypeName = "decimal(10,3)")]
    public decimal Quantity { get; set; }  // Supports decimals for weight
    
    [Column(TypeName = "decimal(10,3)")]
    public decimal MinQuantity { get; set; } = 10;
    
    public DateTime LastUpdated { get; set; } = DateTime.Now;
    
    public Product Product { get; set; } = null!;
}
```

#### Category Entity

```csharp
public class Category
{
    public int Id { get; set; }
    
    [Required, MaxLength(100)]
    public string Name { get; set; } = null!;
    
    public string? Description { get; set; }
    
    public ICollection<Product> Products { get; set; } = new List<Product>();
    
    public DateTime CreatedAt { get; set; } = DateTime.Now;
}
```

#### Supplier Entity

```csharp
public class Supplier
{
    public int Id { get; set; }
    
    [Required, MaxLength(150)]
    public string Name { get; set; } = null!;
    
    [MaxLength(100)]
    public string? ContactPerson { get; set; }
    
    [MaxLength(100)]
    public string? Email { get; set; }
    
    [MaxLength(20)]
    public string? Phone { get; set; }
    
    public string? Address { get; set; }
    
    public ICollection<ProductSupplier> ProductSuppliers { get; set; } = new List<ProductSupplier>();
    
    public bool IsActive { get; set; } = true;
    public DateTime CreatedAt { get; set; } = DateTime.Now;
}
```

#### ProductSupplier Entity (Junction Table)

```csharp
public class ProductSupplier
{
    public int Id { get; set; }
    
    public int ProductId { get; set; }
    public Product Product { get; set; } = null!;
    
    public int SupplierId { get; set; }
    public Supplier Supplier { get; set; } = null!;
    
    [Column(TypeName = "decimal(10,2)")]
    public decimal PurchasePrice { get; set; }
    
    public bool IsPrimary { get; set; } = false;
    
    public DateTime CreatedAt { get; set; } = DateTime.Now;
}
```

#### Order Entity

```csharp
public class Order
{
    public int Id { get; set; }
    
    public int? CustomerId { get; set; }
    public Customer? Customer { get; set; }
    
    public int EmployeeId { get; set; }
    public Employee Employee { get; set; } = null!;
    
    public DateTime OrderDate { get; set; } = DateTime.Now;
    
    [Column(TypeName = "decimal(12,2)")]
    public decimal Subtotal { get; set; }
    
    [Column(TypeName = "decimal(10,2)")]
    public decimal TaxAmount { get; set; }
    
    [Column(TypeName = "decimal(10,2)")]
    public decimal DiscountAmount { get; set; }
    
    [Column(TypeName = "decimal(12,2)")]
    public decimal TotalAmount { get; set; }
    
    public string Status { get; set; } = "completed";
    
    public ICollection<OrderItem> Items { get; set; } = new List<OrderItem>();
    public ICollection<Payment> Payments { get; set; } = new List<Payment>();
}
```

#### OrderItem Entity

```csharp
public class OrderItem
{
    public int Id { get; set; }
    
    public int OrderId { get; set; }
    public Order Order { get; set; } = null!;
    
    public int ProductId { get; set; }
    public Product Product { get; set; } = null!;
    
    // Supports decimals for weighted products (1.75 Kg)
    [Column(TypeName = "decimal(10,3)")]
    public decimal Quantity { get; set; }
    
    [Column(TypeName = "decimal(10,2)")]
    public decimal UnitPrice { get; set; }
    
    [Column(TypeName = "decimal(10,2)")]
    public decimal Discount { get; set; }
    
    [Column(TypeName = "decimal(12,2)")]
    public decimal LineTotal { get; set; }
}
```

#### Customer Entity

```csharp
public class Customer
{
    public int Id { get; set; }
    
    [Required, MaxLength(50)]
    public string FirstName { get; set; } = null!;
    
    [Required, MaxLength(50)]
    public string LastName { get; set; } = null!;
    
    [MaxLength(100)]
    public string? Email { get; set; }
    
    [MaxLength(20)]
    public string? Phone { get; set; }
    
    public int LoyaltyPoints { get; set; } = 0;
    
    public ICollection<Order> Orders { get; set; } = new List<Order>();
    
    public bool IsActive { get; set; } = true;
    public DateTime CreatedAt { get; set; } = DateTime.Now;
}
```

#### Employee Entity

```csharp
public class Employee
{
    public int Id { get; set; }
    
    [Required, MaxLength(50)]
    public string FirstName { get; set; } = null!;
    
    [Required, MaxLength(50)]
    public string LastName { get; set; } = null!;
    
    [Required, MaxLength(50)]
    public string Position { get; set; } = null!;  // Cashier, Manager, etc.
    
    [Column(TypeName = "decimal(10,2)")]
    public decimal? Salary { get; set; }
    
    public ICollection<Order> Orders { get; set; } = new List<Order>();
    
    public bool IsActive { get; set; } = true;
    public DateTime CreatedAt { get; set; } = DateTime.Now;
}
```

#### Payment Entity

```csharp
public class Payment
{
    public int Id { get; set; }
    
    public int OrderId { get; set; }
    public Order Order { get; set; } = null!;
    
    [Required]
    public string PaymentMethod { get; set; } = null!;  // cash, credit_card, etc.
    
    [Column(TypeName = "decimal(12,2)")]
    public decimal Amount { get; set; }
    
    public DateTime PaymentDate { get; set; } = DateTime.Now;
    
    [MaxLength(100)]
    public string? ReferenceNumber { get; set; }
}
```

### DbContext Configuration

```csharp
public class SupermarketDbContext : DbContext
{
    public DbSet<Product> Products => Set<Product>();
    public DbSet<Stock> Stock => Set<Stock>();
    public DbSet<Category> Categories => Set<Category>();
    public DbSet<Supplier> Suppliers => Set<Supplier>();
    public DbSet<ProductSupplier> ProductSuppliers => Set<ProductSupplier>();
    public DbSet<Customer> Customers => Set<Customer>();
    public DbSet<Employee> Employees => Set<Employee>();
    public DbSet<Order> Orders => Set<Order>();
    public DbSet<OrderItem> OrderItems => Set<OrderItem>();
    public DbSet<Payment> Payments => Set<Payment>();

    public SupermarketDbContext(DbContextOptions<SupermarketDbContext> options) 
        : base(options)
    {
    }

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        // Product - Stock (One-to-One)
        modelBuilder.Entity<Product>()
            .HasOne(p => p.Stock)
            .WithOne(s => s.Product)
            .HasForeignKey<Stock>(s => s.ProductId);

        // Product - Category (Many-to-One)
        modelBuilder.Entity<Product>()
            .HasOne(p => p.Category)
            .WithMany(c => c.Products)
            .HasForeignKey(p => p.CategoryId);

        // Product - Supplier (Many-to-Many via ProductSupplier)
        modelBuilder.Entity<ProductSupplier>()
            .HasKey(ps => ps.Id);
        
        modelBuilder.Entity<ProductSupplier>()
            .HasIndex(ps => new { ps.ProductId, ps.SupplierId })
            .IsUnique();

        // Order - Customer (Many-to-One, nullable)
        modelBuilder.Entity<Order>()
            .HasOne(o => o.Customer)
            .WithMany(c => c.Orders)
            .HasForeignKey(o => o.CustomerId)
            .OnDelete(DeleteBehavior.SetNull);

        // Order - Employee (Many-to-One)
        modelBuilder.Entity<Order>()
            .HasOne(o => o.Employee)
            .WithMany(e => e.Orders)
            .HasForeignKey(o => o.EmployeeId);

        // Precision for decimal fields
        modelBuilder.Entity<Product>()
            .Property(p => p.Price)
            .HasPrecision(10, 2);

        modelBuilder.Entity<Stock>()
            .Property(s => s.Quantity)
            .HasPrecision(10, 3);

        modelBuilder.Entity<OrderItem>()
            .Property(i => i.Quantity)
            .HasPrecision(10, 3);
    }
}
```

---

## Web API Implementation (ASP.NET Core)

### DTOs (Data Transfer Objects)

#### ProductResponse DTO

```csharp
public class ProductResponse
{
    public int Id { get; set; }
    public string Name { get; set; } = null!;
    public decimal Price { get; set; }
    public bool IsWeighted { get; set; }
    public string Unit { get; set; } = null!;
    public decimal StockQuantity { get; set; }
    public string? Barcode { get; set; }
    public string? CategoryName { get; set; }
}
```

#### CreateProductRequest DTO

```csharp
public class CreateProductRequest
{
    [Required]
    public string Name { get; set; } = null!;
    
    [Required]
    [Range(0.01, double.MaxValue)]
    public decimal Price { get; set; }
    
    [Required]
    [Range(0.01, double.MaxValue)]
    public decimal CostPrice { get; set; }
    
    public bool IsWeighted { get; set; }
    
    public string Unit { get; set; } = "piece";
    
    public string? Barcode { get; set; }
    
    public int? CategoryId { get; set; }
    
    [Range(0, double.MaxValue)]
    public decimal InitialQuantity { get; set; } = 0;
}
```

#### UpdateProductRequest DTO

```csharp
public class UpdateProductRequest
{
    public string? Name { get; set; }
    public decimal? Price { get; set; }
    public decimal? CostPrice { get; set; }
    public bool? IsWeighted { get; set; }
    public string? Unit { get; set; }
    public int? CategoryId { get; set; }
}
```

### Products Controller

```csharp
[ApiController]
[Route("api/[controller]")]
public class ProductsController : ControllerBase
{
    private readonly SupermarketDbContext _context;

    public ProductsController(SupermarketDbContext context)
    {
        _context = context;
    }

    // GET: api/products
    [HttpGet]
    public async Task<ActionResult<IEnumerable<ProductResponse>>> GetAll()
    {
        var products = await _context.Products
            .Include(p => p.Stock)
            .Include(p => p.Category)
            .Where(p => p.IsActive)
            .Select(p => new ProductResponse
            {
                Id = p.Id,
                Name = p.Name,
                Price = p.Price,
                IsWeighted = p.IsWeighted,
                Unit = p.Unit,
                StockQuantity = p.Stock != null ? p.Stock.Quantity : 0,
                Barcode = p.Barcode,
                CategoryName = p.Category != null ? p.Category.Name : null
            })
            .ToListAsync();

        return Ok(products);
    }

    // GET: api/products/5
    [HttpGet("{id}")]
    public async Task<ActionResult<ProductResponse>> GetById(int id)
    {
        var product = await _context.Products
            .Include(p => p.Stock)
            .Include(p => p.Category)
            .Where(p => p.Id == id && p.IsActive)
            .Select(p => new ProductResponse
            {
                Id = p.Id,
                Name = p.Name,
                Price = p.Price,
                IsWeighted = p.IsWeighted,
                Unit = p.Unit,
                StockQuantity = p.Stock != null ? p.Stock.Quantity : 0,
                Barcode = p.Barcode,
                CategoryName = p.Category != null ? p.Category.Name : null
            })
            .FirstOrDefaultAsync();

        if (product == null)
            return NotFound(new { message = "Product not found" });

        return Ok(product);
    }

    // POST: api/products
    [HttpPost]
    public async Task<ActionResult<ProductResponse>> Create(CreateProductRequest request)
    {
        // Create product
        var product = new Product
        {
            Name = request.Name,
            Price = request.Price,
            CostPrice = request.CostPrice,
            IsWeighted = request.IsWeighted,
            Unit = request.Unit,
            Barcode = request.Barcode,
            CategoryId = request.CategoryId
        };

        _context.Products.Add(product);
        await _context.SaveChangesAsync();

        // Create stock entry
        var stock = new Stock
        {
            ProductId = product.Id,
            Quantity = request.InitialQuantity,
            LastUpdated = DateTime.Now
        };

        _context.Stock.Add(stock);
        await _context.SaveChangesAsync();

        // Return created product
        var response = new ProductResponse
        {
            Id = product.Id,
            Name = product.Name,
            Price = product.Price,
            IsWeighted = product.IsWeighted,
            Unit = product.Unit,
            StockQuantity = stock.Quantity,
            Barcode = product.Barcode
        };

        return CreatedAtAction(nameof(GetById), new { id = product.Id }, response);
    }

    // PUT: api/products/5
    [HttpPut("{id}")]
    public async Task<IActionResult> Update(int id, UpdateProductRequest request)
    {
        var product = await _context.Products.FindAsync(id);

        if (product == null || !product.IsActive)
            return NotFound(new { message = "Product not found" });

        // Update only provided fields
        if (request.Name != null) product.Name = request.Name;
        if (request.Price.HasValue) product.Price = request.Price.Value;
        if (request.CostPrice.HasValue) product.CostPrice = request.CostPrice.Value;
        if (request.IsWeighted.HasValue) product.IsWeighted = request.IsWeighted.Value;
        if (request.Unit != null) product.Unit = request.Unit;
        if (request.CategoryId.HasValue) product.CategoryId = request.CategoryId.Value;

        await _context.SaveChangesAsync();

        return Ok(new { message = "Product updated successfully" });
    }

    // DELETE: api/products/5 (Soft delete)
    [HttpDelete("{id}")]
    public async Task<IActionResult> Delete(int id)
    {
        var product = await _context.Products.FindAsync(id);

        if (product == null)
            return NotFound(new { message = "Product not found" });

        // Soft delete
        product.IsActive = false;
        await _context.SaveChangesAsync();

        return Ok(new { message = "Product deleted successfully" });
    }

    // GET: api/products/low-stock
    [HttpGet("low-stock")]
    public async Task<ActionResult<IEnumerable<ProductResponse>>> GetLowStock()
    {
        var products = await _context.Products
            .Include(p => p.Stock)
            .Include(p => p.Category)
            .Where(p => p.IsActive && p.Stock != null && p.Stock.Quantity <= p.Stock.MinQuantity)
            .Select(p => new ProductResponse
            {
                Id = p.Id,
                Name = p.Name,
                Price = p.Price,
                IsWeighted = p.IsWeighted,
                Unit = p.Unit,
                StockQuantity = p.Stock!.Quantity,
                Barcode = p.Barcode,
                CategoryName = p.Category != null ? p.Category.Name : null
            })
            .ToListAsync();

        return Ok(products);
    }

    // GET: api/products/search?query=cheese
    [HttpGet("search")]
    public async Task<ActionResult<IEnumerable<ProductResponse>>> Search([FromQuery] string query)
    {
        var products = await _context.Products
            .Include(p => p.Stock)
            .Include(p => p.Category)
            .Where(p => p.IsActive && 
                   (p.Name.Contains(query) || 
                    (p.Barcode != null && p.Barcode.Contains(query))))
            .Select(p => new ProductResponse
            {
                Id = p.Id,
                Name = p.Name,
                Price = p.Price,
                IsWeighted = p.IsWeighted,
                Unit = p.Unit,
                StockQuantity = p.Stock != null ? p.Stock.Quantity : 0,
                Barcode = p.Barcode,
                CategoryName = p.Category != null ? p.Category.Name : null
            })
            .ToListAsync();

        return Ok(products);
    }
}
```

### API Response Examples

#### GET /api/products

```json
[
  {
    "id": 1,
    "name": "Sunflower Oil",
    "price": 65.00,
    "isWeighted": false,
    "unit": "Piece",
    "stockQuantity": 120,
    "barcode": "1234567890123",
    "categoryName": "Oils"
  },
  {
    "id": 2,
    "name": "Romi Cheese",
    "price": 180.00,
    "isWeighted": true,
    "unit": "Kg",
    "stockQuantity": 25.500,
    "barcode": "9876543210987",
    "categoryName": "Dairy"
  }
]
```

#### POST /api/products

**Request:**

```json
{
  "name": "Cheddar Cheese",
  "price": 160.00,
  "costPrice": 120.00,
  "isWeighted": true,
  "unit": "Kg",
  "barcode": "1122334455667",
  "categoryId": 2,
  "initialQuantity": 30.5
}
```

**Response:**

```json
{
  "id": 7,
  "name": "Cheddar Cheese",
  "price": 160.00,
  "isWeighted": true,
  "unit": "Kg",
  "stockQuantity": 30.5,
  "barcode": "1122334455667",
  "categoryName": null
}
```

#### GET /api/products/low-stock

```json
[
  {
    "id": 15,
    "name": "Mozzarella Cheese",
    "price": 150.00,
    "isWeighted": true,
    "unit": "Kg",
    "stockQuantity": 3.5,
    "barcode": "5544332211009",
    "categoryName": "Dairy"
  }
]
```

---

## Indexes (Recommended)

```sql
-- Performance indexes
CREATE INDEX idx_products_category ON Products(category_id);
CREATE INDEX idx_products_barcode ON Products(barcode);
CREATE INDEX idx_products_is_active ON Products(is_active);
CREATE INDEX idx_stock_product ON Stock(product_id);
CREATE INDEX idx_product_suppliers_product ON Product_Suppliers(product_id);
CREATE INDEX idx_product_suppliers_supplier ON Product_Suppliers(supplier_id);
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
SELECT p.product_id, p.name, p.unit, s.quantity, s.min_quantity
FROM Products p
INNER JOIN Stock s ON p.product_id = s.product_id
WHERE s.quantity <= s.min_quantity 
  AND p.is_active = TRUE;
```

### Daily Sales Report

```sql
SELECT DATE(order_date) as sale_date,
       COUNT(*) as total_orders,
       SUM(total_amount) as total_sales,
       AVG(total_amount) as avg_order_value
FROM Orders
WHERE status = 'completed'
GROUP BY DATE(order_date)
ORDER BY sale_date DESC;
```

### Top Selling Products (by Quantity)

```sql
SELECT p.name, 
       p.unit,
       SUM(oi.quantity) as total_sold, 
       SUM(oi.line_total) as revenue
FROM Order_Items oi
JOIN Products p ON oi.product_id = p.product_id
JOIN Orders o ON oi.order_id = o.order_id
WHERE o.status = 'completed'
GROUP BY p.product_id, p.name, p.unit
ORDER BY total_sold DESC
LIMIT 10;
```

### Products with Multiple Suppliers

```sql
SELECT p.name, 
       COUNT(ps.supplier_id) as supplier_count,
       GROUP_CONCAT(s.name SEPARATOR ', ') as suppliers
FROM Products p
INNER JOIN Product_Suppliers ps ON p.product_id = ps.product_id
INNER JOIN Suppliers s ON ps.supplier_id = s.supplier_id
GROUP BY p.product_id, p.name
HAVING supplier_count > 1;
```

### Get Product with Stock and Primary Supplier

```sql
SELECT p.product_id,
       p.name,
       p.unit_price,
       p.is_weighted,
       p.unit,
       s.quantity as stock_quantity,
       sup.name as primary_supplier,
       ps.purchase_price
FROM Products p
LEFT JOIN Stock s ON p.product_id = s.product_id
LEFT JOIN Product_Suppliers ps ON p.product_id = ps.product_id AND ps.is_primary = TRUE
LEFT JOIN Suppliers sup ON ps.supplier_id = sup.supplier_id
WHERE p.is_active = TRUE;
```

---

## Key Features

### ✅ Weighted Products Support

- `is_weighted` field distinguishes between weight-based (Kg) and piece-based products
- `quantity` fields use DECIMAL(10,3) to support fractional values like 1.75 Kg
- Works seamlessly in Orders, Stock, and Inventory Transactions

### ✅ Separated Stock Management

- Stock is a separate table from Products for better normalization
- Allows independent stock tracking and history
- Easier to manage stock movements and auditing

### ✅ Many-to-Many Product-Supplier Relationship

- Products can have multiple suppliers via `Product_Suppliers` junction table
- Track different purchase prices per supplier
- Mark primary supplier for each product

### ✅ Complete CRUD API

- Full REST API implementation with Entity Framework Core
- DTOs for clean separation between database and API layers
- Validation and error handling
- Soft delete pattern for data preservation

### ✅ Real-World Scenarios Supported

- Walk-in customers (nullable customer_id in Orders)
- Loyalty points tracking
- Low stock alerts
- Multiple payment methods
- Employee role management
- Barcode scanning

---

## Example: Selling Weighted Product

### Scenario

Customer buys **1.75 Kg of Romi Cheese** at 180 EGP/Kg

### SQL

```sql
-- 1. Get product details
SELECT p.product_id, p.name, p.unit_price, p.is_weighted, s.quantity
FROM Products p
JOIN Stock s ON p.product_id = s.product_id
WHERE p.name = 'Romi Cheese';

-- 2. Create order
INSERT INTO Orders (customer_id, employee_id, subtotal, total_amount, status)
VALUES (5, 2, 315.00, 315.00, 'completed');

-- 3. Add order item
INSERT INTO Order_Items (order_id, product_id, quantity, unit_price, line_total)
VALUES (LAST_INSERT_ID(), 2, 1.75, 180.00, 315.00);

-- 4. Update stock
UPDATE Stock
SET quantity = quantity - 1.75,
    last_updated = NOW()
WHERE product_id = 2;

-- 5. Record inventory transaction
INSERT INTO Inventory_Transactions (product_id, transaction_type, quantity, reference_id)
VALUES (2, 'sale', -1.75, LAST_INSERT_ID());
```

### C# Code

```csharp
public async Task<IActionResult> CreateOrder(CreateOrderRequest request)
{
    using var transaction = await _context.Database.BeginTransactionAsync();
    
    try
    {
        // Create order
        var order = new Order
        {
            CustomerId = request.CustomerId,
            EmployeeId = request.EmployeeId,
            OrderDate = DateTime.Now
        };
        
        decimal subtotal = 0;
        
        // Add items
        foreach (var item in request.Items)
        {
            var product = await _context.Products
                .Include(p => p.Stock)
                .FirstOrDefaultAsync(p => p.Id == item.ProductId);
            
            if (product == null)
                return NotFound($"Product {item.ProductId} not found");
            
            // Check stock
            if (product.Stock.Quantity < item.Quantity)
                return BadRequest($"Insufficient stock for {product.Name}");
            
            // Create order item
            var lineTotal = item.Quantity * product.Price;
            var orderItem = new OrderItem
            {
                Order = order,
                ProductId = product.Id,
                Quantity = item.Quantity,  // Supports 1.75 for weighted products
                UnitPrice = product.Price,
                LineTotal = lineTotal
            };
            
            order.Items.Add(orderItem);
            subtotal += lineTotal;
            
            // Update stock
            product.Stock.Quantity -= item.Quantity;
            product.Stock.LastUpdated = DateTime.Now;
        }
        
        order.Subtotal = subtotal;
        order.TotalAmount = subtotal;
        
        _context.Orders.Add(order);
        await _context.SaveChangesAsync();
        await transaction.CommitAsync();
        
        return Ok(new { orderId = order.Id, total = order.TotalAmount });
    }
    catch (Exception ex)
    {
        await transaction.RollbackAsync();
        return StatusCode(500, new { message = "Error creating order", error = ex.Message });
    }
}
```

---

## Notes

- **All monetary values use DECIMAL(10,2) or DECIMAL(12,2)** for precision
- **Quantity fields use DECIMAL(10,3)** to support weighted products (e.g., 1.75 Kg)
- **Timestamps are automatically managed** for auditing
- **Soft delete (is_active)** is preferred over hard delete for data preservation
- **Barcode field** supports various formats (UPC, EAN, QR codes, etc.)
- **Customer_id in Orders is nullable** for walk-in customers without membership
- **is_weighted flag** enables seamless handling of both weighted and piece-based products
- **Product-Supplier is Many-to-Many** to support multiple suppliers per product
- **Stock is separated from Products** following database normalization best practices

---

## Implementation Checklist

### Database Setup

- [ ] Create all tables in correct order (respecting foreign keys)
- [ ] Add indexes for performance optimization
- [ ] Set up database user permissions
- [ ] Configure backup strategy

### Entity Framework Setup

- [ ] Install EF Core packages
- [ ] Create entity classes
- [ ] Configure DbContext
- [ ] Run migrations
- [ ] Seed initial data (categories, test products, admin user)

### API Development

- [ ] Implement Products CRUD endpoints
- [ ] Implement Orders/Sales endpoints
- [ ] Implement Inventory management endpoints
- [ ] Add authentication & authorization
- [ ] Add input validation
- [ ] Implement error handling middleware
- [ ] Add logging

### Frontend Development

- [ ] Product listing and search
- [ ] POS (Point of Sale) interface
- [ ] Inventory management UI
- [ ] Reports and analytics dashboard
- [ ] Barcode scanner integration

### Testing

- [ ] Unit tests for business logic
- [ ] Integration tests for API endpoints
- [ ] Load testing for POS operations
- [ ] UAT (User Acceptance Testing)

---

## Technology Stack Recommendations

### Backend

- **Framework**: ASP.NET Core 8.0 Web API
- **ORM**: Entity Framework Core 8.0
- **Database**: SQL Server / MySQL / PostgreSQL
- **Authentication**: JWT Bearer Tokens
- **Logging**: Serilog
- **Validation**: FluentValidation

### Frontend

- **Web**: React / Angular / Vue.js
- **Desktop**: WPF / WinForms / Avalonia
- **Mobile**: React Native / MAUI

### Tools

- **API Testing**: Swagger/OpenAPI, Postman
- **Version Control**: Git
- **CI/CD**: GitHub Actions / Azure DevOps
- **Barcode Scanner**: ZXing.Net library

---

## Future Enhancements

- 🛒 **Shopping Cart** for online orders
- 🎯 **Promotions & Discounts** system (percentage/fixed discounts, buy-one-get-one)
- 📊 **Advanced Analytics** (sales trends, product performance)
- 🏷️ **Price History** tracking
- 📱 **Mobile App** for customers
- 🔔 **Real-time Notifications** (low stock alerts, expiry warnings)
- 🚚 **Delivery Management** module
- 💳 **Multiple Payment Methods** in single order
- 🧾 **Receipt Printing** integration
- 📈 **Sales Forecasting** using ML
- 🔐 **Role-based Access Control** (RBAC)
- 📦 **Batch/Lot Tracking** for products
- 🌐 **Multi-location Support** for chain stores
