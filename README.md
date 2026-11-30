Dhamu Restaurant Management System

Project Overview

The **Dhamu Restaurant Management System** is a Python-based console application designed to manage restaurant operations efficiently.

It allows customers to register, view food items, add items to their cart, manage orders, generate bills and select payment methods. It also provides an admin panel for restaurant management.

This project is developed using Python Object-Oriented Programming (OOP) concepts.

Features

1. Customer Management
- Customer registration
- Store customer name, phone number and email
- Table number selection
- Update customer details

2. Food Menu Management
- Display food menu
- Food categories
- Food prices
- Search food items

3. Shopping Cart
- Add food items to cart
- View cart
- Update item quantities
- Remove items
- Clear cart
- Calculate subtotal

4. Billing and Payment
- Generate customer bills
- Calculate discounts
- Calculate CGST and SGST
- Calculate grand total
- Multiple payment methods:
  - Cash
  - UPI
  - Card
- Display payment status

**Note:** UPI and card payments are recorded as selections; the application does not electronically process or verify payments.

5. Order Management
- Generate unique order IDs
- Save order information
- Store order details
- Generate customer receipts
- Save receipts as text files

6. Inventory Management
- Inventory data storage
- Inventory-related management functionality

7. Admin Panel
- Access administrative operations through the application menu.

Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Jupyter Notebook | Development environment |
| OOP | Application structure |
| Dictionaries | Store menu and cart data |
| CSV | Store order and inventory data |
| JSON | Data handling |
| UUID | Unique identifiers |
| Decimal | Accurate financial calculations |
| File Handling | Save customer receipts |

Project Structure

```text
Dhamu_Restaurant_Management_System/
│
├── Restaurant_Management_System.ipynb
│
├── orders.csv
├── inventory.csv
│
└── receipts/
    ├── ORD001.txt
    ├── ORD002.txt
    └── ORD003.txt
```

*The folder structure above illustrates the main files and generated receipt files.*

Installation and Setup

Step 1: Install Python

Download Python
