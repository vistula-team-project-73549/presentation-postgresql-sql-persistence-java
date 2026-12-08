# Speaker notes

**PostgreSQL, SQL and Persistence in Java** - topic A05, Team Project - IT, Vistula University (AFiB Vistula), Warsaw.

Mykyta Shepelenko, student ID 73200 - slides 1-32. Emil Shamilov, student ID 73549 - slides 33-53.

This file is the narration, slide by slide. It is identical to the notes stored in `presentation.pptx`; it exists so that it can be read while recording without opening PowerPoint. Timestamps assume a steady 135 words per minute and are the figures used for the contents list in `README.md`.

---

## PART ONE - Mykyta Shepelenko, student ID 73200

### Opening

**Slide 1 - PostgreSQL, SQL and Persistence in Java**  `00:00:00`

Good afternoon. This is our technical presentation for the Team Project IT course, topic A05: PostgreSQL, SQL and Persistence in Java. My name is Mykyta Shepelenko, student number 73200, and my teammate is Emil Shamilov, student number 73549. We are both in lecture group 1.

The presentation is in two halves. I will take the database itself: how a relational schema is designed, what primary and foreign keys really guarantee, how to query across tables with joins, how indexes and query plans decide whether a query takes one millisecond or one second, and how transactions keep data consistent when something goes wrong. Emil will then take the Java side: how a Java application actually talks to PostgreSQL, starting from plain JDBC, moving up to JPA and Hibernate, and looking at the traps that come with an object-relational mapper, the N plus one problem in particular.

Throughout we use one single example that runs across the whole talk: a task manager with tasks and categories. It is small enough to hold in your head and it contains every feature we need to discuss.

**Slide 2 - What you should understand by the end**  `00:01:21`

These are the six things we want you to take away, and they double as the structure of the talk.

First, schema design: being able to look at a problem and decide what the tables are, what type each column should be, and where the keys go. Second, reading and writing SQL that spans more than one table, because a single-table query is rarely the interesting case. Third, reasoning about performance with evidence instead of folklore: we will read a real query plan. Fourth, transactions, which is how a database stays correct when two things happen at once or when an operation fails half way through. Fifth, the Java side: what JDBC gives you and what an object-relational mapper adds on top of it. And sixth, the mistakes that are easy to make and expensive to find later.

Notice that five of these six are about understanding rather than syntax. Syntax you can look up. Knowing that a foreign key is what stops your data becoming nonsense is the part that has to be in your head.

**Slide 3 - Contents**  `00:02:40`

Here is the running order, and the split between us. I take sections one to five, which is the database: foundations, schema design, querying, performance and transactions. Emil takes sections six to ten, which is everything on the Java side plus the operational question of how you change a schema that already holds real data.

The timestamps for each of these sections are in the README of our repository, so if you want to jump straight to transactions or straight to the N plus one discussion, you can.

One decision we made deliberately: rather than show a different toy example for each concept, we use the same two tables from beginning to end. Categories and tasks. It is the schema from our laboratory assignment, it has a real one-to-many relationship, and it is small enough that you will not have to re-learn the domain every time a slide changes. Everything you see on screen today exists as runnable SQL and Java in the repository.

### Section 1 - Relational foundations and PostgreSQL

**Slide 4 - Relational foundations and PostgreSQL**  `00:03:52`

Let us start with the question that is almost never asked in a database course: why relational at all? There are plenty of ways to store data. Understanding what the relational model buys you is the thing that lets you decide, later in your career, when it is the wrong choice.

**Slide 5 - Why a relational database**  `00:04:15`

The relational model, which Edgar Codd described in nineteen seventy, is built on a simple idea: store each fact once, and describe how facts relate to each other, rather than nesting one inside the other.

Look at the two panels. On the left, imagine every task row carrying the text "University" as its category. That looks convenient until somebody renames the category. Now you have to find every row that contains that string and update it, and if your update misses one row, your database is telling you two different things at the same time. That is called an update anomaly, and it is the problem normalisation exists to solve.

On the right, the name is stored exactly once in the categories table and each task stores only a number pointing at it. Renaming is a single-row update.

The second and third points matter just as much in practice. Declarative querying means you describe the result you want and the planner works out the access path, which is why the same SQL keeps working when the data grows and the optimal plan changes. And a mature relational database brings an entire operational ecosystem with it, which you would otherwise have to build yourself.

**Slide 6 - PostgreSQL at a glance**  `00:05:45`

PostgreSQL began as a research project at Berkeley in nineteen eighty-six and is now, by most surveys, the database developers most want to use. Six properties are worth knowing.

It is genuinely open source under a permissive licence, so there is no vendor lock-in and no licensing cost per core. It follows the SQL standard closely, and where the standard and convenience disagree PostgreSQL usually picks the standard, which means fewer surprises. It is fully ACID, which we will come back to in section five, with crash recovery through a write-ahead log and a concurrency mechanism called MVCC that lets readers and writers work at the same time without blocking each other.

The type system goes well beyond numbers and text. JSONB lets you store and index real JSON documents, so you can mix relational and document styles in one database. Arrays, ranges and UUIDs are first-class.

It is extensible, which is why PostGIS is the de facto standard for geospatial work and why pgvector made PostgreSQL a credible vector database for AI applications almost overnight.

And it is everywhere. Importantly for this course, Supabase is PostgreSQL. When you used Supabase in the laboratory assignments you were already writing against PostgreSQL.

**Slide 7 - Where the database sits**  `00:07:15`

This is the shape of a typical web application and it is worth fixing in your mind, because it tells you where each responsibility belongs.

The browser renders the interface and speaks HTTP and JSON. The Java backend receives those requests, applies business rules and decides what should happen. Below it sits a persistence layer, which is either plain JDBC or an object-relational mapper such as Hibernate; that layer turns Java method calls into SQL statements. At the far right, PostgreSQL executes the SQL and stores the data.

Now the point I want you to remember from this slide is in the dark panel. The front end will be rewritten. The backend framework will be replaced. The whole application may be deployed in three different places. But the data stays, and it typically outlives every piece of code that was ever written against it.

