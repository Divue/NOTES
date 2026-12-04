# Lecture 9: Database Sharding & Consistent Hashing

- **Video Link:** [The Design Akamai Was Built On | Database Sharding and Consistent Hashing](https://www.youtube.com/watch?v=yA7WcTHnv3I&list=PLCy4-Mb2upaQ&index=9)
- **Summary:** How to split massive datasets across multiple database machines (**Vertical vs. Horizontal Sharding**), choose a **Shard Key**, avoid catastrophic resharding using **Consistent Hashing** (Akamai's 1997 algorithm), and handle sharding failure modes in interviews.

---

## 30-Second Cheat Sheet
- **Problem it solves:** A single database machine hits a hard hardware limit (e.g., WhatsApp growing from 3 users to **300 crore / 3 billion users**—no single machine can store all data or handle all writes).
- **How it works:** Splits data into independent pieces (**shards**) across multiple DB machines and routes each request to the right shard using a **Shard Key** + **Consistent Hashing**.
- **Core trade-off:** Unlocks horizontal storage/write scale, but introduces **Hotspots (Celebrity Problem)**, slow **Cross-Shard Queries**, and high operational complexity.
- **When NOT to use it:** Never use sharding as a first option—it is a **last resort** only after **Vertical Scaling** and **Vertical Partitioning** hit their limits.

---

## Core Concepts & Architecture Flow

### 1. Partitioning / Sharding Progression (Interview Escalation Order)
1. **Vertical Scaling (First):** Upgrade RAM/CPU/Disk on a single DB machine until hardware/cost ceilings hit.
2. **Vertical Partitioning / Vertical Sharding (Second):** Split data **by category/table** onto separate DB machines.
   - *WhatsApp Example:* Separate machines for `Payments`, `Contacts`, and `Messages`.
   - *School Analogy:* Moving from 1 room for all students to separate grades (`Class 1`, `Class 2`, ..., `Class 10`).
   - *Limit:* One dominant table (e.g., WhatsApp `Messages`, Instagram `Posts/Reels`, or `1,000` students in `Class 1`) still outgrows a single machine.
3. **Horizontal Sharding (Last Resort — "True Sharding"):** Split rows of the **same table** across multiple machines (shards) by a **Shard Key**.
   - *School Analogy:* Splitting `1,000` Class 1 students into 4 sections (`1A, 1B, 1C, 1D` — `250` each).
   - *Example:* Splitting `1 GB` across five `200 MB` machines; Pratyush's data lives on `Shard 1`, Ram's on `Shard 2`.

### 2. Choosing a Shard Key (Irreversible Decision)
Picking the wrong shard key breaks your architecture later because migrating keys across shards is extremely painful. A valid shard key must satisfy **2 strict rules**:
- **Uniform Load Distribution:** Data and traffic must spread evenly across shards (e.g., ~250 students/section, not `700 / 200 / 49 / 1`). *Bad example:* Alphabetical name ranges (`A–G`, `H–L`, `M–Q`, `R–Z`) skew heavily toward common initials (`A, B, S`) and starve `Q, X, Y, Z`.
- **Immutability (Rarely/Never Changes):** If a shard key value changes, that row must be physically moved to another shard. *Bad examples:* `Name` (legal name change from Aditya $\rightarrow$ Saurabh forces a shard move) or `Height` (students grow every year and constantly migrate).
- **Good Shard Keys:** `user_id` (e.g., `IN01`), `roll_number`, `youtube_channel_id`.

### 3. Routing Algorithms (Mapping Shard Key $\rightarrow$ Shard)
- **Range-Based Routing:** Assign contiguous key ranges to shards (e.g., `1–250 -> A`, `251–500 -> B`, `751+ -> D`). Simple, but all new signups (`1001, 1002...`) pile into the **last shard**, overloading it.
- **Hash-Based Routing (`user_id % N`):** Hash the key and take modulo `N` (number of shards). Spreads both existing and new users evenly (`0 % 4 = 0`, `10 % 4 = 2`).
  - *Fatal Flaw (Resharding Storm):* Changing `N` (adding a shard `4 -> 5`, or losing a crashed shard `4 -> 3`) changes the formula (`% 4` $\rightarrow$ `% 5`). In the 10-user example (`U0–U9`), **6 out of 10 (`60%`)** immediately remap; at scale, **60–70% of all data** (e.g., ~70 lakh out of 1 crore users) must be migrated.
- **Consistent Hashing (Invented by Tom Leighton & Danny Lewin in 1997; powers Akamai's $4–5B CDN):**
  - Choose a large fixed circular hash space/ring (e.g., `0–9` conceptually; `1 billion` in real systems).
  - Place all DB shards (`A, B, C, D`) evenly on the ring.
  - Hash `user_id` to a position on the ring $\rightarrow$ walk **clockwise (right)** (found via **Binary Search** on sorted positions) to the **first shard encountered**. If past the last shard, **wrap around** to the start (`A`).
  - **Minimal Movement (`~1/N`):**
    - *Remove/Crash (`B` dies):* Only `B`'s users (`3, 4, 5`) shift clockwise to `C`; everyone else stays put.
    - *Add (`F` added between `A` and `B`):* Only a small slice (`3, 4`) shifts from `B` to `F`; all other shards stay untouched.
  - `[Bonus]` **Virtual Nodes:** Real systems place multiple virtual copies of each physical server at different points on the ring so load stays balanced even if a node dies or servers have unequal hardware.

---

## Trade-offs & Comparisons

### Partitioning Types
| Approach | How Data Is Split | Complexity | Main Limit |
| :--- | :--- | :--- | :--- |
| **Vertical Partitioning** | By **category/table** (`Payments`, `Contacts`, `Messages`) | Low | A single huge table (`Messages`) still overflows 1 machine |
| **Horizontal Sharding** | By **rows/users** using a **Shard Key** (`Shard 1, 2, 3`) | Very High | Hotspots, cross-shard queries, irreversible shard key |

### Sharding Routing Strategies
| Strategy | Uniform Load? | New Users Spread Evenly? | Data Moved on Add/Remove Shard | Interview Verdict |
| :--- | :--- | :--- | :--- | :--- |
| **Range-Based** | Poor | No (all pile onto last shard) | Low (only split hot range) | Avoid for growing user IDs |
| **Hash-Based (`% N`)** | Yes | Yes | **Catastrophic (60–70%)** | Explain to motivate Consistent Hashing |
| **Consistent Hashing** | Yes | Yes | **Minimal (~`1/N`)** | **Default interview choice** |

---

## Bottlenecks & Failure Modes
- **Hotspot / Celebrity Problem:** Even with a great shard key and Consistent Hashing, a single viral user maps to **one shard**.
  - *Real-World Case (2019):* **Jennifer Aniston** joined Instagram and gained **1 million followers in 6 hours**, overwhelming and crashing the specific shard holding her data while all other shards remained healthy.
  - *Mitigation:* Handled in later layers using **Caching** (and dedicated strategies for hot keys).
- **Cross-Shard Queries (Scatter-Gather):** Queries requiring global results (e.g., *"Top 10 posts of today"*) cannot hit one shard—the app must query **every shard** and merge the results, dramatically increasing latency.

---

## 3 Interview Teach-Back Prompts

1. **Suppose we shard our `users` table by `city`. What can go wrong, and which shard key would you choose instead?**
2. **Why does simple Hash-Based Sharding (`user_id % N`) break in production when scaling from 4 shards to 5, and how does Consistent Hashing solve it?**
3. **If you already chose a great shard key and implemented Consistent Hashing, what two major problems will still break your database at Instagram scale?**

### Answers
1. **Sharding by `city` violates BOTH shard key rules:**
   - *Non-Uniform Load (Hotspots):* Mega-cities (e.g., Mumbai, Delhi, Bengaluru) have millions of users while small towns have very few—causing massive skew where big-city shards overload and small-city shards sit idle.
   - *Mutability (Key Changes):* Whenever a user relocates to a new city, their shard key changes, forcing expensive cross-shard data migration.
   - *Better Shard Key:* Use **`user_id`**—it is **immutable** (never changes) and distributes **uniformly** across shards when combined with **Consistent Hashing**.
2. Changing `N` from `4` to `5` alters the modulo output (`user_id % 4` $\neq$ `user_id % 5`) for **60–70%** of existing users (e.g., `U4–U9` in a 10-user table), triggering a massive, painful data migration across machines (the same storm happens if a shard dies and `N` drops `4 -> 3`). **Consistent Hashing** maps both servers and keys onto a fixed circular hash ring (`0` to `1B`) and assigns each key to the next clockwise server. Adding or removing a server only moves keys belonging to that single neighbor slice (**`~1/N`** of data) instead of reshuffling the entire database.
3. **(a) Hotspot / Celebrity Problem:** All traffic for a mega-celebrity (like Jennifer Aniston getting 1M followers in 6 hours in 2019) still hammers the single shard hosting their `user_id`, crashing that machine while others stay fine (mitigated later via caching). **(b) Cross-Shard Queries:** Global queries like *"Top 10 posts today"* must scatter requests to **every shard** and merge results because posts are spread across all machines.

---

## Quick Revision Diagram

```text
INTERVIEW ESCALATION PATH:
  [1. Vertical Scale DB] --> [2. Vertical Partitioning] --> [3. Horizontal Sharding (Last Resort)]
                                (Split by Table)               (Shard Key + Consistent Hashing)

CONSISTENT HASHING RING (Hash Space: 0 to 9):

                 0 (U0 -> A)
           9 *-------* 1 (U1 -> A)
      (U9->A)|       |
             |       * 2 [Shard A]
   [Shard D] 8       |
             |       * 3 (U3 -> B; if B dies -> C!)
             7       |
             |       * 4 (U4 -> B; if F added at 4 -> F!)
      [Shard C] 6---* 5 [Shard B]

  Rule: Hash(user_id) --> Walk CLOCKWISE --> First Shard encountered (Wrap around 9 -> 0)
  Impact of adding/removing 1 shard: Only ~1/N keys move (vs. 60-70% with hash % N)
```
