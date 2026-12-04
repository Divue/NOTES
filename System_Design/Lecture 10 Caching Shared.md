# Lecture 10: Caching (Shared Cache, Strategies, Failure Modes & Redis)

- **Video Link:** [Caching | System Design Episode 10](https://www.youtube.com/watch?v=-rUAoWPYXLE&list=PLCy4-Mb2upaQ&index=10)
- **Summary:** How placing an in-memory **Shared Cache (Redis)** between App Servers and Databases eliminates redundant disk reads on read-heavy workloads, covering eviction policies, read/write patterns, cache failure modes at scale, and **Redis vs. Memcached**.

---

## 30-Second Cheat Sheet
- **Problem it solves:** Databases read from slow disks (SSD/HDD) and choke when millions of users repeatedly read unchanged data (e.g., **40 crore** Hotstar viewers polling an IPL score every **1s** even though a ball takes **30s** and the score changes at most **2x/min**; **90%** of Instagram captions never change).
- **How it works:** Sits in **RAM** between App Servers and the DB, storing a small slice of hot/frequently-read data so repeated reads return in nanoseconds instead of hitting disk.
- **Core trade-off:** Trades **RAM cost** and **temporary stale data / invalidation complexity** for massive latency drops and DB load reduction.
- **When NOT to use it:** Avoid caching data that is rarely re-read, constantly mutating on every request, or strictly intolerant of any staleness without proper invalidation (and never use **Write-Back** for critical data like passwords or bank balances).

---

## Core Concepts & Architecture Flow

### 1. Why RAM Beats Disk (Speed & Cost Numbers)
- **Latency Ratio:** Searching **RAM** (nanoseconds) vs. **Hard Disk/DB** (milliseconds) is comparable to **1 second vs. 17 minutes**.
- **Cost Constraint:** **1 TB Disk $\approx$ ₹3,000** vs. **1 TB RAM $\approx$ ₹1 crore**. Because RAM is expensive and small (e.g., **8 GB** cache vs. **2 TB** DB), you only cache hot data.
- **Restaurant Analogy:** Instead of 1 lakh customers barging into the kitchen (DB) to check a **1,000-dish** menu when **70%** only want the price of **Samosa (₹10)**, pin a small slip (**Cache**) at the front counter.
- **Cache Layers:** Exists at phone, browser, DNS, CDN (covered in Ep. 11), and **Shared Cache** (dedicated RAM machine between App Servers & DB — focus of this lecture).

### 2. Core Cache Metrics
- **Cache Hit:** Requested key exists in cache $\rightarrow$ return immediately.
- **Cache Miss:** Key not in cache $\rightarrow$ fetch from DB.
- **Hit Ratio Formula:**
  $$\text{Hit Ratio} = \frac{\text{Number of Hits}}{\text{Total Requests}}$$
  *(Example: 90 hits out of 100 requests = **90% Hit Ratio**).*

### 3. Expiration & Eviction Policies (Managing Small RAM)
- **TTL (Time To Live):** Auto-deletes a key after a fixed timer (e.g., **10 seconds**) to prevent forever-stale data.
- **Eviction (When Cache Is Full Before TTL Expires):**
  - **LRU (Least Recently Used) — *Default Interview Choice*:** Evicts the item queried longest ago.
  - **LFU (Least Frequently Used):** Evicts the item with the lowest total query count over a window (e.g., Samosa: `100`, Chai: `70`, Patties: `10` $\rightarrow$ evicts Patties).

### 4. Cache-Aside Write Rule: Why DELETE Instead of UPDATE?
- In **Cache-Aside**, writes go to **DB first**, then **delete** the key from cache (never update cache directly).
- **Network Race Condition (Murphy's Law):** If you rapidly change your bio `Coder -> Dancer -> Singer`, the DB updates to `Dancer` then `Singer` (final = `Singer`). If network delay causes the `Singer` cache update to arrive *before* the delayed `Dancer` update, the cache overwrites `Singer` with stale **`Dancer`** permanently until TTL expires.
- **Fix:** Deleting the key on every write leaves the cache empty; the next read misses once, fetches the true value (`Singer`) from DB, and repopulates cleanly.

---

## Trade-offs & Comparisons

### Read & Write Caching Strategies
| Strategy | Flow | Pros | Cons / Risk | When to Use |
| :--- | :--- | :--- | :--- | :--- |
| **Cache-Aside** *(Default)* | **Read:** App checks Cache $\rightarrow$ on miss, App reads DB & writes Cache.<br>**Write:** App writes DB $\rightarrow$ **deletes** Cache key. | Most versatile; app survives if cache dies; avoids update race conditions. | First read after write/expiry incurs a cache miss. | **Default choice** for almost all system design interviews. |
| **Read-Through** | App asks Cache $\rightarrow$ on miss, **Cache itself** queries DB and returns value. | Cleaner app code (cache handles DB fetch). | If cache crashes, app is blocked; tightly couples cache to DB. | Rarely preferred over Cache-Aside. |
| **Write-Through** | Write to **DB + Cache** synchronously before returning success. | Strong cache-DB consistency; safe data durability. | Slower writes (waits for both DB & Cache). | Critical data (bank balances, passwords). |
| **Write-Back** | Write to **Cache only**, return success immediately, flush to DB later. | Blazing fast writes. | **High data-loss risk** if cache crashes before flushing to DB. | Only non-critical counters where losing data is okay (e.g., likes). |

### Redis vs. Memcached
| Feature | Redis *(Default Interview Choice)* | Memcached |
| :--- | :--- | :--- |
| **Data Types** | Rich structures: **Text, Hash Maps, Sets, Lists** | Plain **text / raw bytes** only |
| **Disk Persistence** | **Yes** (optional save-to-disk) | **No** (pure RAM) |
| **Built-in Replication** | **Yes** (easy to copy data for hot keys) | **No** |
| **Threading Model** | **Single-threaded** | **Multi-threaded** |
| **Best Use Case** | General-purpose caching for almost any app | Massive, simple plain-text dictionary cache |

---

## Bottlenecks & Failure Modes
1. **Thundering Herd (Cache Stampede):**
   - *Failure:* A viral key's TTL expires (e.g., Shah Rukh Khan's post with 1M views expires after 10s). While the first miss takes **~50 ms** to fetch from DB, **1 lakh concurrent requests** all miss the cache and flood the DB simultaneously, crashing it.
   - *Mitigations:*
     - **Request Coalescing / Locking:** Let **1 request** query the DB while temporarily blocking/pausing duplicate requests for **10–20 ms** until the cache refills.
     - **Early Refresh / Cache Warming:** Detect hot keys and proactively refresh them in the background *before* TTL expires (e.g., refresh with **2s** left).
2. **Cache Penetration:**
   - *Failure:* A bot/attacker fires **50 million requests** for non-existent keys (e.g., asking a restaurant for the price of a "Fortuner"). Every request misses cache and pierces straight into the DB (DoS attack).
   - *Mitigations:* **Rate Limiting**; validate whether a key can exist before querying DB (`[Bonus]` use a **Bloom Filter** or cache `null` results with a short TTL).
3. **Hot Keys:**
   - *Failure:* One celebrity key (e.g., SRK's reel getting **10 crore** reads) lands on **1 cache node (`Cache A`)**, overwhelming it while `Cache B` (100 reqs) and `Cache C` (10 reqs) sit idle.
   - *Mitigations:* **Replicate/copy** the hot key across multiple cache nodes behind a load balancer, or shard counters (e.g., split view counts across nodes).

---

## 3 Interview Teach-Back Prompts

1. *(Video Homework)* **We loaded every product page into the cache at 10:00 with a 1-hour TTL. What happens at 11:00, and how would you fix it?**
2. **In Cache-Aside, why should your application DELETE the cache entry on a database write instead of updating the cache with the new value?**
3. **A malicious bot is sending 50 million requests/sec for random, non-existent `user_id`s, crashing your database even though Redis is sitting in front of it. What is this failure mode called, and how do you stop it?**

### Answers
1. At **11:00**, every single product key expires simultaneously, triggering a massive **Thundering Herd (Cache Stampede)** where thousands/millions of cache misses slam the database at once and crash it. **Fixes:** `[Bonus]` Add **TTL Jitter** (randomize TTLs, e.g., `60 min ± random(1–10 min)`) so expirations stagger over time; combine with **Early Refresh / Cache Warming** for popular products and **Request Coalescing/Locking** so only 1 miss per key hits the DB while duplicate requests wait briefly.
2. Because of **network race conditions (Murphy's Law)**. Two rapid writes (`Coder -> Dancer -> Singer`) can update the DB in the right order (`Singer`), but arrive at the cache out of order (`Singer` first, delayed `Dancer` second), leaving the cache permanently stuck serving stale `Dancer`. **Deleting** the key forces the next read to fetch the latest truth (`Singer`) directly from the DB.
3. This is **Cache Penetration** (a form of DoS attack): because the requested IDs don't exist in Redis or the DB, every request is a **cache miss** that passes straight through to the DB. **Fixes:** Put **Rate Limiting** in front of the service and add a pre-check layer so impossible/non-existent keys never hit the DB (`[Bonus]` e.g., a **Bloom Filter** in front of the cache, or caching `null`/empty placeholders with a short TTL).

---

## Quick Revision Diagram

```text
CACHE-ASIDE ARCHITECTURE (Default Read & Write Flow)

  [ User ] ---> [ Load Balancer ] ---> [ App Server ]
                                          |       |
                   (1) Read: Check first  |       | (2) On Cache MISS: Fetch from DB
                   (4) Write: DELETE key  |       |     On Write: Update DB FIRST
                                          v       v
                          +--------------------+  +--------------------+
                          | Shared Cache (RAM) |  |  Database (Disk)   |
                          |  Redis (ns speed)  |  | SQL/NoSQL (ms spd) |
                          |  TTL + LRU / LFU   |  |  Source of Truth   |
                          +--------------------+  +--------------------+
                                    |
                   (3) On MISS: Write fetched value back to Cache

3 CACHE FAILURE MODES AT SCALE:
  1. Thundering Herd  : Hot key TTL expires --> 1L misses slam DB    --> Fix: Lock/Pause + Early Refresh (+ TTL Jitter)
  2. Cache Penetration: Bot queries missing keys --> bypasses cache  --> Fix: Rate Limiting + Existence Check (Bloom Filter)
  3. Hot Keys         : 10Cr reqs hit 1 cache node --> node crashes  --> Fix: Replicate hot key across cache nodes + LB
```
