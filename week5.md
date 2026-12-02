# Database Applications

## Week 5 - Views, Procedures, Functions, Triggers

### W5 - What's happening this week
#### Week 5

##### Views, Procedures, Functions, Triggers

###### Overview

This week explores relational database structures: views, stored procedures, functions and triggers.

###### Learning Outcomes

- Students learn the relational database structures: views, stored procedures, functions, and triggers

###### Topic Checklist

- Views
- Stored Procedures
- Functions
- Triggers

###### Learning Activities

| Section | Activity | Duration |
| --- | --- | --- |
| Pre-class preparation | Read lecture slides before coming to class. | 1 hour |
| Post-class activities | Complete the exercises if you have not done so. | 1 hour |

**In-class Materials**

### W5 - Learning Materials
###### Week 5 Learning Materials

  **Views, Procedures, Functions, Triggers**

### 05_Structures.pdf
[p.1]
###### Views, Stored Procedures, Functions, Triggers

###### ISYS2099 | ISYS3434 · Database Applications · Week 5

###### Tom Huynh School of Science, Engineering & Technology RMIT University Vietnam

![](images/57531453-p1.jpg)

[p.2]
###### Today's plan

###### 01 02 03 04 05

###### Views Materialized Stored Functions Triggers

| views | procedures |  |  |  |
| --- | --- | --- | --- | --- |
| Stored queries: | Stored results, and | Parameters, IF, | Built-in and your own, | Automatic actions, |
| create, use, update | keeping them fresh | CASE, variables, | inside SQL | summaries, business |
| safely | loops | rules |  |  |

≈ 18 min | ≈ 10 min | ≈ 21 min | ≈ 8 min | ≈ 22 min

Then the tutorial: on the COMPANY database, build a view, a stored procedure, a function and two triggers.

Where this counts: CLO 2, the Midterm and Final Tests, and your group project database.

[p.3]
###### Five things you can store in a database

Object | What is stored | How you use it | It runs

###### View a saved query, no data SELECT * FROM DeptEmp every time you query it

###### Materialized view a query and its stored result SELECT * FROM dept_sum when you refresh it

###### Stored procedure a named program of SQL steps CALL sp_get_mgr(5, @m) when you CALL it

###### Function a program that returns one value SELECT getMgrSal(5) inside an expression

by itself, on INSERT,

###### Trigger a program tied to one table (never called directly)

UPDATE or DELETE

Navy = stores a query or data · red = a program you run · amber = a program that runs by itself

[p.4]
###### Meet the data: the COMPANY database

EMPLOYEE: 8 rows

###### 6 tables, 45 rows

Employee | Ssn | Dno | Salary | Supervisor | EMPLOYEE, DEPARTMENT,

DEPT_LOCATIONS, PROJECT, WORKS_ON,

| John Smith | 123456789 | 5 | 30,000 | Franklin | DEPENDENT |
| --- | --- | --- | --- | --- | --- |
| Franklin Wong | 333445555 | 5 | 40,000 | James |  |

DEPARTMENT: 3 rows

| Joyce English | 453453453 | 5 | 25,000 | Franklin |  |  |
| --- | --- | --- | --- | --- | --- | --- |
| Ramesh Narayan | 666884444 | 5 | 38,000 | Franklin | 5 | Research manager Franklin Wong |
| James Borg | 888665555 | 1 | 55,000 | (none) |  |  |
| 4 | Administration manager Jennifer Wallace |  |  |  |  |  |
| Jennifer Wallace | 987654321 | 4 | 43,000 | James |  |  |
| Ahmad Jabbar | 987987987 | 4 | 25,000 | Jennifer |  |  |
| 1 | Headquarters manager James Borg |  |  |  |  |  |
| Alicia Zelaya | 999887777 | 4 | 25,000 | Jennifer |  |  |
| Source: company_innodb_withkey.sql, the COMPANY script from Weeks 1 and 3. Every | Our demos add one employee: Tri Dang (Ssn |  |  |  |  |  |
| result on today's slides comes from a fresh load. | 222222222) joins Research at 24,000. |  |  |  |  |  |

[p.5]
#### 01

###### —

###### Views

###### Part 01

What a view is | Creating one | Updatable views | WITH CHECK OPTION

![](images/57531453-p5.jpg)

[p.6]
###### One question, written again and again

###### Save it once, as a view

Monthly HR report

```
                                                      CREATE VIEW DeptEmp AS
SELECT Dnumber, Dname, COUNT(*) ... JOIN ...
GROUP BY Dnumber, Dname; SELECT Dnumber, Dname, COUNT(*) AS NoEmp
                                                      FROM Department JOIN Employee
                                                       ON Dnumber = Dno
                                                      GROUP BY Dnumber, Dname;
```

Manager dashboard

```
SELECT Dnumber, Dname, COUNT(*) ... JOIN ...
GROUP BY Dnumber, Dname;
```

Every app now writes

```
SELECT * FROM DeptEmp WHERE NoEmp > 3;
```

Mobile app screen

```
SELECT Dnumber, Dname, COUNT(*) ... JOIN ...
GROUP BY Dnumber, Dname;
```

The copy-paste problem: change the rule once (say, count only active staff) and you must find and fix every copy.

The COMPANY database from Weeks 1 and 3

[p.7]
###### A view is a stored query with a name

```
SELECT * FROM DeptEmp
```

###### Department DeptEmp

```
WHERE NoEmp > 3;
```

virtual table stores the SELECT, not the rows

Dnumber | Dname | NoEmp

Employee

5 | Research | 4

base tables (real rows)

###### Simplify Restrict Summarize

| Hide joins and calculations behind | Show only some columns or rows to a | Ready-made report data, always |
| --- | --- | --- |
| one simple name. | user or an app. | computed the same way. |

[p.8]
###### Creating and querying a view

| Syntax | Result |  |  |
| --- | --- | --- | --- |
| CREATE [OR REPLACE] VIEW view_name [(column_list)] | Dnumber | Dname | NoEmp |

```
AS select_statement
```

| [WITH CHECK OPTION]; | 1 | Headquarters | 1 |
| --- | --- | --- | --- |
| 4 | Administration | 3 |  |
| Example | 5 | Research | 4 |
| CREATE VIEW DeptEmp AS | Rename the columns with a column list |  |  |

```
SELECT Dnumber, Dname, COUNT(*) AS NoEmp
FROM Department JOIN Employee CREATE VIEW DeptEmp2 (DeptNo, DeptName, Headcount)
  ON Dnumber = Dno AS SELECT Dnumber, Dname, COUNT(*) ...
GROUP BY Dnumber, Dname;
```

DeptNo | DeptName | Headcount

SELECT * FROM DeptEmp2 returns the same three rows under these

```
SELECT * FROM DeptEmp ORDER BY NoEmp;
```

new column names.

- DROP VIEW DeptEmp; removes only the definition, never data
- CREATE OR REPLACE VIEW redefines it in one step

[p.9]
###### What MySQL does when you query a view

| 1 | 2 | 3 | 4 |
| --- | --- | --- | --- |
| You query the view | MySQL reads the | It combines the two | It runs on the base tables |

definition

| SELECT * FROM DeptEmp | stored at CREATE time | merges them, or builds a | Department JOIN Employee |
| --- | --- | --- | --- |
| WHERE NoEmp > 3 | temporary result for GROUP BY |  |  |

views

| Only the definition is stored | Always current |
| --- | --- |
| no rows are kept in the view itself | every query sees the latest base-table data |

| No speed-up by itself | No index on a view |
| --- | --- |
| the base-table query still runs every time | index the base tables instead (Week 2) |

EXPLAIN SELECT * FROM DeptEmp shows Department and Employee, plus a `<derived2>` temporary result for the GROUP BY.

[p.10]
###### Views as a security filter

Employee the base table

Fname | Minit | Lname | Ssn | Bdate | Address | Sex | Salary | Super_ssn | Dno

```
CREATE VIEW EmpPublic AS
SELECT Fname, Lname, Dno FROM Employee;
```

The intern can query EmpPublic but has no

GRANT SELECT ON company.EmpPublic TO 'intern'@'localhost'; | privilege on Employee itself: no Ssn, no salaries.

###### Rows can be filtered too

A team lead sees only their own department:

CREATE VIEW ResearchStaff AS | same table, different window.

```
SELECT Fname, Lname FROM Employee WHERE Dno = 5;
```

[p.11]
###### Your turn: write a view

YOUR TURN: SOLO TASK | Time

Work on your own, then post your answer

###### 3 minutes

1. Write CREATE VIEW EmpDeptName that shows each employee's first name, last name and department name. 2. Write a SELECT on your view that lists only the Research staff.

Mode

3. Predict: how many rows does your SELECT return? Use the data slide.

###### Solo

4. Hint: join Employee and Department on Dno = Dnumber.

online: no pair or group work Starter skeleton:

```
CREATE VIEW EmpDeptName AS
```

Post in the chat

```
SELECT ...
```

FROM Employee JOIN Department ON ...; | Your CREATE VIEW, your SELECT

and your row-count prediction

```
SELECT ... FROM EmpDeptName WHERE ...;
```

[p.12]
###### The definition is frozen at CREATE time

###### 1 Create a table and a view 2 Add a column to t1 3 Drop a column v1 uses

```
CREATE TABLE t1 (c1 INT, c2 INT); ALTER TABLE t1 ALTER TABLE t1
INSERT INTO t1 VALUES ADD COLUMN c3 INT DEFAULT 0; DROP COLUMN c1;
 (1,11),(2,12),(3,13),(4,14); SELECT * FROM v1; SELECT * FROM v1;
CREATE VIEW v1 AS
 SELECT * FROM t1
 WHERE MOD(c2, 2) = 0;
```

| c1 | c2 |
| --- | --- |
| still only c1 and c2: | ERROR 1356: View 'company.v1' |
| 2 | 12 |

```
no c3 references invalid table(s) or
```

c1 | c2

```
4 14 column(s) ...
```

| 2 | 12 |
| --- | --- |
| 4 | 14 |

```
SHOW CREATE VIEW v1; -- ... select `t1`.`c1` AS `c1`, `t1`.`c2` AS `c2` from `t1` where ...
```

Why: MySQL expands SELECT * into a fixed column list when the view is created. After changing base tables, re-create the view.

[p.13]
###### Can you UPDATE through a view?

###### ✔ One view row = one base row ✘ One view row = many base rows

| Employee rows | EmpPublic | Employee rows | DeptEmp |
| --- | --- | --- | --- |
| John | John | John |  |
| Franklin | Franklin | Franklin |  |

Research | 4

| Ramesh | Ramesh | Ramesh |
| --- | --- | --- |
| Joyce | Joyce | Joyce |

```
UPDATE EmpPublic SET Lname = 'Wong' ... UPDATE DeptEmp SET NoEmp = 10 ...
```

Result: rows changed in Employee | ERROR 1288: the target table DeptEmp is not updatable

A view is NOT updatable if it uses

aggregate functions | DISTINCT | GROUP BY | HAVING | UNION | a subquery in the SELECT list

[p.14]
###### Rows can escape through a view

t1 base table (re-created) | v1 the view

```
INSERT INTO v1 VALUES (5, 15);
```

c1 | c2 | c1 | c2

```
Query OK, 1 row affected
```

| 1 | 11 | 2 | 12 |  |
| --- | --- | --- | --- | --- |
| v1 shows only rows where c2 is even. 15 is odd, yet MySQL | 2 | 12 | 4 | 14 |

accepted the row and stored it in t1.

| 3 | 13 |
| --- | --- |
| Look through v1 and the new row is invisible. | (5, 15) is not here |
| 4 | 14 |
| 5 | 15 |

Why it matters: if a view is how a user is allowed to see or change data, they can still write rows they will never be able to see again. Fix it with WITH CHECK OPTION.

[p.15]
###### WITH CHECK OPTION closes the gap

```
CREATE OR REPLACE VIEW v1 AS
SELECT * FROM t1 WHERE MOD(c2, 2) = 0 WITH CHECK OPTION;
```

Statement through v1 | Result | Why

INSERT INTO v1 VALUES (7, 17); | ERROR 1369 | 17 is odd: the new row would be invisible

INSERT INTO v1 VALUES (6, 16); | OK | 16 is even: the row stays inside the view

UPDATE v1 SET c2 = 21 WHERE c1 = 2; | ERROR 1369 | the row would move out of the view

UPDATE v1 SET c2 = 22 WHERE c1 = 2; | OK | still even, still visible

The rule: every row you INSERT or UPDATE through the view must still satisfy the view's WHERE clause. The error message:

```
CHECK OPTION failed 'company.v1'.
```

[p.16]
###### Checkpoint: which view can you UPDATE?

CHECKPOINT 1 OF 5

```
SELECT Dno, COUNT(*) AS n
```

###### Poll: type A, B, C or D in the chat A

```
FROM Employee GROUP BY Dno
```

Each option is the SELECT inside CREATE VIEW v AS ... Which view lets you change Employee rows with UPDATE? SELECT DISTINCT Dno B

```
FROM Employee
```

```
CREATE VIEW v AS
  -- option A, B, C or D SELECT Ssn, Fname, Salary
```

###### C

```
                                                          FROM Employee WHERE Dno = 5
UPDATE v SET ... WHERE ...;
```

```
SELECT Dno FROM Employee
```

###### D

```
UNION SELECT Dnumber FROM Department
```

[p.17]
#### 02

###### —

###### Materialized Views

###### Part 02

Stored results | Data warehouses | Refresh: how | Refresh: when | View vs MV

![](images/57531453-p17.jpg)

[p.18]
###### A materialized view stores the result

MySQL has no CREATE MATERIALIZED VIEW so we build one from a real table:

```
CREATE TABLE dept_sum (
```

###### View Materialized view Dno INT NOT NULL PRIMARY KEY,

```
Dname VARCHAR(50) NOT NULL,
```

the recipe | the cooked dish | NoEmp INT);

