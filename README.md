# 🤖 Planora — AI-Powered Event Orchestration Platform

An all-in-one platform for planning and running events: tasks, real-time team chat, budget tracking, certificates and analytics in one place, with an AI assistant that answers from the event's **live data** and keeps working when the cloud LLM fails.

> Django · React · PostgreSQL · Redis · Celery · WebSockets · Groq (Llama 3.3 70B) · Ollama · Docker

---

## 🚀 Overview

Organizers usually juggle WhatsApp, spreadsheets, email and design tools. That means no single view of event health, problems spotted too late, and repetitive manual work.

Planora brings everything into one system:

- **One workspace** for tasks, chat, files, budget, certificates and posters
- **Automatic event-health scoring** (risk, readiness, engagement) from live signals
- **Rule-based automations** that react to risk or overspending
- **An event-aware AI assistant** grounded in the event's real data, with automatic failover to a local model

---

## ✨ Features

| Module | What it does |
|---|---|
| 👤 **Users & Auth** | Registration, JWT login (email or username), access + refresh tokens with automatic refresh |
| 📅 **Events** | Owners and participants, online/offline mode, lifecycle **Draft → Planning → Live → Completed → Archived** |
| 📋 **Tasks** | Priority, due date, assignee; owners edit everything, assignees update status; **live task board over WebSockets** |
| 💬 **Chat** | Real-time rooms per event with typing indicators, read receipts, attachments and delete-within-15-minutes |
| 📁 **Files** | File sharing inside chat rooms, scoped to room members |
| 💰 **Budget** | Estimated vs. actual income/expenses; health status **OK / Warning (≥ 90%) / Overspent** |
| 🧠 **Event Intelligence** | Risk, readiness and engagement scores per event |
| ⚙️ **Automation Rules** | Trigger → condition → action engine with confirmation gating |
| 🕒 **Timeline** | Audit log of event activity, built from Django signals |
| 🏆 **Certificates** | Upload a CSV/XLSX of names and get PDF certificates; async batches of up to 500 recipients with ZIP export |
| 🎨 **Posters** | Canvas poster editor with drafts, templates and edit locks |
| 📊 **Analytics** | Dashboards across events, tasks and budget |
| 🔔 **Notifications** | In-app alerts, including those raised by automations |

---

## 🤖 AI System

### How the assistant gets context
For every request, the backend:
1. **Checks access:** only the event's owner or participants can query it.
2. **Pulls live records from the database:** event details, task counts, overdue tasks, budget health, risk scores, and recent timeline and automation activity.
3. **Builds a bounded prompt with guardrails:** use only the provided context, never invent data, suggest only non-destructive steps, don't expose internals.
4. **Calls the LLM with failover:** Groq first, then local Ollama.
5. **Stores the conversation** (last 10 turns) for multi-turn follow-ups and logs usage to the event timeline.

### AI features
1. **Event Q&A copilot:** ask "what's at risk for this event?" and get an answer from real data plus next steps
2. **Smart task suggestions:** structured output (task, priority, days before the event, description) parsed into addable tasks
3. **Event status reports:** brief or detailed
4. **Risk mitigation plans:** specific actions based on the event's risk signals
5. **Email drafting:** invitations, reminders and follow-ups, with the subject and body parsed out
6. **Event description generator:** in a chosen tone and for a chosen audience

### Reliability: dual-LLM routing
```
Groq (Llama 3.3 70B, cloud)  ──fails / rate-limited / no key──►  Ollama (Llama 3, local)
```
AI endpoints are rate-limited (20 requests/hour per user).

---

## 🧠 Event Intelligence (Risk Scoring)

Each event gets a **risk score between 0 and 1**:

| Signal | Weight |
|---|---|
| Overdue tasks ÷ total tasks | 30% |
| Budget overrun ÷ estimated budget | 30% |
| Inactivity (days since last message, file or task, capped at 30) | 20% |
| Online event with no meeting link | 20% |

- **Readiness** = 1 − risk
- **Engagement** = log(chats in last 7 days + 1) + log(files + 1) + participants
- Bulk scoring uses grouped aggregate queries (no N+1), and Celery beat recomputes scores periodically.

---

## ⚙️ Automation Engine

Declarative **trigger → condition → action** rules:

- **Triggers:** `event_risk_high`, `budget_overrun`, `certificates_generated`, `ai_used`, …
- **Conditions:** `risk_score`, `overdue_tasks`, `budget_variance`, `event_status`, … with `>`, `>=`, `<`, `<=`, `==`, `!=`, `in`
- **Actions:** post a chat message, create a task, change event status, notify the owner
- **Confirmation gating:** high-impact actions (create task, change status) are blocked and logged unless confirmed
- Every trigger, rule match and action is recorded in an automation log

Example rule:
```json
{
  "trigger": "event_risk_high",
  "conditions": { "risk_score": { ">": 0.7 } },
  "actions": [
    { "type": "post_chat", "message": "High event risk detected. Please review." },
    { "type": "create_task", "title": "Review event risks" },
    { "type": "notify_owner" }
  ]
}
```

