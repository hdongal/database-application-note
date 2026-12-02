# Database Applications

## Week 4 - Relational Database Partitioning

### W4 - What's happening this week
#### Week 4

##### Relational Database Partitioning

###### Overview

This week examines database partitioning as a way to improve performance.

###### Learning Outcomes

- Students learn how to use database partitioning to improve performance

###### Topic Checklist

- Database partitioning

###### Learning Activities

| Section | Activity | Duration |
| --- | --- | --- |
| Pre-class preparation | Read lecture slides before coming to class. | 1 hour |
| Post-class activities | Complete the exercises if you have not done so. | 1 hour |

**In-class Materials**

### W4 - Learning Materials
###### Week 4 Learning Materials

  **Partitioning**

### 04_Partitioning.pdf
[p.1]
###### Database Partitioning

###### ISYS2099 | ISYS3434 · Database Applications · Week 4

###### Tom Huynh School of Science, Engineering & Technology RMIT University Vietnam

![](images/57450952-p1.jpg)

[p.2]
###### Today's plan

###### 01 02 03 04 05

###### Why partition? Vertical vs RANGE and HASH, KEY and Performance

| horizontal | LIST | rules |  |  |
| --- | --- | --- | --- | --- |
| The big-table | Two ways to split a | Choosing a method; | Even spreads, | Pruning, EXPLAIN, |
| problem, what | table, and when each | ranges and lists of | subpartitions, rules, | partitions with indexes |
| partitioning is, | helps | values | management |  |

sharding

≈ 11 min | ≈ 12 min | ≈ 16 min | ≈ 24 min | ≈ 20 min

Along the way: 4 solo activities and 4 checkpoints. Then the tutorial: partition sales by year (RANGE), students by campus (LIST) and transactions by customer (HASH or KEY).

[p.3]
#### 01

###### —

###### Why Partition?

###### Part 01

The big-table problem | What partitioning is | Partitioning vs sharding

![](images/57450952-p3.jpg)

[p.4]
###### Six years of sales, seven months of questions

This week's tutorial table: 100,000 sales from 2020 to 2025. Not partitioned

J | F | M | A | M | J | J | A | S | O | N | D

###### 100,000

2020 rows read to find 9,737 matches 2021

2022 | Partitioned by year

2023

###### 33,201

2024 | rows read: only p2024 and p2025

2025

months the query needs | partitions read if split by year

Same query, same data, measured with EXPLAIN ANALYZE. The longer the history,

SELECT SUM(amount) FROM sales | the bigger the saving.

```
WHERE sale_date BETWEEN '2024-12-01' AND '2025-07-03';
```

[p.5]
###### Partitioning: one table, many pieces

sales | Partitioning

rows routed by

one logical table: what your SQL sees | YEAR(sale_date)

Dividing one very large table into smaller pieces that the DBMS stores and manages separately.

- Every partition has the same columns
- Each row lives in exactly one partition

p2020 | p2021 | p2022 | p2023 | p2024 | p2025 | • A partitioning function picks which one

- Queries still use one table name

Stored separately: one file per partition, e.g. sales#p#p2024.ibd

The goal: touch less data, so big-table queries run faster and maintenance gets easier.

[p.6]
###### Why partition? Four payoffs

###### Faster queries Instant clean-up

| MySQL reads only the partitions that can match the | Remove a whole year in one statement instead of |
| --- | --- |
| WHERE clause (pruning). | deleting millions of rows. |

```
WHERE sale_date >= '2025-01-01' -- p2025 only ALTER TABLE sales DROP PARTITION p2020;
```

###### Maintenance one piece at a time Bigger tables

| Rebuild, analyze, check, load or empty a partition, | Each partition is its own file, so one table can grow |
| --- | --- |
| not the whole table. | beyond one file or one disk. |

```
ALTER TABLE sales REBUILD PARTITION p2025; sales#p#p2020.ibd ... sales#p#p2025.ibd
```

One idea behind all four: MySQL can work on one partition without touching the others.

[p.7]
###### Your SQL does not change

###### Normal query MySQL picks the partitions Explicit selection you name the partition

```
  SELECT weather_station, AVG(rainfall) SELECT weather_station, AVG(rainfall)
  FROM weather_data FROM weather_data PARTITION (p2019)
  WHERE state = 'VIC' AND year = 2019 WHERE state = 'VIC'
  GROUP BY weather_station; GROUP BY weather_station;
No mention of partitions. If weather_data is partitioned by year, Rarely needed. Works in SELECT, INSERT, UPDATE and DELETE;
```

MySQL reads only the 2019 partition by itself. | rows in other partitions are simply not seen.

###### Rows route themselves No app changes Check with EXPLAIN

| an INSERT lands in the right partition | partition an existing table with ALTER | the partitions column shows what is |
| --- | --- | --- |
| TABLE | read |  |

[p.8]
###### Split it yourself, or let MySQL do it?

###### ✘ DIY: one table per year ✔ Built-in partitioning

```
                                                                              sales
sales_2023 sales_2024 sales_2025
```

p2023 | p2024 | p2025

```
SELECT ... FROM sales_2024
                                                        SELECT ... FROM sales
UNION ALL
                                                        WHERE sale_date >= '2024-06-01';
SELECT ... FROM sales_2025;
```

- The app must know which table to use • One table name for every query
- Cross-year questions need UNION ALL • MySQL picks the partitions to read
- New table and code changes every year • Next year = one ALTER TABLE statement

Both keep one piece per year. The difference is who does the routing: your code, or MySQL.

[p.9]
###### Partitioning vs sharding

Partitioning Sharding app / router one MySQL server

```
sales
```

| server 1 | server 2 | server 3 |  |
| --- | --- | --- | --- |
| p0 | p1 | p2 | p3 |
| customers A to H | customers I to P | customers Q to Z |  |

| Partitioning | Sharding |  |
| --- | --- | --- |
| Data lives on | one database server | many servers, each holding a shard |
| Who routes queries | MySQL, automatically | your application or a routing layer |
| Grows by | adding partitions on that server | adding servers |
| Choose it when | a table is huge but one server copes | data or traffic outgrows one server |

[p.10]
###### Checkpoint 1: which query should she write?

```
SELECT * FROM `sales#p#p2025` WHERE MONTH(sale_date) =
```

###### Checkpoint 1 of 4 1

```
3;
```

sales is partitioned BY RANGE (YEAR(sale_date)) into six yearly partitions.

```
SELECT * FROM sales WHERE sale_date >= '2025-03-01'
```

2

```
A developer needs every sale from March 2025. AND sale_date < '2025-04-01';
```

p2020 | p2021 | p2022 | p2023 | p2024 | p2025

```
3 SELECT * FROM sales_2025 WHERE MONTH(sale_date) = 3;
```

###### Which query should she write?

```
SELECT * FROM sales PARTITION (p2024) WHERE sale_date
```

4

```
>= '2025-03-01' AND sale_date < '2025-04-01';
```

Vote: decide alone for 20 seconds, then post 1 to 4 in the chat

[p.11]
#### 02

###### —

###### Vertical vs Horizontal

###### Part 02

Two ways to cut a table | Vertical | Horizontal | Good use cases

![](images/57450952-p11.jpg)

[p.12]
###### Two ways to cut a table

###### Original table Vertical: split the columns Horizontal: split the rows

| id | type | amt | date | contract |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| id | type | amt | date | contract | id | type | amt | date | id | contract |

p2023

id | type | amt | date | contract

p2024

id | type | amt | date | contract

p2025

| marker = year of the row; amber = a big | Both pieces keep the key id so rows can be | Every piece has all the columns, but only some of |
| --- | --- | --- |
| BLOB column | joined back. | the rows. |

| Vertical = fewer columns per table. A schema design you | Horizontal = fewer rows per partition. This is what MySQL's |
| --- | --- |
| build yourself. | PARTITION BY does. |

[p.13]
###### Vertical partitioning: split off heavy columns

| Before | After |  |
| --- | --- | --- |
| PropertySales | PropertySalesData | PropertySalesContracts |

1 : 1

| SaleID | SaleID | SaleID |
| --- | --- | --- |
| PropertyType | PropertyType | SaleContract BLOBSaleContract BLOB |
| Amount | Amount | big, and rarely needed |
| SaleDate | SaleDate |  |
| SaleContract BLOBSaleContract BLOB | short rows: scans read far fewer pages |  |

###### Helps most when all three are true

1 2 3 Also for security: keep sensitive columns (password hashes,

Queries scan the | Rows are long | Queries need only a | salaries) in their own table with

###### + +

whole table | (BLOBs, long text) | few columns | tighter privileges.

[p.14]
###### Vertical partitioning in MySQL is a design job

MySQL's PARTITION BY only splits rows. To split columns, you create the two tables yourself, then glue them back together:

###### A A view that joins them B A combined table kept in sync

```
CREATE VIEW PropertySalesAll AS CREATE TRIGGER sync_all
SELECT d.*, c.SaleContract AFTER INSERT ON PropertySalesContracts
FROM PropertySalesData d FOR EACH ROW
JOIN PropertySalesContracts c INSERT INTO PropertySalesAll
  USING (SaleID); SELECT ... ;
