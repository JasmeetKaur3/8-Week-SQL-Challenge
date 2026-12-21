Case Study #1 - Danny's Diner
https://8weeksqlchallenge.com/images/case-study-designs/1.png


Table of Contents

1. "Introduction" (#introduction)
2. "Problem Statement" (#problem-statement)
3. "Dataset Description" (#dataset-description)
4. "Entity Relationship Diagram" (#entity-relationship-diagram)
5. "Case Study Questions & Solutions" (#case-study-questions--solutions)
6. "Bonus Questions & Solutions" (#bonus-questions--solutions)
7. "Key Insights" (#key-insights)

Introduction
Danny seriously loves Japanese food so in the beginning of 2021, he decides to embark upon a risky venture and opens up a cute little restaurant that sells his 3 favourite foods: sushi, curry and ramen.

Danny’s Diner is in need of your assistance to help the restaurant stay afloat - the restaurant has captured some very basic data from their few months of operation but have no idea how to use their data to help them run the business.

Problem Statement
Danny wants to use the data to answer a few simple questions about his customers, especially about their visiting patterns, how much money they’ve spent and also which menu items are their favourite. Having this deeper connection with his customers will help him deliver a better and more personalised experience for his loyal customers.

He plans on using these insights to help him decide whether he should expand the existing customer loyalty program - additionally he needs help to generate some basic datasets so his team can easily inspect the data without needing to use SQL.

Danny has provided you with a sample of his overall customer data due to privacy issues - but he hopes that these examples are enough for you to write fully functioning SQL queries to help him answer his questions!

Danny has shared with you 3 key datasets for this case study:

sales
menu
members

Dataset Description:

The case study consists of three datasets:

- 1: sales
The sales table captures all customer_id level purchases with an corresponding order_date and product_id information for when and what menu items were ordered.
- 2: menu
The menu table maps the product_id to the actual product_name and price of each menu item.
- 3: members
The final members table captures the join_date when a customer_id joined the beta version of the Danny’s Diner loyalty program.

Entity Relationship Diagram:
------------

Case Study Questions:

1-What is the total amount each customer spent at the restaurant?
2-How many days has each customer visited the restaurant?
3-What was the first item from the menu purchased by each customer?
4-What is the most purchased item on the menu and how many times was it purchased by all customers?
5-Which item was the most popular for each customer?
6-Which item was purchased first by the customer after they became a member?
7-Which item was purchased just before the customer became a member?
8-What is the total items and amount spent for each member before they became a member?
9-If each $1 spent equates to 10 points and sushi has a 2x points multiplier - how many points would each customer have?
10-In the first week after a customer joins the program (including their join date) they earn 2x points on all items, not just sushi - how many points do customer A and B have at the end of January?

---
 Bonus Questions

Apart from the 10 main business questions, this case study includes two additional challenges to explore customer transactions and loyalty programme activity.

Bonus Question 1: Join All The Things

Create a combined dataset that displays customer transactions along with product details, prices, and membership status.

Objective: Combine the Sales, Menu, and Members tables using appropriate SQL joins.

Bonus Question 2: Rank All The Things

Create a ranking of products purchased by each customer after they became a member of the loyalty programme.

Objective: Use SQL window functions to rank customer purchases while keeping non-member transactions unranked.

---

Click Here to view all SQL solutions

