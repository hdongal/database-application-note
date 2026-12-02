# Database Applications

## Week 3 - Query Optimization

### W3 - What's happening this week
#### Week 3

##### Query Optimization

###### Overview

This week focuses on optimising SQL queries.

###### Learning Outcomes

- Students learn how to optimize their SQL queries.

###### Topic Checklist

- Query optimization

###### Learning Activities

| Section | Activity | Duration |
| --- | --- | --- |
| Pre-class preparation | Read lecture slides before coming to class. | 1 hour |
| Post-class activities | Complete the exercises if you have not done so. | 1 hour |

**In-class Materials**

### W3 - Learning Materials
###### Week 3 Learning Materials

  **Query Optimization**

### 03_QueryOptimization.pdf
[p.1]
###### Query Optimization

###### ISYS2099 | ISYS3434 · Database Applications · Week 3

###### Tom Huynh School of Science, Engineering & Technology RMIT University Vietnam

![](images/57343379-p1.jpg)

[p.2]
###### Today's plan

###### 01 02 03 04 05

###### Why optimize? Cost-based How query parts MySQL tools Optimization

| optimization | run | guides |  |  |
| --- | --- | --- | --- | --- |
| Symptoms of slow | Query trees and a | Access paths, sorting | Reading EXPLAIN | Sargable queries, |
| queries and the SQL | worked I/O cost | and three join | and EXPLAIN | AND vs OR, joins vs |
| pipeline | example | algorithms | ANALYZE | subqueries |

≈ 6 min | ≈ 19 min | ≈ 17 min | ≈ 15 min | ≈ 22 min

Then the tutorial: compare plans on two COMPANY databases (with and without keys): AND vs OR, join order, subqueries vs joins, sargable queries.

[p.3]
#### 01

###### Why Optimize?

###### Part 01

Why it matters | Warning signs | SQL pipeline

![](images/57343379-p3.jpg)

[p.4]
###### Why query optimization matters

###### Stay responsive as data grows Bad SQL hurts everyone

| A query that is fine on 1,000 rows can crawl on | Slow pages, high server load and frustrated |
| --- | --- |
| 10 million. | users. |

###### Less I/O, CPU and memory Scale without new hardware

| Optimized queries read fewer blocks and do | Efficient SQL beats constant hardware |
| --- | --- |
| less work. | upgrades. |

Last week's teaser: WHERE YEAR(Bdate) = 1990 ignores the index on Bdate. By the end of today you'll know why, and how to fix it.

[p.5]
###### Warning signs of poor query performance

Response time rises sharply with table

Slower as tables grow size.

Users complain about database-driven

Slow pages and timeouts Diagnose before you treat pages. Find the slow query first, then ask MySQL how it runs it with EXPLAIN

High CPU, memory or disk use at peak | (Part 4).

Resources maxed out times. Guessing and adding random indexes is not optimization.

A short query takes seconds or

Simple SQL, long waits minutes.

Repeated full table scans or temporary

Red flags in the logs tables.

[p.6]
###### How MySQL runs a query: parse, optimize, execute

###### SQL text Parse Optimize Execute

| what you send | Syntax: valid SQL | Generate candidate plans, | Run the plan through the |
| --- | --- | --- | --- |
| grammar? | estimate each one's cost | storage engine and return |  |
| Semantics: do the tables | from statistics (I/O and | the rows |  |
| and columns exist? | CPU), pick the cheapest |  |  |

→ Error 1064: syntax error,

```
SELEC name FROM Student;
```

stops at parse

Today's focus: the optimizer, and how to help it choose a cheap plan.

→ Error 1054: Unknown

```
SELECT nme FROM Student;
```

column 'nme' (name check)

[p.7]
###### Quiz: how does MySQL pick a plan?

QUIZ · 1 MIN · TYPE 1, 2 OR 3 IN THE CHAT

Two plans return the same rows. How does the optimizer decide which one to run?

###### 1 2 3

###### It runs every candidate plan and It estimates each plan's cost It always follows the order you

keeps the fastest | from statistics and picks the | wrote the SQL in

cheapest

How to vote: think for 10 seconds, type 1, 2 or 3 in the chat, then press Enter when I count to three.

[p.8]
#### 02

###### Cost-based Optimization

###### Part 02

Query trees | Relational algebra | Worked I/O example

![](images/57343379-p8.jpg)

[p.9]
###### Query trees: the shape of a query

- A query tree shows how a SQL query is broken into operations.

root

final result | name

π

- Each internal node is an operation: project, select (filter), join, …
- Leaf nodes are base tables (or index access paths).
- Data flows bottom-up: the root produces the final result.

dept_name = 'Music' σ

- It shows the logical intent, not necessarily how MySQL will execute it.

leaf

base table | instructor

```
SELECT name FROM instructor
```

data flows up

```
WHERE dept_name = 'Music';
```

[p.10]
###### Relational algebra: four symbols you need

| Symbol | Operation | In SQL | Example |
| --- | --- | --- | --- |
| π | PROJECT | SELECT column list | π dirname (Director) |
| σ | SELECT (filter rows) | WHERE condition | σ dirname = 'Allen, Woody' (Director) |

###### ⋈ JOIN JOIN … ON condition Movie ⋈ m.dirnumb = d.dirnumb Director

###### × CARTESIAN PRODUCT FROM a, b with no condition Movie × Director

More: en.wikipedia.org/wiki/Relational_algebra

Watch the names: σ (relational "select") is SQL's WHERE; SQL's SELECT list is π (project).

[p.11]
###### Quiz: from SQL to relational algebra

QUIZ · 1 MIN · TYPE 1, 2 OR 3 IN THE CHAT

Which one means SELECT dirname FROM Director WHERE dirnumb = 3?

###### 1 2 3