- Stores only the query • Stores the query and its
- Runs it every time you read result
- Always current, never faster • Reading is just a table scan INSERT INTO dept_sum
  - Fast, but can go stale SELECT Dnumber, Dname, COUNT(*)

```
FROM Department JOIN Employee ON Dnumber = Dno
GROUP BY Dnumber, Dname;
```

| Shortcut: CREATE TABLE dept_sum AS SELECT ... does both | Costs: extra disk space, and the copy must be kept consistent |
| --- | --- |
| steps, but copies no keys: add the PRIMARY KEY afterwards. | with the base tables. |

[p.19]
###### Summaries make reports fast

month | region | total

###### Dashboard

| 2026-08 | North | 1.2M |
| --- | --- | --- |
| 2026-08 | South | 0.9M |

```
sales
```

50 million rows | 2026-09 | North | 1.4M

nightly SUM,

GROUP BY | ... | ... | ...

materialized view: 36 rows

base table | reads 36 rows, not 50 million

Data warehouses call them summaries pre-computed sums, counts and averages

Some DBMSs use them automatically Oracle can rewrite your query to read the MV instead

PostgreSQL and Oracle have them built in CREATE MATERIALIZED VIEW ...; in MySQL you build them

[p.20]
###### The catch: stored results go stale

09:00 | 10:15 | 11:00 | next refresh

| Refresh | INSERT new employee | Report runs | Refresh again |
| --- | --- | --- | --- |
| dept_sum built from Employee | Tri Dang joins Research (dept 5) | reads dept_sum: wrong number | dept_sum rebuilt |

| Research employees | Research employees | Research employees | Research employees |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
| real | 4 | real | 5 | real | 5 | real | 5 |

```
dept_sum 4 dept_sum 4 dept_sum 4 dept_sum 5
```

Every INSERT, UPDATE or DELETE on a base table can make the MV stale. Two questions: how do we refresh it, and when?

[p.21]
###### How to refresh: full rebuild or incremental

###### Full refresh: rebuild from scratch Incremental (fast) refresh

| Re-run the whole query. Simple and always correct, but slow on | Apply only what changed since the last refresh. Fast, but more |
| --- | --- |
| big tables. | logic to get right. |

```
DELIMITER $$
```

keeps a materialized view log of changes and

```
CREATE PROCEDURE sp_refresh_dept_sum() Oracle
```

applies it

```
BEGIN
  TRUNCATE TABLE dept_sum;
  INSERT INTO dept_sum
```

| SELECT Dnumber, Dname, COUNT(*) ...; | a trigger adjusts the summary as each row |
| --- | --- |
| END $$ | MySQL |

changes (Part 5)

```
DELIMITER ;
```

Tip: readers see an empty table between TRUNCATE and INSERT. To | UPDATE dept_sum SET NoEmp = NoEmp + 1

```
avoid that gap, fill dept_sum_new, then swap names in one step with WHERE Dno = NEW.Dno;
```

RENAME TABLE.

one new employee: change one number, not rebuild everything

[p.22]
###### When to refresh: never, on a schedule, or at once

###### Never

static data only | Build once: country codes, last year's closed accounts.

Refresh when asked, or nightly with the MySQL Event Scheduler:

On demand or on a schedule stale between refreshes

```
CREATE EVENT ev_refresh_dept_sum
ON SCHEDULE EVERY 1 DAY
STARTS CURRENT_DATE + INTERVAL 1 DAY + INTERVAL 2 HOUR
DO CALL sp_refresh_dept_sum();
```

###### Immediately, on every change

In MySQL: a trigger on the base table. Oracle also offers REFRESH ON

always current, slower writes | COMMIT.

[p.23]
###### View or materialized view?

| View | Materialized view (in MySQL) |  |
| --- | --- | --- |
| Create with | CREATE VIEW | CREATE TABLE + INSERT ... SELECT |
| Stores | the definition only | the definition and the data |
| Reading | runs the query every time | reads stored rows: fast |
| Freshness | always current | stale until refreshed |
| Extra cost | none | disk space and refresh work |
| Pick it when | you want simplicity or security | a heavy query is read far more often than data changes |

A trade-off, not a rule: you buy read speed with storage and freshness. Tutorial Ex 4 builds one and keeps it fresh with a trigger.

[p.24]
###### Checkpoint: what does the dashboard show?

CHECKPOINT 2 OF 5

###### Poll: type A, B, C or D in the chat A 3: the live count

dept_sum is a materialized view, fully refreshed every night at 02:00.

10:00 Joyce English moves from Research (5) to Administration

###### (4). B 4: the count from the last refresh

11:00 The dashboard runs this query:

```
SELECT NoEmp FROM dept_sum
```

###### WHERE Dno = 5; C An error, because Employee changed

###### What number does the dashboard show?

###### D No row until the next refresh

[p.25]
#### 03

###### —

###### Stored Procedures

###### Part 03

Why procedures | DELIMITER | Parameters | IF and CASE | Variables | Loops

![](images/57531453-p25.jpg)

[p.26]
###### SQL says what, not how

###### Declarative SQL Procedural code

| You say what you want; the optimizer decides how (Week 3). No | Step by step: variables, IF, CASE and loops. Stored procedures |
| --- | --- |
| variables, no IF, no loops. | bring this into the database. |

Without: 5 round trips | With a procedure: 1 call

```
CALL sp(...)
```

App | MySQL | App | MySQL

runs all 5 steps

✔ Pros

Reuse tested code | Fewer round trips | Security: GRANT EXECUTE only | Logic in one place

✘ Cons

Harder to version and test | MySQL-specific syntax | You already ran one: insert_random_sales() in Week 4.

[p.27]
###### Anatomy of a procedure, and why DELIMITER

1 Change the end marker to $$

```
DELIMITER $$ (1)
CREATE PROCEDURE sp_name(parameters) (2)
```

2 Name and parameters

```
BEGIN (3)
```

-- one or more statements; | 3 BEGIN ... END holds the body

```
SELECT ...;
```

4 $$ ends the whole CREATE

```
END $$ (4)
DELIMITER ; (5)
```

5 Back to ; for normal SQL

###### Why DELIMITER?

```
CREATE PROCEDURE p() BEGIN SELECT 1; END;
```

The client sends a statement at every ; it sees. Without $$, it would cut here: MySQL gets half a statement: syntax error

[p.28]
###### Your first procedure: sp_emp_family

DELIMITER $$ | Fname | Lname | Dependent_name | Relationship

```
CREATE PROCEDURE sp_emp_family()
```

BEGIN | John | Smith | Alice | Daughter

```
SELECT Fname, Lname, Dependent_name, Relationship
```

John | Smith | Elizabeth | Spouse

```
FROM Employee JOIN Dependent ON Ssn = Essn;
```

END $$ | John | Smith | Michael | Son

```
DELIMITER ;
```

| Franklin | Wong | Alice | Daughter |  |
| --- | --- | --- | --- | --- |
| Franklin | Wong | Joy | Spouse |  |
| Franklin | Wong | Theodore | Son |  |
| CALL sp_emp_family(); | Jennifer | Wallace | Abner | Spouse |

```
Find it: Workbench: Schemas, Stored Procedures; or SHOW PROCEDURE STATUS WHERE Db = 'company';
```

Change it: DROP PROCEDURE IF EXISTS sp_emp_family; then CREATE again. MySQL has no CREATE OR REPLACE PROCEDURE.

[p.29]
###### Parameters: IN, OUT and INOUT

```
CREATE PROCEDURE name ([IN | OUT | INOUT] param_name DATA_TYPE, ...)
```

```
IN OUT INOUT
```

caller | proc | caller | proc | caller | proc

###### → ← ⇄

| Caller sends a value in | Procedure hands a value back | Both directions |
| --- | --- | --- |
| the default; the procedure reads it | starts as NULL inside the procedure | caller sends a value, procedure may |

change it

For OUT and INOUT, pass a session variable: CALL sp_get_mgr(5, @mgr_name); then read it with SELECT

```
@mgr_name;
```

[p.30]
###### IN parameter: dependents of one employee

```
DROP PROCEDURE IF EXISTS sp_emp_family; CALL sp_emp_family('Franklin');
DELIMITER $$
CREATE PROCEDURE sp_emp_family(IN EmpName VARCHAR(50))
```

BEGIN | Fname | Lname | Dependent_name | Relationship

```
SELECT Fname, Lname, Dependent_name, Relationship
```

FROM Employee JOIN Dependent ON Ssn = Essn | Franklin | Wong | Alice | Daughter

```
WHERE Fname = EmpName;
```

END $$ | Franklin | Wong | Joy | Spouse

```
DELIMITER ;
```

Franklin | Wong | Theodore | Son

###### Classic bug: a parameter named like a column

```
CREATE PROCEDURE sp_bug(IN Fname VARCHAR(50))
```

| ... | CALL sp_bug('Franklin') matches all 8 employees: |  |
| --- | --- | --- |
| WHERE Fname = Fname; | -- always true | MySQL reads both sides as the parameter. Use names |

like p_fname or EmpName.

[p.31]
###### OUT parameter: hand a value back

```
DELIMITER $$ CALL sp_get_mgr(5, @mgr_name);
```

1