```

| ✔ Always up to date, no extra storage | ✔ Fast reads: no join needed |
| --- | --- |
| ✘ The join runs every time you read it | ✘ Extra storage, slower writes, sync logic |

Views and triggers are next week's topic. Today, just know vertical splits are built, not declared.

[p.15]
Horizontal partitioning: same columns, fewer rows sales (what you query)

- Each partition is a sub-table

| sale_id | sale_date | amount | 2 | 2023-11-20 | 75.50 | with every column, holding a |
| --- | --- | --- | --- | --- | --- | --- |
| p2023 | subset of the rows. |  |  |  |  |  |

```
1 2024-03-02 120.00 4 2023-05-09 42.00
```

- A rule on the partition key (here

2 | 2023-11-20 | 75.50 | the year of sale_date) decides

where each row goes.

```
3 2025-01-15 310.00 1 2024-03-02 120.00
```

p2024

- This is what MySQL's PARTITION

```
4 2023-05-09 42.00 by year 6 2024-08-01 18.25
```

BY does. The rest of today is

5 | 2025-06-30 | 99.90 | horizontal.

```
6 2024-08-01 18.25 3 2025-01-15 310.00
```

p2025

```
5 2025-06-30 99.90
```

| Full scan becomes a partition scan | Local indexes |
| --- | --- |
| a query for 2024 reads one partition, not the whole table | each partition has its own, smaller index trees |

[p.16]
###### Where horizontal partitioning shines

###### 1 2 3

###### Data warehouses Time series Naturally grouped data

- Partition on time • Sensor and weather readings, logs • By region, campus or category
- Report on time ranges • Most queries want recent data • Most queries stay in one group
- Drop old periods cleanly • Older data summarised or archived • Groups are known in advance

```
WHERE sale_date >= '2025-01-01' WHERE reading_date = '2025-07-02' WHERE campus = 'SGS'
```

Common thread: most queries filter on the same column. That column becomes your partition key.

[p.17]
###### Solo activity: which tool fits each table?

SOLO ACTIVITY | Index | Split columns | Partition rows | Shard

###### Task

```
1 students 2 member_profiles
```

On your own, choose the best tool

| for each of the four tables. | 200,000 rows. Almost every query finds one | Each row carries about 2 KB of bio and |
| --- | --- | --- |
| student: WHERE student_id = ? | settings text. 95% of queries read only name, |  |

email and tier.

Tool: | Why: | Tool: | Why:

###### Time: 4 minutes

```
3 sensor_readings 4 ride_trips
```

###### Post in the chat

| 1 billion rows over 5 years. Reports ask for | A ride app's write traffic is now too high for |  |  |
| --- | --- | --- | --- |
| One choice per table, plus a one-line | last month; the oldest year is deleted every | one MySQL server, even with good indexes. |  |
| reason, at 3 minutes. | year. |  |  |
| Tool: | Why: | Tool: | Why: |

[p.18]
#### 03

###### —

###### RANGE and LIST

###### Part 03

Four methods | Choosing one | RANGE | LIST | COLUMNS variants

![](images/57450952-p18.jpg)

[p.19]
###### Four ways MySQL can split the rows

```
   RANGE LIST HASH KEY
VALUES LESS THAN VALUES IN PARTITIONS n PARTITIONS n
```

| MOD(id, 4) | MySQL's own hash |  |  |  |  |  |  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| p0 | p1 | p2 | 1,4 | 2,5 | 3,6 |  |  |  |  |  |  |  |  |
| <10 | <20 | <30 | p0 | p1 | p2 | p0 | p1 | p2 | p3 | p0 | p1 | p2 | p3 |
| Good for | Good for | Good for | Good for |  |  |  |  |  |  |  |  |  |  |
| dates, prices, ids in order | regions, store ids, | even spread of integer | even spread, any type but |  |  |  |  |  |  |  |  |  |  |
| categories | values | TEXT/BLOB |  |  |  |  |  |  |  |  |  |  |  |

Tutorial Ex 1 | Tutorial Ex 2 | Tutorial Ex 3 | Tutorial Ex 3

COLUMNS variants: RANGE COLUMNS and LIST COLUMNS compare column values directly: dates, strings, even several columns.

[p.20]
Which method? A quick decision guide yes

```
RANGE / RANGE COLUMNS
```

Filter on ranges?

(dates, amounts)

Tutorial Ex 1: sales by year

no | First ask:

which column do yes

LIST / LIST COLUMNS | most WHERE clauses

Known list of values? filter on?

(campus, region)

Tutorial Ex 2: students by campus

That column is usually no your partition key.

| yes | Tutorial: sale_date, |
| --- | --- |
| HASH | campus, customer_id. |

Integer key?

(just want an even spread)

Tutorial Ex 3: transactions by customer no

KEY strings, several columns, or the primary key

[p.21]
RANGE: each partition holds values below a limit store_id 1 to 25

```
CREATE TABLE employees (
  id INT NOT NULL,
```

p0 | p1 | p2 | p3 | none

```
fname VARCHAR(30),
hired DATE NOT NULL, 1 6 11 16 21
store_id INT
```

| ) | store_id | goes to why |  |
| --- | --- | --- | --- |
| PARTITION BY RANGE (store_id) ( | 5 | p0 | 5 < 6 |

```
PARTITION p0 VALUES LESS THAN (6),
```

6 | p1 | not < 6, but < 11 (limits exclude)

```
PARTITION p1 VALUES LESS THAN (11),
```

PARTITION p2 VALUES LESS THAN (16), | 20 | p3 | 20 < 21

```
PARTITION p3 VALUES LESS THAN (21)
```

NULL | p0 | NULL counts as lower than any value

```
);
```

21 | ERROR no partition with a limit above 21

Rule: a partition holds values ≥ the previous limit and < its own, so MySQL picks the first partition whose limit is greater than the value. Limits must be strictly increasing.

[p.22]
###### No partition for 21? Add a catch-all

Fix 1: when you create the table

```
mysql> INSERT INTO employees
    -> VALUES (5, 'Lan', '2025-03-01', 21);
                                                        PARTITION p3 VALUES LESS THAN MAXVALUE
ERROR 1526 (HY000): Table has no
partition for value 21
```

Fix 2: on the existing table

```
ALTER TABLE employees ADD PARTITION
  (PARTITION pmax VALUES LESS THAN MAXVALUE);
```

Every new store above 20 would break INSERTs. Same for LIST: a value that is not listed is rejected.

###### MAXVALUE Trade-off NULL

| is above every possible value. Only the | once pmax exists you cannot ADD a | is treated as lower than any value, so in |
| --- | --- | --- |
| last partition may use it. | higher partition; you REORGANIZE | RANGE it lands in the first partition. |

pmax instead (Part 4).

[p.23]
###### RANGE on dates: partition by an expression

YEAR(order_date) decides the partition

```
CREATE TABLE orders (
```

order_id | INT NOT NULL, | p2022 | p2023 | p2024 | pmax

```
order_date DATE NOT NULL
```

2022 | 2023 | 2024 | 2025 +

```
)
PARTITION BY RANGE (YEAR(order_date)) (
  PARTITION p2022 VALUES LESS THAN (2023), order_date YEAR() partition
  PARTITION p2023 VALUES LESS THAN (2024), '2023-12-31' 2023 p2023
  PARTITION p2024 VALUES LESS THAN (2025),
  PARTITION pmax VALUES LESS THAN MAXVALUE '2024-01-01' 2024 p2024
); '2031-05-09' 2031 pmax
```

The expression must return an integer YEAR(), TO_DAYS() and TO_SECONDS() are the usual choices

Monthly partitions? RANGE (TO_DAYS(order_date)) with limits like TO_DAYS('2024-02-01')

RANGE (order_date) on its own fails error 1697: limits must be INT. Use RANGE COLUMNS (next slide)

[p.24]
###### RANGE COLUMNS: no function needed

| One date column, no function | Which partition? Compare left to right |  |
| --- | --- | --- |
| PARTITION BY RANGE COLUMNS (order_date) ( | (a1, a2) | goes to because |

```
PARTITION p2023 VALUES LESS THAN ('2024-01-01'),
```

PARTITION p2024 VALUES LESS THAN ('2025-01-01'), | (4, 'ABC') | p0 | 4 < 5

```
PARTITION pmax VALUES LESS THAN (MAXVALUE));
```

| (5, 'AAA') | p0 | 5 = 5, then 'AAA' < 'ZZZ' |  |
| --- | --- | --- | --- |
| Several columns | (5, 'ZZZ') | p1 | equal to (5,'ZZZ'): not less |
| CREATE TABLE rc (a1 INT, a2 CHAR(3), a3 INT) | (20, 'ABC') | p1 | 20 = 20, any a2 < MAXVALUE |

```
PARTITION BY RANGE COLUMNS (a1, a2) (
```

PARTITION p0 VALUES LESS THAN (5, 'ZZZ'), | (25, 'A') | p2 | 25 > 20

```
PARTITION p1 VALUES LESS THAN (20, MAXVALUE),
PARTITION p2 VALUES LESS THAN (MAXVALUE, MAXVALUE));
```

Like sorting names: compare a1 first; only a tie looks at a2.

Columns only, no expressions. Types: integers, DATE, DATETIME, CHAR and VARCHAR. Pruning works directly on conditions such as order_date >= '2024-06-01'.

[p.25]
###### Checkpoint 2: where do these rows go?

###### Checkpoint 2 of 4 1 p2022, then ERROR 1526

```
CREATE TABLE orders (order_id INT NOT NULL,
                   order_date DATE NOT NULL)
```

###### PARTITION BY RANGE (YEAR(order_date)) ( 2 ERROR 1526 for both rows

```
PARTITION p2022 VALUES LESS THAN (2023),
PARTITION p2023 VALUES LESS THAN (2024),
PARTITION p2024 VALUES LESS THAN (2025));
```

###### 3 p2022, then p2024 Two INSERTs, one after the other:

```
order_date '2019-06-15' then '2025-01-01'
```

Note: there is no MAXVALUE partition.

###### 4 ERROR 1526, then p2024

Vote: decide alone for 20 seconds, then post 1 to 4 in the chat

[p.26]
###### LIST: each partition owns a set of values

```
CREATE TABLE employees ( pNorth 3 5 6 9 17
  id INT NOT NULL,
  fname VARCHAR(30),
```

store_id INT | pEast | 1 | 2 | 10 | 11 | 19 | 20

```
)
PARTITION BY LIST (store_id) (
  PARTITION pNorth VALUES IN (3,5,6,9,17), pWest 4 12 13 14 18
  PARTITION pEast VALUES IN (1,2,10,11,19,20),
  PARTITION pWest VALUES IN (4,12,13,14,18),
  PARTITION pCentral VALUES IN (7,8,15,16) pCentral 7 8 15 16
);
```

store_id | result

- Plain LIST matches integers only; for strings use LIST COLUMNS.

9 | pNorth

- MySQL has no DEFAULT partition: every value you insert must be

| listed. | 21 | ERROR 1526: not in any list |
| --- | --- | --- |
| NULL | ERROR, unless some list includes NULL |  |

Use LIST when the groups are known and stable: regions, campuses, product lines.

[p.27]
###### LIST COLUMNS: lists of strings or dates

```
CREATE TABLE marks (score INT, grade CHAR(2))
PARTITION BY LIST COLUMNS (grade) (
  PARTITION pHappy VALUES IN ('HD', 'DI'), pHappy pOK pSad
  PARTITION pOK VALUES IN ('CR', 'PA'),
                                                      HD DI CR PA NN
  PARTITION pSad VALUES IN ('NN')
);
```

INSERT INTO marks VALUES (0, 'XX'); → ERROR 1526: Table has no partition for value from column_list

Think about before you code:

###### Tutorial Ex 2 preview

| RMIT student records split by campus: | • Which column type suits campus? |
| --- | --- |
| City, Brunswick, Bundoora, SGS, HN | • Do 'sgs' and 'SGS' land in the same partition? |
| five campuses, five partitions | • What happens when a sixth campus opens? |

[p.28]
#### 04

###### —

###### HASH, KEY and Rules

###### Part 04

HASH | KEY | Subpartitions | The unique-key rule | Managing partitions

![](images/57450952-p28.jpg)

[p.29]
###### HASH: let MySQL spread the rows

###### Use HASH when

```
101 102 103 104 205 310 999 1000
```

- there is no natural range or list
- you want partitions of similar size
- ranges would be badly unbalanced

```
MOD(store_id, 4)
```

```
CREATE TABLE employees (
  id INT NOT NULL,
```

p0 | p1 | p2 | p3

```
store_id INT
```

remainder 0 | remainder 1 | remainder 2 | remainder 3

```
)
PARTITION BY HASH (store_id) PARTITIONS 4;
                                                              104 101 102 103
