# DB Track Plan — Databases from Zero, for AI Engineering

> **This file is the source of truth for the order, weeks, tiers and checkpoints of the database track.**
> The six `db-v0*` volumes hold the lessons. The main roadmap's `EXECUTION_PLAN.md` gives the DB track 1 hour a day, weeks 1–29.
> Do not redesign this plan. If you fall behind, push dates (see section 8).

Last updated: 2026-12-08

---

## 1. How to Study

- **Time:** 1 hour a day, 6 days a week, weeks 1–29 (7 Dec 2026 – 27 Jun 2027).
- **Inside each hour:** about 40 minutes on the week's chapters (with the AI tutor), then **15–20 minutes of SQL practice** (section 6). Commit your SQL files and notes to `learning-lab/db/` every day.
- **Tutor:** open each block with `TUTOR_PROMPT.md` from the main roadmap, then paste the chapters listed for that block. The tutor never writes your SQL or code.
- **You are a complete beginner.** Nothing here assumes you already know databases. The order is: concept, then hands-on, then exercise, then checkpoint.
- **Python:** basic Python from your DSA hour is enough for the Python labs. Each one says what to install.

### Study tiers

Every chapter in the six volumes now has a `Tier:` line.

| Tier | What you do |
| --- | --- |
| `CORE` | Study fully and do every exercise and lab. |
| `SKIM` | Short explanation from the tutor, then a one-paragraph summary in your own words. No labs. |
| `LATER` | Skip it now. Its `Tier:` line says exactly when you study it (section 7). |

---

## 2. Setup (Week 1)

### PostgreSQL 18

Use **PostgreSQL 18** for the whole track. It is supported until November 2030, and every tool in this plan supports it. PostgreSQL 19 came out on 19 Nov 2026; you can upgrade later, and nothing you learn changes.

Install it from the official PostgreSQL apt repository, as described in **DB V02 §2.1**. Then check:

```bash
pg_lsclusters        # one cluster, version 18, port 5432, status online
psql --version       # psql (PostgreSQL) 18.x
```

### Redis (week 14)

```bash
sudo apt install -y redis-server
redis-cli ping       # PONG
```

Ubuntu's Redis version is fine for learning: the commands you'll use are the same in every current version.

### pgvector (week 24)

```bash
sudo apt install -y postgresql-18-pgvector
```

DB V06 §4.5 covers it in detail.

### Ports: why the main roadmap's containers use different ones

Your PostgreSQL and Redis run directly on your laptop on the standard ports. The main roadmap's Docker labs (V08 Docker Lite onward) run their own PostgreSQL and Redis containers **on different host ports**, so both can run at the same time.

| What | Host port | Used by |
| --- | --- | --- |
| PostgreSQL 18, installed on your laptop | 5432 | This DB track |
| Redis, installed on your laptop | 6379 | This DB track |
| PostgreSQL container (`pgvector/pgvector:pg18`) | 5433 | Main roadmap V08 onward |
| Redis container (`redis:8-alpine`) | 6380 | Main roadmap V08 onward |

Inside Docker Compose, containers still talk to each other on 5432 and 6379 using service names. The different numbers apply only when you connect **from your laptop**.

---

## 3. Week-by-Week Plan

DB V01 (concepts) and DB V02 (PostgreSQL hands-on) are **paired**: each V01 concept is followed straight away by the V02 chapters that practise it. You install PostgreSQL in week 1 and write SQL from the first week.

