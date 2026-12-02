# Database Applications

## Week 1 - Course Intro/Relational DB Review

### W1 - What's happening this week
#### Week 1

##### Course Intro/Relational DB Review

###### Overview

This week introduces the course and reviews fundamental database concepts and techniques.

###### Learning Outcomes

- Course Introduction
- Review fundamental database concepts and techniques

###### Topic Checklist

- Course Introduction
- Review fundamental database concepts and techniques

###### Learning Activities

| Section | Activity | Duration |
| --- | --- | --- |
| Pre-class preparation | Read lecture slides before coming to class. | 1 hour |
| Post-class activities | Complete the exercises if you have not done so. | 1 hour |

**In-class Materials**

### W1 - Learning Materials
###### Week 1 Learning Materials

  **Lecture Slides**

### 01_Introduction.pptx.pdf
[p.1]
###### Course Intro / Relational DB Review

###### ISYS2099 | ISYS3434 · Database Applications · Week 1

###### Tom Huynh School of Science, Engineering & Technology RMIT University Vietnam

![](images/57014049-p1.jpg)

[p.2]
###### Today's plan

###### 01 02 03 04

###### Course Overview Data Modeling & Relational Model & SQL Review ER Diagrams Normalization

| How the course runs, | Entities, relationships | Keys, mapping ER to | DDL, DML, joins, |
| --- | --- | --- | --- |
| assessments and how to | and reading the tutorial | tables, and 1NF → 2NF | grouping and four query |
| succeed | diagram | → 3NF | patterns |

≈ 15 min | ≈ 20 min | ≈ 30 min | ≈ 25 min

Then the tutorial (1.5 h): install MySQL, load the sample COMPANY database, write 12 SQL queries and normalize an Order table.

[p.3]
#### 01

###### —

###### Course Overview

###### Part 01

Why databases | Roadmap | Assessments | How to succeed

![](images/57014049-p3.jpg)

[p.4]
###### Meet your lecturer

###### Background

###### Bachelor of Computer Science

University of Melbourne

###### Master of Artificial Intelligence

University of New South Wales (UNSW)

###### Head of Web Development

###### Tom Huynh

Weboptimizers, Melbourne Course Coordinator & Lecturer

###### Director of Machine Learning

CoderSchool, Vietnam: data science bootcamps tom.huynh@rmit.edu.vn

###### Lecturer

Saigon South · Room 2.4.27 International University (VNU), now RMIT Vietnam

Email to book an appointment

###### Passionate about data science & machine learning

[p.5]
###### Databases sit behind every app you use

###### Banking Social media

Accounts, balances, transfers | Users, posts, likes

###### E-commerce Streaming

Products, carts, orders | Catalogue, watch history

###### Ride-hailing Database University (Canvas)

Drivers, trips, locations | Students, courses, grades

This course: make databases fast (indexing, optimisation, partitioning), programmable (procedures, triggers), reliable (transactions) and secure, in MySQL and MongoDB.

[p.6]
###### By the end of this course you will be able to…

CLO 1 | CLO 2 | CLO 3

###### Design Program Protect

| Apply advanced data analysis & | Create triggers, stored procedures | Apply techniques to store, access, |
| --- | --- | --- |
| modelling, physical design, integrity, | and functions to make a database | secure and recover data efficiently |
| security and transaction management | more usable |  |

CLO 4 | CLO 5 | CLO 6

###### Optimise Go NoSQL Build the interface

| Build an efficient database | Use MongoDB to store and retrieve | Develop a simple web-based |
| --- | --- | --- |
| application: storage management, | non-relational data | interface for a database |

indexing, query optimisation

[p.7]
###### Your 12-week journey

Relational databases · MySQL

###### 1 2 3 4 5 6

| Course intro & | Indexing | Query | Partitioning | Views, | Transactions & |
| --- | --- | --- | --- | --- | --- |
| relational review | optimisation | procedures, | concurrency |  |  |

functions, triggers

You are here | A1 Midterm · 25%

NoSQL · MongoDB, then security & review

###### 7 8 9 10 11 12

| Intro to NoSQL | Aggregations & | Optimising | Holidays: | Database security | Review |
| --- | --- | --- | --- | --- | --- |
| joins | MongoDB | self-study, compare |  |  |  |

a DBMS

A2 + A3 released | A2 + A3 due | A4 Final · 35%

A1 Midterm test 25% · A2 Project prototype 25% · A3 Project presentation 15% · A4 Final test 35%

[p.8]
###### How each week works

###### Before class In class · 3 h After class

- Read the slides (≈ 1 h) • 1.5 h lecture: concepts, • Finish the exercises (≈ 1 h)
- Note what is unclear demos, activities • Ask in the weekly discussion
  - 1.5 h tutorial: hands-on • From W6: work on the group

practice | project

in class every week | self-study outside | max reply time on the

###### 3 h (except Week 10) ≤ 66 h class, in total 48 h course forum

[p.9]
###### Assessment at a glance

###### A1 · Midterm test

###### 25% Week 6 · in class · individual · limited resource access

###### A2 · Group project prototype

###### 25% Released Week 7 · due Week 11 · groups of 5

###### 100%

60% individual 40% group

###### A3 · Group project presentation

###### 15% Released Week 7 · due Week 11 · groups of 5

###### A4 · Final test

###### 35% Week 12 · in class · individual · limited resource access

![](images/57014049-p9.jpg)

[p.10]
###### Assessment rules and academic integrity

Students at misconduct hearings

###### In-class tests Group project recent offerings of other courses

A1 Midterm · A4 Final | A2 Prototype · A3 Presentation

No AI tools | AI tools allowed…

…documented clearly & No collaboration explicitly

Example statement Limited resources only "We used ChatGPT to draft test data; we checked and edited all SQL ourselves." Screen recording + web camera Do your own work, cite others' ideas. Written work is checked by Turnitin.

[p.11]
###### How to succeed and where to get help

###### Habits that work Where to get help

###### Course Q&A forum replies within 48 h

Email your lecturer to book a meeting Be an active learner Ask questions Class is a discussion, not You will learn quicker this Student Academic Success advisors, tutors, workshops

just a lecture | way

###### Library databases, referencing help

Equitable Learning & Accessibility learning plans, adjustments

###### Don't memorise Challenge yourself Counselling (CAPS) confidential support

| Understand why a query | Try the (*) questions |
| --- | --- |
| works | Student Connect enrolment, timetables, ID cards |

[p.12]
#### 02

###### —

###### Data Modeling & ER Diagrams

###### Part 02

Building blocks | Attribute types | Relationships | Entity types | Tutorial diagram

![](images/57014049-p12.jpg)

[p.13]
###### From the real world to a running database

###### 1 Requirements 2 Conceptual 3 Logical 4 Physical

| What must we store, and | ER diagram: entities, | Relational schema: | SQL DDL + storage |
| --- | --- | --- | --- |
| for whom? | attributes, relationships | tables, keys, foreign keys | design: indexes, |
| (normalized) | partitions |  |  |
| Example | Example | Example | Example |

“A company tracks

```
CREATE TABLE …
```

employees, the departments | M | N | EMPLOYEE(ssn, name, dept)

```
CREATE INDEX …
```

they work in and the

```
WORKS(ssn, project, hours) PARTITION BY …
```

EMP | WORKS | PROJ

projects they work on.”

Today: review steps 2 and 3 | Weeks 2 to 4: make it fast

[p.14]
###### Three building blocks of an ER model

###### Entity

A real-world object or concept we store

StudentID | Name | CourseID | Title | data about

e.g. Student, Course, Book

###### Attribute

A property or characteristic of an entity

N | M | e.g. StudentID, Name, DateOfBirth

###### STUDENT ENROLS COURSE

###### Relationship

A logical association between entities e.g. a Student enrols in a Course

Score

Data modeling = defining data elements and their relationships to represent a real-world scenario. The ER (Entity-Relationship) model is our design tool.

[p.15]
Attribute types simple

key | derived | Type | Rule | Example

DateOfBirth Cannot be divided

StudentID | Age | Simple | DateOfBirth

further

Made of smaller

Composite | Name = First + Last

sub-parts

Computed from other | Age (from

Derived

attributes | DateOfBirth)

###### STUDENT Phone

Multivalued | Can hold several values Phone numbers

multivalued Uniquely identifies each

Key | StudentID

entity

Name | composite

Your turn · 2 min · answer in the chat List simple, composite, derived and

FirstName | LastName | multivalued attributes of an RMIT student.

[p.16]
###### Relationship cardinality: 1:1, 1:N, M:N

###### 1 : 1 One-to-one 1 : N One-to-many M : N Many-to-many

EMPLOYEE | DEPARTMENT | DEPARTMENT | EMPLOYEE | EMPLOYEE | PROJECT

| 1 | 1 | 1 | N | M | N |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| EMPLOYEE | MANAGES | DEPARTMENT | DEPARTMENT | EMPLOYS | EMPLOYEE | EMPLOYEE | WORKS ON | PROJECT |

| An employee manages at most one | A department employs many employees; An employee works on many projects; a |  |
| --- | --- | --- |
| department; a department has exactly | each employee works for one | project has many employees. |
| one manager. | department. |  |

[p.17]
###### Degree and participation

Degree: how many entity types take part Participation: must every entity take part?

Binary

| EMPLOYEE | WORKS ON | PROJECT |
| --- | --- | --- |
| 1 | 1 |  |
| EMPLOYEE | MANAGES | DEPARTMENT |

Unary (recursive) supervisor 1

| Partial · single line | Total · double line |
| --- | --- |
| EMPLOYEE | SUPERVISES |
| Most employees manage | Every department has a |
| nothing | manager |

supervisee N

Your turn · 3 min Sketch a shopping-cart app (Customer, Cart, Product, Order…). In the chat: which relationships are 1:1, 1:N or M:N? Which participations are total?

[p.18]
###### Entity types: regular, weak, associative

###### Regular (strong) Weak Associative

| EMPLOYEE | EMPLOYEE |
| --- | --- |
| ssn | name |

1

DEPENDENT OF | WORKS ON | hours

EMPLOYEE N

DEPENDENT | name | PROJECT

| Has its own key (ssn) and exists | No key of its own: identified by its | Represents an M:N relationship as an |
| --- | --- | --- |
| independently of other entities. | owner's key + a partial key (ssn + | entity, so it can carry its own attributes |
| name). A dependent only exists for an | (hours worked). |  |

employee.

[p.19]
###### ER notation cheat sheet

###### Chen notation: used in the tutorial diagram Crow's foot: common in tools

Optional one

E | Entity | phones | Multivalued attribute | 0..1

Mandatory one

W | Weak entity | age | Derived attribute | 1..1

Optional many

attr | Attribute | R | Relationship | 0..N

Mandatory many

id | Key attribute | R | Identifying relationship | 1..N

| Total vs partial | Symbol next to the entity = maximum; inner symbol |
| --- | --- |
| name | Partial key (weak entity) |
| participation | = minimum. |

[p.20]
###### Decode the tutorial's Chen ER diagram

DEPENDENT: weak entity

1 | double box; key = employee ssn + partial key name

1 Works: M:N relationship

| 2 | has its own attributes (start_date, hours) → own table |  |
| --- | --- | --- |
| 2 | 7 | Supervision: recursive 1:N |
| 3 | one supervisor, many supervisees |  |

Employed: 1:N

| 4 | each employee works in one department |
| --- | --- |
| 4 | locations: multivalued |
| 5 | double ellipse → separate table |

number_of_employees: derived

| 6 | dashed ellipse → compute with COUNT, don't store |  |
| --- | --- | --- |
| 8 | Double lines: total participation |  |
| 5 | 7 | e.g. every project is assigned to a department |

name: composite

6 | 8 | first_name, middle_initial, last_name

3

[p.21]
#### 03

###### —

###### Relational Model & Normalization

###### Part 03

Relations & keys | ER → tables | Anomalies | 1NF · 2NF · 3NF | Trade-offs

![](images/57014049-p21.jpg)

[p.22]
###### Anatomy of a relation

A relational database stores data in relations (tables) made of rows and columns.

Relation

| 1 | a table with a unique name |  |
| --- | --- | --- |
| STUDENT | 1 | 2 |

Attribute

StudentID | Name | DateOfBirth | ProgramCode | 2

a column, i.e. a property of the entity

S001 | An Nguyen | 2005-03-14 | IT

Tuple

