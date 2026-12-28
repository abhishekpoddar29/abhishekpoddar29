# Abhishek Poddar

**AI Systems Engineer · Local-First & Verifiable Agent Infrastructure**  
Bangalore, India

I build AI software that people can actually trust with real work. Most AI tools ask you to either upload private data to a third-party cloud or hand an agent unrestricted access to your machine. My work focuses on the opposite approach — keeping data local, enforcing hard safety boundaries in code, and verifying results before anything touches real files or records.

[![Website](https://img.shields.io/badge/AXIOM_Website-0D1117?style=flat-square&logo=cloudflare&logoColor=38BDF8)](https://axiom-workspace.abhiramos5829.workers.dev/)
[![PyPI](https://img.shields.io/badge/PyPI-axiom--workspace-0D1117?style=flat-square&logo=pypi&logoColor=38BDF8)](https://pypi.org/project/axiom-workspace/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Abhishek_Poddar-0D1117?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/abhishek-poddar5829)
[![Email](https://img.shields.io/badge/Email-Contact-0D1117?style=flat-square&logo=gmail&logoColor=white)](mailto:abhishekpoddar5829@gmail.com)

---

## What I'm Building

### [AXIOM](https://github.com/abhishekpoddar29/AXIOM) — Local-First AI Engineering Workspace *(Public Beta `v0.1.0` · AGPL-3.0)*
A private AI workspace that runs directly on your own computer (`127.0.0.1`) instead of a remote cloud server.
- **How it works in simple terms:** When you ask AXIOM to edit a project, it never touches your real folder first. It makes an isolated working copy, runs tests and automated browser UI checks inside an offline Docker sandbox, shows you the proof and diff, and only updates your real files after you approve.
- **Why it matters:** Your code, personal chats, and long-term project memory stay on your own disk, sensitive files like `.env` and `.git` are blocked automatically, and it works with free beta credits or your own API key (BYOK).
- **Try it:** `uv tool install axiom-workspace` · [Live Site & Docs](https://axiom-workspace.abhiramos5829.workers.dev/) · [PyPI](https://pypi.org/project/axiom-workspace/)

### MUNSHI — Human-Verified AI Bookkeeping System *(Private Build)*
A mobile-first financial operations app built for real-world billing and accounting workflows (React Native Expo + FastAPI + LangGraph + PostgreSQL).
- **How it works in simple terms:** Snap photos of receipts or bills in rapid bursts; MUNSHI stores them safely, extracts line items and totals in the background, and pauses on clean mobile review cards so a human approves every entry before anything is written to accounting software (Zoho).
- **Why it matters:** Financial dashboards and transaction histories only display verified, reconciled entries — never unconfirmed AI guesses.

### Jarvis 2.0 — Unified Multimodal Personal Assistant *(Personal Build)*
A voice, text, and image personal assistant designed around a single orchestration brain (LangGraph + FastAPI + React + semantic memory).
- **How it works in simple terms:** Connects research, task tracking, email, calendar, and media into one stateful workflow with spoken or click-based human approval before taking external actions.

### Independent Research — Compiler-Governed Multi-Agent Runtime *(AARHA)*
Exploring how to make multi-agent AI teams both cheaper and more reliable.
- **Core idea:** Instead of keeping expensive, bloated chat histories alive inside every worker agent, a central stateful "compiler" owns the task state, recruits lightweight temporary specialists on demand, reconstructs only the exact context each specialist needs, and selectively repairs only affected work when something changes.

---

## Core Engineering Focus

| Area | What I Work With |
| :--- | :--- |
| **Agentic Systems & Runtime Safety** | LangGraph, DeepAgents, MCP, Human-in-the-Loop Approval Flows, Sandboxed Execution |
| **Backend & Infrastructure** | Python, FastAPI, Docker, PostgreSQL, SQLite (FTS5 + Semantic Memory), Fly.io, Cloudflare |
| **Frontend & Mobile** | React, TypeScript, React Native (Expo), Tailwind CSS, Vite |
| **Packaging & Delivery** | `uv`, PyPI Trusted Publishing, Multi-Arch GHCR Container Releases, GitHub Actions |

---

## Background & Collaboration

- **Experience:** 2+ years building full-stack software, backend systems, and production AI workflows.
- **Education:** B.Tech in Computer Science & Engineering, Ramaiah University, Bangalore (2024).
- **Open to:** Early beta feedback on AXIOM, security audits/discussions on local-first AI containment, and collaborating with engineers and researchers building trustworthy agent systems.

If you're testing AXIOM or working on AI security and agent runtimes, feel free to open an issue or reach out at [abhishekpoddar5829@gmail.com](mailto:abhishekpoddar5829@gmail.com).