```

```
1000 205 310 999
```

partition number = MOD(store_id, 4)

Same remainder, same partition. 101, 102, 103 and 104 land in four different partitions, so consecutive ids spread evenly.

[p.30]
###### HASH expressions: integer and deterministic

###### PARTITION BY ... What happens LINEAR HASH

A powers-of-two algorithm. Adding, dropping

HASH(store_id) | ✔ integer column: simple and even | or merging partitions is much faster on huge

tables, but rows spread less evenly.

HASH(YEAR(hired)) | ✔ allowed, but each year's rows share a partition

ids 1 to 12 into 6 partitions:

| HASH(fname) | ✘ error 1659: not an integer. Use KEY(fname) |
| --- | --- |
| rejected: random, so a row could never be found | HASH |

```
HASH(RAND()) ✘
```

again error 1486: a constant puts every row in one

```
HASH(5) ✘ LINEAR
```

partition

MySQL manual tip: the best hashing expression uses a single column whose value rises or falls consistently with the column, so MySQL can still prune short ranges.

Partitioned by HASH(store_id), the query WHERE store_id BETWEEN 101 AND 102 reads only p1 and p2.

[p.31]
###### KEY: like HASH, but MySQL picks the function

Empty KEY() = use the primary key

| HASH | KEY |  |
| --- | --- | --- |
| CREATE TABLE k1 ( | MOD of your integer |  |
| Hash function | MySQL's internal hash |  |
| id | INT NOT NULL PRIMARY KEY, | expression |

```
name VARCHAR(20)
```

one or more columns, most

) PARTITION BY KEY() PARTITIONS 2; | Columns | one integer expression

types primary key, or a NOT

Any type except TEXT/BLOB, even strings | Empty ( ) | not allowed

NULL unique key

| PARTITION BY KEY (fname) PARTITIONS 4; | strings or multi-column |
| --- | --- |
| Pick it when | the key is already an integer |

keys

###### Tutorial Ex 3 preview: transactions by customer

Four partitions on customer_id (a positive integer), as even as possible. HASH or KEY? Both work: pick one, insert a few rows, then check where each row went.

[p.32]
###### Subpartitioning: partitions inside partitions

```
                                                                                              HASH(TO_DAYS(purchased))
CREATE TABLE ts (id INT, purchased DATE)
```

PARTITION BY RANGE (YEAR(purchased)) | subpartition 0 | subpartition 1

```
SUBPARTITION BY HASH (TO_DAYS(purchased))
SUBPARTITIONS 2 ( p0 p0sp0 p0sp1
```

YEAR < 1990

```
PARTITION p0 VALUES LESS THAN (1990),
PARTITION p1 VALUES LESS THAN (2000),
PARTITION p2 VALUES LESS THAN MAXVALUE p1 p1sp0 p1sp1
```

1990 to 1999

```
);
```

Typical use: two dimensions, such as year first, then an even spread | p2 | p2sp0 | p2sp1

2000 onwards inside each year.

Names shown are the ones MySQL generates automatically.

| Only RANGE or LIST tables | Subpartitions use | 3 partitions × 2 = 6 |
| --- | --- | --- |
| can be subpartitioned | HASH or KEY | physical pieces (files) |

[p.33]
###### Solo puzzle: will these tables work?

MySQL rule: every column used in the partitioning expression must be part of every unique key, including the primary key.

How would you partition this table by Q1 Is this statement valid? Q2 DeptNo?

```
CREATE TABLE T ( CREATE TABLE Employee (
  id INT NOT NULL PRIMARY KEY, SSN INT NOT NULL PRIMARY KEY,
  name VARCHAR(50) NOT NULL Name VARCHAR(50) NOT NULL,
) DeptNo INT NOT NULL
PARTITION BY KEY (name); );
```

| On your own, 90 seconds. Produce in the chat: VALID or | On your own, 90 seconds. Produce in the chat: the |
| --- | --- |
| ERROR, plus a one-line reason. | corrected CREATE TABLE with its PARTITION BY clause. |

[p.34]
###### Why the rule exists, and how to fix it

###### Why? Q1 Error Q2 Add DeptNo to the key

Each partition checks uniqueness only inside itself (indexes are local).

```
                                                                                        CREATE TABLE Employee (
ERROR 1503: A PRIMARY KEY must include
all columns in the table's partitioning SSN INT NOT NULL,
function Name VARCHAR(50),
                                                                                         DeptNo INT NOT NULL,
```

p0 | id 7 'An'

```
  PRIMARY KEY (SSN, DeptNo)
) PARTITION BY HASH (DeptNo)
```

Fix: add name to the key

```
PARTITIONS 4;
```

###### ?

```
PRIMARY KEY (id, name)
                                      p1 id 7 'Binh'
```

Trade-off: the database now only

| Or partition by id instead: then the existing | guarantees (SSN, DeptNo) is unique. The |
| --- | --- |
| key already contains the partition column. | same SSN could appear in two |
| If name picks the partition, two rows with id | departments. |

7 can hide in different partitions. Nobody would see the duplicate.

[p.35]
Other limits to know before you partition a partitioned InnoDB table cannot have one or

No foreign keys be referenced by one (error 1506)

the Week 2 full-text search cannot be used on a | Planning your group project?

No FULLTEXT indexes partitioned table

Partition only a big table that really needs it.

RANGE, LIST and HASH need an integer; | Its foreign keys go away, so your

Integer expressions

otherwise use COLUMNS or KEY | application has to keep that data

consistent.

At most 8,192 partitions per table, subpartitions included

all partitions of a table use the same engine

One storage engine

(InnoDB)

[p.36]
###### Solo activity: design the partitioning

SOLO ACTIVITY

```
A gate_log (log_id INT PRIMARY KEY, card_id INT, entry_time DATETIME)
```

Task 5 years of campus gate entries. Reports ask for one month at a time. Every year the oldest year is deleted. Choose the method, the partition key and the new PRIMARY KEY for each table. Mind the unique-key

```
rule. stock (stock_id INT PRIMARY KEY, warehouse_id INT, product_id INT, qty
```

###### B

```
INT)
```

9 warehouses. North: 1, 2, 5. Central: 3, 7, 8. South: 4, 6, 9. Each regional

Time: 5 minutes manager queries only their own region.

Post in the chat Method, key and new PRIMARY C sessions (session_id BIGINT PRIMARY KEY, user_id INT, started DATETIME)

KEY for all three, plus the full

PARTITION BY clause for one table. | Hundreds of millions of rows. Almost every query is WHERE user_id = ?. No

natural groups; you want 8 equal pieces.

[p.37]
###### Check how the rows are spread

Tutorial sales table, partitioned by year

```
SELECT PARTITION_NAME, TABLE_ROWS
FROM INFORMATION_SCHEMA.PARTITIONS
WHERE TABLE_SCHEMA = DATABASE()
  AND TABLE_NAME = 'sales';
```

Why check?

spot a hot or empty partition (skew) and confirm rows went where you expected

TABLE_ROWS is an estimate run ANALYZE TABLE sales first, or count exactly with FROM sales PARTITION (p2024)

Numbering

PARTITIONS n names them p0 to p(n-1); ordinal positions start

at 1 | Balanced: about 16,700 rows each (random dates spread evenly).

[p.38]
###### Managing partitions with ALTER TABLE

| Task | ALTER TABLE t1 ... | Notes |
| --- | --- | --- |
| Add a partition | ADD PARTITION (PARTITION p3 VALUES LESS THAN (2002)) | RANGE: only above the top limit |
| Remove old data | DROP PARTITION p0, p1 | RANGE/LIST only; rows deleted too |
| Empty one partition | TRUNCATE PARTITION p0 | keeps the partition definition |
| Split or merge | REORGANIZE PARTITION pmax INTO (...) | the way to grow past MAXVALUE |
| Change HASH count | ADD PARTITION PARTITIONS 2 / COALESCE PARTITION 2 | rows are redistributed |
| Repartition | PARTITION BY HASH(id) PARTITIONS 4 | rebuilds the whole table |
| Maintenance | REBUILD \| ANALYZE \| CHECK \| REPAIR PARTITION p0 | InnoDB: OPTIMIZE rebuilds every partition |
| Undo it all | REMOVE PARTITIONING | data kept, one plain table again |

Highlighted rows are the two you will use most: a rolling window (next slide).

[p.39]
###### A rolling window: add next year, drop the oldest

p2020 | p2021 | p2022 | p2023 | p2024 | p2025 | p2026 | pmax

| 2 | 1 |
| --- | --- |
| drop the oldest | split a new year off pmax |

###### -- 1. before the new year: split it off empty pmax Why DROP beats DELETE

```
ALTER TABLE sales REORGANIZE PARTITION pmax INTO (
  PARTITION p2026 VALUES LESS THAN (2027), DELETE FROM sales
  PARTITION pmax VALUES LESS THAN MAXVALUE); WHERE sale_date < '2021-01-01'
