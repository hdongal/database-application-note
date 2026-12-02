# Database Applications

## Week 2 - Database Indexing

### W2 - What's happening this week
#### Week 2

##### Database Indexing

###### Overview

This week explores database application architecture and how indexing can improve query performance, alongside its advantages and disadvantages.

###### Learning Outcomes

- How database applications are structured
- How to use database indexing to improve query performance

###### Topic Checklist

- Database application architecture
- Database indexing
- Advantages and disadvantages of indexing

###### Learning Activities

| Section | Activity | Duration |
| --- | --- | --- |
| Pre-class preparation | Read lecture slides before coming to class. | 1 hour |
| Post-class activities | Complete the exercises if you have not done so. | 1 hour |

**In-class Materials**

### W2 - Learning Materials
###### Week 2 Learning Materials

  **Indexing**

### 02_Indexing.pptx.pdf
[p.1]
###### Database Indexing

###### ISYS2099 | ISYS3434 · Database Applications · Week 2

###### Tom Huynh School of Science, Engineering & Technology RMIT University Vietnam

![](images/57211253-p1.jpg)

[p.2]
###### Today's plan

###### 01 02 03 04 05

###### Apps & Inside MySQL Why indexes? How indexes Using indexes

| performance | storage | work | well |  |
| --- | --- | --- | --- | --- |
| How database apps | Storage engines, | Disk access is slow: | Primary, secondary, | SQL, EXPLAIN, |
| are built and how we | InnoDB, pages and | avoid reading every | multilevel, B+-trees, | guidelines, |
| measure speed | tablespaces | row | composite, hash | FULLTEXT and |

spatial

≈ 12 min | ≈ 12 min | ≈ 7 min | ≈ 27 min | ≈ 19 min

Then the tutorial (≈ 5 min briefing): build a 100,000-row products table, time five queries with and without indexes, then try FULLTEXT search.

[p.3]
#### 01

###### —

###### Database Apps & Performance

###### Part 01

What a database app is | Three tiers | Performance metrics

![](images/57211253-p3.jpg)

[p.4]
###### What is a database application?

A database application is a program whose main job is entering and retrieving information from a database.

###### Desktop era Web era Planet scale

| Before the mid-1990s | From the mid-1990s | Today |
| --- | --- | --- |
| Airline reservation systems: desktop | Web interfaces become normal. | Facebook still runs on MySQL, plus |
| programs talking to a central | amazon.com ran on an Oracle | caching layers such as Memcached, |
| database. | back-end database. | to serve 3+ billion monthly users |

(2026).

[p.5]
###### Web database applications: three tiers

###### Browser Presentation tier Logic tier Database tier

| Client: renders the | Web server: static content, | Application server: generates | DBMS software + the data it |
| --- | --- | --- | --- |
| front end | maybe cached dynamic | dynamic content, business | manages and protects |
| pages | rules |  |  |

→ request ← response

Cache layer (e.g. Memcached) keeps hot data in memory between app servers and MySQL

Your group project is a web database application. This week we make its database tier fast.

[p.6]
###### Four ways to measure database performance

###### Throughput Execution time

| How much is the database doing? | How long does each job take? |
| --- | --- |
| requests or transactions per second; orders | milliseconds per query, not just how many |
| taken per second | queries |

###### Concurrency Utilization

| How many jobs at the same time? | What % of the time is it busy? |
| --- | --- |
| more concurrent tasks change how resources | = throughput × execution time; near 100% |
| are shared and add waiting | means new requests start to queue |

[p.7]
###### Your turn: which coffee shop would you build?

###### A 10 machines B 1 machine

each makes 1 cup per minute | makes 5 cups per minute (12 s per cup)

Both options cost the same.

On your own · 3 min Compare throughput and execution time. Which option is better if 5, 10 or 20 customers arrive per minute? Post your three answers in the chat.

[p.8]
###### Coffee shop answer: it depends on the load

| Option A (10 machines) | Option B (1 fast machine) |  |
| --- | --- | --- |
| Throughput | 10 cups / min | 5 cups / min |
| Execution time | 60 s per cup | 12 s per cup |
| 5 customers / min | Everyone waits 60 s | Everyone waits 12 s ✔ |
| 10 customers / min | Keeps up: 60 s each ✔ | Overloaded: queue keeps growing |
| 20 customers / min | Overloaded, queue grows slowly ✔ | Overloaded, queue grows fast |

Low execution time wins at low load; high throughput wins at high load. Latency = waiting time + execution time.

[p.9]
###### Latency, concurrency and utilization

Latency = waiting + execution Utilization: how busy is each resource?

waiting in queue | execution | CPU | 45%

| arrives | starts | done |
| --- | --- | --- |
| Memory | 60% |  |

latency (what the user feels)

More concurrent requests → longer queues | Disk | 95%

example values

The new request (red) waits for the four in front of it. | Critical resource: overused, or out of proportion to the

others. Here the disk is the bottleneck.

[p.10]
###### Three tools to make databases fast

###### Indexing Query optimization Partitioning

| Week 2 · today | Week 3 | Week 4 |
| --- | --- | --- |
| Find matching rows without | Write queries the optimizer can | Split a very large table into |
| reading the whole table. | run efficiently, and read the plan it | smaller pieces that are easier to |
| chooses. | search and manage. |  |

All three attack the same enemy: unnecessary disk access.

[p.11]
#### 02

###### —

###### Inside MySQL Storage

###### Part 02

Storage engines | InnoDB | Pages & extents | Tablespaces

![](images/57211253-p11.jpg)

[p.12]
###### MySQL's pluggable storage engine architecture

###### Clients & connectors Workbench · JDBC · Python · Node.js · PHP Plug-in design

The server layer parses and optimizes every query the same way. MySQL Server layer same for every table The storage engine decides how a table's data is stored, locked and

| Connection | indexed. |  |
| --- | --- | --- |
| SQL parser | Optimizer | Caches & buffers |

handling

Storage engine API

Chosen per table:

InnoDB | MyISAM | MEMORY | CSV | ARCHIVE | … | SHOW ENGINES;

```
default CREATE TABLE t (...)
                                                                          ENGINE = InnoDB;
```

File system data files · indexes · logs

[p.13]
###### Choosing an engine changes how a table behaves

| Affects | InnoDB (default) | MyISAM | MEMORY |
| --- | --- | --- | --- |
| Concurrency | Row-level locking | Table-level locking | Table-level locking |
| Transactions | Yes, ACID | No | No |
| Referential integrity | Foreign keys enforced | No foreign keys | No foreign keys |
| Crash recovery | Automatic | Limited (repair tables) | Data lost on restart |
| Physical storage | .ibd tablespace files | .MYD data + .MYI index | RAM only |
| Indexing support | B-tree, FULLTEXT, SPATIAL | B-tree, FULLTEXT, SPATIAL | HASH (default), B-tree |
| Memory caches | Buffer pool: data + indexes | Key cache: indexes only | Everything in memory |

Performance aids differ too, e.g. InnoDB's change buffer and adaptive hash index. This course uses InnoDB.

[p.14]
###### InnoDB: the default engine since MySQL 5.5

A general-purpose engine that balances high reliability and high performance.

###### ACID transactions Row-level locking

| All-or-nothing changes that survive crashes | Many users can update different rows at the |
| --- | --- |
| (Week 6). | same time. |

###### Primary & secondary indexes Foreign key constraints

Rows are stored in primary key order: the | Enforces referential integrity between tables.

clustered index.

Check a table's engine: SHOW CREATE TABLE products;

[p.15]
###### How InnoDB organises storage

Logical structure (what the DBMS manages) is separate from physical structure (files on disk), so storage can change without changing tables or queries.

Tablespace e.g. products.ibd | Tablespace

One or more files holding the data of one or more tables and

Data segment | Index segment | their indexes.

Segment

Extent | Extent

A section of a tablespace, e.g. one for data and one for an index. Grows and shrinks.

Extent

A group of contiguous pages. InnoDB: 64 pages × 16 KB = 1 MB.

Extent | Extent

Page

The unit moved between disk and memory (InnoDB default 16 KB). Holds one or more rows.

Block

Textbook word for a page: the unit read from disk. Its size is a multiple of the OS block (often 4 KB).

[p.16]
###### Why tablespaces? General benefits

###### Allocate space Back up by unit Spread the I/O

| Easier to set space quotas for | Partial backups and recoveries, one | A large object (e.g. a partitioned |
| --- | --- | --- |
| different users. | tablespace at a time. | table) can span several disks and |

controllers.

###### Work on one part Move data

| Take a tablespace offline without | Import or export application data one |
| --- | --- |
| stopping the whole database. | tablespace at a time. |

Exact features vary by DBMS; some of these come from enterprise systems such as Oracle.

[p.17]
###### Types of InnoDB tablespaces

###### System tablespace File-per-table

| ibdata1 | default |
| --- | --- |
| Change buffer and internal data; holds user | One .ibd file per table holding its data and |
| tables only if innodb_file_per_table = OFF. | indexes. Used automatically by CREATE |
| (MySQL 8: the data dictionary is in mysql.ibd.) | TABLE. |

###### General tablespace Undo & temporary