CREATE PROCEDURE sp_get_mgr(IN DeptID INT, | DeptID = 5 goes in

```
                          OUT MgrName VARCHAR(50))
BEGIN
  SELECT CONCAT(Fname, ' ', Lname) INTO MgrName SELECT ... INTO MgrName
 FROM Employee JOIN Department ON Ssn = Mgr_ssn 2
```

WHERE Dnumber = DeptID; | MgrName = 'Franklin Wong'

```
END $$
DELIMITER ;
                                                                      SELECT @mgr_name;
```

3

'Franklin Wong' comes back

@mgr_name SELECT ... INTO copies a single row into variables.

If no row matches, the variable stays as it was. An OUT parameter always | Franklin Wong

starts as NULL, so here it stays NULL.

Next: return a friendlier answer with IF.

[p.32]
###### IF: handle the not-found case

```
IF condition THEN SELECT CONCAT(Fname, ' ', Lname)
  statements; INTO MgrName
ELSEIF other_condition THEN FROM Employee JOIN Department
  statements; ON Ssn = Mgr_ssn
                                                                        WHERE Dnumber = DeptID;
ELSE
  statements; IF MgrName IS NULL THEN
END IF; SET MgrName = 'Not found';
                                                                        END IF;
```

yes

```
MgrName IS NULL? 'Not found' CALL sp_get_mgr(10, @mgr_name);
                                                      SELECT @mgr_name;
```

no: keep the name found @mgr_name Department 10 does not exist Not found

[p.33]
###### CASE: choose an action by value

```
DELIMITER $$ CALL show_what('D');
CREATE PROCEDURE show_what(IN a_name VARCHAR(50))
BEGIN
```

CASE a_name | Dname | Dnumber | Mgr_ssn | Mgr_start_date

```
WHEN 'E' THEN SELECT * FROM Employee;
```

WHEN 'D' THEN SELECT * FROM Department; | Headquarters | 1 | 888665555 | 1981-06-19

```
ELSE SELECT 'Invalid option';
```

Administration | 4 | 987654321 | 1995-01-01

```
END CASE;
```

END $$ | Research | 5 | 333445555 | 1988-05-22

```
DELIMITER ;
```

Without the ELSE: CALL show_what('X') fails with ERROR 1339: Case not found

Two kinds of CASE: the CASE statement here chooses which statements to run, and ends with END CASE. The CASE expression you know from SELECT returns a value and ends with END.

Next: your turn to complete a procedure, then the three kinds of variables.

[p.34]
###### Your turn: complete the procedure

YOUR TURN: SOLO TASK | Time

Work on your own, then post your answer

###### 3 minutes

1. Fill in blanks [1], [2] and [3] so the procedure returns a department's head count. 2. Predict what SELECT @n shows for department 4. Mode

```
DELIMITER $$
```

###### Solo

```
CREATE PROCEDURE sp_dept_count(IN p_dno INT,
```

[1] p_count INT) | online: no pair or group work

```
BEGIN
  SELECT COUNT(*) [2] p_count
  FROM Employee WHERE Dno = p_dno;
```

END $$ | Post in the chat

```
DELIMITER ;
```

1 = ..., 2 = ..., 3 = ..., and your value

```
CALL sp_dept_count(4, [3]); of @n
SELECT @n;
```

[p.35]
###### Three kinds of variables

Kind | Looks like | Created by | Lives for | Example

```
Session (user) variable @mgr_name using it, or SET @x = ... until you disconnect SET @n = 5;
```

DECLARE at the start of

Local variable | i | that block only | DECLARE i INT DEFAULT 1;

BEGIN ... END

the whole server (GLOBAL)

System variable | @@autocommit | the server | or your connection | SELECT @@autocommit;

(SESSION)

| Declare first | Session variables leak | @@autocommit = 1 |
| --- | --- | --- |
| all DECLAREs come before any other | they keep their value between calls in the | every statement commits by itself: more in |
| statement in a block | same connection | Week 6 |

[p.36]
###### Three loops: WHILE, REPEAT, LOOP

WHILE checks first REPEAT checks last LOOP never checks false: exit

| test | body | body |  |
| --- | --- | --- | --- |
| true | repeat | false | no |
| true: exit | yes: exit |  |  |
| body | test | LEAVE? |  |

```
WHILE i <= n DO REPEAT lbl: LOOP
  ... ... ...
END WHILE; UNTIL i > n IF ... THEN LEAVE lbl; END IF;
                                            END REPEAT; END LOOP lbl;
```

Try it with n = 0: the WHILE version of calc_sum (next slide) returns 0, while a REPEAT version returns 1, because REPEAT runs its body once before testing.

[p.37]
###### WHILE in action: calc_sum

Trace it: stop_num = 5

```
DELIMITER $$
```