```

-- 2. archive if needed, then drop the oldest year | visits and logs every one of those rows; slow on

```
ALTER TABLE sales DROP PARTITION p2020; millions
```

```
DROP PARTITION p2020
```

Common in practice: logs, orders and sensor data often keep a fixed | removes one file: near-instant, whatever the size

window (say, the last six years) this way.

[p.40]
###### Checkpoint 3: what happens after a DROP?

###### Checkpoint 3 of 4 1 ERROR 1526: no partition for 2020

```
sales RANGE (YEAR(sale_date))
```

p2020 | p2021 | p2022 | p2023 | p2024 | p2025 | pmax | 2 | The row is stored in p2021

dropped

```
ALTER TABLE sales DROP PARTITION p2020;
```

###### 3 MySQL re-creates p2020 for the row

Next, someone inserts a sale dated '2020-07-07'.

###### What happens?

###### 4 The row is stored in pmax

Vote: decide alone for 20 seconds, then post 1 to 4 in the chat

[p.41]
#### 05

###### —

###### Partitioning for Performance

###### Part 05

Pruning | EXPLAIN | Pruning-friendly SQL | Partition-wise joins | With indexes

![](images/57450952-p41.jpg)

[p.42]
###### Partition pruning: skip what cannot match

```
SELECT SUM(amount) FROM sales_monthly WHERE sale_date BETWEEN '2025-03-01' AND '2025-03-31';
```

sales_monthly: one partition for each month of 2025

Jan | Feb | Mar | Apr | May | Jun | Jul | Aug | Sep | Oct | Nov | Dec

✘ | ✘ | scan | ✘ | ✘ | ✘ | ✘ | ✘ | ✘ | ✘ | ✘ | ✘

| 1 | 2 | 3 | 4 |
| --- | --- | --- | --- |
| Read the WHERE clause | Compare with the limits | Mark what can match | Scan only those |
| sale_date in March 2025 | of every partition | only the March partition | 11 of 12 skipped |

Pruning happens before a single row is read: the optimizer only needs the WHERE clause and the partition definitions.

[p.43]
###### Checkpoint 4: which partitions are scanned?

```
CREATE TABLE t1 ( SELECT fname, lname, region_code, dob
  fname VARCHAR(50) NOT NULL, FROM t1
  lname VARCHAR(50) NOT NULL, WHERE region_code > 125
  region_code TINYINT UNSIGNED NOT NULL, AND region_code < 130;
  dob DATE NOT NULL
```

) | 126 to 129

region_code 0 to 255

```
PARTITION BY RANGE (region_code) (
  PARTITION p0 VALUES LESS THAN (64),
```

PARTITION p1 VALUES LESS THAN (128), | p0 | p1 | p2 | p3

```
  PARTITION p2 VALUES LESS THAN (192),
  PARTITION p3 VALUES LESS THAN MAXVALUE 0 64 128 192 255
);
```

1 | p1 only | 2 | p1 and p2

Hint: the range is small, but where does it sit compared with the

limits? | 3 | p0, p1, p2 and p3 | 4 | p2 only

Vote: decide alone, then post 1 to 4 in the chat. Source: MySQL 8.4 Reference Manual, Partition Pruning.

[p.44]
###### See pruning in EXPLAIN: the partitions column

```
EXPLAIN SELECT SUM(amount) FROM sales WHERE sale_date BETWEEN '2024-12-01' AND '2025-07-03';
```

Before: plain table | Rows read (EXPLAIN ANALYZE)

```
table partitions type key rows filtered Extra
```

plain | 100,000

```
sales NULL ALL NULL 100035 11.11 Using where
```

After: RANGE by YEAR(sale_date), 6 partitions | partitioned | 33,201

```
table partitions type key rows filtered Extra
```

matching | 9,737

```
sales p2024,p2025 ALL NULL 32549 11.11 Using where
```

```
partitions
                                                   type is still ALL
```

lists the partitions that will be read. NULL = the table is it is a full scan, but of two partitions instead of six not partitioned

[p.45]
Write WHERE clauses that pruning can use sales partitioned BY RANGE (YEAR(sale_date)), 6 partitions

WHERE ... | partitions read

```
sale_date BETWEEN '2024-12-01' AND '2025-07-03' p2024, p2025 ✔
```

###### Surprise!

sale_date >= '2024-01-01' AND sale_date < '2025-01-01' | p2024 | ✔ | YEAR(sale_date) = 2024 is not

pruned, even though the table is

sale_date IN ('2021-05-05', '2023-05-05') | p2021, p2023 | ✔ | partitioned BY YEAR(sale_date).

Same lesson as Week 3: keep the bare

YEAR(sale_date) = 2024 | all 6 | ✘ | column on one side of the comparison.

Then check EXPLAIN.

```
MONTH(sale_date) = 3 all 6 ✘
```

amount > 9000 | all 6 | ✘

Tested on MySQL 8.0 with the tutorial data. Conditions on other columns (amount) cannot prune: they say nothing about the year.

[p.46]
###### Solo activity: make it prunable

| SOLO ACTIVITY | sales |  |  |  |  |
| --- | --- | --- | --- | --- | --- |
| p2020 | p2021 | p2022 | p2023 | p2024 | p2025 |

```
BY RANGE (YEAR(sale_date))
```

###### Task

| Each WHERE clause reads all six | Rewrite: |  |
| --- | --- | --- |
| partitions. Rewrite it so MySQL can | 1 | WHERE YEAR(sale_date) = 2023 |

partitions = prune.

```
WHERE DATE_FORMAT(sale_date, '%Y-%m') = Rewrite:
```

2

'2025-03' | partitions =

###### Time: 4 minutes

###### Post in the chat

Rewrite:

```
3 WHERE YEAR(sale_date) IN (2020, 2021)
```

For each clause: your rewrite, and | partitions =

what EXPLAIN will print in the partitions column.

Bonus if you finish early: WHERE sale_date + INTERVAL 30 DAY >= '2025-01-01'

[p.47]
###### Partition-wise joins: an idea from other DBMSs

Both tables partitioned the same way on the join column

orders | order_items | Oracle and PostgreSQL (when enabled) can do this

automatically. ⋈

p0 | p0 | MySQL 8 does not: EXPLAIN shows one ordinary join

across all partitions. ⋈

| p1 | p1 |
| --- | --- |
| ⋈ | In MySQL you can restrict a join by hand |
| p2 | p2 |

```
                                        SELECT o.order_id, i.product_id
⋈ FROM orders PARTITION (p0) AS o
```

p3 | p3

```
JOIN order_items PARTITION (p0) AS i
  ON o.order_id = i.order_id;
```

Four small joins instead of one big one; they can run in parallel.

Explicit partition selection works in SELECT, INSERT, UPDATE and DELETE. Use it for testing and maintenance more than for everyday queries.

[p.48]
###### Partitioning vs indexing

| Index | Partitioning |  |
| --- | --- | --- |
| What it does | finds rows by value, fast | limits how much of the table is touched |
| Best for | narrow, selective lookups | big scans and bulk deletes on one column |
| Small tables (under ~1M rows) | usually all you need | rarely worth it |
| Costs | storage, slower writes | key rules, no foreign keys, planning |
| Work together? | yes: each partition gets its own copy | yes: prune first, then use the index |

Not free: a query that cannot be pruned visits every Start with indexes. Add partitioning when a huge partition and every partition's index. It can be slower table is mostly queried or purged by one column. than no partitioning.

[p.49]
###### Best of both: prune first, then use the index

CREATE TABLE sales ( | p2022 | p2023 | p2024 | pmax

```
  sale_id INT NOT NULL,
  customer_id INT,
  sale_date DATE NOT NULL,
                              ✘ ✘ ✘
  amount DECIMAL(10,2),
                                                                                               idx_customer
  PRIMARY KEY (sale_id, sale_date)
)
PARTITION BY RANGE (YEAR(sale_date)) (
```

PARTITION p2022 VALUES LESS THAN (2023), | 1 | Pruning: the date range keeps only p2023

```
PARTITION p2023 VALUES LESS THAN (2024),
PARTITION p2024 VALUES LESS THAN (2025),
```

2 | Index lookup: idx_customer inside p2023 finds the rows

```
  PARTITION pmax VALUES LESS THAN MAXVALUE);
ALTER TABLE sales ADD INDEX idx_customer (customer_id);
                                                                 partitions type key rows WHERE
                                                                    p2023 ref idx_customer 2 date + id
SELECT * FROM sales
WHERE sale_date BETWEEN '2023-01-01' AND '2023-06-30' all 4 ref idx_customer 5 id only
  AND customer_id = 10234;
```

EXPLAIN on MySQL 8.0, 100,000 rows

[p.50]
###### Tutorial this week: three tables, three methods

###### Ex 1 sales Ex 2 students Ex 3 transactions

RANGE or RANGE COLUMNS | LIST or LIST COLUMNS | HASH or KEY

- 100,000 rows, 2020 to 2025 • id, full_name, start_date, campus • Four partitions on customer_id
- Six partitions, one per year • Five partitions, one per campus • As even as possible
- Two queries: 1 Dec 2024 to 3 Jul • Query: one campus + a start_date • Insert rows, then check the spread

2025 | range

Loading 100,000 rows? Wrap the CALL in one transaction, | START TRANSACTION;

```
as in Week 2: one commit instead of 100,000. Week 2 test: CALL insert_random_sales();
about 1.6 s instead of about 41 s. COMMIT;
```

[p.51]
###### Tutorial map: what to look for

Exercise | Steps | Watch | Your prediction

Run both queries with EXPLAIN; partition by year; run | partitions and rows, before vs

1 Sale date

them again | after

Create, insert all five campuses, query SGS or HN in a

2 Campus | partitions for one campus

date range; partition by campus; run again

Create transactions with four partitions; insert several | TABLE_ROWS per partition, or

3 Customer id

rows | SELECT ... PARTITION (p0)

Tip: ALTER TABLE sales PARTITION BY ... partitions the existing table and keeps its rows, so you do not need to reload the data.

[p.52]
###### Workflow, and an error decoder

| Write the | Check the |  |  |  |
| --- | --- | --- | --- | --- |
| 1 | 2 EXPLAIN | 3 Partition | 4 EXPLAIN again | 5 |
| queries | spread |  |  |  |
| from the exercise | note partitions, rows | ALTER TABLE ... | what changed? | INFORMATION_SCHEMA |

```
PARTITION BY
```

| Error | Usually means | Fix |
| --- | --- | --- |
| 1503 | a primary or unique key is missing a partition column | add the column to the key |
| 1526 | a value has no partition | add MAXVALUE, or list the value |
| 1697 | RANGE or LIST limits must be integers | use RANGE / LIST COLUMNS |
| 1659 | HASH needs an integer expression | use KEY (column) |
| 1506 | foreign keys and partitioning do not mix | drop the FK, or do not partition |

[p.53]
###### Quick check: vote 1, 2 or 3 in the chat

###### Q1 Q2 Q3

| sales is partitioned BY RANGE | You need four partitions of similar | A table has PRIMARY KEY (id) only. |
| --- | --- | --- |
| (YEAR(sale_date)). Which WHERE | size on customer_id. Which method? | Which one is allowed? |

clause can be pruned?

```
1 YEAR(sale_date) = 2024 1 RANGE 1 PARTITION BY HASH (id)
```

```
2 sale_date >= '2024-01-01' 2 LIST 2 PARTITION BY KEY (name)
```

```
PARTITION BY RANGE
```

3 | MONTH(sale_date) = 1 | 3 HASH | 3

```
(YEAR(created))
```

[p.54]
###### Key takeaways

One big table, many pieces queries still see one table; MySQL splits rows (horizontal)

###### Next week

###### Choose the method from your WHERE clauses Views, Procedures, Functions, Triggers

RANGE for ranges, LIST for known values, HASH or KEY to spread

Teaser: could a view glue our vertical split

###### Respect the rules back together, so the app never notices?

partition columns in every unique key; no foreign keys

###### The payoff is pruning

Midterm Test (25%) coming up

compare the bare column; check partitions in EXPLAIN | in class · individual · relational topics

[p.55]
##### Thank you

###### Questions?

[p.56]
###### Copyright © 2023 RMIT University Vietnam

### W4 - Tutorials
###### Week 4 Tutorials

###### Preparation

Create this table to store sale records

```
CREATE TABLE sales (
  sale_id INT,
  sale_date DATE,
  amount DECIMAL(10,2)
);
```

Create and run this stored procedure to insert sample data

```
DELIMITER $$

