# Personal Log — Sabina Merkaj

**Role:** Database Design — PostgreSQL schema design, entity relationships, constraints, and indexing · ORM Models — SQLAlchemy model definitions mapping to all database tables · Data Seeding — realistic test data generation including anomalous orders for the ML pipeline

---

## Week 4 — 2025-04-28

This week I performed a final clean-environment migration test to confirm that running `seed_db.py` from scratch on a fresh database produces no errors and leaves the database in the correct state. This was important because the seed script had gone through several fixes across the previous weeks and I wanted to make sure all the changes were consistent. I confirmed that all six tables are created correctly, that the `delay_risk` ENUM is defined before the ORDER table references it, and that all seven ANOM-prefixed anomalous orders are inserted with valid product and supplier references. I also added a brief docstring to each SQLAlchemy model explaining its purpose and its relationships, which was useful for the final documentation. During the presentation rehearsal I explained the database schema and walked through how the ERD crow's foot relationships map to the actual foreign key constraints in the SQL.

**Tech explored:** PostgreSQL clean-environment testing, SQLAlchemy model documentation, migration validation, ENUM type ordering in SQL

---

## Week 3 — 2025-04-21

This week I completed the seed script fixes that had been identified in Week 2. The main issues were: `DemandRecord` was missing the `date` and `revenue` fields, the `status` field on `Order` was using raw strings instead of the `DelayRisk` enum, and some products were missing a `supplier_id`. I corrected all of these and verified the seed runs cleanly. I also added the seven ANOM-prefixed anomalous orders (`AC-2025-ANOM-001` through `AC-2025-ANOM-007`) with realistic but intentionally unusual values — very high quantities, low revenue, or unusual category combinations — so the anomaly detection pipeline would have meaningful test cases to work with. I coordinated with Alesia Gjeta to make sure the order IDs she expected in `inference.py` matched exactly what the seed data produced.

**Tech explored:** SQLAlchemy enum handling, PostgreSQL ENUM types, test data design for ML pipelines, cross-module coordination

---

## Week 2 — 2025-04-14

This week I designed and implemented the full PostgreSQL schema and the corresponding SQLAlchemy models. The six entities are: `Supplier`, `Product`, `Order`, `AnomalyLog`, `DemandRecord`, and `User`. I defined the `delay_risk` custom ENUM type and used it on the `Order.status` column. I also set up the foreign key relationships — `Product` references `Supplier` with `ON DELETE SET NULL`, `Order` references `Product` with `ON DELETE RESTRICT`, and `AnomalyLog` references `Order` with `ON DELETE CASCADE` and a `UNIQUE` constraint to enforce the zero-or-one relationship. I also set up `database.py` with the SQLAlchemy engine and session factory, which Natali then used to wire up the FastAPI dependency for database sessions. During the meeting I raised the issues I had found in the initial `seed_db.py` — missing fields and incorrect enum usage — which we agreed to fix in Week 3.

**Tech explored:** SQLAlchemy ORM, PostgreSQL custom ENUM types, foreign key constraints and ON DELETE rules, database session management

---

## Week 1 — 2025-04-07

This week I was assigned responsibility for the database layer and SQLAlchemy models. I spent the week planning the schema based on the system requirements we discussed as a team: which entities we needed, how they related to each other, and what constraints would be necessary to maintain data integrity. I sketched out an initial ERD on paper and identified the key design decisions — particularly whether `DemandRecord` should be linked to `Product` via a foreign key (we decided not to, since ARIMA models aggregate by category rather than by individual product) and how to handle the anomaly log relationship (zero-or-one, enforced via a `UNIQUE` constraint). I also set up my local PostgreSQL instance and verified that the connection worked from Python using SQLAlchemy.

**Tech explored:** ERD design, relational database modelling, SQLAlchemy setup, PostgreSQL local configuration

---

## Research Log 4 — Database Schema Design and Data Integrity

**Date:** 28.04.2025

**What I built:** A complete PostgreSQL schema with six tables, a custom ENUM type, foreign key constraints with appropriate ON DELETE rules, indexed FK columns, and a seed script that populates the database with realistic test data including seven anomalous orders for the ML pipeline.

**What worked:** Using `ON DELETE CASCADE` on `AnomalyLog` meant that deleting a test order automatically cleaned up its anomaly record, which made resetting the database during development much simpler. The `UNIQUE` constraint on `AnomalyLog.order_id` enforced the 0..1 relationship at the database level without any application logic.

**What didn't:** The initial `seed_db.py` had several issues — missing required fields on `DemandRecord`, raw strings instead of the `DelayRisk` enum on `Order.status`, and products without `supplier_id`. These caused validation errors that took time to debug across the ORM and schema layers.

**Key finding:** Seed data is as important as the schema itself. If the seed script does not respect all model constraints exactly, it gives a false picture of how the system behaves and can mask bugs in the ORM models that only appear with real, constraint-compliant data.

**Code:** `feature/database` branch — `backend/` folder — `models.py`, `database.py`, `seed_db.py`
