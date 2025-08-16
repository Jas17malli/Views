# Views

CREATE TABLE Employees (
    emp_id INTEGER PRIMARY KEY,
    name TEXT,
    department_id INTEGER,
    salary REAL
);

CREATE TABLE Departments (
    department_id INTEGER PRIMARY KEY,
    department_name TEXT
);


INSERT INTO Departments (department_id, department_name) VALUES
(1, 'HR'),
(2, 'Engineering'),
(3, 'Marketing'),
(4, 'Finance');


INSERT INTO Employees (emp_id, name, department_id, salary) VALUES
(101, 'Alice Johnson', 1, 55000),
(102, 'Bob Smith', 2, 75000),
(103, 'Charlie Lee', 2, 80000),
(104, 'Diana Patel', 3, 62000),
(105, 'Ethan Wright', 4, 50000),
(106, 'Fiona Garcia', 1, 48000);


CREATE VIEW EmployeeDetails AS
SELECT e.emp_id, e.name, d.department_name, e.salary
FROM Employees e
JOIN Departments d ON e.department_id = d.department_id;


Select * from employeedetails;


SELECT * FROM EmployeeDetails WHERE salary > 50000;

select * from departments;

select * from employees;