3 | S002 | Binh Tran | 2004-11-02 | IT | 3 | a row, i.e. one record

| S003 | Chi Le | 2005-07-21 | SE | Domain |
| --- | --- | --- | --- | --- |
| 4 | the set of valid values, e.g. DateOfBirth ∈ |  |  |  |
| 4 | valid dates |  |  |  |

| Schema: the structure (design time) | Instance: the actual rows at one moment |
| --- | --- |
| STUDENT(StudentID, Name, DateOfBirth, ProgramCode) | changes with every INSERT, UPDATE, DELETE |

[p.23]
###### Keys: how rows are identified and linked

| PK | CK | FK | PK |  |
| --- | --- | --- | --- | --- |
| StudentID | Email | Name | ProgramCode | ProgramCode ProgramName |

references

| S001 | an.nguyen@rmit.edu.vn An Nguyen | IT | IT | Information Technology |  |
| --- | --- | --- | --- | --- | --- |
| S002 | binh.tran@rmit.edu.vn | Binh Tran | IT | SE | Software Engineering |
| S003 | chi.le@rmit.edu.vn | Chi Le | SE | PROGRAM |  |

STUDENT

###### CK Candidate key PK Primary key FK Foreign key

| Any minimal set of attributes that | The candidate key we choose as the | References another table's primary |
| --- | --- | --- |
| uniquely identifies a row. A table can | main identifier. Unique and never | key. Links tables and enforces |
| have several: StudentID, Email. | NULL. | referential integrity. |

[p.24]
###### ER → relational: six mapping rules

###### 1 Regular entity E 2 Weak entity W 3 1:1 or 1:N 1:N

| Create a table with its attributes. The | Table with its attributes + an FK to | No new table: add an FK on the |
| --- | --- | --- |
| key becomes the primary key. | the owner. PK = (owner key, partial | "many" side (for 1:1, on the |
| key). | total-participation side). |  |

###### 4 M:N 5 Multivalued 6 Derived

| M:N | phones | age |
| --- | --- | --- |
| relationship | attribute | attribute |
| New table with FKs to both entities | New table: (entity key, value); both | Usually not stored. Compute it in a |
| (together the PK) + the relationship's | columns form the PK. | query when needed. |

attributes.

[p.25]
###### Mapping in action: Works and Employed

M:N → new table

| EMPLOYEE | WORKS | PROJECT |
| --- | --- | --- |
| ssn | ssn | name |
| M | N |  |
| first_name | project_name | budget |
| EMPLOYEE | Works | PROJECT |
| … | start_date | location |

hours

hours | start_date

| 1:N → foreign key on the N side | EMPLOYEE | DEPARTMENT |  |
| --- | --- | --- | --- |
| ssn | name |  |  |
| N | 1 | first_name | manager_ssn |
| EMPLOYEE | Employed | DEPARTMENT |  |
| … | … |  |  |

dept_name

start_date | dept_start_date

[p.26]
###### Your turn: map the tutorial ER diagram

###### On your own · 6 min apply the six rules in order

1 | One table per strong entity EMPLOYEE, DEPARTMENT,

PROJECT

| 2 | Weak entity → table with the owner's key DEPENDENT |
| --- | --- |
| 3 | 1:1 and 1:N → foreign keys Manages, Employed, Assigned to, |

Supervision

| 4 | M:N → new table Works |
| --- | --- |
| 5 | Multivalued → new table locations |
| 6 | Derived → don't store number_of_employees |

Post in the chat: how many tables? What is each primary key?

[p.27]
###### One possible mapping of the COMPANY diagram

| EMPLOYEE | DEPARTMENT | PROJECT |
| --- | --- | --- |
| ssn | name | name |
| first_name | manager_ssn → EMPLOYEE | budget |
| middle_initial | manager_start_date | location |
| last_name | dept_name → DEPARTMENT |  |
| birth_date | DEPT_LOCATION |  |
| sex | WORKS |  |

dept_name → DEPARTMENT

| status | location | ssn → EMPLOYEE |
| --- | --- | --- |
| salary | project_name → PROJECT |  |
| address | DEPENDENT | start_date |
| supervisor_ssn → EMPLOYEE | ssn | hours |

→ EMPLOYEE

| dept_name → DEPARTMENT | name |
| --- | --- |
| dept_start_date | sex |

PK bold + underlined

birth_date | FK red, → referenced table

The Sample DB script uses its own names

relationship | number_of_employees is derived → not

and keys: compare on the next slide. stored

[p.28]
###### Check your mapping against the real Sample DB

| EMPLOYEE | DEPARTMENT | PROJECT |
| --- | --- | --- |
| Ssn | Dnumber | Pnumber |
| Fname | Dname UNIQUE | Pname UNIQUE |
| Minit | Mgr_ssn → EMPLOYEE | Plocation |
| Lname | Mgr_start_date | Dnum → DEPARTMENT |

Bdate

| Address | DEPT_LOCATIONS | WORKS_ON |
| --- | --- | --- |
| Sex | Dnumber → DEPARTMENT | Essn → EMPLOYEE |
| Salary | Dlocation | Pno → PROJECT |
| Super_ssn → EMPLOYEE | Hours |  |
| Dno → DEPARTMENT | DEPENDENT |  |

Essn → EMPLOYEE

| Same 6 tables as our mapping | Dependent_name | PK bold + underlined |
| --- | --- | --- |
| Not in the script: status, budget, | FK red, → referenced table |  |

Sex

| start_date of Works and Employed | ■ amber: a number key (or an FK to one) |  |
| --- | --- | --- |
| Query with these names: SHOW | Bdate | where we used a name |
| TABLES; DESCRIBE employee; | Relationship |  |

[p.29]
###### Extra practice: map the bank ER diagram

###### Self-study Map this diagram into a relational schema.

CUST-ADDRESS, EMP-ADDRESS are composite → flatten into simple columns

EMP-EXP is derived → don't store it

PAYMENT is weak: identified through LOAN PAYMENT

WORKS-FOR is recursive (Manager / Worker)

Cardinalities aren't shown, so write down your assumptions first

Image source: oreilly.com/library/view/database-systems-concepts/9788177585674

[p.30]
#### 04

###### —

###### Normalization

![](images/57014049-p30.jpg)

[p.31]
###### Why normalize? Spot the anomalies

Normalization organizes data to minimize redundancy and protect data integrity.

StudentID StudentName Prog ProgramName | CourseID | CourseName | Score

Why two key columns?

S001 | An Nguyen | IT | Information Technology ISYS2099 | Database Applications 75 | One row = one student in one

course.

S001 | An Nguyen | IT | Information Technology COSC2469 Algorithms & Analysis 68

StudentID repeats (S001).

S002 | Binh Tran | IT | Information Technology ISYS2099 | Database Applications 82 | CourseID repeats (ISYS2099).

Only the pair is unique.

S003 | Chi Le | SE | Software Engineering | ISYS2099 | Database Applications 90

- same fact stored again and again = redundancy · Prog = ProgramCode

###### Insertion anomaly Update anomaly Deletion anomaly

| Can't add a new course (e.g. | Rename "Database Applications" → | Delete S003's only enrolment → we |
| --- | --- | --- |
| ISYS3434) until a student enrols: | update every row. Miss one = | also lose that SE = Software |
| StudentID is part of the key, so it can't | inconsistent data. | Engineering. |

be NULL.

[p.32]
###### What is normalization? 1NF, 2NF, 3NF

Normalization = splitting a table into smaller tables so that each fact is stored once.

Why: a fact stored once can't repeat or contradict itself, so the three anomalies go away.

###### 1NF One value per cell 2NF The whole key 3NF Nothing but the key

| Rule: every cell holds one value. No | Rule: 1NF + every non-key attribute | Rule: 2NF + non-key attributes don't |
| --- | --- | --- |
| lists or repeating groups. | depends on the whole key. | depend on each other. |
| Why: a value hidden in a list can't be | Why: facts that need only part of the | Why: facts about something else |
| searched, counted or checked. | key repeat in every row. | repeat in many rows. |
| Example: a student's list of courses | Example: StudentName needs only | Example: ProgramName depends |
| becomes one row per course. | StudentID, so it moves to STUDENT. | on ProgramCode, so it moves to |

PROGRAM.

Next: functional dependencies, the tool for checking what each attribute depends on.

[p.33]
###### Functional dependencies

###### X → Y "X determines Y": if two rows agree on X, they must agree on Y. e.g. CourseID → CourseName

partial | partial

StudentName | ProgramCode | ProgramName | StudentID | CourseID | CourseName | Score

transitive | full

###### Full dependency Partial dependency Transitive dependency

| on the whole key: (StudentID, | on part of a composite key ✘ violates | on a non-key attribute ✘ violates 3NF |
| --- | --- | --- |
| CourseID) → Score ✔ | 2NF |  |

[p.34]
###### Step 1 → 1NF: make every value atomic

| StudentID StudentName Prog ProgramName | Courses (CourseID · CourseName · Score) |  |  |
| --- | --- | --- | --- |
| Before · UNF | ISYS2099 · Database Applications · 75 |  |  |
| S001 | An Nguyen | IT | Information Technology |

COSC2469 · Algorithms & Analysis · 68

| S002 | Binh Tran | IT | Information Technology ISYS2099 · Database Applications · 82 |  |
| --- | --- | --- | --- | --- |
| S003 | Chi Le | SE | Software Engineering | ISYS2099 · Database Applications · 90 |

###### Split the list: one row per student per course

| StudentID StudentName Prog ProgramName | CourseID | CourseName | Score |  |  |
| --- | --- | --- | --- | --- | --- |
| S001 | An Nguyen | IT | Information Technology ISYS2099 | Database Applications | 75 |

After · 1NF

| S001 | An Nguyen | IT | Information Technology COSC2469 Algorithms & Analysis | 68 |  |  |
| --- | --- | --- | --- | --- | --- | --- |
| S002 | Binh Tran | IT | Information Technology ISYS2099 | Database Applications | 82 |  |
| S003 | Chi Le | SE | Software Engineering | ISYS2099 | Database Applications | 90 |

1NF rule: every cell holds one atomic value: no lists, no repeating groups. New key: (StudentID, CourseID)

[p.35]
###### Step 2 → 2NF: remove partial dependencies

StudentID | CourseID | StudentName | ProgramCode | ProgramName | CourseName | Score

StudentName, ProgramCode, ProgramName depend only on StudentID; CourseName only on CourseID → split by determinant

| STUDENT | COURSE | ENROLLMENT |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| StudentID StudentName Prog ProgramName | CourseID | CourseName | StudentID CourseID | Score |  |  |  |  |
| S001 | An Nguyen | IT | Information Technology | ISYS2099 | Database Applications | S001 | ISYS2099 | 75 |
| S002 | Binh Tran | IT | Information Technology | COSC2469 Algorithms & Analysis | S001 | COSC2469 68 |  |  |
| S003 | Chi Le | SE | Software Engineering | S002 | ISYS2099 | 82 |  |  |
| S003 | ISYS2099 | 90 |  |  |  |  |  |  |

| 2NF = 1NF + every non-key attribute depends on the whole key. (Only a | Still repeated: "Information Technology" |
| --- | --- |
| composite key can break it.) | → 3NF |

[p.36]
###### Step 3 → 3NF: remove transitive dependencies

ProgramName depends on the key only through

StudentID | ProgramCode | ProgramName

ProgramCode

| STUDENT (2NF) | STUDENT | PROGRAM |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| StudentID StudentName Prog ProgramName | StudentID StudentName Prog | Prog | ProgramName |  |  |  |  |  |
| S001 | An Nguyen | IT | Information Technology | S001 | An Nguyen | IT | IT | Information Technology |
| S002 | Binh Tran | IT | Information Technology | S002 | Binh Tran | IT | SE | Software Engineering |
| S003 | Chi Le | SE | Software Engineering | S003 | Chi Le | SE |  |  |

Prog (ProgramCode) in STUDENT is now a foreign key → PROGRAM

Final 3NF schema: 4 tables

| STUDENT(StudentID, StudentName, ProgramCode) | PROGRAM(ProgramCode, ProgramName) |
| --- | --- |
| COURSE(CourseID, CourseName) | ENROLLMENT(StudentID, CourseID, Score) |

3NF = 2NF + no transitive dependencies: non-key attributes depend on nothing but the key.

[p.37]
###### The normalization staircase

###### Every non-key attribute must depend on the key, the whole key, and nothing but the

