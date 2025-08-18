# StockGenius Wiki

## Functionalities

### Core Functionalities
1. **Consolidate CSV Files**
   - Merge multiple CSV files into a single database
   - Support for different product categories and suppliers

2. **Rapid Search**
   - Search inventory by product ID, name, category, price
   - Filter products by supplier, stock level, and reorder status

3. **Generate Summary Report**
   - Create and export summary reports as CSV files
   - Include stock levels and order history

4. **Supplier Management**
   - Create and manage supplier profiles
   - Track supplier product catalogs
   - Update supplier contact information
   - Monitor supplier order history

5. **Automated Purchase Orders**
   - Monitor stock levels automatically
   - Generate purchase orders at reorder points
   - Track expected delivery dates
   - Manage order status lifecycle

6. **Sales Analytics Dashboard**
   - Real-time sales metrics
   - Top selling products analysis
   - Category performance tracking
   - Low stock alerts
   - Export analytics reports

### Additional Functionalities
1. **Change Product Price**: Update the price of a product based on its ProductId.
2. **Change VAT for Category**: Update the VAT for all products within a specific category.
3. **Calculate Price VAT Included**: Calculate the price of a product including VAT.
4. **Pass a New Order**: Record a new order in the inventory system.
5. **Sales Summary**: Generate a summary of sales.
6. **View Program State**: CLI functionality to view the current state of the program.

## Class Descriptions and Usage Examples

### Product
**Description**: The `Product` class represents an item in the inventory with supplier and reorder point management.

```python
# Create a category and supplier
category = Category("Electronics", 0.2)
supplier = Supplier("S001", "TechWorld", "John Smith", 
                   "john@tech.com", "123-456-7890", "Tech St")

# Create a product with supplier and reorder points
product = Product("P001", "Laptop", 10, 1500.0, category, supplier)
product.reorder_point = 5
product.optimal_stock = 20
```

### Supplier
**Description**: The `Supplier` class manages supplier information and product catalogs.

```python
# Create a supplier
supplier = Supplier("S001", "TechWorld Inc", "John Smith", 
                   "john@techworld.com", "123-456-7890", 
                   "123 Tech Street")

# Add products to supplier catalog
supplier.add_product(product1)
supplier.add_product(product2)

# Update contact information
supplier.update_contact_info(
    email="new@techworld.com",
    phone="987-654-3210",
    contact_person="Jane Doe"
)
```

### OrderManager
**Description**: Handles automated purchase order generation based on inventory levels.

```python
# Initialize order manager
order_manager = OrderManager(inventory)

# Check stock and generate purchase orders
order_manager.check_stock_levels()

# Access generated purchase orders
for order in inventory.purchase_orders:
    print(f"Order {order.order_id}: {len(order.products)} products")
```

### SalesAnalytics
**Description**: Provides sales analysis and dashboard generation.

```python
# Create analytics instance
analytics = SalesAnalytics(inventory)

# Generate and display dashboard
dashboard = analytics.generate_dashboard()
print(dashboard)

# Save dashboard to file
with open('output/dashboard.txt', 'w') as f:
    f.write(dashboard)
```

## Associations

### Product and Category
A `Product` belongs to a `Category`.

### Product and Supplier
A `Product` is supplied by a `Supplier`. A `Supplier` can supply multiple `Products`.

### Inventory and Product
An `Inventory` contains multiple `Products`. Methods in `Inventory` manage the collection of `Products`.

### Inventory and Category
An `Inventory` contains multiple `Categories`. Methods in `Inventory` manage the collection of `Categories`.

### Inventory and Order
An `Inventory` contains multiple `Orders`. Methods in `Inventory` manage the collection of `Orders`.

### Inventory and Supplier
An `Inventory` contains multiple `Suppliers`. Methods in `Inventory` manage the collection of `Suppliers`.

### PurchaseOrder and Supplier
A `PurchaseOrder` is associated with a specific `Supplier` who will fulfill the order.

### OrderManager and Inventory
An `OrderManager` monitors an `Inventory` and generates purchase orders based on stock