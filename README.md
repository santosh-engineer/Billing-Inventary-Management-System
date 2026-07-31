# Billing & Inventory Management System

A full-stack **Billing & Inventory Management System** developed using **Java, Spring Boot, Spring MVC, Spring Security, Spring Data JPA,  MySQL, HTML, CSS, JavaScript**. The application streamlines inventory tracking, customer billing, supplier management, and invoice generation through a secure, role-based web interface.

---

## Features

### Authentication
- Secure Login & Logout
- Role-Based Access (Admin & Staff)
- Password Encryption with Spring Security
- Session Management

### Inventory Management
- Add, Update, Delete Products
- Category Management
- Stock In & Stock Out
- Low Stock Monitoring
- Search, Sorting & Pagination

### Billing
- Generate Customer Bills
- Automatic Bill Calculation
- Invoice History
- Sales Record Management

### Customer Management
- Add, Update & Delete Customers
- Customer Purchase History
- Search Customers

### Supplier Management
- Add, Edit & Delete Suppliers
- Supplier Contact Information
- Product-Supplier Mapping

### Dashboard
- Total Products
- Total Customers
- Total Suppliers
- Available Stock
- Sales Summary

---

## Technology Stack

### Backend
- Java 17
- Spring Boot
- Spring MVC
- Spring Security
- Spring Data JPA

### Frontend
- HTML5
- CSS3
- JavaScript

### Database
- MySQL

### Build Tool
- Maven

### Version Control
- Git & GitHub

---



---

## Modules

- Authentication
- Dashboard
- Product Management
- Inventory Management
- Billing
- Customer Management
- Supplier Management
- Reports

---

## Database

Main Tables

- Users
- Products
- Categories
- Suppliers
- Customers
- Bills
- Bill_Items
- Inventory

---

## Installation

### Clone Repository

```bash
git clone https://github.com/santosh-engineer/billing-inventory-management-system.git
```

### Navigate to Project

```bash
cd billing-inventory-management-system
```

### Create Database

```sql
CREATE DATABASE billing_inventory_db;
```

### Configure Database

Update `application.properties`

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/billing_inventory_db
spring.datasource.username=root
spring.datasource.password=1234
```

### Run the Project

```bash
mvn spring-boot:run
```

Open your browser:

```
http://localhost:8080
```

---

## Key Highlights

- Secure Role-Based Authentication
- RESTful MVC Architecture
- CRUD Operations
- Invoice Generation
- Stock Management
- Pagination & Sorting
- Responsive Bootstrap UI
- Server-Side Validation
- Exception Handling

---

## Future Enhancements

- Barcode Scanner Integration
- QR Code Billing
- Email Invoice Generation
- PDF Invoice Export
- Sales Analytics Dashboard
- GST Calculation
- Purchase Order Management

---



## Author

**Santosh Kumar**


## License

This project is developed for educational and learning purposes.
