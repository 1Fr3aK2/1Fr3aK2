# 👋 Hello, I'm Rafael

Low-level developer focused on systems programming, networking, and security engineering.

I enjoy working close to the machine — understanding processes, memory, networking, UNIX internals, and how modern systems communicate securely.

---

## 🔐 About Me

🎓 42 Lisboa — completed the Common Core

💻 Strong background in C/C++ and UNIX systems programming

🧠 Experience with process management, sockets, HTTP servers, file descriptors, signals, and memory handling

🛡️ Hands-on with infrastructure security: WAF, secrets management, container hardening, logging and monitoring

🐧 Daily Linux user

🔐 Focused on secure software development and system-level architecture


> I believe understanding systems internals is essential to building secure and reliable software.

---

## 🛠️ Tech Stack

### Languages

![C](https://img.shields.io/badge/C-00599C?style=for-the-badge&logo=c&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-121011?style=for-the-badge&logo=gnubash&logoColor=white)

### Environment & Tools

![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

### Security, Data & Infrastructure

![NGINX](https://img.shields.io/badge/NGINX-009639?style=for-the-badge&logo=nginx&logoColor=white)
![ModSecurity](https://img.shields.io/badge/ModSecurity_+_OWASP_CRS-000000?style=for-the-badge&logo=owasp&logoColor=white)
![Vault](https://img.shields.io/badge/Vault-000000?style=for-the-badge&logo=vault&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![Elastic Stack](https://img.shields.io/badge/Elastic_Stack-005571?style=for-the-badge&logo=elastic&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white)

---

## 🚀 Selected Projects

### 🎲 [42Bet](https://github.com/1Fr3aK2/42Bet)

Real-time crypto price prediction game with a community forum, built by a team of five as the last project of the 42 Common Core. Players bet virtual currency on whether BTC or ETH goes up or down in the next 60 seconds, with live Kraken prices and a server-side betting engine.

Stack: React, NestJS, PostgreSQL, Redis, Docker Compose.

**My role: Technical Lead / Architect** (infrastructure, security and DevOps)

* Docker Compose architecture with network isolation, one-shot init containers and `no-new-privileges` on every service
* nginx reverse proxy with TLS 1.2/1.3, security headers and ModSecurity WAF (OWASP CRS, paranoia level 2) with exclusions limited to specific fields
* HashiCorp Vault in production mode (Raft storage, internal TLS, AppRole, Shamir unseal): the backend reads its secrets from Vault, not from `.env`
* Least-privilege database access (separate roles for runtime, migrations and monitoring) and dual-layer rate limiting (nginx + per-account counters in Redis)
* Centralised logs with ELK (14-day ILM, 30-day snapshots), monitoring with Prometheus and Grafana, daily PostgreSQL backups and a disaster recovery procedure
* Reviewed and merged the team's pull requests

> Taught me to design a system secure by default, from secrets management to the WAF, and to work as a tech lead in a team of five.

---

### 🔐 [Fortress](https://github.com/1Fr3aK2/Fortress) `v2.0`

Containerized SSH honeypot that captures attacker credentials in real time, detects brute-force attacks and generates threat reports.

* TCP server in C with epoll and fork() per session; libssh handles the SSH key exchange, so it looks like a real SSH server to scanners
* Trust boundary by design: the exposed honeypot sends events over UDP to a logger that validates every field before anything touches disk
* Analysis Engine in C++ with per-IP attacker profiles and a sliding window, raising Warning (≥ 5 attempts) and Critical (≥ 20 attempts) alerts within 60 seconds
* Custom hashmap + min-heap in C for log aggregation (no external libraries)
* Docker hardening across 3 containers: multi-stage builds, non-root users, cap_drop ALL, read-only filesystem, tmpfs, resource limits, internal network, and the analyser running with `network_mode: none`

> Built to explore systems programming, network protocols, attack detection, and container hardening from first principles.

---

### 🌐 [Webserv](https://github.com/1Fr3aK2/Webserver)

HTTP/1.1 web server written in C++98 from scratch with no external libraries, built with a teammate at 42 Lisboa.

* Single global `poll()` event loop: listening sockets, client sockets and CGI pipes share one `pollfd` array — no threads, no blocking
* HTTP/1.1 request parser as a state machine that handles fragmented TCP delivery, chunked request bodies and pipelined requests
* Fully async CGI (`fork`/`execve` integrated into the `poll()` loop) with timeout and process isolation; Python, PHP, Bash and any configured interpreter
* Static file serving, XSS-safe directory listing, file uploads, custom error pages and redirects
* NGINX-inspired configuration file with `server` and `location` blocks
* Path traversal prevention and request validation before touching any resource

> Strengthened my knowledge of networking, server architecture, sockets, and low-level backend development.

---

### 🐳 [Inception](https://github.com/1Fr3aK2/Inception)

Designed a containerized infrastructure with a focus on security and service isolation.

* Multi-container Docker architecture
* Secure NGINX reverse proxy configuration
* MariaDB setup with restricted access
* Hardened WordPress deployment
* Docker networks and persistent volumes
* Infrastructure segmentation principles

> Improved my understanding of containerization, deployment workflows, and secure infrastructure design.

---

### 🖥️ [Minishell](https://github.com/1Fr3aK2/Minishell)

Custom UNIX shell implementation inspired by bash.

* Process creation (`fork`, `execve`, `wait`)
* Pipes and redirections
* File descriptor management
* Signal handling
* Environment variables
* Command parsing

> Deep dive into UNIX process control and shell internals.

---

## 🔬 Current Focus & Next Milestones

* ✅ Completed the **42 Lisboa Common Core** (Software Engineering, Systems & Security)
* Advancing into **42 specialization projects** focused on security and systems
* Pursuing **industry security certifications** and deepening **vulnerability research** fundamentals
* Expanding a **personal cybersecurity lab** (honeypots, threat detection & traffic analysis)
* Designing **secure-by-default architectures**: container hardening, WAF tuning, secrets management & observability

---

## 🔎 Core Areas of Interest

* Software & Systems Engineering
* System Architecture & DevOps
* Application & Infrastructure Security
* Linux Internals & Networking
* Threat Detection & Security Operations
* Reverse Engineering & Offensive Security

---

## 📫 Contact

LinkedIn: https://www.linkedin.com/in/rafaelmatos-

Email: [rafael.joao.amorim.matos@gmail.com](mailto:rafael.joao.amorim.matos@gmail.com)

---

> Always learning. Always building. Always understanding.
