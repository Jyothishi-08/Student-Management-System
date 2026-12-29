Student Management System using MySQL

 1. Project Overview
The Student Management System is a database management project developed using MySQL Workbench. It is designed to store, manage, and retrieve student information, course details, and enrollment records efficiently.

2. Project Objectives
- Manage student information.
- Maintain course details.
- Track student course enrollments.
- Perform database operations efficiently.
- Retrieve meaningful information using SQL queries.

3. Technologies Used
- Database: MySQL
- IDE: MySQL Workbench
- Language: SQL

4. Database Tables

Students
- student_id
- student_name
- email
- phone
- age
- city

Courses
- course_id
- course_name
- duration
- fees

Enrollments
- enrollment_id
- student_id
- course_id
- enrollment_date

5. Features
- Create databases and tables.
- Insert student and course records.
- Update existing records.
- Delete records.
- Retrieve student information.
- Manage course enrollments.
- Combine data from multiple tables.

 6. SQL Concepts Implemented
- CREATE DATABASE and CREATE TABLE
- INSERT, SELECT, UPDATE, DELETE
- WHERE and ORDER BY
- GROUP BY
- INNER JOIN
- Aggregate functions: COUNT(), SUM(), AVG(), MIN(), MAX()
- Primary Key and Foreign Key
- UNIQUE and NOT NULL constraints

7. Project Folder Structure


Student-Management-System/
│
├── 01_create_database.sql
├── 02_create_tables.sql
├── 03_insert_data.sql
├── 04_update_delete.sql
├── 05_practice_queries.sql
└── README.md

 8. How to Run the Project
1. Install MySQL Server and MySQL Workbench.
2. Open MySQL Workbench and connect to your local server.
3. Execute 01_create_database.sql.
4. Execute 02_create_tables.sql.
5. Execute 03_insert_data.sql.
6. Execute 04_update_delete.sql when required.
7. Execute 05_practice_queries.sql to explore the results.

9. Expected Outcome
The project demonstrates how relational databases can be used to manage student information, courses, and enrollment records using SQL queries.

 10. Author
Jyothishi Kosuru

B.Tech – Electrical and Electronics Engineering

 11. Project Status
Completed – Beginner Level SQL Project