That asymmetry has a practical consequence. If the application has a bug, it corrupts one request and you fix it. If the schema is missing a constraint, every application that ever touches that table can corrupt the dataset, and the damage is permanent. So rules that must always be true belong in the database, declared once, not re-implemented hopefully in each application.

**Slide 8 - The running example: tasks and categories**  `00:08:46`

Here is the example we will use all the way through. A task manager, which is deliberately mundane, because the interesting part is the relationship and not the domain.

On the upper left, the categories table. Three rows, each with an id and a name. This is the "one" side of the relationship.

At the bottom, the tasks table. Each task has an id, a title, a completed flag and, crucially, a column called category id which holds the id of the category it belongs to. That is the "many" side: many tasks can carry the same category id.

Now look at the last row. Task eight has NULL in category id. NULL in SQL is not zero and it is not the empty string. It means "there is no value here", and it behaves differently from both: NULL is not equal to anything, not even to another NULL, which is why you write "IS NULL" rather than "equals NULL". We allowed this column to be nullable on purpose, so that a task can be created before anyone has decided which category it belongs to. In section two I will argue for that decision properly, because making a foreign key nullable is a real trade-off and not just laziness.

### Section 2 - Designing the schema: keys and constraints

**Slide 9 - Designing the schema: keys and constraints**  `00:10:19`

Now we build the schema. This section is the heart of the first half, because almost every data problem you will meet in your career traces back to a schema that failed to state a rule that mattered.

**Slide 10 - Tables, columns and data types**  `00:10:36`

This is the whole schema. Twelve lines, and almost every word is doing work.

Take the types first. The completed column is boolean, not an integer that happens to hold zero or one, because then the database can reject the value seventeen. Title and description are text. In PostgreSQL, specifically, text and varchar perform identically, so picking varchar with an arbitrary length like two hundred and fifty-five buys you nothing except a limit you will eventually regret. If there were a timestamp here it would be timestamptz, with a time zone, never a formatted string.

Then the identity columns. GENERATED BY DEFAULT AS IDENTITY is the SQL-standard way of saying "the database assigns the next number". You may still see SERIAL in older material; it works, but it is a PostgreSQL-specific shortcut that leaves the sequence ownership slightly looser. Prefer IDENTITY in new code.

And then the constraints, which are the real content. NOT NULL on title is a statement about the domain: a task with no title is not a task. DEFAULT false on completed means the application does not have to remember to send it. Every one of these is a promise the database keeps, for every application, forever - including the ones written after you leave the project.

**Slide 11 - Primary keys**  `00:12:10`

A primary key is the column, or set of columns, that identifies one single row. Declaring it does three things at once: the values must be unique, they may not be NULL, and PostgreSQL silently builds an index on it so that looking a row up by its key is fast.

The design question is which column to use, and there are two schools. A surrogate key is a meaningless generated number, which is what we use. Its great virtue is that it never has to change, precisely because it never carried any meaning. We can rename the category from "University" to "Studies" and every task that references id number one is still correct, because the tasks never referenced the name.

A natural key uses a real attribute: the category name itself, an ISBN for a book, an e-mail address for a user. It is more readable and saves a join sometimes. The problem is that real-world attributes change. People change e-mail addresses, products get renamed, and a country code you assumed was stable gets reassigned. When a natural key changes, every row in every table that references it has to change too.

At the bottom, two things worth noting: a primary key is what makes "WHERE id equals three" guaranteed to return at most one row, and a key can span several columns, which is exactly how you model a many-to-many join table.

**Slide 12 - Foreign keys and referential integrity**  `00:13:54`

Here is the clause that makes the relationship real. REFERENCES categories id tells PostgreSQL that any value in this column must already exist as an id in the categories table.

Look at what happens when you break it. We try to insert a task pointing at category ninety-nine, which does not exist. The database does not shrug and store it. It refuses the insert and names the constraint that was violated. That state, a row pointing at a parent that is not there, is called a dangling reference, and in a database without foreign keys it accumulates silently until some report crashes months later.

The panel on the right is the part students most often miss. This protection is not a feature of your application. It applies to every connection: your Java code, a colleague typing into psql at midnight, a migration script, a scheduled job. Validation in the application layer protects only the paths that remember to call it. A foreign key protects the data itself.

Two practical notes. The check costs a lookup on every insert and update, which is cheap because the referenced column is a primary key and therefore already indexed. And the constraint doubles as documentation that machines can read: Hibernate, PostgREST and diagramming tools all discover the relationship by reading the foreign key, which is exactly how the embedded query in our laboratory application worked.

**Slide 13 - What happens when the parent is deleted**  `00:15:36`

A foreign key stops you creating a bad reference. But what about deleting a good one? Suppose we delete the University category while three tasks still point at it. Something has to give, and SQL makes you choose in advance.

RESTRICT, which is effectively the default, simply refuses the delete while any child row still references the parent. Nothing is ever lost. The cost is that the caller has to do the cleanup first, which is an honest cost.

CASCADE deletes the children along with the parent. This is the right answer when the child genuinely cannot exist on its own - the lines of an invoice, say, have no meaning once the invoice is gone. It is the wrong answer, and a genuinely dangerous one, when the child is independent. One DELETE on a category would silently destroy three tasks that someone spent a week on.

SET NULL, which is what we chose, keeps the tasks and clears their category. The reasoning is simple: in this domain, a task is the valuable thing and the category is just a label. Losing a label is annoying. Losing the task is data loss.

Notice that this is a design decision, not a technical one. The database cannot tell you which is right; it can only enforce the one you pick. And notice at the bottom that there is a matching ON UPDATE clause, which with surrogate keys almost never fires - another quiet argument for surrogate keys.

**Slide 14 - One-to-many, drawn out**  `00:17:26`

This is the same relationship drawn as an entity diagram, and there is one idea here worth more than the picture.

On the left, categories, with its primary key. On the right, tasks, with its own primary key and the foreign key pointing back. The one and the N on the line are the cardinality: one category relates to many tasks.

Now the idea. The relationship is stored on the many side. Always. Each task carries exactly one category id. The categories table holds no list of its tasks at all; if you want them, you search the tasks table for rows whose category id matches.

Why can it not be the other way round? Because a category would need to store a list of task ids, and a relational table has a fixed set of columns. You cannot have a column that is sometimes three values and sometimes three hundred. The single-value side is the only side that fits.