CREATE PROCEDURE insert_random_sales()
BEGIN
  DECLARE i INT DEFAULT 0;

  WHILE i < 100000 DO
    INSERT INTO sales (sale_id, sale_date, amount)
    VALUES (
      i + 1,
      DATE_ADD('2020-01-01', INTERVAL FLOOR(RAND() * 365 * 6) DAY),
      ROUND(RAND() * 10000, 2)
    );

    SET i = i + 1;
  END WHILE;
END$$

DELIMITER ;
```

###### Exercise 1: Partition based on sale date

The sale dates are from 2020 to 2025. Write two SQL statements to answer the following questions

- Get the total sale amount from 2024-12-01 to 2025-07-03
- Get the first 100 sale records occur from 2024-12-01 to 2025-07-03

Observe the execution plans of the two queries.

Use RANGE or RANGE COLUMNS partitioning to divide the table into six partitions, with each partition storing records from one year. Execute the two queries again and observe the updated execution plans.

###### Exercise 2: Partition based on campus

A table is needed to store RMIT student records. Each student record contains the following fields: id (int), full_name (varchar), start_date (datetime), and campus (char). There are five campuses: City, Brunswick, Bundoora, SGS, and HN.

- Create a table to store RMIT student records.
- Insert some sample records covering all campuses.

The following data is commonly needed:

- Display students in a given campus (e.g., SGS or HN) whose start_date falls within a given range (e.g., from 2023-01-01 to 2025-07-02).
- Write a SQL query to answer the question above.

Observe the execution plan of the query.

Use LIST or LIST COLUMNS partitioning to divide the table into five partitions, with each partition storing records for one campus.
Execute the query again and observe the updated execution plan.

###### Exercise 3: Partition based on id

A table is required to store transactions in an e-commerce application.

```
CREATE TABLE transactions (
  transaction_id INT,
  customer_id INT,
  transaction_date DATE,
  amount DECIMAL(10,2)
);
```

Due to the high number of records, it has been decided to divide the table into four partitions based on the customer ID. The customer ID is a positive integer. The main objective is to distribute the records as evenly as possible among the four partitions.

Write the SQL statement to create the transactions table with four partitions that meet the above requirements.

Insert several records and review the results.

**Student Guide (If you need step by step guiding): click to expand**

Work through these steps after reading the tutorial questions above. Each step gives you the SQL to run and questions to answer from what you see on your own screen. No outputs are shown here: finding and explaining them is the exercise.

###### Before you start

Today you split three tables into partitions with three different methods, then use **EXPLAIN** to check whether MySQL reads less of each table afterwards.

By the end you should be able to:

- explain partition pruning and prove it with the **partitions** column of **EXPLAIN**;
- choose RANGE, LIST or HASH from the way a table is queried;
- write **WHERE** clauses that MySQL can prune.

**You need:** MySQL Server 8 and Workbench from Week 1, and this week's lecture slides open.

**One setting to check first:** in Workbench, open Edit, Preferences, SQL Editor (on macOS, MySQL Workbench, Preferences, SQL Editor). Set **DBMS connection read timeout** to 600, click OK, then choose Query, Reconnect to Server. You did this in Weeks 1 and 2.

###### How to work through each step

1. **Predict.** Before running anything, write down what you expect. Wrong guesses are fine; they are where you learn the most.
2. **Run.** Follow the steps in order. To run one statement, click inside it and press Ctrl+Enter (Cmd+Enter on macOS). To run a whole block, select nothing and press Ctrl+Shift+Enter.
3. **Explain.** Answer the numbered questions (Q1.1, Q1.2, and so on) in your own notes. Your tutor will go through them at the end of the class.

Four habits that save time:

- Before each exercise, check which database you are in: **SELECT DATABASE();**.
- Type **EXPLAIN** in front of a query and press Ctrl+Enter. You get a grid that includes the **partitions** column. (Workbench's Explain button shows a diagram instead; you do not want that today.)
- **EXPLAIN ANALYZE** prints one long cell. Right-click it and choose **Open Value in Viewer**, then read from the most indented line upwards.
- The data is random, so your numbers will differ a little from a classmate's. Compare the shape of the plan, not the exact numbers.

###### Your results table

Copy this table into your notes and fill it in as you go. "Before" means before partitioning; "after" means after.

| Query | partitions (before) | partitions (after) | type (before / after) | rows estimate, EXPLAIN (before / after) | rows read, EXPLAIN ANALYZE (before / after) |
| --- | --- | --- | --- | --- | --- |
| Ex 1, Q1: total amount |  |  |  |  |  |
| Ex 1, Q2: first 100 records |  |  |  |  |  |
| Ex 2: one campus + date range |  |  |  |  |  |
| Ex 3: customer_id = 5 | (created partitioned) |  | (created partitioned) |  |  |

###### The big picture and your measuring toolkit

Each exercise partitions one table on the column its queries filter on, using the method the tutorial names. You judge every exercise the same way: compare **EXPLAIN** before and after.

![](images/57452540-w4-guide-01-tutorial-map.png)

_Tutorial map: three tables, three methods, one question each_

Read each lane top to bottom: the table, what its queries need, the method the tutorial asks for, and the partitions that method creates.

###### Which method? A decision guide

Start with one question: which column do most of the table's **WHERE** clauses filter on? That column is usually the partition key. Then walk down the guide.

![](images/57452545-w4-guide-02-decision-guide.png)

_Decision guide: choosing a partitioning method_

###### The same five steps in every exercise

1. Write the query the exercise asks for.
2. Run **EXPLAIN** and **EXPLAIN ANALYZE**; record **partitions**, **type** and the rows read.
3. Partition the table with **ALTER TABLE ... PARTITION BY ...**.
4. Run **EXPLAIN** and **EXPLAIN ANALYZE** again. What changed?
5. Check how the rows are spread across the partitions.

###### Reading EXPLAIN for partitioning

| You see | In column | It means |
| --- | --- | --- |
| NULL | partitions | The table is not partitioned |
| a list, e.g. pA,pB | partitions | Only these partitions will be read; the others are skipped (pruned) |
| ALL | type | Every row in the listed partitions is read (a full scan) |
| a number | rows | MySQL's estimate of rows to read, not a measurement |
| a percentage | filtered | MySQL's estimate of how many of those rows pass the WHERE |
| Using filesort | Extra | MySQL sorts the result itself |

**EXPLAIN ANALYZE** runs the query. The **rows=** inside **(actual ... rows=...)** on the most indented line is how many rows MySQL really read. The line above it, usually **Filter**, shows how many passed the **WHERE**.

###### Two ways to look inside a partitioned table

One row per partition, with an estimated row count (replace **your_table**):

```
ANALYZE TABLE your_table;   -- refresh the estimates first

SELECT PARTITION_NAME, PARTITION_DESCRIPTION, TABLE_ROWS
FROM INFORMATION_SCHEMA.PARTITIONS
WHERE TABLE_SCHEMA = DATABASE() AND TABLE_NAME = 'your_table'
ORDER BY PARTITION_ORDINAL_POSITION;
```

Only the rows stored in one partition (exact):

```
SELECT COUNT(*) FROM your_table PARTITION (pA);
```

###### How partition pruning works

![](images/57452546-w4-guide-03-pruning-steps.png)

_How the optimizer prunes, on a table with one partition per month_

**Q0.1** In your own words, what is partition pruning? Looking at the four steps, when does MySQL decide which partitions to skip: before or while it reads rows?

###### Preparation: build the sales table (about 10 minutes)

You create a **sales** table and fill it with 100,000 random sales from 2020 to 2025. Exercise 1 uses this table.

###### Step P1. Create and select a database

```
CREATE DATABASE IF NOT EXISTS week4;
USE week4;
SELECT DATABASE();
```

###### Step P2. Create the sales table

```
CREATE TABLE sales (
    sale_id   INT,
    sale_date DATE,
    amount    DECIMAL(10,2)
);
```

**Q P.1** Does this table have a primary key or any index? Predict: before partitioning, how will MySQL find the sales for a given date range?

**Q P.2** The lecture says every column in the partitioning expression must be part of every unique key (the diagram in Step 3.2 shows why). Why might it make Exercise 1 easier that **sales** has no primary key?

###### Step P3. Create the procedure that generates data

Copy the whole block and run it with nothing selected (Ctrl+Shift+Enter). You will study stored procedures in Week 5.

```
DELIMITER $$
CREATE PROCEDURE insert_random_sales()
BEGIN
    DECLARE i INT DEFAULT 0;
    WHILE i < 100000 DO
        INSERT INTO sales (sale_id, sale_date, amount)
        VALUES (
            i + 1,
            DATE_ADD('2020-01-01', INTERVAL FLOOR(RAND() * 365 * 6) DAY),
            ROUND(RAND() * 10000, 2)
        );
        SET i = i + 1;
    END WHILE;
