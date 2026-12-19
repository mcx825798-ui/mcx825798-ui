<h1 align="center">Hi, I'm Tony 👋</h1>

<p align="center">
  🔍 Looking for <b>C++</b> · <b>AI full-stack</b> · <b>C#</b> software engineering roles
</p>

<p align="center">
  <b>Languages</b><br>
  <img alt="C++" src="https://img.shields.io/badge/C%2B%2B-00599C?logo=cplusplus&logoColor=white">
  <img alt="C#" src="https://img.shields.io/badge/C%23-512BD4?logo=dotnet&logoColor=white">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white">
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white">
  <img alt="Shell" src="https://img.shields.io/badge/Shell-4EAA25?logo=gnubash&logoColor=white">
  <br>
  <b>Backend</b><br>
  <img alt=".NET" src="https://img.shields.io/badge/.NET-512BD4?logo=dotnet&logoColor=white">
  <img alt="ASP.NET" src="https://img.shields.io/badge/ASP.NET-512BD4?logo=dotnet&logoColor=white">
  <img alt="Microsoft Graph" src="https://img.shields.io/badge/Microsoft%20Graph-0078D4">
  <img alt="MVVM" src="https://img.shields.io/badge/MVVM-6C6C6C">
  <img alt="Node.js" src="https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white">
  <img alt="Express" src="https://img.shields.io/badge/Express-000000?logo=express&logoColor=white">
  <img alt="MongoDB" src="https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white">
  <img alt="JWT" src="https://img.shields.io/badge/JWT-000000?logo=jsonwebtokens&logoColor=white">
  <img alt="gRPC" src="https://img.shields.io/badge/gRPC-244c5a?logo=google&logoColor=white">
  <img alt="Protobuf" src="https://img.shields.io/badge/Protobuf-4285F4">
  <img alt="ZooKeeper" src="https://img.shields.io/badge/ZooKeeper-D22128?logo=apache&logoColor=white">
  <img alt="OpenAPI" src="https://img.shields.io/badge/OpenAPI-6BA539?logo=swagger&logoColor=white">
  <img alt="CMake" src="https://img.shields.io/badge/CMake-064F8C?logo=cmake&logoColor=white">
  <img alt="GoogleTest" src="https://img.shields.io/badge/GoogleTest-4285F4?logo=google&logoColor=white">
  <br>
  <b>Frontend</b><br>
  <img alt="React" src="https://img.shields.io/badge/React-20232A?logo=react&logoColor=white">
  <img alt="Vite" src="https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white">
  <img alt="TanStack Query" src="https://img.shields.io/badge/TanStack%20Query-FF4154?logo=reactquery&logoColor=white">
  <img alt="Vitest" src="https://img.shields.io/badge/Vitest-6E9F18?logo=vitest&logoColor=white">
  <img alt="Tauri" src="https://img.shields.io/badge/Tauri-24C8DB?logo=tauri&logoColor=white">
  <br>
  <b>AI</b><br>
  <img alt="OpenAI API" src="https://img.shields.io/badge/OpenAI%20API-412991?logo=openai&logoColor=white">
  <img alt="RAG" src="https://img.shields.io/badge/RAG-1F6F5C">
  <img alt="Embeddings" src="https://img.shields.io/badge/Embeddings-1F6F5C">
  <img alt="MCP" src="https://img.shields.io/badge/MCP-000000">
  <img alt="Claude Code" src="https://img.shields.io/badge/Claude%20Code-D97757?logo=claude&logoColor=white">
  <img alt="GitHub Copilot" src="https://img.shields.io/badge/GitHub%20Copilot-000000?logo=githubcopilot&logoColor=white">
  <br>
  <b>Tools</b><br>
  <img alt="GitHub Actions" src="https://img.shields.io/badge/GitHub%20Actions-2088FF?logo=githubactions&logoColor=white">
  <img alt="Git" src="https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white">
  <img alt="Linux" src="https://img.shields.io/badge/Linux-FCC624?logo=linux&logoColor=black">
  <img alt="AWS" src="https://img.shields.io/badge/AWS-232F3E?logo=amazonwebservices&logoColor=white">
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
| ✨ **[CreatorPilot](https://github.com/mcx825798-ui/creator-pilot-demo)** | Desktop AI content workbench for solo creators. It turns a topic into a checked post and publishes to X as text, an image, or a short video, with human approval before anything goes out. Tauri, React, a local Python sidecar, and AWS (Lambda, DynamoDB, Fargate). A team project of about 10 people, so the source is private and the repo holds a demo video and the architecture.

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

</details>

## 🎯 Looking for

- 🧱 **C++ and C#** roles
- 🧠 **AI full-stack** engineering: React / TypeScript / Node.js, LLM features, retrieval

## 📫 Find me

[![LinkedIn](https://img.shields.io/badge/LinkedIn-gaoyuanma-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/gaoyuanma/)
[![Email](https://img.shields.io/badge/Email-mcx825798%40gmail.com-EA4335?logo=gmail&logoColor=white)](mailto:mcx825798@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-mcx825798--ui-181717?logo=github&logoColor=white)](https://github.com/mcx825798-ui)