This generalises. One-to-one is the same thing with a unique constraint on the foreign key. Many-to-many cannot be stored on either side, which is why you create a third table whose entire purpose is to hold two foreign keys - students and courses, with an enrolments table between them. When Emil shows the Java mapping later, you will see this same asymmetry reappear as ManyToOne and OneToMany.

**Slide 15 - Normalisation, in the only three forms you need**  `00:19:07`

Normalisation has a reputation for being academic, which is unfair, because the first three normal forms are just three ways of saying "do not store the same fact twice".

First normal form: one value per cell. If you find yourself putting "Commander, Gunner, Driver" into a single text column and then searching it with LIKE and percent signs, you have broken first normal form and you will pay for it in every query.

Second normal form matters only when your primary key spans several columns. It says every other column must depend on the whole key, not just part of it.

Third normal form is the one you will actually use. No non-key column may depend on another non-key column. The classic violation is exactly the mistake from slide five: storing category name in the tasks table alongside category id. The name depends on the id, not on the task, so it belongs in the categories table.

Our schema is in third normal form, which is why renaming a category is a single-row update.

And the caveat in the right-hand panel: denormalising, deliberately copying data to avoid a join, is a legitimate technique in reporting systems. But it is a decision you make after measuring, with full knowledge that you now own the job of keeping the copies in step. It is never the thing you do because you did not think about it.

**Slide 16 - Constraints beyond the keys**  `00:20:51`

Keys are not the only rules a schema can state. Two more are worth having in your vocabulary.

A CHECK constraint is an arbitrary boolean expression that every row must satisfy. Here, priority must be between one and five, so the value nine simply cannot be stored, by anyone, ever. And a due date may not be earlier than the creation date. These cost almost nothing and they remove entire categories of impossible state from your data.

UNIQUE says no two rows may share a value. PostgreSQL implements it with an index, which means you get the lookup speed for free. The last line is a nice trick worth remembering: by making the unique index on lower of name rather than on name, you forbid both "Work" and "work" from existing at the same time, which is almost always what a user expects.

And then the sentence at the bottom, which is the one to take away. People often argue about whether validation belongs in the application or the database, as if you had to choose. You do not. Validate in the application because that is where you can produce a helpful message in the user's language. Validate in the database because that is the only place the rule actually holds. If you have to drop one, drop the friendly message, not the guarantee.

### Section 3 - Querying with SQL: joins and aggregates

**Slide 17 - Querying with SQL: joins and aggregates**  `00:22:30`

The schema is designed. Now we read data out of it. The schema split our information across two tables deliberately, so every interesting question now requires putting them back together, and that operation is the join.

**Slide 18 - The shape of a SELECT**  `00:22:46`

Before joins, the basic shape, and one thing about it that trips people up constantly.

A SELECT statement is written in the order SELECT, FROM, WHERE, ORDER BY, LIMIT. It is not executed in that order. The engine starts with FROM, deciding which table to read; then WHERE, discarding the rows that do not match; then grouping if there is any; then SELECT, which picks and computes the output columns; then ORDER BY; then LIMIT.

The practical consequence is on the right. If you write an expression in your SELECT list and give it an alias, you cannot refer to that alias in the WHERE clause, because WHERE ran first and the alias did not exist yet. You can refer to it in ORDER BY, because that runs later. Students lose a surprising amount of time to this.

The filters at the bottom are the ones you will reach for every day. Note ILIKE, which is PostgreSQL's case-insensitive LIKE - convenient, but it cannot use an ordinary index when the pattern starts with a wildcard, which matters once the table is large. And note the fourth line: IS NULL, never equals NULL. NULL is not a value, it is the absence of one, and comparing anything to it yields unknown rather than true.

**Slide 19 - The four joins**  `00:24:21`

There are four kinds of join and in practice you will use two of them.

INNER JOIN returns only the rows that match on both sides. Join tasks to categories with an inner join and task eight, the one with no category, vanishes from the result. Sometimes that is exactly what you want. Often it is a silent bug: a row disappears from a report and nobody notices for a month.

LEFT JOIN keeps every row of the left-hand table and fills in NULLs where the right-hand table has nothing to offer. Every task appears, with its category name if it has one. This is the safe default when the left table is the thing you are actually listing, and it is what we use in our application.

RIGHT JOIN is the mirror image. It exists, it is correct, and you will almost never see it in real code, because writing the tables in the other order and using LEFT is easier to read.

FULL JOIN returns everything from both sides. Its honest use case is reconciliation: two datasets that are supposed to agree, and you want to see the rows that exist only in one of them.

The rule of thumb: ask yourself which table you are listing. That one goes on the left, and you use LEFT JOIN unless you specifically want to drop the unmatched rows.

**Slide 20 - INNER and LEFT on our own data**  `00:26:03`

Here is the difference made concrete, on the data you saw earlier.

Both queries are identical except for one word. On the left, INNER JOIN. On the right, LEFT JOIN. The join condition is the same: match the category id on the task to the id on the category.

Look at the two result sets. The inner join returns three rows. The left join returns four. The extra row is task eight, the one with no category, and its category column comes back as NULL.

That difference of one word is one of the most common sources of quietly wrong reports in professional software. Somebody writes a dashboard with an inner join, every number is slightly too low, and because the number looks plausible nobody questions it. Emil's statistics page in our laboratory assignment has exactly this hazard: if you count tasks per category with an inner join, the uncategorised tasks disappear and the total stops matching.

The habit worth building: whenever you write a join, ask yourself how many rows went in and how many came out. If the count dropped, you should be able to name the rows that were dropped and say that you meant it.

**Slide 21 - Aggregates and GROUP BY**  `00:27:31`

This single query produces the whole statistics page from our laboratory application, and it demonstrates four things worth knowing.

GROUP BY collapses the joined rows into one row per category. Every column in the SELECT list must then be either one of the grouping columns or an aggregate function, because anything else would have many possible values and the database refuses to guess.

First subtlety: COUNT of t dot id, not COUNT star. COUNT of a column skips NULLs. Because we used a LEFT JOIN, a category with no tasks still produces one row, with NULL in every task column; COUNT of t dot id correctly reports zero for it, whereas COUNT star would report one. That single character is the difference between a correct dashboard and a wrong one.

