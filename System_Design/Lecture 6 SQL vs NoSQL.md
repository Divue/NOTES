# Lecture 6: SQL vs. NoSQL (What, When & Why)

- **Video Link:** [SQL vs NOSQL : What, When, Why | System Design Free Course](https://www.youtube.com/watch?v=sgPK9u_Q9T4&list=PLCy4-Mb2upaQ&index=6)
- **Summary:** How **SQL (Relational / ACID)** and **NoSQL (Key-Value, Document, Wide-Column, Graph / BASE)** databases store data differently, why real apps combine multiple databases, and how to justify your DB choice in a system design interview.

---

## 30-Second Cheat Sheet
- **Problem it solves:** Different features have conflicting needs—**SBI/UPI (`₹5,000` transfer)** demands all-or-nothing accuracy, while **Instagram likes** (`100` vs. `102`) prioritize speed, uptime, and massive scale over instant perfection.
- **How it works:** **SQL** enforces strict tables (`JOIN`s + **ACID**), whereas **NoSQL** drops fixed tables for 4 specialized models (**Key-Value, Document, Wide-Column, Graph**) that trade strictness for speed and horizontal scale (**BASE**).
- **Core trade-off:** **Strict Consistency & Complex Queries (SQL)** vs. **High Availability, Flexible Schema & Easy Horizontal Scaling (NoSQL)**.
- **When NOT to use it:** Don't force wildly varying schemas (e.g., Flipkart products) into **SQL** tables (creates 5,000 empty columns), and never pick **NoSQL (BASE)** for financial transactions/payments or multi-table analytical queries (like Redis for scholarship filtering).

---

## Core Concepts & Architecture Flow

### 1. Core Database Operations
- Every database performs **4 fundamental operations**: **Create/Store (Write)**, **Find (Read)**, **Update (Write)**, and **Delete (Write)**.
- There are **20+ famous databases** and **no single "best" DB**—selection depends on your data shape, query pattern, consistency needs, and scaling plan.

### 2. SQL / Relational Databases (e.g., PostgreSQL)
- **Data Model:** Stores all data strictly in **Tables (Rows & Columns)** with a fixed schema.
  - *Great fit:* Uniform tabular data (e.g., `Student Marks`: `Roll_No | Sub_1 | Sub_2`).
  - *Bad fit:* Heterogeneous attributes (e.g., Flipkart storing `iPhone` [8 GB RAM, 8-core CPU, 128 MP Camera], `Cotton Shirt` [32" length, 40" width], and `Dog Biscuits` [Protein, Fat] in one table $\rightarrow$ **5,000 columns**, mostly empty).
- **Superpower 1 — Complex Queries (`JOIN`s):** Combine multiple tables dynamically.
  - *School Scholarship Example:* Join `Sports` (football medalists: Raj, Mohan, Sita) + `Marks` (`> 85%`: eliminates Mohan) + `Family Income` (`< ₹6 lakh/yr`: eliminates Sita) $\rightarrow$ selects **`Raj`**.
- **Superpower 2 — ACID Properties:**
  - **A — Atomicity:** All-or-nothing. A `₹5,000` transfer must both debit `-5,000` and credit `+5,000`; if credit fails, the debit rolls back completely.
  - **C — Consistency:** Database rules are strictly enforced (e.g., if `balance >= 0` and you have `₹200`, sending `₹500` is automatically rejected).
  - **I — Isolation:** Prevents **race conditions**. If 2 phones hit `Send ₹200` at the exact same second on a `₹200` balance, only **1** succeeds (`Not enough balance` on the second—never sends `₹400`).
  - **D — Durability:** Committed data is persisted to disk and survives power cuts, floods, or fires.

### 3. NoSQL Databases (Non-Relational — 4 Major Types)
- **Key-Value (e.g., Redis):** *Locker Room / Hash Map.* Store any value (array, number, JSON, image) under a `Key` (e.g., `pratyush_cart`, `pratyush_addresses`). Ultra-fast and trivial to scale, but you can **only search by exact Key** (cannot ask *"Which of these 100 lockers has a red shirt?"*).
- **Document DB (e.g., MongoDB):** *JSON file per entity.* Each record defines its own fields (e.g., a student without Science simply omits the `science` field; iPhone JSON vs. Shirt JSON). Fetches all info for one item (user profile, product/car catalog) in **1 single read**.
- **Wide-Column (e.g., Cassandra):** *Register / Notebook page per entity.* Assigns a dedicated page (e.g., `Rahul–Priya chat`, `Priya–Aman chat`) and appends continuously. Built for **write-heavy** workloads: WhatsApp chats, Uber delivery GPS pings (**every 5s**), server logs (**every 1s**), and IoT/road speed sensors.
- **Graph DB (e.g., Neo4j):** *Nodes & Edges.* Built for deeply connected relationships: LinkedIn (`1st / 2nd / 3rd connections`, *"works at Akamai"*), Facebook (`People You May Know` / friends-of-friends), and Netflix recommendation engines.

### 4. BASE Properties of NoSQL
- **BA — Basically Available:** System stays responsive even if 1–2 of 4–5 nodes fail (like a car with a punctured tire still reaching the repair shop).
- **S — Soft State:** Data copies across nodes may temporarily be out of sync (you see `100` Instagram likes; a friend sees `102`).
- **E — Eventually Consistent:** All replicas converge to the same truth after a short delay (minutes/hours)—fine for social likes, fatal for UPI payments.

### 5. Real-World Polyglot Persistence (Zomato Example)
Real production apps combine multiple databases—one per workload:
- **Orders & Payments** $\rightarrow$ **SQL (PostgreSQL)** *(strict ACID; zero risk on money)*
- **User Sessions / Cookies** $\rightarrow$ **Key-Value (Redis)** *(instant lookup by Session ID)*
- **Restaurant Menus** $\rightarrow$ **Document DB (MongoDB)** *(cake shop menu $\neq$ chicken shop menu)*
- **Live Delivery Location** $\rightarrow$ **Wide-Column (Cassandra)** *(continuous write-heavy pings)*
- **Friend Orders / Recommendations** $\rightarrow$ **Graph DB (Neo4j)** *(customer relationship queries)*

---

## Trade-offs & Comparisons

### SQL vs. NoSQL Master Comparison
| Dimension | SQL (PostgreSQL, MySQL) | NoSQL (Redis, MongoDB, Cassandra, Neo4j) |
| :--- | :--- | :--- |
| **Data Structure** | Fixed **Tables** (Rows & Columns) | Flexible (**Key-Value, JSON Docs, Wide-Column, Graph**) |
| **Complex Queries (`JOIN`s)** | **Easy & Powerful** | Hard / Unsupported (requires custom app logic) |
| **Horizontal Scaling** | **Difficult** (splitting tables breaks `JOIN`s) | **Easy** (data is decoupled across nodes) |
| **Guarantee Model** | **ACID** (Immediate, strict consistency) | **BASE** (High availability + Eventual consistency) |
| **Vertical Scaling** | Works well on a single upgraded machine | Also possible, though designed for horizontal scale |
| **Core Trade-off** | Strict correctness over horizontal scale | Speed & scale by sacrificing `JOIN`s & strict atomicity |

### Choosing Among the 4 NoSQL Types
| NoSQL Type | Example DB | Mental Model | Ideal Use Case | Key Weakness |
| :--- | :--- | :--- | :--- | :--- |
| **Key-Value** | **Redis** | Locker Room / Hash Map | Sessions, cookies, shopping carts, caching | Lookup by **exact key only**; no value search or joins |
| **Document** | **MongoDB** | JSON File per Entity | Product catalogs, user profiles, restaurant menus | Weak cross-document `JOIN`s |
| **Wide-Column** | **Cassandra** | Notebook Page (Append) | Chats, live GPS tracking, server logs, sensor streams | Not built for ad-hoc relational joins |
| **Graph** | **Neo4j** | Nodes & Edges | Social networks, mutual connections, recommendations | Specialized for relationship traversal |

---

## Bottlenecks & Failure Modes
- **Cross-Machine `JOIN` Bottleneck (SQL Horizontal Scaling):** When `100` SQL tables outgrow 1 server and get split (`50` tables on Server 1, `50` on Server 2), running a 3-table `JOIN` (`Sports + Marks + Family`) across different machines becomes painfully slow and complex $\rightarrow$ **Fix:** Vertically scale SQL as long as possible, or use NoSQL when horizontal scale is the primary requirement.
- **Schema Bloat in SQL:** Storing diverse items (phones, shirts, dog food) in a single relational table creates thousands of sparse empty columns $\rightarrow$ **Fix:** Move heterogeneous catalogs to a **Document DB (MongoDB)**.
- **Race Conditions & Partial Transactions:** Without ACID **Atomicity** and **Isolation**, crashed mid-flight transfers leave money deducted without crediting, and simultaneous requests double-spend balances $\rightarrow$ **Fix:** Always back payments/orders with an **ACID-compliant SQL database**.

---

## 3 Interview Teach-Back Prompts

1. *(Video Homework)* **Flipkart sells phones, shirts, and books, each with completely different details. Which kind of database would you use for the product catalogue, and why?**
2. **A candidate says, *"NoSQL is just faster than SQL, so I'll use Redis for our school scholarship query (football medal + >85% marks + family income < ₹6L)."* What is wrong with this reasoning?**
3. **What 4 questions should you ask an interviewer before deciding on a database, and how would you combine databases if asked to design Zomato?**

### Answers
1. **Use a Document Database (e.g., MongoDB).** In SQL, combining phones (`RAM, CPU, Camera`), shirts (`Length, Width`), and books (`Author, Pages`) into one table creates thousands of wasted empty columns. A Document DB stores each product as an independent **JSON document** with only its relevant fields and returns an item's entire specification in **1 single read** (unlike Key-Value, which scatters attributes across keys and cannot query inside values easily).
2. **Two major misconceptions:** (a) NoSQL is not magically faster—it **trades away** `JOIN`s and strict ACID guarantees to gain speed and horizontal scalability. (b) **Redis is a Key-Value store**—it only supports lookups by exact key (`Key -> Value`) and cannot join or filter across disconnected records (`Sports`, `Marks`, `Income`). That multi-condition query requires a **SQL database (PostgreSQL)** using **`JOIN`s**.
3. **4 Interview Decision Questions:**
   - *(1) Data Shape:* Is it uniform/tabular or heterogeneous?
   - *(2) Query Pattern:* Do we need complex multi-table `JOIN`s or simple lookups/writes?
   - *(3) Strictness vs. Availability:* Do we need strict **ACID** (cannot tolerate errors) or **BASE / Eventual Consistency** (slight lag is fine)?
   - *(4) Scaling Needs:* Is vertical scaling enough (SQL works fine), or do we need massive horizontal scaling?
   - **Zomato Polyglot Architecture:** **SQL** for Orders & Payments, **Redis (Key-Value)** for Login Sessions, **MongoDB (Document)** for Restaurant Menus, **Cassandra (Wide-Column)** for 5-second Rider GPS Pings, and **Neo4j (Graph)** for Friend Recommendations.

---

## Quick Revision Diagram

```text
DATABASE SELECTION DECISION FLOW

  [ Incoming App Requirement ]
               |
               +--> Needs ACID (Payments/Orders) OR Multi-Table JOINs?
               |        |--> YES --> [ SQL (PostgreSQL / MySQL) ]  (Strict Tables, Vertical Scale first)
               |
               +--> Needs Flexible Schema / Massive Scale / BASE (Eventual Consistency)?
                        |--> YES --> Pick NoSQL by Access Pattern:
                                       |-- Instant Key Lookup (Sessions/Cart) ----> [ Key-Value: Redis ]
                                       |-- Flexible Item in 1 Read (Catalogs) ----> [ Document: MongoDB ]
                                       |-- Huge Write Volume (Chats/GPS/Logs) ----> [ Wide-Column: Cassandra ]
                                       |-- Deep Connections (LinkedIn/Friends) ---> [ Graph: Neo4j ]

ACID (SQL - Strict)                        BASE (NoSQL - Scalable)
  A: Atomicity   (All or nothing)           BA: Basically Available (Stays up if node fails)
  C: Consistency (Rules never break)         S: Soft State          (Temporarily out of sync)
  I: Isolation   (No race conditions)        E: Eventually Consistent (Syncs up shortly)
  D: Durability  (Survives crashes)
```