END$$
DELIMITER ;
```

Creating the procedure stores the code only. No rows are inserted yet.

**Q P.3** **FLOOR(RAND() * 365 * 6)** gives a whole number from 0 to 2,189. What are the earliest and latest dates this can produce? (Hint: 2020 and 2024 are leap years.)

###### Step P4. Load the data in one transaction

Run these three lines together, once only. Every extra **CALL** adds another 100,000 rows.

```
START TRANSACTION;
CALL insert_random_sales();
COMMIT;
```

**Q P.4** You used this trick in Week 2. Why is one transaction around the **CALL** so much faster than a plain **CALL**?

###### Step P5. Check your table

```
SELECT COUNT(*) AS total_rows,
       MIN(sale_date) AS first_date,
       MAX(sale_date) AS last_date
FROM sales;

SELECT YEAR(sale_date) AS yr, COUNT(*) AS n
FROM sales
GROUP BY yr
ORDER BY yr;

SHOW INDEXES FROM sales;
```

**total_rows** must be 100,000 before you continue. If it is 200,000, you ran **CALL** twice: run **TRUNCATE TABLE sales;**, then repeat Step P4 once.

**Q P.5** Roughly what fraction of all rows falls in each year? Keep the per-year counts: you will compare them with the partitions in Exercise 1.

**Q P.6** Predict: if the table were split into one piece per year, about what fraction of it would a query that only needs 2024 and 2025 have to read?

###### Exercise 1: Partition based on sale date (RANGE)

You run two queries on the plain **sales** table, split the table into six yearly partitions, then run the same queries again and compare the plans.

**Q1.0 Predict (write it down now):** after the table is split into one partition per year, which partitions will a query for 1 Dec 2024 to 3 Jul 2025 read? About how many of the 100,000 rows?

###### Step 1.1. Write the two queries

Try writing them yourself first, then compare with these:

```
-- Q1: total sale amount from 2024-12-01 to 2025-07-03
SELECT SUM(amount) AS total_amount
FROM sales
WHERE sale_date BETWEEN '2024-12-01' AND '2025-07-03';

-- Q2: the first 100 sale records in that period
SELECT *
FROM sales
WHERE sale_date BETWEEN '2024-12-01' AND '2025-07-03'
ORDER BY sale_date
LIMIT 100;

-- How many rows match?
SELECT COUNT(*) AS matching_rows
FROM sales
WHERE sale_date BETWEEN '2024-12-01' AND '2025-07-03';
```

**Q1.1** Why does Q2 need **ORDER BY sale_date**? What could you get with **LIMIT 100** alone?

**Q1.2** **BETWEEN** includes both end values. **sale_date** is a **DATE**, so is every sale on 3 July 2025 included? Keep this question in mind for Exercise 2, where the column is a **DATETIME**.

**Q1.3** How many rows match? What percentage of the table is that? Write down Q1's total too.

###### Step 1.2. Look at the plans before partitioning

```
EXPLAIN SELECT SUM(amount) FROM sales
WHERE sale_date BETWEEN '2024-12-01' AND '2025-07-03';

EXPLAIN SELECT * FROM sales
WHERE sale_date BETWEEN '2024-12-01' AND '2025-07-03'
ORDER BY sale_date LIMIT 100;
```

Record the **before** columns of your results table.

**Q1.4** What does the **partitions** column show, and what does that value mean?

**Q1.5** What are **type** and **key**? In plain words, how is MySQL reading the table?

**Q1.6** Which word appears in Q2's **Extra** but not in Q1's? Why does Q2 need that extra work?

###### Step 1.3. Measure what really happened

```
EXPLAIN ANALYZE SELECT SUM(amount) FROM sales
WHERE sale_date BETWEEN '2024-12-01' AND '2025-07-03';

EXPLAIN ANALYZE SELECT * FROM sales
WHERE sale_date BETWEEN '2024-12-01' AND '2025-07-03'
ORDER BY sale_date LIMIT 100;
```

**Q1.7** For Q1, find the rows read (most indented line) and the rows that passed the filter (the **Filter** line). About how many rows did MySQL read for every row it kept?

###### Step 1.4. Partition the table by year

**1.4a. Try the obvious version first.** It is meant to fail; read the error.

```
ALTER TABLE sales
PARTITION BY RANGE (sale_date) (
    PARTITION p2020 VALUES LESS THAN ('2021-01-01'),
    PARTITION p2021 VALUES LESS THAN ('2022-01-01')
);
```

**Q1.8** What error number do you get, and what does the message say? Why can plain **RANGE** not use these limits?

**1.4b. The working version.** Plain RANGE needs an integer, so **YEAR()** turns each date into one:

```
ALTER TABLE sales
PARTITION BY RANGE (YEAR(sale_date)) (
    PARTITION p2020 VALUES LESS THAN (2021),
    PARTITION p2021 VALUES LESS THAN (2022),
    PARTITION p2022 VALUES LESS THAN (2023),
    PARTITION p2023 VALUES LESS THAN (2024),
    PARTITION p2024 VALUES LESS THAN (2025),
    PARTITION p2025 VALUES LESS THAN (2026)
);
```

The tutorial also accepts **RANGE COLUMNS**, which compares the dates directly. Use **one** of the two, not both:

```
ALTER TABLE sales
PARTITION BY RANGE COLUMNS (sale_date) (
    PARTITION p2020 VALUES LESS THAN ('2021-01-01'),
    PARTITION p2021 VALUES LESS THAN ('2022-01-01'),
    PARTITION p2022 VALUES LESS THAN ('2023-01-01'),
    PARTITION p2023 VALUES LESS THAN ('2024-01-01'),
    PARTITION p2024 VALUES LESS THAN ('2025-01-01'),
    PARTITION p2025 VALUES LESS THAN ('2026-01-01')
);
```

![](images/57452553-w4-guide-04-range-limits-hint.png)

_Hint for Q1.9 and Q1.10: the six yearly partitions and their limits_

Hint: sketch this line in your notes, mark your query's two dates, and shade the partitions they touch. That is your prediction for Step 1.6.

**Q1.9** Why is the limit for **p2020** written as **LESS THAN (2021)** and not **LESS THAN (2020)**? What would happen to a 2020 sale with the second version?

**Q1.10** Use the diagram: which partition holds a sale on 2024-12-31? On 2025-01-01? Mark where your query's start and end dates fall.

**Q1.11** Look at the message in Workbench's Output panel for the **ALTER TABLE**. How do you know your 100,000 rows were kept?

###### Step 1.5. Check where the rows went

```
ANALYZE TABLE sales;

SELECT PARTITION_NAME, PARTITION_DESCRIPTION, TABLE_ROWS
FROM INFORMATION_SCHEMA.PARTITIONS
WHERE TABLE_SCHEMA = DATABASE() AND TABLE_NAME = 'sales'
ORDER BY PARTITION_ORDINAL_POSITION;

-- exact counts, one partition at a time
SELECT 'p2020' AS part, COUNT(*) AS exact_rows FROM sales PARTITION (p2020)
UNION ALL SELECT 'p2021', COUNT(*) FROM sales PARTITION (p2021)
UNION ALL SELECT 'p2022', COUNT(*) FROM sales PARTITION (p2022)
UNION ALL SELECT 'p2023', COUNT(*) FROM sales PARTITION (p2023)
UNION ALL SELECT 'p2024', COUNT(*) FROM sales PARTITION (p2024)
UNION ALL SELECT 'p2025', COUNT(*) FROM sales PARTITION (p2025);
```

**Q1.12** Compare the exact counts with your per-year counts from Step P5. What does the comparison prove?

**Q1.13** Compare **TABLE_ROWS** with the exact counts. Are they the same? Why can they differ?

###### Step 1.6. Run the queries and plans again

Run Q1 and Q2 from Step 1.1, then the two **EXPLAIN** statements from Step 1.2. Record the **after** columns.

**Q1.14** Did Q1's total change? Should it?

**Q1.15** What does **partitions** show now? Was your Q1.0 prediction right?

**Q1.16** Did **type** change? What does that tell you about how MySQL reads the partitions it keeps?

###### Step 1.7. Measure again

Run the two **EXPLAIN ANALYZE** statements from Step 1.3.

**Q1.17** How many rows did MySQL read this time? Show that this number equals the sum of two partition counts from Step 1.5.

**Q1.18** MySQL still reads far more rows than match. Why does pruning not get it down to the matching rows? What could cut it further?

**Q1.19** Is **Using filesort** still in Q2's plan? Why does partitioning not remove it?

###### Going further (optional, if you finish early)

**Step 1.8. Which WHERE clauses can be pruned?** Predict the **partitions** value for each line before you run it.

```
EXPLAIN SELECT SUM(amount) FROM sales WHERE YEAR(sale_date) = 2024;
EXPLAIN SELECT SUM(amount) FROM sales
WHERE sale_date >= '2024-01-01' AND sale_date < '2025-01-01';
EXPLAIN SELECT COUNT(*) FROM sales
WHERE sale_date >= '2025-03-01' AND sale_date < '2025-04-01';
EXPLAIN SELECT SUM(amount) FROM sales WHERE amount > 9000;
```

**Q1.20** Which result surprised you? The table is partitioned **by** **YEAR(sale_date)**: why is **WHERE YEAR(sale_date) = 2024** not pruned? Which Week 3 idea is this?

**Q1.21** Rewrite each condition so MySQL can prune it, and check with **EXPLAIN**: **YEAR(sale_date) = 2023**; **DATE_FORMAT(sale_date, '%Y-%m') = '2025-03'**; **YEAR(sale_date) IN (2020, 2021)**.

**Step 1.9. Prune first, then use an index.**

```
ALTER TABLE sales ADD INDEX idx_sale_date (sale_date);
ANALYZE TABLE sales;

EXPLAIN SELECT SUM(amount) FROM sales
WHERE sale_date BETWEEN '2024-12-01' AND '2025-07-03';

EXPLAIN SELECT * FROM sales
WHERE sale_date BETWEEN '2024-12-01' AND '2025-07-03'
ORDER BY sale_date LIMIT 100;

EXPLAIN ANALYZE SELECT * FROM sales
WHERE sale_date BETWEEN '2024-12-01' AND '2025-07-03'
ORDER BY sale_date LIMIT 100;

