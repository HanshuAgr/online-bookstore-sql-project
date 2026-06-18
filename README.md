# Online Book Store SQL Project

## Overview
This project analyzes an Online Book Store database using SQL. It demonstrates database creation, data import, and business analysis through SQL queries.

## Dataset
The project uses three datasets:
- Books.csv
- Customers.csv
- Orders.csv

## Database Schema
The database consists of three tables:

- **Books** – Stores book information such as title, author, genre, price, and stock.
- **Customers** – Stores customer details.
- **Orders** – Stores order transactions and connects customers with books.

### Relationships
- One customer can place multiple orders.
- One book can appear in multiple orders.
- Orders acts as the transaction table linking Customers and Books.

## SQL Concepts Used
- DDL (CREATE TABLE)
- Data Import
- WHERE
- ORDER BY
- GROUP BY
- Aggregate Functions (SUM, AVG, COUNT)
- JOINS
- Subqueries

## Analysis Performed
- Total revenue generated
- Most expensive book
- Most frequently ordered book
- Top spending customer
- Books sold by genre
- Remaining inventory after sales

## Project Files
- online_bookstore_project.sql
- Books.csv
- Customers.csv
- Orders.csv
- project_requirements.pdf

## Tools Used
- PostgreSQL
- SQL
- GitHub

## Author
Hanshu Agrahari
