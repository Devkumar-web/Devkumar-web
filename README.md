<div align="center">

# Dev Kumar

### M.Tech Computer Science @ IIIT Bangalore · Backend & Systems Engineering

**I build dependable software by understanding how systems behave under failure, load, and real-world constraints.**

[![Portfolio](https://img.shields.io/badge/Portfolio-Visit-111827?style=for-the-badge&logo=vercel&logoColor=white)](https://dev-portfolio-delta-six.vercel.app/)
[![Resume](https://img.shields.io/badge/Resume-PDF-374151?style=for-the-badge&logo=googledrive&logoColor=white)](https://drive.google.com/file/d/12iyX98qthmGT-vf0R3WulWh8KXZa9qT-/view?usp=sharing)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/here-is-dev007/)

<img src="https://komarev.com/ghpvc/?username=devkumar-web&label=Profile%20views&color=64748b&style=flat-square" alt="Profile views" />
<img src="https://img.shields.io/github/followers/Devkumar-web?label=Followers&style=flat-square&color=64748b" alt="GitHub followers" />

</div>

---

## About

I’m a postgraduate Computer Science student at **IIIT Bangalore**, focused on **backend engineering, systems programming, and infrastructure**. My work centers on building software that remains correct when processes crash, requests are retried, storage becomes unreliable, or workloads arrive under deadlines.

I primarily work with **C, C++, and Linux**, and also build services and applications with Java, Python, and TypeScript. I value clear system boundaries, explicit failure handling, reproducible tests, and measurements that support engineering decisions.

- 🎓 M.Tech in Computer Science and Engineering, IIIT Bangalore
- 💻 Primary languages: C++ and C; working with Java, Python, and TypeScript
- ⚙️ Focus areas: Linux systems, concurrency, durable storage, backend services, and performance
- 🧠 Core interests: Operating Systems, Data Structures & Algorithms, Computer Networks, DBMS, and System Design
- 📫 Contact: **[devkrajput498@gmail.com](mailto:devkrajput498@gmail.com)**

---

## Selected Engineering Projects

These projects represent the engineering problems I have spent the most time designing, implementing, testing, and documenting.

### 1. [SvcGuard — Linux Service Supervisor](https://github.com/Devkumar-web/svcguard)

**C17 · Linux · POSIX · Process Supervision · Watchdogs**

A Linux daemon that supervises foreground services and recovers eligible workers after failures, while respecting operator-initiated stops.

- Supports up to **32 configured foreground services** with process-only, fixed-timeout, and adaptive monitoring policies.
- Implements controlled shutdown, graceful termination with escalation, restart handling, and operator commands.
- Host verification covers **342,732 deterministic lifecycle traces**, watchdog boundaries, process behavior, and recovery scenarios.
- Includes an AArch64 Buildroot and QEMU workflow for embedded-Linux evaluation.

[Repository and technical documentation](https://github.com/Devkumar-web/svcguard)

### 2. [LedgerForge — Fault-Tolerant Banking Engine](https://github.com/Devkumar-web/fault-tolerant-banking-engine)

**C11 · Linux/POSIX · TCP/IP · UNIX Sockets · Write-Ahead Logging · File Locking**

A crash-resilient transaction engine designed to preserve transaction correctness across process failures and uncertain client responses.

- Uses a **write-ahead journal** and startup roll-forward recovery for interrupted transactions.
- Persists request identities and outcomes so retries do not apply the same financial operation twice.
- Uses ordered POSIX record locks to coordinate concurrent account updates and avoid lock-order deadlocks.
- Includes a versioned account-file format with explicit byte layout and CRC-32 integrity checks.
- Latest documented test result: **29 passed, 0 failed, 0 skipped** in Debug, Release, and sanitizer modes. Leak detection was disabled for the sanitizer run.

[Repository and technical documentation](https://github.com/Devkumar-web/fault-tolerant-banking-engine)

### 3. [Replicated Build Cache for Bazel](https://github.com/Devkumar-web/Replicated-Build-Cache-for-Bazel)

**Java 21 · Spring Boot · SQLite · Docker Compose · Bazel Remote Cache**

A replicated artifact cache that lets clean Bazel workers reuse build outputs while detecting and recovering from storage-copy failures.

- A gateway maintains the action catalog in SQLite; **three storage nodes hold two verified copies** of each artifact.
- Detects corrupted or missing replicas, repairs artifacts, and evicts entries within a configured byte budget.
- The offline fault demonstration exercises volume replacement, replica corruption, gateway restart, and storage pressure.
- Includes a real Bazel remote-cache workflow and reproducible build/eviction experiments.

[Repository and technical documentation](https://github.com/Devkumar-web/Replicated-Build-Cache-for-Bazel)

### 4. [Deadline-Aware Embedding Server](https://github.com/Devkumar-web/deadline-aware-embedding-server)

**C++17 · Python · ONNX Runtime · CPU Inference · Scheduling · Benchmarking**

An inference service that studies how batching policies affect the number of sentence-embedding requests completed before their deadlines.

- Separates a Python HTTP gateway and tokenization layer from a C++ worker responsible for scheduling, tensor construction, inference, and pooling.
- Runs a pinned ONNX export of the all-MiniLM-L6-v2 model on CPU.
- Uses an open-loop load generator that measures latency from scheduled request arrival to the final response byte.
- Includes deterministic scheduler tests, overload/recovery checks, holdout experiments, and batch-cap sensitivity evaluation.

[Repository and technical documentation](https://github.com/Devkumar-web/deadline-aware-embedding-server)

---

## Additional Projects

| Project | What it demonstrates |
|---|---|
| [PrepWise](https://github.com/Devkumar-web/Prep-Wise) · [Live demo](https://prep-wise-lovat.vercel.app/) | AI-assisted voice interview practice using Next.js, TypeScript, Vapi, Gemini, Firebase Authentication, and Firestore. |
| [Pie-Chat](https://github.com/Devkumar-web/pie-chat) | Real-time chat application built with Next.js, Clerk authentication, and GetStream. |
| [Custom Chess Game](https://github.com/Devkumar-web/Custom-Chess-Game) | Browser-based multiplayer chess with customizable rules and real-time updates. |
| [Linux System Programming](https://github.com/Devkumar-web/linux-system-programming) | Hands-on work with Linux processes, files, signals, IPC, synchronization, and sockets. |
| [ALGO-JOURNEY](https://github.com/Devkumar-web/ALGO-JOURNEY) | C++ implementations and practice for Data Structures & Algorithms. |

---

## Technical Skills

| Area | Technologies and concepts |
|---|---|
| **Languages** | C, C++, Java, Python, JavaScript, TypeScript |
| **Systems & low-level** | Linux, POSIX APIs, process management, signals, IPC, pipes, shared memory, semaphores, sockets, concurrency |
| **Backend & infrastructure** | Spring Boot, Node.js, Express, HTTP services, TCP/IP, Bazel remote caching, Docker Compose |
| **Storage & databases** | SQLite, MySQL, MongoDB, Firebase Firestore, file locking, write-ahead logging, transaction recovery |
| **AI / inference** | ONNX Runtime, sentence embeddings, batching and deadline-aware scheduling |
| **Web development** | React, Next.js, Tailwind CSS, Firebase, Clerk, GetStream |

## Computer Science Foundations

- **Data Structures & Algorithms:** arrays, trees, graphs, heaps, greedy algorithms, dynamic programming, binary search, and segment trees
- **Operating Systems:** processes, threads, scheduling, synchronization, virtual memory, and resource management
- **Computer Networks:** TCP/IP, sockets, connection handling, and protocol design
- **Database Systems:** relational modeling, transactions, consistency, indexing fundamentals, and durable storage
- **System Design:** API design, concurrency, failure handling, scalability, and component trade-offs

---

## Coding Profiles

<div align="center">

[![LeetCode](https://img.shields.io/badge/LeetCode-Profile-FFA116?style=for-the-badge&logo=leetcode&logoColor=black)](https://leetcode.com/devnoobishere)
[![CodeChef](https://img.shields.io/badge/CodeChef-Profile-5B4638?style=for-the-badge&logo=codechef&logoColor=white)](https://www.codechef.com/users/dev_peace_42)
[![HackerRank](https://img.shields.io/badge/HackerRank-Profile-2EC866?style=for-the-badge&logo=hackerrank&logoColor=white)](https://www.hackerrank.com/devkrajput498)
[![GeeksforGeeks](https://img.shields.io/badge/GeeksforGeeks-Profile-2F8D46?style=for-the-badge&logo=geeksforgeeks&logoColor=white)](https://auth.geeksforgeeks.org/user/devkrajmm1k)
[![Codolio](https://img.shields.io/badge/Codolio-Coding%20Profile-475569?style=for-the-badge)](https://codolio.com/profile/devkumar_)

</div>

---

## GitHub Activity

<div align="center">

<img width="49%" src="https://github-stats-extended.vercel.app/api?username=devkumar-web&show_icons=true&hide_border=true&theme=transparent" alt="GitHub statistics" />
<img width="49%" src="https://github-stats-extended.vercel.app/api/top-langs/?username=devkumar-web&layout=compact&hide_border=true&theme=transparent" alt="Most used languages" />

<br/><br/>

<img width="65%" src="https://streak-stats.demolab.com?user=devkumar-web&hide_border=true" alt="GitHub contribution streak" />

</div>

---

## Connect

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Dev%20Kumar-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/here-is-dev007/)
[![Email](https://img.shields.io/badge/Email-Get%20in%20touch-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:devkrajput498@gmail.com)
[![Portfolio](https://img.shields.io/badge/Portfolio-Engineering%20Work-111827?style=for-the-badge&logo=vercel&logoColor=white)](https://dev-portfolio-delta-six.vercel.app/)

*Interested in backend, systems, and infrastructure engineering.*

</div>
