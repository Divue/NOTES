# Lecture 7: Database Indexing (B-Tree, LSM Tree & Index Trade-Offs)

- **Video Link:** [Database Indexing | System Design Episode 7](https://www.youtube.com/watch?v=w5rvdOsvPV8&list=PLCy4-Mb2upaQ&index=8)
- **Summary:** How databases avoid slow full-table scans on crores of rows using **Sorted Indexes** (**Primary, Secondary, Composite**), how **B-Trees** vs. **LSM Trees** work under the hood, and when adding an index helps or hurts performance.

---

## 30-Second Cheat Sheet
- **Problem it solves:** Scanning rows one-by-one (**Linear Search / Full Table Scan**) works for **100–1,000 rows**, but chokes when searching **100 crore (1 billion)** users (e.g., Instagram email login) or **10 crore** library books.
- **How it works:** Maintains a separate **sorted lookup structure** mapping search column values to exact DB row addresses so lookups use **Binary Search** / tree hops instead of scanning the whole table.
- **Core trade-off:** Makes **Reads dramatically faster**, but makes **Writes slower** (every insert/update must also update all indexes) and consumes **extra disk storage**.
- **When NOT to use it:** Never index small tables (e.g., **100 rows** = over-engineering), never index rarely queried columns (e.g., `DOB` on Instagram or `First Name` / `Luggage` on Indigo), and avoid heavy B-Tree indexing on extreme write-heavy workloads.

---

## Core Concepts & Architecture Flow

### 1. How Indexing Works (Sorted Lookup + Pointer)
- **Library Analogy:** Sort subjects alphabetically (`Chemistry -> Shelf 3`, `English -> Shelf 1`, `Geography -> Shelf 2`, `History -> Shelf 4`, `Math -> Shelf 5`, `Physics -> Shelf 6`). Instead of checking every shelf, run **Binary Search** on the sorted subject list to jump straight to `Shelf 5`.
- **Instagram Login Example:** Sort all emails alphabetically (`abc@gmail.com`, ..., `pratyush@gmail.com -> Row X`). On login, Binary Search the email index to grab the row pointer and fetch the full user row (name, password, DOB, age) instantly.

### 2. Three Types of Indexes
- **Primary Index:** Built on the table's unique **Primary Key** (e.g., College `Roll No.` like `CS01, CS02`, Instagram `User_ID`, `Aadhaar number`, `Phone number`).
  - **Clustered Index:** Both the **Index** *and* the **actual DB rows** are physically sorted in the exact same primary-key order (`CS01, CS02, CS03, CS04`).
  - **Non-Clustered Index:** The **Index** is sorted (e.g., by `Email`), while the **actual DB table** stays unsorted (e.g., Pratyush's row sits above Akhil's row).
- **Secondary Index:** Built on a **non-unique** column frequently searched (e.g., `Name`: `Aman, Ayaan, Vinita, Krish`—multiple rows can share the same name).
- **Composite Index:** Built on **2+ columns in strict priority order** (e.g., `(Last Name, First Name)` sorts first by `Last Name`: `Kumar, Kumari, Sharma, Sharma`, then within `Sharma` by `First Name`: `Aman, Riya`).
  - *Real-World Example:* Indigo flight lookup indexes `(PNR, Last Name)`.
  - `[Bonus]` **Leftmost Prefix Rule:** A composite index on `(A, B)` speeds up queries filtering by `A` or `(A AND B)`, but **cannot** efficiently serve queries filtering *only* by `B` because `B` is only sorted *inside* each `A` group.

### 3. Why NOT a Sorted Array? (The Update Problem)
- Storing an index as a sorted array `[Aman, Pappu, Riya]` breaks on writes: inserting `Rajiv` forces shifting `Riya`; inserting `Ashish` at index `0` forces shifting **every single element** in the array.

### 4. Index Data Structures Under the Hood
- **B-Tree / B+ Tree (Used in SQL / PostgreSQL — Read-Optimized):**
  - Multi-level sorted tree hierarchy (*Library Example*):
    - *Level 1 (Category):* 4 Floors $\times$ 10 lakh books = **40 lakh books**. Picking `Educational (Floor 3)` eliminates **30 lakh books** in 1 hop.
    - *Level 2 (Board):* `CBSE (Sec 1)` vs. `ICSE (Sec 2)` $\rightarrow$ narrows to **5 lakh**.
    - *Level 3 (Subject):* `Physics (Shelf 1)` $\rightarrow$ narrows to **1 lakh**.
    - *Level 4 (Class):* `Std 8` vs. `Std 9` Rack $\rightarrow$ exact book found in **4–5 hops**.
  - **Localized Updates:** Inserting a new *Class 8 Physics ICSE* book only modifies that single bottom rack—upper levels (Floors, Sections, Shelves) remain untouched.
- **LSM Tree — Log-Structured Merge (Used in Cassandra — Write-Optimized):**
  - Never modifies the Main Disk Index per write; uses a 3-tier flow:
    1. **Rough Copy in RAM (`[Bonus]` MemTable):** Appends every write/update/delete immediately in fast RAM (e.g., `R5 -> Patna`, `R7 -> Kolkata`, `R2 -> Deleted`).
    2. **Temporary Index on Disk (`[Bonus]` SSTable):** When RAM fills up, sorts entries by key, flushes to disk (`Temp Index 1`), and clears RAM.
    3. **Background Merge (`[Bonus]` Compaction):** Periodically during low traffic (e.g., once a day/week), merges Temporary Indexes into the Main Index and discards stale values.
  - **Read Order:** Checks **RAM (Rough Copy) $\rightarrow$ Temporary Index $\rightarrow$ Main Index** sequentially to guarantee returning the newest value (e.g., `R5 -> Patna` instead of stale `R5 -> Delhi` in the Main Index).

---

## Trade-offs & Comparisons

### Index Storage Engines: Sorted Array vs. B-Tree vs. LSM Tree
| Structure | Read Speed | Write Speed | How Updates Work | Best Workload / DB |
| :--- | :--- | :--- | :--- | :--- |
| **Sorted Array** | Fast (Binary Search) | **Terrible** ($O(N)$ shifting) | Shifts all trailing elements on every insert | Never used for DB indexes |
| **B-Tree / B+ Tree** | **Very Fast** (4–5 hops for millions) | **Moderate / Slower** | Updates localized leaf node on disk immediately | **Read-Heavy** (PostgreSQL, MySQL) |
| **LSM Tree** | **Slightly Slower** (checks RAM $\rightarrow$ Temp $\rightarrow$ Main) | **Blazing Fast** | Appends to RAM; sorts & merges to disk asynchronously | **Write-Heavy** (Cassandra) |

### Clustered vs. Non-Clustered Primary Index
| Feature | Clustered Index | Non-Clustered Index |
| :--- | :--- | :--- |
| **Index Order** | Sorted by key | Sorted by key |
| **Actual DB Table Order** | **Physically sorted** in the same key order | **Unsorted** (rows stored in arbitrary order) |
| **Example** | Roll numbers `CS01–CS04` stored sequentially in DB | Email index pointing to scattered Instagram user rows |

---

## Bottlenecks & Failure Modes
- **Over-Indexing (Write Degradation & Storage Bloat):** Adding individual indexes on every column (`name`, `email`, `DOB`, `age`) forces every single new user signup to update **4+ separate indexes**, severely slowing writes and wasting disk space $\rightarrow$ **Fix:** Keep indexes minimal; index only high-frequency query columns once rows hit **10 lakh – 1 crore+**.
- **B-Tree Write Bottleneck on Heavy Writes:** Updating a B-Tree on disk for every incoming write stalls write-heavy apps (chats, logs, IoT sensors) $\rightarrow$ **Fix:** Switch to an **LSM Tree** database like **Cassandra**.
- **LSM Read Overhead:** Reading older keys sitting in the Main Index requires checking RAM, then Temp Indexes, then Main Index $\rightarrow$ **Fix:** Accept slightly slower reads on write-heavy systems (`[Bonus]` real LSM engines use Bloom Filters to skip Temp Indexes that don't contain the key).

---

## 3 Interview Teach-Back Prompts

1. *(Video Homework)* **You have a composite index on `(city, age)`. Which of these queries can use it: `city = 'Delhi'`, `age = 25`, or `city = 'Delhi' AND age = 25`? Why?**
2. **If indexing speeds up searches from seconds to milliseconds, why don't we just index every column in our `users` table?**
3. **Why does Cassandra outperform PostgreSQL on massive write-heavy workloads, and what is the exact read-side trade-off it pays for that speed?**

### Answers
1. **`city = 'Delhi'` and `city = 'Delhi' AND age = 25` CAN use the index; `age = 25` alone CANNOT.** A composite index on `(city, age)` sorts all rows first by `city`, and only sorts by `age` *within* each city (`[Bonus]` the **Leftmost Prefix Rule**). Searching `city = 'Delhi'` (or `city` + `age`) can Binary Search directly from the start of the index, whereas `age = 25` is scattered across every city and forces a full scan.
2. **Two major costs:** (a) **Slower Writes**—every `INSERT`, `UPDATE`, or `DELETE` must update the main table *plus* every attached index structure; and (b) **Extra Storage**—every index is a separate B-Tree/structure occupying disk/memory. Only index columns that are heavily queried (e.g., `email`, `username`, `phone`) once the table grows to **10 lakh – 1 crore+ rows**.
3. PostgreSQL uses **B-Trees**, which immediately update the on-disk index structure on every write. Cassandra uses an **LSM Tree (Log-Structured Merge)** that appends every write straight into a fast **RAM buffer ("Rough Copy")**, flushes sorted **Temporary Indexes** to disk when RAM fills, and merges them into the **Main Index** asynchronously during low traffic—making writes blazing fast. **Read Trade-off:** Reads become slightly slower because Cassandra may have to check up to **3 layers (RAM $\rightarrow$ Temp Index $\rightarrow$ Main Index)** to find the latest value.

---

## Quick Revision Diagram

```text
1. B-TREE INDEX (PostgreSQL / Read-Heavy)         2. LSM TREE (Cassandra / Write-Heavy)

   [ L1: Category -> Floor 3: Educational ]          New Write (R5 -> Patna)
                     |                                         |
          (Eliminates 30L of 40L books)                        v
                     v                               [ 1. RAM ("Rough Copy") ]  <-- Instant Write
      [ L2: Board -> Sec 2: ICSE (5L) ]                        |
                     |                                (When RAM full: Sort & Flush)
                     v                                         v
     [ L3: Subject -> Shelf 1: Physics (1L) ]        [ 2. Temp Index (Disk) ]   <-- R2(X), R5(Patna), R7(Kol)
                     |                                         |
                     v                                (Background Merge at Low Load)
     [ L4: Class 9 Rack ] ---> Exact DB Row                    v
                                                     [ 3. Main Index (Disk) ]   <-- Old R5(Delhi), R9(Pune)
   * Reads: 4-5 hops out of millions
   * Writes: Localized leaf update on disk           * Reads check order: RAM -> Temp -> Main (latest wins!)
```
