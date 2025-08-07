# 📘 MySQL Learning Project – SchoolDB + Practice Queries

This project is part of my learning journey with **MySQL**, where I created and worked with a sample database called `schoolDB`. It includes basic SQL operations such as table creation, data insertion, and data retrieval using `SELECT`, `ORDER BY`, and `WHERE` clauses.

---

## 📂 What’s Inside?

### 1. **Database: `schoolDB`**

A simple database with two tables:

* **Students** – stores basic student information.
* **Courses** – stores course details.

#### 🧱 Table Structure

```sql
CREATE DATABASE schoolDB;
USE schoolDB;

-- Students table
CREATE TABLE Students(
    student_id INT PRIMARY KEY,
    firstName VARCHAR(50) NOT NULL,
    lastName VARCHAR(50) NOT NULL,
    age INT
);

-- Courses table
CREATE TABLE Courses(
    course_id INT PRIMARY KEY,
    title VARCHAR(150),
    credits INT
);
```

---

### 2. 📝 Sample Data

```sql
-- Insert Students
INSERT INTO Students(student_id, firstName, lastName, age) VALUES
(1, 'Alice', 'Johnson', 20),
(2, 'Bob', 'Smith', 22),
(3, 'Charlie', 'Brown', 21),
(4, 'Diana', 'Prince', 23),
(5, 'Ethan', 'Hunt', 24);

-- Insert Courses
INSERT INTO Courses(course_id, title, credits) VALUES
(1, 'Database Systems', 3),
(2, 'Web Development', 4),
(3, 'Data Structures', 3),
(4, 'Operating Systems', 4),
(5, 'Computer Networks', 3);
```

---

### 3. 📊 Basic Queries

```sql
-- View all students
SELECT * FROM Students;

-- View all courses
SELECT * FROM Courses;
```

---

### 4. 🔍 Practice Questions (Using Sample ClassicModels Database)

> These queries simulate real-world data manipulation using an existing sample database (`classicmodels`).

```sql
-- 1. Get check number, payment date, and amount from payments
SELECT checkNumber, paymentDate, amount FROM payments;

-- 2. Get orders that are 'In Process' sorted by date (newest first)
SELECT orderDate, requiredDate, status FROM orders 
WHERE status = 'In Process'
ORDER BY orderDate DESC;

-- 3. List Sales Reps ordered by employee number (descending)
SELECT firstName, lastName, email
FROM employees
WHERE jobTitle = 'Sales Rep'
ORDER BY employeeNumber DESC;

-- 4. View all offices
SELECT * FROM offices;
```

---

## ✅ What I’ve Learned

* Creating databases and tables with constraints.
* Inserting and retrieving data.
* Using `SELECT`, `WHERE`, `ORDER BY`, and basic filtering.
* Practiced with real-world data via the `classicmodels` sample database.

---

## 📌 Notes

* To run the classicmodels queries, make sure the `classicmodels` database is imported into your MySQL environment.
* You can find a downloadable version of `classicmodels.sql` online for practice.

---

## 📚 Next Steps

* Learn about JOINs (INNER, LEFT, RIGHT).
* Practice GROUP BY and aggregate functions.
* Explore relationships between tables with foreign keys.

---

Feel free to fork, clone, or copy this project for your own learning!

---

