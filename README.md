<h1 align="center">Hi, I'm Tamalampudi Sameer Reddy 👋</h1>

<p align="center">
  <strong>Applied AI Engineer · AI Evaluation Engineer</strong><br>
  Coding Agents · Terminal-Bench-style Tasks · MCP · Python, TypeScript
</p>

<p align="center">
  <a href="https://sameerreddy.tech">
    <img src="https://img.shields.io/badge/Portfolio-111827?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio">
  </a>
  <a href="https://www.linkedin.com/in/tamalampudisameerreddy/">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn">
  </a>
  <a href="mailto:tamalampudisameerreddy@gmail.com">
    <img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email">
  </a>
  <img src="https://komarev.com/ghpvc/?username=sameerreddy213&style=for-the-badge&color=6C63FF" alt="Profile Views">
</p>

## 👨‍💻 About Me

- 🚀 **Applied AI Engineer at Anytime Diesel** (full-time since Oct 2026, after a 3-month internship), shipping **6 production apps** through agentic AI development with Claude Code and Cursor.
- 📈 **275 merged PRs** and **1,200+ AI co-authored commits** since Jul 2026, each gated by CI test suites.
- 🔌 Built an **MCP server for AI agents**, server-side **face recognition**, **OpenID Connect SSO** and **vehicle telematics**.
- 🤖 **Freelance AI Evaluation Engineer** with Caudal AI Labs on LLM coding-agent benchmarks: Terminal-Bench-style tasks, reproducible Docker environments, oracle solutions and deterministic pytest verifiers.
- 🔬 Former **INSA Summer Research Fellow at IIT Ropar** (LearnFlow, adaptive learning recommender).
- 🎓 B.Tech in Computer Science and Engineering from **IIIT Manipur** (2022–2026).

## 🎯 What I Work On

| Area | Technologies and Focus |
| :--- | :--- |
| **AI Evaluation** | LLM and coding-agent evaluation, Terminal-Bench-style task authoring, Docker environments, oracle solutions, deterministic pytest verifiers, rubric grading, failure-mode analysis |
| **Applied AI & Agents** | Claude Code, Cursor, agentic workflows, MCP server authoring, tool calling, prompt and context engineering, LLM APIs, TensorFlow.js, computer vision |
| **Product Engineering** | TypeScript, React, Node.js, Express, Fastify, FastAPI, OIDC/OAuth 2.0, JWT, RBAC, MySQL, Prisma, Capacitor (Android/iOS) |
| **Quality & Delivery** | Pytest, Vitest, Playwright, parity testing, GitHub Actions, Docker, PM2, Caddy, systemd, AWS Lightsail, Azure |

## 💼 Experience

### Applied AI Engineer (Full-time) · Anytime Diesel

**06 Oct 2026 – Present** · Hyderabad, India  
Fleet Portal, Telematics API, Central SSO, Workforce HRMS, Railway Diesel

- Drive an AI-agent development workflow (spec, plan, test-first build with Claude Code and Cursor): **275 merged PRs** and **1,200+ AI co-authored commits** across 6 production apps.
- Built an **MCP (Model Context Protocol) server** that exposes 16 Work Planner tools to AI agents over JSON-RPC, with scoped, audited access tokens.
- Re-platformed the **Fleet portal** from Python/Flask to TypeScript (Fastify, React 19, MapLibre, ECharts); verified with 179 tests and 180 parity checks against real production data, then shipped 138 merged PRs in 5 weeks.
- Developed a **TCP telematics ingest service** for Teltonika FMC650 trackers (Codec 8/8E GPS, CAN bus, fuel sensor, OBD-II) and a read-only partner data API with least-privilege MySQL access.
- Implemented **fuel analytics** (calibrated tank levels, refill and fuel-drop detection, truck health score) and delivery routing with Google OR-Tools plus self-hosted OSRM map matching.
- Designed **OpenID Connect single sign-on** for 4 internal apps (code + PKCE, back-channel logout) with TOTP and email-OTP two-factor sign-in and a central role-based access engine.
- Delivered a **diesel-tracking dashboard for South Central Railway** in 2 weeks (46 PRs): SHA-256 duplicate-receipt rejection, meter-mismatch flags, full audit log and 17 months of history parsed from WhatsApp exports.

### AI Evaluation Engineer (Freelance) · Caudal AI Labs

**Remote** · LLM coding-agent benchmarks

- Authored and reviewed Terminal-Bench-style tasks for LLM and coding-agent evaluation covering implementation, debugging, build systems, CLI tools and dependency management.
- Built Dockerized task environments, oracle (reference) solutions and deterministic `pytest` and shell verifiers that pass only on a correct solution.
- Reviewed AI-generated solutions for correctness, completeness, instruction following, regressions and edge cases.
- Diagnosed spec-to-test mismatches, flaky tests, Docker build failures and invalid oracle behaviour; documented failure modes and task-quality fixes.

### Full-Stack Developer Intern · Anytime Diesel

