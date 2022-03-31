Welcome to the SQL_PRACTICE_PROBLEMS wiki!
I have collated some of the learning while solving the SQL problems obtained from various sources.
1) Using a self join for finding duplicates in a table is faster than applying group by and having clause.
2)Clauses:
commonly used clauses:
i)Having clause
ii)Order by
iii)Top
iv)Group by
v)Where
vi)Limit
vii)Like
viii)Partition by 
3)When to use a group by and when to use partition by?
As the name suggests, in the group by clause aggregation is performed and a single tuple for each group is returned. However in case of partition, the data is just partitioned into segments and the original data is still retained.  
Syntax with examples:
Group by:
Syntax:
SELECT column_name(s)
FROM table_name
WHERE condition
GROUP BY column_name(s)
ORDER BY column_name(s);
Example:
SELECT COUNT(CustomerID), Country
FROM Customers
GROUP BY Country;
Partition by:
Example:
SELECT Customercity, 
       AVG(Orderamount) OVER(PARTITION BY Customercity) AS AvgOrderAmount, 
       MIN(OrderAmount) OVER(PARTITION BY Customercity) AS MinOrderAmount, 
       SUM(Orderamount) OVER(PARTITION BY Customercity) TotalOrderAmount
FROM [dbo].[Orders];
4) Set operation A-B means for A={1,2,3} and B={2,3,4}, A-B= 1
5) Cartesian product is linking every tuple of a table with every other tuple of another table ie. A={1,2,3} and B={2,3} then we will have 6 new pairs on applying cartesian product
6)Relational algebra is a procedural language