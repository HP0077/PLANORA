# Planora — Event Orchestration Platform with LLM-Assisted Features

A full-stack event management platform that unifies task tracking, budget management, real-time collaboration, and rule-based risk scoring around a single relational schema, with LLM-assisted chat support using Groq (cloud) and Ollama (local fallback).

This repository also contains the benchmark suite and raw results supporting the accompanying paper, "Planora: Evaluating Database Concurrency and Deterministic LLM Context Assembly in a Unified Event Management Architecture" (see `backend/benchmarks/`).

---

## Overview

Planora links events, tasks, budgets, and communication to a single Event entity in the database, so an LLM prompt builder can assemble cross-domain context (tasks, budget, activity) through deterministic SQL joins rather than separate API calls to disconnected tools.

---

## Key Features

- Chat interface backed by an LLM (Groq primary, Ollama local fallback) for event-related queries, using live event data as context
- Task management & scheduling
- Real-time communication via WebSockets (Django Channels)
- Event analytics
- Rule-based risk scoring across four weighted factors (task overdue rate, budget overrun, activity recency, configuration completeness) — a deterministic heuristic, not a trained model
- Dual-provider LLM routing (Groq → Ollama fallback) for availability

---

## System Architecture / Workflow

User → React Frontend → Django Backend (ASGI + Channels) →
Context Assembly (SQL joins) → LLM (Groq / Ollama) → Response → UI

---

## Tech Stack

### Backend
- Django 5, Django REST Framework
- Channels (ASGI) + Daphne

### Frontend
- React 18, Vite, Tailwind CSS

### Database
- SQLite (local development)
- PostgreSQL (production; see benchmark results below for why)

### Real-Time
- WebSockets (Django Channels)

### AI / LLM
- Groq API (cloud LLM)
- Ollama (local fallback, LLaMA 3)

---

## AI System Design

- Chat interface using live task and event data as context, assembled via SQL joins rather than embedding-based retrieval
- Dual-provider routing (Groq primary, Ollama fallback) tested for failover correctness
- Multi-turn conversation history retained across a session

Note: response quality (relevance, factual accuracy, hallucination rate) has not been formally evaluated — see the accompanying paper's "What We Did Not Evaluate" section (Section 6) for details and planned future work.

---

## Benchmarks

Raw benchmark output supporting the accompanying paper is in `backend/benchmarks/results/`. Scripts to reproduce these results are in `backend/benchmarks/` (see `run_all.py`).

---

## 📸 Screenshots

### 🏠 Landing Page (Home 1)
![Home 1](screenshots/index1.png)

### 🏠 Landing Page (Home 2)
![Home 2](screenshots/index2.png)

### 📝 Register Page
![Register](screenshots/register.png)

### 🔐 Login Page
![Login](screenshots/login.png)

### 📊 Main Dashboard
![Main Dashboard](screenshots/main_dashboard.png)

---

### 🤖 Chat Interface
![Chat](screenshots/chat.png)

### 🧠 AI Assistant Features
![AI Assistant](screenshots/AI_assistant.png)

### 🛠️ AI Tools Panel
![AI Tools](screenshots/AI_tools.png)

### 📋 Task Management
![Tasks](screenshots/task.png)

### 💰 Budget Management
![Budget](screenshots/budget.png)

### 🏆 Certificate Generation
![Certificate](screenshots/certificate.png)

### 🎨 Poster Generation
![Poster](screenshots/poster.png)

### 📊 Overall Analytics of the Events
![Poster](screenshots/dashboard.png)

---

### Prerequisites
- Python 3.10+
- Node.js 18+
- Git
- (Optional) Docker + Docker Compose

---
