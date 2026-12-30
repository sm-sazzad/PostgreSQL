<div align="center">

<img src="./favicon.svg" alt="PostgreSQL Bangla Guide Logo" width="76" height="76" />

# PostgreSQL — Beginner to Advanced Practice Guide (বাংলা)

**একদম শূন্য থেকে শুরু করে Real-World Database Management পর্যন্ত — সহজ বাংলায় ব্যাখ্যা, unified Practice Database, ভিজ্যুয়াল ডায়াগ্রাম এবং ১০০+ হাতে-কলমে Task & Solution।**

[![Live Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-0d7a67?style=for-the-badge&logo=githubpages&logoColor=white)](https://sm-sazzad.github.io/PostgreSQL)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-14%2B-1e4e8c?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Language](https://img.shields.io/badge/Language-Bangla%20%2B%20SQL-0d7a67?style=for-the-badge)](./index.html)
[![HTML5](https://img.shields.io/badge/HTML5-Zero%20Build-e34f26?style=for-the-badge&logo=html5&logoColor=white)](./index.html)
[![CSS3](https://img.shields.io/badge/CSS3-Light%20%26%20Dark%20UI-1572b6?style=for-the-badge&logo=css3&logoColor=white)](./index.html)

**[🌐 Open Live Guide → PostgreSQL](https://sm-sazzad.github.io/PostgreSQL)**

</div>

---

## ✨ Overview

**PostgreSQL — Complete Beginner to Advanced Practice Guide** is a single-file, zero-dependency, offline-ready interactive learning guide written in simple, easy-to-follow **Bangla** with real **PostgreSQL 14+** SQL examples.

Instead of switching between disconnected snippets, every chapter shares **one unified Practice Database (`practice_db.sql`)** so beginners can copy, run, break, and master every query step by step — from `SELECT *` to **Recursive CTEs, Window Functions, JSONB, Triggers, Indexes, Transactions, and DB Operations**.

---

## 🚀 Key Features

- **34 Structured Chapters** across 4 progressive levels (`Beginner`, `Intermediate`, `Advanced`, `DB Ops`)
- **101 Hands-On Practice Tasks** with collapsible solutions, Bangla explanations, and expected output tables
- **149 Syntax-Highlighted Code Blocks** with one-click copy (`file://` fallback included)
- **Unified `practice_db.sql`** — one-click download or copy to set up all 9 tables & sample data at once
- **6 Inline Visual SVG Diagrams** — DB structure, `WHERE` vs `HAVING` pipeline, ER relationships, 5 SQL `JOIN` Venn diagrams, `GROUP BY` vs Window Function, and Trigger lifecycle
- **Interactive Learning UX**
  - **Dark Mode Default** with a custom **animated Day / Night toggle** (sun, cratered moon, clouds, birds, twinkling stars)
  - **Living Day / Night Hero Sky** that transitions smoothly between sunlit clouds/birds and starry midnight sky
  - **Persistent Progress Tracker** (135 checkboxes saved in `localStorage`)
  - **Live Keyword Search** (`/` shortcut) + **Level Filter Pills**
  - **Mobile Slide-Out Sidebar Drawer** with backdrop, scroll lock, `Esc` support, and live `%` badge
  - **Reading Comfort Controls** — `A-` / `A+` root font size (`13px–20px`), top reading progress bar, and **Prev / Next** chapter navigation
  - **Editorial Swiss-Bento Author Footer** with cursor spotlight, orbital animations, live Dhaka clock, and self-drawing SVG signature
  - **Print / PDF-Ready** stylesheet (`@media print`)

---

## 🗺️ Curriculum Roadmap

| Level                | Chapters | Topics Covered                                                                                                                                                                                                                                                                                                                                               |
| :------------------- | :------: | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 🟢 **Beginner**      |  1 – 10  | SQL/PostgreSQL basics, `psql` CLI, `practice_db.sql` setup, Data Types & Constraints (`IDENTITY` vs `SERIAL`), `INSERT` & `UPSERT`, `SELECT`/`WHERE`, `AND/OR` precedence & `NULL` rules, `DISTINCT`/`ORDER BY`/`LIMIT`/`OFFSET`/`DISTINCT ON`, `LIKE`/`ILIKE`/`ESCAPE`, safe `UPDATE`/`DELETE` workflow                                                     |
| 🔵 **Intermediate**  | 11 – 19  | 14 String functions, Date/Time & Type Casting (`::`), Aggregates/`GROUP BY`/`HAVING`/`FILTER`, `CASE`/`COALESCE`/`NULLIF`, Table Relationships & Foreign Keys, All `JOIN` types (`INNER`, `LEFT`, `RIGHT`, `FULL OUTER`, `CROSS`, `SELF`), Subqueries & `EXISTS`/`NOT EXISTS`, Set Operations (`UNION`/`INTERSECT`/`EXCEPT`), 11 `ALTER TABLE` commands      |
| 🟣 **Advanced**      | 20 – 27  | `VIEW` & `MATERIALIZED VIEW`, `ROLLUP`/`CUBE`/`GROUPING SETS`/`GROUPING()`, Multi-step & Recursive `CTE`, Window Functions (`ROW_NUMBER`, `RANK`, `DENSE_RANK`, running totals, `LAG`/`LEAD`, frame clauses), `JSON`/`JSONB`, SQL & `PL/pgSQL` Functions, Stored Procedures (`CALL`), Triggers & JSONB `audit_log`                                           |
| 🟠 **DB Ops & Labs** | 28 – 34  | Transactions/ACID/`SAVEPOINT`, Indexes (B-Tree, Composite, Partial, GIN, Expression) & `EXPLAIN ANALYZE`, Roles/Permissions (`DCL`) & SQL Injection safety, Backup/Restore (`pg_dump`, `pg_restore`, `\copy`), 10 Common PostgreSQL Errors & Fixes, **3 Mega Practice Labs** (Orders Dashboard, HR Payroll, Inventory/Payments), Quick Reference Cheat Sheet |

---

## 🗄️ Unified Practice Database (`practice_db.sql`)

| Table                                  |   Rows    | Purpose                                                                                                    |
| :------------------------------------- | :-------: | :--------------------------------------------------------------------------------------------------------- |
| `customers`                            |     6     | Includes `NULL` city/phone, duplicate city, and 2 customers with 0 orders (`LEFT JOIN` / `NOT EXISTS`)     |
| `employees`                            |     8     | Self-referencing `manager_id` (Self Join & Recursive CTE) + IT `52000` salary tie (`RANK` vs `DENSE_RANK`) |
| `products`                             |     6     | Unique `sku` (`UPSERT`) + `jsonb metadata` column (tags, brand, specs)                                     |
| `orders`                               |     8     | Mixed `Delivered`, `Pending`, and `Cancelled` statuses                                                     |
| `payments`                             |     6     | `timestamptz` records including partial installments for order `#4`                                        |
| `students` / `courses` / `enrollments` | 3 / 3 / 4 | Many-to-Many bridge table with composite primary key                                                       |
| `audit_log`                            |     0     | Ready for the `INSERT / UPDATE / DELETE` JSONB audit trigger                                               |

---

## ⚡ Quick Start

### 1. Open the Guide

No installation, bundler, or server required — simply open **`index.html`** in any modern browser.

### 2. Set Up `practice_db` in PostgreSQL

1. Open **Chapter 3** in the guide and click **`⬇ practice_db.sql ডাউনলোড`** (or copy the script).
2. Create and connect to a new practice database:
   ```sql
   CREATE DATABASE practice_db;
   ```
   ```bash
   # Using psql
   psql -U postgres -d practice_db -f practice_db.sql
   ```
   _(Or paste the script into **pgAdmin 4 → Query Tool** and press **F5**.)_

### 3. Deploy Live (Optional)

- **GitHub Pages:** Repo **Settings → Pages → Deploy from a branch → `main` / `(root)` → Save**
- **Vercel:** Import this repository directly — zero build command needed.

---

## 📁 Project Structure

```text
PostgreSQL_Bangla_Beginner_to_Advanced_Practice_Guide/
├── index.html      # Complete interactive guide (HTML + CSS + JS)
├── favicon.svg     # Custom PostgreSQL-inspired vector favicon
├── .gitignore      # Ignores editor junk, OS files, secrets & local DB dumps
└── README.md       # Project documentation
```

---

## ⌨️ Shortcuts & Safe Practice Tips

- Press **`/`** anywhere to jump straight into topic search (opens the drawer on mobile).
- Press **`Esc`** to close the mobile sidebar drawer.
- Always wrap destructive practice queries (`UPDATE`, `DELETE`, `ALTER`) inside `BEGIN; ... ROLLBACK;` to keep your sample dataset clean.
- _Note:_ Google Fonts (`Inter`, `Hind Siliguri`, `JetBrains Mono`) and the author avatar load when online and gracefully fall back to system fonts / `SH` initials offline.

---

## 👨‍💻 Author

**Sheikh Md Sazzad Hossain**  
Full Stack Web Developer | Bangladesh

> Building modern, responsive, and user-friendly web applications with a focus on clean design, functionality, and real-world problem solving.

[🌐 Portfolio](https://sazzad-dev.vercel.app) • [💻 GitHub](https://github.com/sm-sazzad) • [🔗 LinkedIn](https://linkedin.com/in/sm-sazzad/)

---

<div align="center">

© 2026 Sazzad Hossain. All rights reserved.

</div>