| shared | internal |
| --- | --- |
| One tablespace for many tables. You create it | Undo logs for rolling back changes; temporary |
| with CREATE TABLESPACE. | tables (#innodb_temp). |

[p.18]
###### File-per-table tablespaces: pros and cons

###### Advantages Disadvantages

Space goes back to the OS after TRUNCATE or DROP TABLE

Unused space inside a table's file

| Faster TRUNCATE TABLE | can only be reused by rows of that |
| --- | --- |
| than tables in a shared tablespace | same table |

so space can be wasted if it isn't managed.

| Files can live on separate devices | Many tables = many files |
| --- | --- |
| for I/O optimization, space management or backup | one open file handle and separate fsync calls |

per table.

Default setting:

Each table can grow to 64 TB tables in a shared tablespace share one 64 TB limit

```
innodb_file_per_table = ON
```

[p.19]
###### Creating and using a general tablespace

Create it, then place tables in it

```
CREATE TABLESPACE ts1
  ADD DATAFILE 'ts1.ibd'
  ENGINE = InnoDB;
-- new table in ts1
CREATE TABLE t1 (c1 INT PRIMARY KEY)
  TABLESPACE ts1;
-- move an existing table
ALTER TABLE t2 TABLESPACE ts1;
```

Lesson from this screenshot: the server's default engine was MyISAM, so CREATE TABLESPACE failed until ENGINE = InnoDB was added. ts1.ibd then appears in the data directory.

[p.20]
#### 03

###### —

###### Why Indexes?

###### Part 03

Data keeps growing | Memory hierarchy | Scan vs search

![](images/57211253-p20.jpg)

[p.21]
###### Why database optimization?

###### Data keeps growing Hardware lags behind Disk access dominates

| As data grows, queries slow down. | Don't expect disk speeds to grow | Most of a slow query's time is spent |
| --- | --- | --- |
| Growth is often faster than linear: | exponentially over the next decade. | waiting for data to come off disk. |
| think of Facebook users or the | Buying faster hardware is not |  |
| Amazon catalogue. | enough. |  |

Rule #1 of database performance: disk access is the most expensive thing a database does.

[p.22]
The memory hierarchy: why disk is so slow faster

CPU registers | < 1 ns

5 to 6 orders of magnitude between RAM and a hard disk. Even an SSD is about 1,000× slower than RAM.

CPU cache | ≈ 1 to 10 ns

Main memory (RAM) | 10 to 100 ns

Feel it: if reading RAM took 1 second, reading a hard disk would take more than a day.

SSD | 10s to 100s of μs

Hard disk (HDD) | up to 10s of ms | Disk I/O is unavoidable: data doesn't fit in

memory and must survive shutdowns and

bigger and cheaper | crashes. So databases work hard to read as

few blocks as possible.

Latencies are typical orders of magnitude. Source: en.wikipedia.org/wiki/Memory_hierarchy

[p.23]
###### Guess: how many rows must MySQL read?

```
SELECT * FROM people WHERE id = 123456;
```

The table has 5 million rows and no index. Type 1, 2, 3 or 4 in the chat.

###### 1 2 3 4

###### 5,000,000 About 2,500,000 About 23 Exactly 1

Then think: what would have to be true for the answer to be 23?

[p.24]
###### Two ways to find id = 123456

###### 1 Full table scan 2 Sorted copy + binary search

57 | 3 | 91 | 12 | 77 | 40 | 23 | 66 | 8 | 85 | 34 | 49 | 3 | 8 | 12 | 23 | 34 | 40 | 49 | 57 | 66 | 77 | 85 | 91

1 | 2

reads every row, in order halve the range each step

| 10 rows: fine, only 10 reads. | 5 million rows: ⌈log₂ 5,000,000⌉ = 23 lookups. |
| --- | --- |
| 5 million rows: up to 5 million reads, every time. | But: sorting 5 million rows is expensive, and the copy is |

sorted on one column only.

The idea: keep a small, sorted, auxiliary structure next to the table that points to the rows. That is an index.

[p.25]
#### 04

###### —

###### How Indexes Work

###### Part 04

Index entries | Primary & secondary | Multilevel | B-tree & B+-tree | Composite & hash

![](images/57211253-p25.jpg)

[p.26]
###### How an index works

INDEX sorted by Data | TABLE rows as inserted

Index entry = `<search key, pointer>` Search key: attribute(s) used to look up records

Data | Location | Location | Data

Pointer: where the matching data is

| GLASS | 6 | 1 | SMITH |  |
| --- | --- | --- | --- | --- |
| JONES | 2 | 2 | JONES |  |
| JONES | 9 | 3 | SMITH |  |
| PLEW | 5 | 4 | WILLIAMS |  |
| SMITH | 1 | 5 | PLEW | Why is an index file much smaller than the |

table?

SMITH | 3 | 6 | GLASS

Each entry stores only the key and a pointer, not

SMITH | 7 | 7 | SMITH

the whole row. Many more entries fit in one block,

| SMITH | 100,000 | 8 | WALLACE | so the index needs far fewer blocks. |
| --- | --- | --- | --- | --- |
| WALLACE | 8 | 9 | JONES |  |
| WILLIAMS | 4 | … | … |  |
| 100,000 | SMITH |  |  |  |

[p.27]
###### Worked example: a 300,000-record file

Given | Derive | Cost to find one record

###### 300,000

r | Blocking factor

records

```
bfr = ⌊B / R⌋ = ⌊4,096 / 100⌋
```

###### 3,750

40 records per block block accesses on average

###### 4,096 No index, linear search on a unique key:

###### B

bytes per block | b / 2 (worst case 7,500)

Number of blocks

```
b = ⌈r / bfr⌉ = ⌈300,000 / 40⌉
```

###### 100 7,500 blocks

R bytes per record (fixed, unspanned)

13 block accesses

… 7,500 blocks on disk | File sorted on the key, binary search:

⌈log₂ 7,500⌉

```
Disk work is counted in blocks, the unit read from disk. InnoDB calls them pages (16 KB);
```

this example uses 4 KB blocks to keep the numbers small.

[p.28]
###### Primary index: one entry per block (sparse)

Primary index | Data file sorted by key

- Built on an ordered data file, sorted on a key

block 1 field.

10

12

- One entry per block: the key of the block's

| 10 | 15 | first record, the block anchor. |
| --- | --- | --- |
| block 2 | • So it is sparse (non-dense): far fewer entries |  |

20

20 | than records.

24

27 | • To search: find the last anchor ≤ the key, then

read that one block.

31 | block 3

31

33

42 | 38

block 4

42

anchor key block pointer | 45

49

[p.29]
###### Primary index: how many block accesses?

Entries per

1 Entry size | 2 | 3 Index entries | 4 Index blocks | 5 Search

index block

```
Ri = V + P ⌊4,096 / 15⌋ one per data block ⌈7,500 / 273⌉ ⌈log₂ 28⌉ + 1 data
= 9 + 6 block
```

###### 15 bytes 273 7,500 28 5 + 1

Key field V = 9 bytes, block pointer P = 6 bytes

###### 13 6

binary search on the data file | with the primary index

[p.30]
###### Secondary index: one entry per record (dense)

Secondary index | Data file not sorted on this field

- A second way to reach rows, when a primary

| block 1 | access path already exists. |
| --- | --- |
| 2 | 33 |

- Built on a non-ordering field of the data file.

8 5

- One entry per record, so it is dense.

21 8

- Pointer can be a block pointer (then search inside the block) or a record pointer (exact

block 2

14 | 5

row).

21 | 40

- A table can have many: up to 64 secondary

14 | indexes in InnoDB.

27

33 | block 3

27

36 | 2

36 40

[p.31]
###### Secondary index: how many block accesses?

| Entries per | Plus the data |  |  |  |
| --- | --- | --- | --- | --- |
| 1 Index entries | 2 | 3 Index blocks | 4 Binary search | 5 |
| index block | block |  |  |  |

```
one per record ⌊4,096 / 15⌋ ⌈300,000 / 273⌉ ⌈log₂ 1,099⌉ 11 + 1
```

###### 300,000 273 1,099 11 12

Search on a UNIQUE key, V = 9 bytes, block pointer = 6 bytes

###### 3,750 12

no index: linear search (file not sorted on this key) | with a secondary index

[p.32]
###### Multilevel index: an index on the index

The rule

Level 3 (top) | 1 block

An index is itself an ordered file, so build a primary index on it. Repeat until the top level fits in one block.

Our example

Level 2 | 5 blocks | Fan-out = 273 entries per block. 1,099 →

5 → 1 block: 3 levels.

Cost = levels + 1 = 4 block accesses

Level 1 | … | 1,099 blocks

Data file | … 7,500 blocks

Why must level 1 be bigger than one block? If it fits in one block, it already is the top level.

[p.33]
###### Multilevel search, step by step

Find key 157,342 among 300,000 unique keys (1 to 300,000). Fan-out = 273.

Level 3

1 | 1 | 74,530 | 149,059 | 223,588 | 298,117 | 4 block reads

1 block

1 Top block: 149,059 ≤ 157,342 < 223,588 → level-2 block 3

Level 2

| 2 | 149,059 | … | 157,249 157,522 | … | Level-2 block 3: 157,249 ≤ 157,342 < |
| --- | --- | --- | --- | --- | --- |
| 5 blocks | 2 |  |  |  |  |

157,522 → level-1 block 577

3 Level-1 block 577: find 157,342 →

Level 1 | pointer to its data block

```
3 157,249 … 157,342 … 157,521
```

1,099 blocks

4 Data block: read the row

Data file

4 | … | row 157,342 | …

7,500 blocks

Each read narrows the search 273× (the fan-out); binary search only halves it. Binary search on level 1: 11 + 1 = 12 reads. Multilevel: 3 + 1 = 4.

[p.34]
###### From thousands of reads to a handful

≈ 940× fewer block reads: 3,750 → 4

Real databases use B+-trees: multilevel indexes that stay balanced as rows are added and removed. With big pages, 3 or 4 levels cover millions of rows.

Log scale. Same 300,000-record file; values from the worked examples.

[p.35]
###### B-tree: a balanced multilevel index

Inside one node

###### A B-tree of order m

- Every node has at most m children

P1 | K1 | P2 | K2 | P3

- Every internal node except the root has at least ⌈m/2⌉ children
- A node with k children holds exactly k − 1 keys
- All leaves are at the same depth (the tree is balanced)

In a database: each node is one disk block, kept between

half-full and full. The spare room absorbs new entries; nodes | keys < K1 | K1 < keys < K2 | keys > K2

split or merge to keep the tree balanced. K = search key P = pointer to a child node (a disk block)

[p.36]
###### B-tree insertion, step by step

Each node has at most 3 children (2 keys). Insert 1, 2, 3, 4, 5, 6, 7.

| Insert 1, 2 | Insert 3: leaf overflows, | Insert 4, 5: split again | Insert 6, 7: root splits, tree |
| --- | --- | --- | --- |
| 1 | 2 split | 3 | 4 grows |

4

2 | 2 4

1 2

| 2 | 6 |  |  |  |
| --- | --- | --- | --- | --- |
| 1 | 3 | 1 | 3 | 5 |
| 1 | 3 | 5 | 7 |  |

Full? Split around the

Follow the keys down | Room in the leaf? | median and push the

Start at the root

to a leaf | Insert. Done. | median up. Repeat if

the parent is full.

Red key = the median that moved up. Example after en.wikipedia.org/wiki/B-tree

[p.37]
###### B-tree vs B+-tree

###### B-tree data pointers at every level B+-tree data pointers only in the leaves

30 60 | 30 60

10 20 | 40 50 | 70 80 | 10 20 | 30 40 50 | 60 70 80

- data pointer on every key ■ data pointer → next-leaf pointer

| Why can a B+-tree have fewer levels? | What are the leaf-to-leaf pointers for? |
| --- | --- |
| Internal nodes hold only keys and child pointers, no data pointers, | Range queries and ORDER BY: find the first key, then walk along |
| so more keys fit in each block: higher fan-out, fewer levels. | the leaves in order without going back up the tree. |

[p.38]
###### B+-tree range scan, step by step

WHERE price BETWEEN 35 AND 65 on the B+-tree from the last slide | 3 block reads

1 Root: 30 ≤ 35 < 60 → go to the middle leaf

```
1 30 60
```

2 Leaf [30 40 50]: skip 30, keep 40 and 50

3 Next-leaf link → [60 70 80]: keep 60; 70 > 65, so stop

```
10 20 30 40 50 60 70 80
```

One descent, then a walk along the leaves.

| not read | 70 > 65: stop |  |
| --- | --- | --- |
| 2 | 3 | The keys come out in order, so ORDER BY |

price is free.

Result, already sorted: | 40 | 50 | 60

A plain B-tree has no leaf links: to reach the next key it must go back up through the parent, so range scans read more blocks.

[p.39]
###### How InnoDB uses B+-trees

###### Clustered index Secondary index

PRIMARY KEY (id): the table itself | INDEX (category)

400 | 800 | Home | Toys

id 1 … 399 | id 400 … 799 | id 800 …

```
(Books, 97) (Home, 7) (Toys, 18)
(Books, 842) (Office, 3) (Toys, 64)
```

leaves hold (key, primary key) leaves hold the full rows

Covering index: if the index holds every column the query Lookup by category: search the secondary index, get the id, needs, skip the second search. e.g. COUNT(*) … WHERE then search the clustered index for the row. Two tree searches.

```
category = 'Books'
```

[p.40]
###### Index on multiple attributes (composite index)

| INDEX (city, age) | Which queries can seek with it? |  |  |
| --- | --- | --- | --- |
| city | age | Query | Why |
| Da Nang | 21 |  |  |
| WHERE city = 'Hanoi' | ✔ leftmost column |  |  |
| Da Nang | 35 |  |  |
| WHERE city = 'Hanoi' AND age = 22 | ✔ both columns, in order |  |  |
| Hanoi | 19 |  |  |
| Hanoi | 22 | WHERE city = 'Hanoi' AND age > 20 | ✔ equality first, then range |
| Hanoi | 40 | WHERE age = 22 | ✘ age is not the leftmost column |
| HCMC | 18 |  |  |
| ORDER BY city, age | ✔ already in this order |  |  |
| HCMC | 25 |  |  |
| HCMC | 31 |  |  |
| Sorted by city first, then by age within each city, like a | Why not two separate indexes? If many rows match city = X and many match |  |  |
| phone book sorted by last name, then first name. | age = Y, but few match both, each single index still returns many rows. The |  |  |

composite index jumps straight to the few.

[p.41]
###### Hash index: a direct jump for equality

Good for

| 0 | Books → rows | ✔ = and <=> lookups, very fast |
| --- | --- | --- |
| 'Books' | Not for |  |
| 1 | ✘ ranges: <, >, BETWEEN |  |

✘ ORDER BY ✘ part of a key: only whole keys

```
'Toys' 2 Toys → rows Office → rows
                hash( )
```

Collision: two keys in one bucket, chained

key → bucket no. | 3

```
'Office'
```

4

In MySQL: the MEMORY engine uses HASH indexes by default. InnoDB indexes are B+-trees: write USING HASH on an InnoDB table and you silently get a B-tree (SHOW INDEXES says BTREE). InnoDB's adaptive hash index is internal and automatic. A B-tree can use any leftmost prefix of the key; a hash index cannot.

[p.42]
#### 05

###### —

###### Using Indexes Well

###### Part 05

SQL syntax | EXPLAIN | Trade-offs | Guidelines | FULLTEXT & spatial

![](images/57211253-p42.jpg)

[p.43]
###### Creating and managing indexes in SQL

Create an index | Define it with the table

```
CREATE INDEX idx_category CREATE TABLE products (
  ON products (category); id INT PRIMARY KEY, -- indexed
                                                       price DECIMAL(10,2),
CREATE INDEX idx_name INDEX idx_price (price)
  ON people (last_name, first_name); );
```

Add one with ALTER TABLE | Inspect and remove

```
ALTER TABLE products SHOW INDEXES FROM products;
  ADD INDEX idx_price_created
     (price, created_at); DROP INDEX idx_category
                                                       ON products;
```

Column order matters: (last_name, first_name) and (first_name, last_name) are different indexes.

[p.44]
###### Is my index used? Ask EXPLAIN

```
EXPLAIN SELECT COUNT(*) FROM products WHERE category = 'Books';
```

```
          type possible_keys key rows Extra
Before ALL NULL NULL ≈ 100,000 Using where
After ref idx_category idx_category ≈ 12,500 Using index
```

Selected EXPLAIN columns; row counts are optimizer estimates and will differ on your data.

type ALL = full table scan · index = full index scan · ref / range = key the index actually chosen (NULL = none). index lookup.

rows estimated rows to examine: smaller is better. | Extra "Using index" = covering: answered from the index alone.

Compare without dropping it: … FROM products IGNORE INDEX (idx_category) WHERE … Week 3: EXPLAIN in depth

[p.45]
###### Indexes are a trade-off

###### Advantages Disadvantages

- Find rows without scanning the whole table • Extra disk space for every index
- Faster joins on indexed columns • Slower INSERT, UPDATE and DELETE: each index must be updated too
- Faster ORDER BY and GROUP BY
  - More indexes for the optimizer to consider
- Enforce uniqueness (PRIMARY KEY, UNIQUE)
  - Little benefit when a condition matches a large
- Covering indexes answer queries without touching share of rows rows

[p.46]
###### When does an index help? Selectivity

Selectivity = how few rows a condition matches. The fewer, the more an index helps.

High selectivity: few rows | Low selectivity: many rows

```
id = 123456 category = 'Books' price >= 0
```

| 1 row of 100,000 | ≈ 1 in 8 rows | every row |
| --- | --- | --- |
| index helps a lot | it depends | a full scan is cheaper |

Exception: covering indexes. A COUNT(*) on a low-selectivity Why can a scan win? Following an index to many scattered column can still be faster from a small index than from the full rows costs more reads than reading the table straight through. table.

[p.47]
###### Why a full scan can beat an index

WHERE price < 400 matches about 40% of rows (10 of 24). 6 data pages × 4 rows; red rows match.

| Full table scan | Through INDEX(price) |
| --- | --- |
| index, sorted | page reads, in index order |

```
12 → p3
```

p3 | p1 | p5 | p2 | p6

```
35 → p1
58 → p5
```

91 → p2 | p1 | p4 | p3 | p5 | p2

```
120 → p6
```

p1 | p2 | p3 | p4 | p5 | p6 | 166 → p1

same page again (unless still cached)

```
203 → p4
```

reads p1 → p6 once each, in order | 250 → p3

###### 10 page reads

```
318 → p5
```

6 page reads 377 → p2 random jumps, plus the index pages sequential: the disk reads ahead

Many matches spread over most pages → the scan wins. Few matches (high selectivity) → the index wins. The optimizer estimates both costs and picks the cheaper one.

[p.48]
###### Guideline 1: index for your retrieval queries

For each important query, identify:

```
SELECT p.name, p.price 5
```

1 | 1 Which tables does the query access?

```
FROM products p
JOIN order_items oi 1
```

Which attributes appear in selection (WHERE) 2

ON oi.product_id = p.id | 4 | conditions?

```
WHERE p.category = 'Books' 2
```

3 Is each condition an equality, inequality or range?

```
AND p.price BETWEEN 10 AND 50; 3
```

order_items is illustrative: it is not in the tutorial database. | 4 Which attributes link tables (JOIN conditions)?

5 Which attributes are retrieved?

2 and 4 are your index candidates. 3 decides the column order of a composite index: equality columns first, then the range column.

[p.49]
###### Composite index: column order matters

WHERE category = 'Books' AND price BETWEEN 10 AND 50 equality first, then a range

```
INDEX (category, price) INDEX (price, category)
 (Books, 5) (5, Books)
```

3 entries read, 3 match

```
(Books, 12) (8, Home)
```

Seek straight to (Books, 10), | 7 entries read, 3 match

```
(Books, 33) (12, Books)
```

read until the price passes 50. The seek can only use price, a

(Books, 48) | The matches sit together: one | (15, Toys)

range. category is checked entry

(Books, 72) | short slice. | (25, Home)

by entry, so it filters but cannot

(Home, 8) | (30, Toys) | narrow the seek.

```
(Home, 25) (33, Books)
(Home, 41) (41, Home)
(Toys, 15) (48, Books)
(Toys, 30) (72, Books)
```

Rule: equality columns first, then the range column. After a range condition, later index columns can only filter, not seek.

[p.50]
###### Guideline 2: watch your modification queries

For each modification, identify:

```
UPDATE products 1 2
```

###### SET stock = stock - 1 4 1 Which tables are updated?

```
WHERE id = 42; 3
```

2 Which operation: insert, update or delete?

Which attributes are in the WHERE of the update or

3 = index candidates | 3

delete? The database must find the rows to change, just like a SELECT.

Here id is the primary key, so it is already indexed. DELETE … WHERE 4 Which attributes does the update change? category = 'Toys' would benefit from INDEX(category).

4 = think twice before indexing. Every change to an indexed column must also update the index, so frequently updated columns make writes slower.

[p.51]
###### FULLTEXT search in practice

Tutorial extra: import bbc-articles.csv, then search its text column.

CREATE FULLTEXT INDEX ft_text ON articles (`text`); | Boolean mode operators

```
-- natural language mode, with a relevance score
SELECT category, +word
```

must contain

```
      MATCH(`text`) AGAINST ('Artificial Intelligence'
            IN NATURAL LANGUAGE MODE) AS score
FROM articles
                                                                               -word
```

ORDER BY score DESC | must not contain

```
LIMIT 5;
-- boolean mode
```

| word | optional: ranks higher if |
| --- | --- |
| SELECT * FROM articles | present |

```
WHERE MATCH(`text`) AGAINST ('+Database MySQL' IN BOOLEAN MODE);
                                                                               '+Database MySQL'
```

must contain Database; MySQL is optional but ranks higher

[p.52]
###### Quick check: answer in the chat

###### Q1 Q2 Q3

| You have INDEX (city, age). Which | Best index type for WHERE price | 7,500 data blocks, 273 index |
| --- | --- | --- |
| condition can NOT seek with it? | BETWEEN 100 AND 200? | entries per block. How many blocks |

does the primary index need?

1 | city = 'Hanoi' | 1 Hash | 1 28

2 age = 22 | 2 B+-tree | 2 273

3 | city = 'Hanoi' AND age = 22 | 3 FULLTEXT | 3 7,500

[p.53]
###### Key takeaways

Disk access dominates the cost so count and minimise block reads Next week · W3

###### An index = sorted <key, pointer> entries

Query optimization multilevel B+-trees cut thousands of reads to a handful

WHERE YEAR(Bdate) = 1990 ignores your index on Bdate. Why? InnoDB: clustered PK + secondary indexes composite indexes follow the leftmost-prefix rule

Indexes speed reads but cost writes and space Also: AND vs OR, join order, subqueries vs joins index WHERE and JOIN columns, then check with EXPLAIN

[p.54]
###### Tutorial this week: build a 100,000-row playground

| 1 | 2 | 3 | 4 |
| --- | --- | --- | --- |
| Create the database | Create products | Insert sample data | Check the indexes |

```
CREATE DATABASE shopping; id, name, category, CALL insert_sample_ SHOW INDEXES
USE shopping; price, stock, created_at products(); FROM products;
```

What the generated data looks like

- 100,000 products (change the number in the WHILE loop)
- 8 categories: Electronics, Computer, Books, Clothing, Toys, Home, Before you index anything: SHOW INDEXES lists

Grocery, Office | only PRIMARY (on id). Every other query starts as a full

table scan.

- price: random 0 to 1,000 · stock: 0 to 999
- created_at: a random day in the last 365 days Inserting 100,000 rows takes a while, so start it early.

[p.55]
###### Predict before you measure

For each tutorial query: will an index help, and which one? Write your guess, then test it.

# | Tutorial query | Think about… | Your prediction

1 | Count products in category 'Books' | only 8 categories; covering index?

2 | Count price > 800 AND created in the last 100 days | one index or a composite one?

3 | Count price < 100 OR created in the last 50 days | can one index serve both sides of OR?

4 | Count categories containing the letter 'i' | LIKE '%i%' and the leftmost prefix

5 | The 100 most expensive products | ORDER BY price DESC LIMIT 100

Then try FULLTEXT: find articles relevant to Artificial Intelligence in bbc-articles.

[p.56]
###### How to measure: with vs without an index

| 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- |
| Run it | EXPLAIN it | CREATE INDEX | Re-run + EXPLAIN | Compare |
| note the duration | type, key, rows | on the column(s) you | did key change? fewer | then IGNORE INDEX or |
| MySQL reports | chose | rows? | DROP INDEX to reset |  |

```
SELECT COUNT(*) FROM products WHERE category = 'Books';
EXPLAIN SELECT COUNT(*) FROM products WHERE category = 'Books';
CREATE INDEX idx_category ON products (category);
-- repeat the SELECT and the EXPLAIN, then compare
```

| Run each query 2 or 3 times. The first run may read from disk; | Record a small table: query · time without index · time with |
| --- | --- |
| later runs often hit the buffer pool in memory. | index · index used (key). |

[p.57]
##### Thank you

###### Questions?

[p.58]
Copyright © 2023 RMIT University Vietnam

### W2 - Tutorials
###### Week 2 Tutorials

###### Preparation

Create a new database, for example, **shopping**

```
CREATE DATABASE shopping;
```

Select the database

```
USE shopping;
```

Create a sample table, **products**

```
CREATE TABLE products (
  id INT PRIMARY KEY AUTO_INCREMENT,
  name VARCHAR(100),
  category VARCHAR(50),
  price DECIMAL(10,2),
  stock INT,
  created_at DATETIME
);
```

Create a stored procedure (you will learn about it later in the course) to insert sample data. In this sample, we insert 100,000 products. You can change it (at the beginning of the WHILE loop) to a different number if needed

```
DELIMITER $$
CREATE PROCEDURE insert_sample_products()
BEGIN
  DECLARE i INT DEFAULT 0;

  WHILE i < 100000 DO
    INSERT INTO products (name, category, price, stock, created_at)
    VALUES (
      CONCAT('Product ', (i + 1)),
      ELT(FLOOR(1 + RAND() * 8), 'Electronics', 'Computer', 'Books', 'Clothing', 'Toys', 'Home', 'Grocery', 'Office'),
      ROUND(RAND() * 1000, 2),
      FLOOR(RAND() * 1000),
      NOW() - INTERVAL FLOOR(RAND() * 365) DAY
    );
    SET i = i + 1;
  END WHILE;
END$$
DELIMITER ;
```

Execute the stored procedure to insert sample products (this will take a while)

```
CALL insert_sample_products();
```

###### Exercises

Execute the following query to view indexes of a table (for example, products)

```
SHOW INDEXES FROM products;
```

Write SQL queries to answer the following questions with and without indexes:

1. Find the number of products whose category is 'Books'.
2. Find the number of products whose prices are greater than 800 AND were created in the last 100 days.
3. Find the number of products whose prices are less than 100 OR were created in the last 50 days.
4. Find the number of products whose category contains the letter 'i'.
5. Find the 100 most expensive products.

###### More exercises: FULLTEXT index

Use MySQL Workbench to import data from the bbc-articles.csv file (source: https://www.kaggle.com/datasets/yufengdev/bbc-fulltext-and-category ) to a new table.

You can follow the instructions here: https://dev.mysql.com/doc/workbench/en/wb-admin-export-import-table.html

Find the articles that are relevant to Artificial Intelligence

You can create a FULLTEXT index for the `text` column:

https://dev.mysql.com/doc/refman/8.0/en/create-index.html

Now, you can use MATCH() AGAINST() to search

https://dev.mysql.com/doc/refman/8.4/en/fulltext-search.html

Perform searches in natural language mode

https://dev.mysql.com/doc/refman/8.4/en/fulltext-natural-language.html

**Natural language search:**

```
SELECT *
FROM articles
WHERE MATCH(`text`) AGAINST ('Artificial Intelligence' IN NATURAL LANGUAGE MODE);
```

**Display a relevance score:**

```
SELECT *,
       MATCH(`text`) AGAINST ('Database Applications' IN NATURAL LANGUAGE MODE) AS score
FROM articles;
```

And perform searches in boolean mode

https://dev.mysql.com/doc/refman/8.4/en/fulltext-boolean.html

**Boolean search:** require 'Artificial' and exclude 'Intelligence'.

```
SELECT *
FROM articles
WHERE MATCH(`text`) AGAINST ('+Artificial -Intelligence' IN BOOLEAN MODE);
```

Terms without + or - are optional. In the following example, 'Database' is required and 'MySQL' is optional; a match on 'MySQL' ranks higher.

```
SELECT *
FROM articles
WHERE MATCH(`text`) AGAINST ('+Database MySQL' IN BOOLEAN MODE);
```

###### Student Guide (If you need step by step guiding)

###### Before you start

Today you will build a table of 100,000 products, then run five queries twice: once without an index and once with an index you choose. Each time you will check how MySQL ran the query. By the end you should be able to:

- read **EXPLAIN** and tell whether a query used an index;
- choose the right index for a query: one column, or several columns in the right order;
- spot queries that no ordinary index can help, and say why.

**You need:** MySQL Server and Workbench from Week 1, and this week's lecture slides open (slides 37–49 are used most).

**One setting to check first:** in Workbench, open _Edit → Preferences → SQL Editor_ (on macOS, _MySQL Workbench → Preferences → SQL Editor_). Set _DBMS connection read timeout_ to 600, click OK, then choose _Query → Reconnect to Server_. You did this in Week 1, step 8. Without it, long statements stop with Error 2013 after 30 seconds.

###### How to work through each exercise

1. **Predict.** Before running anything, write down what you expect. Wrong guesses are fine; they are where you learn the most.
2. **Run and measure.** Follow the steps exactly and record your numbers.
3. **Explain.** Answer the numbered questions (**Q1**, **Q2**, …) in your own notes. Your tutor will go through them at the end of the class.

The data is random, so your numbers will be close to the ones in this worksheet, not identical. That is expected.

###### Your results table

Copy this table into your notes and fill it in as you go. Part B explains each column.

| # | Index you created | type / key before | type / key after | Rows read before | Rows read after | Time before (ms) | Time after (ms) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 |  |  |  |  |  |  |  |
| 2 |  |  |  |  |  |  |  |
| 3 |  |  |  |  |  |  |  |
| 4 |  |  |  |  |  |  |  |
| 5 |  |  |  |  |  |  |  |

###### Part A: Build your playground (about 15 minutes)

###### Step 1. Create and select the database

```
CREATE DATABASE IF NOT EXISTS shopping;
USE shopping;
```

**USE** makes **shopping** the default, so later statements can say **products** instead of **shopping.products**.

###### Step 2. Create the products table

```
CREATE TABLE products (
  id INT PRIMARY KEY AUTO_INCREMENT,
  name VARCHAR(100),
  category VARCHAR(50),
  price DECIMAL(10,2),
  stock INT,
  created_at DATETIME
);
```

###### Step 3. Create the procedure that generates data

You will study stored procedures in Week 5. For now, copy the whole block and run it with _Execute All_ (Ctrl+Shift+Enter, or the lightning-bolt button) with nothing selected.

```
DELIMITER $$
CREATE PROCEDURE insert_sample_products()
BEGIN
  DECLARE i INT DEFAULT 0;
  WHILE i < 100000 DO
    INSERT INTO products (name, category, price, stock, created_at)
    VALUES (
      CONCAT('Product ', (i + 1)),
      ELT(FLOOR(1 + RAND() * 8), 'Electronics', 'Computer', 'Books', 'Clothing', 'Toys',
          'Home', 'Grocery', 'Office'),
      ROUND(RAND() * 1000, 2),
      FLOOR(RAND() * 1000),
      NOW() - INTERVAL FLOOR(RAND() * 365) DAY
    );
    SET i = i + 1;
  END WHILE;
END$$
DELIMITER ;
```

What the important lines do:

- **DELIMITER $$** lets the procedure body contain **;** without Workbench thinking the statement has ended. **DELIMITER ;** switches back (keep the space).
- The **WHILE** loop runs the **INSERT** 100,000 times.
- **ELT(FLOOR(1 + RAND() * 8), …)** picks one of the 8 categories at random, so each gets about 1 row in 8.
- **ROUND(RAND() * 1000, 2)** makes a price from 0.00 to 999.99; **NOW() - INTERVAL … DAY** makes a date within the last 365 days.

Creating the procedure stores the code only. No rows are inserted yet.

###### Step 4. Load the data

The tutorial page runs the procedure with a plain **CALL** (Option A). **Option B** wraps the same CALL in one transaction: it does exactly the same work, much faster. You will run both and measure the difference. Do the parts below in order, and run each code block on its own.

Run each option **once only**, and do not skip 4b: every **CALL** adds another 100,000 rows.

**4a. Option A: the plain CALL.** First note MySQL's count of forced disk writes, then load the data, then check the count again.

```
SHOW GLOBAL STATUS LIKE 'Innodb_os_log_fsyncs';   -- write down the Value
```

```
CALL insert_sample_products();
```

```
SHOW GLOBAL STATUS LIKE 'Innodb_os_log_fsyncs';   -- write down the new Value
```

The **CALL** can take from about a minute to several minutes. **While it runs, read Part B.** Record its _Duration_ from the Output panel. If it stops with Error 2013, see _If you get stuck_ at the end.

**4b. Empty the table.**

```
TRUNCATE TABLE products;
SELECT COUNT(*) FROM products;   -- should be 0
```

**TRUNCATE** removes every row but keeps the table and the procedure.

**4c. Option B: the same CALL inside one transaction.**

```
SHOW GLOBAL STATUS LIKE 'Innodb_os_log_fsyncs';   -- write down the Value
```

```
START TRANSACTION;
CALL insert_sample_products();
COMMIT;
```

```
SHOW GLOBAL STATUS LIKE 'Innodb_os_log_fsyncs';   -- write down the new Value
```

Workbench shows a _Duration_ for each of the three lines; add them up.

**4d. Compare.** Copy this table into your notes. _Disk log writes_ is the second Value minus the first.

|  | Option A: plain CALL | Option B: one transaction |
| --- | --- | --- |
| Time (seconds) |  |  |
| Disk log writes |  |  |

**Check:** on a test server, Option A took about 41 seconds with 108,312 disk log writes, and Option B about 1.6 seconds with 2,075. Your numbers will differ, but the gap should be just as large.

**Q1.** Both options inserted the same 100,000 rows. How many times slower was Option A, and how many more disk log writes did it make? MySQL normally commits every statement on its own (_autocommit_), and at every commit it must write to disk so the data survives a power cut. Using slides 21–22, explain where Option A's extra time goes.

###### Step 5. Check your table

```
SELECT COUNT(*) FROM products;
SELECT category, COUNT(*) AS n
FROM products
GROUP BY category
ORDER BY n DESC;
SHOW INDEXES FROM products;
```

**Check:** 100,000 rows in total; each category close to 12,500; and **SHOW INDEXES** returns exactly one row. If you see 200,000 rows, you ran **CALL** twice: run **TRUNCATE TABLE products;**, then Option B once.

**Q2.** **SHOW INDEXES** lists one index. Which column is it on, and why does that column have an index although you never created one? (Hint: slides 14 and 39.)

###### Part B: Your measuring toolkit

You will use the same three tools in every exercise. Queries on 100,000 rows finish in milliseconds and times jump around, so **the plan and the number of rows read are your main evidence; time is supporting detail.**

###### Two Workbench habits

- **Run one statement:** click inside it and press Ctrl+Enter (Cmd+Enter on macOS).
- **Run a whole script:** select nothing and press Ctrl+Shift+Enter. Each statement that returns rows opens its own result tab at the bottom (_Result 1_, _Result 2_, …).

###### Tool 1. Time

Run the query three times and record the middle value from the _Duration_ column in Workbench's Output panel. The first run can be slower because data is still being read from disk into memory.

- _Duration_ shows seconds with 3 decimals, so a very fast query shows as 0.000 sec. When that happens, use the time from EXPLAIN ANALYZE instead (Tool 3).
- Workbench quietly adds **LIMIT 1000** to a **SELECT ***. Before timing one, change _Limit to 1000 rows_ to _Don't Limit_ in the toolbar.

###### Tool 2. EXPLAIN: how MySQL plans to run the query

Put **EXPLAIN** in front of any **SELECT**:

```
EXPLAIN SELECT COUNT(*) FROM products WHERE category = 'Books';
```

Look at five columns: **type**, **possible_keys**, **key**, **rows** and **Extra** (slide 44).

| You see | In column | It means |
| --- | --- | --- |
| ALL | type | Full table scan: every row is read |
| index | type | The whole index is read from start to end, without jumping to a starting point |
| range | type | MySQL jumps to a starting point in the index and reads one slice |
| ref | type | MySQL jumps straight to entries equal to a value |
| NULL | key | No index was used |
| Using index | Extra | The answer came from the index alone; the table rows were never read |
| Using where | Extra | Rows or index entries are checked against the WHERE condition after being read |
| Using filesort | Extra | MySQL had to sort the results itself |
| Backward index scan | Extra | The index was read from the end towards the start |

**rows** is only MySQL's **estimate**, and it can be far off. Tool 3 gives real numbers.

###### Tool 3. EXPLAIN ANALYZE: what really happened

```
EXPLAIN ANALYZE SELECT COUNT(*) FROM products WHERE category = 'Books';
```

This actually runs the query and reports the real rows and milliseconds of each step. Workbench shows the result in one cell: right-click it and choose _Open Value in Viewer_. Read it from the most indented line upwards.

**Rows read:** the **rows=** on the most indented line, the scan or index line, is how many rows or index entries MySQL actually read. For example, _Table scan on products … rows=100000_ means every row was read. Use this number for the _Rows read_ columns of your results table.

An example, from Exercise 1 before any index:

```
-> Aggregate: count(0)  (cost=11086 rows=1) (actual time=23.9..23.9 rows=1 loops=1)
    -> Filter: (products.category = 'Books')  (cost=10088 rows=9984) (actual time=0.0763..23.3 rows=12428 loops=1)
        -> Table scan on products  (cost=10088 rows=99836) (actual time=0.0725..16.6 rows=100000 loops=1)
```

- **Rows read:** 100,000, from the most indented line.
- **Time:** the second number of **actual time** on the top line, here 23.9 ms.
- The **cost=… rows=…** before **actual time** is MySQL's estimate, made before running. Compare it with the real numbers, but do not record it.

###### Commands for managing indexes

```
CREATE INDEX idx_category ON products (category);   -- create (name: idx_ + column)
ANALYZE TABLE products;                             -- refresh MySQL's estimates
SHOW INDEXES FROM products;                         -- list the indexes
DROP INDEX idx_category ON products;                -- remove
-- Compare without dropping: tell MySQL to ignore, or to use, one index
SELECT COUNT(*) FROM products IGNORE INDEX (idx_category) WHERE category = 'Books';
SELECT COUNT(*) FROM products FORCE INDEX (idx_category) WHERE category = 'Books';
```

**ANALYZE TABLE** refreshes the statistics MySQL uses to choose a plan. It changes no data; run it after creating an index so EXPLAIN works with up-to-date numbers.

**Clean-up rule:** at the end of every exercise, drop the indexes you created, so **SHOW INDEXES** lists only **PRIMARY**. Indexes left over from one exercise can change the plan of the next.

###### Exercise 1: Count the products in 'Books' (worked example)

**Task:** find the number of products whose category is 'Books'. This exercise shows every step in full; later exercises follow the same pattern.

**Predict:** only 1 product in 8 is a Book. Will an index on **category** make this count much faster, a little faster, or no faster? Write your guess down.

###### Step 1. Write and run the query

Try writing it yourself first, then compare:

```
SELECT COUNT(*) FROM products WHERE category = 'Books';
```

**Check:** the answer should be close to 12,500.

###### Step 2. Measure before the index

Run this script with nothing selected (Ctrl+Shift+Enter):

```
SHOW INDEXES FROM products;
EXPLAIN SELECT COUNT(*) FROM products WHERE category = 'Books';
EXPLAIN ANALYZE SELECT COUNT(*) FROM products WHERE category = 'Books';
```

Then click inside the Step 1 query and run it on its own three times (Ctrl+Enter). Note the middle _Duration_.

**Check:** **SHOW INDEXES** lists only **PRIMARY**. EXPLAIN shows **type = ALL** and **key = NULL**. The most indented line of EXPLAIN ANALYZE says _Table scan on products … rows=100000_.

**Record** the _before_ columns of row 1 in your results table: type and key from EXPLAIN, rows read from EXPLAIN ANALYZE, and the time.

![](images/57216965-week2-diagram-1-full-table-scan.png)

_Diagram 1: full table scan · the clustered index walked leaf by leaf_

**Picture it:** this is what you just measured. The table itself is a B+-tree sorted by **id** (slide 39), so MySQL has to check every row in every leaf.

###### Step 3. Create the index

```
CREATE INDEX idx_category ON products (category);
ANALYZE TABLE products;
SHOW INDEXES FROM products;
```

**Check:** **SHOW INDEXES** now lists two indexes: **PRIMARY** on **id** and **idx_category** on **category**.

###### Step 4. Measure again

The same script as Step 2, without **SHOW INDEXES**:

```
EXPLAIN SELECT COUNT(*) FROM products WHERE category = 'Books';
EXPLAIN ANALYZE SELECT COUNT(*) FROM products WHERE category = 'Books';
```

Time the Step 1 query three times again, then fill in the _after_ columns of row 1.

**Q3.** What changed in **type**, **key**, **Extra** and the number of rows read? About how many times faster was the query?

**Q4.** **Extra** now says _Using index_, and EXPLAIN ANALYZE says _Covering index lookup_. Using slide 39, explain how MySQL counted the Books products without reading a single row of the table. Hint: what does each entry in **idx_category** contain, and how are the entries ordered?

**Look closer:** EXPLAIN's **rows** column is only an estimate. How far is it from the real **rows=** in EXPLAIN ANALYZE?

###### Step 5. Change one word: ask for whole rows

First change _Limit to 1000 rows_ to _Don't Limit_ in the Workbench toolbar. Then run:

```
EXPLAIN SELECT * FROM products WHERE category = 'Books';
EXPLAIN ANALYZE SELECT * FROM products WHERE category = 'Books';
EXPLAIN SELECT * FROM products IGNORE INDEX (idx_category) WHERE category = 'Books';
EXPLAIN ANALYZE SELECT * FROM products IGNORE INDEX (idx_category) WHERE category = 'Books';
```

For the time, read the second number of **actual time** on the top line of each EXPLAIN ANALYZE result.

**Q5.** Compare with Step 4: which words disappeared from **Extra**, and from the EXPLAIN ANALYZE line? What extra work must MySQL now do for each of the roughly 12,500 matching entries? (Slide 39 again.)

**Look closer:** was the index still faster than **IGNORE INDEX**? Would that stay true on a table too big to fit in memory? (Slide 47.)

![](images/57216949-week2-diagram-2-idx-category.png)

_Diagram 2: idx_category · one jump, a walk along the leaves, and the extra lookup for SELECT *_

**Check your thinking:** answer Q4 and Q5 first, then compare your answers with this picture of **idx_category**.

###### Clean up

```
DROP INDEX idx_category ON products;
SHOW INDEXES FROM products;   -- only PRIMARY again
```

###### Exercise 2: price > 800 AND created in the last 100 days

**Task:** find the number of products whose price is greater than 800 **and** that were created in the last 100 days.

**Predict:** you will try two designs: (a) two separate indexes, one on each column; (b) one index on both columns together. Which do you expect to be faster, and why?

###### Step 1. Write and run the query

Hint: "in the last 100 days" means **created_at >= NOW() - INTERVAL 100 DAY**.

```
SELECT COUNT(*) FROM products
WHERE price > 800
  AND created_at >= NOW() - INTERVAL 100 DAY;
```

**Check:** about 20% of prices are above 800 and about 27% of dates fall in the last 100 days, so expect roughly 20% × 27% × 100,000 ≈ 5,400.

###### Step 2. Measure before any index

```
SHOW INDEXES FROM products;   -- only PRIMARY
EXPLAIN SELECT COUNT(*) FROM products
WHERE price > 800 AND created_at >= NOW() - INTERVAL 100 DAY;
EXPLAIN ANALYZE SELECT COUNT(*) FROM products
WHERE price > 800 AND created_at >= NOW() - INTERVAL 100 DAY;
```

Time the Step 1 query three times, then record the _before_ columns of row 2.

**Check:** **type = ALL**, and the most indented line of EXPLAIN ANALYZE says _Table scan on products … rows=100000_.

###### Step 3. Try two separate indexes

```
CREATE INDEX idx_price   ON products (price);
CREATE INDEX idx_created ON products (created_at);
ANALYZE TABLE products;
EXPLAIN SELECT COUNT(*) FROM products
WHERE price > 800 AND created_at >= NOW() - INTERVAL 100 DAY;
EXPLAIN ANALYZE SELECT COUNT(*) FROM products
WHERE price > 800 AND created_at >= NOW() - INTERVAL 100 DAY;
```

Look at **possible_keys**, **key** and the EXPLAIN ANALYZE lines. Time the Step 1 query again.

###### Step 4. Force MySQL to use idx_price

```
EXPLAIN ANALYZE SELECT COUNT(*) FROM products FORCE INDEX (idx_price)
WHERE price > 800 AND created_at >= NOW() - INTERVAL 100 DAY;
```

Read the lines from the most indented up: how many entries did the index give, and how many rows survived the _Filter_ line? Compare the top line's time with Step 3.

**Q6.** In Step 3, did MySQL use either index? Each index on its own matches about 20,000–27,000 products. What would MySQL have to do for each of those products to check the _other_ condition? Using your Step 4 result and slides 46–47, explain why MySQL decided it was not worth it.

###### Step 5. Try one composite index

```
CREATE INDEX idx_price_created ON products (price, created_at);
ANALYZE TABLE products;
EXPLAIN SELECT COUNT(*) FROM products
WHERE price > 800 AND created_at >= NOW() - INTERVAL 100 DAY;
EXPLAIN ANALYZE SELECT COUNT(*) FROM products
WHERE price > 800 AND created_at >= NOW() - INTERVAL 100 DAY;
```

Time the Step 1 query again and record the _after_ columns of row 2.

**Look closer:** compare the EXPLAIN ANALYZE index line with Step 4. The number of entries is the same. Which word is new, and what does it save MySQL from doing?

![](images/57216950-week2-diagram-3-composite-index.png)

_Diagram 3: idx_price vs idx_price_created · the same entries, with and without the date inside_

**Check your thinking:** answer Q6 and the "Look closer" above first, then compare your answers with this picture.

###### Step 6. Swap the column order

```
DROP INDEX idx_price_created ON products;
CREATE INDEX idx_created_price ON products (created_at, price);
ANALYZE TABLE products;
EXPLAIN ANALYZE SELECT COUNT(*) FROM products
WHERE price > 800 AND created_at >= NOW() - INTERVAL 100 DAY;
```

Write down the **rows=** on the index line for both column orders: Step 5 and Step 6.

**Q7.** Which column order read fewer index entries: **(price, created_at)** or **(created_at, price)**? Both conditions are ranges (**>** and **>=**). Using slide 49, explain why only the first column can narrow the search, and write a rule for choosing which column goes first.

![](images/57216951-week2-diagram-4-column-order.png)

_Diagram 4: column order · the slice each composite index reads, to scale_

**Check your thinking:** answer Q7 first, then compare your rule with this picture.

###### Clean up

```
DROP INDEX idx_price ON products;
DROP INDEX idx_created ON products;
DROP INDEX idx_created_price ON products;
SHOW INDEXES FROM products;   -- only PRIMARY again
```

###### Exercise 3: price < 100 OR created in the last 50 days

**Task:** find the number of products whose price is less than 100 **or** that were created in the last 50 days.

**Predict:** this is Exercise 2 with OR instead of AND. Will the same indexes help as much? Can one index serve both sides of an OR?

###### Step 1. Write and run the query

```
SELECT COUNT(*) FROM products
WHERE price < 100
   OR created_at >= NOW() - INTERVAL 50 DAY;
```

**Check:** about 10% of prices are below 100 and about 14% of dates fall in the last 50 days. Some products are in both groups, so expect a little under 24,000 (about 22,000).

###### Step 2. Measure before any index

```
SHOW INDEXES FROM products;   -- only PRIMARY
EXPLAIN SELECT COUNT(*) FROM products
WHERE price < 100 OR created_at >= NOW() - INTERVAL 50 DAY;
EXPLAIN ANALYZE SELECT COUNT(*) FROM products
WHERE price < 100 OR created_at >= NOW() - INTERVAL 50 DAY;
```

Time the Step 1 query three times, then record the _before_ columns of row 3.

###### Step 3. Try two separate indexes

```
CREATE INDEX idx_price   ON products (price);
CREATE INDEX idx_created ON products (created_at);
ANALYZE TABLE products;
EXPLAIN SELECT COUNT(*) FROM products
WHERE price < 100 OR created_at >= NOW() - INTERVAL 50 DAY;
EXPLAIN ANALYZE SELECT COUNT(*) FROM products
WHERE price < 100 OR created_at >= NOW() - INTERVAL 50 DAY;
```

Look at **possible_keys**, **key** and the most indented EXPLAIN ANALYZE line. Time the Step 1 query again.

###### Step 4. Add the composite index from Exercise 2

```
CREATE INDEX idx_price_created ON products (price, created_at);
ANALYZE TABLE products;
EXPLAIN SELECT COUNT(*) FROM products
WHERE price < 100 OR created_at >= NOW() - INTERVAL 50 DAY;
EXPLAIN ANALYZE SELECT COUNT(*) FROM products
WHERE price < 100 OR created_at >= NOW() - INTERVAL 50 DAY;
```

Look at **type** and the **rows=** on the index line. Time the Step 1 query again.

**Q9.** Did any of these indexes make the query noticeably faster? **idx_price** keeps products sorted by price. Where in that index are the products created in the last 50 days? Use this to explain why one index cannot serve both sides of an OR.

###### Step 5. Rewrite the query as a UNION

Remove the composite index, keep the two single ones, and split the OR into two simple queries joined by **UNION**:

```
DROP INDEX idx_price_created ON products;
SELECT COUNT(*) FROM (
  SELECT id FROM products WHERE price < 100
  UNION
  SELECT id FROM products WHERE created_at >= NOW() - INTERVAL 50 DAY
) AS t;
```

**Check:** the count must be the same as in Step 1.

Now measure it:

```
EXPLAIN SELECT COUNT(*) FROM (
  SELECT id FROM products WHERE price < 100
  UNION
  SELECT id FROM products WHERE created_at >= NOW() - INTERVAL 50 DAY
) AS t;
EXPLAIN ANALYZE SELECT COUNT(*) FROM (
  SELECT id FROM products WHERE price < 100
  UNION
  SELECT id FROM products WHERE created_at >= NOW() - INTERVAL 50 DAY
) AS t;
```

EXPLAIN now returns several rows, one per part of the query. For _Rows read_, add up the **rows=** on the two index lines of EXPLAIN ANALYZE. Time the UNION query three times and record the _after_ columns of row 3.

**Q10.** In the EXPLAIN output, which index does each half use, and what does **Extra** say for each? Why does the rewrite let MySQL use both indexes when the original OR query could not?

![](images/57216955-week2-diagram-5-or-vs-union.png)

_Diagram 5: OR vs UNION · where each half of the condition sits in each index, to scale_

**Check your thinking:** answer Q9 and Q10 first, then compare your answers with this picture.

###### Step 6. UNION vs UNION ALL

```
SELECT COUNT(*) FROM (
  SELECT id FROM products WHERE price < 100
  UNION ALL
  SELECT id FROM products WHERE created_at >= NOW() - INTERVAL 50 DAY
) AS t;
```

**Q11.** Why is this count different from Step 5, and which one answers the task correctly?

###### Clean up

```
DROP INDEX idx_price ON products;
DROP INDEX idx_created ON products;
SHOW INDEXES FROM products;   -- only PRIMARY again
```

###### Exercise 4: Categories containing the letter 'i'

**Task:** find the number of products whose category contains the letter 'i'.

**Predict:** will an index on **category** help this time? Think of the phone book on slide 40.

###### Step 1. Write and run the query

Hint: in **LIKE**, the **%** sign matches any characters, including none.

```
SELECT COUNT(*) FROM products WHERE category LIKE '%i%';
```

To see which categories matched:

```
SELECT category, COUNT(*) FROM products
WHERE category LIKE '%i%'
GROUP BY category;
```

**Check:** 3 of the 8 categories contain an 'i', so expect roughly 37,500 products. Is Computer one of them?

###### Step 2. Measure before any index

```
SHOW INDEXES FROM products;   -- only PRIMARY
EXPLAIN SELECT COUNT(*) FROM products WHERE category LIKE '%i%';
EXPLAIN ANALYZE SELECT COUNT(*) FROM products WHERE category LIKE '%i%';
```

Time the Step 1 count three times, then record the _before_ columns of row 4.

###### Step 3. Create an index on category and measure again

```
CREATE INDEX idx_category ON products (category);
ANALYZE TABLE products;
EXPLAIN SELECT COUNT(*) FROM products WHERE category LIKE '%i%';
EXPLAIN ANALYZE SELECT COUNT(*) FROM products WHERE category LIKE '%i%';
```

Time the Step 1 count again and record the _after_ columns of row 4. Look carefully at **type**, **possible_keys**, **key** and the **rows=** on the index line.

**Q12.** **possible_keys** is NULL, yet **key** is **idx_category**. What does each of these two columns tell you, and how can both be true? Did MySQL read part of the index or all of it?

###### Step 4. Compare with a search on the first letter

```
SELECT COUNT(*) FROM products WHERE category LIKE 'C%';
EXPLAIN SELECT COUNT(*) FROM products WHERE category LIKE 'C%';
EXPLAIN ANALYZE SELECT COUNT(*) FROM products WHERE category LIKE 'C%';
```

**Q13.** What is **type** now, and how many index entries were read? Using the phone book idea (slide 40), explain why **'C%'** lets MySQL jump to a starting point but **'%i%'** does not.

**Look closer (optional):** slide 55 asks you to count _categories_, not products. Which query answers that, and what is the answer?

![](images/57216958-week2-diagram-6-like.png)

_Diagram 6: idx_category by category, to scale · LIKE 'C%' vs LIKE '%i%'_

**Check your thinking:** answer Q12 and Q13 first, then compare your answers with this picture.

###### Clean up

```
DROP INDEX idx_category ON products;
SHOW INDEXES FROM products;   -- only PRIMARY again
```

###### Exercise 5: The 100 most expensive products

**Task:** find the 100 most expensive products.

**Predict:** without an index, MySQL must look at all 100,000 products to be sure it has the top 100. With an index on **price**, how many index entries do you think it needs to read?

###### Step 1. Write and run the query

```
SELECT * FROM products ORDER BY price DESC LIMIT 100;
```

**Check:** 100 rows, with the first price close to 999.99.

###### Step 2. Measure before any index

```
SHOW INDEXES FROM products;   -- only PRIMARY
EXPLAIN SELECT * FROM products ORDER BY price DESC LIMIT 100;
EXPLAIN ANALYZE SELECT * FROM products ORDER BY price DESC LIMIT 100;
```

Time the Step 1 query three times, then record the _before_ columns of row 5. Note what **Extra** says, and find the _Sort_ line in EXPLAIN ANALYZE.

###### Step 3. Create an index on price and measure again

```
CREATE INDEX idx_price ON products (price);
ANALYZE TABLE products;
EXPLAIN SELECT * FROM products ORDER BY price DESC LIMIT 100;
EXPLAIN ANALYZE SELECT * FROM products ORDER BY price DESC LIMIT 100;
```

Time the Step 1 query again and record the _after_ columns of row 5. In EXPLAIN ANALYZE, look for the word _reverse_ and the **rows=** on the index line. If _Duration_ shows 0.000 sec, use the time from EXPLAIN ANALYZE.

**Q14.** Compare _before_ and _after_: **type**, **rows**, **Extra** and the **rows=** in EXPLAIN ANALYZE. Using slides 37–38, explain why MySQL no longer needs to sort anything, and why it reads only about 100 index entries.

![](images/57216960-week2-diagram-7-backward-scan.png)

_Diagram 7: idx_price read backward · ORDER BY price DESC LIMIT 100_

**Check your thinking:** answer Q14 first, then compare your answer with this picture.

###### Step 4. Ask for more rows

```
EXPLAIN SELECT * FROM products ORDER BY price DESC LIMIT 400;
EXPLAIN SELECT * FROM products ORDER BY price DESC LIMIT 500;
EXPLAIN SELECT * FROM products ORDER BY price DESC LIMIT 20000;
```

**Q15.** What changed in the plan? Why would MySQL stop using the index when you ask for many more rows? (Slides 46–47.)

**Look closer:** try other LIMIT values. Where does the plan switch on your laptop?

###### Step 5. A stable order for ties

Many products share the same price, so products tied at position 100 can come back in a different order from run to run. Adding the primary key fixes the order:

```
EXPLAIN SELECT * FROM products ORDER BY price DESC, id DESC LIMIT 100;
```

**Look closer:** does MySQL still use **idx_price** for this order? Why can it? (Hint: what is stored in each entry of a secondary index?)

###### Clean up

```
DROP INDEX idx_price ON products;
SHOW INDEXES FROM products;   -- only PRIMARY again
```

###### Optional extension: FULLTEXT search on BBC articles

**Do this if you finish Exercise 5 early, or at home.** Exercise 4 showed that a normal index cannot search _inside_ text. A FULLTEXT index can: it records, for every word, which rows contain it. Allow 15–20 minutes. Questions here are numbered F1–F5.

###### Step 1. Get the file

1. Download bbc-articles.csv from Canvas.
2. Visit the dataset's Kaggle page to see where the articles come from: kaggle.com/datasets/yufengdev/bbc-fulltext-and-category.
3. Open the CSV in a text editor (Notepad, VS Code), not Excel. The first line should be **category,text**. Do not save it from Excel: that can break the import.

###### Step 2. Import it with Workbench

1. In the Navigator, right-click the **shopping** schema and choose _Table Data Import Wizard_.
2. _Browse_ to **bbc-articles.csv**, then _Next_.
3. Choose _Create new table_ and name it **articles**, then _Next_.
4. Check that two columns are listed, **category** and **text**, then _Next_.
5. Click _Next_ to import (allow a minute or two), then _Finish_.

```
SELECT COUNT(*) FROM articles;
SELECT category, COUNT(*) FROM articles GROUP BY category;
```

**Check:** five categories: business, entertainment, politics, sport and tech.

###### Step 3. Search the old way

```
SELECT COUNT(*) FROM articles WHERE `text` LIKE '%artificial intelligence%';
EXPLAIN SELECT COUNT(*) FROM articles WHERE `text` LIKE '%artificial intelligence%';
```

Note the **type**. You have seen this situation before, in Exercise 4.

###### Step 4. Try a FULLTEXT search before creating the index

```
SELECT * FROM articles
WHERE MATCH(`text`) AGAINST ('Artificial Intelligence' IN NATURAL LANGUAGE MODE);
```

**F1.** What error do you get? In Exercises 1–5, every query ran with or without an index. What does this error tell you about FULLTEXT search compared with a normal index?

###### Step 5. Create the FULLTEXT index

```
CREATE FULLTEXT INDEX ft_text ON articles (`text`);
SHOW INDEXES FROM articles;
```

A warning about **FTS_DOC_ID** is normal: InnoDB adds a hidden column it needs. Look at **Index_type** in **SHOW INDEXES**.

Now run the query from Step 4 again, with and without **EXPLAIN**.

###### Step 6. Rank articles by relevance

```
SELECT category, LEFT(`text`, 80) AS snippet,
       MATCH(`text`) AGAINST ('Artificial Intelligence' IN NATURAL LANGUAGE MODE) AS score
FROM articles
ORDER BY score DESC
LIMIT 10;
```

**LEFT(…, 80)** shows only the first 80 characters of each article. The tutorial page also scores 'Database Applications'; try that too.

###### How the relevance score is calculated

InnoDB scores each search word in an article, then adds the scores. In simplified form:

**score = ∑search words TF × IDF2**, where **IDF = log10(total articles ÷ articles containing the word)**.

- **TF (term frequency)** reflects how often the word appears in the article.
- **IDF (inverse document frequency)** reflects how rare the word is across the articles. A rarer word contributes more; a word in every article has an IDF of 0.

For a separate nine-article example, suppose ‘artificial’ appears in three articles and ‘intelligence’ in four. The following illustrates the scores for articles containing each word once; these are **not expected scores for the BBC dataset**.

| Article contains | Simplified calculation | Illustrative score |
| --- | --- | --- |
| ‘artificial’ once | 1 × (log₁₀(9 ÷ 3))² | 0.2276 |
| ‘intelligence’ once | 1 × (log₁₀(9 ÷ 4))² | 0.1240 |
| Both, once each | 0.2276 + 0.1240 | About 0.3517 before rounding the component scores |

**F2.** Read the top results and a few lower down. Does every match really talk about artificial intelligence? Which word made the others match?

###### Step 7. Be precise with boolean mode

| You write | It means |
| --- | --- |
| +word | Must contain the word |
| -word | Must not contain the word |
| word | Optional; articles containing it rank higher |
| "two words" | The exact phrase, words side by side |
| word* | Any word starting with these letters |

```
-- the tutorial page's two boolean searches
SELECT * FROM articles
WHERE MATCH(`text`) AGAINST ('+Artificial -Intelligence' IN BOOLEAN MODE);
SELECT * FROM articles
WHERE MATCH(`text`) AGAINST ('+Database MySQL' IN BOOLEAN MODE);
-- an exact phrase: double quotes inside single quotes
SELECT * FROM articles
WHERE MATCH(`text`) AGAINST ('"artificial intelligence"' IN BOOLEAN MODE);
```

**F3.** Which search best answers "find the articles about Artificial Intelligence": natural language mode, **'+Artificial -Intelligence'**, or the phrase? Explain your choice.

![](images/57216962-week2-diagram-8-fulltext.png)

_Diagram 8: FULLTEXT index · one list of articles per word, and how MATCH uses it_

**Check your thinking:** answer F2 and F3 first, then compare your answers with this picture of the FULLTEXT index.

###### Step 8. Find the limits

```
SELECT COUNT(*) FROM articles
WHERE MATCH(`text`) AGAINST ('AI' IN NATURAL LANGUAGE MODE);
SHOW VARIABLES LIKE 'innodb_ft_min_token_size';
```

**F4.** Why does searching for 'AI' return nothing, even if articles contain it?

**F5.** Could a FULLTEXT index solve Exercise 4 (categories containing the letter 'i')? Explain why or why not.

###### If you get stuck

| You see | Try this |
| --- | --- |
| Error 2013: Lost connection during query | Set the read timeout to 600 (see Before you start), reconnect, then check SELECT COUNT(*) FROM products; before running anything again |
| 200,000 rows instead of 100,000 | You ran CALL twice: TRUNCATE TABLE products; then load once |
| Error 1064 when creating the procedure | Run the whole block from DELIMITER $$ to DELIMITER ; with nothing selected |
| Error 1304: PROCEDURE … already exists | It is already there. Just CALL it, or DROP PROCEDURE insert_sample_products; and create it again |
| Error 1007: database exists | USE shopping; and carry on |
| Error 1046: No database selected | USE shopping; |
| Error 1061: Duplicate key name | The index already exists: check SHOW INDEXES FROM products; |
| Error 1091: Can't DROP … | That index does not exist: check its exact name with SHOW INDEXES |
| Error 1191: Can't find FULLTEXT index | Create the FULLTEXT index first (extension, Step 5) |
| EXPLAIN ANALYZE is one long line | Right-click the cell → Open Value in Viewer |
| My plan or numbers differ from the worksheet | Your data is random. Run ANALYZE TABLE products;, then compare with your neighbour and discuss the difference |

Still stuck? Ask your lecturer!
