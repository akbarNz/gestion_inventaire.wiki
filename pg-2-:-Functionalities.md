## Functionalities
### Core Functionalities
1. **Consolidate CSV Files**: Merge multiple CSV files into a single database.
2. **Rapid Search**: Search inventory by product Id or name, category, price, etc.
3. **Generate Summary Report**: Create and export summary reports as CSV files.

### Additional Functionalities
1. **Change Product Price**: Update the price of a product based on its ProductId.
2. **Change VAT for Category**: Update the VAT for all products within a specific category.
3. **Calculate Price VAT Included**: Calculate the price of a product including VAT.
4. **Pass a New Order**: Record a new order in the inventory system.
5. **Sales Summary**: Generate a summary of sales.
6. **View Program State**: CLI functionality to view the current state of the program.

# Class Descriptions and Usage Examples

## Product

**Description:** The `Product` class represents an item in the inventory. It contains attributes such as `product_id`, `name`, `quantity`, `price`, and a reference to its category. It provides methods to update the price, calculate the price with VAT, and other utility methods.

**Usage Example:**

```python
# Create a category
category = Category("Electronics", 0.2)

# Create a product
product = Product("P001", "Laptop", 10, 1500.0, category)

# Update the price of the product
product.set_price(1600.0)

# Calculate the price with VAT
price_with_vat = product.calculate_price_with_vat()
print(price_with_vat)
```

## Category

**Description:** The `Category` class represents a category of products. It contains attributes such as `name` and `vat`. It provides methods to get and set the VAT rate for the category.

**Usage Example:**

```python
# Create a category
category = Category("Electronics", 0.2)

# Update the VAT rate for the category
category.set_vat(0.18)

# Get the VAT rate
vat_rate = category.get_vat()
print(vat_rate)
```

## Inventory

**Description:** The `Inventory` class manages the collection of products, categories, and orders. It provides methods to add, remove, and search for products and orders, update product prices, update category VAT rates, and generate reports.

**Usage Example:**

```python
# Create an inventory
inventory = Inventory()

# Add a product to the inventory
inventory.add_product(product)

# Search for a product by name
products = inventory.search_products_by_name("Laptop")
for p in products:
    print(p)

# Update the price of a product
inventory.update_product_price("P001", 1700.0)

# Generate an inventory report
report = inventory.generate_inventory_report()
print(report)
```

## Order

**Description:** The `Order` class represents an order containing multiple products. It contains attributes such as `order_id`, `products`, and `total_price`. It provides methods to add and remove products from the order and calculate the total price.

**Usage Example:**

```python
# Create an order
order = Order("O001", [product])

# Add a product to the order
order.add_product(product)

# Calculate the total price of the order
total_price = order.calculate_total_price()
print(total_price)
```

## Associations

### Product and Category

A `Product` belongs to a `Category`.

### Inventory and Product

An `Inventory` contains multiple `Products`. Methods in `Inventory` manage the collection of `Products`.

### Inventory and Category

An `Inventory` contains multiple `Categories`. Methods in `Inventory` manage the collection of `Categories`.

### Inventory and Order

An `Inventory` contains multiple `Orders`. Methods in `Inventory` manage the collection of `Orders`.

### Order and Product

An `Order` contains multiple `Products`. Methods in `Order` manage the collection of `Products` and calculate the total price.