| Weeks (start) | Chapters | Exit condition | Needed by (main roadmap) |
| --- | --- | --- | --- |
| 1–2 (7 Dec) | V01 Ch 01–03 + V02 Ch 01–05 | PostgreSQL 18 installed; you can connect with `psql`, create a database and a schema, and explain what a DBMS is | — |
| 3–4 (21 Dec) | V01 Ch 04–07 + V02 Ch 06–09 (including §9.5 upserts and §9.6 bulk loading) | You create tables with correct types and constraints, insert data, upsert, and load a CSV | — |
| 5–6 (4 Jan) | V01 Ch 08–11 + V02 Ch 10–13 | You can draw an ER diagram, normalize it to 3NF, and query, filter, sort, update and delete safely | — |
| 7–8 (18 Jan) | V01 Ch 12–15 + V02 Ch 14–19 | Aggregates, GROUP BY, joins, subqueries, dates and transactions; you can explain ACID and what an index does | — |
| 9–10 (1 Feb) | V01 Ch 16–20 + V02 Ch 20–24 (including the §23.5–23.6 Python lab) | Roles and permissions set up; your Python script queries PostgreSQL with parameters and a transaction | V08 Ch 14 (about week 17) |
| 11–12 (15 Feb) | V01 Ch 21–22 + V02 Ch 25–26 (both mini-projects and both final reviews). Skip the daily practice these two weeks if you need the time | Both mini-projects done; both final reviews answered | — |
| 13 (1 Mar) | **DB-CP1** (section 4) + catch-up | DB-CP1 passed | — |
| 14 (8 Mar) | V05 Ch 01–04, 08–09 (NoSQL and document modelling; reading and modelling exercises, no MongoDB install). Install Redis | You can explain when a document model fits better than tables | — |
| 15–16 (15 Mar) | V05 Ch 16–22 (Redis) + **Redis lab** (section 5). V05 Ch 28: answer only the NoSQL Fundamentals, MongoDB Modeling, Redis, Caching and Redis Applications sections | Redis lab works | V08 §16.7 background jobs (about week 18) |
| 17–22 (29 Mar) | V03 Ch 01–27 (including §11.7 AI analytics and §14.5–14.6 text search) | **DB-CP2** passed at the end of week 22 | Checkpoint 4, Ship It, V10 |
| 23 (10 May) | V04 essentials: Ch 02, 07, 08, 09, 15. V05 Ch 23–25 (SKIM) + V05 Ch 28 Polyglot Persistence and Database Selection sections | You can explain MVCC, isolation levels, locks and connection pooling in your own words | V10.5 System Design |
| 24 (17 May) | V06 Ch 01–05 and Ch 06 §6.1–6.5 (install pgvector §4.5; labs §4.7 and §5.6) | Vectors stored and searched from Python | V10 Ch 04 (week 26) |
| 25 (24 May) | V06 §6.6–6.9 (indexes, recall lab) + Ch 07 (filtering, hybrid search, lab) | Recall vs speed table; hybrid query working | V10 Ch 12–13 |
| 26 (31 May) | V06 Ch 08 (row-level security lab) + Ch 09 (schemas, idempotent ingestion lab) | Isolation proven; ingestion runs twice without duplicates | V10 Ch 22 |
| 27 (7 Jun) | V06 Ch 10–13 (Ch 11 SKIM) | Agent-state and AI operations tables created | V11 |
| 28 (14 Jun) | V06 Ch 16, Ch 25 + start Ch 27 project | Tests for isolation, ingestion and deletion written | — |
| 29 (21 Jun) | Finish Ch 27 REQUIRED phases (§27.10) + **DB-CP3**. If time is left: V06 Ch 29 Parts 1, 2, 3, 5, 6 | DB-CP3 passed | V10 project, flagship |

From week 30 the database hour goes to the main roadmap (4 hours a day). You keep SQL fresh through the DSA hour (section 6).

---

## 4. Build-Alone Checkpoints

No AI. Official PostgreSQL docs and your own notes are allowed. Fail one: redo the chapters behind the failed part, then retry a week later with a fresh task.

### DB-CP1 — Design and Build (week 13, 3 hours)

The tutor gives you a short description of a small business system you haven't modelled before (for example, a clinic's appointments, or a library's loans).

1. Draw the ER diagram and normalize it to 3NF.
2. Write the `CREATE TABLE` statements with primary keys, foreign keys, `NOT NULL`, `UNIQUE` and `CHECK` constraints.
3. Insert realistic sample data (at least 20 rows in the main table).
4. Write 10 queries the business would ask: joins, `GROUP BY` with `HAVING`, a subquery, sorting and limits.
5. Write one transaction that must succeed or fail as a whole, and show both outcomes.
6. Run one parameterized query from Python with psycopg.

**Pass:** constraints reject bad data (show three rejected inserts), all queries return correct results, and you can explain each normalization decision.

### DB-CP2 — SQL Under Time Pressure (end of week 22, 2 hours)

The tutor gives you a schema with data and 8 problems in the style of SQL interviews, covering: top-N per group, running totals, an anti-join ("customers with no orders"), a CTE, date bucketing by week, a full-text search query, p95 latency per day with `percentile_cont`, and one problem with a tricky `NULL`. Then one slow query to diagnose with `EXPLAIN ANALYZE` and fix with an index.

**Pass:** at least 7 of 8 correct within 90 minutes, and the slow query is measurably faster with an explanation of why.

### DB-CP3 — AI Database from Scratch (week 29, 4 hours)