CREATE PROCEDURE calc_sum(IN stop_num INT, | pass | i before | result after | i after

```
OUT result INT)
```

BEGIN | 1 | 1 | 1 | 2

```
DECLARE i INT DEFAULT 1;
```

SET result = 0; | 2 | 2 | 3 | 3

```
WHILE i <= stop_num DO
  SET result = result + i; 3 3 6 4
  SET i = i + 1;
```

END WHILE; | 4 | 4 | 10 | 5

```
END $$
```

| DELIMITER ; | 5 | 5 | 15 | 6 |
| --- | --- | --- | --- | --- |
| stop | 6 | 15 | 6 <= 5 is false |  |

| CALL calc_sum(5, @sum); | 1 + 2 + 3 + 4 + 5 = 15. Tracing on paper is the fastest |  |
| --- | --- | --- |
| SELECT @sum; | -- 15 | way to debug a loop. |

Forgot SET i = i + 1? The loop never ends. In Workbench, stop it with the Stop button or KILL QUERY.

[p.38]
###### Labels: ITERATE and LEAVE (not RETURN)

```
CREATE PROCEDURE sum_odd(IN stop_num INT, OUT result INT)
```

1 add_loop: is the loop's label

```
BEGIN
  DECLARE i INT DEFAULT 0;
```

SET result = 0; | 2 LEAVE: exit the loop

```
add_loop: LOOP (1)
```

SET i = i + 1; | 3 ITERATE: next pass

```
IF i > stop_num THEN LEAVE add_loop; END IF; (2)
IF MOD(i, 2) = 0 THEN ITERATE add_loop; END IF; (3)
SET result = result + i;
```

END LOOP add_loop; | RETURN is for functions only

```
END
```

In a procedure: ERROR 1313. To stop early, label the BEGIN and LEAVE it:

```
                                                                              proc: BEGIN
                                                                                IF n < 0 THEN
CALL sum_odd(10, @odd); SELECT @odd; -- 1+3+5+7+9 = 25 LEAVE proc;
                                                                                END IF;
```

A label names a block or loop. LEAVE label jumps out of it; ITERATE label jumps | ...

```
END proc
```

back to its start.

[p.39]
###### Checkpoint: trace the loop

CHECKPOINT 3 OF 5

###### Poll: type A, B, C or D in the chat A 3

###### What is r when the loop ends?

```
DECLARE i INT DEFAULT 1; B
```

###### 6

```
SET r = 1;
WHILE i <= 3 DO
  SET r = r * 2;
  SET i = i + 1;
END WHILE; C 8
```

###### D 16

[p.40]
#### 04

###### —

###### Functions

###### Part 04

Built-in functions | Your own functions | Characteristics | Procedure vs function

![](images/57531453-p40.jpg)

[p.41]
###### Built-in functions you will use often

###### Date and time Strings

```
DATEDIFF('2026-12-25', '2026-10-21') → 65 CONCAT(Fname, ' ', Lname) → 'James Borg'
DATE_ADD('2026-10-21', INTERVAL 30 DAY) → 2026-11-20 UPPER(Lname) → 'BORG'
DATE_FORMAT('2026-10-21', '%d/%m/%Y') → 21/10/2026 LEFT(Ssn, 3) → '888'
```

###### Type conversion Control flow

```
CAST('2024-01-31' AS DATE) IF(Salary > 30000, 'high', 'normal') → 'high'
                                          → 2024-02-29
  + INTERVAL 1 MONTH
                                                                  IFNULL(Super_ssn, 'no boss') → 'no boss'
```

Examples run on James Borg (Ssn 888665555). More: MySQL 8.4 manual, Built-In Function and Operator Reference.

[p.42]
###### Creating your own function

CREATE FUNCTION func_name (param TYPE, ...) | (1) | 1 Parameters are always IN

```
RETURNS return_type (2)
[NOT] DETERMINISTIC (3)
```

2 Type of the one value returned

```
CONTAINS SQL | NO SQL | (4)
READS SQL DATA | MODIFIES SQL DATA
```

BEGIN | 3 Same inputs, same output?

```
...
```

RETURN value; | (5) | 4 What it does with data

```
END
```

5 At least one RETURN

| Characteristic | Use it when the function | Example |  |
| --- | --- | --- | --- |
| CONTAINS SQL | the default: no table reads or writes | SET @n = 1 | Skip 3 and 4 and MySQL 8 refuses: ERROR |

1418, because binary logging is on by default

NO SQL | only calculates, reads no tables | yearly pay = Salary * 12 | and the defaults are NOT DETERMINISTIC

CONTAINS SQL. Declare DETERMINISTIC,

| READS SQL DATA | runs SELECT statements | getMgrSal(5) | NO SQL or READS SQL DATA. |
| --- | --- | --- | --- |
| MODIFIES SQL DATA | changes data (rarely a good idea) | logging a call |  |

[p.43]
###### Function example: getMgrSal

```
DELIMITER $$
```

CREATE FUNCTION getMgrSal(DeptNo INT) | 1 needed in MySQL 8

```
RETURNS INT
NOT DETERMINISTIC READS SQL DATA (1)
BEGIN
  DECLARE sal INT;
  SELECT Salary INTO sal SELECT getMgrSal(5); 40000
  FROM Employee JOIN Department ON Ssn = Mgr_ssn
```

WHERE Dnumber = DeptNo; | Franklin Wong manages Research

```
  RETURN sal;
END $$
DELIMITER ;
                                                            SELECT getMgrSal(99); NULL
```

no department 99, so no row

Why NOT DETERMINISTIC? The answer depends on table data, so the same input can give a different result tomorrow. Declaring only NOT DETERMINISTIC is not enough: MySQL 8 rejects it with error 1418.

[p.44]
###### Functions work inside queries

Also in WHERE

```
SELECT Dname, getMgrSal(Dnumber) AS Salary
FROM Department SELECT Fname, Salary, Dno FROM Employee
ORDER BY Salary DESC; WHERE Salary > 0.9 * getMgrSal(Dno);
```

one call per row

| Dname | Salary | Fname | Salary | Dno |
| --- | --- | --- | --- | --- |
| Franklin | 40000 | 5 |  |  |
| Headquarters | 55000 | call |  |  |

within 10% of

| Ramesh | 38000 | 5 |  |
| --- | --- | --- | --- |
| Administration | 43000 | call | their manager |
| James | 55000 | 1 |  |
| Research | 40000 | call |  |
| Jennifer | 43000 | 4 |  |

Watch the cost: a function that runs a SELECT is called once per row. On a million rows that is a million small queries. A JOIN lets the optimizer do the same work in one set-based plan (Week 3).

[p.45]
###### Procedure or function?

Stored procedure | Function

```
How you run it CALL sp_get_mgr(5, @m); SELECT getMgrSal(5);
```

| Where it can appear | as its own statement | inside SELECT, WHERE, SET, other expressions |
| --- | --- | --- |
| Gives back | nothing, OUT parameters or result sets | exactly one value, with RETURN |
| Parameters | IN, OUT and INOUT | IN only |
| Result sets | yes: a SELECT inside shows rows | not allowed (error 1415) |
| Typical job | a task: update salaries, refresh a summary | a calculation: manager salary, yearly pay |
| In the tutorial | Ex 2: sp_update_salary | Ex 3: fn_maxSalary |

Rule of thumb: if you want to use the answer inside a query, write a function; if you want something done, write a procedure.

[p.46]
###### Checkpoint: fix ERROR 1418

CHECKPOINT 4 OF 5

```
Poll: type A, B, C or D in the chat A Wrap the code in DELIMITER $$ ... DELIMITER ;
```

MySQL 8 answers ERROR 1418. What is the smallest fix? DELIMITER $$ B Add READS SQL DATA after RETURNS CHAR(9)

```
CREATE FUNCTION fn_top_earner(p_dno INT)
RETURNS CHAR(9)
BEGIN
  DECLARE v_ssn CHAR(9);
  SELECT Ssn INTO v_ssn FROM Employee
  WHERE Dno = p_dno
```

###### ORDER BY Salary DESC LIMIT 1; C Change RETURNS CHAR(9) to RETURNS INT

```
  RETURN v_ssn;
END $$
DELIMITER ;
```

###### D Run it with CALL instead of SELECT

[p.47]
#### 05

###### —

###### Triggers

###### Part 05

BEFORE / AFTER | OLD and NEW | Syncing a summary | Business rules | Errors

![](images/57531453-p47.jpg)

[p.48]
###### A trigger runs by itself when data changes

```
UPDATE Employee SET Salary = Salary + 1000 WHERE Dno = 5;
```

###### Trigger

MySQL changes 4 rows, and for each row:

- A named object attached to one table

John | BEFORE trigger | row is updated | AFTER trigger

- Fires on INSERT, UPDATE or DELETE

| Franklin | • Runs once for each row the statement |  |
| --- | --- | --- |
| BEFORE trigger | row is updated | AFTER trigger |

changes

- You never call it: the data change does

Joyce | BEFORE trigger | row is updated | AFTER trigger

Ramesh | BEFORE trigger | row is updated | AFTER trigger

Same idea as a smoke alarm: nobody presses it; it reacts to an event. Every app that changes the table sets it off, whether it knows about the trigger or not.

[p.49]
###### What triggers are used for

###### Audit log Keep a summary in sync

| When: Updating a table | When: Inserting an employee |
| --- | --- |
| Then: add a row to a log table with the time and the old and | Then: add 1 to that department's count in dept_sum |

new values

###### Recalculate derived data Enforce a business rule

| When: Deleting a dependent | When: Adding a project for an employee |
| --- | --- |
| Then: update the employee's personal income tax allowance | Then: check weekly hours stay within the legal limit |

Tutorial: Ex 4 keeps a summary in sync, Ex 5 enforces the 40-hour rule.

[p.50]
###### Six kinds of trigger: timing × event

```
INSERT UPDATE DELETE
```

NEW only | OLD and NEW | OLD only

```
BEFORE INSERT BEFORE UPDATE BEFORE DELETE
```

###### BEFORE check or fix the new values block an invalid change refuse to delete

```
AFTER INSERT AFTER UPDATE AFTER DELETE
```

###### AFTER update a summary write an audit log archive the old row

BEFORE runs before the row is written, so it can check or change it. AFTER runs once the row is written. Some DBMSs also have INSTEAD OF triggers (often on views); MySQL does not.

[p.51]
###### Writing and managing triggers

Managing triggers

```
CREATE TRIGGER trigger_name
{BEFORE | AFTER} {INSERT | UPDATE | DELETE}
                                                               SHOW TRIGGERS LIKE 'Employee';
ON table_name FOR EACH ROW
```

[{FOLLOWS | PRECEDES} other_trigger] | list triggers on a table

```
trigger_body;
                                                               SHOW CREATE TRIGGER ins_emp;
```

see the full code

- One statement? Write it directly.
- Several? Wrap them in BEGIN ... END and use DELIMITER, as for

```
DROP TRIGGER IF EXISTS ins_emp;
```

procedures.

- Two triggers with the same timing and event? FOLLOWS or remove one PRECEDES sets their order.

No CREATE OR REPLACE TRIGGER: drop it, then create it again.

Inside the body you can use variables, IF, CASE, loops and SIGNAL: everything from Part 3. Two extra names, OLD and NEW, give you the row.

[p.52]
###### OLD and NEW: the row before and after

```
UPDATE Employee SET Salary = 35000 WHERE Ssn = '123456789';
```

| OLD | NEW | Event | OLD | NEW |
| --- | --- | --- | --- | --- |
| INSERT | ✘ (error 1363) | ✔ |  |  |

```
   Ssn Fname Salary Dno Ssn Fname Salary Dno
123456789 John 30000 5 123456789 John 35000 5 UPDATE ✔ ✔
```

DELETE | ✔ | ✘

```
OLD.Salary = 30000 NEW.Salary = 35000
```

| OLD is read-only | BEFORE can change NEW | AFTER cannot change NEW |
| --- | --- | --- |
| it is history: you cannot change it | SET NEW.Salary = ... before the row is | too late: error 1362, the row is already |
| written | written |  |

[p.53]
###### A BEFORE trigger can fix the value

Rule: even_col must always hold an even number. Round odd values up.

```
CREATE TABLE t_even ( INSERT INTO t_even VALUES (1, 2);
  id INT NOT NULL, INSERT INTO t_even VALUES (5, 5);
  even_col INT NOT NULL);
                                                                SELECT * FROM t_even;
```

DELIMITER $$ | id | even_col

```
CREATE TRIGGER trg_make_even
BEFORE INSERT ON t_even 1 2
```

5 became 6 before it was

```
FOR EACH ROW
```

| BEGIN | stored |
| --- | --- |
| 5 | 6 |

```
IF NEW.even_col % 2 = 1 THEN
  SET NEW.even_col = NEW.even_col + 1;
END IF;
```

| END $$ | Fixing silently vs refusing: often it is better to raise an |
| --- | --- |
| DELIMITER ; | error (SIGNAL) so the app knows. |

Same idea for real tables: trim spaces, set a default status, fill a created_at time, round prices.

[p.54]
###### Checkpoint: OLD or NEW?

CHECKPOINT 5 OF 5

```
A NEW.Hours
```

Poll: type A, B, C or D in the chat

This trigger logs every removed project assignment. What goes in place of ???

```
                                         B OLD.Hours
CREATE TRIGGER trg_log_unassign
AFTER DELETE ON Works_on
FOR EACH ROW
  INSERT INTO unassign_log
  VALUES (OLD.Essn, ???, NOW());
                                         C Works_on.Hours
```

```
D DELETED.Hours
```

[p.55]
###### Keep a summary in sync with a trigger

```
                                                                   INSERT INTO Employee (Fname, Minit, Lname, Ssn,
DELIMITER $$
                                                                     Bdate, Address, Sex, Salary, Super_ssn, Dno)
CREATE TRIGGER ins_emp
                                                                   VALUES ('Tri', 'T', 'Dang', '222222222', '1982-07-19',
AFTER INSERT ON Employee
                                                                     '101 Main Street', 'M', 24000, '333445555', 5);
FOR EACH ROW
BEGIN
```

UPDATE dept_sum SET NoEmp = NoEmp + 1 | dept_sum before | dept_sum after

```
WHERE Dno = NEW.Dno;
```

END $$ | Dno Dname | NoEmp | Dno Dname | NoEmp

```
DELIMITER ;
```

| 5 | Research | 4 | 5 | Research | 5 |
| --- | --- | --- | --- | --- | --- |
| 4 | Administration | 3 | 4 | Administration | 3 |

dept_sum is the materialized view from Part 2

1 | Headquarters | 1 | 1 | Headquarters | 1

###### Your turn: which other changes can make dept_sum wrong?

Think about every statement that could change how many employees a department has.

[p.56]
###### One trigger is not enough

| Event | Effect on dept_sum | Trigger |  |
| --- | --- | --- | --- |
| INSERT an employee | +1 for NEW.Dno | ins_emp (done) | Tested: with only |

ins_emp, inserting and then deleting Tri

DELETE an employee | -1 for OLD.Dno | del_emp

left dept_sum at 5 for Research; the real

| UPDATE Dno (transfer) | -1 for OLD.Dno, +1 for NEW.Dno | upd_emp_dno | count was 4. |
| --- | --- | --- | --- |
| INSERT a department | needs a new dept_sum row | one more trigger, or a refresh |  |

```
CREATE TRIGGER del_emp CREATE TRIGGER upd_emp_dno
AFTER DELETE ON Employee FOR EACH ROW AFTER UPDATE ON Employee FOR EACH ROW
  UPDATE dept_sum SET NoEmp = NoEmp - 1 BEGIN
                                                                        IF NEW.Dno <> OLD.Dno THEN
  WHERE Dno = OLD.Dno;
                                                                         UPDATE dept_sum SET NoEmp = NoEmp - 1 WHERE Dno = OLD.Dno;
                                                                         UPDATE dept_sum SET NoEmp = NoEmp + 1 WHERE Dno = NEW.Dno;
                                                                        END IF;
                                                                      END
```

Lesson: list every event that can change the summary, and cover each one. Tutorial Ex 4 does this for salaries.

[p.57]
###### Enforce a business rule with SIGNAL

Rule: an employee may not earn more than the manager of their department.

DELIMITER $$ | 1 label from Part 3

```
CREATE TRIGGER emp_sal_update
BEFORE UPDATE ON Employee
```

2 salary unchanged: nothing to check

```
FOR EACH ROW
ok: BEGIN (1)
```

DECLARE mgr_id CHAR(9); | 3 managers are exempt

```
IF OLD.Salary = NEW.Salary THEN LEAVE ok; END IF; (2)
```

SELECT Mgr_ssn INTO mgr_id | 4 function from Part 4

```
FROM Department WHERE Dnumber = NEW.Dno;
```

IF mgr_id = NEW.Ssn THEN LEAVE ok; END IF; | (3) | 5 raise an error: the UPDATE fails

```
IF NEW.Salary > getMgrSal(NEW.Dno) THEN (4)
  SIGNAL SQLSTATE '45000' (5)
    SET MESSAGE_TEXT = 'Salary cannot be higher than manager';
END IF;
```

| END $$ | SIGNAL SQLSTATE '45000' is the generic |
| --- | --- |
| DELIMITER ; | "user-defined error". The client sees error 1644 and |

your message.

[p.58]
###### The rule in action

Department 5: manager Franklin Wong earns 40,000. Tri Dang starts at 24,000.

###### ✔ OK

```
UPDATE ... SET Salary = 36000
```

###### 1

```
WHERE Ssn = '222222222';
```

36000 ≤ 40000

```
                                                ✘ ERROR 1644 (45000)
UPDATE ... SET Salary = 48000
```

###### 2

```
WHERE Ssn = '222222222';
```

Salary cannot be higher than manager

Tri's salary stays 36000: the failed UPDATE changed nothing.

Is the rule airtight? No: the trigger is BEFORE UPDATE only. An INSERT of a new employee earning 90,000 was accepted in our test. A BEFORE INSERT trigger closes that gap.

[p.59]
###### Your turn: spot the three bugs

YOUR TURN: SOLO TASK | Time

Work on your own, then post your answer

###### 3 minutes

Rule: a new employee's salary below 20,000 is stored as 20,000.

1. Find the three bugs: give the line number, what goes wrong and the fix.

2. Bonus: which error code does each bug cause? | Mode

###### Solo

```
1 DELIMITER $$
```

online: no pair or group work

```
2 CREATE TRIGGER trg_min_salary
3 AFTER INSERT ON Employee
4 FOR EACH ROW
5 BEGIN
```

6 | Post in the chat

```
     IF OLD.Salary < 20000 THEN
7 UPDATE Employee SET Salary = 20000
```

For each bug: line, problem, fix.

```
8 WHERE Ssn = NEW.Ssn;
```

Bonus: the error codes

```
 9 END IF;
10 END $$
11 DELIMITER ;
```

[p.60]
###### Why put rules in the database?

One rule, every client apps in any language, scripts and manual SQL

| Web app | Mobile app | Admin script | all pass the same check |
| --- | --- | --- | --- |
| Java | Kotlin | Python |  |

Nobody can forget it a new app or a quick fix in Workbench cannot skip the rule

trigger: rule

COMPANY But it is hidden database developers may not know a trigger exists: document it

[p.61]
###### When a trigger fails

| BEFORE trigger | Row change | AFTER trigger |
| --- | --- | --- |
| fails? row not changed, statement stops | fails? AFTER trigger never runs | fails? statement fails too |

```
UPDATE Employee SET Salary = Salary + 5000 WHERE Dno = 5;
```

Result: none of the 5 rows changed. InnoDB undoes every change made by the failed statement, including work its triggers did. Tri's row breaks the rule: error 1644

But each statement stands alone (autocommit is on)

s1 ✔ | s2 ✔ | s3 ✘

Next week: transactions make s1, s2 and s3 succeed or

s1 and s2 stay in the database even though s3 failed. | fail together.

[p.62]
###### Trigger limits and cautions

| You try to... | MySQL says |
| --- | --- |
| update the same table that fired the trigger | 1442: can't update table ... already used by statement |
| COMMIT or ROLLBACK inside a trigger | 1422: explicit or implicit commit is not allowed |
| create a trigger on a view | 1347: 'company.DeptEmp' is not BASE TABLE |
| change NEW in an AFTER trigger | 1362: updating of NEW row is not allowed |
| read OLD in an INSERT trigger | 1363: there is no OLD row in on INSERT trigger |

| Hidden logic | Cost per row | Chains |
| --- | --- | --- |
| an INSERT that "does more" surprises | a slow trigger body slows every INSERT, | a trigger that updates another table can |
| people: document triggers | UPDATE or DELETE | fire that table's triggers too |

[p.63]
Tutorial this week: five exercises on COMPANY dept_stats: dept id, name, manager's first name, number of employees. Test:

Ex 1 | View | Part 1

filter NoEmp > 3, change Employee, query again.

sp_update_salary(Ssn, increment) adds the increment to one employee's salary.

Ex 2 | Stored procedure | Part 3

Test: CALL it, then SELECT that salary.

fn_maxSalary(Dnumber) returns the Ssn of the top earner. Test: one SELECT

Ex 3 | Function | Part 4

that lists each department's top earner.

Materialized view dept_avg_salary plus an UPDATE trigger on Employee. Test:

Ex 4 | Trigger 1 | Parts 2 and 5

change one salary, compare with AVG(Salary).

An INSERT into Works_on must not push an employee's total above 40 hours.

Ex 5 | Trigger 2 | Part 5

Test: one insert that should pass, one that should fail.

Start from a fresh COMPANY database. For Ex 5, check SUM(Hours) per employee first so you know which insert should fail.

[p.64]
###### Debugging checklist and error decoder

Checklist

Error | Usually means | Fix

DELIMITER missing: the statement was

DELIMITER $$ before, DELIMITER ; after | 1064 near '' | add DELIMITER $$ ... $$

cut at a ;

1304 / 1359 | routine / trigger already exists | DROP ... IF EXISTS first

DROP ... IF EXISTS before you create again add READS SQL DATA or

1418 | function declares no data characteristic

DETERMINISTIC SHOW CREATE PROCEDURE / FUNCTION /

| TRIGGER | use a BEFORE trigger and SET |
| --- | --- |
| 1442 | trigger updates the table that fired it |

NEW.col working as designed: read the

Test with one row, then check with SELECT | 1644 | your SIGNAL fired

message

view not updatable / CHECK OPTION | check IS_UPDATABLE and the

1288 / 1369

failed | WHERE

Name parameters differently from columns

All of these errors were reproduced on MySQL 8.0.

[p.65]
###### Quick check: vote 1, 2 or 3

###### Q1 Q2 Q3

| v1 was created as SELECT * FROM | Which one can you use inside a | An UPDATE should change 5 rows. |
| --- | --- | --- |
| t1. Then a column is added to t1. | SELECT list? | Its trigger raises an error on row 2. |
| What does SELECT * FROM v1 | What is stored? |  |

show?

1 the new column too | 1 a stored procedure | 1 no rows changed

2 only the original columns | 2 a trigger | 2 row 1 changed, rest not

3 an error | 3 a function | 3 rows 1, 3, 4, 5 changed

[p.66]
###### Key takeaways

Views are saved queries simplify and secure; add WITH CHECK OPTION if users write through

Next week · W6 them

Materialized views trade freshness for speed Transaction and Concurrency Management in MySQL: a real table plus a refresh plan

s1 and s2 succeeded, s3 failed. How do we

Procedures do tasks, functions compute values make all three succeed or fail together, even with many users at once? DELIMITER, IN and OUT, IF, CASE, loops; READS SQL DATA

###### Triggers react to every change

Before next week: reload COMPANY

BEFORE fixes or blocks, AFTER syncs; SIGNAL enforces rules | a fresh copy, without today's triggers

[p.67]
##### Thank you

###### Questions?

[p.68]
###### Copyright © 2023 RMIT University Vietnam

### W5 - Tutorials
###### Week 5 Tutorials

Use the "Company" database for this week's exercises

###### Exercise 1: Views

1. Create a view **dept_stats** that stores the department id, department name, department manager's first name, and the number of employees in that department.
2. Write an SQL query accessing the **dept_stats** view to display departments whose number of employees is greater than 3.
3. Update the employee table and access the view again.

###### Exercise 2: Stored Procedures

1. Create a stored procedure **sp_update_salary** that accepts an employee's Ssn and an increment salary amount. When called, it updates that employee's salary. For example, if employee '123456789' has a current salary of 40000, calling the procedure with '123456789' and 5000 updates the salary to 45000.
2. Call **sp_update_salary** once or more times to verify its correctness.

###### Exercise 3: Functions

1. Create a function **fn_maxSalary(Dnumber)** that accepts a department number and returns the SSN of the employee with the highest salary in that department.
2. Write a SELECT statement that uses **fn_maxSalary()** to display, for each department, the department number, department name, and the first name and salary of its highest-paid employee.

###### Exercise 4: Trigger 1

1. Create a materialized view **dept_avg_salary** that displays the department number, department name, and average salary in that department.
2. Create an UPDATE trigger on the Employee table to update **dept_avg_salary** automatically. Assume that department information does not change: Dno is not updated, only salary is.
3. Verify the correctness of the trigger.

###### Exercise 5: Trigger 2

1. Create a trigger for inserts into **works_on**. When an employee is assigned a new project, their total working hours must not exceed 40. If this rule is violated, prevent the insert and raise an appropriate error message.
2. Verify the correctness of the trigger.

**Student Guide (If you need step by step guiding): click to expand**

###### How to use this guide

Work through these steps after reading the tutorial questions above. Each step gives you the SQL to run and questions to answer from what you see on your own screen. No outputs are shown here: finding and explaining them is the exercise.

###### Before you start

Today you store five kinds of objects inside the COMPANY database (a view, a stored procedure, a function, a materialized view and two triggers) and then prove that each one works.

By the end you should be able to:

- build a view over a join and explain why it is always current;
- write a stored procedure with IN parameters and call it safely;
- write a function that MySQL 8 accepts and use it inside a SELECT;
- keep a materialized view correct with an AFTER trigger;
- enforce a business rule with a BEFORE trigger and SIGNAL.

You need: MySQL Server 8 and Workbench from Week 1, and this week's lecture slides open.

###### How to work through each step

1. **Predict.** Before running anything, write down what you expect. Wrong guesses are fine; they are where you learn the most.
2. **Run.** To run one statement, click inside it and press Ctrl+Enter (Cmd+Enter on macOS). For a block that starts with **DELIMITER $$**, select everything from **DELIMITER $$** down to **DELIMITER ;** and press Ctrl+Shift+Enter.
3. **Explain.** Answer the numbered questions (QS.1, Q1.1, and so on) in your own notes. Your tutor will go through them at the end of the class.

Four habits that save time:

- Before each exercise, check which database you are in: **SELECT DATABASE();**.
- Errors appear in the Output panel as **Error Code: NNNN. `<message>`**. Write the number down; the error decoder at the end of this guide says what each one usually means.
- Lines marked **Restore** put data back. Do not skip them: later exercises assume the original values.
- Steps marked **Experiment** break something on purpose. Run them, read the error, answer the questions, then carry on.

###### Your results table

Copy this table into your notes and fill it in as you go.

| Exercise | Object you created (name and type) | How you tested it | What on screen proved it works | Error codes you met |
| --- | --- | --- | --- | --- |
| Ex 1 |  |  |  |  |
| Ex 2 |  |  |  |  |
| Ex 3 |  |  |  |  |
| Ex 4 |  |  |  |  |
| Ex 5 |  |  |  |  |

###### Setup: a fresh COMPANY database

###### Step S1: Load the script

1. Download company_innodb_withkey.sql (on GitHub, click Raw, then save the file).
2. Open it in Workbench. Make sure no text is selected, then run the whole script (Ctrl+Shift+Enter, or the lightning icon).
3. Refresh SCHEMAS in the Navigator and expand **company**.

If you changed COMPANY in an earlier week (for example salaries in Week 3), you must reload it: every question below assumes the original data.

**Questions**

- **QS.1** The script starts with **DROP DATABASE IF EXISTS company**. Later today you will create views, procedures, functions and triggers. What will happen to them if you run this script again? When could that be useful?
- **QS.2** The last result grid counts the rows in each table. How many rows does WORKS_ON have?

###### Step S2: Get to know the data

`USE company;   SELECT DATABASE();      SELECT Fname, Lname, Ssn, Dno, Salary, Super_ssn   FROM Employee   ORDER BY Dno, Salary DESC;      SELECT Dnumber, Dname, Mgr_ssn   FROM Department   ORDER BY Dnumber;`

Keep both result grids visible: you will check your answers in Exercises 1 to 4 against them.

**Questions**

- **QS.3** For each department, write down the manager's first name (match **Mgr_ssn** to an employee's **Ssn**), the number of employees, and the top earner with their salary.
- **QS.4** What is the average salary of department 5? Work it out by hand now; Exercise 4 will compute it for you.
- **QS.5** **Ssn** is stored as **CHAR(9)**. Why should you write **WHERE Ssn = '123456789'** with quotes, even though it looks like a number?

