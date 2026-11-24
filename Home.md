# AI-Powered Coding Challenge & Developer Assessment Platform 🚀
### Track 1: TaskForge Pipeline & Enterprise SaaS Workstation
*"Create. Code. Evaluate. Improve."*

Welcome to the official documentation and technical wiki for the **AI-Powered Coding Challenge & Developer Assessment Platform** and **TaskForge Pipeline**, developed for the **Innodata AI Hackathon (Track 1)**.

---

## 📑 Wiki Navigation Table of Contents

- [🏠 Home](Home) — Project overview, architecture, and system capabilities
- [⚙️ Track 1: TaskForge Pipeline](Track-1-TaskForge-Pipeline) — Harbor 0.25 framework, 5 tasks, validation matrix & mutation tests
- [🛡️ Zero-Trust Security Architecture](Zero-Trust-Security-Architecture) — PBKDF2 100k rounds, HMAC-SHA256 JWT, brute-force defense
- [🚀 Quick Start & Verification Guide](Quick-Start-and-Verification-Guide) — 1-click verification runner, Harbor linter & dev setup

---

## 🌟 Executive Overview

This submission delivers a complete dual-capability enterprise engineering platform:

### 1. Autonomous Task Factory Pipeline (`TaskForge`)
- **Foundational Repository**: `pallets/click` checked out at official release commit `934813e4d421071a1b3db3973c02fe2721359a6e` (v8.1.8).
- **100% Upstream Test Pass**: Builds and passes all upstream regression tests in a pristine environment.
- **Strict Harbor 0.25 Compliance**: All 5 task packages conform to directory conventions, `task.toml` schema v1.4, standalone Dockerfiles, and reproducible test harnesses.
- **Harbor Linter Score**: **0 Errors, 0 Warnings** across all 5 synthesized packages.
- **Validation Matrix**: Baseline (`nop`) reward = **`0.0`**, Oracle (`oracle`) reward = **`1.0`** (100% pass).
- **Mutation Testing Rigor**: **10 / 10 mutants killed (100.0% kill rate)** across deliberate fault injections.

### 2. Full-Stack SaaS Developer Experience
- **Public Landing Page**: High-converting developer showcase with live benchmark metrics, video modules, and feature breakdown.
- **Zero-Trust Account Security**: Multi-tier security with password entropy metering, constant-time verification, and brute-force lockouts.
- **Developer Onboarding Wizard**: 5-step interactive profile setup.
- **Desktop Coding Workspace**: Monaco code editor, test runner integration, Google Gemini challenge generator, and Big-O complexity analysis.

---

## 🏛️ System Architecture

```
                                    [ pallets/click @ v8.1.8 ]
                                                │
                 ┌──────────────────────────────┴──────────────────────────────┐
                 ▼                                                             ▼
     [ TaskForge Benchmark Pipeline ]                             [ SaaS Web Application ]
     ├── Harbor 0.25 Task Synthesizer                             ├── React + Vite + Tailwind Frontend
     ├── Baseline vs Oracle Evaluator                             ├── FastAPI + SQLite Backend
     ├── Mutation Fault Injector (10/10 killed)                   ├── Salted PBKDF2 / JWT Zero-Trust Auth
     └── Automated Validation Matrix (0.0 vs 1.0)                 └── Monaco Workspace & Gemini AI Engine
```
