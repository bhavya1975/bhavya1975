# Hi there, I'm Bhavya Surati! 👋

### [Bhavya's Portfolio](https://portfolio-lake-six-21.vercel.app/)
### Full-Stack Developer & Competitive Programmer

Passionate about building robust web applications, data-driven backends, and optimizing system logic. I love solving complex algorithmic challenges and translating ideas into clean, efficient code.

---
## 🛠️ Skills & Technologies

<p align="left">
  <img src="https://img.shields.io/badge/c-00599C?style=for-the-badge&logo=c&logoColor=white" alt="C" />
  <img src="https://img.shields.io/badge/go-00ADD8?style=for-the-badge&logo=go&logoColor=white" alt="Go" />
  <img src="https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54" alt="Python" />
  <img src="https://img.shields.io/badge/java-%23ED8B00.svg?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java" />
  <img src="https://img.shields.io/badge/javascript-%23323330.svg?style=for-the-badge&logo=javascript&logoColor=%23F7DF1E" alt="JavaScript" />
  <img src="https://img.shields.io/badge/html5-%23E34F26.svg?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5" />
  <img src="https://img.shields.io/badge/css3-%231572B6.svg?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3" />
  <!-- Frameworks, Libraries & Runtimes -->
  <img src="https://img.shields.io/badge/node.js-6DA55F?style=for-the-badge&logo=node.js&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/express.js-%23404d59.svg?style=for-the-badge&logo=express&logoColor=%2361DAFB" alt="Express.js" />
  <img src="https://img.shields.io/badge/react-%2320232a.svg?style=for-the-badge&logo=react&logoColor=%2361DAFB" alt="React" />
  <img src="https://img.shields.io/badge/tailwindcss-%2338B2AC.svg?style=for-the-badge&logo=tailwind-css&logoColor=white" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/Socket.io-black?style=for-the-badge&logo=socket.io&logoColor=white" alt="Socket.io" />
  <img src="https://img.shields.io/badge/springboot-%236DB33F.svg?style=for-the-badge&logo=springboot&logoColor=white" alt="Spring Boot" />
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=Streamlit&logoColor=white" alt="Streamlit" />
  <img src="https://img.shields.io/badge/LangChain-1C3C3A?style=for-the-badge&logo=chainlink&logoColor=white" alt="LangChain" />
  <!-- Databases & Vector Stores -->
  <img src="https://img.shields.io/badge/MongoDB-%234ea94b.svg?style=for-the-badge&logo=mongodb&logoColor=white" alt="MongoDB" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Oracle-F80000?style=for-the-badge&logo=oracle&logoColor=white" alt="Oracle" />
  <img src="https://img.shields.io/badge/redis-%23DD0031.svg?style=for-the-badge&logo=redis&logoColor=white" alt="Redis" />
  <img src="https://img.shields.io/badge/ChromaDB-FC8019?style=for-the-badge&logo=aircharts&logoColor=white" alt="ChromaDB" />
  <!-- Tools & Platforms -->
  <img src="https://img.shields.io/badge/docker-%230db7ed.svg?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/git-%23F05033.svg?style=for-the-badge&logo=git&logoColor=white" alt="Git" />
  <img src="https://img.shields.io/badge/github-%23121011.svg?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" />
  <img src="https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white" alt="Postman" />
</p>

## 🚀 Recent Work & Projects

### ⚡ [KubeLite](https://github.com/Daredevil124/KubeLite)
A decoupled master-worker distributed task engine and container autoscaler built with Go, Docker, and Redis.
- **Dynamic Autoscaling & Orchestration:** Built a background Go orchestrator that polls Docker container CPU/memory (cgroup v1/v2), Redis queue depth, and RPS/TPS every 10 seconds to scale worker containers within host resource caps, using a configurable 30s scale-down cooldown (hysteresis) to prevent container flapping.
- **Fault-Tolerant Task Recovery:** Implemented a Redis-backed worker pool (`BLPop`) with an in-place Lua script that detects dead workers and atomically rescues orphaned tasks from `processing_queue` back to `task_queue`, paired with graceful `SIGTERM` draining and lock-free atomic request counters.
- **Real-Time Monitoring Dashboard:** Built a React + Vite dashboard polling live cluster metrics (`GET /metrics`) every 2 seconds to track CPU/memory usage, queue backlog, throughput (RPS/TPS), active worker nodes, and task dispatch controls.
- **Tech Stack:** Go, Docker SDK, Redis (Lua), React, Vite, REST APIs.