Second, FILTER. This is the clean SQL-standard way of applying a condition to one aggregate only. You will often see SUM CASE WHEN completed THEN one ELSE zero END instead; it works, FILTER reads better.

Third, NULLIF. If a category has no tasks, the denominator is zero. NULLIF turns that zero into NULL, and dividing by NULL gives NULL rather than raising a division-by-zero error. It is the SQL equivalent of the guard Emil wrote in JavaScript.

And note the LEFT JOIN again: with an inner join, an empty category would be missing from the report entirely instead of showing a zero.

**Slide 22 - WHERE, GROUP BY, HAVING**  `00:29:14`

This is a distinction that confuses people for years if nobody explains it once, so let me explain it once.

WHERE and HAVING both filter, but at different moments. WHERE runs before the grouping and filters individual rows. HAVING runs after the grouping and filters whole groups.

Walk through the query at the bottom. First, WHERE discards every task created before the first of January. Those rows never reach the grouping stage at all, so they do not contribute to any count. Then GROUP BY collapses what is left into one row per category. Then HAVING looks at each of those groups and throws away the ones whose count is two or less.

This is why you cannot put an aggregate in WHERE. Writing "WHERE COUNT star greater than two" is a syntax error, because at the moment WHERE runs, no counting has happened yet - there are no groups to count. Conversely, putting a plain row condition in HAVING usually works but is wasteful, because you grouped rows only to throw them away afterwards.

A quick test for yourself: "tasks created this year" is a property of one row, so WHERE. "Categories with more than two tasks" is a property of a group, so HAVING.

### Section 4 - Indexes and query plans

**Slide 23 - Indexes and query plans**  `00:30:46`

Everything so far has been about correctness. This section is about speed, and more importantly about how you find out whether something is slow and why, rather than guessing.

**Slide 24 - What an index actually is**  `00:30:59`

An index is a second data structure, stored alongside the table, that keeps the values of one or more columns in sorted order together with pointers to the rows they came from. The default in PostgreSQL is a B-tree, a balanced tree where every leaf is the same distance from the root.

The two panels are the whole argument. Without an index, finding the tasks in category one means reading every row and testing it. That is a sequential scan, and its cost grows in direct proportion to the size of the table. With ten rows you will never notice. With ten million rows you read ten million rows to return three.

With an index, the database walks down the tree instead. Because the tree is balanced and each node has a high branching factor, the depth grows logarithmically. Ten million entries is a tree about twenty-three comparisons deep, and in practice three or four disk pages. That is the difference between a query you can run in a web request and a query you cannot.

At the bottom, two refinements worth knowing. A partial index indexes only the rows matching a condition - if you only ever query open tasks, index only those, and the index stays small. And a composite index covers several columns, but the order matters: an index on category id then completed can serve a query on category id alone, because that is the leading column, but it cannot efficiently serve a query on completed alone. Think of a phone book sorted by surname then first name.

**Slide 25 - Index the foreign key - PostgreSQL will not**  `00:32:55`

This is the single most useful practical fact in this section, and it is the one most often missed.

PostgreSQL automatically creates an index for a primary key and for a unique constraint, because it needs one to enforce them. It does not create an index on a foreign key column. People assume it does, because the foreign key clearly involves an index - but that index is on the parent side, the categories id, which is already a primary key. The child column, tasks dot category id, is left completely bare.

Two things suffer. The obvious one is querying: every time the user filters by category, that is a WHERE on category id, and without an index it is a full table scan.

The less obvious one is in the dark panel, and it is the one that bites in production. Remember ON DELETE SET NULL. When somebody deletes a category, PostgreSQL must find every task referencing it in order to clear the column. Without an index on the child column, that search is a sequential scan of the entire tasks table, while holding locks. A single, apparently trivial delete can freeze the application for seconds.

So the rule is simple and worth memorising: whenever you declare a foreign key, create an index on the referencing column in the same migration. It is one line, and it is in our database dot sql for exactly this reason.

**Slide 26 - Reading EXPLAIN**  `00:34:41`

This is how you stop guessing. EXPLAIN asks PostgreSQL what plan it would use. EXPLAIN ANALYZE actually executes the query and tells you what really happened, including real timings.

On the left, the same query before we added the index. The first line says Seq Scan, sequential scan, which means it read the whole table. Look at the line "Rows Removed by Filter": nine hundred and ninety-seven thousand rows were read and discarded to produce under three thousand. Execution time, eighty-five milliseconds.

On the right, after creating the index. Now the plan starts with a Bitmap Index Scan on our new index, and the execution time is two point one milliseconds. Forty times faster, from one line of DDL.

Three things to know when you read these. First, "cost" is an arbitrary internal unit used to compare candidate plans; it is not milliseconds and it is meaningless on its own. "Actual time" is real. Second, compare the estimated row count with the actual row count. If the planner expected ten rows and got a million, it probably chose the wrong plan because its statistics are out of date, and the fix is to run ANALYZE on the table. Third, phrases like "Rows Removed by Filter" are where the waste is visible.

This is a skill, not a trick. If you remember one thing from this section: when a query is slow, do not speculate. Run EXPLAIN ANALYZE and read it.

**Slide 27 - Indexes are not free**  `00:36:28`

Having just shown a forty-fold speed-up, let me immediately warn you against the obvious conclusion, which is to index everything.

Every index has to be kept up to date. When you insert a row, the database writes the row and then updates every index on that table. If you have ten indexes, one insert becomes eleven write operations. For a table that is written to constantly, over-indexing can make the system slower overall, which is a surprisingly common production problem.

Indexes also occupy real space on disk and in memory, and they compete with the table itself for cache.

Sometimes the planner will simply ignore your index, and it is right to. If a query is going to return half the table, jumping back and forth through an index is more expensive than reading the table in order. People see "it is not using my index" and assume a bug; usually it is the planner being correct.

And on a small table an index is pointless, because the entire table already fits in a page or two.

So the discipline is: index the columns you filter on, join on and sort by. Then measure with EXPLAIN ANALYZE. Then stop. Adding indexes speculatively is as much a mistake as having none.

