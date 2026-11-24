# Quick Start & Verification Guide ⚡

This guide walks through reproducing the **TaskForge Track 1 Benchmark Suite** and running the **Coding Task Factory SaaS Application**.

---

## 🚀 1-Click Automated Walkthrough Demo

Run the automated walkthrough runner to inspect base commits, lint Harbor packages, execute the validation matrix, and run mutation testing:

```bash
python demo_walkthrough.py
```

### Expected Output Summary:
```text
==============================================================================
 TASKFORGE: AUTOMATED TASK FACTORY PIPELINE DEMO (TRACK 1)
==============================================================================
>>> [STEP 1/5] Verifying Foundation Repository & Release Commit
  [+] Active Base Commit: 934813e4d421071a1b3db3973c02fe2721359a6e (v8.1.8)
>>> [STEP 2/5] Inspecting 5 Synthesized Harbor 0.25 Task Packages
  [OK] Task 1: click-feature-command-aliases
  [OK] Task 2: click-feature-json-help-export
  [OK] Task 3: click-feature-nested-envvar-prefix
  [OK] Task 4: click-feature-parameter-deprecation
  [OK] Task 5: click-feature-password-minlen-validator
>>> [STEP 3/5] Executing Harbor 0.25 Framework Linter
  [+] Harbor Lint Result: 0 ERRORS, 0 WARNINGS across all 5 packages!
>>> [STEP 4/5] Executing Baseline (nop) vs Oracle (oracle) Validation Matrix
  [PASS] All 5 tasks: Baseline Reward = 0.0, Oracle Reward = 1.0
>>> [STEP 5/5] Running Mutation Testing Suite (Fault Injection & Test Rigor)
  Total Mutants Killed: 10 / 10 (100.0% Kill Rate)
==============================================================================
 DEMONSTRATION COMPLETE: ALL 5 TASKS 100% COMPLIANT & VERIFIED
==============================================================================
```

---

## 🔍 Individual Verification Commands

### Harbor Framework Linter (0 Errors, 0 Warnings)
```bash
harbor lint task_packages/*
```

### Automated Validation Matrix
```bash
python validate_tasks.py
```

### Mutation Testing Suite
```bash
python run_mutation_testing.py
```

---

## 💻 Full-Stack SaaS Application Setup

### 1. Backend (FastAPI + Uvicorn)
```bash
cd backend
pip install -r requirements.txt
python -m uvicorn app.main:app --host 127.0.0.1 --port 8000 --reload
```
API Health Check: `http://127.0.0.1:8000/api/health`

### 2. Frontend (React + Vite + Tailwind)
```bash
cd frontend
npm install
npm run dev -- --host 127.0.0.1 --port 5173
```
Application URL: `http://localhost:5173`