---

## 🏗️ Architecture

```mermaid
flowchart LR
    U[User] --> FE[React 18 + Vite]
    FE -- REST + JWT --> API[Django REST Framework]
    FE -- WebSockets --> WS[Django Channels]
    API --> DB[(PostgreSQL)]
    WS <--> R[(Redis channel layer)]
    API --> C[Celery workers]
    C --> DB
    API --> CTX[Context builder]
    CTX --> G[Groq: Llama 3.3 70B]
    G -. failover .-> O[Ollama: Llama 3 local]
    API --> AUTO[Automation engine]
    AUTO --> DB
```

**Engineering highlights**
- **ASGI (Daphne)** serves both HTTP and WebSockets
- **JWT-authenticated WebSockets** with membership checks; the client reconnects with exponential backoff
- **Row-level locking** (`select_for_update`) prevents budget race conditions; the overrun automation fires only when the status changes
- **Celery** handles batch certificate generation and periodic intelligence recomputation
- Per-user query scoping, scoped throttling (login 10/min), a global exception handler and indexes on hot columns

---

## 🛠️ Tech Stack

| Layer | Technologies |
|---|---|
| **Backend** | Django 5, Django REST Framework, SimpleJWT, Django Channels, Daphne, Celery |
| **Frontend** | React 18, Vite, Tailwind CSS, Zustand, Recharts, Konva |
| **Data** | PostgreSQL (production), SQLite (development), Redis |
| **AI / LLM** | Groq API (Llama 3.3 70B), Ollama (Llama 3, local fallback) |
| **Documents** | ReportLab (PDF certificates), openpyxl (Excel import) |
| **DevOps** | Docker (multi-stage), docker-compose, Nginx, GitHub Actions CI |
| **Testing** | pytest, pytest-django, Vitest, React Testing Library |

---

## 📸 Screenshots

### 🏠 Landing Page
![Home 1](screenshots/index1.png)
![Home 2](screenshots/index2.png)

### 📝 Register & 🔐 Login
![Register](screenshots/register.png)
![Login](screenshots/login.png)

### 📊 Main Dashboard
![Main Dashboard](screenshots/main_dashboard.png)

### 💬 Chat Interface
![Chat](screenshots/chat.png)

### 🧠 AI Assistant
![AI Assistant](screenshots/AI_assistant.png)

### 🛠️ AI Tools Panel
![AI Tools](screenshots/AI_tools.png)

### 📋 Task Management
![Tasks](screenshots/task.png)

### 💰 Budget Management
![Budget](screenshots/budget.png)

### 🏆 Certificate Generation
![Certificate](screenshots/certificate.png)

### 🎨 Poster Editor
![Poster](screenshots/poster.png)

### 📈 Event Analytics
![Analytics](screenshots/dashboard.png)

---

## ⚡ Run Locally

### Prerequisites
- Python 3.10+
- Node.js 18+
- Git
- (Optional) Docker + Docker Compose, Redis, Ollama

### Backend
```bash
cd backend
python -m venv .venv
.venv\Scripts\activate        # macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
copy .env.example .env        # macOS/Linux: cp .env.example .env
```

Add your `GROQ_API_KEY` in `.env` (optional; without it the app uses local Ollama).

```bash
python manage.py migrate
daphne -p 8000 planora_backend.asgi:application
```

### Frontend
```bash
cd frontend
npm install
copy .env.example .env        # macOS/Linux: cp .env.example .env
npm run dev
```

### Docker (full stack)
```bash
cd infra
docker compose up --build
```
Starts PostgreSQL, Redis, the Django ASGI backend, Celery worker + beat, and Nginx serving the React build.

---

## 🧪 Testing & CI

```bash
cd backend && python -m pytest      # backend tests
cd frontend && npx vitest run       # frontend tests
```

- Backend tests cover events, tasks, budget, automation rules, timeline, notifications and the AI assistant API
- Benchmark suite in `backend/benchmarks/`: API latency, concurrent PostgreSQL reads and writes, automation and intelligence validation, AI prompt latency
- GitHub Actions runs backend tests, frontend tests and build, and a Docker build on every push

---

## 🗺️ Roadmap

- **Tool-calling agent:** expose platform actions (create task, post chat, change status) as LLM tools, with human approval before any write
- **Structured outputs:** JSON-schema validation instead of text parsing
- **Streaming AI responses** over the existing WebSocket layer
- **AI evaluation set:** measure groundedness and task-suggestion quality
- **Learned risk weights** to replace hand-set heuristics


## Author

Designed and built by **Huzaifa Pathan**: architecture, backend, frontend, AI assistant, Docker & CI.

Submitted as a third-year college group project (team of 4) at K.C. College of Engineering & Management Studies & Research.
Group members: Kaustubh Palav, Yash Palav, Apurva Patel
