# Database Applications

## Week 6 - Transaction and Concurrency Management

### W6 - What's happening this week
#### Week 6

##### Transaction and Concurrency Management

###### Overview

This week focuses on managing transactions and concurrency effectively.

###### Learning Outcomes

- Students learn how to manage transactions effectively.

###### Topic Checklist

- Transaction and concurrency management

###### Learning Activities

| Section | Activity | Duration |
| --- | --- | --- |
| Pre-class preparation | Read lecture slides before coming to class. | 1 hour |
| Post-class activities | Complete the exercises if you have not done so. | 1 hour |

**In-class Materials**

### W6 - Learning Materials
###### Week 6 Learning Materials

  **Transaction Management**

### 06_Transaction.pdf
[p.1]
###### Transaction & Concurrency

###### ISYS2099 | ISYS3434 · Database Applications · Week 6

###### Tom Huynh School of Science, Engineering & Technology RMIT University Vietnam

![](images/57668656-p1.jpg)

[p.2]
###### Today's plan

###### 01 02 03 04 05

###### Transactions ACID Concurrency Locks Isolation levels problems

| All or nothing: | The four guarantees | Lost update, dirty read, | Shared and exclusive, | Four levels, snapshots, |
| --- | --- | --- | --- | --- |
| COMMIT, ROLLBACK, | and how InnoDB keeps | non-repeatable read, | FOR SHARE / | choosing and setting |
| errors, procedures, | them | phantom | UPDATE, deadlocks | one |

Node

≈ 23.5 min | ≈ 6.5 min | ≈ 12.5 min | ≈ 20 min | ≈ 16 min

| Quick checks | Solo activities | Live demos |
| --- | --- | --- |
| Five quick checks: type your answer in | Four short tasks on your own; post | Two sessions on screen: predict in the |
| the chat | answers in the chat | chat, then run |

Then the tutorial: COMMIT vs ROLLBACK, then two sessions at once to watch locks, a deadlock and isolation levels. Your group project needs all of it.

[p.3]
#### 01

###### Transactions

###### Part 01

All or nothing | COMMIT / ROLLBACK | States | Autocommit | Errors | Procedures | Node

![](images/57668656-p3.jpg)

[p.4]
###### Where did the 100 go?

Transfer 100 from An to Binh: two UPDATE statements, autocommit on.

```
UPDATE account SET balance = balance - 100 An
```

###### 1 WHERE id = 1; -- An ✔ committed

500 → 400 crash!

```
UPDATE account SET balance = balance + 100 Binh
```

###### 2 WHERE id = 2; -- Binh ✘ never runs

###### 200 → 200 (no change)

###### 700 → 600

###### We need both steps, or

total before | total after the restart

neither.

Each statement was correct on its own. The pair was not.

[p.5]
###### A transaction is one unit of work

Transaction: a series of reads and writes that the database treats as one unit: all of it happens, or none of it does.

| START TRANSACTION; | ATM withdrawal |
| --- | --- |
| -- 1. does An have at least 100? | check balance, reduce it, record it |

```
SELECT balance FROM account WHERE id = 1;
-- 2. take 100 from An
UPDATE account SET balance = balance - 100
```

| WHERE id = 1; | Online order |
| --- | --- |
| -- 3. give 100 to Binh | insert the order and its items, reduce stock |

```
UPDATE account SET balance = balance + 100
 WHERE id = 2;
```

COMMIT; | Course enrolment

add the enrolment, take one free seat

Everything between START TRANSACTION and COMMIT is one unit. | Concert ticket

hold a seat, take the payment, issue the ticket

[p.6]
###### Two possible endings: COMMIT or ROLLBACK

###### COMMIT: success ROLLBACK: failure (abort)

###### All changes become permanent Every change is undone

###### Other users can now see them Back to the state before START

###### ROLLBACK can no longer undo them Other users never saw the changes

Made a mistake after COMMIT? You cannot roll it back. Run a new transaction that reverses it, like a bank issuing a refund instead of erasing the payment.

[p.7]
COMMIT vs ROLLBACK, step by step account starts with An 500 and Binh 200. Same two UPDATEs, two different endings. Run on MySQL 8.

Ending 1: COMMIT | Ending 2: ROLLBACK

```
START TRANSACTION; START TRANSACTION;
UPDATE account SET balance = balance - 100 WHERE id=1; UPDATE account SET balance = balance - 100 WHERE id=1;
UPDATE account SET balance = balance + 100 WHERE id=2; UPDATE account SET balance = balance + 100 WHERE id=2;
COMMIT; ROLLBACK;
```

| Afterwards, every session sees | Afterwards, every session sees |  |  |
| --- | --- | --- | --- |
| owner | balance | owner | balance |
| both changes kept: | both changes undone: |  |  |
| An | 400 | An | 500 |
| total 700 | total 700 |  |  |
| Binh | 300 | Binh | 200 |

Before the last line, a second session still saw An 500, Binh 200: other sessions only ever see committed data.

[p.8]
###### The life of a transaction

The textbook's five states. Arrows show every possible move.

log on disk

PARTIALLY COMMITTED COMMITTED last statement done

No arrow

START | leaves

crash while saving

ACTIVE | COMMITTED

or ABORTED: they are final. error, crash, user abort ROLLBACK

FAILED | ABORTED

| ACTIVE | PARTIALLY COMMITTED | COMMITTED | FAILED | ABORTED |
| --- | --- | --- | --- | --- |
| running its statements | last statement done; saving | changes are permanent | cannot go on | rolled back; may restart |

to disk

[p.9]
###### Autocommit: every statement is its own transaction

Autocommit on (MySQL default) | Remember Week 2? The same 100,000 INSERTs

```
UPDATE C UPDATE C INSERT C
```

three statements = three transactions = three commits

Explicit transaction

| START | UPDATE | UPDATE | INSERT | COMMIT |
| --- | --- | --- | --- | --- |
| one transaction, one commit | 108,312 | 2,075 |  |  |
| disk log writes, autocommit | disk log writes, one transaction |  |  |  |

```
SELECT @@autocommit; -- 1 = on
START TRANSACTION; -- or BEGIN
```

| -- your statements | Every COMMIT waits for the log to reach the disk |  |
| --- | --- | --- |
| COMMIT; | -- or ROLLBACK | (Durability, Part 2). Fewer commits, far less waiting. |

[p.10]
###### Quick check: what does S2 see?

QUIZ: type 1 to 4 in the chat

###### 1 400

###### An has 500. S1 runs START TRANSACTION and

```
UPDATE account SET balance = 2 500
balance - 100 WHERE id = 1;
```

but has not committed.

###### S2 now runs a plain SELECT on An's row. What does

###### S2 see? 3 Nothing yet: S2 waits for S1 to commit

###### 4 An error

[p.11]
###### Who sees your changes, and when?

Two sessions on the same account table. An starts with 500.

t1 | t2 | t3 | t4 | t5

```
START UPDATE An -100 SELECT An COMMIT
```

###### S1

transaction open | not committed | 400: own change | now public

```
SELECT An SELECT An
```

###### S2

500: old value | 400

Locks are held until the end (Part 4). Keep Needs InnoDB, the default engine. The old MyISAM transactions short: never wait for a user's click inside engine ignores ROLLBACK (warning 1196). one.

[p.12]
###### Surprise 1: an error does not end the transaction

An 500. Run on MySQL 8.

```
START TRANSACTION;
UPDATE account SET balance = balance - 100 WHERE id = 1; ✔ 1 row changed
```

| INSERT INTO account VALUES (2, 'Dup', 0); | ✘ ERROR 1062 duplicate entry |
| --- | --- |
| SELECT balance FROM account WHERE id = 1; | → 400: UPDATE still there |

ROLLBACK → An back to 500

| Only the failed statement is | The transaction is still open, |
| --- | --- |
| undone | holding its locks |

COMMIT → keeps 400, no INSERT

Your code must decide. MySQL will not roll back the whole transaction for you after an ordinary error.

[p.13]
###### Surprises 2 and 3: endings you did not ask for

###### DDL ends it with an implicit COMMIT A disconnect ends it with ROLLBACK

```
START TRANSACTION; S1 START TRANSACTION
UPDATE account SET balance = balance - 100
 WHERE id = 1;
CREATE TABLE tmp_x (x INT); -- COMMIT!
                                                      S1 UPDATE An - 100
ROLLBACK; -- too late
```

✘ | app crashes, tab closed, Wi-Fi drops

Result: An 400. The UPDATE was committed.

```
S2 SELECT An → 500
```

- CREATE, ALTER, DROP, TRUNCATE and other DDL commit first. The server rolls back any transaction left open when its
- After that the session is back in autocommit: later statements connection ends. Nothing half-done survives. commit one by one.

Rule of thumb: keep DDL out of transactions. Create tables first, then change data.

[p.14]
###### SAVEPOINT: undo part of the work

An 500. A transfer with an optional fee that we decide to cancel.

```
                                 SAVEPOINT ROLLBACK TO
START An - 100 An - 5 (fee) COMMIT
                                 before_fee before_fee
```

undoes only the fee | An 400

| SAVEPOINT before_fee; | A savepoint is a bookmark inside a |  |
| --- | --- | --- |
| UPDATE account SET balance = balance - 5 WHERE id = 1; | transaction. Rolling back to it keeps |  |
| ROLLBACK TO SAVEPOINT before_fee; | -- fee undone | everything before it, and the |

```
COMMIT; -- transfer kept
```

transaction stays open.

Tested on MySQL 8: An 400 after the COMMIT.

[p.15]
###### Solo activity 1: predict the balances

SOLO ACTIVITY | Both scripts start from An 500, Binh 200. Autocommit is on.

Script A | Script B