-- clean up when you are done
ALTER TABLE sales DROP INDEX idx_sale_date;
```

![](images/57452551-w4-guide-05-prune-then-index.png)

_Hint for Q1.22: partitioning and indexing work together_

**Q1.22** Which of the two queries uses **idx_sale_date**, and which still scans? Did the **partitions** column change? Why might the optimizer prefer a scan for Q1 but the index for Q2? (Think about how many rows each query needs, and Week 2.)

**Step 1.10. The edges of RANGE.** Run one statement at a time and predict each result first.

```
-- 1. A sale in 2026
INSERT INTO sales VALUES (100001, '2026-01-01', 50.00);

-- 2. Add a catch-all partition, then try again
ALTER TABLE sales ADD PARTITION (PARTITION pmax VALUES LESS THAN MAXVALUE);
INSERT INTO sales VALUES (100001, '2026-01-01', 50.00);
SELECT * FROM sales PARTITION (pmax);

-- 3. Drop the catch-all again
ALTER TABLE sales DROP PARTITION pmax;
SELECT COUNT(*) FROM sales;

-- 4. Ask the wrong partition
SELECT COUNT(*) FROM sales PARTITION (p2024)
WHERE sale_date >= '2025-03-01' AND sale_date < '2025-04-01';
```

![](images/57452559-w4-guide-06-rolling-window.png)

_Why ADD, REORGANIZE and DROP PARTITION matter in practice_

**Q1.23** Why did the first **INSERT** fail? Which error number?

**Q1.24** After **DROP PARTITION pmax**, what happened to the 2026 row? Why is dropping a partition much faster than **DELETE** for removing a whole year?

**Q1.25** What did statement 4 return, and did MySQL warn you? Why is naming partitions in everyday queries risky?

**Q1.26** Without running it: which partition would a sale with a **NULL** date go to?

###### Exercise 2: Partition based on campus (LIST)

You create a table of RMIT students, query one campus in a date range, then split the table into one partition per campus and compare the plans.

**Q2.0 Predict (write it down now):** after partitioning by campus, which partitions will a query for SGS students read? What do you think happens if someone inserts a campus that is not one of the five?

###### Step 2.1. Create the students table

```
CREATE TABLE students (
    id         INT,
    full_name  VARCHAR(100),
    start_date DATETIME,
    campus     CHAR(10)
);
```

**Q2.1** Why **CHAR(10)** for **campus**? What would happen if you declared it **CHAR(3)** and inserted 'Brunswick'?

**Q2.2** Look at the decision guide in The big picture section. Campus has five fixed text values. Which method fits, and why does it need the **COLUMNS** variant?

###### Step 2.2. Insert sample records for all five campuses

```
INSERT INTO students (id, full_name, start_date, campus) VALUES
 (1,  'Nguyen Van An',   '2022-10-03 09:00:00', 'SGS'),
 (2,  'Tran Thi Binh',   '2023-02-20 08:30:00', 'SGS'),
 (3,  'Le Hoang Cuong',  '2024-06-10 09:00:00', 'SGS'),
 (4,  'Pham Minh Duc',   '2025-07-02 14:00:00', 'SGS'),
 (5,  'Vo Thanh Em',     '2025-10-13 09:00:00', 'SGS'),
 (6,  'Hoang Thu Ha',    '2023-03-06 09:00:00', 'HN'),
 (7,  'Do Quang Huy',    '2024-10-14 09:00:00', 'HN'),
 (8,  'Bui Lan Huong',   '2021-10-11 09:00:00', 'HN'),
 (9,  'Olivia Smith',    '2023-02-27 09:00:00', 'City'),
 (10, 'Jack Wilson',     '2024-07-15 09:00:00', 'City'),
 (11, 'Mia Brown',       '2022-02-28 09:00:00', 'City'),
 (12, 'Noah Taylor',     '2023-07-10 09:00:00', 'Brunswick'),
 (13, 'Chloe Martin',    '2025-02-24 09:00:00', 'Brunswick'),
 (14, 'Liam Nguyen',     '2024-02-26 09:00:00', 'Bundoora'),
 (15, 'Ava Kelly',       '2025-07-14 09:00:00', 'Bundoora');

SELECT campus, COUNT(*) AS n FROM students GROUP BY campus ORDER BY campus;
```

**Q2.3** Look closely at student 4's **start_date**. Why might this row have been chosen? You will find out in Step 2.3.

###### Step 2.3. Write the query

The task: students in a given campus whose **start_date** falls from 2023-01-01 to 2025-07-02. Try writing it yourself first. Then run both versions below and compare:

```
-- Version A
SELECT * FROM students
WHERE campus = 'SGS'
  AND start_date BETWEEN '2023-01-01' AND '2025-07-02';

-- Version B
SELECT * FROM students
WHERE campus = 'SGS'
  AND start_date >= '2023-01-01'
  AND start_date <  '2025-07-03';
```

![](images/57452560-w4-guide-07-datetime-boundary-hint.png)

_Hint for Q2.4 and Q2.5: what a date literal means on a DATETIME column_

**Q2.4** Do the two versions return the same students? Which student is different?

**Q2.5** **start_date** is a **DATETIME**. What time does MySQL assume for the value **'2025-07-02'**? Which version correctly answers "from 2023-01-01 to 2025-07-02"? Go back to Q1.2: why was **BETWEEN** safe in Exercise 1?

**Q2.6** The task says "e.g., SGS or HN". Change your correct version so it returns students from both campuses.

###### Step 2.4. Look at the plan before partitioning

Use your correct version from Step 2.3.

```
EXPLAIN SELECT * FROM students
WHERE campus = 'SGS' AND start_date >= '2023-01-01' AND start_date < '2025-07-03';

EXPLAIN ANALYZE SELECT * FROM students
WHERE campus = 'SGS' AND start_date >= '2023-01-01' AND start_date < '2025-07-03';
```

Record the **before** columns of your results table.

**Q2.7** How many rows does MySQL read, and how many does it return?

###### Step 2.5. Partition by campus

**2.5a. Try plain LIST first.** It is meant to fail.

```
ALTER TABLE students
PARTITION BY LIST (campus) (
    PARTITION pCity      VALUES IN ('City'),
    PARTITION pBrunswick VALUES IN ('Brunswick'),
    PARTITION pBundoora  VALUES IN ('Bundoora'),
    PARTITION pSGS       VALUES IN ('SGS'),
    PARTITION pHN        VALUES IN ('HN')
);
```

**Q2.8** What error do you get? Which word does the message point to, and why?

**2.5b. The working version:**

```
ALTER TABLE students
PARTITION BY LIST COLUMNS (campus) (
    PARTITION pCity      VALUES IN ('City'),
    PARTITION pBrunswick VALUES IN ('Brunswick'),
    PARTITION pBundoora  VALUES IN ('Bundoora'),
    PARTITION pSGS       VALUES IN ('SGS'),
    PARTITION pHN        VALUES IN ('HN')
);
```

**LIST vs LIST COLUMNS.** Both route each row by its value in a list, and both can skip partitions for **=** and **IN**. They differ in what they accept:

|  | LIST | LIST COLUMNS |
| --- | --- | --- |
| Partition by | One integer column, or an expression that returns an integer | One or more plain columns, with no functions |
| Values in VALUES IN | Integers only | Integers, text (CHAR, VARCHAR), DATE, DATETIME |
| Several columns at once | No | Yes, e.g. LIST COLUMNS (campus, program) |
| Example | LIST (campus_id), LIST (MONTH(start_date)) | LIST COLUMNS (campus) |

**Q2.8b** Using the table, explain why Step 2.5a failed and 2.5b worked. Exercise 1 has the same pair, RANGE and RANGE COLUMNS: which row of the table explains why **RANGE (YEAR(sale_date))** works but **RANGE COLUMNS (YEAR(sale_date))** would not?

![](images/57452561-w4-guide-08-list-columns-hint.png)

_Hint for Q2.9 and Q2.10: LIST COLUMNS routes each row by its campus value_

Hint: use this picture to predict **partitions** for a query on **campus = 'SGS'** before you run Step 2.7.

**Q2.9** Why may a value appear in only one partition's list?

**Q2.10** RANGE has **MAXVALUE** as a catch-all. Does LIST have anything similar? Write down your prediction; you can test it in Step 2.8.

###### Step 2.6. Check the spread

```
ANALYZE TABLE students;

SELECT PARTITION_NAME, PARTITION_DESCRIPTION, TABLE_ROWS
FROM INFORMATION_SCHEMA.PARTITIONS
WHERE TABLE_SCHEMA = DATABASE() AND TABLE_NAME = 'students'
ORDER BY PARTITION_ORDINAL_POSITION;

SELECT * FROM students PARTITION (pSGS);
```

**Q2.11** Does each partition hold the campus you expected, with the number of rows you inserted in Step 2.2?

###### Step 2.7. Run the plans again

```
EXPLAIN SELECT * FROM students
WHERE campus = 'SGS' AND start_date >= '2023-01-01' AND start_date < '2025-07-03';

EXPLAIN SELECT * FROM students
WHERE campus IN ('SGS', 'HN') AND start_date >= '2023-01-01' AND start_date < '2025-07-03';

EXPLAIN SELECT * FROM students
WHERE start_date >= '2023-01-01' AND start_date < '2025-07-03';
```

Record the **after** columns for the first query.

**Q2.12** Write down **partitions** and **rows** for each of the three queries. Was your Q2.0 prediction right?

**Q2.13** In the first query, which condition lets MySQL skip partitions: the campus or the date range? Why does the third query not prune at all?

**Q2.14** With only 15 rows the saving looks tiny. What would it be with 50,000 students per campus? And if most real queries searched by start date across all campuses, would campus still be a good partition key?

###### Going further (optional, if you finish early)

**Step 2.8. What LIST accepts and refuses.** Run one statement at a time and predict each result first.

```
-- 1. A campus that is not in any list
INSERT INTO students VALUES (16, 'Ngo Bao Chau', '2025-02-17 09:00:00', 'Danang');

-- 2. A lower-case campus code
INSERT INTO students VALUES (17, 'Ly Thanh Tam', '2024-02-19 09:00:00', 'sgs');
SELECT * FROM students PARTITION (pSGS);

-- 3. A missing campus
INSERT INTO students VALUES (18, 'No Campus', '2024-02-19 09:00:00', NULL);

-- 4. A new campus opens
ALTER TABLE students ADD PARTITION (PARTITION pDanang VALUES IN ('Danang'));
INSERT INTO students VALUES (16, 'Ngo Bao Chau', '2025-02-17 09:00:00', 'Danang');
SELECT * FROM students PARTITION (pDanang);

