# PostgreSQL, SQL and Persistence in Java

Technical presentation for **Team Project – IT**, Vistula University (AFiB Vistula), Warsaw.
Faculty of Computer Engineering, Graphic Design and Architecture. Lecture group 1 – CII5SE008-PDW.

**Assigned topic:** A05 – PostgreSQL, SQL and Persistence in Java
**Track:** Basic (minimum 40 minutes per team)

---

## Authors and contributions

| Student | ID | GitHub | Contribution |
|---|---|---|---|
| **Mykyta Shepelenko** | **73200** | [@vistula-team-project-73200](https://github.com/vistula-team-project-73200) | Part one, slides 1–32: relational foundations and PostgreSQL, schema design (primary keys, foreign keys, referential actions, normalisation, constraints), querying with SQL (joins, aggregates, `GROUP BY` / `HAVING`), indexes and query plans, transactions and ACID. Deck structure, visual design and `doc/schema.sql`. |
| **Emil Shamilov** | **73549** | [@vistula-team-project-73549](https://github.com/vistula-team-project-73549) | Part two, slides 33–53: the object-relational impedance mismatch, JDBC, `PreparedStatement` and SQL injection, connection pooling, JPA / Hibernate / Spring Data, entity and relationship mapping, the persistence context, fetch strategies, the N+1 problem and its fixes, JDBC-versus-ORM trade-offs, schema migrations, summary and references. |

Topic A05 was allocated to student 73200; topic A22 was allocated to student 73549. In agreement
between both team members, and as the allocation document permits, the team presents A05 as one
coherent presentation. Both members' student IDs appear on the title slide, in the recording and
in this README.

The split is also recorded in the deck itself: slide 32 closes part one and hands over, slide 33
opens part two, and the closing slide restates who presented which sections.

---

## Links

| | |
|---|---|
| **GitHub repository** | https://github.com/vistula-team-project-73549/presentation-postgresql-sql-persistence-java |
| **YouTube recording** | https://youtu.be/z0weq9pv2IM |
| **PowerPoint (editable, with speaker notes)** | [presentation.pptx](presentation.pptx) |
| **PDF copy of the slides** | [presentation.pdf](presentation.pdf) |
| **Speaker notes as text** | [doc/speaker-notes.md](doc/speaker-notes.md) |
| **Worked SQL example** | [doc/schema.sql](doc/schema.sql) |

> The same three links — repository, YouTube recording and `.pptx` — are submitted individually
> in Platon by each team member, and each member publishes a complete copy of this repository
> under their own course GitHub account.

---

## Learning objectives

After watching the presentation, a viewer should be able to:

1. **Design a relational schema** — choose tables, data types, keys and constraints, and justify
   each choice rather than copying a template.
2. **Explain primary and foreign keys** — what each one guarantees, why a surrogate key is usually
   preferred to a natural key, and what a foreign key prevents that application code cannot.
3. **Choose a referential action** — `ON DELETE RESTRICT`, `CASCADE` or `SET NULL`, and say what
   each one costs.
4. **Write SQL across a one-to-many relationship** — joins, aggregates, `GROUP BY`, and the
   difference between `WHERE` and `HAVING`.
5. **Reason about query performance with evidence** — what a B-tree index does, why a foreign key
   needs one, and how to read `EXPLAIN ANALYZE` instead of guessing.
6. **Use transactions correctly** — what ACID guarantees, what `ROLLBACK` undoes, and why
   autocommit makes an unbatched loop of inserts slow.
7. **Connect Java to PostgreSQL** — what JDBC provides, what JPA and Hibernate add on top, and
   what each layer costs in visibility.
8. **Avoid the common traps** — SQL injection, eager fetching, the N+1 problem, detached entities
   and unversioned schema changes.

---

## Contents and timestamps

Two parts, eight sections. The timestamps below are derived from the speaker notes at a steady
135 words per minute and are accurate to within roughly a minute; they will be adjusted to the
final recording.

### Part one — Mykyta Shepelenko, 73200

| Time | Section |
|---|---|
| 00:00:00 | Introduction, team and topic |
| 00:01:21 | Learning objectives |
| 00:02:40 | Contents and the worked example |
| 00:03:52 | **1 – Relational foundations and PostgreSQL** — why relational, what PostgreSQL adds, where the database sits in a stack |
| 00:10:19 | **2 – Designing the schema** — data types, primary keys, foreign keys, `ON DELETE`, one-to-many, normalisation, `CHECK` and `UNIQUE` |
| 00:22:30 | **3 – Querying with SQL** — the shape of a `SELECT`, the four joins, `INNER` versus `LEFT` on real rows, aggregates, `WHERE` versus `HAVING` |
| 00:30:46 | **4 – Indexes and query plans** — how a B-tree index works, indexing the foreign key, reading `EXPLAIN ANALYZE`, when an index costs more than it saves |
| 00:38:01 | **5 – Transactions and ACID** — the four guarantees, `COMMIT` and `ROLLBACK`, isolation levels and the anomalies they prevent |
| 00:43:36 | Part one recap and handover |

### Part two — Emil Shamilov, 73549

| Time | Section |
|---|---|
| 00:44:52 | **6 – Persistence in Java: JDBC** — the impedance mismatch, the JDBC stack, JDBC in code, `PreparedStatement` and SQL injection, transactions and connection pooling |
| 00:53:53 | **7 – JPA, Hibernate and the persistence context** — specification versus implementation, entity mapping, relationship mapping, dirty checking and entity states, JPQL and fetch types |
| 01:02:08 | **8 – The N+1 problem and operating the schema** — N+1 demonstrated, four ways to fix it, JDBC versus ORM, migrations with Flyway, the worked example applied |
| 01:11:46 | Summary |
| 01:13:16 | References |
| 01:14:38 | Closing |

**Total:** approximately 1 hour 15 minutes — the basic track requires a minimum of 40 minutes.

---

## The worked example

Rather than a different toy example per concept, one schema runs through the whole presentation:
a task manager with **categories** and **tasks**, joined by a genuine one-to-many relationship.

```
categories                        tasks
----------                        -----
id    bigint  PK   <------------  category_id  bigint  FK  (nullable)
name  text    NOT NULL            id           bigint  PK
                                  title        text    NOT NULL
                                  description  text
                                  completed    boolean NOT NULL DEFAULT false
```

Design decisions defended in the presentation:

- `category_id` is **nullable**, so a task can exist before a category has been chosen.
- `ON DELETE SET NULL`, so deleting a category keeps its tasks and clears their label —
  losing a label is less damaging than losing a task.
- An explicit **index on `tasks(category_id)`**. PostgreSQL indexes a primary key automatically
  but never a foreign key, and both the category filter and `ON DELETE SET NULL` scan that column.
- A **surrogate** primary key, so renaming a category never touches the rows referencing it.

A working application built on this schema — a task manager using PostgreSQL through Supabase
and its generated REST API — is discussed on slide 50 and lives in a separate repository:
<https://github.com/vistula-team-project-73200/vistula-task-manager-extended>.
A working application is not required for the basic track; it is referenced because the
presentation uses it as its source of concrete examples.

---

## Running the SQL examples

No application is required for the basic track, but every SQL statement shown in the deck is
collected in [`doc/schema.sql`](doc/schema.sql) and runs unmodified on **PostgreSQL 13 or later**:

```bash
createdb taskdemo
psql -d taskdemo -f doc/schema.sql
```

The file creates both tables with their keys and index, inserts the demonstration rows used on
the slides, and then runs, in order: the `INNER` versus `LEFT JOIN` comparison from slide 20, the
statistics query from slide 21, the `WHERE` versus `HAVING` query from slide 22, an
`EXPLAIN ANALYZE` from slide 26, and the rolled-back transaction from slide 30.

Two statements are commented out on purpose: the bulk `generate_series` insert that makes the
`EXPLAIN ANALYZE` interesting (on eight rows PostgreSQL correctly chooses a sequential scan
whatever you do), and the foreign-key violation from slide 12, which is expected to fail.

The file was checked against the PostgreSQL grammar with
[pglast](https://github.com/lelit/pglast) (libpg_query); it parses as 17 statements.

---

## Repository contents

```
presentation-postgresql-sql-persistence-java/
├── README.md                 this file
├── presentation.pptx         53 slides, editable, full speaker notes on every slide
├── presentation.pdf          the same 53 slides as PDF, for reading without PowerPoint
└── doc/
    ├── speaker-notes.md      the same narration as text, with timestamps
    └── schema.sql            every SQL example from the deck, runnable
```

The `.pptx` is the editable source and carries the speaker notes; the `.pdf` is a copy of the
slides only, for anyone who would rather not open PowerPoint.

---

## References

### PostgreSQL and SQL

- PostgreSQL 17 Documentation — <https://www.postgresql.org/docs/17/>
- Using EXPLAIN — <https://www.postgresql.org/docs/17/using-explain.html>
- Transaction Isolation — <https://www.postgresql.org/docs/17/transaction-iso.html>
- Indexes — <https://www.postgresql.org/docs/17/indexes.html>
- Constraints — <https://www.postgresql.org/docs/17/ddl-constraints.html>
- Supabase: Database and Row Level Security — <https://supabase.com/docs/guides/database/overview>
- PostgREST: Resource Embedding — <https://postgrest.org/en/stable/references/api/resource_embedding.html>

### Java persistence

- Jakarta Persistence 3.2 Specification — <https://jakarta.ee/specifications/persistence/>
- Hibernate ORM 6 User Guide — <https://hibernate.org/orm/documentation/>
- PostgreSQL JDBC Driver Documentation — <https://jdbc.postgresql.org/documentation/>
- Spring Data JPA Reference — <https://docs.spring.io/spring-data/jpa/reference/>
- HikariCP — <https://github.com/brettwooldridge/HikariCP>
- Flyway Documentation — <https://documentation.red-gate.com/flyway>

### Further reading

- E. F. Codd, *A Relational Model of Data for Large Shared Data Banks*, Communications of the ACM
  13(6), 1970 — <https://dl.acm.org/doi/10.1145/362384.362685>
- OWASP Top 10, A03:2021 – Injection — <https://owasp.org/Top10/A03_2021-Injection/>
- Vlad Mihalcea, *High-Performance Java Persistence* — fetching strategies and the N+1 problem

### Course documents

- Assessment Requirements — <https://vistula.devlabs.pl/grading/?doc=student-assessment-requirements>
- Presentation Topics — <https://vistula.devlabs.pl/grading/?doc=presentation-topics>
- Presentation Repository Guide — <https://vistula.devlabs.pl/grading/?doc=presentation-repository-guide>
- Presentation Topic Allocation — <https://vistula.devlabs.pl/grading/?doc=presentation-topic-allocation>