### Section 5 - Transactions and ACID

**Slide 28 - Transactions and ACID**  `00:38:01`

The last section of my half. Everything until now assumed operations succeed and happen one at a time. Neither assumption is true in a real system, and transactions are the mechanism that copes with that.

**Slide 29 - ACID**  `00:38:16`

ACID is the set of four guarantees a relational database gives you about a transaction, and a transaction is simply a group of statements treated as one indivisible unit of work.

Atomicity means all or nothing. If a transaction contains five statements and the fourth one fails, the first three are undone. There is no half-applied state - not even if the machine loses power between statement three and statement four, because recovery will roll the incomplete transaction back on restart.

Consistency means the transaction takes the database from one valid state to another. Every constraint you declared in section two holds when the transaction ends. The database will not commit a state that violates a foreign key.

Isolation means concurrent transactions do not see each other's unfinished work. If two users are modifying data at the same instant, each behaves as though it had the database to itself. This is the hardest of the four and the one with tunable levels, which is the next slide but one.

Durability means that once COMMIT returns, the data is safe. PostgreSQL achieves this by writing changes to a write-ahead log and physically flushing that log to disk before it tells you the commit succeeded. If the server dies one millisecond later, the data is still there on restart.

These four together are the reason a bank can run on a relational database.

**Slide 30 - COMMIT and ROLLBACK**  `00:39:59`

Here is a transaction in practice. BEGIN opens it. Then three statements that belong together: create an Archive category, move every completed task into it, and delete the old Work category.

Those three statements must not be allowed to happen partially. If the move succeeds and the delete fails, you have tasks pointing somewhere unintended. So at the end you either COMMIT, and all three become permanent at the same instant, or ROLLBACK, and it is as if none of them ever ran.

The right-hand panel describes a PostgreSQL behaviour that surprises people. If a statement inside a transaction fails, PostgreSQL does not just skip it; it puts the whole transaction into an aborted state, and every subsequent statement returns an error until you roll back. This is deliberate: it makes it impossible to accidentally commit half of your intended work.

The second panel is important for the Java half of this talk. If you do not say BEGIN, every statement runs in its own implicit transaction and commits immediately. That is called autocommit, and it is the default in psql and in JDBC. It is also why inserting ten thousand rows one at a time without a transaction is dramatically slower than wrapping them in one - each insert is paying for its own disk flush.

And the canonical example at the bottom: debit one account, credit another. A system that can commit the debit alone has not got a performance problem. It has lost somebody's money.

**Slide 31 - Isolation levels and the anomalies they prevent**  `00:41:49`

Isolation is the one ACID property you can trade away, because full isolation costs performance. The SQL standard defines four levels in terms of three anomalies they permit.

A dirty read means seeing another transaction's uncommitted changes - data that may still be rolled back and never have existed. A non-repeatable read means running the same SELECT twice inside one transaction and getting different values, because somebody committed an update in between. A phantom read is the same thing for whole rows: the second SELECT returns rows that were not there the first time.

PostgreSQL's default is Read committed. Every statement sees a snapshot of the database as it was when that statement began, so you never see dirty data, but two statements in the same transaction can see different snapshots.

Repeatable read takes one snapshot at the start of the transaction and keeps it. Notably, PostgreSQL's implementation also prevents phantom reads here, which the standard does not require - PostgreSQL is stricter than the specification.

Serializable guarantees the result is equivalent to running the transactions one at a time.

The last bullet is the practical warning. Higher is not automatically better. At Serializable, PostgreSQL may abort your transaction with a serialisation failure, and it is then your application's job to catch that and retry. If you raise the isolation level without writing retry logic, you have not made your system safer, you have made it fail in a new way.

**Slide 32 - Part one, in five sentences**  `00:43:36`

Before I hand over, here is the whole of my half in five sentences.

Schema: a primary key identifies a row and a foreign key guarantees that a reference points at something real, and both are enforced for every client, not just for your application.

Joins: the relationship always lives on the many side, and LEFT JOIN should be your default because INNER JOIN drops unmatched rows without telling you.

Aggregates: GROUP BY collapses rows into groups, WHERE filters rows before that happens, HAVING filters groups after it.

Performance: index the columns you filter, join and sort on - the foreign key above all, because PostgreSQL will not do it for you - and confirm it with EXPLAIN ANALYZE instead of trusting your instinct.

Transactions: ACID means all or nothing, and the autocommit default is the reason an unbatched loop of inserts crawls.

Everything from here is about getting Java to produce the right SQL, and the most common failures there are failures to understand what I have just described. Emil.

## PART TWO - Emil Shamilov, student ID 73549

### Section 6 - Persistence in Java: JDBC

**Slide 33 - Persistence in Java: JDBC**  `00:44:52`

Thank you. I am Emil Shamilov, student number 73549, and I will take the second half: how a Java application actually talks to the database Mykyta has just designed.

We start at the bottom, with JDBC, because every higher-level tool in the Java ecosystem is built on it. If you understand JDBC, Hibernate stops being magic.

**Slide 34 - The object-relational impedance mismatch**  `00:45:17`

Before any code, the problem that all of this exists to solve.

Java and SQL model the world differently. In Java you have objects with identity and inheritance, and one object holds a reference to another. Getting from a task to its category name is a field access that costs nothing.

In SQL you have rows and columns. There is no inheritance and there are no references, only a number in one table that matches a number in another. Getting from a task to its category name is a join, and a join is work.

This gap has a name, the object-relational impedance mismatch, and the table at the bottom lists the four classic faces of it.

Granularity: a single Java object might naturally span several tables, or several small objects might live in one. Inheritance: there is simply no subclassing in SQL, so an ORM has to fake it with one of three table strategies, each with real drawbacks. Identity: Java has reference equality and the equals method, the database has the primary key, and the two can disagree in ways that produce genuinely baffling bugs. And navigation, which is the one that causes the most damage in practice: calling getCategory looks like a free field access, but behind it may be a database round trip over the network. Remember that line - it is the whole N plus one problem in advance.

**Slide 35 - JDBC: the foundation everything sits on**  `00:47:01`

JDBC, the Java Database Connectivity API, is the layer every other persistence tool in Java sits on.