"nothing but the key" key.

After William Kent (1983)

###### 3NF

"the whole key" No transitive dependencies

###### 2NF

"the key" No partial dependencies

###### 1NF

Atomic values, one fact per row

###### UNF

Lists and repeating groups in cells

[p.38]
###### Tutorial bridge: Exercise 2, normalize Order

```
Order (OrderID, CustomerID, CustomerName, CustomerPhone, Products, OrderDate)
```

One customer per order · many products per order · each product has a ProductID and a ProductName

###### 1NF Ask yourself 2NF Ask yourself 3NF Ask yourself

- Which attribute is not atomic? • Which attributes depend on • Which attributes describe the
- Give each product its own row. OrderID alone? customer, not the order?
- What is the new primary key? • Which depend on ProductID • CustomerID → … ?

alone? | • Which foreign keys link the tables?

  - Move each group to its own table.

Self-check: each final table should describe exactly one thing: a customer, an order, a product, or a line on an order.

[p.39]
###### Normalize or denormalize? It's a trade-off

###### Normalize when… Denormalize when…

- Data consistency is critical • The system is read-heavy
- You need to eliminate redundancy • Query speed matters more than update speed
- The system has frequent inserts and updates • Reports and analytics need fewer joins
- Integrity and a clear logical design matter • Datasets are small and redundancy is cheap
- You are in the initial design phase • Tables are rarely updated

Normalized: fewer anomalies, more JOINs · Denormalized: faster reads, copies to sync · Weeks 2 to 4: make it fast

[p.40]
#### 04

###### —

###### SQL Review

###### Part 04

Command families | DDL & DML | SELECT pipeline | Joins | Query patterns

![](images/57014049-p40.jpg)

[p.41]
###### SQL in one picture: four command families

###### DDL DML DCL TCL

Data Definition | Data Manipulation | Data Control | Transaction Control

###### Define structure Work with data Control access Group changes safely

```
CREATE · ALTER · DROP SELECT · INSERT · GRANT · REVOKE COMMIT · ROLLBACK
                            UPDATE · DELETE
```

→ Week 11 | → Week 6

###### Syntax basics Common data types

- Statements end with ; INT 42 DECIMAL(p,s) 1234.50
- Keywords are case-insensitive; UPPERCASE by

convention | VARCHAR(n) | 'IT' | BOOLEAN | TRUE

- Text values in single quotes: 'An Nguyen'

```
DATE '2026-10-20'
```

[p.42]
###### CREATE TABLE: turning the schema into SQL

```
                                                                 PRIMARY KEY
CREATE TABLE Program ( 1
```

unique + never NULL: the row's identity

```
ProgramCode VARCHAR(10) PRIMARY KEY, 1
ProgramName VARCHAR(100) NOT NULL 2
                                                               NOT NULL
```

); | 2 | a value is required

```
CREATE TABLE Student (
  StudentID VARCHAR(10) PRIMARY KEY, UNIQUE
```

3 | no duplicates; with NOT NULL it's a

```
Name VARCHAR(100) NOT NULL,
```

candidate key

```
Email VARCHAR(100) UNIQUE, 3
ProgramCode VARCHAR(10), FOREIGN KEY … REFERENCES
```

| 4 | value must exist in Program (referential |  |
| --- | --- | --- |
| FOREIGN KEY (ProgramCode) | 4 | integrity) |

```
    REFERENCES Program(ProgramCode)
);
```

Create parent tables first (Program before Student). A foreign key can only reference a table that already exists.

[p.43]
###### Change the structure vs change the data

###### Change the structure DDL Change the data DML

Insert rows Add a column

```
                                                         INSERT INTO Student (StudentID, Name)
ALTER TABLE Student ADD Phone VARCHAR(20);
                                                         VALUES ('S004', 'Dung Pham');
```

Drop a column | Insert the result of a query

```
ALTER TABLE Student DROP COLUMN Phone; INSERT INTO Student (StudentID, Name)
                                                         SELECT ApplicantID, Name FROM Applicant;
```

Change a column | Update

```
ALTER TABLE Student MODIFY Name VARCHAR(150); UPDATE Student SET Name = 'Bob'
                                                         WHERE StudentID = 'S001';
```

Delete

```
DELETE FROM Student WHERE StudentID = 'S003';
```

UPDATE or DELETE without WHERE changes every row. Run the matching SELECT … WHERE first.

[p.44]
###### How MySQL reads a SELECT: the logical order

```
SELECT CourseID, AVG(Score) AS avg_score 5 1
```

FROM / JOIN pick and combine tables

```
FROM Enrollment 1
```

WHERE | Score IS NOT NULL | 2 | 2 | WHERE filter rows

```
GROUP BY CourseID 3
```

3 | GROUP BY form groups

```
HAVING COUNT(*) >= 10 4
ORDER BY avg_score DESC 6
```

4 | HAVING filter groups

```
LIMIT 3; 7
```

5 | SELECT compute output columns

Why it matters WHERE runs before GROUP BY and SELECT, so COUNT(*) and the alias avg_score don't exist yet. Filter groups with

HAVING. | 6 | ORDER BY sort

7 | LIMIT keep the first n rows

Week 3 preview the optimizer may run steps in another physical order, but the result must match this logical order.

[p.45]
###### Filter, sort and limit

###### Filter rows WHERE Sort & limit ORDER BY · LIMIT

```
SELECT StudentID, Name FROM Student;
SELECT * FROM Student SELECT * FROM Result ORDER BY Score DESC;
WHERE ProgramCode = 'IT'; SELECT * FROM Student
SELECT StudentID AS Code, ORDER BY ProgramCode ASC, Name ASC;
      Name AS `Friendly Name` SELECT * FROM Student ORDER BY StudentID
FROM Student; LIMIT 5 OFFSET 10; -- skip 10, return 5
= != < <= > >= AND OR NOT
BETWEEN IN LIKE IS NULL IS NOT NULL
                                                                  OFFSET 10 LIMIT 5
```

skipped | returned

| NULL = unknown. Write IS NULL, never = NULL (it is never | Pagination: page p, n rows per page |
| --- | --- |
| true). | LIMIT n OFFSET (p-1)*n |

[p.46]
###### GROUP BY and HAVING, step by step

```
1 Rows 2 WHERE Score >= 50 3 GROUP BY StudentID 4 HAVING COUNT(*) >= 2
```

| StudentID | Score | StudentID | Score | StudentID | completed |  |
| --- | --- | --- | --- | --- | --- | --- |
| S001 | 75 · 68 | 2 |  |  |  |  |
| S001 | 75 | S001 | 75 | S001 | 2 |  |
| S001 | 68 | S001 | 68 |  |  |  |
| S003 | 2 |  |  |  |  |  |
| S001 | 45 | S001 | 45 |  |  |  |
| S002 | 82 | 1 |  |  |  |  |
| S002 | 82 | S002 | 82 | S002 (1) removed |  |  |
| S003 | 90 | S003 | 90 |  |  |  |
| S003 | 71 | S003 | 71 | S003 | 90 · 71 | 2 |
| S004 | 40 | S004 | 40 |  |  |  |

```
                                                                   COUNT(*) per group
SELECT StudentID, COUNT(*) AS completed
FROM Enrollment COUNT · SUM · AVG · MIN · MAX
```

WHERE Score >= 50 | -- filters rows | Every SELECT column must be in GROUP BY or

inside an aggregate.

```
GROUP BY StudentID
HAVING COUNT(*) >= 2; -- filters groups
```

[p.47]
###### JOINs: which rows survive?

```
INNER JOIN LEFT JOIN RIGHT JOIN FULL JOIN
```

| Only rows that match in both | All rows of A + matches from | All rows of B + matches | All rows of both tables (not |
| --- | --- | --- | --- |
| tables | B (NULL if none) | from A (NULL if none) | built into MySQL) |

```
SELECT s.Name AS Student, p.ProgramName
```

FROM Student s | MySQL has no FULL OUTER JOIN

Emulate it:

```
LEFT JOIN Program p
                                                                          A LEFT JOIN B
  ON s.ProgramCode = p.ProgramCode; UNION
-- students with no program still appear A RIGHT JOIN B
```

[p.48]
###### Self-join: a table joined to itself

| Employee e (as employee) | Employee s (as supervisor) | Result |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
| EmpID | Name | SupervisorID | EmpID | Name | SupervisorID | employee | supervisor |
| E1 | Hoa | NULL | E1 | Hoa | NULL | Minh | Hoa |
| E2 | Minh | E1 | E2 | Minh | E1 | Lan | Hoa |
| E3 | Lan | E1 | E3 | Lan | E1 | Quang | Minh |
| E4 | Quang | E2 | E4 | Quang | E2 |  |  |

same table, two aliases

```
SELECT e.Name AS employee, s.Name AS supervisor
```

Hoa has no supervisor

| FROM Employee e | → dropped by JOIN; use LEFT |
| --- | --- |
| JOIN Employee s ON e.SupervisorID = s.EmpID; | JOIN to keep her |

Tutorial Q2, Q9 and Q10 pair each employee with their supervisor: a self-join. In the Sample DB: EMPLOYEE.Super_ssn → EMPLOYEE.Ssn.

[p.49]
###### Subqueries: a query inside a query

###### Scalar Row Table

one row | many rows

one value

compare a tuple: (a, b) = | use with IN, EXISTS, or in

compare with =, <, >

(…) | FROM

Table subquery with IN | Row subquery · same department and salary as Minh

```
SELECT Name FROM Student SELECT Name, Salary FROM Employee
WHERE StudentID IN ( WHERE (Dno, Salary) = (
  SELECT StudentID FROM Enrollment SELECT Dno, Salary FROM Employee
  WHERE CourseID = 'ISYS2099' WHERE Name = 'Minh'
); );
```

Correlated subquery: the inner query uses a column of the outer row, so it is evaluated per outer row. The next three patterns rely on it.

[p.50]
#### 04

###### —

###### Challenging Patterns

![](images/57014049-p50.jpg)

[p.51]
###### Pattern 1: "not in any" (the anti-join)

###### Pattern 1 · "not in any" Which students are not enrolled in any course? Tutorial Q3, Q5

Option A · NOT EXISTS | Option B · LEFT JOIN … IS NULL

```
SELECT s.Name SELECT s.Name
FROM Student s FROM Student s
WHERE NOT EXISTS ( LEFT JOIN Enrollment e
  SELECT 1 FROM Enrollment e ON e.StudentID = s.StudentID
```

WHERE e.StudentID IS NULL; | A = Student

```
WHERE e.StudentID = s.StudentID
```

B = Enrollment

```
);
```

NOT IN trap: if the subquery returns any NULL, x NOT IN (…) is never true, so you silently get zero rows. Prefer NOT EXISTS.

[p.52]
###### Pattern 2: "for all" (relational division)

###### Pattern 2 · "for all" Which students have taken ALL core courses? Tutorial Q6, Q12 (*)

Core | DB | ALG | PRG

Read it as: there is no core course that the student has not taken.

An | DB | ALG | PRG | WEB

```
SELECT s.Name
```

Binh | DB | ALG | PRG | FROM Student s

```
WHERE NOT EXISTS (
```

Alternative · count them

```
                                                SELECT * FROM Course c
SELECT e.StudentID WHERE c.IsCore = TRUE
FROM Enrollment e AND NOT EXISTS (
JOIN Course c ON c.CourseID = e.CourseID SELECT * FROM Enrollment e
WHERE c.IsCore = TRUE WHERE e.StudentID = s.StudentID
GROUP BY e.StudentID
                                                      AND e.CourseID = c.CourseID));
HAVING COUNT(*) = (SELECT COUNT(*)
  FROM Course WHERE IsCore = TRUE);
```

[p.53]
###### Pattern 3: "the top one per group"

###### Pattern 3 · top per group Who scored highest in each course? Tutorial Q7 (*)

ISYS2099 group | SELECT e.CourseID, e.StudentID, e.Score

```
FROM Enrollment e
```

S001 | 75

```
WHERE e.Score = (
```

S002 | 82 | SELECT MAX(e2.Score)

```
FROM Enrollment e2
```

S003 | 90

```
  WHERE e2.CourseID = e.CourseID
);
```

COSC2469 group

| S001 | 68 |  |
| --- | --- | --- |
| S005 | 77 | For each outer row, the inner query finds the top score of that row's |

course. Ties → all winners are returned.

