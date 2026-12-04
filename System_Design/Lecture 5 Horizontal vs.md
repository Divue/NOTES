# Lecture 5: Horizontal vs. Vertical Scaling, Stateless Servers & Load Balancers

- **Video Link:** [Horizontal vs Vertical Scaling | System Design Free Course](https://www.youtube.com/watch?v=6JjFSJK0Y_w&list=PLCy4-Mb2upaQ&index=5)
- **Summary:** How to scale systems from **10 users to 10 crore (100M) users** using **Vertical vs. Horizontal Scaling**, why horizontal scaling requires **Stateless Servers (Cookies + Shared Store)**, and how **Load Balancers** distribute traffic, run **Heartbeats**, and secure backend machines.

---

## 30-Second Cheat Sheet
- **Problem it solves:** A single server handles 10 users fine (like 1 room holding 3–4 people), but collapses when traffic scales toward 10 crore users (requiring an apartment of rooms).
- **How it works:** Either upgrade to a **bigger machine** (**Vertical Scaling**) or add **more identical machines** behind a **Load Balancer** with **Stateless** app code (**Horizontal Scaling**).
- **Core trade-off:** **Vertical** is dead simple (zero code changes) but hits a hardware ceiling with **exponential cost** and **downtime**; **Horizontal** gives **linear cost**, **unlimited scale**, and **zero downtime**, but adds **Load Balancer** and **Stateless architecture** complexity.
- **When NOT to use it:** Don't jump straight to **Horizontal Scaling** for an early startup (2x–3x load) where Vertical suffices, and avoid horizontal scaling (**Sharding**) on **Databases** until vertical scaling becomes physically or financially impossible.

---

## Core Concepts & Architecture Flow

### 1. Vertical vs. Horizontal Scaling (*Gym Analogy*)
- Need to lift **40 kg** when one kid lifts **20 kg**:
  - **Vertical Scaling (Scale Up):** Send the kid to the gym to grow stronger $\rightarrow$ **Bigger Server** (more CPU, RAM, Disk).
  - **Horizontal Scaling (Scale Out):** Bring another identical kid (or 3–4 kids) side-by-side $\rightarrow$ **More Servers** (`C1, C2, C3...`) running identical code.
- **Interview Escalation Rule:**
  1. **Early Stage (2x–3x load):** Start **Vertical** (simple, fast).
  2. **Cost/Ceiling Hit:** Move to **Horizontal**.
  3. **Big Tech Reality (Hybrid):** Vertically scale machines first, then horizontally replicate those powerful machines.
  4. **Databases:** Prefer **Vertical Scaling** as long as possible (even up to huge cloud bills) because splitting user rows across machines (**Sharding**, e.g., `3 + 4 + 3` users across 3 DBs) is far more complex than scaling stateless app servers.

### 2. Stateful vs. Stateless Servers & Cookies
- **What is State?** User/request context (User ID, login status, shopping cart items like a ₹65,000 Dell laptop).
- **How Login & Cookies Work:**
  1. User logs in once with username & password $\rightarrow$ Server authenticates and creates a **Session ID** (e.g., `abx...`, valid for **2–10 days**—like a security guard remembering your registration for 1–2 months).
  2. Server sends that Session ID to the browser (Chrome) as a **Cookie**.
  3. Browser attaches the **Cookie** to every future request so the user stays logged in without re-entering credentials.
- **Stateful Server Problem (*3-Hotel Analogy*):** Each server saves cookies/cart state in its **own local RAM/Disk**.
  - You sign up & add a Dell laptop to cart on `C1` (eat at **Ram Hotel**), then your payment request lands on `C2` (walk into **Shyam Hotel** to pay ₹720). `C2` has no record of you and rejects the request.
- **Stateless Server Fix:** App servers (`C1, C2, C3`) store **zero user state locally**. All sessions/cookies/carts live in an external **Shared Store** (`[Bonus]` e.g., **Redis**). Any server can handle any step—order on `C1`, eat on `C2`, pay on `C3` by checking the central shared store.

### 3. Load Balancer (LB): 4 Core Responsibilities
Sits in front of horizontally scaled servers (`C1, C2, C3`)—users only talk to the LB, never directly to app servers:
1. **Traffic Distribution:** Spreads millions of incoming user requests across backend servers using balancing algorithms.
2. **Health Checks (Heartbeat):** Pings every server every **5–10 seconds** (*"Are you okay?"*). If `C1` misses **3 consecutive replies**, LB marks `C1` dead and stops routing traffic to it.
3. **Dynamic Scaling (Add / Remove):** Register a new machine (`C4`) seamlessly—LB immediately includes it in heartbeats and traffic distribution with zero downtime.
4. **Security (Public IP vs. Private IP):**
   - **Load Balancer** = **Public IP** (Apartment Society's **Main Gate**).
   - **Backend Servers (`C1, C2, C3`)** = **Private IPs** (Individual **House Addresses**).
   - Attackers only see the Main Gate (LB) and cannot reach or discover backend server IPs directly.

### 4. Load Balancing Algorithms
- **Round Robin (Card Dealing):** Routes sequentially (`Req 1 -> C1`, `Req 2 -> C2`, `Req 3 -> C3`, `Req 4 -> C1`...).
- **Load-Based (Connection / Request-Based):** Routes to whichever server is currently **freest** (*3 cooks analogy:* Chai vs. Paratha vs. 7-Course Meal $\rightarrow$ give the next order to the Chai cook who finishes first).
- **Weighted Round Robin:** Assigns traffic ratios when hardware specs differ (e.g., `C1 = 8 GB RAM`, `C2 = 128 GB`, `C3 = 1 TB` $\rightarrow$ weights `1 : 2 : 3`; out of every **6 requests**, `1` goes to `C1`, `2` to `C2`, `3` to `C3`).
- **Hash-Based / Rule-Based:** Deterministically maps requests via a hash (e.g., `17 % 10 = 7`, `27 % 10 = 7`, `13 % 10 = 3` using `User_ID`, IP, or port) or pre-decided request-type rules (`/video -> C1`, `/payment -> C2`, `/order -> C3`).

---

## Trade-offs & Comparisons

### Vertical Scaling vs. Horizontal Scaling
| Parameter | Vertical Scaling (Scale Up) | Horizontal Scaling (Scale Out) |
| :--- | :--- | :--- |
| **Core Action** | **Bigger server** (upgrade CPU/RAM/Disk) | **More servers** (`C1, C2, C3...`) in parallel |
| **Code Changes** | **None** (cloud provider handles upgrade) | **Required** (must refactor to **Stateless**) |
| **Cost Curve** | **Exponential** (very expensive at high specs) | **Linear** (`1` unit = ₹10 $\rightarrow$ `2` units = ₹20) |
| **Hardware Limit** | **Hard ceiling** (e.g., max 200 kg / 1 TB RAM) | **Virtually unlimited** (1 to 10,000+ machines) |
| **Downtime** | **Yes** (stop old server $\rightarrow$ copy $\rightarrow$ start big server) | **Zero downtime** (add 5th server while 4 run) |
| **Complexity** | Low (simple) | High (needs **Load Balancer** + **Shared State**) |

### Load Balancing Algorithms
| Algorithm | How It Routes | Best For | Key Weakness |
| :--- | :--- | :--- | :--- |
| **Round Robin** | Cyclic (`C1 -> C2 -> C3 -> C1`) | Identical servers & uniform, lightweight requests | Blind to load—overloads a server stuck on heavy jobs |
| **Weighted Round Robin** | Ratio-based (`1 : 2 : 3` per 6 reqs) | Mixed hardware specs (8 GB vs. 128 GB vs. 1 TB) | Still ignores real-time heavy vs. light request mix |
| **Load-Based / Least Connections** | Picks the server with lowest active load | Mixed light & heavy requests (clicks + video/payments) | Requires tracking active load/connections per server |
| **Hash-Based / Rule-Based** | Deterministic (`hash(info)` or `/route` rules) | Dedicated routing by user ID, IP, or request type | Ignores server load; hot routes can overload one node |

---

## Bottlenecks & Failure Modes
- **Stateful Routing / Sticky-Session Overload:** Pinning a heavy user (e.g., Pratyush making **2,000 requests/day**) strictly to `C1` causes `C1` to crowd and queue up while `C2` and `C3` sit idle; if `C1` catches fire, the user loses their session and must log in again $\rightarrow$ **Fix:** Make servers **Stateless** with a **Shared Session Store**.
- **Round Robin Heavy-Request Overload:** Because requests vary wildly (light back-button click / *"Shah Rukh Khan's age"* vs. heavy video processing, payments, or generating a full game draft), Round Robin blindly pushes traffic onto `C1` at **99% CPU** while `C2` sits at **40%** $\rightarrow$ **Fix:** Switch to **Load-Based / Least Connections** routing.
- **Dead Backend Server:** A crashed server keeps dropping requests if traffic still routes to it $\rightarrow$ **Fix:** **Heartbeat Health Checks** every **5–10s** remove any server failing **3 consecutive checks**.
- `[Bonus]` **Load Balancer SPOF:** If the single LB dies, all backend servers become unreachable $\rightarrow$ **Fix:** Deploy a standby/redundant LB with **Active-Passive Failover** (covered in Ep. 4).

---

## 3 Interview Teach-Back Prompts

1. *(Video Homework)* **Your servers handle a mix of quick page loads and long video uploads. Should you use Round Robin or Least Connections, and why?**
2. **Why does Horizontal Scaling break user logins and shopping carts if your servers are Stateful, and why isn't pinning a user to one server (Sticky Sessions) a good long-term fix?**
3. **An interviewer asks: *"Our app traffic just tripled—will you scale vertically or horizontally?"* How should you answer for App Servers vs. Databases?**

### Answers
1. **Use Least Connections (Load-Based), NOT Round Robin.** Round Robin deals requests blindly in sequence (`C1 -> C2 -> C3`) regardless of how heavy each job is—so a server tied up processing several long video uploads (hitting **99% CPU**) will keep receiving more traffic while another server handling quick page loads sits idle at **40%**. **Least Connections / Load-Based** checks which server is currently freest and routes incoming requests there, preventing overload.
2. In a **Stateful** design, `C1` stores the user's login cookie/session and cart in its own local RAM. When the Load Balancer sends the next request (e.g., checkout/payment) to `C2`, `C2` has no record of that user and rejects it or forces a re-login. Pinning the user to `C1` (**Sticky Sessions**) fails because (a) heavy users overload `C1` while `C2`/`C3` stay idle, and (b) if `C1` crashes, the user's session is lost. **Fix:** Move cookies/sessions to an external **Shared Store** so every app server is **Stateless**.
3. **App Servers:** For an early **2x–3x** traffic jump, start with **Vertical Scaling** (zero code changes, fast). Once vertical costs spike exponentially or hit hardware ceilings (or zero-downtime scaling is needed), switch to **Horizontal Scaling** (Stateless servers + Load Balancer)—and at large scale, use a **Hybrid** (horizontally replicate vertically scaled machines). **Databases:** Stick to **Vertical Scaling** as long as possible, because horizontal DB scaling (**Sharding**) adds massive operational complexity and should be delayed until vertical limits are exhausted.

---

## Quick Revision Diagram

```text
HORIZONTAL SCALING + STATELESS ARCHITECTURE

                    [ User / Browser ]
                    (Attaches Cookie)
                            |
                            v
               +-------------------------+
               |   Load Balancer (LB)    |  <-- Public IP ("Society Main Gate")
               |  - Spread Traffic       |      Algos: Round Robin | Weighted RR |
               |  - Heartbeat (5-10s)    |             Least Load  | Hash/Rule-Based
               |  - Add/Remove Nodes     |      (3 missed beats => mark server DEAD)
               +-------------------------+
                 /          |          \
                v           v           v
            [  C1  ]    [  C2  ]    [  C3  ]  <-- Private IPs ("House Addresses")
            (Stateless) (Stateless) (Stateless)   (Zero local session/cart state)
                \           |           /
                 v          v          v
               +-------------------------+
               |   Shared Session Store  |  <-- Central Cookie / Session / Cart State
               +-------------------------+      (Any server can serve any step!)
```