From an empty database:

1. `documents` and `chunks` tables with tenant id, content hash and embedding-model name (DB V06 §9.5).
2. Idempotent ingestion: running it twice creates no duplicates (DB V06 §9.6).
3. An HNSW index (cosine) and a filtered vector search that still returns enough rows (DB V06 §6.6, §7.5).
4. A hybrid search query with reciprocal rank fusion (DB V06 §7.6).
5. Row-level security with a test proving tenant 1 can't see tenant 2's rows (DB V06 §8.6).
6. An `llm_calls` table with queries for p95 latency per day and cost per tenant (DB V03 §11.7).
7. A procedure that deletes one tenant's data everywhere in the database (DB V06 §25.7).

**Pass:** all seven work, the isolation test passes, and you can explain every index and policy you created.

---

## 5. Redis Lab (end of week 16)

In Python with `redis-py` (`pip install redis`), against your local Redis:

1. **Cache-aside:** wrap a deliberately slow function; cache results for 60 seconds; print hit/miss and timing.
2. **Rate limiter:** at most 5 requests per minute per user, using `INCR` and `EXPIRE`; show the 6th request being rejected.
3. **Job queue:** a producer pushes jobs with `LPUSH`; a worker takes them with `BRPOP`; stop the worker, add jobs, restart it, and show nothing was lost.
4. Write one paragraph per part: what happens if Redis restarts?

---

## 6. SQL Practice Ladder (15–20 minutes a day)

| Weeks | Practice |
| --- | --- |
| 1–12 | Beginner exercises on a free interactive SQL tutorial site (for example SQLBolt) and PostgreSQL-specific exercises (for example PostgreSQL Exercises at pgexercises.com). Follow the order of what you've learned |
| 13–22 | Interview-style problems (for example LeetCode's "SQL 50" or DataLemur), easy first, then medium |
| 23–29 | One interview-style problem a day, mixed difficulty |
| 30+ | Two of your six weekly DSA sessions are SQL interview problems |

Log each problem in `learning-lab/db/practice.md` with the pattern it used (join, window function, anti-join, etc.) and your mistake, if any.

---

## 7. LATER: Where the Deferred Chapters Go

Nothing is deleted. These chapters are scheduled for after the flagship MVP, alongside the main-roadmap volume that needs them.

| Chapters | When |
| --- | --- |
| DB V05 Ch 05–07, 10–15, 26–27, and the rest of Ch 28 (MongoDB hands-on, polyglot project); DB V06 Ch 11 hands-on and Ch 29 Part 4 | After you're hired. Earlier, only for a topic your MERN job needs that week |
| DB V04 Ch 01, 03–06, 10–14, 16–29 (PostgreSQL internals and production) | After you're hired, alongside main V20 (SRE) |
| DB V06 Ch 14, 15, 17 (migrations at scale, database CI/CD) | With main V13 CI/CD |
| DB V06 Ch 18 (Dockerized databases) | Review during main V12 (Docker Lite and Ship It already taught it) |
| DB V06 Ch 19 (managed cloud databases) | With main V14 AWS |
| DB V06 Ch 20, 22 (security and secrets, backup and recovery) | With main V17 DevSecOps |
| DB V06 Ch 21 (database observability) | With main V18 Observability |
| DB V06 Ch 23 (infrastructure as code) | With main V15 Terraform |
| DB V06 Ch 24 (databases in Kubernetes) | With main V16 Kubernetes |
| DB V06 Ch 26 (database cost engineering) | With main V19 LLMOps |
| DB V06 Ch 28 (database DevOps failure drills), Ch 29 Parts 7, 8 | With main V20 SRE |
| DB V06 Ch 27 Phases 12–16 | Phases 12–15 are STRETCH in week 29; Phase 16 with main V18 |
| DB V06 Ch 29 Parts 1, 2, 3, 5, 6, if week 29 had no time for them | After you're hired, before the other LATER chapters |

---

## 8. When You Fall Behind

1. Missed days: minimum day is 30 minutes (chapters only, skip practice). Never two zero days in a row.
2. Missed a week: push every later DB date back a week. The main roadmap keeps its dates; if the DB track runs past week 29, keep the DB hour until it finishes, and start the main roadmap's 4th hour one week later for each week the DB track overran. V10.5 then takes longer, so push the later main-roadmap dates by the same number of weeks.
3. Never skip a checkpoint. Never skip V01–V03, or the V06 chapters marked CORE.
