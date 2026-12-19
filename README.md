<h1 align="center">Hi, I'm Tony 👋</h1>

<p align="center">
  🔍 Looking for <b>C++</b> · <b>AI full-stack</b> · <b>C#</b> software engineering roles
</p>

<p align="center">
  <img alt="C++" src="https://img.shields.io/badge/C++-17-00599C?logo=cplusplus&logoColor=white">
  <img alt="C#" src="https://img.shields.io/badge/C%23-512BD4?logo=dotnet&logoColor=white">
  <img alt="ASP.NET" src="https://img.shields.io/badge/ASP.NET-512BD4?logo=dotnet&logoColor=white">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white">
  <img alt="React" src="https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB">
  <img alt="Node.js" src="https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white">
  <img alt="MongoDB" src="https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white">
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white">
  <img alt="gRPC" src="https://img.shields.io/badge/gRPC-244c5a?logo=google&logoColor=white">
  <img alt="AWS" src="https://img.shields.io/badge/AWS-232F3E?logo=amazonwebservices&logoColor=white">
  <img alt="Claude Code" src="https://img.shields.io/badge/Claude_Code-D97757?logo=claude&logoColor=white">
  <img alt="GitHub Copilot" src="https://img.shields.io/badge/GitHub_Copilot-000000?logo=githubcopilot&logoColor=white">
</p>

---

## 💼 Experience

### 🏭 R&D Software Intern · ASMPT SMT Singapore
*Jan–May 2026 (credit-bearing), then a summer internship May 30 – Jul 31 2026*

- 🔧 Refactored a legacy .NET 4.8 internal enterprise ERP system to .NET 10 with MVVM and a backup database
- 📧 Migrated its email processing from Exchange Web Services to Microsoft Graph API
- 🧩 Built full-stack features on C# / ASP.NET
- 📊 Built a web app that automates chip assembly machine failure file analysis, with nearly 100% less manual analysis time
- 🐍 Wrote Python and Shell scripts for hardware output analysis
- 🤖 Built an end-to-end AI code generation pipeline (SDD, TDD, agent hooks, MCP servers), and used it to move the ERP frontend from jQuery to React.js and automate its CI/CD

## ⚙️ C++ systems

> Low-level, performance-minded work: networking, concurrency, storage and security.

| Project | What it is |
|---|---|
| 📝 **[High-Performance Logger](https://github.com/mcx825798-ui/high-performance-logger)** | C++17 logging library for Linux and Windows. Memory-mapped double buffering, streaming Zstd compression, AES encryption with an ECDH-derived key, crash recovery, size-based file rotation, and an offline decoder. |
| 🔌 **[RPC](https://github.com/mcx825798-ui/rpc)** | A from-scratch C++17 RPC framework. Custom wire protocol, JSON or Protobuf serialization, an `epoll`/`kqueue` reactor with a priority thread pool, ZooKeeper service discovery and client-side load balancing. |
| 🎥 **[Meeting Server](https://github.com/mcx825798-ui/meeting-server-main)** | A gRPC control plane for video meetings. Picks the best media server for each user from their IP location (GeoLite2), with health checks, load balancing and a GoogleTest suite for the scheduler. |

<details open>
<summary><b>Highlights</b></summary>

**📝 High-Performance Logger**
- 🧠 Memory-mapped double buffering, so logging threads do not wait on file I/O
- 🗜️ Streaming Zstd compression, with a zlib option behind the same interface
- 🔐 AES encryption with a key derived through ECDH; only the private-key holder can read the logs
- 🛟 Recovers un-flushed data after a crash
- 🗂️ Size-based file rotation and automatic clean-up of old files
- 🛠️ Offline decoder tool, plus Linux and Windows back-ends

**🔌 RPC**
- 📦 Custom binary protocol with a framed header (magic number, length, sequence ID)
- 🔁 Pluggable JSON or Protobuf serialization, with compression and encryption layers
- ⚡ `epoll` (Linux) and `kqueue` (macOS) reactor, with a priority thread pool
- 🧭 ZooKeeper service registration and discovery
- ⚖️ Random, round-robin and weighted round-robin load balancing
- 🧪 Built-in stress-test client

**🎥 Meeting Server**
- 📡 gRPC services for users, meetings and media-server registration
- 🌍 Geo-aware scheduling from the user's IP (MaxMind GeoLite2), with a cache
- ❤️‍🩹 Background health checks that take unhealthy servers out of rotation
- ⚖️ Round-robin, weighted and random load balancing
- 🧪 GoogleTest suite for the scheduler

</details>

## 🤖 AI full-stack

| Project | What it is |
|---|---|
| 📄 **[Resume Helper AI](https://github.com/mcx825798-ui/resume-helper-ai)** | Tracks jobs and applications, compares a résumé with a job description and suggests rewrites grounded in a résumé guide (RAG). A server-side check flags rewrites that add numbers, tools or claims that are not in the original. React, TypeScript, Node.js, Express, MongoDB, 257 automated tests. |
| ✨ **[CreatorPilot](https://github.com/mcx825798-ui/creator-pilot-demo)** | Desktop AI content workbench for solo creators. It turns a topic into a checked post and publishes to X as text, an image, or a short video, with human approval before anything goes out. Tauri, React, a local Python sidecar, and AWS (Lambda, DynamoDB, Fargate). A team project of about 10 people, so the source is private and the repo holds a demo video and the architecture. I built the shared React component library and its CI and packaging. |

<details open>
<summary><b>Highlights</b></summary>

**📄 Resume Helper AI**
- 🗂️ Job and application tracker with résumé upload (PDF) and an admin users page
- 🔎 Retrieval (RAG) over a résumé-writing guide, so each suggestion cites the advice it is based on
- 🛡️ A server-side check flags rewrites that invent numbers, tools or leadership claims
- 🔒 Résumé text is treated as untrusted input in the prompt, and a daily limit caps AI use per user
- ✅ 257 automated tests (131 API, 126 web) and a GitHub Actions pipeline
- 📘 OpenAPI documentation for all 40 endpoints

**✨ CreatorPilot**
- 🧑‍⚖️ Two human approval points, so nothing is published without confirmation
- 🔁 A quality loop where each draft is checked by rules and by an evaluator that must quote evidence
- 🐦 Platform rules in code for X, such as character counting and thread splitting
- 🎬 Optional image or short text-led video after the text is final
- 🛠️ My part: the shared React component library, its CI and packaging

</details>

## 🎯 Looking for

- 🧱 **C++ and C#** roles
- 🧠 **AI full-stack** engineering: React / TypeScript / Node.js, LLM features, retrieval

## 📫 Find me

[![LinkedIn](https://img.shields.io/badge/LinkedIn-gaoyuanma-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/gaoyuanma/)
[![Email](https://img.shields.io/badge/Email-mcx825798%40gmail.com-EA4335?logo=gmail&logoColor=white)](mailto:mcx825798@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-mcx825798--ui-181717?logo=github&logoColor=white)](https://github.com/mcx825798-ui)