The stack runs top to bottom. Your repository class calls the JDBC API, which is a set of interfaces in the java dot sql package that ship with the JDK itself. Those interfaces are implemented by a driver, which you add as a dependency - for us, the PostgreSQL JDBC driver. The driver speaks PostgreSQL's wire protocol over TCP to the server.

The point of this design is portability. The interfaces are standard, so your code calls the same methods regardless of the database; only the driver dependency and the connection URL change. That URL at the bottom is worth recognising: jdbc colon postgresql, then host, port and database name.

Now the bullet that matters most for the rest of this half. Hibernate does not talk to PostgreSQL. Spring Data does not talk to PostgreSQL. They generate SQL and hand it to JDBC, which hands it to the driver. So when something behaves strangely in an ORM, the question is always the same: what SQL actually reached the driver? Turn on SQL logging and look. Nearly every ORM mystery dissolves at that point.

**Slide 36 - JDBC in code**  `00:48:30`

This is what JDBC looks like in full. It is verbose, and every line of that verbosity is doing something.

At the top, the SQL, written out as a Java text block. Notice the question mark in the WHERE clause: that is a bind parameter placeholder, and the next slide explains why it matters enormously.

Then the try-with-resources block. A Connection, a PreparedStatement and a ResultSet are all scarce resources - a connection is a real socket and a real backend process on the server. If you leak them, your application runs fine in testing and then exhausts the connection pool in production. This syntax guarantees they are closed, in reverse order, even if an exception is thrown in the middle.

Then setLong, binding our category id to the first placeholder. JDBC parameter indexes start at one, not zero. Everybody gets this wrong once.

Then the loop. ResultSet dot next moves the cursor forward and returns false when the rows are exhausted. Inside, we read each column by name and copy it into a field of our Task object.

That copying is the boilerplate that drove the industry to object-relational mappers. But notice what you have here: you can see exactly what SQL runs, exactly once, and exactly which columns come back. Keep that in mind when we get to the N plus one problem, because that is precisely the visibility an ORM takes away.

**Slide 37 - PreparedStatement and SQL injection**  `00:50:15`

This is the most important security slide in the talk, and the vulnerability it describes has been number one or number three on the OWASP top ten for twenty years.

On the left, the wrong way: building SQL by concatenating user input into a string. Look at what a user can then do. If they type x quote OR quote one quote equals quote one, the resulting SQL has a condition that is always true and the query returns every row in the table. If they type x quote semicolon DROP TABLE tasks, the server receives two statements and executes both.

The reason this works is that the user's input became part of the command. The database cannot tell which characters came from the programmer and which came from the attacker.

On the right, the fix. The SQL contains a question mark where the value goes, and the value is supplied separately through setString. This is not escaping, and that distinction matters: the statement is sent to the server and parsed into a plan before the value is ever transmitted. By the time the value arrives, the structure of the query is already fixed. The value is data. It cannot become code. There is no clever quoting that defeats it.

Two bonuses. Prepared statements can be planned once and reused, so they are often faster. And every ORM binds parameters by default, which is one of the few unambiguous security arguments in their favour.

**Slide 38 - Transactions and pooling in JDBC**  `00:52:03`

Two operational things that JDBC makes you think about explicitly.

First, transactions. By default a JDBC connection is in autocommit mode, so every statement commits on its own - exactly the behaviour Mykyta described. To group statements you call setAutoCommit false, run your statements, and then call commit, or rollback in the catch block. That is the Java spelling of BEGIN, COMMIT and ROLLBACK.

The panel on the right describes a bug I want you to be able to recognise. A transaction belongs to a single Connection object. If the method you call inside the try block quietly asks the pool for its own connection, it is running in a different transaction entirely, and when you roll back, its work stays committed. The connection has to be passed through, or managed by a framework that does it for you. Spring's Transactional annotation exists precisely to hide this correctly.

Second, pooling. Opening a connection to PostgreSQL is expensive: a TCP handshake, authentication, and the server forks a whole new backend process. That is tens of milliseconds, which is far more than most queries take. So you do not open connections per request. A pool opens a set number at start-up and lends them out, and calling close returns the connection to the pool instead of destroying it. HikariCP is the standard and it is what Spring Boot uses by default. And size the pool for what the database can handle, not for how many users you hope to have.

### Section 7 - JPA, Hibernate and the persistence context

**Slide 39 - JPA, Hibernate and the persistence context**  `00:53:53`

JDBC works, but you saw the boilerplate. Copying twenty columns into twenty fields, by hand, for every table, is where object-relational mapping came from.

**Slide 40 - Three names people use interchangeably, wrongly**  `00:54:04`

Three names that get used as if they were synonyms, and are not.

JPA, the Jakarta Persistence API, is a specification. It is a document that defines interfaces and annotations - Entity, Id, EntityManager. You cannot run a specification.

Hibernate is an implementation of it, and by far the most common. Hibernate is the thing that actually generates SQL, manages caching and implements lazy loading. It predates JPA and still has powerful features outside the standard, which is why people sometimes use Hibernate-specific APIs deliberately.

Spring Data JPA is a convenience layer on top. You declare an interface with a method called findByCategoryIdAndCompletedFalse, you write no implementation at all, and Spring generates one by parsing the method name. It is genuinely productive and it is also the layer where you lose the most visibility, because you never see a line of query code.

The dark panel is the message of the whole second half. All three of these end up generating SQL and handing it to JDBC. None of them means you can stop understanding SQL. What they change is which SQL runs and when, and if you cannot inspect that decision, you cannot diagnose anything.

**Slide 41 - Mapping an entity**  `00:55:31`

Here is the Java class that corresponds to the tasks table. The annotations are the mapping.

Entity tells the JPA provider that instances of this class correspond to rows in a table. Table names the table, which you need when the class name and the table name differ. The class must have a no-argument constructor, because Hibernate instantiates it reflectively.

Id marks the primary key - this is the field that establishes database identity. GeneratedValue says who produces the value. IDENTITY means the database does it with its identity column, which matches the schema Mykyta showed. It is worth knowing that SEQUENCE behaves differently: Hibernate can fetch a block of ids in advance and then insert many rows without a round trip per row, so if you ever need to insert thousands of rows, SEQUENCE is dramatically faster than IDENTITY.