###### Exercise 1: Views (dept_stats)

You will build the view's SELECT in small pieces, test it, and only then save it as a view. This is the same idea as **DeptEmp** in the lecture, plus the manager's first name.

###### Step 1.1: Find each department's manager

`SELECT d.Dnumber, d.Dname, m.Fname AS Mgr_fname   FROM Department d   JOIN Employee m ON m.Ssn = d.Mgr_ssn   ORDER BY d.Dnumber;`

**Questions**

- **Q1.1** Which column in Department points to the manager's row in Employee? Do the names match your answer to QS.3?
- **Q1.2** The alias **m** stands for "Employee in its manager role". In the next step Employee appears a second time with a different alias. Why can one table appear twice in the same query?

###### Step 1.2: Add the staff, then count them

**![](images/57546703-week05_hint1_ex1_two_roles-2.png)**

_Hint for Steps 1.1 and 1.2: the two joins behind dept_stats_

The same Employee table is joined twice, under two aliases, for two different jobs. Keep this picture in mind while you answer Q1.3.

First look at the rows before any counting:

`SELECT d.Dnumber, d.Dname, m.Fname AS Mgr_fname, e.Fname AS Staff_fname   FROM Department d   JOIN Employee m ON m.Ssn = d.Mgr_ssn -- manager role   LEFT JOIN Employee e ON e.Dno = d.Dnumber -- staff role   ORDER BY d.Dnumber;`

Now fold those rows into one row per department. Predict **NoEmp** for each department before you run it:

`SELECT d.Dnumber, d.Dname, m.Fname AS Mgr_fname, COUNT(e.Ssn) AS NoEmp   FROM Department d   JOIN Employee m ON m.Ssn = d.Mgr_ssn   LEFT JOIN Employee e ON e.Dno = d.Dnumber   GROUP BY d.Dnumber, d.Dname, m.Fname   ORDER BY d.Dnumber;`

**Experiment:** delete the **GROUP BY** line from the second query and run it again.

**Questions**

- **Q1.3** How many rows does the first query return, and why does each manager's name repeat? After the second query, check your predicted **NoEmp** values: is each manager also counted in their own department?
- **Q1.4** Which error number did the experiment give? In your own words, what rule did the query break?
- **Q1.5** Why does the staff join use **LEFT JOIN** and **COUNT(e.Ssn)** rather than **JOIN** and **COUNT(*)**? Write down your guess; Step 1.6 lets you test it.

###### Step 1.3: Save the query as a view (tutorial question 1)

`DROP VIEW IF EXISTS dept_stats;      CREATE VIEW dept_stats AS   SELECT d.Dnumber, d.Dname, m.Fname AS Mgr_fname, COUNT(e.Ssn) AS NoEmp   FROM Department d   JOIN Employee m ON m.Ssn = d.Mgr_ssn   LEFT JOIN Employee e ON e.Dno = d.Dnumber   GROUP BY d.Dnumber, d.Dname, m.Fname;      SHOW FULL TABLES WHERE Table_type = 'VIEW';   SHOW CREATE VIEW dept_stats;`

**Experiment:** run the **CREATE VIEW** statement a second time.

**Questions**

- **Q1.6** How many rows did CREATE VIEW affect? What does that tell you about what a view stores?
- **Q1.7** Read the output of SHOW CREATE VIEW (right-click the cell and choose Open Value in Viewer). How is the stored text different from what you typed?
- **Q1.8** What error did the experiment give? Name two ways to avoid it.

