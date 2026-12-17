# insertPrgJDBC

## Overview
A simple Java program that demonstrates how to connect to a relational database using **JDBC (Java Database Connectivity)** and insert records into a table.

## Features
- Establishes a connection to the database using `DriverManager`.
- Uses `PreparedStatement` to safely insert data and prevent SQL injection.
- Handles SQL exceptions and closes database resources properly.

## Prerequisites
- **Java Development Kit (JDK)** (version 8 or higher)
- A relational database (e.g., MySQL, PostgreSQL, or Oracle)
- The corresponding **JDBC Driver** `.jar` file added to your project's classpath

## Database Setup
Before running the program, create a sample database and table:

```sql
CREATE DATABASE testdb;
USE testdb;

CREATE TABLE users (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(50),
    email VARCHAR(100)
);