Column with nullable false mirrors the NOT NULL in the schema.

And the last panel is a warning worth stating plainly. These annotations describe a schema; they do not design one. Hibernate can generate tables from your classes, and in a tutorial that is delightful, but the result is a schema nobody chose. Design the schema, then map to it.

**Slide 42 - Mapping the relationship**  `00:57:00`

Now the relationship itself, and you will recognise the shape.

On the left, the Task class has a field of type Category, annotated ManyToOne. Many tasks, one category. JoinColumn names the actual foreign key column in the database, category underscore id - the very column from the schema.

On the right, Category optionally has a list of tasks, annotated OneToMany with mappedBy equals category. That mappedBy is the critical word. It says: I am not the owner of this relationship, the field called category on the other side is. Hibernate therefore knows there is exactly one foreign key column and that it is written from the Task side.

If you forget mappedBy, Hibernate concludes you have described two separate unidirectional relationships, and it will quietly create a join table to hold the second one. Your application appears to work while writing to a table you did not know existed. It is a classic and genuinely confusing bug.

Also note the fourth bullet: the OneToMany side is entirely optional. A bidirectional relationship is more code to keep consistent, and if you never actually navigate from a category to its tasks, you gain nothing by declaring it.

And the panel at the bottom: this asymmetry is not a Hibernate rule. It is the database rule from the first half, showing through.

**Slide 43 - The persistence context**  `00:58:37`

The persistence context is the single concept that explains most of JPA's behaviour, and most of its surprises.

When you load an entity inside a transaction, the EntityManager keeps it in a first-level cache and remembers a snapshot of what it looked like when it was loaded. The entity is then described as managed.

Look at the code. We find a category and call setName. There is no save call, no update call, and none is needed. When the transaction commits, Hibernate walks its managed entities, compares each against its snapshot, notices the name differs, and issues the UPDATE itself. That is called dirty checking, and it is either elegant or alarming depending on your mood - it does mean that accidentally modifying a managed entity writes to the database.

The second panel is the identity guarantee: inside one transaction, finding the same id twice gives you the identical Java object, not two equal copies.

Then the three states, and the one that generates support tickets is detached. Once the transaction ends, your entities are detached; they are ordinary objects nobody is tracking. If you then touch a lazily loaded field - the category of a task, say - there is no open context to fetch it, and you get a LazyInitializationException. Seeing that exception in a web controller means you let entities escape the transaction. That is the next slide.

**Slide 44 - JPQL, native SQL and fetch types**  `01:00:20`

Two ways to query, and the setting that causes the most trouble in the whole framework.

JPQL looks like SQL but it is not: it queries your entity model. In that query, Task with a capital T is the Java class, and t dot category dot name navigates through the object reference. Hibernate translates it into real SQL with a join. Because it is tied to the model, you get compile-time-ish safety and portability across databases.

Native queries let you drop to real SQL when JPQL cannot express something - PostgreSQL-specific operators, window functions, common table expressions. That is a perfectly respectable thing to do, and a good ORM lets you do it without a fight.

Now the fetch types. LAZY means a related entity is not loaded until you touch it. EAGER means it is loaded immediately with its parent.

And here is the trap, in the orange panel. The JPA specification makes ManyToOne and OneToOne eager by default, while the collection associations are lazy. That is backwards from what you want. ManyToOne is the association you declare most often, and defaulting it to eager means every time you load a task, you also load its category, whether you need it or not - and if Category had eager associations of its own, those come too.

The discipline is: write fetch equals LAZY on every ManyToOne, and then fetch deliberately, per query. The next two slides show what happens when you do not.

### Section 8 - The N+1 problem, and operating the schema

**Slide 45 - The N+1 problem, and operating the schema**  `01:02:08`

This section covers the single most common performance bug in Java applications that use an ORM, and then the practical question of how you change a schema that is already in production.

**Slide 46 - The N+1 problem**  `01:02:23`

This is the one. If you remember a single practical thing from my half of the talk, make it this.

Look at the Java. Fetch all tasks, then loop over them and print each task's category name. There is nothing suspicious there. It reads like ordinary object navigation.

Now look at the SQL that actually runs. One query to fetch the tasks. Then, because category is a lazy association, a separate query the first time you touch the category of each task. Notice the third line: the same category fetched twice, because in this example the context has been cleared between iterations. One query for the list, plus N queries for the children. N plus one.

The reason it hides is in the first panel. Nothing in that loop looks like input or output. And in development, with twenty rows of seed data, twenty-one queries complete in a few milliseconds and you notice nothing. In production, with five thousand tasks, it is five thousand and one round trips.

Do the arithmetic at the bottom. On your laptop, with the database in the same process, a round trip might be under a millisecond, so even then it is five seconds. Against a managed database across a network at five milliseconds per call, it is twenty-five seconds for one page load.

The second panel is how you catch it: log the SQL, and better still, write a test that counts the statements and fails if the count jumps. That test will save you more time than any amount of code review.

**Slide 47 - Four ways to fix it**  `01:04:18`

Four fixes, in roughly the order you should reach for them.

JOIN FETCH is the explicit one. You write a JPQL query that says: fetch the tasks and, in the same statement, join and populate their categories. One query with one join, and the association is already loaded when the loop runs. It is per-query, which is exactly right - different screens need different data.

EntityGraph achieves the same thing declaratively. You annotate a Spring Data repository method with the attribute paths to fetch, and you do not have to write the query at all.

BatchSize is different in kind. Instead of eliminating the extra queries, it batches them: Hibernate collects up to fifty pending ids and fetches them with a single WHERE id IN clause. So N queries become N over fifty. This is the better answer when a join would multiply your result rows - fetching two separate collections with one join produces a cartesian product.

And the fourth is the one people forget. If a screen only needs the id, the title and the category name, do not load entities at all. Query a projection, a small DTO with exactly those three fields. No persistence context, no lazy loading, nothing to go wrong, and far less memory.

Finally the dark bar, which is the mistake I want to inoculate you against. Someone hits N plus one, changes the association to EAGER, and the symptom goes away on that screen. It has not been fixed - it has been made global. Now every query that touches a Task loads its Category, including the twenty screens that never needed it.