###### Step 1.4: Query the view (tutorial question 2)

`SELECT * FROM dept_stats WHERE NoEmp > 3;      EXPLAIN SELECT * FROM dept_stats WHERE NoEmp > 3;`

**Questions**

- **Q1.9** Which department(s) are returned? Does this match your answer to QS.3?
- **Q1.10** In Step 1.2 the count came from GROUP BY, so filtering on it would need HAVING. Why does a plain WHERE work here?
- **Q1.11** In the EXPLAIN output, which table name appears that is neither **d**, **m** nor **e**? What do you think it is? (Hint: lecture slide "What MySQL does when you query a view".)

###### Step 1.5: Change Employee, then query the view again (tutorial question 3)

Joyce English (453453453) moves from Research to Administration:

`UPDATE Employee SET Dno = 4 WHERE Ssn = '453453453';      SELECT * FROM dept_stats ORDER BY Dnumber;   SELECT * FROM dept_stats WHERE NoEmp > 3;`

**Restore** (do not skip):

`UPDATE Employee SET Dno = 5 WHERE Ssn = '453453453';   SELECT * FROM dept_stats ORDER BY Dnumber;`

**Questions**

- **Q1.12** Predict both results before running them. Were you right?
- **Q1.13** You never refreshed or re-created the view. Why did its numbers change? Complete the sentence: "A view stores the ______, not the ______."

###### Step 1.6: Going further

**Experiment A:** try to change the count through the view.

`UPDATE dept_stats SET NoEmp = 10 WHERE Dnumber = 5;      SELECT TABLE_NAME, IS_UPDATABLE   FROM INFORMATION_SCHEMA.VIEWS   WHERE TABLE_SCHEMA = 'company';`

**Experiment B:** add a department that has no employees yet, look at it through two versions of the view, then remove it.

`INSERT INTO Department VALUES ('Marketing', 6, '888665555', '2026-11-21');   SELECT * FROM dept_stats ORDER BY Dnumber;      CREATE VIEW dept_stats_v2 AS   SELECT d.Dnumber, d.Dname, m.Fname AS Mgr_fname, COUNT(*) AS NoEmp   FROM Department d   JOIN Employee m ON m.Ssn = d.Mgr_ssn   LEFT JOIN Employee e ON e.Dno = d.Dnumber   GROUP BY d.Dnumber, d.Dname, m.Fname;   SELECT * FROM dept_stats_v2 ORDER BY Dnumber;      DROP VIEW dept_stats_v2;   DELETE FROM Department WHERE Dnumber = 6; -- Restore`

**Questions**

- **Q1.14** Which error did Experiment A give, and what is **IS_UPDATABLE**? One row of **dept_stats** stands for how many rows of Employee? Why can MySQL not translate your UPDATE?
- **Q1.15** What **NoEmp** does Marketing show in each version? Which one is right, and why does **COUNT(*)** get it wrong?
- **Q1.16** If the view used **JOIN** instead of **LEFT JOIN** for the staff, would Marketing appear at all? Explain without running it, then check by editing **dept_stats_v2** if you have time.

###### Exercise 2: Stored procedure (sp_update_salary)

The procedure takes an employee's Ssn and an amount, and adds the amount to that employee's salary. You test it the simplest way possible: look at the salary, call the procedure, look again.

###### Step 2.1: Look before you change anything

`SELECT Ssn, Fname, Salary FROM Employee WHERE Ssn = '123456789';`

**Questions**

- **Q2.1** What is John Smith's salary? The tutorial text uses 40000 as an example. After one call with 5000, what should John's salary be on your data?

###### Step 2.2: Create the procedure (tutorial question 1)

Select the whole block, from **DROP PROCEDURE** to **DELIMITER ;**, and press Ctrl+Shift+Enter.

`DROP PROCEDURE IF EXISTS sp_update_salary;      DELIMITER $$   CREATE PROCEDURE sp_update_salary(IN p_ssn CHAR(9), IN p_increment DECIMAL(10,2))   BEGIN   UPDATE Employee   SET Salary = Salary + p_increment   WHERE Ssn = p_ssn;   END $$   DELIMITER ;      SELECT Ssn, Fname, Salary FROM Employee WHERE Ssn = '123456789';   SHOW PROCEDURE STATUS WHERE Db = 'company';`

**Questions**

- **Q2.2** Did John's salary change when you created the procedure? What is the difference between CREATE PROCEDURE and CALL?
- **Q2.3** What does **DELIMITER $$** tell Workbench, and why does it need telling? (Lecture slide "Anatomy of a procedure, and why DELIMITER".)
- **Q2.4** Why is **p_ssn** declared as **CHAR(9)**, and why does its name start with **p_**? Keep your answer: Step 2.5 tests the second part.

![](images/57546792-week05_hint2_ex2_call_flow-1.png)

_Hint for Steps 2.3 and 2.5: what happens inside a CALL_

The top row is the procedure you just created; the bottom row is Experiment C. The only difference is one parameter's name. Decide what each **Ssn** in the bottom row refers to, then check your answer by running the experiment.

###### Step 2.3: Call it and check (tutorial question 2)

`CALL sp_update_salary('123456789', 5000);   SELECT Ssn, Fname, Salary FROM Employee WHERE Ssn = '123456789';      CALL sp_update_salary('123456789', 5000);   SELECT Ssn, Fname, Salary FROM Employee WHERE Ssn = '123456789';`

**Questions**

- **Q2.5** What does the Output panel say for each CALL? What does "row(s) affected" count here?
- **Q2.6** Record John's salary after each call. Is it safe to run the same CALL twice by accident? What would a bank do about that?

###### Step 2.4: Restore John's salary (do not skip)

`UPDATE Employee SET Salary = 30000 WHERE Ssn = '123456789';   SELECT Ssn, Fname, Salary FROM Employee WHERE Ssn = '123456789';`

- **Q2.7** Exercise 4 stores department averages. Why must John be back at his original salary before you start it?

###### Step 2.5: Experiments: break it on purpose

**Experiment A: no DELIMITER.** Run this block as it is.

`CREATE PROCEDURE sp_no_delimiter(IN p_ssn CHAR(9))   BEGIN   SELECT Fname FROM Employee WHERE Ssn = p_ssn;   END;`

**Experiment B: create it twice.** Run the whole Step 2.2 block again, but without its first line (**DROP PROCEDURE IF EXISTS ...**).

**Experiment C: a parameter with the same name as a column.** The transaction lets you undo the damage (you will learn transactions properly in Week 6). Run the statements one at a time.

`DROP PROCEDURE IF EXISTS sp_update_salary_bug;   DELIMITER $$   CREATE PROCEDURE sp_update_salary_bug(IN Ssn CHAR(9), IN increment DECIMAL(10,2))   BEGIN   UPDATE Employee SET Salary = Salary + increment WHERE Ssn = Ssn;   END $$   DELIMITER ;      START TRANSACTION;   CALL sp_update_salary_bug('123456789', 5000);   SELECT Fname, Salary FROM Employee ORDER BY Ssn;   ROLLBACK;   SELECT Fname, Salary FROM Employee ORDER BY Ssn;      DROP PROCEDURE sp_update_salary_bug;`

**Experiment D: wrong inputs.**

`CALL sp_update_salary('111111112', 1000);   CALL sp_update_salary('123456789');`

**Questions**

- **Q2.8** Experiments A and B: which error numbers did you get? In A, where did Workbench cut the statement, and why? In B, since MySQL has no **CREATE OR REPLACE PROCEDURE**, what do you do instead?
- **Q2.9** Experiment C: how many rows did the CALL affect, or which error did you get? Inside the procedure, does **Ssn** mean the column or the parameter, and why does the WHERE clause match what it matches? (If a classmate saw something different, compare your Workbench Safe Updates settings: which is safer?)
- **Q2.10** Experiment D: the first CALL names an employee who does not exist. Is that an error? Should it be? What does the second CALL's error message tell you?

###### Step 2.6: Challenge (optional)

Write **sp_update_salary_v2** that raises an error when no employee matched. Fill in the blanks, then test it with **'111111112'** and with **'123456789'** (restore John afterwards).

`DROP PROCEDURE IF EXISTS sp_update_salary_v2;   DELIMITER $$   CREATE PROCEDURE sp_update_salary_v2(IN p_ssn CHAR(9), IN p_increment DECIMAL(10,2))   BEGIN   UPDATE Employee SET Salary = Salary + p_increment WHERE Ssn = p_ssn;   IF __________ = 0 THEN -- hint: a function that returns the rows the last statement changed   SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = '__________';   END IF;   END $$   DELIMITER ;`

- **Q2.11** Which error number does the client see when SIGNAL fires? You will use SIGNAL again in Exercise 5.

###### Exercise 3: Function (fn_maxSalary)

A function returns exactly one value, so you can use it inside a SELECT. **fn_maxSalary** takes a department number and returns the Ssn of that department's highest-paid employee.

###### Step 3.1: First attempt (an error on purpose)

`DROP FUNCTION IF EXISTS fn_maxSalary;      DELIMITER $$   CREATE FUNCTION fn_maxSalary(p_dno INT)   RETURNS CHAR(9)   BEGIN   DECLARE v_ssn CHAR(9);   SELECT Ssn INTO v_ssn FROM Employee WHERE Dno = p_dno ORDER BY Salary DESC LIMIT 1;   RETURN v_ssn;   END $$   DELIMITER ;`

**Questions**

- **Q3.1** What error number do you get? The message names three keywords. Which are they?
- **Q3.2** This function runs a SELECT on Employee. Which of the three keywords describes it honestly?
- **Q3.3** DETERMINISTIC would also make the error go away. Why would it be a false promise here? (Hint: will **fn_maxSalary(5)** give the same answer after a pay rise?)

###### Step 3.2: Create the function correctly (tutorial question 1)

`DELIMITER $$   CREATE FUNCTION fn_maxSalary(p_dno INT)   RETURNS CHAR(9)   NOT DETERMINISTIC   READS SQL DATA   BEGIN   DECLARE v_ssn CHAR(9);   SELECT Ssn INTO v_ssn   FROM Employee   WHERE Dno = p_dno   ORDER BY Salary DESC   LIMIT 1;   RETURN v_ssn;   END $$   DELIMITER ;`

**Questions**

- **Q3.4** Why is the return type **CHAR(9)**?
- **Q3.5** What does **SELECT ... INTO v_ssn** do differently from a normal SELECT? What would happen if the SELECT inside a function had no INTO?
- **Q3.6** What is the job of **ORDER BY Salary DESC LIMIT 1**? What could go wrong without **LIMIT 1**?

###### Step 3.3: Test the function on its own

`SELECT fn_maxSalary(5), fn_maxSalary(4), fn_maxSalary(1), fn_maxSalary(99);`

**Experiment:** try to run it like a procedure.

`CALL fn_maxSalary(5);`

**Questions**

- **Q3.7** Look up each returned Ssn in your Step S2 grid. Are they the top earners you wrote down for QS.3?
- **Q3.8** What does **fn_maxSalary(99)** return, and why? Which line of the function decides that?
- **Q3.9** What error does the experiment give? Why can you not CALL a function?

###### Step 3.4: Use the function in one query (tutorial question 2)

![](images/57546803-week05_hint3_ex3_function_per_row-1.png)

_Hint for Step 3.4: how ON e.Ssn = fn_maxSalary(d.Dnumber) works_

Read each lane left to right: a department number goes in, one Ssn comes out, and the join turns that Ssn into a name and a salary. Fill in the ? marks from Step 3.3 before you run the query.

`SELECT d.Dnumber, d.Dname, e.Fname, e.Salary   FROM Department d   JOIN Employee e ON e.Ssn = fn_maxSalary(d.Dnumber)   ORDER BY d.Dnumber;`

Check your answer with a query that does not use the function:

`SELECT d.Dnumber, d.Dname, e.Fname, e.Salary   FROM Department d   JOIN Employee e ON e.Dno = d.Dnumber   WHERE e.Salary = (SELECT MAX(Salary) FROM Employee x WHERE x.Dno = d.Dnumber)   ORDER BY d.Dnumber;`