-- 5. Remove that partition, then try the insert again
ALTER TABLE students DROP PARTITION pDanang;
INSERT INTO students VALUES (16, 'Ngo Bao Chau', '2025-02-17 09:00:00', 'Danang');
```

**Q2.15** Which inserts failed, and with which error number? Was your Q2.10 prediction right?

**Q2.16** Where did the lower-case 'sgs' row go? Why? (Hint: what does the **ci** in MySQL's default collation **utf8mb4_0900_ai_ci** stand for?)

**Q2.17** What happened to student 16 when you dropped **pDanang**, and why did the last insert fail? Compare with what happens after dropping a RANGE partition in Step 1.10.

The 'sgs' row stays in the table. That is fine: the main steps are done.

###### Exercise 3: Partition based on id (HASH or KEY)

You create the **transactions** table already split into four partitions on **customer_id**, insert some rows, and check whether they are spread evenly.

**Q3.0 Predict (write it down now):** with **HASH (customer_id)** and four partitions, which partition gets customer 5? Customer 1000?

###### Step 3.1. Choose the method

No SQL yet. Use the decision guide in The big picture section.

**Q3.1** Do the queries on this table filter on ranges of customer ids? Is there a small, fixed list of values? What is the stated goal? Which method follows?

**Q3.2** Suppose you used RANGE on **customer_id** instead (1 to 1,000, 1,001 to 2,000, and so on). Why would the partitions become uneven as new customers sign up?

###### Step 3.2. Create the partitioned table

```
CREATE TABLE transactions (
    transaction_id   INT,
    customer_id      INT,
    transaction_date DATE,
    amount           DECIMAL(10,2)
)
PARTITION BY HASH (customer_id)
PARTITIONS 4;

SHOW CREATE TABLE transactions;
```

**Q3.3** You did not name the partitions. What names did MySQL give them? (Check with the **INFORMATION_SCHEMA** query from the toolkit.)

**Q3.4 (try it)** What if the table had a primary key on **transaction_id**? Run this on a separate test table:

```
CREATE TABLE tx_pk_test (
    transaction_id INT PRIMARY KEY,
    customer_id    INT
)
PARTITION BY HASH (customer_id) PARTITIONS 4;
```

What error do you get? Explain it with the diagram below, and write a version that works.

![](images/57452569-w4-guide-09-unique-key-rule.png)

_Hint for Q P.2 and Q3.4: the unique-key rule for partitioned tables_

###### Step 3.3. Insert several records

```
INSERT INTO transactions (transaction_id, customer_id, transaction_date, amount) VALUES
 (1,  1,    '2025-01-05', 120.00),
 (2,  2,    '2025-01-06',  75.50),
 (3,  3,    '2025-01-07', 310.00),
 (4,  4,    '2025-01-08',  42.00),
 (5,  5,    '2025-01-09',  99.90),
 (6,  6,    '2025-01-10',  18.25),
 (7,  7,    '2025-01-11', 250.00),
 (8,  8,    '2025-01-12',  64.30),
 (9,  1,    '2025-02-01',  15.00),
 (10, 5,    '2025-02-02', 480.00),
 (11, 102,  '2025-02-03',  33.00),
 (12, 1000, '2025-02-04',  89.99);
```

###### Step 3.4. Predict where each row went

![](images/57452570-w4-guide-10-hash-mod-hint.png)

_Hint for Q3.5: how HASH turns a value into a partition number_

**Q3.5** Before running anything, work out by hand which partition each **customer_id** should go to. Copy this table into your notes and fill in the first row:

|  | p0 | p1 | p2 | p3 |
| --- | --- | --- | --- | --- |
| Predicted customer_ids (12 rows) |  |  |  |  |
| Actual customer_ids (Step 3.5) |  |  |  |  |
| HASH, 100,000 rows (Step 3.6) |  |  |  |  |
| KEY, 100,000 rows (Step 3.8, optional) |  |  |  |  |

Then check your arithmetic:

```
SELECT transaction_id, customer_id, MOD(customer_id, 4) AS remainder
FROM transactions
ORDER BY transaction_id;
```

###### Step 3.5. Review where the rows really went

```
SELECT 'p0' AS part, transaction_id, customer_id FROM transactions PARTITION (p0)
UNION ALL SELECT 'p1', transaction_id, customer_id FROM transactions PARTITION (p1)
UNION ALL SELECT 'p2', transaction_id, customer_id FROM transactions PARTITION (p2)
UNION ALL SELECT 'p3', transaction_id, customer_id FROM transactions PARTITION (p3);

ANALYZE TABLE transactions;
SELECT PARTITION_NAME, PARTITION_METHOD, PARTITION_EXPRESSION, TABLE_ROWS
FROM INFORMATION_SCHEMA.PARTITIONS
WHERE TABLE_SCHEMA = DATABASE() AND TABLE_NAME = 'transactions'
ORDER BY PARTITION_ORDINAL_POSITION;
```

Fill in the **Actual** row of your table.

**Q3.6** Did every row land where you predicted? What is the rule MySQL used?

**Q3.7** Are the 12 rows spread exactly evenly (3 per partition)? If not, look at which customers appear twice. Does HASH spread **transactions** evenly, or **customers**?

###### Step 3.6. Check the spread at a realistic size

Twelve rows is too few to judge "as evenly as possible". This copies the table's structure and fills it with 100,000 transactions for random customers 1 to 5,000, reusing your **sales** rows.

```
CREATE TABLE tx_hash_big LIKE transactions;

INSERT INTO tx_hash_big
SELECT sale_id, FLOOR(1 + RAND() * 5000), sale_date, amount
FROM sales;

SELECT (SELECT COUNT(*) FROM tx_hash_big PARTITION (p0)) AS p0,
       (SELECT COUNT(*) FROM tx_hash_big PARTITION (p1)) AS p1,
       (SELECT COUNT(*) FROM tx_hash_big PARTITION (p2)) AS p2,
       (SELECT COUNT(*) FROM tx_hash_big PARTITION (p3)) AS p3;
```

**Q3.8** Fill in the HASH row of your table. How far apart are the largest and smallest partitions? Does **CREATE TABLE ... LIKE** copy the partitioning too? How can you tell?

###### Step 3.7. Which queries can HASH prune?

Predict the **partitions** value for each line, then run them:

```
EXPLAIN SELECT * FROM transactions WHERE customer_id = 5;
EXPLAIN SELECT * FROM transactions WHERE customer_id IN (1, 2);
EXPLAIN SELECT * FROM transactions WHERE customer_id BETWEEN 1 AND 2;
EXPLAIN SELECT * FROM transactions WHERE customer_id BETWEEN 1 AND 10;
EXPLAIN SELECT * FROM transactions WHERE transaction_date >= '2025-02-01';
```

Record the first query in the Ex 3 row of your results table.

**Q3.9** Which conditions were pruned? Why can MySQL prune **BETWEEN 1 AND 2** but not **BETWEEN 1 AND 10**?

**Q3.10** Why can a condition on **transaction_date** never prune this table? What does HASH give you, and what does it not?

###### Going further (optional, if you finish early)

**Step 3.8. KEY instead of HASH.** The tutorial accepts either. Build the KEY version and compare.

```
CREATE TABLE transactions_key (
    transaction_id   INT,
    customer_id      INT,
    transaction_date DATE,
    amount           DECIMAL(10,2)
)
PARTITION BY KEY (customer_id) PARTITIONS 4;

INSERT INTO transactions_key SELECT * FROM transactions;

SELECT 'p0' AS part, transaction_id, customer_id FROM transactions_key PARTITION (p0)
UNION ALL SELECT 'p1', transaction_id, customer_id FROM transactions_key PARTITION (p1)
UNION ALL SELECT 'p2', transaction_id, customer_id FROM transactions_key PARTITION (p2)
UNION ALL SELECT 'p3', transaction_id, customer_id FROM transactions_key PARTITION (p3);

CREATE TABLE tx_key_big LIKE transactions_key;
INSERT INTO tx_key_big SELECT * FROM tx_hash_big;

SELECT (SELECT COUNT(*) FROM tx_key_big PARTITION (p0)) AS p0,
       (SELECT COUNT(*) FROM tx_key_big PARTITION (p1)) AS p1,
       (SELECT COUNT(*) FROM tx_key_big PARTITION (p2)) AS p2,
       (SELECT COUNT(*) FROM tx_key_big PARTITION (p3)) AS p3;
```

**HASH vs KEY.** Both spread rows across a fixed number of partitions. They differ in who chooses the hash and what it accepts:

|  | HASH | KEY |
| --- | --- | --- |
| Hash function | MOD of your integer expression: you can predict it by hand | MySQL's internal hash: you cannot work it out by hand |
| What you partition by | One expression that returns an integer | One or more columns of almost any type (not TEXT or BLOB) |
| Empty brackets () | Not allowed | Allowed: uses the primary key |
| Pick it when | The key is already an integer | The key is a string, or several columns |

**Q3.11** Does KEY put customers 1 to 8 where **MOD** would?

**Q3.12** Fill in the KEY row of your table. **tx_key_big** holds exactly the same rows as **tx_hash_big**. Which method spreads them more evenly in your test? Which would you choose for "as evenly as possible", and why is it worth checking the spread instead of assuming it?

**Step 3.9. Can you drop a HASH partition?**

```
ALTER TABLE transactions DROP PARTITION p0;
```

**Q3.13** What error do you get? Why would dropping a HASH partition be a poor way to delete old transactions anyway?

Clean up the extra tables when you are done:

```
DROP TABLE IF EXISTS tx_pk_test, tx_hash_big, tx_key_big, transactions_key;
```

###### Wrap-up: reflection questions

Answer these in your notes before the tutor's debrief. Use your results table as evidence.

1. In one sentence each, what did each exercise teach you about choosing a partitioning method?
2. Which **EXPLAIN** values prove that pruning happened? Which value stayed the same even when pruning worked, and why?
3. A common summary is: "Partitioning does not make reading faster; it makes reading less." Explain it using your own Exercise 1 numbers.
4. Write a one-line rule for **WHERE** clauses that MySQL can prune. Give one example that breaks the rule and its rewrite.
5. Why did Exercise 2 need **LIST COLUMNS** but Exercise 1 could use plain **RANGE** with **YEAR()**?
6. Think about your group project. Name one table that might be worth partitioning and one that is not. What would you give up by partitioning it?
7. When would you add an index instead of partitioning? When would you use both?
