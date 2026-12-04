# Lecture 1: What is System Design? (HLD vs. LLD, 9 Qualities & Trade-Offs)

- **Video Link:** [The Best Course On System Design in 2026](https://www.youtube.com/watch?v=RNa0Lx4nu80&list=PLCy4-Mb2upaQ&index=1)
- **Summary:** Why **High-Level Design (HLD)** matters in the AI era, why System Design has **no single "right" answer (only trade-offs)**, basic **Client-Server** communication, **HLD vs. LLD**, and the **9 core architectural qualities** every interview evaluates.

---

## 30-Second Cheat Sheet
- **Problem it solves:** Writing syntax-correct code is no longer a differentiator in the AI era—engineers must make architectural decisions that balance conflicting goals (speed, uptime, accuracy, cost) for real-world scale.
- **How it works:** Clarify the use case first, prioritize the right subset of the **9 HLD qualities**, and explicitly defend **trade-offs** rather than aiming for an impossible "perfect" system.
- **Core trade-off:** Improving one dimension (e.g., **Consistency** or **Latency**) forces a compromise on another (e.g., **Availability** or **Cost**) — *there are no perfect answers, only trade-offs*.
- **When NOT to jump ahead:** Never give a canned/memorized architecture immediately in an interview (unlike LeetCode), and never claim you can maximize all 9 qualities (e.g., **100% availability** is impossible).

---

## Core Concepts & Architecture Flow

### 1. Why HLD & The Golden Rule of Trade-Offs
- **Course Scope:** **30 lectures** total (**20–21 HLD concept lectures** + **6–8 real-world case studies** like URL Shortener, Rate Limiter, Shopify-like app, Video Streaming).
- **No Perfect System (*Delhi $\rightarrow$ Patna Analogy*):** You cannot simultaneously get the fastest travel time, lowest cost, and highest comfort. Upgrading a Flight for sleeping comfort (**Business Class**) spikes the price **5x**.
- **Interview Mandate:** Never blurt out an answer first—ask the interviewer what the user's top priority is, then discuss **trade-offs**.

### 2. Basic Internet Model (Client-Server)
- **Machine / Host:** Any digital device connected to the internet (laptop, phone, smartwatch, smart fridge, Google/YouTube servers).
- **Two Roles (*Hotel / Waiter Analogy*):**
  - **Client:** Machine initiating a **Request** for data (customer ordering food).
  - **Server:** Machine returning a **Response** (waiter serving food).
- **Important Response Nuance:** A response isn't always what you expected—a **wrong answer** (ordered egg, got sandwich), a **late answer** (1 hour later), **no response** (timeout), or a **denial** (*"refused to serve"*) are all valid responses.

### 3. The 9 Core Principles / Qualities of High-Level Design (HLD)
1. **Load & Scalability:** How many concurrent/monthly users the system can handle before breaking, and how it grows (e.g., `100` $\rightarrow$ `1,000` users, `1 billion` Instagram users, or expanding a `20`-family building to `40` families by adding floors vs. another building).
2. **Performance (Latency):** Time taken from Request to Response against a target deadline (`1s`, `5s`, `20s`, or `1 hr` depending on use case).
3. **Availability:** Percentage of a **365-day year** the system stays online (`99%`, `99.9%`, `99.99%`, `99.999%`).
   - **100% availability is impossible** (hardware, servers, and CDNs inevitably fail).
   - *Cost of Downtime:* For a company like Amazon doing billions/day, `99%` availability still allows `1%` downtime (**~3+ days/year**), costing **~$3 billion** in lost business.
4. **Reliability & Fault Tolerance:**
   - **Reliability:** Consistently delivering the **correct result** (*ATM Analogy:* an ON ATM is *available*, but dispensing **₹400** when you requested **₹500** is *unreliable*—worse than being shut down).
   - **Fault Tolerance:** System keeps working when individual nodes fail (`1` of `10` servers burns down $\rightarrow$ app stays live; *Cricket Team Analogy:* `1` of `11` players injured $\rightarrow$ team still plays).
5. **Consistency:** Every user sees the **same correct data** (e.g., Pratyush sends **₹100** to Divya $\rightarrow$ `-₹100` from Pratyush AND `+₹100` to Divya; never half-completed).
6. **Durability:** Stored data permanently survives power outages, floods, or fires (if Instagram goes down for 1 hour/day, your **263K followers** must never reset to `0`).
7. **Security:** Protecting the system and user data from leaks, unauthorized access, and hacks.
8. **Cost:** Staying within real business budgets (cannot solve every problem by throwing infinite servers or *"gold tiles on every floor"*).
9. **Maintainability:** Keeping the architecture clean and understandable (avoid *"tangled wires on a desk"* so the company doesn't collapse when one engineer leaves; emphasized even more in LLD).

---

## Trade-offs & Comparisons

### Trade-Offs Illustrated: Delhi $\rightarrow$ Patna Travel Matrix
| Option | Travel Time | Price | Comfort | Choose When Priority Is... |
| :--- | :--- | :--- | :--- | :--- |
| **Flight (Economy)** | **Best** (Fastest) | **Worst** (Costliest) | Medium (Sitting) | Saving time at any cost |
| **Train (3AC)** | Medium | Medium | **Best** (Bed + Sheet) | Comfort / sleeping comfortably |
| **Train (General)** | Medium | **Best** (Cheapest) | **Worst** | Strictly minimizing cost |

### High-Level Design (HLD) vs. Low-Level Design (LLD)
| Dimension | High-Level Design (HLD) | Low-Level Design (LLD / Machine Coding) |
| :--- | :--- | :--- |
| **Building Analogy** | **40-story apartment blueprint** (lifts, water supply to top floor, gates, security room, garden) | **Room-level interior details** (tile design, window bars, wall paint color) |
| **Technical Focus** | System parts (DBs, APIs), how components connect, and data flow | Granular code structure, class/module details |
| **Interview Format** | Architecture planning & trade-off discussion (**no coding**) | Actual coding required |

### Real-World Trade-Offs: Bank (SBI) vs. Instagram
| Quality | Bank (SBI) | Instagram | Why? |
| :--- | :--- | :--- | :--- |
| **Reliability & Consistency** | **Top Priority (Non-negotiable)** | Can be relaxed briefly | Showing `₹500` instead of `₹2,00,000` triggers panic/FIRs; showing `80K` views instead of `90K` briefly harms nobody. |
| **Availability** | **Will go DOWN** (`Server Down`) to protect data | **Top Priority** (keep reels playing) | SBI prefers downtime over half-done transfers; Instagram keeps serving feeds even with minor count lag. |

---

## Bottlenecks & Failure Modes
- **Chasing 100% Availability:** Physically impossible because hardware, servers, and CDNs always fail $\rightarrow$ **Fix:** Define realistic availability targets (`99.9%`–`99.99%`) and build **Fault Tolerance** so losing 1 of 10 machines doesn't take down the entire system.
- **Available but Unreliable System:** Returning wrong outputs under load (like an ATM dispensing ₹400 for a ₹500 request, or an inconsistent bank transfer) destroys user trust faster than downtime $\rightarrow$ **Fix:** For financial/critical apps, prioritize **Consistency & Reliability** over Availability.
- **Unmaintainable ("Tangled Wires") Architecture:** Overly complex, ad-hoc designs become impossible for other engineers to debug or operate if the original author leaves $\rightarrow$ **Fix:** Keep component boundaries clean and cost-justified.

---

## 3 Interview Teach-Back Prompts

1. *(Video Homework)* **For Instagram likes, a UPI payment, and YouTube view counts, which quality matters most and which can be relaxed?**
2. **Explain the difference between Availability and Reliability with a real-world example. When would an engineer deliberately sacrifice Availability?**
3. **Why does your interviewer expect questions about trade-offs before you draw a single component, and how does HLD differ from LLD?**

### Answers
1. - **UPI Payment:** **Consistency, Reliability & Durability** matter most (money must never be half-transferred or lost); **Availability** can be briefly relaxed (better to fail/show server down than corrupt balances).
   - **Instagram Likes:** **Availability & Low Latency** matter most (users want instant interaction and uninterrupted scrolling); immediate **Consistency** can be relaxed slightly (seeing 100 vs. 102 likes briefly is fine).
   - **YouTube View Counts:** **Availability & Scalability** matter most (handling massive concurrent viewers smoothly); immediate **Consistency** can be relaxed (showing `80K` vs. `90K` views for a few minutes causes zero harm).
2. **Availability** means the system is UP and responding (e.g., an ATM screen is ON; no 503 crash). **Reliability** means it consistently returns the **correct** behavior (dispensing ₹500 when you request ₹500, not ₹400). Engineers deliberately sacrifice **Availability** in critical systems like **banking (SBI)** whenever serving a request risks inconsistent or wrong financial data (e.g., failing a transfer cleanly rather than deducting without crediting).
3. Because there is **no universally "best" system**—optimizing one metric (like speed or comfort) hurts another (like cost). Asking which of the **9 qualities** matter most anchors every design choice to the business use case. **HLD** defines the macro blueprint (major components like DBs/APIs, connections, and scaling—like designing a 40-story building's layout), whereas **LLD (Machine Coding)** dives into granular code-level implementation (like picking room tiles and paint).

---

## Quick Revision Diagram

```text
1. INTERNET BASICS:
   [ Client (Phone / Laptop) ] --- Request ("Show feed") ---> [ Server (Remote Machine) ]
                               <-- Response (Data / Delay / Error / Denial) ---

2. THE 9 HLD QUALITIES (Interview Clarification Checklist):
   +-----------------------------------------------------------------------+
   | 1. Load & Scalability   2. Performance (Latency)   3. Availability    |
   | 4. Reliability & Fault Tolerance   5. Consistency  6. Durability      |
   | 7. Security             8. Cost                    9. Maintainability |
   +-----------------------------------------------------------------------+
                                     |
                      "No Perfect Answers — Only Trade-Offs!"
                                     |
              +----------------------+----------------------+
              v                                             v
     [ Bank / SBI / UPI ]                        [ Instagram / YouTube ]
     Priority : Consistency & Reliability        Priority : Availability & Latency
     Relax    : Availability (Server Down OK)    Relax    : Exact real-time counts
```