**06 Jul 2026 – 05 Oct 2026** · Hyderabad, India

- Built the company **Workforce HRMS** for web, PWA, Android and iOS (React, TypeScript, Express, Prisma, MySQL, Capacitor): attendance, leave, assets, expenses, hiring to exit and a Jira-style planner; **4,700+ passing tests** in CI.
- Engineered **server-side face attendance** with liveness and anti-spoof scoring (TensorFlow.js in a worker-thread pool, removing a measured 5.3 s main-thread stall), GPS geofencing and an offline Android punch queue.
- Built the **Inside Sales dashboard** (OMS order claims, litre targets, disputes, month close; JWT, Docker) and cut avoidable OMS API calls with persisted sync, local-first reads, freshness windows and cooldowns.
- Ran CI/CD and hosting: GitHub Actions quality gates, UAT auto-deploy, Docker, PM2, Caddy TLS and systemd on AWS Lightsail, with nightly MySQL backups.

### SDE Intern, INSA Summer Research Fellow · IIT Ropar

**19 May 2025 – 13 Jul 2025** · Punjab, India  
**Project:** LearnFlow (adaptive learning recommender) · **Mentor:** Dr. Sudarshan Iyengar

- Co-built a Python synthetic-learner simulator (Pandas, NumPy) to evaluate recommendation-engine accuracy, improving model precision by 18%.
- Designed React and MongoDB REST API integrations and optimized queries, reducing average API response time by 20%.

## 🚀 Featured Projects

### Claude Code Remote · Telegram Controller for AI Coding Agents

**TypeScript, Node.js, Telegram Bot API, Vitest, systemd** · Nov 2026

- A phone controller for Claude Code agent sessions: start, open and search sessions, stream live replies, send files and photos, and approve risky tool calls (git push, deploy, network) with human-in-the-loop checks.

### CampusGate · Smart Gate Pass Management System

**React, Node.js, Express, MongoDB, Azure, GitHub Actions** · Feb 2026

- JWT and role-based workflows with real-time QR verification for **500+ students across 3 hostels**, cutting gate-pass processing time by **80%**.
- Deployed to Azure App Service through GitHub Actions with test gates.

[![Live Demo](https://img.shields.io/badge/Live_Demo-2563EB?style=flat-square&logo=microsoftazure&logoColor=white)](https://campus-gate-app.azurewebsites.net)
[![Source Code](https://img.shields.io/badge/Source_Code-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/sameerreddy213/campus-gate)

### Automated Daily Horoscope Bot

An automated content pipeline that collects horoscope data, generates daily videos, and publishes them to YouTube.

**Technologies:** Python, Selenium, FFmpeg, and GitHub Actions

## 🛠️ Tech Stack

### AI & Agents

![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=flat-square&logo=anthropic&logoColor=white)
![Cursor](https://img.shields.io/badge/Cursor-000000?style=flat-square&logo=cursor&logoColor=white)
![MCP](https://img.shields.io/badge/MCP_Servers-6D28D9?style=flat-square)
![LLM Evaluation](https://img.shields.io/badge/LLM_Evaluation-7C3AED?style=flat-square)
![Terminal-Bench Tasks](https://img.shields.io/badge/Terminal--Bench_Tasks-4F46E5?style=flat-square)
![TensorFlow.js](https://img.shields.io/badge/TensorFlow.js-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)

### Languages

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![SQL](https://img.shields.io/badge/SQL-336791?style=flat-square&logo=postgresql&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black)

### Backend & Frontend

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-000000?style=flat-square&logo=express&logoColor=white)
![Fastify](https://img.shields.io/badge/Fastify-000000?style=flat-square&logo=fastify&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Capacitor](https://img.shields.io/badge/Capacitor-119EFF?style=flat-square&logo=capacitor&logoColor=white)
![OpenID Connect](https://img.shields.io/badge/OpenID_Connect-F78C40?style=flat-square&logo=openid&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white)

### Data & Cloud

![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![AWS](https://img.shields.io/badge/AWS_Lightsail-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)

### Testing & CI/CD

![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

## 🏆 Certifications

- [MongoDB Associate Developer](https://www.credly.com/badges/a33617a2-8315-4add-a3e6-0ef147033d42/linked_in?t=ta7aqf) — MongoDB University
- [Data Analytics with Python](https://www.sameerreddy.tech/Data%20Analytics%20with%20Python.pdf) — NPTEL, IIT Roorkee

## 🤝 Let's Connect

I'm open to opportunities in **Applied AI Engineering, AI Evaluation, LLM and Coding-Agent Benchmarks, and AI Agent Engineering**.

<p align="center">
  <a href="https://sameerreddy.tech">Portfolio</a> ·
  <a href="https://www.linkedin.com/in/tamalampudisameerreddy/">LinkedIn</a> ·
  <a href="mailto:tamalampudisameerreddy@gmail.com">Email</a> ·
  <a href="https://github.com/sameerreddy213">GitHub</a>
</p>