```
START TRANSACTION; START TRANSACTION;
UPDATE account SET balance=balance-100 WHERE id=1; UPDATE account SET balance=balance-100 WHERE id=1;
INSERT INTO account VALUES (2,'Dup',0); -- ERROR 1062 CREATE TABLE audit_tmp (x INT);
UPDATE account SET balance=balance+100 WHERE id=2; UPDATE account SET balance=balance+100 WHERE id=2;
SAVEPOINT s1; ROLLBACK;
UPDATE account SET balance=balance-50 WHERE id=2;
ROLLBACK TO SAVEPOINT s1;
COMMIT;
```

| TASK | TIME | IN THE CHAT |
| --- | --- | --- |
| Predict An and Binh after each script. Which | 3 min, solo | One message: A An/Binh, |
| statements were kept, and why? | B An/Binh, plus a short reason |  |

for each.

[p.16]
###### Roll back automatically in a procedure

CREATE PROCEDURE sp_transfer(IN p_from INT, IN p_to INT, | On any SQL error: ROLLBACK

```
IN p_amount DECIMAL(10,2))
```

###### 1 everything, then RESIGNAL the error to

```
BEGIN
```

the caller

```
DECLARE EXIT HANDLER FOR SQLEXCEPTION
  BEGIN ROLLBACK; RESIGNAL; END; -- 1
START TRANSACTION;
```

UPDATE account SET balance = balance - p_amount | Debit only if the money is there, in one

###### 2

WHERE id = p_from AND balance >= p_amount; -- 2 | atomic UPDATE

```
IF ROW_COUNT() = 0 THEN -- 3
  SIGNAL SQLSTATE '45000'
    SET MESSAGE_TEXT = 'Sender missing or balance too low';
END IF;
```

ROW_COUNT() = 0: no row changed, so

```
UPDATE account SET balance = balance + p_amount WHERE id = p_to; 3
```

stop with SIGNAL (Week 5)

```
IF ROW_COUNT() = 0 THEN -- 4
  SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Unknown receiver';
END IF;
COMMIT;
```

END | Check the receiver too, then COMMIT

###### 4

| Call | Result (tested on MySQL 8) |
| --- | --- |
| CALL sp_transfer(1, 2, 100); | committed: An 400, Binh 300 |
| CALL sp_transfer(1, 2, 1000); | ERROR 1644 Sender missing or balance too low; nothing changed |
| CALL sp_transfer(99, 2, 50); | ERROR 1644 Sender missing or balance too low (no account 99); nothing changed |

[p.17]
###### Transactions in your Node.js app

Same connection

```
const conn = await pool.getConnection(); // ONE connection
```

try { | for every statement of the transaction

```
await conn.beginTransaction();
const [r] = await conn.query(
```

`UPDATE account SET balance = balance - ? | rollback() in catch

```
WHERE id = ? AND balance >= ?`, [amt, from, amt]);
```

on any error, including your own checks

```
if (r.affectedRows === 0)
  throw new Error('Insufficient funds');
const [r2] = await conn.query( release() in finally
  'UPDATE account SET balance = balance + ? WHERE id = ?',
```

[amt, to]); | or the pool runs out of connections

```
  if (r2.affectedRows === 0)
    throw new Error('Unknown receiver');
  await conn.commit();
} catch (err) { Common bug
  await conn.rollback(); // undo on any error
  throw err;
} finally { Calling pool.query() for each statement. Each call
```

| conn.release(); | // back to the pool | may get a different connection (5 parallel calls |
| --- | --- | --- |
| } | used 5 in our test), so the statements are not one |  |

transaction.

mysql2/promise, tested against MySQL 8.

[p.18]
#### 02

###### ACID

###### Part 02

Atomicity | Consistency | Isolation | Durability | In action

![](images/57668656-p18.jpg)

[p.19]
###### ACID: four guarantees of a transaction

###### Atomicity · all or nothing Consistency · valid before, valid after

The transaction leaves the data obeying every Every change in the transaction happens, or rule. none does.

###### A C In the transfer: money only moves: An + Binh stays

In the transfer: a crash after An − 100 also undoes the 700, and no balance goes below 0. − 100. MySQL uses: constraints (keys, CHECK) + your correct MySQL uses: the undo log logic

###### Isolation · as if it ran alone Durability · committed means permanent

| Others never see your half-done work, and you | Once COMMIT returns, the change survives a |
| --- | --- |
| never see theirs. | crash. |

###### I D

| In the transfer: nobody sees An − 100 before Binh + | In the transfer: “Transfer complete”, then a power cut: |
| --- | --- |
| 100 is done. | An 400 and Binh 300 are still there. |
| MySQL uses: locks and snapshots (the isolation level) | MySQL uses: the redo log, written to disk at COMMIT |

Who is responsible? The DBMS guarantees A, I and D. C is shared: constraints help, but your transaction logic must be correct too.

[p.20]
###### A and D in action: surviving a crash

Crash before COMMIT power cut

| owner | after restart |  |  |  |
| --- | --- | --- | --- | --- |
| An | 500 Atomicity: on restart, |  |  |  |
| Binh | 200 InnoDB rolls back the |  |  |  |
| START | An - 100 | Binh + 100 | COMMIT | unfinished transaction. |

Crash after COMMIT power cut

| owner | after restart |  |  |  |
| --- | --- | --- | --- | --- |
| An | 400 Durability: on restart, |  |  |  |
| Binh | 300 the committed changes |  |  |  |
| START | An - 100 | Binh + 100 | COMMIT | are still there. |

How: every change goes to the redo log, and COMMIT returns only once that log is safely on disk. On restart: redo committed work, undo the rest.

[p.21]
###### C and I in action: rules and half-done work

###### Consistency: a rule stops a bad transfer

| owner | balance |  |  |
| --- | --- | --- | --- |
| Rule: CHECK (balance >= 0) | Consistency: the database |  |  |
| An | 500 | refuses a change that breaks a |  |
| Binh | 200 | rule, so the data stays valid. |  |
| UPDATE An − 600 | A rule nobody declared (e.g. “Binh |  |  |
| START | ROLLBACK | total | 700 |
| ✘ ERROR 3819: rule violated | + 10”) is your job. |  |  |

###### Isolation: half-done work stays hidden

owner | balance

Isolation: while S1 is half

| S1 | transfer | START | An − 100 | Binh + 100 | COMMIT |
| --- | --- | --- | --- | --- | --- |
| An | 400 | done, S2 still sees the state |  |  |  |
| Binh | 300 | before the transfer. |  |  |  |

It sees the new values only after

| SELECT SUM(balance) | total | 700 |
| --- | --- | --- |
| S2 | another user | COMMIT. |

→ 700 (never the half-done 600) after COMMIT

How: C uses the rules you declare (keys, foreign keys, CHECK) plus correct logic. I uses locks and snapshots (Parts 4 and 5).

[p.22]
###### Quick check: which property is broken?

QUIZ: type 1 to 4 in the chat

###### 1 Atomicity

A transfer subtracts 100 from An but, because of a bug, adds only 10 to Binh. Then it commits.

###### 2 Consistency

Nothing crashed, nobody else was running. Which ACID property did this transaction break?

###### 3 Isolation

###### 4 Durability

[p.23]
#### 03

###### Concurrency Problems

###### Part 03

Why concurrency | Lost update | Dirty read | Non-repeatable read | Phantom

![](images/57668656-p23.jpg)

[p.24]
###### Why not run one transaction at a time?

###### Serial: one after another Concurrent: interleaved

safe, but everyone waits | fast, but steps can interfere

T1 | T1

| T2 | T2 |
| --- | --- |
| time | time |

Concurrency control: managing simultaneous transactions so they do not interfere. Trouble needs two transactions on the same data, and at least one of them writing.

Imagine one ATM transaction at a time for the whole country. We need concurrency, so we need rules. First: what goes wrong without them?

[p.25]
###### Lost update: one write overwrites another

time T1 | T2 | balance

T2's +100 is lost.

t1 | BEGIN | 100 | T1 computed its new value from an old read,

then overwrote T2's write.

| t2 | BEGIN | read balance: 100 | 100 | In any serial order: 190. |
| --- | --- | --- | --- | --- |
| t3 | read balance: 100 | new = 100 + 100 | 100 |  |
| t4 | new = 100 - 10 | write 200; COMMIT | 200 |  |
| t5 | write 90 | 90 | Tested in MySQL at the default level |  |

(REPEATABLE READ): final balance 90.

t6 | COMMIT | 90

Fix (Part 4): let the database do the arithmetic, or lock the row first

```
UPDATE account SELECT balance FROM account
SET balance = balance - 10 WHERE id = 1; WHERE id = 1 FOR UPDATE; -- then UPDATE
```

[p.26]
###### Dirty read: reading work that is not committed

time T1 | T2 | balance

T1 read 200, a value T2 never committed.

| t1 | BEGIN | 100 | T2 rolled back, but T1 had already used it. |
| --- | --- | --- | --- |
| t2 | read balance: 100 | 100 | The correct result is 90. |
| t3 | write 200 | 200 |  |
| t4 | BEGIN | 200 |  |
| t5 | read balance: 200 | 200 |  |
| t6 | ROLLBACK | 100 | Possible only at READ UNCOMMITTED. |

Tutorial Exercise 3.2 shows it with two

t7 | new = 200 - 10; write 190 | 190

sessions.

t8 | COMMIT | 190

Fix (Part 5): any isolation level above READ UNCOMMITTED. MySQL's default never shows uncommitted data.

[p.27]
###### Non-repeatable read: same row, two answers

time T1 | T2 | balance

T1 read the same row twice: 100, then 200.

t1 | BEGIN | 100 | T1 changed nothing itself. A report that uses

both reads no longer adds up.

