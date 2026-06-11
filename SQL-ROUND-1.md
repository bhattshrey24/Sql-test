# Sql-test

Q1 : Write a query to calculate the average age of employees in each department. 

Ans :  
Select 
e.avg_age,
d.name as department_name
From (
Select 
department_id,
avg(age) as avg_age
from 
employees 
group by department_id
) e inner join departments d on e.department_id = d.id

+---------+-----------------+
| avg_age | department_name |
+---------+-----------------+
| 37.5500 | IT                    |
| 38.4000 | HR              |
| 41.4500 | Finance         |
| 41.4000 | Marketing       |
| 38.5500 | Operations      |
+---------+-----------------+


Q2 : Write a query to find the department with the highest number of employees whose age is above 40. 

Ans : 
Select 
d.name as department_name,
t.count_employee
from (
Select 
department_id,
count(name) as count_employee 
from employees
where age > 40
group by department_id
) t inner join departments d on t.department_id = d.id
order by count_employee DESC limit 1

+------------+----------------+
| name       | count_employee |
+------------+----------------+
| Operations |            101 |
+------------+----------------+

Q3 : Write a query to retrieve the count of employees who have in joined in last 100 days.

Ans : 

select
count(distinct id) as count_employees 
from employees
where joining_date >= current_date - interval 100 DAY 

+-----------------+
| count_employees |
+-----------------+
|             100 |
+-----------------+

Q4. :Write a query to update the joining date of all employees in the HR department to the yesterday

Ans :

UPDATE employees
SET joining_date = current_date - interval 1 day
where department_id = 2;


Q5. Write a query to retrieve the count of employees who have in joined in last 100 days.

select
count(distinct id) as count_employees 
from employees
where joining_date >= current_date - interval 100 DAY 

+-----------------+
| count_employees |
+-----------------+
|             280 |
+-----------------+
