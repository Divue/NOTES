# Lecture 11: Object Storage & CDNs (Media Storage & Global Delivery)

- **Video Link:** [Object Storage and CDNs | System Design Episode 11](https://www.youtube.com/watch?v=-7K7hHVNPMw&list=PLCy4-Mb2upaQ)
- **Summary:** Why heavy media files never belong inside databases, how **Object Storage (Amazon S3)** stores files cheaply via metadata/key separation and chunked direct uploads, and how **CDNs** cache media globally near users using **GeoDNS**, **Anycast**, **Pull/Push**, and **Versioning**.

---

## 30-Second Cheat Sheet
- **Problem it solves:** Storing photos/videos inside a DB bloats **99%** of DB storage with unqueryable binary data, and serving media from a single region (e.g., Mumbai) causes high speed-of-light latency for distant users (e.g., Patna or the US).
- **How it works:** Store raw files in cheap, unlimited **Object Storage (S3)**, keep only lightweight **metadata + keys** in your DB, and cache copies of actual files on global **CDN edge servers** close to users.
- **Core trade-off:** Gives massive storage savings, durability, and millisecond global media delivery, but sacrifices DB-style querying (`JOIN`s/sorting) on files and adds **stale-file management** across global edge servers.
- **When NOT to use it:** Never use Object Storage for structured, frequently updated relational data requiring complex queries (use SQL/NoSQL), and don't use a **Push CDN** for unpredictable user-generated content (only use Push for guaranteed mega-launches).

---

## Core Concepts & Architecture Flow

### 1. Why Databases Must NOT Store Media (The Math)
- **Size Units:** `1 KB` = $10^3$ B | `1 MB` = $10^6$ B | `1 GB` = $10^9$ B | `1 TB` = `1,000 GB`.
- **Instagram Post Ratio:** Caption = **~200 bytes** vs. Photo = **2 MB** (min) to **10 MB** (iPhone) $\rightarrow$ a photo is **10,000x larger** than its caption.
- **Daily Scale (1 Crore / 10M uploads/day):**
  - Captions = **2 GB/day**
  - Photos = **20 TB/day**
- **Impact:** **99%** of your DB fills with static media you cannot run SQL `JOIN`s or math on, while queryable text/user data is only **1%**. Bloating the DB makes replication and sharding massively harder and more expensive.

### 2. Object Storage (e.g., Amazon S3 — Simple Storage Service)
- **What it is:** A "dumb" storage warehouse (godown) supporting only **Upload, Download (Fetch), and Delete**—no search, sorting, or `JOIN`s.
- **Key Properties:**
  - **Dirt Cheap:** **2.3 cents/GB** ($\approx$ **₹2/GB/month**).
  - **Highly Durable & Virtually Unlimited:** Provider handles replication internally; no worrying about disks filling up even at **1–50 TB/day**.
- **Metadata vs. Content Split:**
  - **Database stores Metadata + Key:** `user_id`, `post_id`, `timestamp`, `file_size`, `caption`, and a unique **Key/Password** (hash/string).
  - **Object Storage (S3) stores Raw File:** Actual `2 MB` `riya.jpg` mapped to that Key (like a giant Hash Map).
- **Direct Client Upload & Download (Presigned URLs & Chunking):**
  - **Download Flow:** Client asks App Server $\rightarrow$ App Server verifies access & returns the **Key / Presigned URL** $\rightarrow$ Client downloads the file **directly** from S3 (App Server never proxies heavy bytes).
  - **Upload Flow:** Client asks App Server to upload $\rightarrow$ App Server records metadata & returns a **Key / Presigned URL** $\rightarrow$ Client uploads **directly** to S3.
  - **Chunking (Multipart Upload):** Large files are split into chunks (e.g., a `2 MB` photo split into **5 parts of 400 KB**), uploaded in parallel, and reassembled by Object Storage.

### 3. CDNs (Content Delivery Networks — e.g., Akamai)
- **What it is:** Just as **Redis** caches small text/query data, a **CDN** caches **actual heavy files (photos, videos)** on geographically distributed **Edge Servers** (e.g., Kolkata, Delhi, Chennai, Mumbai, New York).
- **Physics Problem Solved:** Cannot beat the speed of light—fetching a `2 MB` file from **Mumbai S3** to **Patna (~2,000 km)** or **USA** adds unavoidable network delay. Serving from a nearby city edge (e.g., **Kolkata** for Patna) cuts latency drastically.
- **How Requests Reach the Nearest Edge (Most CDNs Use Both):**
  1. **GeoDNS:** Identifies the user's geographic location (e.g., Patna) and resolves the domain to the closest CDN edge (Kolkata)—just like asking for "KFC" in Patna gives Patna's KFC address.
  2. **Anycast:** All global CDN edge servers share the **exact same IP address** (e.g., `10.0.x.x`). Internet **routers** automatically route packets to the nearest/fastest edge node.

### 4. Updating Cached CDN Files ("Don't Even Delete" / Versioning)
- **The Problem:** After a creator uploads a `3 GB` YouTube video (`video_1`), it gets cached on CDN edges. If they trim/edit the video later, overwriting `video_1` on S3 still leaves edges serving the stale cached `video_1`.
- **The Fix (File Versioning):** Don't bother telling every global CDN edge to purge `video_1`. Upload the edited copy with a **new Key (`video_2`)** and update the App Server/DB metadata to point to `video_2`.
  - Next user requests `video_2` $\rightarrow$ guaranteed **CDN Cache Miss** $\rightarrow$ CDN fetches fresh `video_2` from S3 and serves it immediately. `[Bonus]` Old `video_1` naturally drops out of CDN edges via TTL/LRU eviction.

---

## Trade-offs & Comparisons

### Storage & Caching Roles
| Component | Stores What? | Primary Strength | Limitation |
| :--- | :--- | :--- | :--- |
| **Database (SQL/NoSQL)** | Structured data + **Media Metadata & Keys** | Querying, indexing, ACID/BASE | Expensive & painful to replicate/shard if bloated with media |
| **Redis (Shared Cache)** | Hot small text / query results (RAM) | Nanosecond reads for app data | Tiny capacity; too expensive for MB/GB media |
| **Object Storage (S3)** | **Origin** raw files (photos, videos) | Ultra-cheap (**₹2/GB**), durable, virtually unlimited | Single-region origin latency; no `JOIN`s/queries |
| **CDN (Edge Servers)** | **Cached copies** of actual media files globally | Millisecond delivery near users; slashes origin load | Stale content if files are overwritten under the same key |

### Pull CDN vs. Push CDN
| Approach | How Files Reach CDN Edges | Best Use Cases |
| :--- | :--- | :--- |
| **Pull CDN** *(Default)* | Edge pulls from S3 Origin on the **first cache miss**, then caches for subsequent users. | Everyday user uploads (Instagram photos, normal YouTube videos). |
| **Push CDN** | Origin **proactively pushes** files to all edges *before* users request them. | Guaranteed traffic spikes: Amazon Prime pushing *Panchayat S5* at **11:58 PM** for a **12:00 AM** drop; Sony pushing **256 GB GTA 6** pre-launch. |

---

## Bottlenecks & Failure Modes
- **Database Bloat from Media:** Putting raw photos/videos in DB causes **99%** dead weight, slowing down backups, replication, and sharding $\rightarrow$ **Fix:** Offload binaries to **S3**; keep only lightweight metadata + keys in DB.
- **Cross-Region Latency:** Single S3 origin (Mumbai) slows down global users (US) due to physical distance $\rightarrow$ **Fix:** Deploy global **CDN Edge Servers** routed via **GeoDNS + Anycast**.
- **Stale Media on CDN Edges:** Editing/replacing a file under the same filename leaves users seeing old cached versions $\rightarrow$ **Fix:** **Versioning**—publish updates under a brand-new key (`v2`) so CDN edges miss and pull the new file automatically.
- **Launch-Day Origin Overload:** Millions clicking a brand-new show/game at midnight causes massive simultaneous CDN misses hitting S3 $\rightarrow$ **Fix:** **Push CDN** pre-warms edges minutes before launch.

---

## 3 Interview Teach-Back Prompts

1. *(Video Homework)* **We replaced our app's `logo.png` yesterday, but some users still see the old logo. Why is this happening, and what is the cleanest fix?**
2. **Why shouldn't your App Server receive a user's `10 MB` photo upload and forward it to S3? How should uploads and downloads be architected instead?**
3. **How does a user in Patna automatically get served from the Kolkata CDN edge instead of Mumbai or Chennai, and when would you choose a Push CDN over a Pull CDN?**

### Answers
1. **Why:** The CDN edge servers (and user browsers) still have the old `logo.png` cached under that exact key/filename and won't fetch the updated file from Origin (S3) until their cache expires. **Cleanest Fix (Versioning / Cache Busting):** Never overwrite cached CDN files under the same name. Upload the new file with a **new key/version** (e.g., `logo_v2.png`) and update the app/DB reference to point to `logo_v2.png`. Every CDN edge will immediately register a cache miss for `logo_v2.png` and pull the fresh logo from S3.
2. Proxying heavy media through App Servers wastes expensive server CPU, RAM, and bandwidth, turning your App Servers into a bottleneck. **Proper Flow:** Use **Direct Uploads/Downloads**—the client requests permission from the App Server, which saves metadata in the DB and returns a unique **Key / Presigned URL**. The client then uploads (using **Chunking / Multipart Upload** in parallel, e.g., `5 x 400 KB` chunks for `2 MB`) or downloads **directly** with Object Storage/CDN.
3. **Nearest Edge Routing:** Achieved using **GeoDNS** (resolves the request to the geographically nearest edge based on user location) and/or **Anycast** (all CDN edges share one IP address, and internet routers automatically route to the closest node). **Push vs. Pull:** Use **Pull CDN** by default for normal user uploads (cached on first miss), and switch to **Push CDN** when massive immediate demand is guaranteed (e.g., pushing a Prime Video premiere at 11:58 PM or a 256 GB game launch like GTA 6 to all edges beforehand).

---

## Quick Revision Diagram

```text
UPLOAD FLOW (Direct + Chunked):
  [ Client Phone ] --(1) Request upload--> [ App Server ] --> [ DB (Saves Metadata + Key) ]
         |         <--(2) Return Key/URL--
         |
         +--(3) Direct Parallel Chunk Upload (e.g., 5 x 400KB)--> [ Object Storage (S3 - Mumbai) ]

DOWNLOAD FLOW (CDN Pull / Push):
  [ User in Patna ] --(GeoDNS / Anycast)--> [ Nearest CDN Edge (Kolkata) ]
                                                |
                         +----------------------+----------------------+
                         | (HIT: Instant)                              | (MISS: Fetch once & cache)
                         v                                             v
                 Return Actual File                       [ S3 Origin (Mumbai) ]
                                                                       ^
  * Push CDN: S3 Origin pre-loads mega-launches (e.g., Panchayat S5 / GTA 6) to ALL edges early.
  * File Update Fix: Upload as new key (logo_v2.png) -> Forces instant CDN miss & fresh fetch.
```
