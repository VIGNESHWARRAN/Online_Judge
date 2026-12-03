<div align="center">

# FIASCOde

**A containerized, multi-language Online Judge & Competitive Programming Platform**

[![Live Demo](https://img.shields.io/badge/Live_Demo-Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://fiascode-frontend.vercel.app/)
[![React](https://img.shields.io/badge/React_19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![MongoDB](https://img.shields.io/badge/MongoDB-4EA94B?style=for-the-badge&logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)
[![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white)](https://www.jenkins.io/)

**[Try it Live](https://fiascode-frontend.vercel.app/)** · **[Architecture](#system-architecture)** · **[Engineering Highlights](#systems-engineering--architectural-decisions)** · **[Getting Started](#getting-started)**

</div>

---

## Overview

**FIASCOde** is a full-stack Online Judge built to compile, execute, and evaluate untrusted user code across **C++**, **Java**, and **Python** in real time. Beyond a standard CRUD app, it is architected as **three decoupled services**—a TypeScript/Monaco frontend, an Express/MongoDB core API, and an Alpine-containerized compiler microservice—paired with Auth0 role-based access control, timed competitive contests, Gemini AI-powered hints, and a Jenkins CI/CD pipeline.

---

## System Architecture

```mermaid
flowchart LR
    User(["Developer / Contestant"]) -->|"HTTPS (Vercel SPA)"| FE["Frontend<br/>React 19 + TypeScript + Monaco"]
    FE <-->|"REST + HttpOnly Cookies"| BE["Core Backend API<br/>Express 5 + Node.js"]
    FE <-->|"OIDC / OAuth2"| Auth0["Auth0 Identity"]

    BE <-->|"Mongoose ODM"| DB[("MongoDB")]
    BE -->|"Minimal Hint Prompt"| AI["Google Gemini 2.0 Flash"]
    BE -->|"POST /run & /submit"| Judge["Compiler Microservice (:5175)<br/>Docker (node:24-alpine)"]

    subgraph Sandbox ["Isolated Execution Engine"]
        Judge -->|"child_process.spawn"| CPP["g++ / Native Binary"]
        Judge -->|"child_process.spawn"| JAVA["OpenJDK 21"]
        Judge -->|"child_process.spawn"| PY["Python 3"]
    end
```

### Why This Architecture?
- **Fault & Resource Isolation:** Separating the **Compiler Microservice** (`compiler/`) from the **Core Backend** (`backend/`) ensures CPU-bound or crashing user submissions never starve the main API event loop or database connections.
- **Containerized Polyglot Runtime:** The judge runs inside a minimal `node:24-alpine` container (`compiler/Dockerfile`) pre-provisioned with `g++`, `python3`, and `openjdk21-jdk`, guaranteeing deterministic toolchain versions across local and cloud environments.

---

## Systems Engineering & Architectural Decisions

| Area | Engineering Decision & Implementation |
| :--- | :--- |
| **Process Sandboxing & Resource Limits** | Spawns language runtimes via Node's `child_process.spawn` with direct `stdin`/`stdout`/`stderr` streaming, a strict `5000ms` execution timeout (`SIGKILL` termination on Time Limit Exceeded), high-resolution latency profiling (`perf_hooks`), and RSS memory tracking (`process.resourceUsage()`). |
| **Concurrent File Isolation** | Generates `uuid` v4-scoped filenames (`codes/`, `outputs/`) per execution request to prevent race conditions under concurrent runs, automatically unlinking temporary binaries/sources in `finally` blocks while persisting submission artifacts (`submissions/`, `outputs/*.out`) for auditing. |
| **Compiler & Runtime Diagnostics** | Custom error parsers (`executeJava.js`, `executePy.js`) translate raw JVM/Python stack traces (e.g., `NullPointerException`, `StackOverflowError`, `OutOfMemoryError`, `RecursionError`, `IndentationError`) into clear, actionable developer feedback. |
| **Security & Auth Bridge** | Combines **Auth0** OAuth2/OIDC with a backend cookie bridge (`/api/auth/set-token`) storing tokens in `httpOnly`, `sameSite: 'none'` cookies, enforced by role-based route guards (`RequireAuth` for `user` and `admin`). |
| **Contest Integrity & Anti-Cheat** | Contest passwords are salted and hashed with `bcryptjs` (10 rounds via Mongoose `pre('save')` hooks). On the client, a **Sørensen–Dice Coefficient** (`diceCoefficient`) utility compares user code against starter boilerplate (`OGcode`) to block unmodified template submissions, alongside timed contest sessions (`ContestSessionProvider`). |
| **AI-Assisted Learning** | Integrates **Google Gemini (`gemini-2.0-flash`)** at `/api/ai/generate-hint` with bounded output tokens (`200`) and a runtime admin toggle (`/api/ai/enabled`) so hints can be enabled for practice or disabled during live contests. |
| **CI/CD Automation** | Declarative `Jenkinsfile` automates source checkout, toolchain verification (`java`, `node`, `npm`), dependency installation, production Vite bundling, and fingerprinted artifact archiving (`frontend/dist/**`). |

---

## Key Features

- **In-Browser IDE:** Powered by `@monaco-editor/react` with syntax highlighting, custom stdin input, real-time stdout/stderr console, and instant **Run** vs. **Submit** workflows.
- **Automated Multi-Testcase Judge:** Evaluates submissions sequentially against problem testcases with `\r\n` normalization and fail-fast verdicts (`Accepted`, `Wrong Answer`, `Runtime Error`, `Time Limit Exceeded`, `Compilation Failed`).
- **Contests & Live Leaderboards:** Create password-protected, time-boxed contests, register/unregister participants, track submissions, and view rankings.
- **Admin Control Panel:** Role-protected `/admin` dashboard to manage problems, testcases, contests, and AI hint availability, plus an admin test mode (`?isAdminTest=true`) for verifying problems in the editor.

---

## Tech Stack

- **Frontend:** React 19, TypeScript, Vite 7, Tailwind CSS v4, Monaco Editor, React Router v7, Auth0 React SDK, Axios
- **Backend:** Node.js (ESM), Express 5, MongoDB, Mongoose 8, `bcryptjs`, `cookie-parser`, `@google/generative-ai`
- **Compiler Service:** Node.js, Express 5, `child_process`, `perf_hooks`, `uuid`, `g++`, OpenJDK 21, Python 3
- **DevOps & Hosting:** Docker (`node:24-alpine`), Jenkins CI, Vercel (SPA routing via `vercel.json`)

---

## Repository Structure

```text
Online_Judge/
├── frontend/               # React + TypeScript + Vite SPA (deployed on Vercel)
│   ├── src/
│   │   ├── api/            # AuthProvider, ContestSessionContext, API clients
│   │   ├── components/     # Monaco EditorPanel, ProblemDetails, OutputConsole, RequireAuth
│   │   └── pages/          # Homepage, CodeEditorPage, ContestPage, Leaderboard, AdminPage
│   └── vercel.json         # SPA rewrite rules
├── backend/                # Core REST API & MongoDB persistence
│   ├── controllers/        # Contest, Problem, Submission, User controllers
│   ├── models/             # Mongoose schemas (User, Problem, Contest, Submission)
│   ├── routes/             # /auth, /problems, /submissions, /contests, /ai, /compiler
│   └── server.js           # Express app & CORS/cookie configuration
├── compiler/               # Isolated multi-language execution microservice (:5175)
│   ├── Dockerfile          # node:24-alpine + g++ + python3 + openjdk21-jdk
│   ├── executeCpp.js       # g++ compilation + binary execution + cleanup
│   ├── executeJava.js      # JVM execution + compile/runtime/linkage error parser
│   ├── executePy.js        # Python 3 execution + traceback error parser
│   └── index.js            # /run and /submit endpoints
└── Jenkinsfile             # CI/CD pipeline for automated frontend builds & archiving
```

---

## Getting Started

### Prerequisites
- **Node.js** (v20+ / v23+) & **npm**
- **MongoDB** instance (local or Atlas)
- **Language Toolchains** (for running `compiler/` locally without Docker): `g++`, `python3`, and **JDK 21** — or **Docker**

### 1. Run the Compiler Microservice
Using Docker (recommended):
```bash
cd compiler
docker build -t fiascode-compiler .
docker run -p 5175:5175 fiascode-compiler
```
Or locally:
```bash
cd compiler
npm install
node index.js
```
The compiler service listens on port `5175`.

### 2. Run the Core Backend
Configure `backend/.env` (`PORT`, `MONGO_URI`, `FRONTEND_IP`, `BACKEND_IP`, `COMPILER_IP`, `GEMINI_API_KEY`), then start the server:
```bash
cd backend
npm install
npx nodemon server.js
```

### 3. Run the Frontend
Configure `frontend/.env` (`VITE_BACKEND_IP`, Auth0 credentials), then start Vite:
```bash
cd frontend
npm install
npm run dev
```
