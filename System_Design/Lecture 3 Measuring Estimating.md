# Lecture 3: Measuring & Estimating a System (Back-of-the-Envelope Calculations)

- **Video Link:** [Measuring A System | System Design Course Lecture 3](https://www.youtube.com/watch?v=Dhkli6PCAs4&list=PLCy4-Mb2upaQ&index=3)
- **Summary:** How to kick off any system design interview by sizing **Latency, Throughput (QPS/RPS), Bandwidth, Peak Traffic, Workloads, and Percentiles ($P_{95}/P_{99}$)** using quick **Back-of-the-Envelope** math before drawing a single architecture box.

---

## 30-Second Cheat Sheet
- **Problem it solves:** Jumping straight into drawing boxes without knowing system scale causes either **Overspending** (buying massive infra for tiny traffic) or **Under-engineering** (servers crashing during real-world traffic spikes).
- **How it works:** Estimate rough daily users, requests, data sizes, and **3x Peak Load** using simple rounded math to derive required **Throughput (RPS)**, **Bandwidth (bps)**, **Servers**, and **Storage**.
- **Core trade-off:** Trades **exact mathematical precision** for **fast, order-of-magnitude clarity**—rough numbers (`86,400` $\rightarrow$ `1,00,000`, `1024` $\rightarrow$ `1000`) guide architecture choices without wasting interview time.
- **When NOT to use it:** Never waste interview time fighting the interviewer over assumptions or calculating exact decimals—every input is an assumption; state it, compute fast, and adapt immediately if they change a number.

---

## Core Concepts & Architecture Flow

### 1. Why Scale Demands Measurement First
- A Hotstar clone on your laptop and real `hotstar.com` have the exact same functionality—the only difference is **Scale** (*building 1 brick room vs. a multi-story apartment requires civil engineering*).
- **Interview Rule:** When asked *"Design WhatsApp"*, **never** start drawing servers immediately. First clarify user count, latency expectations, peak load, and server sizing via **Back-of-the-Envelope Calculations**.

### 2. The 5 Core System Metrics
1. **Latency:** Time taken for **1 user** to get a response after sending a request.
   - `< 100 ms` = Top-tier / Imperceptible (`1 s = 1,000 ms`, so `100 ms` = 1/10th sec).
   - `100 – 300 ms` = Very good (still barely noticeable).
   - `1,000 ms (1 s)` = Noticeable pause.
   - `> 1 s (2–3 s)` = Bad UX; users abandon the app (people skip reels in 3 seconds).
2. **Throughput (RPS / QPS):** Maximum **count of requests per second** the system must handle (e.g., 2 crore active users sending requests in 1 second $\rightarrow$ throughput $\ge$ 2 crore RPS).
3. **Bandwidth:** Volume of **data transferred per second**, measured in **bits per second (bps)** ($1\text{ Byte} = 8\text{ bits}$).
   - *Formula:* $\text{Bandwidth} = \text{Throughput (RPS)} \times \text{Avg Request Size (bits)}$
   - *Example:* `50 RPS` $\times$ `10 bits/req` = `500 bps`.
4. **Normal vs. Peak Traffic:** Traffic is never flat (mock interviews quiet at 6 AM, busy at 8 PM; Hotstar `10 RPS` normal vs. `100 RPS` India–Pakistan match).
   - **Rule of Thumb:** Always design for **Peak Traffic = $3\times$ Normal Traffic** (or ask the interviewer if they want `3x`, `5x`, or `10x`).
5. **Percentiles ($P_{95}, P_{99}$) vs. Average Latency:**
   - Averages lie by hiding slow outliers.
   - *Example (100 users):* `90` users get `50 ms`, `10` users get `2,000 ms (2 s)`.
     - **Average** = $\frac{90 \times 50 + 10 \times 2000}{100} = 245\text{ ms}$ (looks "Very Good", hiding that **1 in 10 users**—or **1 crore out of 10 crore**—has terrible UX).
     - **Percentiles:** Sort all 100 latencies $\rightarrow$ **$P_{95}$ = `2,000 ms`**, **$P_{99}$ = `2,000 ms`** (exposes the real 2-second tail latency).
   - *College Placement Analogy:* 9 students get `3 LPA` and 1 gets `2 Cr` $\rightarrow$ Average looks like `18–19 LPA`, while the percentile reveals `3 LPA`.

### 3. Worked Back-of-the-Envelope Example: Sizing WhatsApp
- **Assumptions:** `50 crore` ($50 \times 10^7$) DAU | `40` messages/user/day | `90%` text (`36` msgs $\times$ `200 B`) + `10%` photos (`4` msgs $\times$ `200 KB`, using rounded `1 KB = 1,000 B`) | `1 day = 86,400 s` (rounded to `1,00,000 s` for mental math).
- **Throughput (Avg RPS):**
  $$\text{Avg RPS} = \frac{50 \times 10^7 \times 40}{86,400} \approx \frac{2,000 \times 10^7}{10^5} = 2,00,000\text{ RPS} \text{ (2 lakh RPS)}$$
- **App Servers Needed** *(assuming 1 AWS server handles `1,000 RPS`)*:
  $$\text{Servers} = \frac{2,00,000\text{ RPS}}{1,000\text{ RPS/server}} = 200\text{ servers}$$
- **Bandwidth (bps):**
  $$\text{Daily Bytes/User} = (36 \times 200\text{ B}) + (4 \times 200 \times 10^3\text{ B})$$
  $$\text{Avg Bandwidth (bps)} = \frac{\text{Daily Bytes/User} \times 50 \times 10^7}{86,400} \times 8\text{ bits/Byte}$$
  *(Multiply by **$3\times$** for **Peak Bandwidth**).*
- **Storage Sizing:** $\text{Storage Servers} = \frac{\text{Daily Storage Needed}}{\text{Capacity per Server}}$ *(e.g., `10 GB / 1 GB = 10 servers`)*.

---

## Trade-offs & Comparisons

### Latency Numbers Every Engineer Should Know (Rough Estimates)
| Operation / Layer | Approximate Latency | Engineering Takeaway |
| :--- | :--- | :--- |
| **RAM Read** | `~100 ns` ($10^{-9}\text{ s}$) | Ultra-fast $\rightarrow$ basis for **Caching** |
| **SSD Read** | `~100 µs` ($10^{-6}\text{ s}$) | 1,000x slower than RAM |
| **HDD (Hard Disk) Read** | `~10 ms` ($10^{-3}\text{ s}$) | Slow; hitting disk repeatedly kills latency |
| **Network: Bengaluru $\rightarrow$ Mumbai** (`~500 km`) | `~20 ms` | Fast regional hop |
| **Network: Bengaluru $\rightarrow$ USA** | `~200 ms` (10x regional) | Physics/speed-of-light limit $\rightarrow$ basis for **CDNs** |

### Workload Classification (Read vs. Write Ratio)
| Workload Type | Primary Action | Examples from Lecture |
| :--- | :--- | :--- |
| **Read-Heavy** | Users mostly fetch/consume content | **YouTube** (10% creators, 90% viewers), **Instagram** (watching reels) |
| **Balanced** | Users read and write roughly equally | **WhatsApp** (full-duplex two-way messaging) |
| **Write-Heavy** | Continuous incoming data streams | **Uber** (every driver sends GPS every **5 s**), **Zomato** live order tracking |

### Estimation Pitfalls
| Mistake | Example | Root Cause |
| :--- | :--- | :--- |
| **Overspending** | Buying `10` AWS servers (₹1 Cr each) for a `200–500` student college website | Ignored low DAU/RPS (could run on 1 laptop/free Postgres) |
| **Under-engineering** | Hosting Hotstar on 1 laptop $\rightarrow$ burns down when **40 crore** users watch Kohli vs. Pakistan | Ignored massive concurrent peak traffic |

---

## Bottlenecks & Failure Modes
- **Designing for Average Instead of Peak Traffic:** Provisioning servers for normal daily averages causes crashes during sudden spikes (e.g., **IRCTC crashing at 10 AM Tatkal** or Hotstar during an India–Pakistan match) $\rightarrow$ **Fix:** Size infrastructure for **$3\times$ Peak Traffic** (or higher per interviewer specs).
- **Average-Latency Blindness:** Relying on mean latency masks severe degradation for a massive slice of users (e.g., `245 ms` average hides **1 crore** angry users waiting `2 seconds`) $\rightarrow$ **Fix:** Track and optimize **$P_{95}$ and $P_{99}$ tail latency**.
- **Unbeatable Physical Distance (Speed of Light):** Hosting a single server in the **USA** forces a minimum **`~200 ms` network floor** for Indian users regardless of code optimization or hardware spend $\rightarrow$ **Fix:** Place servers/CDNs geographically close to users (e.g., Mumbai = `~20 ms`).

---

## 3 Interview Teach-Back Prompts

1. *(Video Homework)* **Instagram has 50 crore daily users and each opens 20 posts a day. What is the average QPS, and what should you plan for at peak?**
2. **Your monitoring dashboard shows an average API latency of `245 ms`, which meets your `< 300 ms` goal, yet customer complaints are spiking. Why might this happen, and which metric exposes it?**
3. **What is the exact difference between Throughput and Bandwidth, and how do both numbers change when you move from a text-only chat app to a photo-sharing app?**

### Answers
1. **Step-by-step calculation:**
   - **Total Daily Requests:** $50\text{ crore} \times 20 = 50 \times 10^7 \times 20 = 10^{10}$ requests/day (**1,000 crore / 10 billion**).
   - **Average QPS:**
     - *Exact:* $\frac{10^{10}}{86,400} \approx \mathbf{1,15,741\text{ QPS}}$ ($\approx 1.16\text{ lakh QPS}$).
     - *Quick Mental Rounding ($86,400 \approx 10^5$):* $\frac{10^{10}}{10^5} = \mathbf{1,00,000\text{ QPS}}$ (**1 lakh QPS**).
   - **Peak QPS ($3\times$ rule of thumb):**
     - *Exact:* $1,15,741 \times 3 \approx \mathbf{3,47,222\text{ QPS}}$ ($\approx 3.5\text{ lakh QPS}$).
     - *Quick Mental Rounding:* $1,00,000 \times 3 = \mathbf{3,00,000\text{ QPS}}$ (**3 lakh QPS**).
2. **Averages hide tail-latency outliers.** If `90%` of users get `50 ms` and `10%` wait `2,000 ms (2 s)`, the mathematical average is `245 ms`—looking healthy while **1 in 10 users** (1 crore out of 10 crore) suffers an unusable 2-second delay. Tracking **$P_{95}$ and $P_{99}$ percentiles** immediately surfaces the `2,000 ms` latency so you can fix it.
3. **Throughput (RPS/QPS)** measures the **count of requests per second**, whereas **Bandwidth (bps)** measures the **total volume of data per second** ($\text{RPS} \times \text{avg size in bits}$). Switching from `200 B` text messages to `200 KB` photos can keep **Throughput identical** (same number of requests), while **Bandwidth explodes by 1,000x** due to payload size.

---

## Quick Revision Diagram

```text
SYSTEM SIZING PIPELINE (Start Every Interview Here!)

  [ 1. Clarify Assumptions ]     --> DAU, Requests/User/Day, Payload Size (Text vs Photo), Read/Write Ratio
                |
                v
  [ 2. Compute Avg Load ]        --> Throughput (RPS) = (DAU * Reqs/Day) / 86,400 (round to 10^5)
                                 --> Bandwidth (bps)  = RPS * Avg_Bytes * 8
                |
                v
  [ 3. Apply Peak Multiplier ]   --> Peak Load = 3x Average (prevents IRCTC Tatkal / IPL crashes)
                |
                v
  [ 4. Derive Infra & Targets ]  --> App Servers = Peak RPS / Capacity per Server (e.g., 1,000 RPS)
                                 --> Track P95 / P99 Latency (NOT Average!) -> Target < 100-300 ms

LATENCY LADDER (Why Architecture Exists):
  RAM (~100 ns)  <<  SSD (~100 us)  <<  HDD (~10 ms)  <  Regional Net (~20 ms)  <<  Cross-Continent (~200 ms)
  [--> Caching]                                                                     [--> CDNs / Multi-Region]
```
