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
Normalization:
1NF:
Every attribute(column) should have only single value
for example: a table
Name.   Phone num
varsha  123,456
chary   456
becomes after 1nF
Name.   Phone num
varsha  123
varsha  456
chary   456
2NF:
Must be in 1NF and no partial dependency.
Partial dependency:If the proper subset of candidate key determines non-prime attribute, it is called partial dependency.
Example:
STUD_NO.        COURSE_NO.        COURSE_FEE
1           123              123
1           124              123
2           234              145

applying 2NF
COURSE_FEE cannot alone decide the value of COURSE_NO or STUD_NO;
COURSE_FEE together with STUD_NO cannot decide the value of COURSE_NO;
COURSE_FEE together with COURSE_NO cannot decide the value of STUD_NO;
Hence,
COURSE_FEE would be a non-prime attribute, as it does not belong to the one only candidate key {STUD_NO, COURSE_NO} ;
But, COURSE_NO -> COURSE_FEE, i.e., COURSE_FEE is dependent on COURSE_NO, which is a proper subset of the candidate key. Non-prime attribute COURSE_FEE is dependent on a proper subset of the candidate key, which is a partial dependency and so this relation is not in 2NF.

To convert the above relation to 2NF,
we need to split the table into two tables such as :
Table 1: STUD_NO, COURSE_NO
Table 2: COURSE_NO, COURSE_FEE

3rd NF 
Must be in 2 NF,No transitive dependency that is a table must not be in a form where, A->B and B->c then A->C
Example:
In relation STUDENT given in Table 4,
FD set: {STUD_NO -> STUD_NAME, STUD_NO -> STUD_STATE, STUD_STATE -> STUD_COUNTRY, STUD_NO -> STUD_AGE}
Candidate Key: {STUD_NO}

For this relation in table 4, STUD_NO -> STUD_STATE and STUD_STATE -> STUD_COUNTRY are true. So STUD_COUNTRY is transitively dependent on STUD_NO. It violates the third normal form. To convert it in third normal form, we will decompose the relation STUDENT (STUD_NO, STUD_NAME, STUD_PHONE, STUD_STATE, STUD_COUNTRY_STUD_AGE) as:
STUDENT (STUD_NO, STUD_NAME, STUD_PHONE, STUD_STATE, STUD_AGE)
STATE_COUNTRY (STATE, COUNTRY)

BCNF(Boyce-Codd Normal Form)
It should be in the Third Normal Form.
And, for any dependency A → B, A should be a super key.
example: https://www.javatpoint.com/dbms-boyce-codd-normal-form

4NF:
It should be in BCNF
For a dependency A → B, if for a single value of A, multiple values of B exists, then the relation will be a multi-valued dependency.
example:https://www.javatpoint.com/dbms-forth-normal-form



Index Principle:
a)Database is in a file and when creating a DB we specify where this file is as well.
b)These files are split into logical blocks(not physical) of pages each 8KB.
c)These pages have rows inside them. The number of rows on each page is not the same. Pages have rows varying according to data size, and a row can only be on one page. Indeed, SQL Server doesn’t read the rows and instead accesses the data by reading the pages.
d)Aggregation of 8 consecutive pages called extent is formed-[Logical Batching] size is 64KB. When an extent is fully loaded, the subsequent entry is made into a new extent at the size of the entry.
e)https://medium.com/trendyol-tech/sql-server-index-architecture-b320999547c4