**Slide 48 - JDBC or an ORM**  `01:06:18`

So which should you use? The honest answer is on the bottom bar, but the table is worth going through because it tells you when each one hurts.

Boilerplate is the obvious win for the ORM: annotations replace hundreds of lines of column copying. SQL visibility is the obvious win for JDBC: the query is right in front of you, and with Hibernate you have to deliberately switch on logging to find out what ran.

For simple CRUD - load an entity by id, change a field, save it - the ORM is excellent, and that is genuinely the bulk of most applications. For complex reporting, with window functions and several levels of aggregation, the ORM fights you, and most teams end up writing a native query anyway, at which point the mapping layer is adding nothing.

Performance traps are asymmetric. JDBC has few, and they are visible, because you wrote the query. Hibernate has several, and they are invisible by construction, which is exactly why we spent two slides on N plus one.

And the learning curve is real. JDBC is a small API you can learn in an afternoon. Using Hibernate well requires understanding the persistence context, entity states, flush timing and fetch strategies - which is why "we use Hibernate" and "we understand Hibernate" are different claims.

In practice, mature systems use both: the ORM for entity work, plain SQL for reports and bulk operations. Treating them as rivals is the actual mistake.

**Slide 49 - Migrations: changing a schema that holds real data**  `01:08:08`

The last technical slide, and it is the one that separates a course project from production work.

Your schema is source code. It has to live in version control, be reviewed, and be applied in exactly the same order in every environment. Flyway and Liquibase are the two standard tools; Flyway is shown here. You write numbered SQL files, V1, V2, V3, and the tool keeps a table recording which versions have run, so each file executes exactly once in each database.

Two rules in the panels. First, never edit a migration that has already been applied. Flyway records a checksum, and changing the file breaks every environment that already ran it. If you got it wrong, write V4 that fixes it.

Second, and this is directed at everyone who has used Hibernate's automatic schema update: hbm2ddl auto update is a prototyping convenience, not a deployment strategy. It never drops a removed column, it cannot rename anything safely, and crucially nobody reviews the DDL because nobody wrote it.

The two bullets at the bottom are the practical ones. Adding a NOT NULL column to a populated table fails unless you supply a default, because the existing rows have nothing to put there. And renaming a column in a live system is not one statement: you add the new column, write to both, backfill the old data, move the readers across, and only then, in a later release, drop the old column. That pattern is called expand and contract, and it is how you change a schema without downtime.

**Slide 50 - The example applied: what we built**  `01:10:02`

To close the loop: everything in this presentation is grounded in something we actually built for the laboratory assignments, and the repository is linked in our README.

The schema is the one from slide eight: two tables, a nullable foreign key with ON DELETE SET NULL, and an index on the foreign key column for the reasons Mykyta gave in section four.

The joined read is interesting because it demonstrates his point about constraints being machine-readable metadata. PostgREST, which is what Supabase exposes, discovers the relationship by reading the foreign key from the catalogue and turns our request for the embedded category into a LEFT JOIN. We never wrote the join; the constraint made it possible.

The filters are applied by the database. Changing either dropdown in the interface sends a new request with the condition in the query string, and two conditions combine with AND, exactly as in the SQL on slide twenty-two.

The statistics are computed from live data, including the guard against dividing by zero that Mykyta showed as NULLIF.

Row Level Security is worth one sentence: with RLS enabled and no policy, the API answers two hundred with an empty list rather than an error, which is a confusing failure mode worth recognising.

And the last box is the bridge: the same schema, mapped with the annotations from section seven, is how this would look as a Java backend.

**Slide 51 - Summary**  `01:11:46`

Six sentences for the whole presentation.

Put the rules in the schema. Keys, NOT NULL and CHECK constraints are enforced for every client that will ever connect, including the ones written after you have left. Validation in the application protects only the code paths that remember to call it.

Know which join you wrote. An inner join drops unmatched rows without a word, and the resulting report looks plausible.

Index the foreign key, because PostgreSQL will not, and because deleting a parent without that index scans the entire child table while holding locks.

Measure instead of guessing. EXPLAIN ANALYZE gives you the real plan and the real timings, and comparing estimated rows with actual rows tells you whether the planner is working from good information.

Bind your parameters, every time. The separation of statement from value is what makes SQL injection impossible rather than merely unlikely.

And know what SQL your ORM is running. Make your associations lazy, fetch what you need per query, and count queries in a test. The N plus one problem is completely invisible on a developer's machine and catastrophic on a real one.

Thank you. References are on the next slide, and the repository link is in the README.

**Slide 52 - References**  `01:13:16`

These are the sources we used, and all of them are official documentation rather than blog posts, with three exceptions listed at the bottom.

On the PostgreSQL side, the official documentation is genuinely excellent and is the place to go first; the chapters on EXPLAIN, transaction isolation and indexes are the ones that correspond to sections four and five of this talk.

On the Java side, the Jakarta Persistence specification is the authoritative statement of what the annotations mean, including the default fetch types we warned about, and the Hibernate user guide covers how it actually implements them.

The three extra items are Codd's original nineteen seventy paper, which is short and still readable and is where the relational model comes from; the OWASP Top Ten entry on injection, which is the standard reference for the attack on slide thirty-seven; and Vlad Mihalcea's book, which is the best single treatment of the fetching and N plus one material in section eight.

All of these links are repeated in the README of our repository so you do not have to copy them from the screen.

**Slide 53 - Thank you**  `01:14:38`

That is the end of our presentation. To repeat the attribution for the record: the first half, covering relational foundations, schema design, SQL querying, indexes and query plans, and transactions, was prepared and presented by Mykyta Shepelenko, student number 73200. The second half, covering JDBC, JPA and Hibernate, the persistence context, the N plus one problem and schema migrations, was prepared and presented by Emil Shamilov, student number 73549.

The repository contains these slides as an editable PowerPoint file with all of these speaker notes, a PDF copy, the SQL schema used throughout, and links to every source. Thank you for watching.

---

Total narration: 10178 words, about 01:15:24 at 135 words per minute. The basic track requires a minimum of 40 minutes per team.