**Questions**

- **Q3.10** Do the two queries return the same rows?
- **Q3.11** For each department row, how many times does **fn_maxSalary** run? On a table with a million departments, which of the two queries would you expect to be faster, and why? (Link it to Week 3: can the optimizer see inside a function?)
- **Q3.12** Remove **ORDER BY d.Dnumber** from the first query and run it. Does the order change? What does that tell you about relying on row order?

###### Step 3.5: Going further: a tie at the top

Give Ramesh the same salary as his manager, inside a transaction so you can undo it:

`START TRANSACTION;   UPDATE Employee SET Salary = 40000 WHERE Ssn = '666884444';   SELECT Ssn, Fname, Salary FROM Employee WHERE Dno = 5 ORDER BY Salary DESC;   SELECT fn_maxSalary(5);   ROLLBACK;      SELECT ROUTINE_NAME, ROUTINE_TYPE, IS_DETERMINISTIC, SQL_DATA_ACCESS   FROM INFORMATION_SCHEMA.ROUTINES   WHERE ROUTINE_SCHEMA = 'company';`

**Questions**

- **Q3.13** With two people on the top salary, which Ssn did the function return? Is that "the" answer? How would you make the choice predictable (hint: a second column in ORDER BY)?
- **Q3.14** Another way to write the function is: find **MAX(Salary)** first, then **SELECT Ssn INTO v_ssn ... WHERE Salary = max_sal**. What would that version do when there is a tie? (Hint: how many rows can SELECT ... INTO put into one variable?)
- **Q3.15** In the ROUTINES result, compare **SQL_DATA_ACCESS** for your function and your procedure. Why are they different?

###### Exercise 4: Materialized view and UPDATE trigger (dept_avg_salary)

MySQL has no CREATE MATERIALIZED VIEW, so you build one from a real table filled by a query. Then you watch it go out of date, and write a trigger that keeps it correct.

###### Step 4.1: Create the materialized view (tutorial question 1)

Check first that John is back at his original salary (Step 2.4).

`SELECT Ssn, Fname, Salary FROM Employee WHERE Ssn = '123456789';      DROP TABLE IF EXISTS dept_avg_salary;      CREATE TABLE dept_avg_salary AS   SELECT d.Dnumber, d.Dname, AVG(e.Salary) AS avg_salary   FROM Department d   JOIN Employee e ON e.Dno = d.Dnumber   GROUP BY d.Dnumber, d.Dname;      ALTER TABLE dept_avg_salary ADD PRIMARY KEY (Dnumber);      SELECT * FROM dept_avg_salary ORDER BY Dnumber;   DESCRIBE dept_avg_salary;   SHOW FULL TABLES WHERE Tables_in_company LIKE 'dept%';`

**Questions**

- **Q4.1** How many rows did CREATE TABLE affect, compared with CREATE VIEW in Q1.6? In SHOW FULL TABLES, what is the **Table_type** of **dept_avg_salary** and of **dept_stats**? What is stored now that was not stored then?
- **Q4.2** Does the average for department 5 match your hand calculation in QS.4? How many decimal places does **avg_salary** have, and what type does DESCRIBE show?
- **Q4.3** **CREATE TABLE ... AS SELECT** copies no keys. Why add a primary key on **Dnumber**? (Think about the trigger you will write: which row will it update?)

###### Step 4.2: Watch it go stale (no trigger yet)

Give John a raise with your procedure from Exercise 2, then compare the stored average with the live one:

`CALL sp_update_salary('123456789', 5000);      SELECT m.Dnumber, m.Dname,   m.avg_salary AS stored_avg,   AVG(e.Salary) AS live_avg,   m.avg_salary = AVG(e.Salary) AS in_sync   FROM dept_avg_salary m   JOIN Employee e ON e.Dno = m.Dnumber   GROUP BY m.Dnumber, m.Dname, m.avg_salary   ORDER BY m.Dnumber;`

Keep this comparison query: it is your test for the rest of the exercise.

**Restore** (do not skip), then run the comparison query again:

`UPDATE Employee SET Salary = 30000 WHERE Ssn = '123456789';`

**Questions**

- **Q4.4** Predict **stored_avg** and **live_avg** for Research before running. Which rows show **in_sync = 0**?
- **Q4.5** Why did **dept_avg_salary** not change when Employee changed? Would **dept_stats** from Exercise 1 have the same problem? Why or why not?
- **Q4.6** Name two ways to bring **dept_avg_salary** up to date. Which one does the tutorial ask for?

###### Step 4.3: Create the trigger (tutorial question 2)

`DROP TRIGGER IF EXISTS trg_emp_salary_au;      DELIMITER $$   CREATE TRIGGER trg_emp_salary_au   AFTER UPDATE ON Employee   FOR EACH ROW   BEGIN   IF NOT (NEW.Salary <=> OLD.Salary) THEN   UPDATE dept_avg_salary   SET avg_salary = (SELECT AVG(Salary) FROM Employee WHERE Dno = NEW.Dno)   WHERE Dnumber = NEW.Dno;   END IF;   END $$   DELIMITER ;      SHOW TRIGGERS LIKE 'employee';`

**Questions**

- **Q4.7** What do **OLD.Salary** and **NEW.Salary** hold while this trigger runs for John's raise? Why is recomputing only the department in **NEW.Dno** enough? (Which sentence in the tutorial question makes that safe?)
- **Q4.8** What is the IF for? Give an UPDATE on Employee where it saves work. (**<=>** is the NULL-safe equals: when would plain **=** give the wrong answer?)
- **Q4.9** Why AFTER and not BEFORE? Write down your guess; Step 4.5 tests it.

![](images/57546804-week05_hint4_ex4_trigger_timing-1.png)

_Hint for Q4.9 and Q4.13: where triggers run inside an UPDATE_

Answer the question at the bottom of the picture for each blue box, then use Experiment A in Step 4.5 to check yourself.

###### Step 4.4: Verify the trigger (tutorial question 3)

`CALL sp_update_salary('123456789', 5000);   SELECT * FROM dept_avg_salary ORDER BY Dnumber;      UPDATE Employee SET Salary = Salary + 1000 WHERE Dno = 4;   -- now run the comparison query from Step 4.2 again`

**Questions**

- **Q4.10** Does every row show **in_sync = 1** now? You did not call anything to refresh the table. What did?
- **Q4.11** The second UPDATE changed how many Employee rows? How many times did the trigger run?
- **Q4.12** The Output panel shows "row(s) affected" for the CALL. Does that number include the row the trigger changed in **dept_avg_salary**?

###### Step 4.5: Experiments: the wrong timing, and a forbidden write

**Experiment A: BEFORE instead of AFTER.** Drop your trigger, create the same body as BEFORE UPDATE, and run the test twice.

`DROP TRIGGER trg_emp_salary_au;      DELIMITER $$   CREATE TRIGGER trg_emp_salary_bu   BEFORE UPDATE ON Employee   FOR EACH ROW   BEGIN   IF NOT (NEW.Salary <=> OLD.Salary) THEN   UPDATE dept_avg_salary   SET avg_salary = (SELECT AVG(Salary) FROM Employee WHERE Dno = NEW.Dno)   WHERE Dnumber = NEW.Dno;   END IF;   END $$   DELIMITER ;      CALL sp_update_salary('123456789', 5000);   -- run the comparison query   CALL sp_update_salary('123456789', 5000);   -- run the comparison query again      DROP TRIGGER trg_emp_salary_bu;`

**Experiment B: a trigger that writes to its own table.**

`DELIMITER $$   CREATE TRIGGER trg_emp_bad   AFTER UPDATE ON Employee   FOR EACH ROW   BEGIN   UPDATE Employee SET Address = 'changed' WHERE Ssn = NEW.Ssn;   END $$   DELIMITER ;      CALL sp_update_salary('123456789', 1000);   SELECT Ssn, Fname, Salary FROM Employee WHERE Ssn = '123456789';      DROP TRIGGER trg_emp_bad;`

**Restore and rebuild** (do not skip): put the salaries back, then run Step 4.1 (from **DROP TABLE** onwards) and Step 4.3 again.

`UPDATE Employee SET Salary = 30000 WHERE Ssn = '123456789';   UPDATE Employee SET Salary = Salary - 1000 WHERE Dno = 4;`

**Questions**

- **Q4.13** In Experiment A, compare **stored_avg** with **live_avg** after each call. The stored value matches which earlier moment? Explain using the order: trigger runs, row is written.
- **Q4.14** Which error did Experiment B give? Did John's salary change? What does that tell you about what happens to a statement when its trigger fails?

###### Step 4.6: Going further (no code given)

The tutorial says to assume Dno never changes. In real life it does.

- **Q4.15** List every kind of change to Employee that can make **dept_avg_salary** wrong. For each one, which trigger (timing and event) would you need, and which department(s) would it recompute? (Lecture slide "One trigger is not enough".)
- **Q4.16** Extend **trg_emp_salary_au** so it stays correct when an employee moves department. Test it inside **START TRANSACTION; ... ROLLBACK;** with **UPDATE Employee SET Dno = 4 WHERE Ssn = '453453453';** and the comparison query.

###### Exercise 5: Trigger enforcing the 40-hour rule (works_on)

This trigger is a gatekeeper: it checks every new project assignment and refuses the ones that would push an employee past 40 hours a week. Testing it properly means showing one insert that is refused and one that is accepted.

###### Step 5.1: Look at the hours before you write anything

`SELECT e.Fname, e.Ssn, SUM(w.Hours) AS total_hours, 40 - SUM(w.Hours) AS hours_left   FROM Employee e   JOIN Works_on w ON w.Essn = e.Ssn   GROUP BY e.Ssn, e.Fname   ORDER BY total_hours, e.Fname;`

**Questions**

- **Q5.1** Which employees have hours left, and how many?
- **Q5.2** If you tested your trigger only with employees who are already at 40, what could you not tell apart: a correct trigger, or one that refuses every insert?

###### Step 5.2: Create the trigger (tutorial question 1)

![](images/57546806-week05_hint5_ex5_decision_flow-1.png)

_Hint for Steps 5.2 and 5.3: one decision per inserted row_

Match each box to a line of the trigger below before you run it. Then use the test plan in Step 5.3 to fill in the ? marks.

`DROP TRIGGER IF EXISTS trg_workson_hours_bi;      DELIMITER $$   CREATE TRIGGER trg_workson_hours_bi   BEFORE INSERT ON Works_on   FOR EACH ROW   BEGIN   DECLARE v_total DECIMAL(5,1);      SELECT IFNULL(SUM(Hours), 0) INTO v_total   FROM Works_on   WHERE Essn = NEW.Essn;      IF v_total + NEW.Hours > 40 THEN   SIGNAL SQLSTATE '45000'   SET MESSAGE_TEXT = 'Total weekly hours cannot exceed 40';   END IF;   END $$   DELIMITER ;      SHOW TRIGGERS LIKE 'works_on';`

**Questions**

- **Q5.3** When the trigger runs, is the new row already in Works_on, and does **SUM(Hours)** include it? Use your answer to explain why the code adds **NEW.Hours**, and why OLD is not used anywhere.
- **Q5.4** The test is **> 40**, not **>= 40**: is an employee allowed to reach exactly 40 hours? What does **SIGNAL SQLSTATE '45000'** do to the INSERT that fired the trigger?
- **Q5.5** Why BEFORE INSERT and not AFTER INSERT? Think about what has already happened to the table when each one runs.

###### Step 5.3: Verify the trigger (tutorial question 2)

Copy this test plan into your notes. Fill in the two middle columns from Step 5.1 **before** running anything, then run the statements one at a time. After each one, run **SELECT COUNT(*) FROM Works_on;** and note the count (run it once before the first test too, so you have a starting count).