| t2 | BEGIN | read balance: 100 | 100 |
| --- | --- | --- | --- |
| t3 | read balance: 100 | new = 100 + 100 | 100 |
| t4 | ... | write 200 | 200 |
| t5 | ... | COMMIT | 200 |

Tested in MySQL: happens at READ

t6 | read balance: 200 | 200 | COMMITTED; at REPEATABLE READ both

reads return 100.

t7 | COMMIT | 200

Fix (Part 5): REPEATABLE READ, MySQL's default: every plain read in the transaction uses the same snapshot.

###### Tutorial Exercise 3.1.

[p.28]
###### Phantom read: new rows appear in a range

| time T1 | T2 | T1 sees | Lan GPA 3.9 |
| --- | --- | --- | --- |
| t1 | BEGIN |  |  |

Minh GPA 3.7

| t2 | SELECT ... WHERE gpa >= 3.6 | 3 rows |
| --- | --- | --- |
| t3 | INSERT student 12345, GPA 3.8 | Hoa GPA 3.6 |

t4 | COMMIT

12345 GPA 3.8

t5 | same SELECT again | 4 rows

phantom

t6 | COMMIT

Non-repeatable: an existing row changes. Tested in MySQL: 3 then 4 rows at READ COMMITTED; 3 and 3 at REPEATABLE

READ, because plain reads use the snapshot (Part 5). | Phantom: rows appear or disappear in a

range.

[p.29]
###### Solo activity 2: name the problem

SOLO ACTIVITY

###### A A report counts today's orders: 52. Another user places an B

Two cashiers both read stock = 10 for the same item. order and commits. The report counts again, in the same Each sells one and writes 9. The shelf really has 8. transaction: 53.

###### C D

| An analyst reads a price: 20. A manager changes it to 25 | A payment check reads a balance that includes a deposit. |
| --- | --- |
| and commits. The analyst reads the same price again: 25. | The deposit's transaction then rolls back. |

Choose from: | 1 lost update | 2 dirty read | 3 non-repeatable read | 4 phantom

| TASK | TIME | IN THE CHAT |
| --- | --- | --- |
| Match each story A to D to one problem. | 3 min, solo | One message: four numbers in |

order A, B, C, D, plus one clue word.

[p.30]
#### 04

###### Locks

###### Part 04

Shared vs exclusive | Snapshots | FOR SHARE / UPDATE | Waiting | Lost-update fixes | Deadlocks

![](images/57668656-p30.jpg)

[p.31]
###### Shared and exclusive locks

###### Can I get the lock?

###### Shared lock read lock

- Many transactions can hold it at once Another transaction holds…
- Holders can read the row You ask for…

###### S S (shared) X (exclusive)

- Nobody can change it while any S lock is held ↓

| S (shared) | ✔ granted | ✘ you wait |
| --- | --- | --- |
| X (exclusive) | ✘ you wait | ✘ you wait |

###### Exclusive lock write lock

Read it as a sentence: you ask for S while another

- Only one transaction can hold it transaction holds S → granted.
- The holder can read and change the row Any X, on either side → you wait until the other

###### X

- Others wait for any lock on that row commits or rolls back.

In InnoDB: UPDATE, DELETE and INSERT take X locks on the rows they change and keep them until COMMIT or ROLLBACK.

[p.32]
###### InnoDB twist: a plain SELECT takes no locks

###### “Read the last saved copy while someone else edits.”

- T2 is changing John’s salary. It holds an X

John = 30000 | t1 | t2 | t3

lock until COMMIT.

- A plain SELECT asks for no lock. It reads

| T2 | UPDATE → 31000 |
| --- | --- |
| the last saved version, so it never waits. | not saved: X lock |

writer

