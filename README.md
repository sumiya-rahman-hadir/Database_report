# Home Rental Management System (HRMS)

The **Home Rental Management System** is a database-driven Java platform built to simplify house hunting and property management for students, job holders, bachelors, and remote renters. It connects customers and property owners transparently—reducing travel hassle, saving time, and keeping user records private and organized.

## Key Features

* **Customer Portal:** Log in with user credentials, browse and rent one or more houses, enquire about property owners, and make booking payments.
* **Owner & Admin Portal:** Log in via admin credentials, enlist one or multiple properties with full address and room details, and view customer booking payments.
* **Relational Data Integrity:** Enforces structured relationships across users, customers, properties, owners, admins, and payments using primary and foreign keys.

## Tech Stack & Tools

| Category | Technology |
| :--- | :--- |
| **Language & IDE** | Java (JavaSE-23), Visual Studio Code |
| **Database (Design & SQL Testing)** | Oracle Database Express Edition (APEX) |
| **Database (App Integration)** | MySQL via XAMPP (Apache & phpMyAdmin 5.2.1) |
| **Connectivity** | JDBC (`mysql-connector-java-8.0.28.jar`) |

## Database Design & Implementation

### 1. ER Modeling & Normalization
The system models six core entities—**User**, **Customer**, **House**, **Payment**, **Owner**, and **Admin**—connected through login, rent, enlist, enquire, payment, and view relationships. To eliminate data redundancy and resolve composite address attributes (`c_address`, `h_address`, `o_address`), the schema was systematically normalized from **UNF** through **1NF**, **2NF**, and **3NF**.

### 2. Final Database Schema (14 Tables)
All tables were implemented via DDL commands and populated with sample datasets in Oracle Database Express Edition:

* **Core Entities:** `users`, `customer`, `owner`, `admin`, `house`, `payments`
* **Normalized Address Tables:** `customer_address`, `owner_address`, `house_address`
* **Relationship & Mapping Tables:** `cus_house`, `cus_owner`, `cus_payment`, `owner_house`, `owner_cus_house`

### 3. SQL Queries & Views Tested
The database was validated against a suite of SQL operations:

* **Basic & Function Queries:** Conditional `SELECT` filtering, string formatting with `CONCAT`, and aggregate payment analysis (`MAX`, `MIN`, `AVG`).
* **Subqueries:** Single-row pattern matching (`LIKE`) and multiple-row comparisons (`> ANY`).
* **Joins:** Equijoin, non-equijoin, outer join (`+`), and self-join across customer, owner, and payment tables.
* **Views:** Simple view (`customer_view`) for customer contact info and complex view (`customer_view2`) joining customer details with payment history.

## Local Setup (Java + MySQL via JDBC)

1. Install **XAMPP** and start the **Apache** and **MySQL** services from the XAMPP Control Panel.
2. Open **phpMyAdmin** (`localhost/phpmyadmin`), create a database (e.g., `hrms`), and set up the required tables and records.
3. Open the Java project (`Home`, `Login`, `SignUp`, `Welcome`, `Conn.java`) in **VS Code** and add `mysql-connector-java-8.0.28.jar` under **Referenced Libraries**.
4. Update the database name and SQL query inside `Conn.java` (`jdbc:mysql://localhost:3306/<database_name>`), then run the file to verify connectivity.

## Future Scope

Built as a functional prototype, the system is designed to scale across wider geographic regions with the goal of supporting a nationwide home rental database.

## Project Information & Contributors
* **Authors:**
  * **Abid Arham** (`23-54989-3`)
  * **Sumiya Rahman Hadir** (`23-54990-3`)
