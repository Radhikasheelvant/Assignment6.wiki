Assume the following fields in Employee table - 
emp_id, emp_name, salary, dept

1. Write the SQL query to get department wise average salary.

**Ans - **SELECT dept, AVG(salary) FROM Employee GROUP BY dept;

2. Write the SQL query to get name of those employees who have maximum salaries in their department.

**Ans -** SELECT emp_name, MAX(salary) FROM Employee GROUP BY dept;

3. In the query 1, print only salaries which are greater than 10000

**Ans -** SELECT salary FROM Employee HAVING salary > 10000;



