# Lecture 8: Database Replication (Leader-Follower, Multi-Leader & Quorum)

* **Video Reference:** [Database Replication | System Design Episode 8](https://www.youtube.com/watch?v=sExuv_ZfNBA&list=PLCy4-Mb2upaQ&index=8)

---

## 1. What is Database Replication? (vs. Sharding)
When data and traffic outgrow a single database machine, we scale horizontally across multiple database nodes.
* **Replication (Copying):** Keeping **identical copies** of the *entire dataset* (`A to Z`) across multiple database machines.
* **Sharding (Splitting — Opposite of Replication):** Splitting a dataset into disjoint chunks across machines (e.g., `Server 1` stores names `A–P`; `Server 2` stores `Q–Z`).

### Why Replicate?
1. **High Availability & Disaster Recovery:** If one machine's disk crashes or catches fire, identical copies exist on other nodes—zero data loss.
2. **Read Scalability (Read-Heavy Apps):** On apps like Instagram (90% watching reels = `READ`, 10% uploading = `WRITE`), `WRITE`s go to one node while `READ`s are spread across replicas so no single machine chokes.

---

## 2. Replication Architectures (3 Algorithms)

### Architecture A: Leader-Follower (Master-Slave) — *Default & Most Common*
* **How it works:**
  * Pick **1 node as Leader** (handles **all `WRITE` operations**: signups, uploads, comments, bio updates).
  * Remaining nodes act as **Followers** (handle **`READ` operations**).
  * Whenever the Leader receives a `WRITE`, it replicates that change to all Followers.
* **Why not write to every node directly?** Writing simultaneously to multiple nodes causes **Write Conflicts** (e.g., updating bio to `"Coder"` on Node A and `"Dancer"` on Node B at the same time—which one wins?). Single Leader prevents conflicts.

#### Sync vs. Async vs. Semi-Synchronous Replication
| Mode | How Leader Replicates | Pros | Cons |
| :--- | :--- | :--- | :--- |
| **Synchronous** | Leader waits until **ALL** Followers confirm they saved the write before acknowledging success to the user. | **Strict consistency & zero data loss** (even if Leader crashes right after). | **Slow**; if even 1 Follower dies/lags, all writes stall. |
| **Asynchronous** | Leader saves the write, **immediately** confirms to the user, and updates Followers in the background later. | **Blazing fast** writes; unaffected by slow/dead Followers. | **Stale data** on Followers; if Leader crashes before syncing, recent writes are lost. |
| **Semi-Synchronous** *(Industry Sweet Spot)* | Leader waits for **at least 1 Follower** (e.g., Node B) to confirm, immediately confirms to the user, and syncs remaining Followers (`C, D`) asynchronously. | Fast + **Durable** (if Leader burns down, Follower B already has the copy). | Slight latency compared to pure async. |

#### Two Classic Leader-Follower Bugs & Fixes
1. **Replication Lag (Read-Your-Own-Writes Problem):**
   * *Bug:* You update your profile picture (`WRITE` $\rightarrow$ Leader A), refresh immediately (`READ` $\rightarrow$ Follower D), and still see your old picture because D hasn't received the async update yet.
   * *Fix:* Route a user's `READ` requests to the **Leader for ~1 minute** after they perform a `WRITE`, then switch back to Followers.
2. **Back-in-Time Reads (Monotonic Reads):**
   * *Bug:* You change bio from `"Coder"` $\rightarrow$ `"Dancer"`. Leader A syncs Follower B first, while Follower C lags. You refresh once (hits B $\rightarrow$ sees `"Dancer"`), refresh again (hits C $\rightarrow$ reverts back in time to `"Coder"`!).
   * *Fix:* Pin each user's `READ` requests to the **same Follower** (sticky routing). *(Crucial for banking balances; optional for Instagram likes/views).*

---

### Architecture B: Multi-Leader Replication
* **When needed:** Global apps (e.g., Instagram) where users in the US or New Zealand experience high latency sending `WRITE`s all the way to a single Leader in Mumbai.
* **How it works (Regional Prime Ministers Analogy):**
  * Place **1 Leader per region** (e.g., Asia Leader, North America Leader, South America Leader), each with its own local Followers.
  * Users write to their **nearest regional Leader** (ultra-low latency), and Leaders asynchronously sync changes with each other.
* **Major Drawback — Write Conflicts:** If you update your bio to `"Dancer"` on your phone (routed to Asia Leader) and `"Coder"` on your laptop at the exact same moment (routed to South America Leader), both Leaders accept conflicting writes.
  * *Conflict Resolution:* **Last-Write-Wins (LWW)** using timestamps (e.g., `12:00:00.01` beats `12:00:00.00`), or prompt the user to pick a version (like Google Docs).

---

### Architecture C: Leaderless Replication (Quorum System)
* **How it works:** **No Leader at all.** Any node can accept both `WRITE`s and `READ`s. Consistency is guaranteed mathematically using **Majority Voting (Quorum)**.
* **Core Formula:**
  $$W + R > N$$
  * $N$ = Total number of replicas (usually an **odd number**, e.g., $N = 3$ or $N = 5$)
  * $W$ = Minimum nodes that must confirm a **`WRITE`** for it to succeed
  * $R$ = Minimum nodes queried during a **`READ`** (system picks the value with the **newest timestamp/version**)
* **3-Friends Exam Date Example ($N = 3, W = 2, R = 2 \implies 2 + 2 > 3$):**
  1. Initially, Friends `A, B, C` all know the exam is on the **21st**.
  2. Teacher announces exam moved to the **23rd**, updating $W = 2$ friends (`B` and `C` now have `23rd`; `A` missed it and still holds stale `21st`).
  3. On any `READ`, ask any $R = 2$ friends and pick the **latest** date:
     * Ask `(A, B)` $\rightarrow$ `21st` vs `23rd` $\rightarrow$ returns **`23rd`**
     * Ask `(A, C)` $\rightarrow$ `21st` vs `23rd` $\rightarrow$ returns **`23rd`**
     * Ask `(B, C)` $\rightarrow$ `23rd` vs `23rd` $\rightarrow$ returns **`23rd`**
  * Because $W + R > N$, the read set and write set **always overlap by at least 1 up-to-date node**! *(Why odd $N$? With $N=4, W=2, R=2$, you could write to `B, C` and read from `A, D`, getting stale data).*

---

## 3. Master Comparison & Interview Cheat Sheet

| Architecture | Write Handling | Write Latency | Consistency / Conflicts | When to Use in Interviews |
| :--- | :--- | :--- | :--- | :--- |
| **Leader-Follower** | Single Leader only | Moderate | **No write conflicts**; minor replication lag | **Default choice (80% of interviews)**—use unless asked otherwise. |
| **Multi-Leader** | 1 Leader per region | Low (local writes) | **High conflict complexity** (needs LWW/merge) | Global multi-region apps with massive worldwide writes. |
| **Leaderless (Quorum)** | Any node ($W$ nodes) | Low | Guaranteed fresh if **$W + R > N$**; complex code | High-availability systems (e.g., Cassandra/Dynamo-style). |

> **Interview Pro-Tip:** Default to **Leader-Follower** (mentioning **Semi-Synchronous** replication for durability + speed, and **Synchronous** for banking/critical data). Only bring in Multi-Leader or Quorum ($W + R > N$) if the interviewer specifically pushes for multi-region writes or leaderless high availability.
