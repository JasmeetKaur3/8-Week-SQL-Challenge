SQL Solutions – Danny's Diner

Case Study #1 | 8 Week SQL Challenge


Database: Danny's Diner
SQL Language: MySQL


Table of Contents

Question 1 –What is the total amount each customer spent at the restaurant?

Question 2 –How many days has each customer visited the restaurant?

Question 3 –What was the first item from the menu purchased by each customer?

Question 4 –What is the most purchased item on the menu and how many times was it purchased by all customers?

Question 5 –Which item was the most popular for each customer?

Question 6 –Which item was purchased first by the customer after they became a member?

Question 7 –Which item was purchased just before the customer became a member?

Question 8 –What is the total items and amount spent for each member before they became a member?

Question 9 –If each $1 spent equates to 10 points and sushi has a 2x points multiplier - how many points would each customer have?

Question 10 –In the first week after a customer joins the program (including their join date) they earn 2x points on all items, not just sushi - how many points do customer A and B have at the end of January?

----- Bonus Questions



Question 1 –What is the total amount each customer spent at the restaurant?
SQL Query:

SELECT s.customer_id, SUM(m.price) AS total_spent
FROM sales s
JOIN menu m ON s.product_id = m.product_id
GROUP BY s.customer_id
ORDER BY s.customer_id;
Explanation

- "JOIN" combines the Sales and Menu tables using product_id.
- "SUM()" calculates the total amount spent.
- "GROUP BY" groups transactions customer-wise.
- "ORDER BY" sorts the results by customer ID.

Query Output

 

Business Insights

- Customer A spent the highest amount: 76.
- Customer B spent 74.
- Customer C spent 36.

Customer A generated the highest total spending among the three customers.

---

Question 2 – Customer Visit Frequency

Coming soon...

Question 3 – First Menu Item Purchased

Coming soon...

Question 4 – Most Purchased Menu Item

Coming soon...

Question 5 – Most Popular Item per Customer

Coming soon...

Question 6 – First Purchase After Membership

Coming soon...

Question 7 – Last Purchase Before Membership

Coming soon...

Question 8 – Spending Before Membership

Coming soon...

Question 9 – Customer Loyalty Points

Coming soon...

Question 10 – Special Loyalty Rewards

Coming soon...

---

Bonus Questions

Bonus 1 – Join All The Things

Coming soon...

Bonus 2 – Rank All The Things

Coming soon...
