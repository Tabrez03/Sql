# SQL Student Management System

## 📌 Project Overview

The **Student Management System** is a SQL-based database project designed to manage student information, courses, instructors, enrollments, and departments.

This project demonstrates essential SQL concepts and practical database operations using MySQL. It includes table creation, data insertion, CRUD operations, filtering, aggregate functions, joins, subqueries, date functions, string functions, window functions, and conditional statements.

## 🛠️ Technologies Used

- **Database:** MySQL
- **Language:** SQL (Structured Query Language)
- **Environment:** MySQL Workbench

## 🗄️ Database Tables

This project consists of five main tables:

| Table Name | Description |
|---|---|
| STUDENTS | Stores student personal and enrollment information. |
| COURSES | Stores course names, department IDs, and credits. |
| INSTRUCTORS | Stores instructor details and department information. |
| ENROLLMENTS | Stores student course enrollment records. |
| DEPARTMENTS | Stores department information. |

## 📚 SQL Concepts Covered

### 1. Database Operations
- CREATE TABLE
- INSERT INTO
- SELECT
- UPDATE
- DELETE

### 2. Filtering and Sorting
- WHERE
- LIMIT
- IN
- DISTINCT

### 3. Aggregate Functions
- COUNT()
- AVG()
- MAX()

### 4. Grouping and Filtering
- GROUP BY
- HAVING

### 5. Joins
- INNER JOIN
- LEFT JOIN

### 6. Subqueries
- Nested SELECT statements
- IN operator
- Subqueries with GROUP BY and HAVING

### 7. Date Functions
- YEAR()
- DATEDIFF()
- CURDATE()

### 8. String Functions
- CONCAT()

### 9. Window Functions
- COUNT() OVER()
- Running Total

### 10. Conditional Statements
- CASE WHEN
- Student Status Classification (SENIOR / JUNIOR)

## 📝 Project Tasks

The project includes 16 SQL practice tasks:

1. Perform CRUD operations on all tables.
2. Retrieve students who enrolled after 2022.
3. Retrieve courses offered by the Mathematics department with a limit of 5 courses.
4. Count students enrolled in each course and filter courses with more than 5 students.
5. Find students enrolled in both Introduction to SQL and Data Structures.
6. Find students enrolled in either Introduction to SQL or Data Structures.
7. Calculate the average credits of all courses.
8. Find the maximum instructor salary in the Computer Science department.
9. Count students enrolled in each department.
10. Retrieve students and their corresponding courses using INNER JOIN.
11. Retrieve all students and their courses using LEFT JOIN.
12. Find students enrolled in courses with more than 10 students using a subquery.
13. Extract the enrollment year from student records.
14. Concatenate instructor first and last names.
15. Calculate the running total of students enrolled in courses.
16. Classify students as SENIOR or JUNIOR based on their enrollment date.

## 🎯 Learning Objectives

Through this project, I practiced:

- Creating and managing relational database tables.
- Inserting, retrieving, updating, and deleting records.
- Understanding relationships between multiple tables.
- Writing SQL queries using different types of joins.
- Performing calculations using aggregate functions.
- Working with subqueries and nested queries.
- Using date and string functions.
- Applying window functions to calculate running totals.
- Implementing conditional logic using CASE statements.

## 🚀 How to Run the Project

1. Install MySQL Server and MySQL Workbench.
2. Open MySQL Workbench.
3. Create a new SQL query tab.
4. Execute the CREATE TABLE statements.
5. Insert the sample records into all five tables.
6. Execute the CRUD operations and the 16 practice queries.
7. View the results in the MySQL output panel.

## 👨‍💻 Author

**SQL Learner | Aspiring Data Scientist**

This project is part of my journey to learn SQL, database management, and data analysis.

## ⭐ Conclusion

This project provides practical experience with fundamental and intermediate SQL concepts. It helps build a strong foundation in relational databases and prepares me for more advanced SQL and data analysis projects.

**Thank you for visiting my project!**