| # | Statement | Current total | Total if accepted | Your prediction | What happened | COUNT(*) after |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | INSERT INTO Works_on VALUES ('987654321', 10, 6.0); |  |  |  |  |  |
| 2 | INSERT INTO Works_on VALUES ('987654321', 10, 5.0); |  |  |  |  |  |
| 3 | INSERT INTO Works_on VALUES ('987654321', 1, 0.5); |  |  |  |  |  |
| 4 | INSERT INTO Works_on VALUES ('123456789', 3, 1.0); |  |  |  |  |  |
| 5 | INSERT INTO Works_on VALUES ('888665555', 1, 25.0); |  |  |  |  |  |
| 6 | INSERT INTO Works_on VALUES ('888665555', 1, 24.0); |  |  |  |  |  |

**Clean up** when the table is complete (removes the rows your tests added):

`DELETE FROM Works_on   WHERE (Essn = '987654321' AND Pno = 10) OR (Essn = '888665555' AND Pno = 1);   SELECT COUNT(*) FROM Works_on; -- back to your starting count?`

**Questions**

- **Q5.6** Which tests were refused, and with which error number and message? Which test checks the boundary (exactly 40), and why is that test important?
- **Q5.7** After a refused insert, did **COUNT(*)** go up? What does that prove?
- **Q5.8** Each test uses a project the employee is not already on. Why? What other error would you get otherwise?

###### Step 5.4: Experiments

**Experiment A: forget IFNULL.** Replace the trigger with a version that has no IFNULL, then add a brand-new employee who has no projects yet. Everything runs inside a transaction, so it is undone at the end.

`DROP TRIGGER IF EXISTS trg_workson_hours_bi;   DELIMITER $$   CREATE TRIGGER trg_workson_hours_bi   BEFORE INSERT ON Works_on   FOR EACH ROW   BEGIN   DECLARE v_total DECIMAL(5,1);   SELECT SUM(Hours) INTO v_total   FROM Works_on   WHERE Essn = NEW.Essn;   IF v_total + NEW.Hours > 40 THEN   SIGNAL SQLSTATE '45000'   SET MESSAGE_TEXT = 'Total weekly hours cannot exceed 40';   END IF;   END $$   DELIMITER ;      START TRANSACTION;   INSERT INTO Employee (Fname, Minit, Lname, Ssn, Bdate, Address, Sex, Salary, Super_ssn, Dno)   VALUES ('Tri', 'T', 'Dang', '222222222', '1982-07-19', '101 Main Street', 'M', 24000, '333445555', 5);   SELECT SUM(Hours) FROM Works_on WHERE Essn = '222222222';   INSERT INTO Works_on VALUES ('222222222', 1, 50.0);   SELECT * FROM Works_on WHERE Essn = '222222222';   ROLLBACK;`

Now run the Step 5.2 block again to put the correct trigger back, and repeat the transaction above.

**Experiment B: two rows in one statement.**

`INSERT INTO Works_on VALUES ('987654321', 10, 3.0), ('987654321', 1, 3.0);   SELECT * FROM Works_on WHERE Essn = '987654321';`

**Experiment C: change hours instead of adding a project.**

`START TRANSACTION;   UPDATE Works_on SET Hours = 60 WHERE Essn = '123456789' AND Pno = 1;   SELECT Essn, SUM(Hours) AS total_hours FROM Works_on WHERE Essn = '123456789' GROUP BY Essn;   ROLLBACK;`

**Questions**

- **Q5.9** Experiment A: what does **SUM(Hours)** return for Tri, and was the 50-hour row accepted without IFNULL? Explain using what **NULL + 50 > 40** evaluates to. With the correct trigger back, what happens to the same insert?
- **Q5.10** Experiment B: the first row on its own would pass the 40-hour rule. Was it stored? What does that tell you about a statement whose trigger fails on a later row? (Lecture slide "When a trigger fails".)
- **Q5.11** Experiment C: did the trigger stop the update? Why not? Which timing and event would close this gap?

###### Step 5.5: Challenge (optional)

Write **trg_workson_hours_bu**, a BEFORE UPDATE trigger on Works_on that enforces the same rule. Test it with Experiment C (inside a transaction).

- **Q5.12** In an UPDATE, the row being changed is already in the table with its old hours. If you sum all of the employee's rows and add **NEW.Hours**, you count that project twice. How will you leave the old version of the row out of your sum? (Hint: the row's key is **(Essn, Pno)**, and OLD gives you its old values.)

###### Wrap-up

###### Reflection questions

Answer these in your notes before the tutor's debrief. Use your results table as evidence.

1. In one sentence each, when would you use a view, a materialized view, a stored procedure, a function and a trigger? Use **dept_stats** and **dept_avg_salary** to explain the trade-off between "always current" and "fast to read".
2. Exercise 4 needed an AFTER trigger and Exercise 5 used a BEFORE trigger. Write a one-line rule for choosing between them.
3. Think about your group project. Name one view you would give the web application and one business rule worth enforcing with a trigger. Triggers run without anyone calling them: how would your team make sure developers know yours exists?

###### Error decoder

Keep this open while you work. It says what each error usually means; working out why it happened in your step is still your job.

| Error | Usually means |
| --- | --- |
| 1064 near '' | DELIMITER missing, or only part of the block was selected |
| 1140 | An aggregate such as COUNT without a matching GROUP BY |
| 1050 | CREATE VIEW for a name that already exists |
| 1304 | CREATE PROCEDURE or FUNCTION for a name that already exists |
| 1359 | CREATE TRIGGER for a name that already exists |
| 1288 | UPDATE through a view that is not updatable |
| 1175 | Safe Updates is on and the WHERE does not use a key column |
| 1318 | CALL with the wrong number of arguments |
| 1418 | A function without DETERMINISTIC, NO SQL or READS SQL DATA |
| 1305 | The routine does not exist (often: CALL used on a function) |
| 1172 | SELECT ... INTO found more than one row |
| 1442 | A trigger tried to change the table that fired it |
| 1362 | SET NEW.column inside an AFTER trigger |
| 1644 | Your own SIGNAL fired: read the message |
| 1062 | Duplicate value for a primary key |

###### Before you leave

Reload COMPANY (Step S1) before Week 6. Today's triggers would still fire next week and would change the results of the transaction and locking experiments.

###### Practice: write it yourself

The steps above gave you every line of code. These 10 tasks, two for each kind of object, ask you to write the code yourself on the same COMPANY data. Try each one without looking back; check the steps above only when you are stuck.

Before you start, reload COMPANY (Step S1) so the triggers from Exercises 4 and 5 do not interfere. Reload it again when you finish.

P1.1: Project staffing (view)

Create a view **project_staffing** that shows, for every project, its number, its name, the name of the department that controls it, how many employees work on it, and their total weekly hours. A project with nobody assigned must still appear, with 0 employees and 0 hours.

**Check:** run **SELECT * FROM project_staffing ORDER BY Pnumber;**, then write a query on the view that lists only the projects with more than 50 total hours, highest first.

- **Think:** Which join keeps a project with no workers, and what does **SUM** return for it unless you wrap it?

###### P1.2: A safe write window (view)

Create a view **research_staff** that shows the Ssn, first name, last name, salary and department number of department 5's employees only. It must be updatable, and it must refuse any change that would move an employee out of department 5.

**Check:** inside **START TRANSACTION; ... ROLLBACK;**, give Joyce (453453453) 1000 more through the view and confirm the change in Employee; then try to move her to department 4 through the view.

- **Think:** Which clause stops the move, and what error do you get? Why is this view updatable when **dept_stats** was not?

###### P2.1: Head count with a full refresh (materialized view)

Build **dept_headcount_mv** with an explicit CREATE TABLE (**Dnumber** as primary key, **Dname**, **num_employees**, **refreshed_at**) and fill it with INSERT ... SELECT, setting **refreshed_at** to **NOW()**. Then write a procedure **sp_refresh_dept_headcount()** that rebuilds the table from scratch.

**Check:** add Tri Dang to department 5 (the INSERT INTO Employee from Step 5.4) and confirm the table still shows the old count. CALL your procedure and confirm the new count and a later **refreshed_at**. Then delete Tri and refresh again.

- **Think:** Between the TRUNCATE and the INSERT inside your procedure, what does someone reading the table see? How could you avoid that?

###### P2.2: Incremental refresh with a trigger (materialized view)

Build **project_hours_mv** (**Pnumber** primary key, **Pname**, **total_hours**) from Project and Works_on, with 0 for a project that has no hours. Then write an AFTER INSERT trigger on Works_on that adds the new row's hours to the right project instead of rebuilding the whole table.

**Check:** insert James (888665555) on project 1 for 4 hours, then compare the stored total for project 1 with a live **SUM(Hours)** from Works_on. Delete that row and compare again.

- **Think:** Why is the stored total wrong after the DELETE, and which trigger would fix it?

###### P3.1: Department summary with OUT parameters (procedure)

Write a procedure **sp_dept_summary** that takes a department number (IN) and returns that department's number of employees and average salary, to 2 decimals, through two OUT parameters. It returns no result set of its own.

**Check:** run **CALL sp_dept_summary(5, @n, @avg);** then **SELECT @n, @avg;**. Repeat for department 4 and for department 99, which does not exist.

- **Think:** What do you get for department 99, and why? What happens if you pass a plain number such as 0 in place of **@n**?

###### P3.2: Move an employee safely (procedure)

Write **sp_move_employee(IN p_ssn CHAR(9), IN p_new_dno INT)** that moves an employee to another department. Before it updates anything, it must stop with **SIGNAL SQLSTATE '45000'** and a clear message if the department does not exist, or if the employee does not exist.

**Check:** move Joyce (453453453) to department 4 and confirm in Employee. Then try department 99, then an Ssn that does not exist such as '111111112'. Finally move Joyce back to department 5.

- **Think:** The foreign key on Employee.Dno already rejects department 99. What does your check add, and what would the UPDATE do for an unknown Ssn without the second check?

###### P4.1: Total weekly hours (function)

Write a function **fn_total_hours(p_ssn CHAR(9))** that returns an employee's total weekly hours across all projects as DECIMAL(5,1), and 0 (not NULL) for someone with no Works_on rows. Then use it to list every employee with their total, lowest first.

**Check:** run it for '888665555' (James) and for '000000000', who does not exist.

- **Think:** Which characteristic does your function need, and what happens without one? What would '000000000' return without IFNULL?

###### P4.2: Salary band (function)

Write a function **fn_salary_band(p_salary DECIMAL(5))** that returns 'High' for 40000 or more, 'Medium' for 30000 to 39999, and 'Low' below that. It must not read any table. Then use it to count the employees in each band.

**Check:** list every employee's salary and band, highest salary first, then run the count with GROUP BY on the band.

- **Think:** Which characteristics fit this function? Why does the order of your WHEN branches matter?

###### P5.1: No pay cuts (trigger)

Write a trigger **trg_emp_no_pay_cut** that refuses any UPDATE that lowers an employee's salary, with the message 'Salary cannot be reduced'. Raises, and changes to other columns, must still work.

**Check:** inside **START TRANSACTION; ... ROLLBACK;**, give John (123456789) a raise of 1000, try to set his salary to 25000, then run **UPDATE Employee SET Salary = Salary - 1000 WHERE Dno = 4;**. Drop the trigger when you are done, or the last test in P5.2 will fail.

- **Think:** BEFORE or AFTER, and why? The department 4 UPDATE targets 3 rows: how many of them keep the lower salary?

###### P5.2: Salary audit log (trigger)

Create a table **salary_audit** with **audit_id** (INT AUTO_INCREMENT primary key), **Ssn**, **old_salary**, **new_salary**, and **changed_at** (DATETIME, defaulting to the current time). Then write an AFTER UPDATE trigger on Employee that adds one row to it each time an employee's salary actually changes, and nothing when only other columns change.

**Check:** give department 4 a raise of 1000, change only John's address, and look at salary_audit. Then take the 1000 back from department 4 and count the rows again.

- **Think:** Why test **NOT (NEW.Salary <=> OLD.Salary)** rather than **NEW.Salary <> OLD.Salary**? Your trigger writes to a table while an UPDATE on Employee is running: why is there no Error 1442 this time?

###### When you finish

Reload COMPANY (Step S1). The script drops and re-creates the whole database, so every view, table, procedure, function and trigger you made here is removed, along with the changed data.
