# Short Response: Creating Tables and Aggregates

Answer each question below. Write in complete sentences (3–5 per answer).

---

## Question 1

What is a data type? Why does it matter what type you assign to a column? Give an example of what could go wrong if you used the wrong type.

**Your answer:**

A **datatype** is a specific type of a data that a **column** accepts within a postgres database. It's important to assign the right kind of data kind of data to a column because we wouldn't want a user to be able to input a `TEXT` data type into somewhere our program expects aa `INT` data type. 

Let's say you have an elderly user of your application enter his name where his age was supposed to be. This could lead to incorrect information being added to you database or even your application breaking.

---

## Question 2

What is a constraint? Name two constraints and explain what each one enforces.

**Your answer:**

A constraint is a rule that you enforce for a column within your database table. Two examples of a constraint would be: 
* `NOT NULL`: a column with this constraint must always have a value assigned to it. For example, if a table has a username column, a given value should be required.

* `UNIQUE`: a column with this constraint cannot have two rows with the same value. Back to the username example, you wouldn't want two users to have the exact same username.

---

## Question 3

What is the difference between `WHERE` and `HAVING`? Can you use both in the same query? If so, what does each one do?

**Your answer:**

In a SQL query, `WHERE` and `HAVING` are both **clauses** that filter rows, however `WHERE` filters them individually while `HAVING` filters them after they have been grouped by an **aggregate function**.

These clauses can be used in the same query:
```SQL
SELECT 
  department,
  AVG(salary) AS average_salary
FROM employees
WHERE status = 'Full-Time'
GROUP BY department
HAVING AVG(salary) > 80000;
```
In the example above, the `WHERE` clause filters employees to the ones working full time. Then once they are grouped by which department they work in, the `HAVING` clause filters those groups based on which have an average salary greater than 80,000.

---

## Question 4

What is a seed file? Why is seeding important when working on a team?

**Your answer:**

A seed file is a file that creates a database, it's schema, as well as populating it with data. It's important for each developer within a team to have a seed file so that everyone is working with the same database, the schema and data is defined, and everyone can always return to that state of the database at any point.

---

## Question 5

You have a table called `orders` with a `customer_name` column and a `total` column. Write a SQL query that shows each customer's total spending, but only includes customers who have spent more than $100 in total.

```sql
SELECT 
  customer_name, 
  SUM(total) AS total_spending 
FROM orders 
GROUP BY customer_name 
HAVING SUM(total) > 100;
```