- Only locking reads (FOR SHARE, FOR

###### UPDATE) ask for a lock, so only they wait.

```
                                                  SELECT …
T1 SELECT Salary
                                                  FOR UPDATE
```

→ 30000 at once

reader | waits for T2

Except at SERIALIZABLE (Part 5). You will see this in

tutorial Exercise 2.1. | Plain SELECT: the saved value, 30000, at once.

Locking read: waits until T2 commits or rolls back. Readers and writers don’t block each other

[p.33]
###### Locking reads: FOR SHARE and FOR UPDATE

Three ways to read a row. They differ in what others can still do until you COMMIT.

| plain SELECT | SELECT … FOR SHARE | SELECT … FOR UPDATE |
| --- | --- | --- |
| “Just looking.” | “I’m reading this: don’t change it.” | “I’m about to change this: hands |

off.”

| Lock: none | Lock: S (shared) | Lock: X (exclusive), like UPDATE |
| --- | --- | --- |
| Meanwhile, another session’s… | Meanwhile, another session’s… | Meanwhile, another session’s… |
| ✔ read | ✔ read | ✔ read (the saved value) |
| ✔ FOR SHARE | ✔ FOR SHARE | ✘ FOR SHARE waits |
| ✔ FOR UPDATE / UPDATE | ✘ FOR UPDATE / UPDATE waits | ✘ FOR UPDATE / UPDATE waits |
| Use when: Normal reads, lists, reports. | Use when: The row must stay the same | Use when: You read a row in order to |
| while you work. | change it. |  |

```
SELECT … WHERE id = 1; … WHERE id = 1 FOR SHARE; … WHERE id = 1 FOR UPDATE;
```

Locks last until COMMIT or ROLLBACK, so use FOR SHARE and FOR UPDATE inside a transaction. An UPDATE takes the same X lock as FOR UPDATE.

[p.34]
###### Live demo: watch a lock

LIVE DEMO | Two sessions on account (An 500, Binh 200). Type your prediction in the chat before each step runs.

```
1 S1 START TRANSACTION;
```

###### 2 S1 SELECT * FROM account WHERE id = 1 FOR UPDATE; S1 now holds an X lock

###### 3 S2 SELECT * FROM account WHERE id = 1; predict: ?

4 S2 UPDATE account SET balance = balance + 1 WHERE id = 1; predict: ?

###### 5 S1 COMMIT; predict: ?

###### 6 S2 SELECT * FROM account; predict: ?

[p.35]
###### What waiting looks like

Session 1 | lock released

```
START FOR UPDATE UPDATE COMMIT
```

Session 2 | START | UPDATE | waiting for Session 1's lock ... | done

###### If Session 1 never finishes Tutorial tip

After innodb_lock_wait_timeout (50 s by default), Session 2 gets: A statement that seems to hang is waiting for a lock. Go to the other session and COMMIT or

```
ERROR 1205: Lock wait timeout exceeded ROLLBACK.
```

To wait less: SET SESSION

```
innodb_lock_wait_timeout = 10;
```

Only that statement is undone. The rest of Session 2's transaction stays open: roll back or retry.

[p.36]
###### Three ways to prevent a lost update

###### 1 Atomic UPDATE 2 Lock first: FOR UPDATE 3 Version column

```
UPDATE account SELECT balance FROM account UPDATE account
SET balance = balance - 10 WHERE id = 1 FOR UPDATE; SET balance = 90, version = 1
WHERE id = 1; -- compute, then UPDATE WHERE id = 1 AND version = 0;
```

| Do the maths inside the UPDATE. It | Reserve the row before you read it. | Save only if nobody changed it since |
| --- | --- | --- |
| locks the row and starts from the latest | The other transaction waits, then reads | you read. 0 rows affected means |
| saved value. Our test: 190. | the new value. Our test: 190. | someone did: re-read and retry. |

Best for: counters, stock, seats | Best for: multi-step logic | Best for: edit forms

Avoid: plain SELECT, compute in your app, then write the computed number. That is the lost update.

[p.37]
###### Solo activity 3: stop the double booking

SOLO ACTIVITY | Concert 7 has 1 seat left. This runs for every buyer, inside a transaction:

```
SELECT seats_left FROM concert WHERE id = 7; -- app sees 1
-- app: if seats_left > 0 then ...
```

Two buyers click at the same moment

```
UPDATE concert SET seats_left = 0 WHERE id = 7;
INSERT INTO ticket (concert_id, buyer) VALUES (7, ?);
```

Both read 1, both write 0, both get a ticket. Tested: 2 tickets, 1 seat.

| TASK | TIME | IN THE CHAT |
| --- | --- | --- |
| Rewrite the code so only one buyer can get the last | 3 min, solo | Paste your fixed SQL (2 to 4 |
| seat. Name the problem and the fix you used. | lines) and say what the losing |  |

buyer sees.

Hint: look back at the three fixes. Which one needs the fewest statements?

[p.38]
###### Deadlock: two transactions waiting for each other

###### “Two people each hold one key and wait for the other’s key.”

t1 | t2 | t3 | t4 | Wait-for graph: a cycle

waits for

```
T1 UPDATE An UPDATE Binh
```

locks An | waits for T2

An → Binh

###### T1 T2

```
T2 UPDATE Binh UPDATE An
```

locks Binh | waits for T1 | waits for

Binh → An

InnoDB checks for this circle every time a

Each waits for the other, so neither can ever finish. | transaction starts to wait.

InnoDB rolls back one transaction, the victim: In our test T2 was rolled back and T1 finished. Your app must

```
ERROR 1213 (40001): Deadlock found when trying to get lock; try
```

catch 1213 and run the whole transaction again.

```
restarting transaction
```

[p.39]
###### Avoiding deadlocks and long waits

| Same order everywhere | Short transactions |
| --- | --- |
| lock rows in a fixed order, e.g. lower account id first | do slow work (APIs, user input) before START |

TRANSACTION

| Lock what you will change, up front | Index your WHERE columns |
| --- | --- |
| use FOR UPDATE if you will change the row: FOR | without an index, an UPDATE locks every row it scans |

SHARE then UPDATE can deadlock

| Retry on 1213 | Investigate |
| --- | --- |
| deadlocks will still happen: catch the error, run the whole | SHOW ENGINE INNODB STATUS shows the last |
| transaction again | deadlock: which rows and statements |

Tested: UPDATE ... WHERE owner = 'An' with no index on owner blocked another session's update of Binh's row. With an index on owner, it did not.

[p.40]
###### Quick check: which one returns at once?

QUIZ: type 1 to 4 in the chat

```
1 SELECT ... FOR SHARE
```

T1 has run an UPDATE on row 1 and has not committed. The level is REPEATABLE READ.

```
2 SELECT ... (plain)
```

T2 now runs one of these on row 1. Which one returns immediately?

```
3 UPDATE ...
```

```
4 DELETE ...
```

[p.41]
#### 05

###### Isolation Levels

###### Part 05

The trade-off | Four levels | Snapshots | MySQL vs textbook | Setting a level

![](images/57668656-p41.jpg)

[p.42]
###### Isolation levels: a trade-off

Most DBMSs let you choose how strictly transactions are kept apart. MySQL offers the four standard levels.

###### READ UNCOMMITTED READ COMMITTED REPEATABLE READ SERIALIZABLE

sees people typing | sees the latest saved version, | reads one photo until COMMIT | locks what it reads

every time

MySQL default

more isolation: fewer anomalies, safer results

more locking and waiting: less concurrency, more deadlocks

[p.43]
###### Level 1: READ UNCOMMITTED

READ UNCOMMITTED | READ COMMITTED | REPEATABLE READ | SERIALIZABLE | stricter and slower →

###### “I see people typing.”

- You see other people’s changes before

An = 500 | t1 | t2 | t3

they press Save (COMMIT).

- If they undo, you have used a number that S2 UPDATE → 600 ROLLBACK

| not saved yet | back to 500 |
| --- | --- |
| never existed. | someone else |

```
S1 SELECT An
```

→ 600 you

Almost never used.

600 never really existed: a dirty read. Problem it allows: dirty read

[p.44]
###### Level 2: READ COMMITTED

READ UNCOMMITTED | READ COMMITTED | REPEATABLE READ | SERIALIZABLE | stricter and slower →

###### “I see the latest saved version, every time I look.”

- You only see changes that were saved

An = 500 | t1 | t2 | t3

###### (committed).

- Every SELECT gets the newest saved S2 UPDATE → 600

COMMIT: saved

version. | someone else

- If someone saves between two looks, the same row shows two values.

```
S1 SELECT An SELECT An
```

→ 500 | → 600

you

Default in PostgreSQL, Oracle and SQL Server.

Same row, two values in one transaction: a non-repeatable read. Problem it allows: non-repeatable read

[p.45]
###### Level 3: REPEATABLE READ

READ UNCOMMITTED | READ COMMITTED | REPEATABLE READ | SERIALIZABLE | stricter and slower →

###### “I take a photo at my first look and keep reading the photo.”

- Your first SELECT takes a snapshot.

An = 500 | t1 | t2 | t3

- Every plain SELECT reads it until you

###### COMMIT. S2 UPDATE → 600

COMMIT: saved someone else

- Others keep saving, but your view doesn’t move.

```
S1 SELECT An SELECT An
```

→ 500 (photo) | → 500 (photo)

you

UPDATE and FOR SHARE / FOR UPDATE still use the latest saved row.

One photo until COMMIT: everything you read fits together. MySQL’s default level

[p.46]
###### Level 4: SERIALIZABLE

READ UNCOMMITTED | READ COMMITTED | REPEATABLE READ | SERIALIZABLE | stricter and slower →

###### “Nobody may touch what I’m reading until I’m done.”

- Your reads lock the rows they read.

An = 500 | t1 | t2 | t3

- Anyone who wants to change them waits.

```
S2 UPDATE → 600 UPDATE runs
```

- The result is as if transactions ran one at

waits… | → 600

someone else a time.

```
S1 SELECT An COMMIT
```

→ 500, locked | lock released

you

Locks only inside a transaction; an autocommit SELECT does not.

Safest, but more waiting and more deadlocks. Most correct, but slowest

[p.47]
###### READ COMMITTED vs REPEATABLE READ

###### The only difference is when the snapshot is taken.

READ COMMITTED: a new snapshot for every REPEATABLE READ: one snapshot at the first SELECT. SELECT, kept until COMMIT.

Same steps at both levels. An has 500. S1 reads An twice; in between, S2 changes it to 600 and commits.

| Step | What happens | READ COMMITTED: S1 sees | REPEATABLE READ: S1 sees |
| --- | --- | --- | --- |
| 1 | S1: START TRANSACTION |  |  |
| 2 | S1: SELECT balance | 500 | 500 (snapshot taken here) |
| 3 | S2: UPDATE to 600, COMMIT |  |  |
| 4 | S1: SELECT balance again | 600 (new snapshot) | 500 (same snapshot) |
| 5 | S1: COMMIT |  |  |
| 6 | S1: SELECT balance | 600 | 600 (new transaction, new snapshot) |

Neither level ever shows uncommitted data. They only differ in whether your view updates while your transaction is still open.

[p.48]
###### Live demo: same query, two levels

LIVE DEMO | account starts with An 500. Type your answer for each ? in the chat before I press Enter.

###### Round 1: READ COMMITTED Round 2: REPEATABLE READ

```
SET SESSION TRANSACTION SET SESSION TRANSACTION
```

S1 | S1

```
ISOLATION LEVEL READ COMMITTED; ISOLATION LEVEL REPEATABLE READ;
```

```
START TRANSACTION; START TRANSACTION;
```

S1 | 500 | S1 | 600

```
SELECT balance ... id = 1; SELECT balance ... id = 1;
```

```
UPDATE account SET balance = 600 UPDATE account SET balance = 700
```

S2 | S2

```
WHERE id = 1; -- autocommit WHERE id = 1; -- autocommit
```

```
S1 SELECT balance ... id = 1; ? S1 SELECT balance ... id = 1; ?
```

```
S1 COMMIT; S1 COMMIT; SELECT balance ... id = 1; ?
```

[p.49]
###### Which problems can still happen in MySQL?

Lost update (read,

Level | Dirty read | Non-repeatable read | Phantom

compute, write)

| possible | possible |  |
| --- | --- | --- |
| READ UNCOMMITTED | possible | possible |
| you read changes before they | no snapshot: new rows show |  |
| sees people typing | no snapshot: every read is live | plain reads lock nothing |
| are saved | up |  |
| possible | possible |  |
| READ COMMITTED | prevented | possible |
| each SELECT takes a new | each SELECT sees newly |  |
| new snapshot every SELECT you only see saved data | plain reads lock nothing |  |
| snapshot | saved rows |  |
| REPEATABLE READ | prevented | possible |
| prevented | prevented |  |
| one photo until COMMIT | new rows are not in your | you write a number computed |
| you only see saved data | same snapshot until COMMIT |  |
| (default) | snapshot* | from the old snapshot |
| prevented | prevented |  |
| SERIALIZABLE | prevented | prevented |
| your read waits for unsaved | the writers deadlock; one rolls |  |
| reads lock what they read | rows you read are locked | the range you read is locked |
| changes | back and retries |  |

* Locking reads (FOR SHARE / FOR UPDATE) also block inserts into the range you read.

Not the textbook table: textbooks say REPEATABLE READ allows phantoms but stops lost updates. InnoDB is better on phantoms (the snapshot) and worse on lost updates (plain reads take no locks).

[p.50]
###### Quick check: what does T1 see?

QUIZ: type 1 to 4 in the chat

###### 1 101

###### Level: REPEATABLE READ. T1 reads balance: 100.

###### T2 sets it to 200 and commits. 2 201

```
T1 runs UPDATE account SET balance = balance
```

###### + 1 WHERE id = 1; and then reads the balance again.

###### What does T1 see? 3 100

###### 4 An error

![](images/57668656-p50.jpg)

[p.51]
###### Why 201? Two kinds of read

A plain SELECT reads the photo. An UPDATE reads the latest saved row.

t1 | t2 | t3 | t4

```
T1 SELECT balance UPDATE … + 1 SELECT balance
```

→ 100 (photo taken) | reads 200 → writes 201 | → 201 (my own change)

REPEATABLE READ

```
T2 SET 200; COMMIT
```

saved: 200 someone else

UPDATE (and FOR UPDATE) | Your own changes

Plain SELECT

reads the latest saved row, locks | you always see your own writes:

reads the photo (snapshot): 100.

it, then writes: 200 + 1. | 201.

Why not 101? 100 + 1 would erase T2’s committed 200: a lost update. MySQL avoids it by making UPDATE start from the latest saved row.

[p.52]
###### The same story at every level

The level changes what a plain SELECT sees. The UPDATE starts from the latest saved row at every level.

| Level | T1 reads again after T2’s COMMIT | T1’s UPDATE (+ 1) | T1 sees at the end |
| --- | --- | --- | --- |
| READ UNCOMMITTED | 200 | 200 + 1 = 201 | 201 |

200

READ COMMITTED | 200 + 1 = 201 | 201

new snapshot

100 | 200 + 1 = 201 | 201

REPEATABLE READ

| same photo | latest saved row | the quiz |
| --- | --- | --- |
| T2 can’t commit yet | 101 |  |
| SERIALIZABLE | 100 + 1 = 101 |  |
| T1’s read locked the row, so T2 waits | T2’s 200 runs after T1 commits |  |

The real trap: if your app reads 100 with a plain SELECT and then writes SET balance = 101, T2’s 200 is lost. Let the UPDATE do the maths (balance + 1), or read with FOR UPDATE.

At REPEATABLE READ, rows that T1 did not change keep the old photo: if T2 also changed Binh, T1 still sees Binh’s old balance until it commits.

[p.53]
###### Setting the isolation level

| Statement | Applies to |
| --- | --- |
| SET TRANSACTION ISOLATION LEVEL READ COMMITTED; | the next transaction only |
| SET SESSION TRANSACTION ISOLATION LEVEL READ COMMITTED; | every later transaction in this session |
| SET GLOBAL TRANSACTION ISOLATION LEVEL READ COMMITTED; | new sessions (needs admin rights) |
| SELECT @@transaction_isolation; | shows the session level |

| Not after START TRANSACTION | 'Next transaction only' means it |
| --- | --- |
| SET TRANSACTION inside an open transaction fails: error | In our test, the transaction after that one was back to |
| 1568. SET SESSION is accepted but only affects later | REPEATABLE READ. |

transactions.

```
await conn.query('SET TRANSACTION ISOLATION LEVEL READ COMMITTED'); // same connection,
await conn.beginTransaction(); // right before it starts
```

[p.54]
###### Choosing a level for the job

| Scenario | Level | Plus |
| --- | --- | --- |
| Transfers, stock or seat counts | REPEATABLE READ (default) | atomic UPDATEs or SELECT ... FOR UPDATE |
| A report with several queries that must agree | REPEATABLE READ (default) | run them in one transaction: one snapshot |
| Busy app with many lock waits on ranges | READ COMMITTED | fewer gap locks; accept non-repeatable reads |

START TRANSACTION WITH CONSISTENT

Consistent backup of the whole database | REPEATABLE READ

SNAPSHOT

| A short check that must never be wrong | SERIALIZABLE | keep it tiny; retry on 1213 |
| --- | --- | --- |
| Rough live counters, nothing important | READ UNCOMMITTED | rarely worth it |

Rule of thumb: keep the default, keep transactions short, and lock the rows you will change. Raise the level only for the few transactions that need it.

[p.55]
###### Tutorial setup: two sessions at once

Open two connections | Record it like this

###### 1

Workbench: open the same connection twice from the home screen

| (two tabs at the top), or use two terminal windows. | time Session 1 | Session 2 | what I saw |
| --- | --- | --- | --- |
| START | START |  |  |
| Check they really differ | t1 |  |  |
| TRANSACTION | TRANSACTION |  |  |

###### 2

Run SELECT CONNECTION_ID(); in each: two different numbers =

t2 | SELECT ... (Salary) | a value

two sessions.

t3 | UPDATE ... | at once? waited?

Wait less when testing

###### 3

SET SESSION innodb_lock_wait_timeout = 10; in each | t4 | ... | ...

session.

Write down every step Stuck? A hanging statement is waiting for a lock: COMMIT

###### 4

Time, session, statement and exactly what you saw. | or ROLLBACK the other session.

First: reload COMPANY (Week 5, Step S1). Last week's triggers would still fire and change your results. Workbench: leave the auto-commit toggle on (START TRANSACTION pauses it until COMMIT or ROLLBACK) and keep Safe Updates unticked (Week 1 setup), or UPDATEs may fail with error 1175.

[p.56]
###### Solo activity 4: predict the tutorial

SOLO ACTIVITY | COMPANY database. John Smith (Ssn 123456789) earns 30000.

Ex | Experiment | Watch for | Post in the chat as

Make an employee a manager, +2000 salary; COMMIT vs

1 | what you read back afterwards | 1: COMMIT … / ROLLBACK …

ROLLBACK

S1 reads John; S2 reads and updates him. Then S1 uses FOR

2.1 | does S2 return at once or wait? | 2.1: at once or wait (×3)

SHARE, then FOR UPDATE

S1 and S2 each read a different employee FOR SHARE, then update

2.2 | which session gets an error, and why 2.2: S1 or S2, because …

the other's row

Default level: S1 reads John; S2 updates and commits; S1 reads,

3.1 | the three salaries S1 sees | 3.1: …, …, …

commits, reads

READ UNCOMMITTED: S1 reads; S2 updates; S1 reads; S2 rolls

3.2 | the salaries S1 sees | 3.2: …, …, …

back; S1 reads

| TASK | TIME | IN THE CHAT |
| --- | --- | --- |
| Predict each row on your own, using today's slides. | 3 min, solo | Five lines, one per row. Copy |

them for the tutorial.

[p.57]
###### Quick check: three answers in the chat

###### Q1 Q2 Q3

A transaction runs two UPDATEs, then | S1 has updated An's row but not | Default level (REPEATABLE READ).

```
ROLLBACK. What is kept? committed. S2 runs an UPDATE on the S1 reads An twice in one transaction;
```

same row. What happens? | S2 commits a change in between. What

does S1's second read show?

S2 waits until S1 commits or rolls

1 both UPDATEs | 1 | 1 the new value

back

S2 overwrites S1's change at

2 only the first UPDATE | 2 | 2 the same value as the first read

once

3 nothing: both are undone | 3 S2 gets an error at once | 3 an error

[p.58]
###### Key takeaways

###### A transaction is all or nothing

START TRANSACTION ... COMMIT or ROLLBACK; errors do not roll Next week back for you

###### Intro to NoSQL

###### ACID is the promise

InnoDB gives A, I and D; consistency also needs correct logic | Tables, joins and ACID are not the only way to

store data. What do MongoDB and friends give up, and what do they gain?

###### Locks protect writes, snapshots serve reads

FOR UPDATE before you change; catch 1213 and retry

###### Isolation is a trade-off

Before next week: install

REPEATABLE READ by default; it still allows the lost update | MongoDB Server, Shell and Compass

[p.59]
##### Thank you

###### Questions?

[p.60]
###### Copyright © 2023 RMIT University Vietnam

### W6 - Tutorials
###### Week 6 Tutorials

Use the "company" database for the exercises here.

###### Exercise 1: Transaction

By default, MySQL does a commit after each SQL statement if that statement does not return an error.

You can execute the statement

START TRANSACTION;

to explicitly start a new transaction. This explicit transaction must end with either COMMIT or ROLLBACK

Execute those two scenarios

###### Scenario 1: Commit

1. Run **START TRANSACTION;**
2. Assign an employee as the department manager of one department
3. Increase the employee's salary by 2000
4. `COMMIT;`
5. Read the department and employee data again

###### Scenario 2: Rollback

1. Run **START TRANSACTION;**
2. Assign an employee as the department manager of one department
3. Increase the employee's salary by 2000
4. `ROLLBACK;`
5. Read the department and employee data again

###### Exercise 2: Locks

Open two sessions to follow the tasks described here.

###### 2.1 Shared lock & Exclusive lock

1. Session 1 & 2: START TRANSACTION
2. Session 1: SELECT one Employee
3. Session 2: SELECT and UPDATE the Salary of the Employee selected in Session 1
4. Observe the result

Now, instead of SELECT, use SELECT … FOR SHARE/UPDATE and observe the new result.

###### 2.2 Deadlock

1. Session 1 & 2: START TRANSACTION
2. Session 1: Get the salary of the employee whose Ssn is '123456789' FOR SHARE
3. Session 2: Get the salary of the employee whose Ssn is '333445555' FOR SHARE
4. Session 1: Update the salary of the employee whose Ssn is '333445555'
5. Session 2: Update the salary of the employee whose Ssn is '123456789'

What are your conclusions?

###### Exercise 3: Isolation Levels

Open two sessions to follow the tasks described here.

###### 3.1 Default level (Repeatable Read)

1. Session 1 & 2: START TRANSACTION
2. Session 1: Get the salary of the employee whose Ssn is '123456789' (*)
3. Session 2: Update the salary of the employee whose Ssn is '123456789' and COMMIT
4. Session 1: Get the salary of the employee whose Ssn is '123456789'
5. Session 1: COMMIT and get the salary of the employee whose Ssn is '123456789' again

What are your conclusions?

###### 3.2 Read Uncommitted

1. Session 1 & 2: Change the isolation level to Read Uncommitted
2. Session 1 & 2: START TRANSACTION
3. Session 1: Get the salary of the employee whose Ssn is '123456789'
4. Session 2: Update the salary of the employee whose Ssn is '123456789'
5. Session 1: Get the salary of the employee whose Ssn is '123456789' again
6. Session 2: ROLLBACK
7. Session 1: Get the salary of the employee whose Ssn is '123456789' again

What are your conclusions?

**Student Guide (If you need step by step guiding): click to expand**

###### How to use this guide

This guide walks you through every exercise in the Week 6 tutorial above, one statement at a time. It tells you exactly what to run and where, but not what you will see: you discover that yourself, and the questions help you explain it.

For every step, follow the same four moves:

1. **Predict.** Before you press Ctrl+Enter, decide what you expect: a value, an error, or a statement that waits.
2. **Run.** Run exactly one statement, in the session the step names.
3. **Observe.** Write what happened in the _What you saw_ column. Did it return at once or keep spinning? Which value came back?
4. **Explain.** Answer the questions under the table.

**Names used in this guide.** S1 is Session 1, your left window. S2 is Session 2, your right window. Questions are numbered by exercise (Q1.3 is Exercise 1, question 3) so you can discuss them with your tutor.

**A statement that keeps spinning is not broken.** It is waiting for the other session. Write "waits" in your table and carry on in the other window, exactly as the steps say.

###### Before you start: your predictions

Copy the five lines you posted in the chat for Solo activity 4 in the lecture, or make your predictions now. You will check them at the end.

| Exercise | Watch for | Your prediction |
| --- | --- | --- |
| 1 | What you read back after COMMIT, and after ROLLBACK |  |
| 2.1 | Does S2 return at once or wait, when S1 uses a plain SELECT, FOR SHARE, FOR UPDATE? |  |
| 2.2 | Which session gets an error, and why? |  |
| 3.1 | The three salaries S1 sees |  |
| 3.2 | The three salaries S1 sees |  |

###### Setup: two sessions on a fresh COMPANY

Every experiment today needs two separate sessions at the same time, on a freshly loaded COMPANY database. Do these five steps before Exercise 1; they follow the tutorial setup in the lecture.

###### Step S1. Reload COMPANY

Open company_innodb_withkey.sql (on GitHub, click Raw, then save it). In Workbench, make sure no text is selected and run the whole script with Ctrl+Shift+Enter (Cmd+Shift+Return on macOS), or the lightning icon. Check the row counts in the last result grid.

- **QS.1** The script starts with **DROP DATABASE IF EXISTS company**. What happens to the views, procedures and triggers you made in Week 5? Why would last week's triggers spoil today's results?

###### Step S2. Open two sessions

On the Workbench home screen, click your connection tile, go back to the home screen, and click the same tile again. You now have two connection tabs along the top. Place them side by side: the left one is S1, the right one is S2. (In a terminal: open two windows and run **mysql -u root -p company** in each.)

**![](images/57668471-week06_hint1_ex0_two_sessions.png)**

_Hint: connection tabs vs query tabs in Workbench_

Only the left set-up gives each window its own session, and every experiment today depends on that.

###### Step S3. Prove the two sessions are different

Run in S1, then in S2:

`SELECT CONNECTION_ID();`

| Session | What you saw |
| --- | --- |
| S1 |  |
| S2 |  |

- **QS.2** What would it mean if both windows printed the same number, and what would you do next? (The hint diagram in Step S2 helps.)

###### Step S4. Settings (run in both S1 and S2)

`USE company;   SET SESSION innodb_lock_wait_timeout = 10;   SELECT @@autocommit, @@transaction_isolation, @@innodb_lock_wait_timeout;`

| Variable | What you saw |
| --- | --- |
| @@autocommit |  |
| @@transaction_isolation |  |
| @@innodb_lock_wait_timeout |  |

- **QS.3** With the autocommit value you see, when is a single UPDATE saved permanently if you do not write START TRANSACTION?
- **QS.4** The default lock wait is 50 seconds. Why is 10 seconds more useful today?

###### Step S5. Workbench checks

- Leave the **auto-commit** toggle in the editor toolbar switched on. **START TRANSACTION** pauses it for you.
- Keep **Safe Updates** unticked (Week 1 setup), or some UPDATEs fail with Error 1175.
- Keep **DBMS connection read timeout** at 600 (Week 2 setup), so Workbench does not drop a session that is waiting.

###### How to run each step

Run **one statement at a time** with Ctrl+Enter (Cmd+Return on macOS): it runs only the statement under the cursor. Never run a whole exercise at once, because the order and timing between the two windows is the experiment.

If a statement keeps spinning, it is waiting for the other session. Write "waits", switch to the other window, and continue. Before you reload COMPANY at any point, end the transaction in **both** windows with COMMIT or ROLLBACK, or the reload itself will wait.

###### Exercise 1: COMMIT vs ROLLBACK

You will run the same two kinds of change twice. The first time you end with COMMIT, the second time with ROLLBACK. Watch what each session can see before and after the ending.

![](images/57668474-week06_hint2_ex1_transaction_endings.png)

_Hint: the life of one transaction_

Keep this picture in mind as you run each scenario; the bold questions in it are answered by your own results.

###### Step 0. Look before you change anything (S1)

`SELECT @@autocommit;      SELECT d.Dnumber, d.Dname, d.Mgr_ssn, d.Mgr_start_date, e.Fname, e.Lname, e.Salary   FROM Department d JOIN Employee e ON e.Ssn = d.Mgr_ssn   WHERE d.Dnumber = 5;      SELECT Ssn, Fname, Lname, Salary FROM Employee WHERE Ssn = '123456789';`

The second query is the **department query**: it shows a department and its manager's salary together. You will reuse it many times, changing only the department number.

- **Q1.1** Who manages Research (department 5) right now, and what does John Smith (123456789) earn? Write both down.

###### Scenario 1: end with COMMIT (John becomes manager of Research)

| Step | Session | Run | What you saw |
| --- | --- | --- | --- |
| 1 | S1 | START TRANSACTION; |  |
| 2 | S1 | UPDATE Department SET Mgr_ssn = '123456789', Mgr_start_date = CURDATE() WHERE Dnumber = 5; |  |
| 3 | S1 | UPDATE Employee SET Salary = Salary + 2000 WHERE Ssn = '123456789'; |  |
| 3a | S1 | the department query for department 5 |  |
| 3b | S2 | the department query for department 5, then SELECT Ssn, Fname, Salary FROM Employee WHERE Ssn = '123456789'; |  |
| 4 | S1 | COMMIT; |  |
| 5 | S1, then S2 | the department query for department 5, and John's salary |  |
| 6 | S1 | ROLLBACK; then John's salary again |  |

- **Q1.2** _Predict before step 3b._ S1 has changed the manager and the salary but has not committed. Will S2 see the old values or the new ones? Will S2 have to wait?
- **Q1.3** Compare steps 3a and 3b. Why can two sessions show different data at the same moment? Which session's view matches what is permanently stored?
- **Q1.4** Did S2's view change between steps 3b and 5? If so, which statement caused it, and could the ROLLBACK at step 6 undo it? If the raise had been a mistake, how could you reverse it now?

###### Scenario 2: end with ROLLBACK (Alicia becomes manager of Administration)

This scenario uses Alicia Zelaya (999887777) and Administration (department 4). John already manages Research after Scenario 1, so assigning him again would change nothing.

| Step | Session | Run | What you saw |
| --- | --- | --- | --- |
| 0 | S1 | the department query for department 4, and SELECT Ssn, Fname, Lname, Salary FROM Employee WHERE Ssn = '999887777'; |  |
| 1 | S1 | START TRANSACTION; |  |
| 2 | S1 | UPDATE Department SET Mgr_ssn = '999887777', Mgr_start_date = CURDATE() WHERE Dnumber = 4; |  |
| 3 | S1 | UPDATE Employee SET Salary = Salary + 2000 WHERE Ssn = '999887777'; |  |
| 3a | S1 | the department query for department 4 |  |
| 4 | S1 | ROLLBACK; |  |
| 5 | S1 | the department query for department 4, and Alicia's salary |  |

- **Q1.5** _Predict before step 4._ After ROLLBACK, who will manage Administration, and what will Alicia earn?
- **Q1.6** Compare steps 0, 3a and 5, including Mgr_start_date. Did the two UPDATEs really run? Did ROLLBACK undo only the last statement, or everything since START TRANSACTION?
- **Q1.7** _Optional._ Between steps 3a and 4, run the department query for department 4 in S2. What does S2 see, and does that match your answer to Q1.3?

###### What are your conclusions?

- **Q1.8** In one sentence each: what does COMMIT do, what does ROLLBACK do, and who can see a change before COMMIT?
- **Q1.9** In the lecture's bank transfer example, 100 went missing. How would START TRANSACTION and COMMIT have prevented it?

###### Challenges (optional)

Try each one in S1. Predict first, then run.

**A. Forget START TRANSACTION.**

`UPDATE Employee SET Salary = Salary + 2000 WHERE Ssn = '999887777';   ROLLBACK;   SELECT Ssn, Fname, Salary FROM Employee WHERE Ssn = '999887777';`

- **Q1.10** What salary do you see, and why? If it is not Alicia's original salary, write one UPDATE that restores it.

**B. An error in the middle of a transaction.**

`START TRANSACTION;   UPDATE Employee SET Salary = Salary + 2000 WHERE Ssn = '453453453';   UPDATE Department SET Mgr_ssn = '000000000' WHERE Dnumber = 1;   SELECT Ssn, Fname, Salary FROM Employee WHERE Ssn = '453453453';   ROLLBACK;   SELECT Ssn, Fname, Salary FROM Employee WHERE Ssn = '453453453';`

- **Q1.11** What happened at the second UPDATE, and why? (Hint: look at the foreign keys in the COMPANY script.) Before the ROLLBACK, was Joyce's raise still there? What does this tell you about errors inside a transaction, and why do the lecture's procedure and Node.js examples add an error handler and **try/catch**?

**C. A CREATE TABLE in the middle.**

`START TRANSACTION;   UPDATE Employee SET Salary = Salary + 2000 WHERE Ssn = '999887777';   CREATE TABLE tmp_x (x INT);   ROLLBACK;   SELECT Ssn, Fname, Salary FROM Employee WHERE Ssn = '999887777';   DROP TABLE tmp_x;`

- **Q1.12** Did the ROLLBACK undo the raise? Explain what CREATE TABLE did to the open transaction.

###### Reset before Exercise 2

Run COMMIT or ROLLBACK in both windows, then reload COMPANY (Step S1). Exercise 2 needs John back on his original salary.

###### Exercise 2.1: Shared and exclusive locks

You will run the worksheet's steps three times. Only S1's read at step 2 changes: a plain SELECT (Round A), then **FOR SHARE** (Round B), then **FOR UPDATE** (Round C). Each round, S2 tries a plain SELECT, a **FOR SHARE** and an UPDATE on the same row. In every table, write whether each statement returned **at once** or **waits**, and what it showed.

![](images/57668478-week06_hint3_ex2-1_lock_rules.png)

_Hint: shared and exclusive lock rules from the lecture_

Use this grid to make your predictions in Rounds B and C. Round A tests the one statement the grid leaves out.

###### Looking inside: the lock query

Some steps ask you to run this in a session that is not waiting. It lists every row lock InnoDB holds or is waiting for right now.

`SELECT t.PROCESSLIST_ID AS conn, l.OBJECT_NAME AS tbl, l.INDEX_NAME AS idx,   l.LOCK_TYPE AS type, l.LOCK_MODE AS mode, l.LOCK_STATUS AS status, l.LOCK_DATA AS data   FROM performance_schema.data_locks l   JOIN performance_schema.threads t ON t.THREAD_ID = l.THREAD_ID   ORDER BY conn, type DESC, data;`

How to read it: **conn** is the session's **CONNECTION_ID()**. In **mode**, **S** means shared and **X** means exclusive; **IS** and **IX** are table-level "intention" locks InnoDB takes first; **REC_NOT_GAP** means a lock on one row only. **status** is GRANTED or WAITING. **data** is the key of the locked row.

To see who is waiting for whom:

`SELECT waiting_pid, waiting_query, blocking_pid, wait_age_secs FROM sys.innodb_lock_waits;`

###### Round A: S1 uses a plain SELECT

| Step | Session | Run | At once or waits? | What you saw |
| --- | --- | --- | --- | --- |
| 1 | S1, then S2 | START TRANSACTION; |  |  |
| 2 | S1 | SELECT Ssn, Fname, Salary FROM Employee WHERE Ssn = '123456789'; |  |  |
| 2a | S1 | the lock query |  |  |
| 3 | S2 | SELECT Ssn, Fname, Salary FROM Employee WHERE Ssn = '123456789'; |  |  |
| 4 | S2 | UPDATE Employee SET Salary = Salary + 1000 WHERE Ssn = '123456789'; |  |  |
| 5 | S2 | the SELECT from step 3 |  |  |
| 6 | S1 | the SELECT from step 2 |  |  |
| 6a | S1 | the lock query |  |  |
| 7 | S2 | COMMIT; |  |  |
| 8 | S1 | the SELECT from step 2 |  |  |
| 9 | S1 | COMMIT; then the SELECT again |  |  |

- **Q2.1** _Predict before steps 3 and 4._ S1 has just read John's row inside a transaction. Will S2's SELECT have to wait? Will S2's UPDATE?
- **Q2.2** At step 2a, does S1 hold any lock on John's row? At step 6a, which session holds a lock on it, and in which mode?
- **Q2.3** At steps 6 and 8, did S1's SELECT wait, and which salary did it show, even after S2 committed? Where did InnoDB find that value? (Exercise 3.1 returns to step 8)

###### Round B: S1 uses FOR SHARE

| Step | Session | Run | At once or waits? | What you saw |
| --- | --- | --- | --- | --- |
| 1 | S1, then S2 | START TRANSACTION; |  |  |
| 2 | S1 | SELECT Ssn, Fname, Salary FROM Employee WHERE Ssn = '123456789' FOR SHARE; |  |  |
| 2a | S1 | the lock query |  |  |
| 3 | S2 | SELECT Ssn, Fname, Salary FROM Employee WHERE Ssn = '123456789'; |  |  |
| 4 | S2 | SELECT Ssn, Fname, Salary FROM Employee WHERE Ssn = '123456789' FOR SHARE; |  |  |
| 5 | S2 | UPDATE Employee SET Salary = Salary + 1000 WHERE Ssn = '123456789'; |  |  |
| 6 | S1 | the lock query, then the sys.innodb_lock_waits query |  |  |
| 7 | S1 | COMMIT; (now watch S2's window) |  |  |
| 8 | S2 | the SELECT from step 3, then COMMIT; |  |  |

- **Q2.4** _Predict before step 3._ Which of S2's three statements (steps 3, 4 and 5) will wait?
- **Q2.5** Check the lock query at steps 2a and 6: S1 and S2 both held a FOR SHARE lock on the same row. Why was that allowed, when S2's UPDATE was not? Use the lock rules in the hint diagram.
- **Q2.6** At exactly which moment did S2's UPDATE finish? What does that tell you about when a transaction releases its locks?

###### Round C: S1 uses FOR UPDATE

| Step | Session | Run | At once or waits? | What you saw |
| --- | --- | --- | --- | --- |
| 1 | S1, then S2 | START TRANSACTION; |  |  |
| 2 | S1 | SELECT Ssn, Fname, Salary FROM Employee WHERE Ssn = '123456789' FOR UPDATE; |  |  |
| 2a | S1 | the lock query |  |  |
| 3 | S2 | SELECT Ssn, Fname, Salary FROM Employee WHERE Ssn = '123456789'; |  |  |
| 4 | S2 | SELECT Ssn, Fname, Salary FROM Employee WHERE Ssn = '123456789' FOR SHARE; (leave it for about 10 seconds) |  |  |
| 5 | S2 | UPDATE Employee SET Salary = Salary + 1000 WHERE Ssn = '123456789'; |  |  |
| 6 | S1 | COMMIT; (now watch S2's window) |  |  |
| 7 | S2 | COMMIT; then the SELECT from step 3 |  |  |

- **Q2.7** _Predict before step 3._ Which of S2's three statements will wait this time?
- **Q2.8** What happened at step 4 after about 10 seconds? Copy any message you saw. Is S2's transaction still open afterwards, and how does step 5 help you tell?
- **Q2.9** Compare the **mode** at step 2a of Round C with step 2a of Round B. What is the difference, and how does it explain your results?

John's salary goes up by 1000 in each round. That is expected: each round's UPDATE commits.

###### Round D (optional): S1 has an UPDATE that is not committed

| Step | Session | Run | At once or waits? | What you saw |
| --- | --- | --- | --- | --- |
| 1 | S1 | START TRANSACTION; then UPDATE Employee SET Salary = Salary + 1000 WHERE Ssn = '123456789'; |  |  |
| 2 | S2 | SELECT Ssn, Fname, Salary FROM Employee WHERE Ssn = '123456789'; |  |  |
| 3 | S2 | the same SELECT with FOR SHARE |  |  |
| 4 | S1 | ROLLBACK; (now watch S2's window) |  |  |
| 5 | S1 | START TRANSACTION; then the UPDATE from step 1 again |  |  |
| 6 | S2 | UPDATE Employee SET Salary = Salary + 1000 WHERE Ssn = '123456789'; |  |  |
| 7 | S1 | ROLLBACK; (now watch S2's window) |  |  |

- **Q2.10** Which salary did S2's plain SELECT show at step 2: the one before or after S1's UPDATE? Why?

###### Your results grid

Read each row as a sentence: S1 has run this and not committed; then S2 runs the statement at the top of the column. Fill each cell with **at once** or **waits**, from your three (or four) rounds. This is the answer to the worksheet's "Observe the result".

| S1 has done this, not committed | S2: plain SELECT | S2: SELECT … FOR SHARE | S2: UPDATE |
| --- | --- | --- | --- |
| plain SELECT (Round A) |  |  |  |
| SELECT … FOR SHARE (Round B) |  |  |  |
| SELECT … FOR UPDATE (Round C) |  |  |  |
| UPDATE (Round D, optional) |  |  |  |

###### What are your conclusions?

- **Q2.11** Compare the three columns of your grid. Which statements take row locks, which never wait, and why?
- **Q2.12** Most web apps run far more reads than writes. Why would a database designer want plain SELECTs never to wait?
- **Q2.13** In your group project, a user reads a product's stock and then buys one. Should that read use FOR SHARE or FOR UPDATE? Why?

###### Reset before Exercise 2.2

COMMIT or ROLLBACK in both windows, then reload COMPANY (Step S1).

###### Exercise 2.2: Deadlock

Each session will lock one employee for reading, then try to update the other session's employee. Predict carefully at steps 4 and 5, and keep your eyes on **both** windows at step 5.

The two employees are John Smith (123456789) and Franklin Wong (333445555). Both sessions should still have **innodb_lock_wait_timeout = 10** from Step S4.

| Step | Session | Run | At once or waits? | What you saw |
| --- | --- | --- | --- | --- |
| 1 | S1, then S2 | START TRANSACTION; |  |  |
| 2 | S1 | SELECT Salary FROM Employee WHERE Ssn = '123456789' FOR SHARE; |  |  |
| 3 | S2 | SELECT Salary FROM Employee WHERE Ssn = '333445555' FOR SHARE; |  |  |
| 3a | S1 | the lock query (Exercise 2.1) |  |  |
| 4 | S1 | UPDATE Employee SET Salary = Salary + 1000 WHERE Ssn = '333445555'; |  |  |
| 4a | S2 | the lock query |  |  |
| 5 | S2 | UPDATE Employee SET Salary = Salary + 1000 WHERE Ssn = '123456789'; |  |  |
| 5a | S1 | nothing to type: look at S1's window right after step 5 |  |  |
| 6 | S1 | SELECT trx_mysql_thread_id, trx_state FROM information_schema.innodb_trx; |  |  |
| 7 | S1 | SELECT Ssn, Fname, Salary FROM Employee WHERE Ssn IN ('123456789','333445555'); then COMMIT; |  |  |
| 8 | S2 | ROLLBACK; then the SELECT from step 7 |  |  |
| 9 | S1 | SHOW ENGINE INNODB STATUS; (open the Status cell and find LATEST DETECTED DEADLOCK) |  |  |

![](images/57668482-week06_hint4_ex2-2_wait_for_graph.png)

_Template: locks and wait-for graph for Exercise 2.2_

Copy this into your notes. Replace the two question marks in each box after step 3, then draw each dashed line as an arrow pointing the right way once you have run steps 4 and 5.

###### Questions

- **Q2.14** _Predict before steps 4 and 5._ Will S1's UPDATE of Franklin return at once? What will happen when S2 then tries to update John, and which session, if any, will get an error?
- **Q2.15** Complete the diagram: from step 3a, who holds which lock on which row; then draw the arrows after steps 4 and 5. Is the situation after step 4 already a deadlock? What changes after step 5?
- **Q2.16** What happened in each window at step 5? Copy any message you saw. Use steps 6 and 7 to say what was undone, compare it with step 4 of Exercise 2.1 Round C, and explain what an application should do when this happens.

###### Challenges (optional)

End both transactions before each challenge. Predict first, then run.

**A. Use FOR UPDATE instead.** Repeat steps 1 to 5, but end steps 2 and 3 with **FOR UPDATE** instead of **FOR SHARE**.

- **Q2.17** Did the deadlock go away? Explain why or why not, thinking about the order in which the two sessions lock the rows.

**B. Lock in the same order.**

| Step | Session | Run | At once or waits? | What you saw |
| --- | --- | --- | --- | --- |
| 1 | S1, then S2 | START TRANSACTION; |  |  |
| 2 | S1 | SELECT Ssn, Salary FROM Employee WHERE Ssn IN ('123456789','333445555') ORDER BY Ssn FOR UPDATE; |  |  |
| 3 | S2 | the same statement as step 2 |  |  |
| 4 | S1 | UPDATE Employee SET Salary = Salary + 1000 WHERE Ssn = '333445555'; then COMMIT; |  |  |
| 5 | S2 | UPDATE Employee SET Salary = Salary + 1000 WHERE Ssn = '123456789'; then COMMIT; |  |  |

- **Q2.18** Did either session get an error? What happened at step 3, and why does locking the rows in the same order matter?

**C. One row is enough.** Both sessions start a transaction and read **John** with **FOR SHARE**; then S1 updates John; then S2 updates John.

- **Q2.19** Predict, then run. Explain the result with the lock rules from Exercise 2.1. Why does the lecture advise using FOR UPDATE, not FOR SHARE followed by UPDATE, when you will change the row?

###### What are your conclusions?

- **Q2.20** In three sentences: what caused the deadlock, how did InnoDB resolve it, and which two habits would prevent it in your group project?

###### Reset before Exercise 3

COMMIT or ROLLBACK in both windows, then reload COMPANY (Step S1).

###### Exercise 3.1: Default level (REPEATABLE READ)

S1 reads John's salary, S2 changes it and commits, then S1 reads again. The question is whether S1's second read inside the same transaction sees S2's committed change.

| Step | Session | Run | At once or waits? | What you saw |
| --- | --- | --- | --- | --- |
| 0 | S1 and S2 | SELECT @@transaction_isolation; |  |  |
| 1 | S1, then S2 | START TRANSACTION; |  |  |
| 2 (*) | S1 | SELECT Salary FROM Employee WHERE Ssn = '123456789'; |  |  |
| 3 | S2 | UPDATE Employee SET Salary = Salary + 5000 WHERE Ssn = '123456789'; then COMMIT; |  |  |
| 4 | S1 | SELECT Salary FROM Employee WHERE Ssn = '123456789'; |  |  |
| 5 | S1 | COMMIT; then the same SELECT again |  |  |

![](images/57668483-week06_hint5_ex3-1_snapshot_timeline.png)

_Template: S1's reads in Exercise 3.1 and variant 4_

Copy the timeline and replace each question mark with the salary you saw. Fill the second lane when you run variant 4.

###### Questions

- **Q3.1** _Predict before steps 3 and 4._ Will S2's UPDATE have to wait because S1 has read the row? (Use your Exercise 2.1 grid.) After S2 commits, will S1 see the old salary or the new one?
- **Q3.2** At step 4, did reading the same row twice inside one transaction give the same answer? What is the problem called when it does not? Did the result change at step 5, after S1's COMMIT, and why?
- **Q3.3** The worksheet marks step 2 with (*). What do you think is special about that first read? Variant 1 below lets you test your idea.

###### Variants (try at least two)

Before each variant, end both transactions, then undo S2's raise in S1 with no transaction open:

`UPDATE Employee SET Salary = Salary - 5000 WHERE Ssn = '123456789';`

| Variant | What to change in the steps above | Your prediction | What you saw |
| --- | --- | --- | --- |
| 1. What the (*) is about | Skip step 2. S1's first read happens only at step 4 |  |  |
| 2. Snapshot up front | At step 1, S1 runs START TRANSACTION WITH CONSISTENT SNAPSHOT; instead. Skip step 2 |  |  |
| 3. A locking read | At step 4, S1 runs the SELECT with FOR SHARE added, then the plain SELECT once more |  |  |
| 4. READ COMMITTED | Before step 1, S1 runs SET SESSION TRANSACTION ISOLATION LEVEL READ COMMITTED; |  |  |
| 5. The lecture quiz: UPDATE after a snapshot | At step 4, S1 runs UPDATE Employee SET Salary = Salary + 1 WHERE Ssn = '123456789'; then the SELECT; finish with ROLLBACK; |  |  |

After variant 4, put S1 back: **SET SESSION TRANSACTION ISOLATION LEVEL REPEATABLE READ;**

- **Q3.4** Variants 1 and 2: when does InnoDB take S1's snapshot, at START TRANSACTION or at the first read? What does **WITH CONSISTENT SNAPSHOT** change, and why is that useful for backing up a whole database?
- **Q3.5** Variants 3 and 5: which statements read the snapshot, and which read the latest committed row? Why does this protect against lost updates?
- **Q3.6** Variant 4: did S1's two reads agree this time? Which problem from Part 3 of the lecture does this variant test for?

###### What are your conclusions?

- **Q3.7** In two sentences: what does REPEATABLE READ guarantee for plain SELECTs inside one transaction, and when does a transaction see other sessions' commits?
- **Q3.8** REPEATABLE READ still allows one problem in MySQL. Which one, and why does a snapshot not prevent it?

###### Exercise 3.2: READ UNCOMMITTED

This time both sessions run at the lowest isolation level. S2 changes John's salary but never commits it, and S1 keeps reading.

First end both transactions and reload COMPANY (Step S1), so John is back on his original salary.

| Step | Session | Run | At once or waits? | What you saw |
| --- | --- | --- | --- | --- |
| 1 | S1 and S2 | COMMIT; then SET SESSION TRANSACTION ISOLATION LEVEL READ UNCOMMITTED; then SELECT @@transaction_isolation; (one statement per line, each run with Ctrl+Enter) |  |  |
| 2 | S1, then S2 | START TRANSACTION; |  |  |
| 3 | S1 | SELECT Salary FROM Employee WHERE Ssn = '123456789'; |  |  |
| 4 | S2 | UPDATE Employee SET Salary = Salary + 5000 WHERE Ssn = '123456789'; (do not commit) |  |  |
| 5 | S1 | the SELECT from step 3 |  |  |
| 6 | S2 | ROLLBACK; |  |  |
| 7 | S1 | the SELECT from step 3, then COMMIT; |  |  |

**Why COMMIT first?** It ends any transaction still open in that window, so the new level really applies to the transaction you start in step 2. Run each statement on its own line.

![](images/57668484-week06_hint6_ex3-2_dirty_read_timeline.png)

_Template: S1's reads around S2's uncommitted change_

S2's change exists only between steps 4 and 6. Replace each question mark with the salary S1 saw, then draw a line from each read to the version it came from.

###### Questions

- **Q3.9** _Predict before steps 5 and 7._ S2's change is not committed. At READ UNCOMMITTED, will S1 see it? And after S2's ROLLBACK, what will S1 read?
- **Q3.10** At step 5, S2 held an exclusive lock on John's row. Did S1's SELECT have to wait? Explain using Exercise 2.1.
- **Q3.11** After step 6, does the value S1 read at step 5 exist anywhere in the database? What is this problem called? Give one real example, in a shop or a bank, where acting on that value would cause harm.

###### Checks (optional)

End both transactions before each check.

| Check | What to do | Your prediction | What you saw |
| --- | --- | --- | --- |
| A. Whose level matters? | S2 runs SET SESSION TRANSACTION ISOLATION LEVEL REPEATABLE READ;. S1 stays at READ UNCOMMITTED. Repeat steps 2 to 6 |  |  |
| B. One level up | S1 runs SET SESSION TRANSACTION ISOLATION LEVEL READ COMMITTED;. Repeat steps 2 to 7 |  |  |
| C. The wrong moment | In S1: START TRANSACTION;, the SELECT, then SET TRANSACTION ISOLATION LEVEL READ UNCOMMITTED;, then COMMIT; |  |  |

- **Q3.12** Check A: does the dirty read depend on the reader's level, the writer's level, or both?
- **Q3.13** Check B: which levels prevent dirty reads?
- **Q3.14** Check C: what happened? When must you choose the isolation level for a transaction?

###### What are your conclusions?

- **Q3.15** In two sentences: what is a dirty read, and which isolation level allows it?
- **Q3.16** MySQL lets you choose READ UNCOMMITTED, yet almost nobody uses it. Why does it save so little in InnoDB?

###### Clean up

In both windows run **SET SESSION TRANSACTION ISOLATION LEVEL REPEATABLE READ;** (or close and reopen the connection tabs). Then reload COMPANY so the next class starts clean.

###### Before you leave

###### Check your predictions

Go back to the prediction table at the start of this guide. For each row, write what really happened and circle the predictions you got wrong: those are the ideas to review before the final test.

| Exercise | What really happened | Right or wrong? | Which lecture topic explains it? |
| --- | --- | --- | --- |
| 1 |  |  |  |
| 2.1 |  |  |  |
| 2.2 |  |  |  |
| 3.1 |  |  |  |
| 3.2 |  |  |  |

###### Pull it together

- **Q4.1** Fill in the sentence: "A plain SELECT reads from ______ and takes ______ locks, so it never waits, except at the ______ isolation level."
- **Q4.2** Match each experiment to an ACID letter it demonstrates: Exercise 1 (COMMIT vs ROLLBACK), Exercise 2 (locks), Exercise 3 (isolation levels).
- **Q4.3** Pick one feature in your group project that changes several rows, or a counter that many users update (stock, seats, likes, a balance), and write the SQL steps it runs. Does it need a transaction? Should it use an atomic UPDATE (**SET x = x - 1**), **SELECT … FOR UPDATE**, or both? What should the code do if it receives Error 1213?