σ dirname (π dirnumb = 3 | π dirnumb = 3 (σ dirname | π dirname (σ dirnumb = 3

###### (Director)) (Director)) (Director))

How to vote: think for 10 seconds, type 1, 2 or 3 in the chat, then press Enter when I count to three.

[p.12]
###### Solo activity: which query tree is better?

Names of instructors in the Music department who taught a course in 2024, with the course titles.

###### A B

| name, title | name, title |
| --- | --- |
| π | π |

dept_name = 'Music'

σ | ⋈

∧ year = 2024

###### ⋈ course

###### ⋈

dept_name = | year = 2024

###### ⋈ σ σ

'Music'

| instructor | instructor | teaches |
| --- | --- | --- |
| teaches | course |  |

| TASK (SOLO) | TIME | PRODUCE |
| --- | --- | --- |
| Compare trees A and B. Which one keeps the intermediate | Post in the chat: A or B, plus a one-sentence |  |

###### 2 min

results smaller, and why? | reason

[p.13]
###### Worked example: Movie and Director

SELECT mvtitle | Director 8 rows

```
FROM Movie m JOIN Director d
  ON m.dirnumb = d.dirnumb
WHERE d.dirname = 'Allen, Woody';
```

1 row is 'Allen, Woody' Simplifying assumptions

- Each disk I/O reads or writes one record
- Every intermediate result is written back to disk Movie 24 rows
- No indexes on either table

Real systems move whole blocks and keep results in memory when they fit. The simplification makes the cost easy to count, and the comparison still holds.

each movie has one director

[p.14]
###### Tree 1: Cartesian product, then select, then project

Step | I/O

mvtitle π

Read both tables: 24 + 8 | 32

d.dirnumb = m.dirnumb AND σ d.dirname = 'Allen, Woody'

Write the product: 24 × 8 | 192

read 192

Read it back for the select | 192

write 192

###### Total I/O cost 416 ×

Every movie is paired with every director, so the intermediate result has 192 rows, and only the rows for Woody Allen's movies

read 24 | read 8

survive the select.

MOVIE (m) | DIRECTOR (d)

[p.15]
###### Tree 2: join, then select, then project

Step | I/O

mvtitle π

Read both tables: 24 + 8 | 32

d.dirname = 'Allen, Woody' σ

Write the join: 24 × 1 | 24

read 24

Read it back for the select | 24

write 24

###### Total I/O cost 80 ⋈ m.dirnumb = d.dirnumb

read 24 | read 8

Think: what happens to the join cost if Movie and Director

MOVIE (m) | DIRECTOR (d) | are too large to hold in main memory?

[p.16]
###### Tree 3: select first, then join, then project

Step | I/O

mvtitle π

Read Director for the select | 8

m.dirnumb = d.dirnumb | Write the 1 matching row | 1

###### ⋈

read 1 | Join: read 1 + 24 rows | 25

write 1

###### Total I/O cost 34

read 24 | d.dirname = 'Allen,

σ

Woody' Filtering first shrinks Director from 8 rows to 1 before the join, so

read 8 | the join only pairs movies with one director.

MOVIE (m) | DIRECTOR (d)

[p.17]
###### Same answer, very different cost

###### 12× less I/O

Tree 3 vs Tree 1, same result

Push selections down filter rows as early as possible

Avoid Cartesian products always join with a condition

Project early carry only the columns you need

The optimizer explores these plans for you, using statistics to estimate the cost.

[p.18]
###### Solo activity: scale up the worked example

Tree 1: product first | I/O

###### New table sizes

| Read both tables | ? |  |
| --- | --- | --- |
| Movie | Write the product | ? |
| Read it back for the select | ? |  |

###### 1,000 rows

Total I/O cost | ?

Director

Tree 3: select first | I/O

###### 100 rows

| Read Director for the select | ? |  |
| --- | --- | --- |
| 1 row is 'Allen, Woody' | Write the matching row | ? |
| Join: read the match + all of Movie | ? |  |

Same assumptions: 1 I/O per record,

intermediate results written to disk, no | Total I/O cost | ?

indexes.

Then: how many times cheaper is Tree 3? At the small sizes it was 12×.

| TASK (SOLO) | TIME | PRODUCE |
| --- | --- | --- |
| Recount the I/O for Tree 1 and Tree 3 with the new table | Post in the chat: two totals, and the ratio |  |

###### 3 min

sizes. Fill in every step. | Tree 1 / Tree 3

[p.19]
###### Quiz: what made Tree 3 cheapest?

QUIZ · 1 MIN · TYPE 1, 2 OR 3 IN THE CHAT

Tree 3 cost 34 I/Os against 416 for Tree 1. Which change made the biggest difference?

###### 1 2 3

###### Filtering Director down to 1 row Building the Cartesian product Projecting mvtitle before reading

before the join | first | the tables

How to vote: think for 10 seconds, type 1, 2 or 3 in the chat, then press Enter when I count to three.

[p.20]
#### 03

###### How Query Parts Run

###### Part 03

WHERE access paths | Projection | ORDER BY | Join algorithms

![](images/57343379-p20.jpg)

[p.21]
###### WHERE: choosing an access path

###### Full table scan Index scan Index-only scan

```
EXPLAIN ALL EXPLAIN ref · range Extra: Using index
```

| Read every row and test the | Seek in the B+tree, then fetch the | Answer from the index alone, never |
| --- | --- | --- |
| condition. | matching rows. | touching the rows. |

Equality test and an index on the attribute → index lookup

Comparison / range test and an ordered index (InnoDB uses B+trees) → index range scan

Complex test or no usable index → full table scan

[p.22]
###### Projection (the SELECT list) is cheap

- Choosing columns is usually done in memory on rows

1 | 2

already read: little or no extra disk I/O.

dirname = 'Allen,

- But it still matters: fewer columns means smaller dirname

π | σ

Woody' intermediate results and, with the right index, an index-only scan.

dirname = 'Allen, dirname

σ | π

Woody'

Which order is faster, in general?

Both trees return the same names. Think about how many | DIRECTOR | DIRECTOR

rows each operator has to handle.

select, then project | project, then select

[p.23]
###### ORDER BY: sorting is expensive

Fits in memory: a normal in-memory sort (e.g. quicksort). Larger than memory: an external merge sort.

runs

run 1 | sorted

1 Split into runs that fit in memory

| run 2 | sorted |  |
| --- | --- | --- |
| sorted | 2 Sort each run, write it to a temp |  |
| big table | merge | file |

output

run 3 | sorted

3 N-way merge of all runs

run 4 | sorted

| Sort as late as possible | An index can remove the sort | Spot it in EXPLAIN |
| --- | --- | --- |
| after WHERE has removed rows, so | B+tree leaves are already in key | Extra: "Using filesort" means MySQL |
| fewer rows are sorted | order (Week 2) | is sorting |

[p.24]
###### ORDER BY ... LIMIT 10: with and without an index

###### No index on stock Index on price (idx_price)

```
SELECT * FROM products SELECT * FROM products
ORDER BY stock LIMIT 10; ORDER BY price LIMIT 10;
```

EXPLAIN: type ALL · Extra Using filesort | EXPLAIN: type index · key idx_price · no filesort

```
-> Limit: 10 row(s)
   (actual time=39.1..39.1 rows=10 loops=1) -> Limit: 10 row(s)
  -> Sort: products.stock, (actual time=0.0909..0.131 rows=10 loops=1)
     limit input to 10 row(s) per chunk -> Index scan on products using idx_price
    -> Table scan on products (actual time=0.0901..0.13 rows=10 loops=1)
      (actual time=0.106..28.2 rows=100000 loops=1)
```

###### 100,000 39.1 ms 10 0.13 ms

rows read, then sorted | actual time | rows read, already in order | actual time

Real output, MySQL 8.0, on Week 2's 100,000-row products table. Cost estimates trimmed. Your times will differ; rows read will not.

[p.25]
###### Join algorithm 1: nested-loop join

for each row ro in outer_table do | outer (3 rows) | inner (5 rows)

```
for each row ri in inner_table do
  if ro, ri satisfy the join condition
    add (ro, ri) to the result
```

end | row 1

```
end
```

- One table is the outer (driving) table; the other is the inner

table. | row 2

- Simple and works for any join condition, but one of the least efficient: outer × inner comparisons.

row 3

Index nested-loop: with an index on the inner table's join column,

| each inner pass becomes one index lookup. This is MySQL's usual | 3 × 5 = 15 comparisons. With 10,000 × 10,000 rows: 100 |
| --- | --- |
| join when indexes exist. | million. |

[p.26]
###### Join algorithm 2: hash join (equi-joins)

```
Movie m JOIN Director d ON m.dirnumb = d.dirnumb
```

1 Build: hash the smaller table on the join key | 2 Probe: look up each row of the other table

| 0 | dirnumb → dirname | movie 1 | hash(dirnumb) → bucket |
| --- | --- | --- | --- |
| 1 | dirnumb → dirname | movie 2 | hash(dirnumb) → bucket |

Director

(smaller)

| 2 | movie 3 | hash(dirnumb) → bucket |  |
| --- | --- | --- | --- |
| 3 | dirnumb → dirname | movie 4 | hash(dirnumb) → bucket |
| in-memory hash table | each row of Movie is read once |  |  |

Too big for memory? Grace hash join: hash both tables into In MySQL 8.0.18+: used for equi-joins with no usable index. matching partitions with the same function, then join partition 1 with EXPLAIN shows Using join buffer (hash join) 1, 2 with 2, …

[p.27]
###### Join algorithm 3: sort-merge join

Both inputs sorted on the join key: walk them together | • Much better than nested-loop when inputs are

already ordered by the join attributes.

- Relations usually aren't sorted, so sorting first adds

###### R 2 3 5 8 9 cost.

- Helps when one input is sorted and the other has an index on the join attribute.
- Also handy when the output must be sorted on the

###### S 1 3 5 5 7 9 join key anyway.

Advance whichever pointer has the smaller key; matches pop out in one pass over each input.

Good to know: PostgreSQL, Oracle and SQL Server implement sort-merge joins. MySQL relies on nested-loop (with index lookups) and hash joins.

[p.28]
###### Three join algorithms at a glance

Nested-loop | Hash join | Sort-merge

Join conditions | Any | Equality only | Equality (and some ranges)

outer × inner, or outer × index | Read each table once (+ partition | Sort both (unless already sorted) +

Rough cost

lookups | passes if too big) | one merge pass

Inner table has an index on the join Large tables, no useful index, | Inputs already sorted on the join

Best when

column, or tables are small | enough memory for the smaller one key

In MySQL | Yes: the default when indexes exist Yes: MySQL 8.0.18 and later | Not used

You don't pick the algorithm: the optimizer does, based on indexes, sizes and statistics. You influence it with indexes and good SQL.

[p.29]
###### Solo activity: be the optimizer

###### 1 Join 1 2 Join 2 3 Join 3

```
                                         clicks c JOIN sessions s orders o JOIN promotions p ON
EMPLOYEE E JOIN DEPARTMENT D
                                           ON c.session_id o.order_date BETWEEN
  ON E.Dno = D.Dnumber
                                            = s.session_id p.start_date AND p.end_date
```

| Dnumber is DEPARTMENT's | 2,000,000 clicks and 500,000 | No indexes on the date columns |
| --- | --- | --- |
| PRIMARY KEY | sessions | A range condition, not equality |
| EMPLOYEE has 8 rows | No index on session_id in either table |  |

Your pick: ______________ | Your pick: ______________ | Your pick: ______________

| TASK (SOLO) | TIME | PRODUCE |
| --- | --- | --- |
| For each join, pick what MySQL 8 will most likely use: index | Post in the chat: three picks, each with a |  |

###### 2 min

nested-loop, hash join or nested-loop. | one-line reason

[p.30]
###### Quiz: why a hash join here?

QUIZ · 1 MIN · TYPE 1, 2 OR 3 IN THE CHAT

In company_no_key, EXPLAIN shows Extra: Using join buffer (hash join). Why?

###### 1 2 3

MySQL is using the index on Both tables are already sorted on No index can serve the join, so Dno the join key MySQL builds a hash table in memory

How to vote: think for 10 seconds, type 1, 2 or 3 in the chat, then press Enter when I count to three.

[p.31]
#### 04

###### MySQL Optimization Tools

###### Part 04

Why queries are slow | EXPLAIN | EXPLAIN ANALYZE

![](images/57343379-p31.jpg)

[p.32]
###### Why is a query slow? Usual suspects

###### Missing or misused Huge joins, no early Scans too much data

| indexes | filter |  |
| --- | --- | --- |
| Full table scans read far more rows | MySQL must examine many rows to | Joining big tables first creates huge |
| than needed. | find the few it needs. | intermediate results. |

###### Functions on columns Sorting and grouping System-level limits

| WHERE YEAR(col) = … can stop | ORDER BY, GROUP BY and | Locking, contention or I/O limits on |
| --- | --- | --- |
| MySQL using an index. | temporary tables add work. | the server. |

[p.33]
###### EXPLAIN: ask MySQL for its plan

###### A 3-step reading habit

```
EXPLAIN
SELECT * FROM EMPLOYEE WHERE Dno = 4;
                                                      type
```

1 | how is each table accessed? ALL = full scan

- Shows how MySQL plans to run a query, without running it.
- Access method (index or full scan), estimated rows, join

| type and order. | key |
| --- | --- |
| 2 | which index was chosen? NULL = none |

- Run it before you optimize: find full scans, missing indexes, bad joins.
- Works with SELECT, DELETE, INSERT, REPLACE,

| UPDATE. | rows × filtered |
| --- | --- |
| 3 | how many rows are read, and what share survives |

the WHERE

[p.34]
Reading EXPLAIN: columns and access types type: best to worst

| Column | Meaning |  |
| --- | --- | --- |
| id | SELECT identifier (one per SELECT in the query) | at most one row, matched on a PRIMARY KEY |

```
const
```

or UNIQUE index against constants SIMPLE, PRIMARY, SUBQUERY, DEPENDENT select_type SUBQUERY… one row per row of the previous table, via a

table | table used at this step; rows are in join order | eq_ref

PRIMARY KEY or UNIQUE NOT NULL index

partitions | partitions read (Week 4)

several rows via a non-unique index (or prefix)

```
ref
```

with = or <=>

| type | access type: see the ladder |  |  |
| --- | --- | --- | --- |
| possible_keys | indexes that could be used |  |  |
| range | index range: <, >, BETWEEN, IN, LIKE 'abc%' |  |  |
| key | index actually used |  |  |
| rows | estimated rows to examine | index | scans the whole index tree |
| filtered | % of those rows left after the WHERE |  |  |
| ALL | full table scan |  |  |
| Extra | e.g. Using where, Using index, Using filesort |  |  |

[p.35]
###### EXPLAIN: same query, two databases

```
EXPLAIN SELECT * FROM EMPLOYEE WHERE Dno = 4;
```

```
EXPLAIN column company (with keys) company_no_key
type ref ALL
possible_keys Dno NULL
key Dno NULL
rows 3 8
filtered 100.00 12.50
Extra NULL Using where
```

InnoDB built an index on the foreign key Dno No index: MySQL reads all 8 rows. filtered 12.50 is a automatically, so MySQL jumps straight to the 3 guess (1 in 8); really 3 of 8 match. matching rows.

[p.36]
###### EXPLAIN on COMPANY: a key lookup and a join

```
EXPLAIN SELECT * FROM EMPLOYEE EXPLAIN SELECT * FROM DEPARTMENT
```

1 | 2

```
WHERE Ssn = '123456789'; JOIN EMPLOYEE ON Dnumber = Dno
                                                     WHERE Dno = 4;
```

```
query database table type key rows Extra
  1 company EMPLOYEE const PRIMARY 1 NULL
  1 company_no_key EMPLOYEE ALL NULL 8 Using where
  2 company DEPARTMENT const PRIMARY 1 NULL
  2 company EMPLOYEE ref Dno 3 NULL
  2 company_no_key DEPARTMENT ALL NULL 3 Using where
  2 company_no_key EMPLOYEE ALL NULL 8 Using where; Using join buffer (hash join)
```

With keys: const and ref lookups, query 2 touches 4 rows. Without keys: two full scans and a hash join read 11 rows. Same answer either way.

[p.37]
###### Quiz: read one EXPLAIN row

QUIZ · 1 MIN · TYPE 1, 2 OR 3 IN THE CHAT

EXPLAIN shows: table EMPLOYEE · type ref · key Dno · rows 3. What happened?

###### 1 2 3

###### MySQL used the Dno index to MySQL read the whole table and MySQL found exactly one row

jump to the matching rows, | kept 3 rows | through the primary key

estimating 3

How to vote: think for 10 seconds, type 1, 2 or 3 in the chat, then press Enter when I count to three.

[p.38]
###### EXPLAIN ANALYZE: plan plus reality

Since MySQL 8.0.18 | EXPLAIN | EXPLAIN ANALYZE

Actually runs the statement, then shows the plan as a tree

of iterators with: | Runs the query? No | Yes

estimates: cost, rows plan + actual time and

reality: actual time, rows, loops | Shows | the estimated plan

rows

designing or | validating after tuning, on

Use it when

debugging | production-like data

```
EXPLAIN ANALYZE SELECT ...;
```

Estimated rows far from actual rows? The statistics may be out of date (refresh them with ANALYZE TABLE) or the plan

It takes as long as the query itself, so be careful on huge or slow | may be poor.

queries.

[p.39]
###### Reading EXPLAIN ANALYZE output

```
EXPLAIN ANALYZE SELECT E.Lname, D.Dname -- on company_no_key
FROM EMPLOYEE E JOIN DEPARTMENT D ON E.Dno = D.Dnumber;
```

1 | Read the innermost line first

scan D (3 rows)

```
-> Inner hash join (E.Dno = D.Dnumber) (cost=3.2 rows=3) 4
  (actual time=0.118..0.128 rows=8 loops=1) 2 Build
```

hash D's rows on Dnumber

```
-> Table scan on E (cost=0.117 rows=8) 3
  (actual time=0.00491..0.0119 rows=8 loops=1) Probe
```

3

-> Hash | 2 | scan E (8 rows), look up each Dno

```
-> Table scan on D (cost=0.55 rows=3) 1
```

| 4 | Join result |
| --- | --- |
| (actual time=0.0609..0.0657 rows=3 loops=1) | 8 rows, 0.128 ms in total |

```
cost=… rows=… actual time=a..b rows=… loops=…
```

optimizer's estimate | ms to first row .. all rows | actual rows; times this step ran

Spot the estimate miss: the join was estimated at rows=3 but produced rows=8. With no index on Dno, MySQL has no statistics and guesses. Harmless here; on big tables a bad guess can mean a bad join order.

[p.40]
###### Solo activity: read the plan

```
EXPLAIN ANALYZE SELECT E.Lname, D.Dname FROM EMPLOYEE E JOIN DEPARTMENT D ON E.Dno = D.Dnumber;
```

Run on company (with keys). Real output:

```
-> Nested loop inner join (cost=2.85 rows=8) (actual time=0.0508..0.0643 rows=8 loops=1)
    -> Covering index scan on D using Dname (cost=0.55 rows=3) (actual time=0.023..0.0242 rows=3 loops=1)
    -> Index lookup on E using Dno (Dno=D.Dnumber) (cost=0.589 rows=2.67)
      (actual time=0.0112..0.0123 rows=2.67 loops=3)
```

Which table is the outer (driving) table, and how

1 | Which join algorithm did MySQL use? | 2

is it read?

| How many times did the lookup on E run, and | Compared with company_no_key on the |
| --- | --- |
| 3 | 4 |
| how many rows did it return in total? | previous slide, what replaced the hash join? |

| TASK (SOLO) | TIME | PRODUCE |
| --- | --- | --- |
| Read the real plan above, from the innermost line out, and | Post in the chat: four short answers, one line |  |

###### 2 min

answer the four questions. | each

[p.41]
#### 05

###### Optimization Guides

###### Part 05

Sargable queries | LIKE & REGEXP | AND vs OR | Join order | Subqueries vs joins

![](images/57343379-p41.jpg)

[p.42]
###### Sargable queries: let the index do the work

Sargable = "Search ARGument-able": the WHERE condition can be answered by searching an index.

✘ Not sargable | ✔ Sargable

```
                                                       WHERE Bdate >= '1990-01-01'
WHERE YEAR(Bdate) = 1990
                                                         AND Bdate < '1991-01-01'
```

```
WHERE SQRT(myIntColumn) > 11.7 WHERE myIntColumn > 11.7 * 11.7
```

```
WHERE price * 1.1 > 110 WHERE price > 100
```

Also watch implicit conversion: Ssn is CHAR(9), so Why? The index is sorted by Bdate, not by YEAR(Bdate). Ssn = 123456789 (a number) gives type ALL, key NULL. Quote MySQL must compute the function for every row: a full scan.

```
it: Ssn = '123456789'.
```

[p.43]
###### Sargable or not: real output on 100,000 rows

###### Function on the column Range on the bare column

```
                                                           SELECT * FROM products
SELECT * FROM products
                                                           WHERE created_at >= '2026-10-01'
WHERE DATE(created_at) = '2026-10-01';
                                                             AND created_at < '2026-10-02';
```

EXPLAIN: type ALL · key NULL | EXPLAIN: type range · key idx_created

```
-> Filter: (cast(products.created_at as date)
                                                                      -> Index range scan on products using idx_created
            = '2026-10-01')
                                                                        over ('2026-10-01 00:00:00' <= created_at
   (actual time=0.237..37.4 rows=289 loops=1)
                                                                              < '2026-10-02 00:00:00') (...)
  -> Table scan on products
                                                                        (actual time=0.16..1.27 rows=289 loops=1)
     (actual time=0.0875..30.7 rows=100000 loops=1)
```

###### 100,000 37.4 ms 289 1.27 ms

rows read to return 289 | actual time | rows read to return 289 | actual time

Real output, MySQL 8.0, Week 2's products table plus CREATE INDEX idx_created ON products (created_at). Cost estimates trimmed.

[p.44]
###### Solo activity: fix the WHERE

```
WHERE Salary + 5000 > 40000
```

1 | WHERE your rewrite · type: ____

index on Salary

```
WHERE LEFT(Lname, 2) = 'Wa'
```

2 | WHERE your rewrite · type: ____

index on Lname

```
WHERE Ssn = 987654321
```

3 | WHERE your rewrite · type: ____

Ssn is CHAR(9), the PRIMARY KEY

```
WHERE DATE(created_at) >= '2026-10-01'
```

4 | WHERE your rewrite · type: ____

index on created_at

| TASK (SOLO) | TIME | PRODUCE |
| --- | --- | --- |
| Rewrite each condition so it compares the bare column and | Post in the chat: four sargable WHERE clauses, |  |

###### 3 min

still returns the same rows. | each with its expected EXPLAIN type

[p.45]
###### LIKE and REGEXP: patterns vs indexes

Condition | Uses a B+tree index? | Why

name LIKE 'abc%' | ✔ yes (range) | known prefix: seek to "abc", read until it ends

name LIKE '%abc' | ✘ no | match could start anywhere

name LIKE '%abc%' | ✘ no | leading wildcard: full scan

name REGEXP '^abc' | ✘ never | REGEXP never uses indexes

MATCH(name) AGAINST ('abc') | ✔ FULLTEXT index | word search on large text (Week 2)

| Avoid leading wildcards | Use REGEXP sparingly | Check with EXPLAIN |
| --- | --- | --- |
| on indexed columns | or only on small tables | confirm the scan type |

[p.46]
###### Quiz: which pattern can use the index?

QUIZ · 1 MIN · TYPE 1, 2 OR 3 IN THE CHAT

There is a B+tree index on email. Which condition lets MySQL seek in it?

###### 1 2 3

```
email LIKE '%@rmit.edu.vn' email LIKE 'minh%' email REGEXP '^minh'
```

How to vote: think for 10 seconds, type 1, 2 or 3 in the chat, then press Enter when I count to three.

[p.47]
###### AND vs OR: how many indexes do you need?

```
AND Sex = 'F' AND Dno = 5 OR Sex = 'F' OR Dno = 5
```

shaded = rows returned | shaded = rows returned

```
Sex='F' both Dno=5 Sex='F' Dno=5
```

| One indexed condition is enough: MySQL seeks with it, | Rows can match either side. Every branch needs an index, |
| --- | --- |
| then checks the other condition on those few rows. | or MySQL falls back to a full scan. |

| With indexes on both columns, MySQL may use an index merge | Tutorial Ex 1: does swapping the order of the conditions change |
| --- | --- |
| (EXPLAIN type: index_merge). | the plan? Predict first. |

[p.48]
###### Join order: which tables first?

Tables a, b, c (a joins b, b joins c): two orders, same rows.

- The optimizer chooses the order of inner joins, whatever order you write them in.

(a ⋈ b) ⋈ c | (b ⋈ c) ⋈ a

- A good order starts from the most selective (most filtered) table and follows indexed join columns, keeping intermediate results small.

###### ⋈ ⋈

- EXPLAIN lists tables in join order.
- STRAIGHT_JOIN forces the written order: useful for

###### ⋈ c ⋈ a experiments.

a | b | b | c

Tutorial Ex 2: write the employee, department and dependent query in both orders. Compare EXPLAIN on company and company_no_key: does the order MySQL uses change?

[p.49]
###### Rewriting correlated subqueries as JOINs

Correlated subquery conceptually runs once per outer row | JOIN rewrite optimizer can pick order and indexes

```
SELECT c.id, c.name SELECT DISTINCT c.id, c.name
FROM customers c FROM customers c
WHERE EXISTS ( JOIN orders o
  SELECT * FROM orders o ON o.customer_id = c.id;
  WHERE o.customer_id = c.id);
```

Rewriting may need DISTINCT (or GROUP BY) a customer with 3 orders would appear 3 times

| MySQL 8 often does this for you | Tutorial Ex 3 |
| --- | --- |
| it turns many IN and EXISTS subqueries into semi-joins | Departments with employees who have |

dependents: write it with IN (…), then with

Check select_type in EXPLAIN | JOIN, and compare the two plans.

DEPENDENT SUBQUERY = runs per row: a warning sign

[p.50]
###### EXISTS vs IN vs JOIN

| Typical use | Notes |  |
| --- | --- | --- |
| EXISTS | Is there at least one match? | Can stop at the first match: good for presence checks |

Can be slower with big subqueries; MySQL 8 often

IN | Is the value in this list or subquery?

rewrites it as a semi-join

JOIN | Need columns from both tables | Most flexible; fast with indexes; may duplicate rows

NOT EXISTS / LEFT JOIN … IS | Prefer these to NOT IN, which breaks if the subquery

Find rows with no match (anti-join)

NULL | returns NULL

Customers without any orders (anti-join):

Don't guess, measure: the optimizer may run EXISTS,

```
SELECT c.name FROM customers c
```

IN and JOIN versions with the same plan. Compare

```
LEFT JOIN orders o ON c.id = o.customer_id
```

WHERE o.customer_id IS NULL; | them with EXPLAIN.

[p.51]
###### Common mistakes and better habits

✘ Mistake | ✔ Better habit

SELECT * everywhere | Select only the columns you need

Join everything, filter at the end | Filter early so fewer rows are joined

Implicit conversions; comma joins | Match data types; write explicit JOIN … ON

Subqueries where a join is clearer | Use joins, then compare plans

"Our data is small" | Plan for growth: it won't stay small

Testing on 10 rows | Test with realistic data volumes

[p.52]
###### Tutorial this week: same data, two databases

```
company company_no_key
```

Canvas: Company database with keys | Canvas: Company database without keys

- PRIMARY KEYs and FOREIGN KEYs • Same tables and rows, no keys
- InnoDB creates an index for every key • No indexes at all
- Expect const, eq_ref, ref access • Expect ALL scans and hash joins

For every exercise: run EXPLAIN (or EXPLAIN ANALYZE) on both databases and write down type, key, rows and Extra for each table. The differences are the lesson.

Script links are on Canvas → W3 Tutorials.

[p.53]
###### Solo activity: predict before you run

Exercise | Task | Watch in EXPLAIN | Your prediction

Female employees in dept 5 (AND); female

1 AND vs OR | employees and employees in dept 5 (OR); swap | type, possible_keys, key, rows

condition order

Employee, department and dependent names, written table order, type per table, hash 2 Join order

in two join orders | join in Extra

Departments with employees who have dependents:

3 Subquery vs JOIN | select_type, rows

nested IN, then JOIN

```
Index Bdate; query an age range with YEAR(), then key: NULL vs the Bdate index;
```

4 Sargable

rewrite it | type ALL vs range

| TASK (SOLO) | TIME | PRODUCE |
| --- | --- | --- |
| Predict what EXPLAIN will show for each exercise, in | Post in the chat: one prediction per row. Keep a |  |

###### 3 min

company and in company_no_key. | copy for the tutorial.

[p.54]
###### Quick check: type 1, 2 or 3 in the chat

###### Q1 Q2 Q3

| Which WHERE clause can use an | A query reads 100,000 rows to | Two large tables are joined on |
| --- | --- | --- |
| index on order_date? | return 289. What do you check | equality and no index can serve the |
| first? | join. Which algorithm will MySQL 8 |  |

use?

| order_date >= '2024-01-01' | Add more memory to the |  |
| --- | --- | --- |
| 1 | 1 | 1 Index nested-loop |

```
AND order_date < '2025-01-01'
```

server

Is the WHERE sargable and

2 | YEAR(order_date) = 2024 | 2 | 2 Sort-merge join

indexed?

```
DATE_FORMAT(order_date, '%Y')
```

3 | 3 Rewrite it as a subquery | 3 Hash join

```
= '2024'
```

[p.55]
###### Key takeaways

The optimizer compares plans by cost estimated from statistics; filter early, avoid Cartesian products Next week · W4

###### Joins run as nested-loop or hash joins

Partitioning indexes on join columns make nested-loop fast

Six years of sales, but most queries ask about one year. What if MySQL could

EXPLAIN shows the plan, ANALYZE the reality skip the other five years entirely?

read type, key, rows and Extra first

###### Write sargable, index-friendly SQL

no functions on indexed columns; measure rewrites | To do: register your project team

[p.56]
##### Thank you

###### Questions?

[p.57]
Copyright © 2023 RMIT University Vietnam

### W3 - Tutorials
###### Week 3 Tutorials

##### Objective

The objective of this tutorial is to explore the query optimization techniques used in different kinds of SQL statements

- **AND** and **OR** logical operators
- Order of **JOIN**
- Nested queries (subqueries)
- Sargable queries

We will use 2 versions of the same 'company' database to experiment.

- Company database with keys
- Company database without keys

##### Exercise 1: Compare AND and OR

Use the **company** and **company_no_key** databases to analyze the following queries:

- Get all female employees who are in department #5
- Get all female employees and employees in department #5

Use the **EXPLAIN** (or **EXPLAIN ANALYZE**) statement to see execution plans. Analyze the similarities and differences between those execution plans in the **company** and **company_no_key** databases.

How do you improve the performance of those queries?

Change the order of conditions and observe the new result

```
SELECT *
FROM Employee
WHERE <condition 1> AND <condition 2>;

SELECT *
FROM Employee
WHERE <condition 2> AND <condition 1>;
```

##### Exercise 2: Order of JOIN

When you join 3 tables: **a**, **b**, **c** (assume there are common columns between **a** and **b**, there are common columns between **b** and **c**), there are 2 possible join orders: **(a JOIN b) JOIN c**, and **(b JOIN c) JOIN a**. The join orders can affect the performance of your queries. For example, **a**, **b**, **c** onto **COMPANY**: **a = DEPARTMENT**, **b = EMPLOYEE**, **c = DEPENDENT**. **DEPARTMENT** meets **EMPLOYEE** on **Dnumber = Dno**; **EMPLOYEE** meets **DEPENDENT** on **Ssn = Essn**.

- Write a query to display all employee names, department names, and dependent names for every employee who has at least one dependent
- Write the above query in 2 different join orders

Use the **EXPLAIN** (or **EXPLAIN ANALYZE**) statement to see execution plans. Analyze the similarities and differences between those plans in the **company** and **company_no_key** databases.

##### Exercise 3: Nested-queries/Sub-queries

Nested queries are those whose results are used by other queries. Usually, nested queries have this form

```
SELECT <column list>
FROM <a table>
WHERE <some columns> IN (
  SELECT <another column list>
  FROM <another table>
  WHERE <other condition>
)
```

- Write a query to display the department number and department name of all departments having some employees who have dependents
- Using nested queries and the above result, write an SQL statement that displays employee names, and department names for all departments satisfying the above condition
- Analyze the execution plan of the nested query
- Answer the same question but using **JOIN**. Compare the execution plans between the nested query and join statements

##### Exercise 4: Sargable Queries

Create an index on the **Bdate** field of the **Employee** table.

Write a query using the **YEAR()** function to retrieve all employees within a specific age range. Verify whether the index is used in the execution plan.

Then, rewrite the query so that the index on **Bdate** can be utilized effectively.

###### More resources for optimizing your queries

- SELECT optimisation
- WHERE optimisation
- Range optimisation
- Nested join optimisation
- Outer join optimisation
- Optimising subqueries
- Subquery optimisation
- IS NULL optimisation
- ORDER BY optimisation
- GROUP BY optimisation
- DISTINCT optimisation
- LIMIT optimisation
- Function optimisation
- Avoiding table scans

Student Guide (If you need step by step guiding): click to expand

Work through these steps after reading the tutorial questions above. Each step gives you the SQL to run and questions to answer from what you see on your own screen. No outputs are shown here: finding and explaining them is the exercise.

###### How to use this guide

- Run one statement at a time: put the cursor on it and press Ctrl + Enter (Cmd + Return on macOS).
- Before every run, check which database you are in with **SELECT DATABASE();**. Most "my result looks different" problems come from running in the wrong database.
- EXPLAIN ANALYZE prints one long cell. Right-click it and choose Open Value in Viewer.
- With only 8 employees every query finishes in microseconds, so do not compare times. Compare type, key, rows and Extra.
- In an EXPLAIN ANALYZE tree, start reading at the most indented line. **rows** on each line is per loop, so the real total is rows × loops.

For every EXPLAIN, record one row per table in the plan. Copy this table into your notes:

| Step | Database | table | type | possible_keys | key | rows | filtered | Extra |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
|  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |

![](images/57339237-week3-guide-01-reading-a-plan.png)

_Use the left side to judge each table's access, and the right side to work out the order MySQL runs the steps in and how many rows each one really produced._

###### Setup: load both databases

###### Step S1: Run the two scripts

1. Download **company_innodb_withkey.sql** and **company_innodb_nokey.sql** (on GitHub, click Raw, then save each file).
2. Open **company_innodb_withkey.sql** in Workbench. Make sure no text is selected, then run the whole script (Ctrl + Shift + Enter, or the lightning icon).
3. Do the same with **company_innodb_nokey.sql**.
4. Refresh SCHEMAS in the Navigator. You should now see **company** and **company_no_key**.

Each script starts with **DROP DATABASE IF EXISTS**, so it replaces any earlier database with the same name, including a **company** database you made in Week 1. You can rerun a script at any time to get a clean copy.

**Questions**

1. Open the two scripts side by side. Which statements appear only in the with-keys script?

###### Step S2: Check the rows

```
USE company;
SELECT 'EMPLOYEE' AS tbl, COUNT(*) AS n FROM EMPLOYEE
UNION ALL SELECT 'DEPARTMENT', COUNT(*) FROM DEPARTMENT
UNION ALL SELECT 'DEPENDENT',  COUNT(*) FROM DEPENDENT
UNION ALL SELECT 'PROJECT',    COUNT(*) FROM PROJECT
UNION ALL SELECT 'WORKS_ON',   COUNT(*) FROM WORKS_ON
UNION ALL SELECT 'DEPT_LOCATIONS', COUNT(*) FROM DEPT_LOCATIONS;
```

Run the same query again after **USE company_no_key;**.

**Questions**

1. Do the two databases hold the same rows? If so, what is the only thing that can make the same query run differently in them?

###### Step S3: Look at the indexes

```
USE company;
SHOW INDEXES FROM EMPLOYEE;
SHOW INDEXES FROM DEPARTMENT;
SHOW INDEXES FROM DEPENDENT;

USE company_no_key;
SHOW INDEXES FROM EMPLOYEE;
SHOW INDEXES FROM DEPARTMENT;
SHOW INDEXES FROM DEPENDENT;
```

![](images/57339239-week3-guide-02-company-schema.png)

_Hint for the questions below: compare this picture with your SHOW INDEXES output. Which keys became indexes, and what would InnoDB need in order to check a foreign key quickly?_

**Questions**

1. List the indexes on EMPLOYEE in each database, and the columns they cover.
2. Nobody wrote **CREATE INDEX** in the with-keys script. Where did these indexes come from?

###### Exercise 1: AND vs OR

###### Step 1.1: Write and run the two queries

The tasks: (a) female employees who work in department 5; (b) female employees, and employees who work in department 5.

```
USE company;

-- (a)
SELECT * FROM EMPLOYEE WHERE Sex = 'F' AND Dno = 5;

-- (b)
SELECT * FROM EMPLOYEE WHERE Sex = 'F' OR Dno = 5;
```

![](images/57339247-week3-guide-03-and-vs-or-1.png)

_Keep this picture in mind for step 1.2: an index helps a condition only if MySQL can use it to find every row that condition keeps._

**Questions**

1. How many rows does each query return?
2. Task (b) says "and", yet the query uses OR. Why is OR the right operator?

###### Step 1.2: EXPLAIN both queries in both databases

```
USE company;
EXPLAIN SELECT * FROM EMPLOYEE WHERE Sex = 'F' AND Dno = 5;
EXPLAIN SELECT * FROM EMPLOYEE WHERE Sex = 'F' OR Dno = 5;

USE company_no_key;
EXPLAIN SELECT * FROM EMPLOYEE WHERE Sex = 'F' AND Dno = 5;
EXPLAIN SELECT * FROM EMPLOYEE WHERE Sex = 'F' OR Dno = 5;
```

Record all four plans in your results table.

**Questions**

1. For the AND query, which database uses an index? Which index, and which access type?
2. For the OR query in **company**, compare possible_keys with key. What does the difference tell you?

###### Step 1.3: See what actually happened with EXPLAIN ANALYZE

```
USE company;
EXPLAIN ANALYZE SELECT * FROM EMPLOYEE WHERE Sex = 'F' AND Dno = 5;

USE company_no_key;
EXPLAIN ANALYZE SELECT * FROM EMPLOYEE WHERE Sex = 'F' AND Dno = 5;
```

**Questions**

1. How many rows does each database read, and how many does it return?

###### Step 1.4: Swap the order of the conditions

```
USE company;
EXPLAIN SELECT * FROM EMPLOYEE WHERE Dno = 5 AND Sex = 'F';
EXPLAIN SELECT * FROM EMPLOYEE WHERE Dno = 5 OR Sex = 'F';

USE company_no_key;
EXPLAIN SELECT * FROM EMPLOYEE WHERE Dno = 5 AND Sex = 'F';
EXPLAIN SELECT * FROM EMPLOYEE WHERE Dno = 5 OR Sex = 'F';
```

**Questions**

1. Did any plan change compared with step 1.2? What does that tell you about the order of conditions in a WHERE clause?

###### Step 1.5: Improve the queries with indexes

Do this step in **company_no_key**, which starts with no indexes. Record both plans after each change.

```
USE company_no_key;

-- A: an index on Dno
CREATE INDEX idx_dno ON EMPLOYEE (Dno);
EXPLAIN SELECT * FROM EMPLOYEE WHERE Sex = 'F' AND Dno = 5;
EXPLAIN SELECT * FROM EMPLOYEE WHERE Sex = 'F' OR Dno = 5;

-- B: add an index on Sex
CREATE INDEX idx_sex ON EMPLOYEE (Sex);
EXPLAIN SELECT * FROM EMPLOYEE WHERE Sex = 'F' AND Dno = 5;
EXPLAIN SELECT * FROM EMPLOYEE WHERE Sex = 'F' OR Dno = 5;
EXPLAIN ANALYZE SELECT * FROM EMPLOYEE WHERE Sex = 'F' OR Dno = 5;

-- C: replace both with one composite index
DROP INDEX idx_dno ON EMPLOYEE;
DROP INDEX idx_sex ON EMPLOYEE;
CREATE INDEX idx_dno_sex ON EMPLOYEE (Dno, Sex);
EXPLAIN SELECT * FROM EMPLOYEE WHERE Sex = 'F' AND Dno = 5;
EXPLAIN SELECT * FROM EMPLOYEE WHERE Sex = 'F' OR Dno = 5;

-- Clean up before Exercise 2
DROP INDEX idx_dno_sex ON EMPLOYEE;
```

**Questions**

1. After each change (A, B and C), record type and key for both queries. Which query improved at each stage?
2. After B, how does MySQL use the two indexes to answer the OR query?
3. Which index would you recommend for the AND query, and which for the OR query?

###### Exercise 2: Order of JOIN

###### Step 2.1: Write the query in two join orders

Map the tutorial's a, b and c onto COMPANY: a = DEPARTMENT, b = EMPLOYEE, c = DEPENDENT. DEPARTMENT meets EMPLOYEE on **Dnumber = Dno**; EMPLOYEE meets DEPENDENT on **Ssn = Essn**.

![](images/57339246-week3-guide-04-join-orders-1.png)

_Step 2.2 asks whether MySQL actually follows either of these trees._

```
USE company;

-- Order 1: (a join b) join c
SELECT E.Fname, E.Lname, D.Dname, P.Dependent_name
FROM DEPARTMENT D
JOIN EMPLOYEE  E ON E.Dno  = D.Dnumber
JOIN DEPENDENT P ON P.Essn = E.Ssn;

-- Order 2: (b join c) join a
SELECT E.Fname, E.Lname, D.Dname, P.Dependent_name
FROM DEPENDENT P
JOIN EMPLOYEE   E ON P.Essn = E.Ssn
JOIN DEPARTMENT D ON E.Dno  = D.Dnumber;
```

**Questions**

1. Do both orders return the same rows?
2. Neither query has a WHERE clause. What removes the employees who have no dependents?

###### Step 2.2: EXPLAIN both orders in both databases

```
USE company;

EXPLAIN
SELECT E.Fname, E.Lname, D.Dname, P.Dependent_name
FROM DEPARTMENT D
JOIN EMPLOYEE  E ON E.Dno  = D.Dnumber
JOIN DEPENDENT P ON P.Essn = E.Ssn;

EXPLAIN
SELECT E.Fname, E.Lname, D.Dname, P.Dependent_name
FROM DEPENDENT P
JOIN EMPLOYEE   E ON P.Essn = E.Ssn
JOIN DEPARTMENT D ON E.Dno  = D.Dnumber;

-- then run both EXPLAINs again after:
USE company_no_key;
```

**Questions**

1. Within each database, do both written orders give the same table order in EXPLAIN? What does that tell you?
2. Which table does each database start from, and how does it reach the other two tables?

###### Step 2.3: Read the EXPLAIN ANALYZE trees

```
USE company;
EXPLAIN ANALYZE
SELECT E.Fname, E.Lname, D.Dname, P.Dependent_name
FROM DEPARTMENT D
JOIN EMPLOYEE  E ON E.Dno  = D.Dnumber
JOIN DEPENDENT P ON P.Essn = E.Ssn;

-- then run it again after:
USE company_no_key;
```

**Questions**

1. In **company**, what does rows × loops give on each lookup line?
2. In **company_no_key**, how are the tables joined, and which table is read first?

###### Exercise 3: Nested queries vs JOIN

###### Step 3.1: Build the nested query from the inside out

Run each SELECT on its own, from the innermost outwards.

```
USE company;

-- innermost
SELECT Essn FROM DEPENDENT;

-- middle
SELECT Dno FROM EMPLOYEE WHERE Ssn IN (SELECT Essn FROM DEPENDENT);

-- full query: departments that have employees with dependents
SELECT Dnumber, Dname
FROM DEPARTMENT
WHERE Dnumber IN (SELECT Dno
                  FROM EMPLOYEE
                  WHERE Ssn IN (SELECT Essn FROM DEPENDENT));
```

**Questions**

1. What does each inner SELECT return on its own?
2. Which departments qualify? If one is missing, why?

###### Step 3.2: Show employee and department names for those departments

```
SELECT E.Fname, E.Lname, D.Dname
FROM EMPLOYEE E
JOIN DEPARTMENT D ON E.Dno = D.Dnumber
WHERE D.Dnumber IN (SELECT Dno
                    FROM EMPLOYEE
                    WHERE Ssn IN (SELECT Essn FROM DEPENDENT));
```

**Questions**

1. Does every employee in the result have a dependent? Explain why the query returns the employees it does.

###### Step 3.3: Analyse the nested query's plan

**SHOW WARNINGS** right after an EXPLAIN shows the query as the optimizer rewrote it. Open its Message cell in the viewer to read it.

```
USE company;
EXPLAIN
SELECT Dnumber, Dname
FROM DEPARTMENT
WHERE Dnumber IN (SELECT Dno FROM EMPLOYEE
                  WHERE Ssn IN (SELECT Essn FROM DEPENDENT));
SHOW WARNINGS;

-- then run both statements again after:
USE company_no_key;
```

**Questions**

1. Does any row show select_type DEPENDENT SUBQUERY? According to SHOW WARNINGS, what did the optimizer rewrite the query into?
2. Which strategy does each database use to run the rewritten query?

###### Step 3.4: Answer the same questions with JOIN

Run both JOIN queries as written, then add **DISTINCT** after **SELECT** in each and run them again.

```
USE company;

-- 3.1 as a join
SELECT D.Dnumber, D.Dname
FROM DEPARTMENT D
JOIN EMPLOYEE  E ON E.Dno  = D.Dnumber
JOIN DEPENDENT P ON P.Essn = E.Ssn;

-- 3.2 as a join (E2 = an employee of the same department who has a dependent)
SELECT E.Fname, E.Lname, D.Dname
FROM EMPLOYEE E
JOIN DEPARTMENT D  ON E.Dno  = D.Dnumber
JOIN EMPLOYEE  E2 ON E2.Dno = D.Dnumber
JOIN DEPENDENT P  ON P.Essn = E2.Ssn;
```

Then look at the plans of the DISTINCT versions:

```
EXPLAIN
SELECT DISTINCT D.Dnumber, D.Dname
FROM DEPARTMENT D
JOIN EMPLOYEE  E ON E.Dno  = D.Dnumber
JOIN DEPENDENT P ON P.Essn = E.Ssn;

EXPLAIN ANALYZE
SELECT DISTINCT E.Fname, E.Lname, D.Dname
FROM EMPLOYEE E
JOIN DEPARTMENT D  ON E.Dno  = D.Dnumber
JOIN EMPLOYEE  E2 ON E2.Dno = D.Dnumber
JOIN DEPENDENT P  ON P.Essn = E2.Ssn;

-- then run both again after:
USE company_no_key;
```

![](images/57339251-week3-guide-05-join-vs-in.png)

_Use this picture to explain the row counts you see without DISTINCT, then check how each plan removes or avoids the repeats._

**Questions**

1. How many rows does each JOIN return without DISTINCT, and why?
2. What extra work does the DISTINCT plan show in EXPLAIN?
3. Which version does less work here: nested IN or JOIN + DISTINCT?

###### Exercise 4: Sargable queries

###### Step 4.1: Create an index on Bdate

```
USE company;
CREATE INDEX idx_bdate ON EMPLOYEE (Bdate);
SHOW INDEXES FROM EMPLOYEE;

USE company_no_key;
CREATE INDEX idx_bdate ON EMPLOYEE (Bdate);
SHOW INDEXES FROM EMPLOYEE;
```

**Questions**

1. Predict: will a query that filters on **YEAR(Bdate)** use **idx_bdate**? Write your prediction down before step 4.2.

###### Step 4.2: Query an age range with YEAR()

```
USE company;

-- (a) employees born in the 1960s
SELECT Fname, Lname, Bdate FROM EMPLOYEE
WHERE YEAR(Bdate) BETWEEN 1960 AND 1969;

EXPLAIN SELECT Fname, Lname, Bdate FROM EMPLOYEE
WHERE YEAR(Bdate) BETWEEN 1960 AND 1969;

EXPLAIN ANALYZE SELECT Fname, Lname, Bdate FROM EMPLOYEE
WHERE YEAR(Bdate) BETWEEN 1960 AND 1969;

-- (b) employees aged 57 to 66 this year, counting by year only
SELECT Fname, Lname, Bdate FROM EMPLOYEE
WHERE YEAR(CURDATE()) - YEAR(Bdate) BETWEEN 57 AND 66;

EXPLAIN SELECT Fname, Lname, Bdate FROM EMPLOYEE
WHERE YEAR(CURDATE()) - YEAR(Bdate) BETWEEN 57 AND 66;
```

Run the EXPLAINs in **company_no_key** as well.

**Questions**

1. Was your prediction right? Check possible_keys and key, and explain why.
2. From EXPLAIN ANALYZE: how many rows did MySQL read, and how many did it return?

###### Step 4.3: Rewrite the conditions so the index can be used

Keep **Bdate** bare on one side of each comparison and move the calculation to the other side.

![](images/57339243-week3-guide-06-sargable-range.png)

_Compare the two pictures with what you saw in step 4.2, then check the plans below._

```
-- (a) born in the 1960s
SELECT Fname, Lname, Bdate FROM EMPLOYEE
WHERE Bdate >= '1960-01-01' AND Bdate < '1970-01-01';

EXPLAIN SELECT Fname, Lname, Bdate FROM EMPLOYEE
WHERE Bdate >= '1960-01-01' AND Bdate < '1970-01-01';

EXPLAIN ANALYZE SELECT Fname, Lname, Bdate FROM EMPLOYEE
WHERE Bdate >= '1960-01-01' AND Bdate < '1970-01-01';

-- (b) the same age band as 4.2(b), with the boundaries computed from today's year
SELECT Fname, Lname, Bdate FROM EMPLOYEE
WHERE Bdate >= MAKEDATE(YEAR(CURDATE()) - 66, 1)
  AND Bdate <  MAKEDATE(YEAR(CURDATE()) - 56, 1);

EXPLAIN SELECT Fname, Lname, Bdate FROM EMPLOYEE
WHERE Bdate >= MAKEDATE(YEAR(CURDATE()) - 66, 1)
  AND Bdate <  MAKEDATE(YEAR(CURDATE()) - 56, 1);
```

**Questions**

1. Compare type, key and rows with step 4.2. What changed, and why?
2. Query (b) still uses functions. Does that stop the index being used? Explain why or why not.

###### Wrap-up: reflection questions

1. In one sentence each, what did each exercise teach you about how MySQL chooses a plan?
2. Which EXPLAIN values tell you an index is being used well, and which warn you it is not?