### 🏏 [Sportify](https://github.com/bhavya1975/sportify)
A real-time cricket scoring and tournament management platform built in a collaborative team of 4.
- **Real-Time Live Scoring & Undo:** Powered instant, zero-refresh ball-by-ball updates through Socket.io match rooms with a Redis adapter, enforcing cricket rules (bowler over limits, strike rotation, extras, wickets, auto-win detection) and supporting ball-level undo via embedded `ballByBall` snapshots.
- **Performance, Security & Concurrency:** Implemented JWT authentication with host-only write guards, `bcryptjs` hashing, and login rate limiting; optimized hot paths with compound MongoDB indexes, atomic `$inc` updates, and Redis (`ioredis`) caching for dynamic tournament points tables.
- **Tournament & Analytics Workflow:** Delivered decoupled management for teams, players, standalone matches, and multi-team tournaments with live scorecards and Recharts run-rate visualizations.
- **Tech Stack:** MongoDB, Express.js, React (Vite), Node.js, Mongoose, Socket.io, Redis, Tailwind CSS, JWT, Recharts.

### ✉️ [Cold Email Generator](https://github.com/bhavya1975/cold-email-generation-tool)
An AI-powered automation tool designed to optimize personalized job outreach.
- **Smart Scraping & Extraction:** Leveraged LangChain and an LLM via Groq API to scrape company career pages and accurately extract job listings.
- **Contextual Generation:** Utilized ChromaDB vector embeddings to match candidate skills dynamically against job constraints, automating highly tailored emails.
- **Tech Stack:** Python, LangChain, Groq API, Streamlit, ChromaDB.

### 📚 [Library Management System](https://github.com/bhavya1975/libraryManagementSystem)
A full-stack web application designed for seamless cataloging and user record management.
- **Normalized Architecture:** Engineered the core database with 3NF-normalized relational schemas to eliminate redundancy and maintain high data integrity.
- **Query Optimization:** Tuned complex backend workflows and SQL logic for faster data retrieval and operations tracking.
- **Tech Stack:** HTML, CSS, JavaScript, Node.js, Express.js, Oracle Database.

## 🏆 Achievements & Competitive Programming
* **Problem Solving:** Solved over 1,100+ algorithmic challenges across leading coding platforms.
* **LeetCode:** Knight (Peak Rating: 1858)
* **CodeChef:** 3-Star (Peak Rating: 1606)
* **CodeForces:** Pupil (Peak Rating: 1248)
* **Clash of Codes (COC-2026):** Secured **4th Rank** individually among 100+ participants and led a team of 4 to a Top-3 finish.
* **GUJCET 2023:** Ranked in the **top 4.5%** out of 70,000+ students.

---

## 📜 Certifications
* **Software Engineer Certificate** – HackerRank (May 2026)
https://www.hackerrank.com/certificates/iframe/2867594f2f84
* **The Complete Full Stack Web Development Bootcamp** – Udemy (Apr 2026)
* **AWS Academy Graduate - Data Engineering - Training Badge** - AWS
https://www.credly.com/badges/974f8af5-8ae6-4ef4-80c0-fc30c657b051

---

## 🎯 Current Focus & Goals
- 🤝 Open to collaborating on **Full-Stack, GenAI/LLM-driven apps, and High-Performance Backend Architectures**.

---
[![Bhavya's GitHub stats](https://github-readme-stats-fast.vercel.app/api?username=bhavya1975)](https://github.com/bhavya1975/github-readme-stats-fast)

### 📫 Connect with Me
<p align="left">
  <a href="https://github.com/bhavya1975"><img src="https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" /></a>
  <a href="https://leetcode.com/u/Bhavya_Surati/"><img src="https://img.shields.io/badge/LeetCode-FFA116?style=for-the-badge&logo=LeetCode&logoColor=black" alt="LeetCode" /></a>
  <a href="https://codeforces.com/profile/bhavyamsurati__"><img src="https://img.shields.io/badge/Codeforces-445f9d?style=for-the-badge&logo=Codeforces&logoColor=white" alt="Codeforces" /></a>
  <a href="https://www.codechef.com/users/bhavya1907"><img src="https://img.shields.io/badge/CodeChef-5B4638?style=for-the-badge&logo=CodeChef&logoColor=white" alt="CodeChef" /></a>
  <a href="https://codolio.com/profile/Bhavya__"><img src="https://img.shields.io/badge/Codolio-0078D4?style=for-the-badge&logo=codeigniter&logoColor=white" alt="Codolio" /></a>
</p>

- **Emails:** [bhavya.s11@ahduni.edu.in](mailto:bhavya.s11@ahduni.edu.in) | [bhavyamsurati@gmail.com](mailto:bhavyamsurati@gmail.com)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/bhavya1975/snakeheatmap/output/github-contribution-grid-snake-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/bhavya1975/snakeheatmap/output/github-contribution-grid-snake.svg">
  <img alt="GitHub contribution grid snake animation" src="https://raw.githubusercontent.com/bhavya1975/snakeheatmap/output/github-contribution-grid-snake.svg">
</picture>