MySQL 8+ alternative: RANK() OVER (PARTITION BY CourseID ORDER BY

```
Score DESC)
```

[p.54]
###### Pattern 4: "keep the zeros"

###### Pattern 4 · "include zero" Count each student's courses, including zero Tutorial Q10, Q11 (*)

✘ Wrong · COUNT(*) | ✔ Right · COUNT(e.CourseID)

```
SELECT s.StudentID, SELECT s.StudentID,
  COUNT(*) AS courses COUNT(e.CourseID) AS courses
FROM Student s FROM Student s
LEFT JOIN Enrollment e LEFT JOIN Enrollment e
```

ON e.StudentID = s.StudentID | A = Student

```
ON e.StudentID = s.StudentID
```

B = Enrollment

```
GROUP BY s.StudentID; -- gives 1 GROUP BY s.StudentID; -- gives 0
```

Two more traps: with a LEFT JOIN, SUM of the missing rows is NULL, not 0, so write COALESCE(SUM(w.Hours), 0). And filter the right-hand table in ON, not WHERE, or the zero rows vanish again.

[p.55]
###### Quick check: type 1, 2 or 3 in the chat

###### Q1 Q2 Q3

R(StudentID, CourseID, Departments with more than 5 EMPLOYEE M:N PROJECT, with CourseName, Score), key employees: where does attribute hours. How many tables (StudentID, CourseID). Which COUNT(*) > 5 go? after mapping?

normal form does it break first?

###### 1 1NF 1 HAVING 1 2

###### 2 2NF 2 WHERE 2 4

###### 3 3NF 3 ORDER BY 3 3

[p.56]
###### Tutorial toolkit: which tool for which question?

| Q | What it asks | Tools to reach for |
| --- | --- | --- |
| 1 | Research employees working ≥ 10 h/week on some project | JOIN 3 tables + WHERE |
| 2 | Employees supervised by managers from Research | Self-join or nested IN |
| 3 | Department managers not working on any project | Anti-join · NOT EXISTS (pattern 1) |
| 4 | Each project with total weekly hours | JOIN + GROUP BY + SUM |
| 5 | Employees not on any project in Houston | Anti-join with a condition inside (pattern 1) |
| 6 * | Employees on ALL projects in Houston | Division · double NOT EXISTS or COUNT (pattern 2) |
| 7 * | Highest-paid employee(s) in each department | Top per group · correlated subquery (pattern 3) |
| 8 | Departments with at least 3 employees | GROUP BY + HAVING COUNT(*) |
| 9 | Employees older than their direct supervisor | Self-join + compare birth dates |
| 10 * | Employees on more projects than their direct supervisor | Self-join + counts that keep zeros (pattern 4) |
| 11 * | Per department: weekly hours on other departments' projects | LEFT JOIN + COALESCE(SUM, 0) (pattern 4) |
| 12 * | Employees on every project their own department controls | Division, NOT EXISTS version (pattern 2) |
| Ex 2 | Normalize Order to 1NF, 2NF, 3NF | The three-step recipe from Part 03 |

* = challenge question · patterns 1 to 4 are on the previous slides

[p.57]
###### Tutorial this week: get set up

###### 1 2 3 4

###### Install MySQL Load the sample DB Study the diagram Solve

| Windows or macOS · | Run company.sql: 6 tables | Use the Sample DB | Exercise 1: 12 SQL queries |
| --- | --- | --- | --- |
| Canvas guide, 30–45 min | + data | diagram: real tables, keys | · Exercise 2: normalize |
| and column names | Order |  |  |

###### First commands to run Work smart

| SHOW TABLES; | -- what's here? | • Build queries in steps: FROM/JOIN → check rows → |
| --- | --- | --- |
| DESCRIBE `<table>`; | -- columns & keys | WHERE → GROUP BY |
| SELECT * FROM `<table>` LIMIT 5; -- peek at data | • Check results by hand on a few rows |  |
| Canvas → W1 - Installing MySQL Server and Workbench: install guide, | • Workbench: read timeout 600 s, untick Safe Updates |  |
| Sample DB and lab login details. | • Stuck? Post in the Week 1 Discussion |  |

[p.58]
###### Key takeaways

ER diagrams capture what to store entities, attributes, relationships, cardinality, participation

###### Next week · W2

###### Six mapping rules turn ER into tables

Database indexing keys and foreign keys link them together

Your query is instant on 1,000 rows. What happens at 10 million? Normalize one step at a time atomic → the whole key → nothing but the key

Also: how database applications are

Think in SQL's logical order structured FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY

[p.59]
##### Thank you

###### Questions? Type them in the chat

[p.60]
###### Copyright © 2023 RMIT University Vietnam

### W1 - Installing MySQL Server and Workbench
##### Installing MySQL Server and Workbench on Windows or macOS

Follow the installation instructions for your operating system, then connect to your local server and practise running SQL. Allow approximately 30 to 45 minutes; installation screens and time required may vary.

**RMIT computer labs:** The MySQL **root** password for computers in RMIT labs is **Rmit@1234**. This is different from the password you use for MySQL on your own laptop.

**Before you begin (Windows and macOS):** If MySQL, XAMPP or MariaDB is already installed, check whether another database is using port 3306 before continuing.

**Local-course password:** The Windows guide uses the MySQL **root** account with password **123456**. On macOS, set a root password during installation and use the password you set when connecting. Use a password only for a database on your own laptop for coursework; never reuse **123456** elsewhere or use it on a server others can access.

###### Windows: 1. Download MySQL Installer

1. Go to the official MySQL Installer download page. Select the newest available **8.x.x** version for Microsoft Windows.
2. Download the larger **mysql-installer-community-8.x.x.msi** file, not the smaller web installer. The “Windows (x86, 32-bit)” label describes the installer; it can install the 64-bit server.
   - ![](images/56938529-image_1_-fl1qqv.png)
3. If prompted to sign in to an Oracle account, select **No thanks, just start my download**.
   - ![](images/57052666-pasted_image_2026-10-28_07.09.06-3zt6nd.png)
4. Save the file to Downloads and check that its size matches the size shown on the download page.

###### Windows: 2. Install Server and Workbench

1. Open the downloaded **.msi** file. Approve the Windows permission prompt. If asked to upgrade MySQL Installer, select **No**.
2. At **Choosing a Setup Type**, select **Full** and click **Next**. This installs MySQL Server, Workbench and other MySQL tools.
   - ![](images/56938613-pasted_image_2026-10-23_10.26.47-110rlci.png)

3. If **Check Requirements** appears, click **Execute** to install any required components, then click **Next**. If a requirement for Server or Workbench remains unresolved, ask your tutor before proceeding.
   - ![](images/56938698-pasted_image_2026-10-23_10.29.56-s3y3e4.png)
4. At **Installation**, click **Execute**. Wait for the products to show **Complete**, then click **Next**.

###### Windows: 3. Configure MySQL Server

1. On **Product Configuration**, click **Next**.
   - ![](images/56938759-pasted_image_2026-10-23_10.32.27-c9lerg.png)
2. At **Type and Networking**, keep **Development Computer**, TCP/IP port **3306**, X Protocol port **33060**, and the installer’s other defaults. If port 3306 is unavailable, stop and resolve the port conflict before continuing.
   - ![](images/56938774-pasted_image_2026-10-23_10.33.05-1r11rua.png)
3. At **Authentication Method**, select **Use Strong Password Encryption for Authentication (RECOMMENDED)**.
   - ![](images/56938778-pasted_image_2026-10-23_10.33.32-1rhzx6s.png)
4. At **Accounts and Roles**, enter **123456** in both root-password fields (or up to you, make sure you remember this important password). The strength indicator will show **Weak**. Do not add another MySQL user.
   - ![](images/56938804-pasted_image_2026-10-23_10.34.44-1f9dlis.png)
5. At **Windows Service**, keep the defaults: service name **MySQL80**, start at system startup, and run as the Standard System Account.
   - ![](images/56938874-pasted_image_2026-10-23_10.37.03-17pgzwz.png)
6. At **Server File Permissions**, keep the first option and click **Next**.
   - ![](images/56938886-pasted_image_2026-10-23_10.37.17-1p1tvup.png)
7. At **Apply Configuration**, click **Execute**. When every step has a green tick, click **Finish**.
   - ![](images/56938906-pasted_image_2026-10-23_10.37.54-1nantrx.png)
8. For **MySQL Router Configuration**, leave the InnoDB Cluster option unticked and click **Finish**.
   - ![](images/56938917-pasted_image_2026-10-23_10.38.33-1d5ks0j.png)
9. At **Connect To Server**, enter **123456**, click **Check**, then continue through **Next → Execute → Finish** to load the installer’s sample databases.
   - ![](images/56938935-pasted_image_2026-10-23_10.39.20-1ut3oe6.png)
10. When Product Configuration shows all items complete, click **Next**.
    - ![](images/56938950-pasted_image_2026-10-23_10.39.56-1f7tnfs.png)

###### macOS: Install MySQL Server and Workbench

1. Go to the official MySQL Community Server download page. Select **macOS**, choose a MySQL **8.x** download for your Mac’s processor (**ARM 64-bit** for Apple silicon or **x86 64-bit** for Intel), and download the DMG installer. You do not need to create an Oracle account to download it.
2. Open the DMG and run the MySQL installer package. Follow its prompts, set and record a password for the **root** account, and complete the installation. Start the MySQL server if the installer does not start it automatically.
3. Go to the official MySQL Workbench download page. Select **macOS** and download a version offered for your Mac. Install and open Workbench. If no compatible macOS version is offered, ask your tutor before continuing.

###### Connect in Workbench: choose your operating system

1. On **Installation Complete**, select **Start MySQL Workbench after setup**, deselect **Start MySQL Shell after setup**, and click **Finish**.
   - ![](images/56938972-pasted_image_2026-10-23_10.40.37-1xl2l1.png)
2. **Windows:** To check the server, press **Windows + R**, enter **services.msc**, and find **MySQL80**. Its status should be **Running** and its startup type **Automatic**.
   - ![](images/56939002-pasted_image_2026-10-23_10.41.37-1s1zmqv.png)
3. **macOS:** Open **System Settings** and look for the **MySQL** settings pane installed with the server. Check that the server is running; if it is stopped, start it there. The pane may also offer an option to start MySQL automatically when your Mac starts.
4. **Windows:** On the Workbench home screen, open **Local instance MySQL80** and enter password **123456** (Or your defined root password). **macOS:** Open a local connection tile if Workbench created one, and enter the root password you set during installation.
   - ![](images/56939035-pasted_image_2026-10-23_10.43.44-1iv5yad.png)
5. On either system, the SQL editor opens when you are connected.
   - ![](images/56939052-pasted_image_2026-10-23_10.44.20-3srwt5.png)

**No local connection tile on Windows or macOS?** Click the **⊕** beside MySQL Connections and create a Standard (TCP/IP) connection with hostname **127.0.0.1**, port **3306** and username **root**. Use password **123456** if you followed the Windows guide, or the root password you set on macOS. Click **Test Connection**, then save the connection.

###### 5. Run a first query

In the SQL editor, type each statement below and run it with **Ctrl + Enter**. Check the Result Grid for results and the Output panel for success or error messages.

```
SELECT VERSION();
SHOW DATABASES;
```

You should see the MySQL version and the available databases. Do not change or delete the system databases **information_schema**, **mysql**, **performance_schema** or **sys**.

- ![](images/56939091-pasted_image_2026-10-23_10.45.16-ajbui.png)

###### 6. Create a practice database

Open a new query tab (**Ctrl + T** on Windows, or **File → New Query Tab** on macOS) and paste the script below. Make sure no text is selected, then run the whole script with **Ctrl + Shift + Enter** on Windows or **Query → Execute (All or Selection)** on macOS.

```
CREATE DATABASE IF NOT EXISTS dbapp_practice;
USE dbapp_practice;

CREATE TABLE student (
  student_id CHAR(8) PRIMARY KEY,
  full_name VARCHAR(100) NOT NULL,
  campus VARCHAR(10) NOT NULL,
  start_date DATE
);

INSERT INTO student (student_id, full_name, campus, start_date) VALUES
('s3900001', 'Nguyen Van An', 'SGS', '2025-02-24'),
('s3900002', 'Tran Thi Binh', 'HN', '2025-06-09'),
('s3900003', 'Le Minh Chau', 'SGS', '2026-02-23');

SELECT * FROM student;
SELECT campus, COUNT(*) AS num_students
FROM student
GROUP BY campus;
```

Check for green ticks in the Output panel. The queries should return three student rows and campus totals of **SGS = 2** and **HN = 1**. Refresh **SCHEMAS** in the Navigator to see the new database and table. Save the script with **Ctrl + S** on Windows or **Command + S** on macOS.

- ![](images/56939144-pasted_image_2026-10-23_10.47.12-14f4btz.png)

**Note:** Running the entire script again will fail at **CREATE TABLE** because the table already exists. The practice database can be removed with`DROP DATABASE dbapp_practice;`before starting over; do not use that command on a database you need to keep.

###### 7. Load the Week 1 Sample DB

Week 1 Sample DB SQL file (also linked from W1 - Tutorials).

1. Open the Sample DB SQL file using the link supplied by your lecturer. If it opens on GitHub, click **Raw** and save it as **company.sql**.
2. In Workbench, open **company.sql** with **Ctrl + Shift + O** on Windows or **File → Open SQL Script** on macOS.
3. Check the beginning of the script. If it has no **CREATE DATABASE** or **USE** statement, add these lines at the top:

```
CREATE DATABASE IF NOT EXISTS company;
USE company;
```

1. Make sure no text is selected. Run the entire script with **Ctrl + Shift + Enter** on Windows or **Query → Execute (All or Selection)** on macOS. Check the Output panel for errors.
2. Refresh **SCHEMAS** and double-click **company** to make it the default schema. This tells Workbench which database to use when a query names a table without naming its database. The next query can therefore use **employee** instead of **company.employee**. This does not change the data.
   - ![](images/56939279-pasted_image_2026-10-23_10.51.39-iecz0y.png)
3. Run the following checks. For the Sample DB described in the attached guide, they should show six tables and five employee rows:

```
SHOW TABLES;
SELECT * FROM employee LIMIT 5;
```

- ![](images/56939315-pasted_image_2026-10-23_10.53.36-vamaty.png)

###### 8. Adjust two Workbench preferences

Open **Edit → Preferences → SQL Editor** on Windows, or **MySQL Workbench → Preferences → SQL Editor** on macOS:

- Set **DBMS connection read timeout interval (in seconds)** to **600**. The default is 30 seconds; procedures in Weeks 2 and 4 may take longer and otherwise show **Error Code: 2013 (Lost connection to MySQL server during query)**.
- Untick **Safe Updates**. When it is ticked, an **UPDATE** or **DELETE** whose **WHERE** clause does not use a key column may fail with **Error Code: 1175** in Weeks 5–6.

Click **OK**, then choose **Query → Reconnect to Server**. With Safe Updates off, an **UPDATE** or **DELETE** without an appropriate **WHERE** clause can change or remove every row. Check these statements carefully before running them.

- ![](images/56939340-pasted_image_2026-10-23_10.54.45-174qp6l.png)

### W1 - Tutorials
###### Week 1 Tutorials

Before starting this tutorial, follow the instructions on W1 - Installing MySQL Server and Workbench to install MySQL and load the Week 1 Sample DB. Read the Sample DB SQL before running it.

  **Download Week 1 Sample DB SQL**

###### Preparation

1. Try to answer these questions from the Sample DB SQL:
   - What is the difference between a **CREATE TABLE** statement and an **INSERT INTO** statement in this script?
   - What does **PRIMARY KEY (Essn, Pno)** mean for the **WORKS_ON** table? Could the same employee have two rows for the same project?
   - How does **FOREIGN KEY (Pno) REFERENCES PROJECT(Pnumber)** connect **WORKS_ON** to **PROJECT**?
   - Why might **Super_ssn** contain **null** for James Borg, while **Dno** is declared **NOT NULL**?
   - Which statements create the tables, and which statements add the sample rows?Check your predictions against the tables and data you loaded.
2. Study the first ER diagram below, which shows the Sample DB created by the SQL script in step 1. Then compare it with the second, related ER diagram: what entities, attributes and relationships are the same, and what is different? Use the SQL script for the exact tables and columns when writing queries.

![](images/56865864-pasted_image_2026-10-20_18.21.11-1gpqehk.png)
**Related ER diagram for comparison**

1. ![](images/56462000-image.png)

   _Note:_ This diagram is related to the Sample DB but includes attributes not present in the supplied SQL script. Use it for comparison, not as the schema for your queries.

###### Getting started

1. Compare the diagrams as directed above, and use the tables and column names in the script when writing queries.
2. Start with Exercise 0 to warm up your SQL skills, or skip to Exercise 1 if you feel confident.
3. For Exercise 1, write a query in your editor, run it, and inspect the results. Start with a simple **SELECT** from a relevant table; then add the joins, conditions or grouping the question requires. Run the query again after each change.

###### Exercise 0: Warm Up SQL

Write SQL queries to answer these warm-up questions before moving to Exercise 1. If you are confident in your SQL skills, feel free to skip Exercise 0 and start with Exercise 1.

1. List the first name, last name and salary of every employee. _Hint:_ Select only the columns you need from **EMPLOYEE**.
2. Which employees earn more than 30000? _Hint:_ Use a **WHERE** condition on **Salary**.
3. Who are the three highest-paid employees? _Hint:_ Sort by **Salary** from highest to lowest, then limit the result to three rows.
4. Which employee has no supervisor? _Hint:_ Check which row has **Super_ssn IS NULL**.
5. Which employees live in Houston? _Hint:_ Look for Houston within the employee **Address**.
6. List the different project locations, each one only once. _Hint:_ Use **DISTINCT** with the project location column.
7. For each department number, show how many employees work there and their average salary. _Hint:_ Group employees by **Dno**, then use **COUNT** and **AVG**.
8. List every employee's first and last name with the name of their department. _Hint:_ Join **EMPLOYEE** to **DEPARTMENT** using the employee's department number.

###### Exercise 1: SQL

Write SQL queries to answer the following questions. Questions marked (*) are more challenging.

1. Find the names of employees who work in the 'Research' department and participate in at least one project with the number of hours per week greater than or equal to 10.
2. Find the names of employees who are supervised by managers from the 'Research' department. Note: the managers are from the 'Research' department.
3. Find the names of all departments' managers who are not working on any project.
4. For each project, display its name and total working hours per week of all employees participating in that project.
5. Find the names of employees who are not working on any project in 'Houston'.
6. Find the names of employees who are working on all projects in 'Houston'. (*)
7. Find the names of employees who have the highest salaries in each department. (*)
8. Find the names of all departments that have at least 3 employees.
9. Find all employees who are older than their direct supervisors. For each such employee, display his/her name, birthday, supervisor's name, and supervisor's birthday.
10. Find the names of employees who work on more projects than their direct supervisors. Display each employee's name, their supervisor's name, and both project counts. Include employees and supervisors who work on no projects. (*)
11. For each department, display its name and the total weekly hours its employees spend on projects controlled by other departments. Include departments with no such work, showing 0 hours. (*)
12. Find the names of employees who work on every project controlled by their own department. Include employees whose department controls no projects. (*)

###### Exercise 2: Normalization

An Order relation is created to store orders for a shop. The structure of the relation is as follows:

Order (
  OrderID,
  CustomerID,
  CustomerName,
  CustomerPhone,
  Products,
  OrderDate
)

An order must belong to a single customer. There can be multiple products in an order. For this exercise, assume that each product has a unique ProductID and a ProductName, and that a product can appear in multiple orders. The Products field contains a list of the products in that order.

Normalize the Order relation to 1NF, 2NF, and 3NF. At each stage, show the resulting relations, identify their primary keys, and explain which dependency or normalization rule motivates each change. In your final design, identify any foreign keys needed to link orders, customers, and products.

### W1 - Solutions
###### Week 1 Solutions

Try each question before opening its explanation. The Sample DB results below come from a fresh load of **company.sql**. Unless a query has **ORDER BY**, your rows may appear in a different order.

Use the table names in uppercase, as they appear in the script.

##### Preparation: Sample DB at a glance

Show the sample data and row counts

Use these facts to check your answers by hand.

| Employee | Ssn | Department | Supervisor | Salary | Bdate | Projects: number (hours) |
| --- | --- | --- | --- | --- | --- | --- |
| John Smith | 123456789 | Research (5) | Franklin Wong | 30000 | 1965-01-09 | 1 (32.5), 2 (7.5) |
| Franklin Wong | 333445555 | Research (5) | James Borg | 40000 | 1965-12-08 | 2 (10), 3 (10), 10 (10), 20 (10) |
| Joyce English | 453453453 | Research (5) | Franklin Wong | 25000 | 1972-07-31 | 1 (20), 2 (20) |
| Ramesh Narayan | 666884444 | Research (5) | Franklin Wong | 38000 | 1962-09-15 | 3 (40) |
| James Borg | 888665555 | Headquarters (1) | NULL | 55000 | 1937-11-10 | none |
| Jennifer Wallace | 987654321 | Administration (4) | James Borg | 43000 | 1941-06-20 | 20 (15), 30 (20) |
| Ahmad Jabbar | 987987987 | Administration (4) | Jennifer Wallace | 25000 | 1969-03-29 | 10 (35), 30 (5) |
| Alicia Zelaya | 999887777 | Administration (4) | Jennifer Wallace | 25000 | 1968-01-19 | 10 (10), 30 (30) |

| Pnumber | Pname | Plocation | Controlling department |
| --- | --- | --- | --- |
| 1 | ProductX | Bellaire | Research (5) |
| 2 | ProductY | Sugarland | Research (5) |
| 3 | ProductZ | Houston | Research (5) |
| 10 | Computerization | Stafford | Administration (4) |
| 20 | Reorganization | Houston | Headquarters (1) |
| 30 | Newbenefits | Stafford | Administration (4) |

Department managers: Research: Franklin Wong; Administration: Jennifer Wallace; Headquarters: James Borg. Row counts: EMPLOYEE 8, DEPARTMENT 3, DEPT_LOCATIONS 5, PROJECT 6, WORKS_ON 15, DEPENDENT 7.

##### Preparation: read company.sql

###### P1. CREATE TABLE versus INSERT INTO

**Answer:** **CREATE TABLE** defines an empty table’s structure (DDL). **INSERT INTO** adds rows to an existing table (DML).

Show explanation and steps

|  | CREATE TABLE | INSERT INTO |
| --- | --- | --- |
| Changes | Schema: columns, types and constraints | Current table contents |
| Example | CREATE TABLE WORKS_ON (Essn CHAR(9) NOT NULL, ...) | INSERT INTO WORKS_ON VALUES (123456789,1,32.5), ... |
| Run twice? | Fails because the table exists | These inserts fail because primary keys would be duplicated |

1. **CREATE TABLE EMPLOYEE (...)** specifies columns, types and constraints. **ENGINE = InnoDB** selects a storage engine that enforces foreign keys and supports transactions.
2. Each script insert adds several rows. With no column list, values must follow the order declared in **CREATE TABLE**.
3. Although Ssn is **CHAR(9)**, the script supplies numeric values; MySQL converts them to text. In your own queries, use **WHERE Ssn = '123456789'**.

###### P2. Composite primary key in WORKS_ON

**Answer:** **PRIMARY KEY (Essn, Pno)** makes the _pair_ unique and non-NULL. An employee can work on several projects, but has only one row per project.

Show explanation and steps

1. John’s Essn appears with projects 1 and 2; project 2 appears for several employees. Neither column is unique alone.
2. This is the lecture’s M:N mapping rule: WORKS_ON holds the two foreign keys and the relationship attribute Hours.
3. A second row for John on project 1 fails with duplicate primary key error 1062. To change his hours, update the existing row instead.

```
INSERT INTO WORKS_ON VALUES ('123456789', 1, 5.0);
-- Error Code: 1062. Duplicate entry '123456789-1'

UPDATE WORKS_ON
SET Hours = 37.5
WHERE Essn = '123456789' AND Pno = 1;
```

###### P3. Foreign key from WORKS_ON to PROJECT

**Answer:** Every **WORKS_ON.Pno** must match an existing **PROJECT.Pnumber**. The database rejects a work row for a nonexistent project.

Show explanation and steps

1. Ahmad’s WORKS_ON row with Pno 10 and Hours 35 links him to Computerization in Stafford.
2. Foreign-key column names may differ; Pno and Pnumber have compatible types.
3. Inserting Pno 99 fails with error 1452. Deleting project 10 while WORKS_ON refers to it fails with error 1451.
4. The same link becomes a query join: **FROM WORKS_ON w JOIN PROJECT p ON w.Pno = p.Pnumber**.

```
INSERT INTO WORKS_ON VALUES ('123456789', 99, 5.0);
-- Error Code: 1452. No referenced project 99

DELETE FROM PROJECT WHERE Pnumber = 10;
-- Error Code: 1451. WORKS_ON still references project 10
```

###### P4. Nullable supervisor; required department

**Answer:** James Borg has no supervisor, so **Super_ssn** may be NULL. **Dno** is NOT NULL because every employee must have a department number.

Show explanation and steps

1. Supervision has partial participation: an employee may have no supervisor. Department employment has total participation on the EMPLOYEE side.
2. The script does _not_ declare either column as a foreign key, despite the diagram showing them as such. As written, it would accept **Dno = 99**.
3. EMPLOYEE is created before DEPARTMENT, which complicates adding the Dno reference during creation. John is inserted before his supervisor Franklin, which would cause a self-referencing foreign-key check to fail during that insert.
4. After the data is loaded, the missing constraints can be added:

```
ALTER TABLE EMPLOYEE
  ADD FOREIGN KEY (Super_ssn) REFERENCES EMPLOYEE(Ssn),
  ADD FOREIGN KEY (Dno) REFERENCES DEPARTMENT(Dnumber);
```

###### P5. Which statements build tables and which load rows?

**Answer:** Six **CREATE TABLE** statements build the tables; six **INSERT INTO** statements add 44 sample rows.

Show explanation and steps

| Order | Table created | Rows inserted |
| --- | --- | --- |
| 1 | EMPLOYEE | EMPLOYEE: 8 |
| 2 | DEPARTMENT | DEPARTMENT: 3 |
| 3 | DEPT_LOCATIONS | PROJECT: 6 |
| 4 | PROJECT | WORKS_ON: 15 |
| 5 | WORKS_ON | DEPENDENT: 7 |
| 6 | DEPENDENT | DEPT_LOCATIONS: 5 |

The order respects declared foreign keys: referenced tables and rows must exist before dependent rows are inserted. Check your load with:

```
SHOW TABLES;
SELECT 'EMPLOYEE' AS tbl, COUNT(*) AS num_rows FROM EMPLOYEE
UNION ALL SELECT 'DEPARTMENT', COUNT(*) FROM DEPARTMENT
UNION ALL SELECT 'DEPT_LOCATIONS', COUNT(*) FROM DEPT_LOCATIONS
UNION ALL SELECT 'PROJECT', COUNT(*) FROM PROJECT
UNION ALL SELECT 'WORKS_ON', COUNT(*) FROM WORKS_ON
UNION ALL SELECT 'DEPENDENT', COUNT(*) FROM DEPENDENT;
```

##### Preparation: compare the ER diagrams

**Answer:** Both diagrams describe the same company. The Chen diagram is conceptual; the crow’s-foot diagram represents the relational schema built by the script. Some conceptual attributes are not stored.

Show the element-by-element comparison

| Chen element | Sample DB mapping and difference |
| --- | --- |
| EMPLOYEE: ssn; composite name; birth_date, sex, salary, address, status | Ssn is the key; name becomes Fname, Minit, Lname. status is absent. |
| DEPARTMENT: name, locations, derived number_of_employees | Dnumber is the primary key; Dname is unique. Locations become DEPT_LOCATIONS; employee count is computed, not stored. |
| PROJECT: name, budget, location | Pnumber is the primary key; Pname is unique; Plocation is stored. budget is absent. |
| Weak entity DEPENDENT | Primary key (Essn, Dependent_name): owner key plus partial key. |
| Works M:N: hours, start_date | WORKS_ON has key (Essn, Pno) and Hours. start_date is absent. |
| Employed N:1: start_date | EMPLOYEE.Dno represents the relationship. start_date is absent. |
| Manages 1:1: start_date | DEPARTMENT.Mgr_ssn and Mgr_start_date retain both link and date. |
| Supervision; assigned to; dependents of | Represented by EMPLOYEE.Super_ssn, PROJECT.Dnum and DEPENDENT.Essn respectively. |

Chen uses relationship diamonds and double lines for total participation; crow’s-foot uses table columns and cardinality symbols. “Assigned to” names different lines in the two diagrams: PROJECT–DEPARTMENT in Chen, but WORKS_ON–PROJECT in crow’s-foot. James Borg’s lack of WORKS_ON rows illustrates that project work is optional.

For the queries, use the script’s column names—not the conceptual names.

##### Exercise 0: Warm-up SQL

###### E0.1. Every employee’s first name, last name and salary

**Answer:** Select the three requested columns; 8 rows are returned.

```
SELECT Fname, Lname, Salary
FROM EMPLOYEE;
```

Show result and explanation

| Fname | Lname | Salary |
| --- | --- | --- |
| John | Smith | 30000 |
| Franklin | Wong | 40000 |
| Joyce | English | 25000 |
| Ramesh | Narayan | 38000 |
| James | Borg | 55000 |
| Jennifer | Wallace | 43000 |
| Ahmad | Jabbar | 25000 |
| Alicia | Zelaya | 25000 |

**FROM** chooses the table and **SELECT** chooses columns. No **WHERE** filters rows. The apparent Ssn order is not guaranteed without **ORDER BY**.

###### E0.2. Employees earning more than 30000

**Answer:** Franklin Wong, Ramesh Narayan, James Borg and Jennifer Wallace.

```
SELECT Fname, Lname, Salary
FROM EMPLOYEE
WHERE Salary > 30000;
```

Show result and explanation

| Fname | Lname | Salary |
| --- | --- | --- |
| Franklin | Wong | 40000 |
| Ramesh | Narayan | 38000 |
| James | Borg | 55000 |
| Jennifer | Wallace | 43000 |

John earns exactly 30000, so he does not satisfy **> 30000**. “At least 30000” would require **>=** and would return 5 rows.

###### E0.3. Three highest-paid employees

**Answer:** James Borg (55000), Jennifer Wallace (43000) and Franklin Wong (40000).

```
SELECT Fname, Lname, Salary
FROM EMPLOYEE
ORDER BY Salary DESC
LIMIT 3;
```

Show explanation and steps

1. Sort salaries from high to low with **ORDER BY Salary DESC**.
2. Keep the first three with **LIMIT 3**. Without ordering, the chosen three are not guaranteed.
3. Ties at a cutoff may need an additional ordering rule; three employees tie at 25000.

###### E0.4. Employee with no supervisor

**Answer:** James Borg.

```
SELECT Fname, Lname
FROM EMPLOYEE
WHERE Super_ssn IS NULL;
```

Show explanation

NULL is not equal to another value, including NULL. **Super_ssn = NULL** returns no rows; use **IS NULL** to test for a missing value.

###### E0.5. Employees living in Houston

**Answer:** John Smith, Franklin Wong, Joyce English, James Borg and Ahmad Jabbar.

```
SELECT Fname, Lname, Address
FROM EMPLOYEE
WHERE Address LIKE '%Houston%';
```

Show result and explanation

| Employee | Address |
| --- | --- |
| John Smith | 731 Fondren, Houston TX |
| Franklin Wong | 638 Voss, Houston TX |
| Joyce English | 5631 Rice, Houston TX |
| James Borg | 450 Stone, Houston TX |
| Ahmad Jabbar | 980 Dallas, Houston TX |

**%** matches any sequence of characters, so this pattern finds Houston anywhere in the address text. It relies on how the addresses happen to be written; a separate City column would be more reliable.

###### E0.6. Each project location once

**Answer:** Bellaire, Sugarland, Houston and Stafford.

```
SELECT DISTINCT Plocation
FROM PROJECT;
```

Show explanation

Six projects include two Houston and two Stafford locations. **DISTINCT** removes duplicate result rows, leaving four. It applies to the entire selected row: adding Dnum would produce five distinct (Plocation, Dnum) pairs.

###### E0.7. Employee count and average salary per department number

**Answer:** Dno 1: 1 employee, 55000.00 average; Dno 4: 3, 31000.00 average; Dno 5: 4, 33250.00 average.

```
SELECT Dno,
       COUNT(*)              AS num_employees,
       ROUND(AVG(Salary), 2) AS avg_salary
FROM EMPLOYEE
GROUP BY Dno
ORDER BY Dno;
```

Show explanation and steps

1. **GROUP BY Dno** makes three groups: James; Jennifer, Ahmad and Alicia; and John, Franklin, Joyce and Ramesh.
2. **COUNT(*)** gives 1, 3 and 4. **AVG(Salary)** gives 55000, 31000 and 33250.
3. **ROUND(..., 2)** formats the average to two decimal places. Selected non-aggregate columns must be grouped.

###### E0.8. Every employee and their department name

**Answer:** Join EMPLOYEE’s Dno to DEPARTMENT’s Dnumber; all 8 employees have a matching department.

```
SELECT e.Fname, e.Lname, d.Dname
FROM EMPLOYEE e
JOIN DEPARTMENT d ON e.Dno = d.Dnumber
ORDER BY d.Dname, e.Lname;
```

Show result and explanation

| Employee | Department |
| --- | --- |
| Ahmad Jabbar | Administration |
| Jennifer Wallace | Administration |
| Alicia Zelaya | Administration |
| James Borg | Headquarters |
| Joyce English | Research |
| Ramesh Narayan | Research |
| John Smith | Research |
| Franklin Wong | Research |

The name is stored in DEPARTMENT, not EMPLOYEE. Aliases **e** and **d** identify which table supplies each column.

##### Exercise 1: SQL queries

For each question, identify the tables and joins first; inspect the joined rows; then add filters and, if needed, grouping.

**Questions 1 to 4**

###### Q1. Research employees working at least 10 hours on some project

**Answer:** John Smith, Franklin Wong, Joyce English and Ramesh Narayan.

```
SELECT DISTINCT e.Fname, e.Lname
FROM EMPLOYEE e
JOIN DEPARTMENT d ON e.Dno = d.Dnumber
JOIN WORKS_ON w ON w.Essn = e.Ssn
WHERE d.Dname = 'Research'
  AND w.Hours >= 10;
```

Show breakdown and steps

1. DEPARTMENT holds “Research”; EMPLOYEE holds names; WORKS_ON holds hours. Join them using Dno = Dnumber and Essn = Ssn.
2. The join produces one row per employee–project pair, not one per employee. Research employees have 9 WORKS_ON rows in total. Applying **Hours >= 10** removes only John’s 7.5-hour row, leaving 8.
3. Franklin still appears four times (projects 2, 3, 10 and 20), and Joyce twice (projects 1 and 2). The question asks for employees, so **DISTINCT** reduces those 8 qualifying work rows to 4 names.

“Some project” means at least one WORKS_ON row survives the filter. Franklin’s 10-hour rows count because the comparison includes equality.

###### Q2. Employees supervised by managers from Research

**Answer:** John Smith, Joyce English and Ramesh Narayan; their supervisor is Franklin Wong.

```
SELECT e.Fname, e.Lname
FROM EMPLOYEE e
JOIN EMPLOYEE s ON e.Super_ssn = s.Ssn
JOIN DEPARTMENT sd ON s.Dno = sd.Dnumber
WHERE sd.Dname = 'Research'
  AND s.Ssn IN (SELECT Mgr_ssn FROM DEPARTMENT);
```

Show breakdown and alternative

1. The managers are James (Headquarters), Jennifer (Administration) and Franklin (Research).
2. Use EMPLOYEE twice: **e** for the employee and **s** for their supervisor. James has no supervisor and therefore no matching pair.
3. Join **s.Dno** to DEPARTMENT to check the supervisor’s _own_ department, then check that **s.Ssn** occurs as a manager’s **Mgr_ssn**. Franklin meets both conditions and supervises John, Joyce and Ramesh. On this sample data he also manages Research, but the query tests where he works.

**Nested-IN alternative:**

```
SELECT Fname, Lname
FROM EMPLOYEE
WHERE Super_ssn IN (SELECT Mgr_ssn FROM DEPARTMENT)
  AND Super_ssn IN (
    SELECT Ssn FROM EMPLOYEE
    WHERE Dno = (
      SELECT Dnumber FROM DEPARTMENT WHERE Dname = 'Research'
    )
  );
```

Checking only whether the supervisor is a manager would return all 7 supervised employees.

###### Q3. Department managers working on no project

**Answer:** James Borg, who manages Headquarters.

```
SELECT e.Fname, e.Lname, d.Dname AS manages
FROM DEPARTMENT d
JOIN EMPLOYEE e ON e.Ssn = d.Mgr_ssn
WHERE NOT EXISTS (
  SELECT 1 FROM WORKS_ON w WHERE w.Essn = e.Ssn
);
```

Show breakdown and alternative

1. Joining DEPARTMENT to its manager gives James, Jennifer and Franklin.
2. Their project counts are 0, 2 and 4 respectively. The correlated subquery tests for a WORKS_ON row for each manager.
3. **NOT EXISTS** keeps James because that subquery returns no row for him. **SELECT 1** is conventional: only row existence matters.

```
SELECT e.Fname, e.Lname, d.Dname AS manages
FROM DEPARTMENT d
JOIN EMPLOYEE e ON e.Ssn = d.Mgr_ssn
LEFT JOIN WORKS_ON w ON w.Essn = e.Ssn
WHERE w.Essn IS NULL;
```

###### Q4. Total weekly hours per project

**Answer:** ProductX 52.5; ProductY 37.5; ProductZ 50.0; Computerization 55.0; Reorganization 25.0; Newbenefits 55.0.

```
SELECT p.Pname, SUM(w.Hours) AS total_hours
FROM PROJECT p
JOIN WORKS_ON w ON w.Pno = p.Pnumber
GROUP BY p.Pnumber, p.Pname
ORDER BY p.Pnumber;
```

Show breakdown and steps

| Project | Hours summed | Total |
| --- | --- | --- |
| ProductX | 32.5 + 20.0 | 52.5 |
| ProductY | 7.5 + 10.0 + 20.0 | 37.5 |
| ProductZ | 10.0 + 40.0 | 50.0 |
| Computerization | 10.0 + 35.0 + 10.0 | 55.0 |
| Reorganization | 10.0 + 15.0 | 25.0 |
| Newbenefits | 20.0 + 5.0 + 30.0 | 55.0 |

The join gives 15 work rows; grouping makes six project groups. Grouping by the project key as well as its name is a safe habit. Every sample project has a worker; to include an unworked project, use a LEFT JOIN and **COALESCE(SUM(w.Hours), 0)**.

**Questions 5 to 8**

###### Q5. Employees not working on any project in Houston

**Answer:** John Smith, Joyce English, James Borg, Ahmad Jabbar and Alicia Zelaya.

```
SELECT e.Fname, e.Lname
FROM EMPLOYEE e
WHERE NOT EXISTS (
  SELECT 1
  FROM WORKS_ON w
  JOIN PROJECT p ON p.Pnumber = w.Pno
  WHERE w.Essn = e.Ssn
    AND p.Plocation = 'Houston'
);
```

Show breakdown and common mistake

1. Houston projects are ProductZ (3) and Reorganization (20).
2. Ramesh, Jennifer and Franklin work on at least one of them. Exclude these three from the eight employees.
3. James has no project rows, so he correctly satisfies “not working on any project in Houston”.

For each employee, the correlated subquery looks for _any_ WORKS_ON row linked to a Houston project. **NOT EXISTS** keeps the employee only when it finds none—including James, who has no work rows at all.

A join with **Plocation <> 'Houston'** instead means “works on at least one project elsewhere”. It wrongly includes Franklin and Jennifer, who also work in Houston, and drops James, who has no row to join. **NOT IN** works on this data because Essn is NOT NULL, but **NOT EXISTS** avoids NULL-related surprises.

###### Q6 (*). Employees working on all Houston projects

**Answer:** Franklin Wong works on both ProductZ and Reorganization.

```
SELECT e.Fname, e.Lname
FROM EMPLOYEE e
WHERE NOT EXISTS (
  SELECT 1
  FROM PROJECT p
  WHERE p.Plocation = 'Houston'
    AND NOT EXISTS (
      SELECT 1
      FROM WORKS_ON w
      WHERE w.Essn = e.Ssn AND w.Pno = p.Pnumber
    )
);
```

Show breakdown and alternative

1. First find the required set: Houston has projects 3 (ProductZ) and 20 (Reorganization). “Works on every” means “there is no required project without a matching WORKS_ON row”.
2. The inner **NOT EXISTS** tests whether a particular employee is missing a particular Houston project. Ramesh is missing 20; Jennifer is missing 3; John, Joyce, James, Ahmad and Alicia are missing both. Franklin is missing neither.
3. The outer **NOT EXISTS** rejects anyone with at least one missing project. It keeps Franklin because his missing-project list is empty.

```
SELECT e.Fname, e.Lname
FROM EMPLOYEE e
JOIN WORKS_ON w ON w.Essn = e.Ssn
JOIN PROJECT p ON p.Pnumber = w.Pno
WHERE p.Plocation = 'Houston'
GROUP BY e.Ssn, e.Fname, e.Lname
HAVING COUNT(*) = (
  SELECT COUNT(*) FROM PROJECT WHERE Plocation = 'Houston'
);
```

The count alternative works on this data: the WORKS_ON composite key prevents counting a project twice for one employee.

###### Q7 (*). Highest-paid employees in each department

**Answer:** Jennifer Wallace (Administration, 43000), James Borg (Headquarters, 55000) and Franklin Wong (Research, 40000).

```
SELECT d.Dname, e.Fname, e.Lname, e.Salary
FROM EMPLOYEE e
JOIN DEPARTMENT d ON d.Dnumber = e.Dno
WHERE e.Salary = (
  SELECT MAX(e2.Salary)
  FROM EMPLOYEE e2
  WHERE e2.Dno = e.Dno
)
ORDER BY d.Dname;
```

Show breakdown and alternatives

1. The maximum salary is 55000 for Dno 1, 43000 for Dno 4 and 40000 for Dno 5.
2. Compare each employee’s salary with the maximum for _their own_ department. Tied top earners would all be returned.
3. A group can contain several names: Research has four employees but only one maximum salary value. **MAX(Salary)** finds 40000; it does not carry Franklin’s name along with that value. Selecting Fname while grouping only by Dno is therefore invalid under MySQL 8’s ONLY_FULL_GROUP_BY setting (error 1055).
4. The correlated subquery instead finds the maximum for each outer employee’s _own_ Dno, then compares that employee’s salary with it. Equality also keeps everyone tied for first.

Alternatives: join EMPLOYEE to a derived table of **Dno, MAX(Salary)**, or use MySQL 8’s **RANK() OVER (PARTITION BY Dno ORDER BY Salary DESC)** and keep rank 1.

###### Q8. Departments with at least 3 employees

**Answer:** Administration (3) and Research (4).

```
SELECT d.Dname, COUNT(*) AS num_employees
FROM DEPARTMENT d
JOIN EMPLOYEE e ON e.Dno = d.Dnumber
GROUP BY d.Dnumber, d.Dname
HAVING COUNT(*) >= 3;
```

Show breakdown and steps

1. Join and group: Headquarters has 1 employee, Administration 3 and Research 4.
2. **HAVING** filters the completed groups, removing Headquarters. “At least” includes Administration’s 3.
3. **WHERE COUNT(*) >= 3** is invalid because WHERE runs before grouping; MySQL reports error 1111.

**Questions 9 to 12**

###### Q9. Employees older than their direct supervisor

**Answer:** John Smith and Ramesh Narayan are older than Franklin Wong.

```
SELECT e.Fname AS emp_fname, e.Lname AS emp_lname,
       e.Bdate AS emp_bdate,
       s.Fname AS sup_fname, s.Lname AS sup_lname,
       s.Bdate AS sup_bdate
FROM EMPLOYEE e
JOIN EMPLOYEE s ON e.Super_ssn = s.Ssn
WHERE e.Bdate < s.Bdate;
```

Show breakdown and result

| Employee birth date | Supervisor birth date | Older employee? |
| --- | --- | --- |
| John: 1965-01-09 | Franklin: 1965-12-08 | Yes |
| Ramesh: 1962-09-15 | Franklin: 1965-12-08 | Yes |

Self-join EMPLOYEE as employee and supervisor. Older means born _earlier_, so the employee’s date is smaller. Using **>** instead returns younger employees. Aliases distinguish the two sets of name and date columns.

###### Q10 (*). Employees working on more projects than their supervisor

**Answer:** Franklin Wong (4 projects versus James Borg’s 0) and Jennifer Wallace (2 versus James’s 0).

```
WITH project_counts AS (
  SELECT e.Ssn, e.Fname, e.Lname, e.Super_ssn,
         COUNT(w.Pno) AS num_projects
  FROM EMPLOYEE e
  LEFT JOIN WORKS_ON w ON w.Essn = e.Ssn
  GROUP BY e.Ssn, e.Fname, e.Lname, e.Super_ssn
)
SELECT emp.Fname AS emp_fname, emp.Lname AS emp_lname,
       emp.num_projects AS emp_projects,
       sup.Fname AS sup_fname, sup.Lname AS sup_lname,
       sup.num_projects AS sup_projects
FROM project_counts emp
JOIN project_counts sup ON emp.Super_ssn = sup.Ssn
WHERE emp.num_projects > sup.num_projects;
```

Show breakdown and alternative

1. Count projects for every employee. The LEFT JOIN preserves James, who has none; **COUNT(w.Pno)** returns 0 for his NULL-padded row. **COUNT(*)** would incorrectly return 1 here.
2. Name those counts **project_counts**, then join that result to itself as employee and supervisor.
3. Franklin’s 4 > 0 and Jennifer’s 2 > 0. Ahmad and Alicia each tie with Jennifer at 2, so neither qualifies.

James has no WORKS_ON row. The LEFT JOIN still gives him one row with NULL WORKS_ON columns, so **COUNT(w.Pno)** is 0; **COUNT(*)** would incorrectly be 1. An inner join would remove James from `project_counts` altogether. Franklin and Jennifer could then no longer join to their supervisor’s count, so both correct answers would be lost.

```
SELECT *
FROM (
  SELECT e.Fname AS emp_fname, e.Lname AS emp_lname,
         (SELECT COUNT(*) FROM WORKS_ON w WHERE w.Essn = e.Ssn) AS emp_projects,
         s.Fname AS sup_fname, s.Lname AS sup_lname,
         (SELECT COUNT(*) FROM WORKS_ON w WHERE w.Essn = s.Ssn) AS sup_projects
  FROM EMPLOYEE e
  JOIN EMPLOYEE s ON e.Super_ssn = s.Ssn
) pairs
WHERE emp_projects > sup_projects;
```

**COUNT(*)** is appropriate in these scalar subqueries because each counts actual WORKS_ON rows, without a LEFT JOIN’s padded row.

###### Q11 (*). Hours spent on projects controlled by other departments

**Answer:** Headquarters 0.0 hours; Administration 15.0; Research 20.0.

```
SELECT d.Dname,
       COALESCE(SUM(x.Hours), 0) AS hours_on_other_depts
FROM DEPARTMENT d
LEFT JOIN (
  SELECT e.Dno, w.Hours
  FROM EMPLOYEE e
  JOIN WORKS_ON w ON w.Essn = e.Ssn
  JOIN PROJECT p ON p.Pnumber = w.Pno
  WHERE p.Dnum <> e.Dno
) x ON x.Dno = d.Dnumber
GROUP BY d.Dnumber, d.Dname
ORDER BY d.Dnumber;
```

Show breakdown and alternative

1. Compare employee department **e.Dno** with project department **p.Dnum**. Cross-department rows are Franklin on project 10 (10 hours), Franklin on 20 (10) and Jennifer on 20 (15).
2. The derived table **x** contains only cross-department work rows, labelled with the _employee’s_ Dno. Sum them by that Dno: Research has 10 + 10 = 20 hours, and Administration has 15.
3. Start from DEPARTMENT and LEFT JOIN **x** so Headquarters remains in the result despite having no matching row. Its **x.Hours** is NULL; SUM of those missing values is NULL, and `COALESCE(..., 0)` displays zero.

Putting **p.Dnum <> d.Dnumber** in an outer WHERE clause would discard Headquarters and undo the effect of the LEFT JOIN.

```
SELECT d.Dname,
       COALESCE(
         SUM(CASE WHEN p.Dnum <> d.Dnumber THEN w.Hours END),
         0
       ) AS hours_on_other_depts
FROM DEPARTMENT d
LEFT JOIN EMPLOYEE e ON e.Dno = d.Dnumber
LEFT JOIN WORKS_ON w ON w.Essn = e.Ssn
LEFT JOIN PROJECT p ON p.Pnumber = w.Pno
GROUP BY d.Dnumber, d.Dname
ORDER BY d.Dnumber;
```

###### Q12 (*). Employees working on every project their department controls

**Answer:** Ahmad Jabbar and Alicia Zelaya work on both Administration projects, 10 and 30.

```
SELECT e.Fname, e.Lname
FROM EMPLOYEE e
WHERE NOT EXISTS (
  SELECT 1
  FROM PROJECT p
  WHERE p.Dnum = e.Dno
    AND NOT EXISTS (
      SELECT 1
      FROM WORKS_ON w
      WHERE w.Essn = e.Ssn AND w.Pno = p.Pnumber
    )
);
```

Show breakdown and edge case

1. Headquarters controls project 20; Administration controls 10 and 30; Research controls 1, 2 and 3.
2. For each employee, the inner **NOT EXISTS** identifies an own-department project with no matching WORKS_ON row. John and Joyce each miss Research project 3; Franklin misses 1; Ramesh misses 1 and 2; James misses 20; Jennifer misses 10.
3. Ahmad and Alicia work on both Administration projects, 10 and 30. Neither has a missing project, so the outer **NOT EXISTS** keeps them. Working on projects controlled by other departments does not make up for a missing own-department project.

If a department controls _no_ projects, its employees also qualify: there is no project they fail to work on. A join-and-count approach can lose those employees before it forms a zero-count group. The double **NOT EXISTS** handles this empty-set case.

##### Exercise 2: Normalising an order to 3NF

**Answer:** The final design is CUSTOMER(**CustomerID**, CustomerName, CustomerPhone), ORDERS(**OrderID**, CustomerID, OrderDate), PRODUCT(**ProductID**, ProductName) and ORDER_LINE(**OrderID, ProductID**). The example rows below are illustrative, not part of the Sample DB.

###### Step 0. Starting relation and dependencies

**Answer:** The starting Products cell contains a list, so the relation is unnormalised.

Show example data and dependencies

| OrderID | CustomerID | CustomerName | CustomerPhone | Products | OrderDate |
| --- | --- | --- | --- | --- | --- |
| 1001 | C01 | An Nguyen | 0901111222 | P01 Keyboard, P02 Mouse | 2026-10-01 |
| 1002 | C02 | Binh Tran | 0902333444 | P02 Mouse | 2026-10-02 |
| 1003 | C01 | An Nguyen | 0901111222 | P01 Keyboard, P03 Monitor | 2026-10-05 |

A functional dependency **X → Y** means that knowing X determines Y. Use these dependencies to decide which facts describe an order, a customer or a product:

- OrderID → CustomerID, OrderDate: each order belongs to one customer and has one date.
- CustomerID → CustomerName, CustomerPhone: assume one recorded phone per customer.
- ProductID → ProductName: each product ID identifies a product name.

After the Products list is split into rows, an order–product pair identifies each row. The dependencies above then show why some of its other columns repeat.

###### Step 1. UNF → 1NF

**Answer:** Make each order–product combination a separate row. Its key is **(OrderID, ProductID)**.

Show breakdown and rows

The Products list violates the atomic-value rule. Split each item into ProductID and ProductName and repeat the order details for each product:

| OrderID | ProductID | ProductName | CustomerID | CustomerName | CustomerPhone | OrderDate |
| --- | --- | --- | --- | --- | --- | --- |
| 1001 | P01 | Keyboard | C01 | An Nguyen | 0901111222 | 2026-10-01 |
| 1001 | P02 | Mouse | C01 | An Nguyen | 0901111222 | 2026-10-01 |
| 1002 | P02 | Mouse | C02 | Binh Tran | 0902333444 | 2026-10-02 |
| 1003 | P01 | Keyboard | C01 | An Nguyen | 0901111222 | 2026-10-05 |
| 1003 | P03 | Monitor | C01 | An Nguyen | 0901111222 | 2026-10-05 |

Neither key column alone is unique. Customer and product details still repeat; for example, An Nguyen’s phone occurs three times.

###### Step 2. 1NF → 2NF

**Answer:** Remove attributes dependent on only part of the composite key. Split into ORDERS_2NF, PRODUCT and ORDER_LINE.

Show breakdown and resulting tables

Test each non-key attribute against the composite key **(OrderID, ProductID)**. OrderID alone determines CustomerID and OrderDate; it also determines the repeated customer details through CustomerID. ProductID alone determines ProductName. None of these needs the _whole_ key, so the 1NF table has partial dependencies.

Keep order facts in a table keyed by OrderID and product facts in one keyed by ProductID. Keep the key pair in ORDER_LINE to record which products belong to which orders.

| ORDERS_2NF: OrderID (PK) | CustomerID | CustomerName | CustomerPhone | OrderDate |
| --- | --- | --- | --- | --- |
| 1001 | C01 | An Nguyen | 0901111222 | 2026-10-01 |
| 1002 | C02 | Binh Tran | 0902333444 | 2026-10-02 |
| 1003 | C01 | An Nguyen | 0901111222 | 2026-10-05 |

| PRODUCT: ProductID (PK) | ProductName |
| --- | --- |
| P01 | Keyboard |
| P02 | Mouse |
| P03 | Monitor |

| ORDER_LINE: OrderID (PK part) | ProductID (PK part) |
| --- | --- |
| 1001 | P01 |
| 1001 | P02 |
| 1002 | P02 |
| 1003 | P01 |
| 1003 | P03 |

PRODUCT and ORDER_LINE are already in 3NF. A quantity recorded per product _per order_ would belong in ORDER_LINE. ORDERS_2NF still repeats customer details.

###### Step 3. 2NF → 3NF

**Answer:** Move customer details to CUSTOMER. Leave CustomerID in ORDERS as a foreign key.

Show breakdown and resulting tables

In ORDERS_2NF, OrderID → CustomerID → CustomerName, CustomerPhone. CustomerID is not the key of ORDERS_2NF, yet it determines the name and phone. Those are facts about a _customer_, not a particular order: the same customer details repeat on orders 1001 and 1003. This is the transitive dependency to remove for 3NF.

| CUSTOMER: CustomerID (PK) | CustomerName | CustomerPhone |
| --- | --- | --- |
| C01 | An Nguyen | 0901111222 |
| C02 | Binh Tran | 0902333444 |

| ORDERS: OrderID (PK) | CustomerID (FK) | OrderDate |
| --- | --- | --- |
| 1001 | C01 | 2026-10-01 |
| 1002 | C02 | 2026-10-02 |
| 1003 | C01 | 2026-10-05 |

An Nguyen’s phone is now stored once. Changing it takes one row update, and a customer can be recorded before placing an order.

###### Final design and foreign keys

**Answer:** ORDERS references CUSTOMER; ORDER_LINE references both ORDERS and PRODUCT. The two ORDER_LINE foreign keys together form its primary key.

Show schema, SQL and reconstruction check

| Table | Primary key | Foreign keys | Describes |
| --- | --- | --- | --- |
| CUSTOMER | CustomerID | None | A customer |
| ORDERS | OrderID | CustomerID → CUSTOMER(CustomerID), NOT NULL | An order |
| PRODUCT | ProductID | None | A product |
| ORDER_LINE | (OrderID, ProductID) | OrderID → ORDERS(OrderID); ProductID → PRODUCT(ProductID) | A product on an order |

Each order has exactly one customer ID; a customer may have many orders. Products and orders have an M:N relationship represented by ORDER_LINE. The table is called ORDERS because **ORDER** is a reserved SQL word.

```
CREATE TABLE CUSTOMER (
  CustomerID    CHAR(3)     NOT NULL,
  CustomerName  VARCHAR(50) NOT NULL,
  CustomerPhone VARCHAR(15),
  PRIMARY KEY (CustomerID)
) ENGINE = InnoDB;

CREATE TABLE PRODUCT (
  ProductID   CHAR(3)     NOT NULL,
  ProductName VARCHAR(50) NOT NULL,
  PRIMARY KEY (ProductID)
) ENGINE = InnoDB;

CREATE TABLE ORDERS (
  OrderID    INT     NOT NULL,
  CustomerID CHAR(3) NOT NULL,
  OrderDate  DATE    NOT NULL,
  PRIMARY KEY (OrderID),
  FOREIGN KEY (CustomerID) REFERENCES CUSTOMER(CustomerID)
) ENGINE = InnoDB;

CREATE TABLE ORDER_LINE (
  OrderID   INT     NOT NULL,
  ProductID CHAR(3) NOT NULL,
  PRIMARY KEY (OrderID, ProductID),
  FOREIGN KEY (OrderID) REFERENCES ORDERS(OrderID),
  FOREIGN KEY (ProductID) REFERENCES PRODUCT(ProductID)
) ENGINE = InnoDB;
```

After loading the illustrative rows, a join can reconstruct the order-and-products view; the product list need not be stored.

```
SELECT o.OrderID, c.CustomerName, o.OrderDate,
       GROUP_CONCAT(p.ProductName ORDER BY p.ProductID
                    SEPARATOR ', ') AS Products
FROM ORDERS o
JOIN CUSTOMER c ON c.CustomerID = o.CustomerID
JOIN ORDER_LINE l ON l.OrderID = o.OrderID
JOIN PRODUCT p ON p.ProductID = l.ProductID
GROUP BY o.OrderID, c.CustomerName, o.OrderDate;
```

| OrderID | CustomerName | OrderDate | Products |
| --- | --- | --- | --- |
| 1001 | An Nguyen | 2026-10-01 | Keyboard, Mouse |
| 1002 | Binh Tran | 2026-10-02 | Mouse |
| 1003 | An Nguyen | 2026-10-05 | Keyboard, Monitor |

##### Appendix: lecture checks and common mistakes

Show in-lecture activity answers

**Map the tutorial ER diagram (slide 26):** six tables.

| Table | Mapping rule | Primary key |
| --- | --- | --- |
| EMPLOYEE | 1: strong entity | Ssn |
| DEPARTMENT | 1: strong entity | Dnumber |
| PROJECT | 1: strong entity | Pnumber |
| DEPENDENT | 2: weak entity | (Essn, Dependent_name) |
| WORKS_ON | 4: M:N relationship | (Essn, Pno) |
| DEPT_LOCATIONS | 5: multivalued attribute | (Dnumber, Dlocation) |

Manages, Employed, Assigned to and Supervision add foreign-key columns rather than tables (rule 3). Derived number_of_employees is computed rather than stored (rule 6).

**Quick check (slide 55):**

1. **R(StudentID, CourseID, CourseName, Score)** with key (StudentID, CourseID) first violates **2NF**: CourseName depends on CourseID alone.
2. Departments with more than five employees need **HAVING COUNT(*) > 5** to filter groups.
3. EMPLOYEE M:N PROJECT with Hours maps to **three tables**: EMPLOYEE, PROJECT and WORKS_ON.

Show common mistakes and fixes

| Mistake | Fix | Question |
| --- | --- | --- |
| col = NULL | Use IS NULL. | E0.4 |
| LIMIT without ORDER BY | Sort before limiting. | E0.3 |
| Repeated people after joining WORKS_ON | Use DISTINCT or EXISTS. | Q1 |
| <> 'Houston' for “not on any Houston project” | Use a NOT EXISTS anti-join. | Q5 |
| NOT IN with possible NULLs | Prefer NOT EXISTS. | Q5 |
| Non-grouped name alongside MAX | Compare each row to its group’s maximum. | Q7 |
| Aggregate in WHERE | Use HAVING. | Q8 |
| Wrong direction for older birth date | Older means earlier: use <. | Q9 |
| COUNT(*) after a LEFT JOIN | Count a right-table column to retain zero. | Q10 |
| Inner join when zero-work rows matter | Start with a LEFT JOIN. | Q10, Q11 |
| No matches give a NULL sum | Use COALESCE(SUM(...), 0). | Q11 |
| Filter a LEFT-joined table in outer WHERE | Put the filter in the join or a subquery. | Q11 |
| Count-and-HAVING for “every” with an empty set | Use double NOT EXISTS. | Q12 |
| Name a table Order | Use ORDERS or quote the reserved word. | Exercise 2 |

**Post-class Activities**

### Weekly Discussion
Hello students

Let's discuss weekly content here
