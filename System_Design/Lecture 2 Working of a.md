# Lecture 2: Working of a System (Networking & Server Basics)

- **Video Link:** [Working Of A System | System Design Course Ep 2](https://www.youtube.com/watch?v=gjwDm_zgj04&list=PLCy4-Mb2upaQ&index=2)
- **Summary:** What actually happens behind the scenes in **< 1 second** when you open an app like Instagram—covering **Client-Server**, **IP Addresses (IPv4)**, **DNS**, **Packets**, **Speed-of-Light Latency**, and **Server Hardware (CPU, RAM, Disk)**.

---

## 30-Second Cheat Sheet
- **Problem it solves:** A phone (`~128 GB` storage) cannot store all of Instagram's or YouTube's data locally, nor can humans memorize numeric machine addresses across the internet.
- **How it works:** Your phone (**Client**) asks **DNS** (`8.8.8.8`) for the nearest server's **IP Address**, sends a **Request**, and reassembles returning **Packets** from the remote **Server** in **< 1 second**.
- **Core trade-off:** Centralizing data on remote servers saves client storage and serves personalized feeds, but introduces **network latency** (bounded by physics/distance) and **hardware memory limits** (fast, small RAM vs. slow, large Disk).
- **When NOT to do it:** Never serve distant users (e.g., Delhi) from a single faraway server (e.g., USA/Alaska), and never let stale/inactive data clog a server's limited **RAM** when it belongs on **Disk**.

---

## Core Concepts & Architecture Flow

### 1. Client-Server & Request-Response Model
- **Client:** Any internet-connected device initiating communication (phone, laptop, smartwatch, smart fridge).
- **Server:** Just a remote computer (like a laptop) storing data and running backend code.
- **Request & Response:** Opening Instagram sends a **Request** (*"Show my feed"*); Instagram's server computes your personalized feed (e.g., dance vs. tech reels) and sends back a **Response**.

### 2. IP Addresses (IPv4)
- Every device on the internet has a unique virtual address (required like **To** and **From** addresses on a physical letter—e.g., Phone: `10.12.0.1`, Instagram: `5.4.200.1`).
- **IPv4 Format:** 4 numeric parts, each ranging from **`0` to `255`** (`256` values each), from `0.0.0.0` to `255.255.255.255` (e.g., `10.7.8.200`).
- **Capacity:** **~4.3 billion** total IPv4 addresses (**IPv6** was introduced later for expansion).

### 3. DNS (Domain Name System — "Phonebook of the Internet")
- Humans easily remember names (*Raju Dhanbad*, `instagram.com`, `chatgpt.com`) but cannot memorize numeric IPs (`5.4.200.1`).
- **How DNS Resolves a Domain:**
  1. Your phone already knows the IP of a **DNS Resolver** by default (e.g., **`8.8.8.8`**).
  2. Phone queries the DNS Resolver for `instagram.com`'s IP address.
  3. DNS returns the **geographically nearest server's IP** (e.g., Delhi or Mumbai instead of the USA/Alaska) to minimize travel delay.

### 4. Packets & Data Transmission
- Data never travels in one giant lump—it is split into small chunks called **Packets** (*Analogy:* A **10-page book** ships as **10 separate 1-page packets**).
- Packets travel across **different routes** and media (**fiber-optic undersea cables**, **routers**, **wireless/radio waves**) and may arrive **out of order** (e.g., Page 5 arrives before Page 2).
- Your phone **reorders and reassembles** all packets into the complete feed before rendering it.

### 5. Inside a Server (CPU, RAM & Disk)
- **CPU (Brain):** Executes application code and computes personalized responses.
- **RAM (Study Desk):** Ultra-fast, **limited** working memory (e.g., `16 GB`). Keeps currently needed data right in front of the CPU—when full, older items (like last week's Networking notes) must be moved back to Disk to make room (foundation of **Caching**).
- **Disk (Bookshelf):** Large, permanent, **slower** long-term storage holding everything.

### 6. End-to-End Request Flow (`< 1 Second`)
1. Tap `instagram.com` $\rightarrow$ Phone asks **DNS Resolver (`8.8.8.8`)** for the domain's IP.
2. DNS returns the **nearest Instagram server IP**.
3. Phone sends **Request** from its IP to Instagram's IP.
4. Server uses **CPU + RAM + Disk** to build your personalized feed.
5. Server splits the feed into **Packets** $\rightarrow$ travels via fiber/routers/wireless $\rightarrow$ Phone **reorders & reassembles** packets $\rightarrow$ Feed loads in **`< 1s`**.

---

## Trade-offs & Comparisons

### Server Hardware Layers
| Component | Everyday Analogy | Role | Speed | Capacity |
| :--- | :--- | :--- | :--- | :--- |
| **CPU** | Brain | Executes code & builds personalized feed | Instant compute | Cores/clock bound |
| **RAM** | Study Desk (`16 GB`) | Holds active/immediate working data | **Very Fast** | **Small / Limited** |
| **Disk** | Bookshelf | Permanent long-term data storage | **Slower** | **Large** |

### Server Placement (Physics / Distance Impact)
| Server Location (for a Delhi User) | Approximate Distance | Network Latency Impact |
| :--- | :--- | :--- |
| **Local (Delhi / Mumbai)** | Local / Regional | Minimal delay (tiny fraction of a second) |
| **Remote (USA / Alaska)** | **~14,000 km** (Delhi $\leftrightarrow$ US) | Noticeable **~0.5s – 2s** delay; unbeatable even at the **speed of light (`3 lakh km/s`)** |

---

## Bottlenecks & Failure Modes
- **Speed-of-Light / Distance Bottleneck:** Even over fiber-optic cables moving near **`3 lakh km/s`**, crossing **`14,000 km`** (Delhi $\leftrightarrow$ USA) takes unavoidable time that neither money nor better code can eliminate $\rightarrow$ **Fix:** Deploy regional servers (India/Delhi/Mumbai) and use **DNS** to route users to the **nearest IP**.
- **Out-of-Order Packet Arrival:** Packets taking different routes across cities/routers arrive scrambled (Page 5 before Page 2) $\rightarrow$ **Fix:** Client device buffers, **reorders**, and **reassembles** packets before displaying content.
- **RAM ("Study Desk") Exhaustion:** Memory-intensive workloads fill limited RAM (`16 GB`) if old data isn't cleared $\rightarrow$ **Fix:** Evict inactive data back to Disk and load only active working sets into RAM.

---

## 3 Interview Teach-Back Prompts

1. *(Video Homework)* **Give one example each of static and dynamic content from YouTube. Which one is easier to serve to crores of users, and why?**
2. **Walk me through step-by-step what happens in `< 1 second` from the moment a user in Delhi taps `instagram.com` to seeing their feed.**
3. **If our backend code is super optimized and running on the fastest servers in the USA, why will users in India still experience noticeable lag?**

### Answers
1. `[Bonus]` **Static Content** (identical for every user, rarely changes): YouTube's **logo, CSS/JS files, video thumbnails, or the video file itself**. **Dynamic Content** (computed uniquely per user): Your **personalized Home Feed**, recommended videos, or live like/comment counts. **Static content is far easier to serve to crores of users** because the exact same file can be cached once on nearby servers/CDNs and reused for everyone, whereas dynamic content forces servers to run per-user CPU/DB queries on every request.
2. (1) The phone queries its default **DNS Resolver (`8.8.8.8`)** to translate `instagram.com` into the **nearest server's IP** (e.g., Delhi/Mumbai). (2) The phone sends a **Request** (containing source & destination IPs) to that server. (3) The server uses its **CPU, RAM, and Disk** to build the user's personalized feed. (4) The response is split into small **Packets** sent across fiber/routers/wireless. (5) The phone **reorders and reassembles** the packets and displays the feed—all in **`< 1 second`**.
3. **You cannot beat physics.** Data travels over fiber-optic cables bounded by the **speed of light (`~3 lakh km/s`)**. Crossing **`~14,000 km`** between India and the USA adds an unavoidable physical delay (~0.5s+ round-trip) that better code or faster CPUs cannot eliminate. The only fix is **reducing physical distance** by placing servers closer to Indian users (e.g., Delhi/Mumbai) and having **DNS** return the nearest server IP.

---

## Quick Revision Diagram

```text
END-TO-END FLOW: WHAT HAPPENS IN < 1 SECOND WHEN YOU OPEN INSTAGRAM

  +---------------------+    (1) "What is IP of instagram.com?"    +-----------------------+
  |   Client (Phone)    | ---------------------------------------> | DNS Resolver (8.8.8.8)|
  |   IP: 10.12.0.1     | <--------------------------------------- | "Internet Phonebook"  |
  +---------------------+    (2) Nearest IP (e.g., Delhi server)   +-----------------------+
          |      ^
 (3) Request     | (5) Packets arrive via Fiber / Routers / Wi-Fi
  (My Feed)      |     (Out of order -> Phone Reorders & Reassembles)
          v      |
  +---------------------------------------------------------------+
  |             Nearest Server (e.g., IP: 5.4.200.1)              |
  |  [ CPU: Brain ]  <-->  [ RAM: Study Desk ]  <-->  [ Disk: Bookshelf ]
  |                        (Fast, Small: 16GB)        (Slower, Permanent)
  +---------------------------------------------------------------+

PHYSICS REALITY CHECK:
  Delhi <---> USA (~14,000 km) @ Speed of Light (3 lakh km/s) = Unavoidable Latency!
  Fix: Deploy regional servers + DNS returns NEAREST server IP.
```
