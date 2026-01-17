# 🍕 Pizza Sales SQL Project
**End‑to‑end SQL project analyzing pizza sales data — from schema design to insights & revenue trends.**

---

## 📘 Project Overview
This project explores pizza sales data using SQL to answer real business questions.  
The goal is to uncover insights about **orders, revenue, customer preferences, and product performance** — helping the business make smarter, data‑driven decisions.

---

## 🎯 Business Problems
- Which pizzas generate the most revenue?  
- When are peak order times?  
- What sizes and categories do customers prefer?  
- Where do sales drop off in certain categories?  
- How do payment methods impact sales?  

---

## ❓ Business Questions

### 🔹 Basic
1. Retrieve the total number of orders placed  
2. Calculate the total revenue generated from pizza sales  
3. Identify the highest‑priced pizza  
4. Identify the most common pizza size ordered  
5. List the top 5 most ordered pizza types along with their quantities  

### 🔹 Intermediate
6. Find the total quantity of each pizza category ordered  
7. Determine the distribution of orders by hour of the day  
8. Find the category‑wise distribution of pizzas  
9. Calculate the average number of pizzas ordered per day  
10. Determine the top 3 most ordered pizza types based on revenue  

### 🔹 Advanced
11. Calculate the percentage contribution of each pizza type to total revenue  
12. Analyze the cumulative revenue generated over time  
13. Determine the top 3 most ordered pizza types based on revenue for each pizza category  

---

## 🛠️ Database Schema
```sql
CREATE DATABASE Pizza_Project;

CREATE TABLE Orders (
    OrderID INT PRIMARY KEY,
    OrderDate DATE NOT NULL,
    OrderTime TIME NOT NULL
);

CREATE TABLE Orders_Details (
    OrderDetailsID INT PRIMARY KEY,
    OrderID INT NOT NULL,
    PizzaID INT NOT NULL,
    Quantity INT NOT NULL
);
