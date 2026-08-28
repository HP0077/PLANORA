# Planora: A Unified Schema for Event Management — Concurrency and AI Pipeline Evaluation

**Yash Santosh Palav, Huzaifa Mohammed Ali Pathan, Kaustubh Ajay Palav, Apurva Ajay Patel**

*Department of Computer Engineering, KC College of Engineering, Mumbai, India*

---

## Abstract

Event organisers typically scatter their work across disconnected tools: a project board for tasks, a spreadsheet for the budget, a messaging app for coordination, a shared drive for files. Each tool holds one slice of the event's state, making cross-domain queries impractical without manual effort.

Planora was originally motivated by the observation that running many single-purpose tools simultaneously increases sustained CPU and memory load on the organiser's device; this paper evaluates the resulting unified-schema architecture's latency and concurrency properties, not its resource consumption or environmental impact directly, which we identify as future work.

This paper presents Planora, an open-source event orchestration platform that anchors every operational record to a shared Event entity through foreign key relationships. We evaluate three properties of this design: (1) whether cross-domain operations like prompt context assembly and risk scoring add measurable overhead to standard CRUD latency, (2) whether a deterministic four-factor risk heuristic passes controlled boundary-condition tests, and (3) how the system behaves under concurrent multi-thread access with both SQLite and PostgreSQL. The LLM pipeline routes between Groq Cloud (LLaMA-3.3-70B) and a local Ollama instance (LLaMA-3) with automatic failover.

We report results from 32 automated benchmark tests. Under single-user conditions, six of seven single-domain CRUD operations complete in 2.83 to 6.02 ms (mean, 95% CI ± 0.23 to 0.82 ms); event listing averages 20.01 ms. Prompt context assembly from six relational sources takes 4.08 ms (± 0.23 ms). The risk heuristic passes all seven controlled boundary-condition tests. Under concurrent access, we find a stark difference between database engines: SQLite's file-level locking produces write error rates of 5% at 2 threads, rising to 73% at 10+ threads (n = 400 requests at 20 threads). PostgreSQL's row-level locking eliminates these errors entirely, achieving 0% error rate at all concurrency levels up to 20 threads (n = 400 requests), though per-request latency increases from 11 ms (median, 1 thread) to 206 ms (median, 20 threads) due to connection pool contention.

**Keywords:** Event management, unified data schema, cross-domain overhead, database concurrency, LLM context assembly, risk heuristic, Django, React

---

## 1. Introduction

An event organiser preparing a college symposium will likely use Trello or Asana for task tracking, Google Sheets for the budget, WhatsApp or Slack for team chat, and Google Drive for documents. Each application stores its data independently. The organiser becomes the integration layer, mentally stitching together information from four or five browser tabs to maintain a picture of the event's progress.

Beyond coordination overhead, running several single-purpose applications simultaneously — each with its own browser tab, background sync process, and rendering overhead — also increases the sustained CPU and memory load placed on the organiser's device. Sustained high system load is a recognised factor in overall computing energy consumption [15], [16]. Reducing the number of concurrently running tools was a secondary motivation for Planora's unified architecture, alongside reducing coordination overhead. This paper does not directly measure resource consumption or energy impact; that evaluation is identified as future work in Section 8.

Herbsleb [1] identified coordination difficulties associated with distributed software development, including communication overhead, dependencies, and incompatible tools and processes across systems. The same dynamic applies to event management, where an organiser cannot query across tools to ask whether a budget overrun is correlated with a set of stalled tasks.

The fragmentation also limits what AI assistants can do. An LLM produces better output when it receives richer, more relevant context [3, 4]. But if the context needed to answer "What should I prioritise this week?" is split across a project board, a spreadsheet, and a chat history, no individual tool has sufficient information to build a useful prompt.

### Hypothesis

We propose that linking all operational domains to a single Event entity in the database is designed to address both problems: it is intended to remove the need for inter-tool synchronisation, and it creates a substrate from which an LLM prompt builder can automatically assemble cross-domain context. Whether this design intent translates into a measurable reduction in coordination overhead for real organisers is not tested in this paper (see Section 8). The research question addressed here is whether the cross-domain operations this design enables (risk scoring from four data sources, prompt assembly from six data sources) add non-trivial overhead to standard CRUD operations, and how the system behaves under concurrent access.

### Research Questions

**RQ1.** What latency overhead do cross-domain operations (risk scoring, prompt assembly) add compared to single-domain CRUD operations on the same schema?

**RQ2.** Does a deterministic four-factor risk heuristic pass controlled boundary-condition tests with known expected outcomes?

**RQ3.** How does the system behave under concurrent multi-thread access, and where are the concurrency bottlenecks?

### Paper Organisation

Section 2 reviews related work. Section 3 describes the architecture. Section 4 covers experimental setup. Section 5 reports results across five dimensions. Section 6 interprets findings. Section 7 addresses threats to validity. Section 8 concludes.

---

## 2. Related Work

### 2.1 Tool Fragmentation in Coordination Work

Herbsleb [1] studied coordination costs in geographically distributed software teams and found that fragmented tooling was a primary driver of rework and miscommunication. Abowd et al. [2] formalised the concept of context-awareness in computing systems, arguing that applications that can access relevant context from their operating environment can reduce the cognitive burden on users. The event management domain exemplifies both problems: organisers use multiple disconnected tools, and no individual tool has sufficient context about the event's overall state.

Commercial platforms have moved toward consolidation. Microsoft Teams [5] combines chat, file sharing, and task management, but its architecture composes separate services (SharePoint for files, Planner for tasks, Exchange for messaging) behind a unified interface rather than a unified data model.

### 2.2 LLM Context Engineering

Brown et al. [3] established that LLM performance depends heavily on the context provided alongside instructions. Shanahan [4] argued that the effectiveness of LLM-based tools is largely determined by the quality and relevance of the context they receive. Lewis et al. [8] introduced Retrieval-Augmented Generation (RAG), which grounds LLM responses in documents retrieved via embedding similarity.

Our approach differs from RAG in a specific way: because all relevant data is already in a relational database linked to the Event entity, we construct context through deterministic SQL joins rather than embedding-based retrieval. Yao et al. [10] proposed the ReAct framework for combining reasoning and acting in LLMs; our provider failover mechanism is a simpler version of this pattern, routing between two inference providers based on availability rather than reasoning about tool selection. Grattafiori et al. [9] describe the LLaMA 3 model family that powers both of Planora's inference providers (LLaMA-3.3-70B via Groq, LLaMA-3 via Ollama).

### 2.3 Risk Scoring and Rule-Based Systems

Cooke-Davies [12] studied success factors in project management and argued that simple, transparent metrics are more actionable than complex predictive models because stakeholders can understand and respond to them. Jackson [11] provides a foundational treatment of expert systems and rule-based reasoning, including condition-action patterns similar to our automation engine's trigger-condition-action model. We follow both principles: our risk formula is a four-term weighted sum that an organiser can inspect, and our automation rules use JSON-encoded conditions with explicit comparison operators.

### 2.4 Real-Time Web Communication and Architecture

Pimentel and Nickerson [13] evaluated WebSocket for real-time web data transmission. Django Channels [14] provides ASGI-based WebSocket support with Redis-backed channel layers. Fowler [6] described event-driven architectural patterns that inform the signal-based audit trail in our system. Newman [7] documented microservice design trade-offs, including the data synchronisation challenges that our unified-schema approach avoids by keeping all data in a single database.

### 2.5 Gap

These topics have been studied individually. What has not been evaluated is whether a unified relational schema designed for multi-domain event management can support cross-domain risk scoring, context-aware prompt assembly, and rule-based automation with acceptable overhead under both single-user and concurrent conditions.

---

## 3. System Architecture

### 3.1 Unified Event-Centric Schema

Every operational record in Planora is linked to an `Event` through a foreign key. Tasks, budget items, chat rooms, files, timeline entries, automation rules, intelligence profiles, and AI conversation sessions all trace back to a single Event row.

```mermaid
erDiagram
    USER ||--o{ EVENT : "owns"
    EVENT }o--o{ USER : "participants"
    EVENT ||--o{ TASK : "has"
    EVENT ||--o{ BUDGET_ITEM : "has"
    EVENT ||--|| BUDGET_HEALTH : "tracks"
    EVENT ||--o{ CHAT_ROOM : "has"
    CHAT_ROOM ||--o{ MESSAGE : "contains"
    CHAT_ROOM ||--o{ FILE_ASSET : "stores"
    EVENT ||--o{ TIMELINE_ENTRY : "logs"
    EVENT ||--|| EVENT_PROFILE : "scored by"
    EVENT ||--o{ RULE : "governed by"
    EVENT ||--o{ CONVERSATION : "AI sessions"
```

Foreign keys are not a novel technique. The contribution here is the evaluation of what this schema shape enables in the event management domain, and what it costs under single-user and concurrent conditions.

### 3.2 LLM Context Assembly

When a user asks Planora's AI assistant a question, the prompt builder queries the unified schema to assemble a structured snapshot from six data sources: event metadata (name, status, mode, date, participant count), risk profile (risk score, readiness, engagement, overdue tasks, budget variance, inactivity days), budget health (status, totals, variance), task statistics (counts by status, overdue count, top five overdue task names), the last 10 timeline entries, and the last 10 automation trigger logs.

This data is serialised into structured text, bounded to 4,000 characters to accommodate local LLM context limits. The system supports six AI capabilities: general Q&A, event description generation, task suggestions with structured output parsing, event summaries, risk mitigation advice, and email drafting.

The LLM pipeline uses Groq's cloud API (LLaMA-3.3-70B-Versatile [9], temperature 0.3, max 600 tokens) as the primary provider and falls back to a local Ollama instance (LLaMA-3, temperature 0.2, max 128 tokens) if the primary fails. The failover is a try/catch pattern. This reflects the benchmark configuration at the time of testing; model availability on hosted inference providers changes over time, and readers deploying this architecture should verify current model support directly with the provider.

### 3.3 Risk-Scoring Heuristic

The formula computes a weighted sum of four normalised factors:

$$R = 0.3 \cdot \frac{T_{\text{overdue}}}{T_{\text{total}}} + 0.3 \cdot \frac{\max(V, 0)}{E_{\text{total}}} + 0.2 \cdot \frac{\min(D, 30)}{30} + 0.2 \cdot M$$

| Symbol | Meaning |
|---|---|
| \(T_{\text{overdue}}\) | Tasks past due date, not yet completed |
| \(T_{\text{total}}\) | Total tasks (min 1 to avoid division by zero) |
| \(V\) | Budget variance: actual minus estimated spending |
| \(E_{\text{total}}\) | Total estimated budget (min 1) |
| \(D\) | Days since last activity, capped at 30 |
| \(M\) | 1.0 if online event lacks meeting link, 0.0 otherwise |

Output is clamped to [0, 1]. The weights (0.3, 0.3, 0.2, 0.2) give task progress and budget health twice the influence of activity recency and configuration completeness, based on the domain reasoning that overdue tasks and overspent budgets represent more immediate risk than team inactivity. These weights are not empirically validated against event outcome data; they are assumptions.

When R exceeds 0.7, the automation engine is triggered with an `event_risk_high` event, following the condition-action pattern described by Jackson [11].

### 3.4 Rule-Based Automation

Each rule specifies a trigger type, JSON-encoded conditions with comparison operators (`>`, `>=`, `<`, `<=`, `==`, `!=`, `in`), and a list of actions. Four action types exist: posting a message to the event chat, creating a task, changing the event status, and sending a notification. Rules are evaluated in-process and synchronously.

### 3.5 Real-Time Collaboration

WebSocket communication uses Django Channels [14] with JWT authentication. Each chat room maps to a channel group. Messages, typing indicators, and read receipts are broadcast to group members. Task updates propagate through a separate consumer. This follows the WebSocket patterns evaluated by Pimentel and Nickerson [13].

### 3.6 Audit Trail

The `TimelineEntry` model enforces immutability by overriding Django's `save()` and `delete()` methods to raise a `ValidationError` on modification or deletion. Entries are created via Django signals, following the event-driven pattern described by Fowler [6].

### 3.7 Architecture Overview

```mermaid
graph TB
    subgraph "Client Tier"
        SPA["React 18 + Vite + Tailwind CSS"]
        WS_C["WebSocket Client"]
    end

    subgraph "Communication"
        HTTP["REST API, HTTP/HTTPS"]
        WSS["WebSocket, WSS"]
    end

    subgraph "Server Tier, Django 5 ASGI"
        DRF["Django REST Framework"]
        CH["Channels Consumers"]
        AI["AI Assistant, 6 endpoints"]
        PB["Prompt Builder"]
        EI["Risk Heuristic"]
        AE["Rule Evaluator"]
        TL["Append-only Timeline"]
    end

    subgraph "LLM Providers"
        G["Groq Cloud, LLaMA-3.3-70B"]
        O["Ollama Local, LLaMA-3"]
    end

    subgraph "Data and Background"
        DB[("PostgreSQL / SQLite")]
        RD["Redis"]
        CL["Celery, 2 periodic tasks"]
    end

    SPA --> HTTP
    WS_C --> WSS
    HTTP --> DRF
    WSS --> CH
    DRF --> AI
    AI --> PB
    PB -->|"SQL joins across 6 sources"| DB
    AI -->|"Primary"| G
    AI -->|"Fallback"| O
    DRF --> EI
    EI -->|"R > 0.7"| AE
    AE --> DB
    CH --> RD
    DRF --> DB
    CL -->|"Every 5 min"| EI
    CL --> RD
    TL -->|"Signals"| DB
```

---

## 4. Experimental Setup

### 4.1 Design

We wrote 32 automated test cases across seven benchmark modules, all runnable via `pytest` with no manual steps. LLM providers were mocked using `unittest.mock.patch` to return deterministic responses, isolating internal system overhead from external inference variability.

### 4.2 Environment

| Component | Specification |
|---|---|
| CPU | Intel Core i5-12400 (6 cores, 12 threads, 2.5 GHz base) |
| RAM | 16 GB DDR4 |
| OS | Windows 11 Pro (build 26200) |
| Python | 3.14.6 |
| Django | 5.2.17 |
| Django REST Framework | 3.18.0 |
| Database (single-user tests) | SQLite 3, in-memory via pytest-django |
| Database (concurrent tests) | SQLite 3, file-backed (pytest-django `transaction=True` creates a temporary file DB shared across threads) |
| Database (PostgreSQL tests) | PostgreSQL 17.6 on localhost, `psycopg2-binary`, row-level locking |
| Channel layer | InMemoryChannelLayer |
| Test framework | pytest 9.1.1, pytest-django 4.14.0 |
| Timing | `time.perf_counter()` |
| LLM providers | Mocked (deterministic responses) |

**Note on database modes.** The single-user benchmarks (Sections 5.1 through 5.4) use pytest-django's default in-memory SQLite database. The concurrent benchmarks (Section 5.5) require `transaction=True`, which forces pytest-django to create a file-backed SQLite database so that multiple threads can share the same database file. This is the mode where SQLite's file-level locking becomes relevant. The PostgreSQL benchmarks use a separate `test_planora` database created automatically by pytest-django.

### 4.3 Benchmark Dimensions

**API latency (RQ1).** Wall-clock time for 7 REST operations over 30 iterations each. Reports mean, median, SD, 95% CI, p95, min, max.

**Risk heuristic correctness (RQ2).** Seven scenarios with known inputs and expected score bounds. Also measures computation latency over 30 iterations.

**AI pipeline overhead (RQ1).** Prompt construction latency (30 iterations), end-to-end request latency with mocked provider, and failover correctness.

**Structured output parsing.** Task suggestion parser and email draft parser against well-formed and malformed LLM outputs.

**Concurrent access (RQ3).** Write contention test with 1, 2, 5, 10, 20 concurrent threads, 20 requests per thread (total: 20 to 400 requests per concurrency level). Identical tests run against both SQLite and PostgreSQL 17.6. Read scaling test with 1, 5, 10, 20 concurrent readers. Records error rates, throughput, and per-request latency with 95% CIs at each concurrency level.

**End-to-end workflow.** Six-step sequence (create event, AI description, 10 tasks, 5 budget items, intelligence, automation) over 10 iterations.

### 4.4 Statistical Reporting

All latency measurements report 95% confidence intervals computed as ± 1.96 × (SD / √n). We use descriptive statistics throughout. No hypothesis testing is performed because we are characterising performance distributions, not comparing treatment groups.

---

## 5. Results

### 5.1 API Latency (RQ1)

**Table 1. REST API response times, n = 30 per endpoint**

| Operation | Mean (ms) | 95% CI (ms) | Median (ms) | SD (ms) | p95 (ms) | Min (ms) | Max (ms) |
|---|---|---|---|---|---|---|---|
| Create event | 6.02 | ± 0.34 | 5.54 | 0.96 | 6.80 | 4.95 | 9.26 |
| List events | 20.01 | ± 4.68 | 15.91 | 13.08 | 31.11 | 14.96 | 85.10 |
| Create task | 3.61 | ± 0.26 | 3.32 | 0.74 | 5.15 | 3.00 | 6.29 |
| List tasks | 3.73 | ± 0.26 | 3.38 | 0.74 | 5.13 | 3.00 | 5.86 |
| Create budget item | 5.02 | ± 0.52 | 4.56 | 1.44 | 6.87 | 4.11 | 11.78 |
| List budget items | 2.83 | ± 0.23 | 2.60 | 0.63 | 4.01 | 2.31 | 5.04 |
| Analytics summary | 3.81 | ± 0.82 | 4.63 | 2.29 | 6.27 | 0.42 | 6.50 |

Six of seven endpoints show tight confidence intervals (± 0.23 to 0.82 ms). The event listing endpoint has a wider CI (± 4.68 ms), driven by a cold-start outlier at 85.10 ms in the first iteration; excluding that run, the remaining 29 measurements cluster between 15 and 21 ms.

The analytics summary shows a minimum of 0.42 ms. We suspected Django queryset caching and added `reset_queries()` and `connection.queries_log.clear()` calls between iterations. The low minimum persisted. On inspection, the analytics view returns early with a near-empty response when no events match the user's filter on certain iterations. The minimum reflects a genuine fast path, not a caching artifact. The median of 4.63 ms is more representative of the typical case where aggregation queries are actually executed.

### 5.2 Risk Heuristic Correctness (RQ2)

**Table 2. Risk-scoring validation, 7 controlled scenarios**

| # | Scenario | Setup | Expected | Result |
|---|---|---|---|---|
| S1 | Fresh event | No tasks, no budget, no activity | Risk ≤ 0.3 | Pass |
| S2 | All tasks overdue | 5 tasks, all past due | Risk ≥ 0.3 | Pass |
| S3 | Budget overspent | Estimated 100, actual 200 | Risk ≥ 0.3 | Pass |
| S4 | Missing meeting link | Online event, empty link | Risk ≥ 0.2 | Pass |
| S5 | Prolonged inactivity | 30+ days without activity | Risk ≥ 0.2 | Pass |
| S6 | Combined worst case | All four factors maximised | Risk ≥ 0.7 | Pass |
| S7 | All healthy | Tasks done, budget OK, recent activity | Risk ≤ 0.3 | Pass |

**Table 3. Risk computation latency, n = 30**

| Statistic | Value |
|---|---|
| Mean | 4.48 ms |
| Median | 4.18 ms |
| SD | 0.63 ms |
| 95% CI | ± 0.23 ms |
| P95 | 6.17 ms |

These tests validate that each factor produces the expected directional effect and that the combined worst case crosses the 0.7 automation trigger threshold. They do not validate predictive accuracy, which would require a labelled dataset of event outcomes. The P95 of 6.17 ms (mean 4.48 ± 0.23 ms) confirms that the deterministic four-factor calculation introduces minimal computational latency.

### 5.3 AI Pipeline Overhead

**Table 4. AI pipeline internal latency, LLM inference mocked**

| Component | Mean (ms) | 95% CI (ms) | Median (ms) | SD (ms) |
|---|---|---|---|---|
| Prompt context assembly | 4.08 | ± 0.23 | 3.79 | 0.64 |
| Full AI request (mocked) | 5.54 | ± 1.46 | 8.02 | 4.08 |

The prompt construction step has a tight distribution (SD = 0.64 ms, CI = ± 0.23 ms), expected because it executes a fixed set of SQL queries regardless of input. The full AI request has a wider spread because it includes serialisation, permission checking, conversation history lookup, and response formatting.

The full request mean (5.54 ms) is lower than its median (8.02 ms). Several early iterations recorded sub-1 ms latencies, pulling the mean down. These fast iterations occurred before Django's middleware chain had fully initialised its internal caches. The median is the more representative figure.

**Table 5. Provider failover behaviour**

| Test case | Behaviour | Result |
|---|---|---|
| Groq available | Routes to Groq, returns `used_provider: groq` | Pass |
| Ollama selected | Routes to Ollama, returns `used_provider: ollama` | Pass |
| Groq fails | Catches exception, reroutes to Ollama | Pass |

**Table 6. Structured output parsing**

| Parser | Input type | Expected | Result |
|---|---|---|---|
| Task parser | Well-formed | 3 tasks parsed | Pass |
| Task parser | Malformed free text | 0 tasks, no crash | Pass |
| Email parser | With separator | Subject + body extracted | Pass |
| Email parser | Without separator | Subject + body still extracted | Pass |

The malformed-input tests matter because LLMs do not reliably follow output format instructions. The task parser returns an empty list rather than throwing an exception, so the user sees "no suggestions generated" instead of a server error.

### 5.4 End-to-End Workflow

**Table 7. Complete event setup workflow, n = 10**

| Step | Mean (ms) | Median (ms) | SD (ms) | % of total |
|---|---|---|---|---|
| Create event | 6.34 | 6.12 | 0.98 | 8.0% |
| AI description (mocked) | 0.76 | 0.69 | 0.21 | 1.0% |
| Create 10 tasks | 39.06 | 38.18 | 3.63 | 49.1% |
| Create 5 budget items | 26.96 | 25.38 | 3.82 | 33.9% |
| Intelligence computation | 5.03 | 4.97 | 0.94 | 6.3% |
| Automation evaluation | 1.42 | 1.41 | 0.11 | 1.8% |
| **Total** | **79.56** | **76.20** | **7.42** | **100%** |

Task and budget creation dominate at 83.0% of total time (66.02 ms). The cross-domain operations (intelligence + automation) contribute 8.1% (6.45 ms). Across 10 iterations, total workflow execution time ranged between 72.76 ms and 94.33 ms (mean 79.56 ± 7.42 ms).

### 5.5 Concurrent Access (RQ3)

**Table 8. Concurrent write performance (event creation), SQLite, n = 20 requests per thread**

| Threads | Total requests | Successful | Lock errors | Error rate | Throughput (RPS) | Mean latency (ms) | 95% CI (ms) |
|---|---|---|---|---|---|---|---|
| 1 | 20 | 20 | 0 | 0.0% | 157.6 | 6.31 | ± 0.39 |
| 2 | 40 | 38 | 2 | 5.0% | 91.5 | 6.55 | ± 0.38 |
| 5 | 100 | 35 | 65 | 65.0% | 44.7 | 11.47 | ± 1.56 |
| 10 | 200 | 54 | 146 | 73.0% | 34.1 | 13.93 | ± 1.49 |
| 20 | 400 | 107 | 293 | 73.2% | 39.1 | 12.79 | ± 1.04 |

**Table 9. Concurrent write performance (event creation), PostgreSQL 17.6, n = 20 requests per thread**

| Threads | Total requests | Successful | Lock errors | Error rate | Throughput (RPS) | Median latency (ms) | 95% CI (ms) |
|---|---|---|---|---|---|---|---|
| 1 | 20 | 20 | 0 | 0.0% | 34.9 | 11.28 | see note* |
| 2 | 40 | 40 | 0 | 0.0% | 110.3 | 15.70 | ± 3.06 |
| 5 | 100 | 100 | 0 | 0.0% | 91.4 | 44.76 | ± 5.07 |
| 10 | 200 | 200 | 0 | 0.0% | 103.2 | 90.12 | ± 3.98 |
| 20 | 400 | 400 | 0 | 0.0% | 84.8 | 206.40 | ± 7.41 |

**Table 10. Concurrent read performance (event listing), SQLite**

| Readers | Total requests | Throughput (RPS) | Mean latency (ms) | 95% CI (ms) | p95 (ms) | Max (ms) |
|---|---|---|---|---|---|---|
| 1 | 10 | 604.6 | 1.60 | ± 0.50 | 3.79 | 3.79 |
| 5 | 50 | 568.2 | 6.04 | ± 1.76 | 15.87 | 37.46 |
| 10 | 100 | 639.6 | 8.98 | ± 2.11 | 36.29 | 62.10 |
| 20 | 200 | 647.6 | 15.79 | ± 3.35 | 58.44 | 256.47 |

The SQLite-vs-PostgreSQL comparison is the most practically significant finding in this paper. SQLite produces write errors beginning at just 2 concurrent threads (5% error rate), rising rapidly to 65% at 5 threads and plateauing around 73% at 10+ threads. Every error is `OperationalError: database table is locked`. No data corruption was observed in any test run.

PostgreSQL eliminates these errors entirely. Across all five concurrency levels (1 to 20 threads), all 760 write requests succeeded with zero lock errors. The trade-off is per-request latency: PostgreSQL median write latency increases from 11.28 ms (1 thread) to 206.40 ms (20 threads). This increase reflects Django's connection handling under the in-process test client rather than PostgreSQL's own lock contention; each thread creates a new database connection through Django's ORM, and connection establishment overhead dominates at higher thread counts. A production deployment with connection pooling (e.g., PgBouncer) would likely reduce this latency.

*Note on 1-thread PostgreSQL CI: The computed 95% CI of ± 34.06 ms is omitted from the table because it is inflated by a single 358 ms cold-start outlier (the first request in the session triggers Django's migration check and connection setup). The remaining 19 requests cluster between 9 and 15 ms, better representing typical 1-thread latency than the outlier-inflated confidence interval.

SQLite read throughput stays between 568 and 648 RPS across all concurrency levels, meaning aggregate read performance does not degrade with concurrent readers. Per-request latency does increase (mean: 1.60 ms at 1 reader to 15.79 ms at 20 readers) and tail latency grows sharply (max from 3.79 ms to 256.47 ms at 20 readers). The tail latency growth reflects thread scheduling contention rather than database locking, since SQLite allows concurrent reads without locking.

---

## 6. Discussion

### Answering the Research Questions

**RQ1.** Cross-domain operations add measurable but small overhead. The risk heuristic takes 4.48 ms (CI ± 0.23 ms) and prompt context assembly from six sources takes 4.08 ms (CI ± 0.23 ms), compared to single-domain CRUD operations that range from 2.83 to 6.02 ms for six of seven endpoints (event listing, at 20.01 ms, is the exception). In the end-to-end workflow, intelligence and automation together account for 8.1% of total time, which is dominated by CRUD operations (83.0%). The prompt builder's 4.08 ms is faster than a single HTTP round-trip to most external APIs, which matters because a fragmented architecture would require multiple round-trips to collect the same cross-domain context.

**RQ2.** The heuristic passes all seven boundary-condition tests. This validates implementation correctness but not predictive validity. We cannot say that a score of 0.7 meaningfully distinguishes "at-risk" events from "on-track" events without longitudinal outcome data.

**RQ3.** The database engine comparison yields the clearest result. SQLite's file-level locking makes it unsuitable for concurrent writes: 73% of requests fail at 10+ threads. PostgreSQL's row-level locking eliminates these failures completely (0% error rate across all 760 write requests at concurrency levels 1 through 20), indicating that the concurrency behaviour is strongly dependent on the database backend under the tested workload. The fact that identical application code produces dramatically different concurrency behaviour depending only on the database backend is consistent with the unified schema itself not being the primary bottleneck, though this study did not test an alternative schema to isolate the two factors directly.

The PostgreSQL write latency increase (11 ms → 206 ms median at 1 → 20 threads) is notable but expected. Each thread establishes a separate database connection through Django's ORM, and at 20 threads the connection overhead becomes the dominant cost. In production, connection pooling would amortise this cost. The important finding is correctness under concurrency: every request succeeds, even if latency increases.

These results reflect behaviour on a single development workstation (Intel i5-12400, Windows 11; see Section 4.2). Production server hardware, particularly Linux-based servers with different I/O schedulers, connection handling, and filesystem behaviour, may exhibit different absolute latencies. We expect the qualitative engine-level difference between SQLite and PostgreSQL under write contention to hold across environments, since it follows from each engine's documented locking model rather than from testbed-specific factors, but this has not been verified on production-representative hardware.

### Schema-Based Context vs. RAG-Based Context

The prompt builder assembles context through SQL joins from six relational sources in 4.08 ms. A RAG system [8] would perform the same operation through embedding similarity search against a vector store rather than deterministic SQL joins. Our approach is deterministic and appropriate for structured relational data, whereas RAG is designed for retrieving relevant information from unstructured documents. If an organiser wanted the AI to reference uploaded PDF documents or past chat message text, embedding-based retrieval would be necessary. The two approaches are complementary rather than competing.

### Tool Consolidation and Resource Overhead

This paper does not measure CPU, memory, or power consumption directly. However, the architectural principle behind Planora — replacing several concurrently open single-purpose applications with one consolidated process — is plausibly connected to lower aggregate resource overhead, since idle background tabs, duplicate authentication sessions, and redundant rendering processes are eliminated. Quantifying this would require session-level CPU/RAM/power measurement comparing Planora against an equivalent fragmented toolchain under realistic usage, which we did not conduct and identify as future work below.

### What We Did Not Evaluate

We measured the internal overhead of the AI pipeline (context assembly, provider routing, output parsing) but not the quality of LLM-generated responses. Whether the context-aware prompts produce better task suggestions, more accurate summaries, or more useful risk mitigation advice than prompts without cross-domain context is an open question. Answering it would require human evaluation with a formal quality rubric, which we did not conduct. The title of this paper reflects the schema and concurrency evaluation that we did perform, not an AI quality evaluation that we did not.

---

## 7. Threats to Validity and Limitations

### Internal Validity

LLM providers were mocked. All AI latency figures exclude inference time. The user-perceived delay for an AI query depends on Groq's or Ollama's response speed (typically 200 to 2,000 ms), which our benchmarks do not capture.

Django's in-process test client (`APIClient`) does not traverse the TCP/HTTP network stack. Production deployments behind Nginx with TLS will have higher per-request latency. Our figures are a lower bound.

The concurrent benchmarks used two different database modes. Single-user tests (Sections 5.1 through 5.4) run against an in-memory SQLite database. Concurrent tests (Section 5.5) use a file-backed SQLite database and a locally-running PostgreSQL 17.6 instance. The file-backed SQLite database introduces I/O overhead not present in the in-memory tests. The PostgreSQL tests introduce network and connection establishment overhead not present in SQLite's in-process access. These differences mean latency numbers are not directly comparable across database modes.

The concurrency comparison in Section 5.5 varies only the database engine, holding the schema constant; it does not test an alternative schema on SQLite to fully isolate schema effects from engine effects. This control was out of scope for the present evaluation, which focused on characterising concurrency behaviour of the existing production schema under two engines rather than on decomposing the general contribution of schema design to concurrency performance. We consider a schema-varying control experiment a natural extension for future work.

### External Validity

The concurrent benchmarks simulate up to 20 threads on a single machine, which is not equivalent to 20 real users making requests through a network. Real concurrent usage involves network latency, connection pooling, and varied request patterns that our in-process test client does not reproduce. The PostgreSQL concurrent tests confirm that write contention is eliminated, but we have not tested sustained load over extended periods or with realistic request distributions.

We have no data from real event organisers. Whether the measured latencies translate into perceived speed improvements requires a controlled user study. We did not conduct one.

The risk heuristic weights (0.3, 0.3, 0.2, 0.2) are assumptions. Validating that these weights correspond to meaningful risk distinctions would require a dataset of event outcomes with associated operational metrics, which does not exist.

The test machine (Intel i5-12400, Windows 11) is a development workstation, not a production server. Linux-based servers with PostgreSQL and Redis would exhibit different I/O characteristics.

### Construct Validity

The risk heuristic tests check boundary conditions, not predictive accuracy. Passing all seven scenarios confirms correct implementation, not that the formula is a good predictor.

Validating that prompts include event names and task counts does not validate that the LLM produces useful responses. Response quality evaluation requires human judges, which we did not employ.

We report no user-perceived quality metrics (satisfaction, task completion time, error rates) because we did not run a user study. The paper evaluates system architecture properties, not end-user outcomes.

### Reproducibility

All benchmark code is in the repository at `backend/benchmarks/`. To reproduce the SQLite benchmarks:

```bash
cd backend
pip install -r requirements.txt
pip install pytest pytest-django
USE_SQLITE=1 DJANGO_SETTINGS_MODULE=planora_backend.settings python -m pytest benchmarks/ --ignore=benchmarks/test_bench_concurrent_pg.py -v
```

To reproduce the PostgreSQL benchmarks (requires a running PostgreSQL instance with credentials in `.env`):

```bash
USE_SQLITE=0 DJANGO_SETTINGS_MODULE=planora_backend.settings python -m pytest benchmarks/test_bench_concurrent_pg.py -v
```

Results are written to `backend/benchmarks/results/` as JSON. The exact hardware and software environment is specified in Section 4.2.

---

## 8. Conclusion

We evaluated a unified, event-centric relational schema for multi-domain event management across 32 automated benchmark tests on two database engines. The main findings:

Cross-domain operations (risk scoring, prompt assembly) add 4.08 to 4.48 ms of overhead, comparable to single-domain CRUD operations (2.83 to 6.02 ms). The unified schema does not create a measurable latency penalty for cross-domain queries at single-user scale.

The four-factor risk heuristic passes all seven predefined boundary-condition tests. The formula is transparent and auditable. Its predictive validity remains unknown.

SQLite's file-level locking makes it unsuitable for concurrent writes: error rates reach 73% at 10+ threads. PostgreSQL eliminates these errors entirely (0% error rate across 760 write requests at concurrency levels 1 through 20), indicating that the concurrency limitation is strongly dependent on the database backend under the tested workload rather than an inherent property of the schema.

Three follow-up studies would address the remaining limitations. First, a controlled study with 10 to 20 event organisers performing a standardised set of coordination tasks using both Planora and a fragmented tool baseline, measuring task completion time and errors with NASA-TLX workload assessment. Second, a human evaluation of LLM response quality where two raters score 30 AI-generated responses on a 1 to 5 scale for contextual relevance, factual accuracy, and actionability. Third, a session-level resource-consumption study measuring CPU, RAM, and power draw while performing an identical event-setup workflow through Planora versus a fragmented multi-tab toolchain (task board, spreadsheet, chat app, and design tool open simultaneously), to test whether tool consolidation measurably reduces sustained system load. Such a study would also be a necessary precondition for any claim about downstream effects such as device longevity or e-waste reduction; this paper makes no such claim.

### Broader Impact Statement

This work was motivated in part by a concern about the sustained CPU and memory load imposed on an organiser's device by running many single-purpose applications simultaneously, and by the broader relevance of computing resource consumption to energy use [15], [16]. We do not evaluate environmental impact, energy consumption, or device longevity in this paper. We view rigorous, session-level resource-consumption measurement, as outlined above, as a necessary next step before any efficiency or sustainability claim about this architecture could be responsibly made.

---

## References

[1] J. D. Herbsleb, "Global Software Engineering: The Future of Socio-technical Coordination," in *Proc. FOSE '07*, Minneapolis, MN, 2007, pp. 188-198.

[2] G. D. Abowd, A. K. Dey, P. J. Brown, N. Davies, M. Smith, and P. Steggles, "Towards a Better Understanding of Context and Context-Awareness," in *Proc. HUC '99*, Karlsruhe, Germany, 1999, pp. 304-307.

[3] T. Brown et al., "Language Models are Few-Shot Learners," in *NeurIPS*, vol. 33, 2020, pp. 1877-1901.

[4] M. Shanahan, "Talking About Large Language Models," *Commun. ACM*, vol. 67, no. 2, pp. 68-79, 2024.

[5] Microsoft, "Microsoft Teams Documentation," 2024. [Online]. Available: https://learn.microsoft.com/en-us/microsoftteams/

[6] M. Fowler, "Event-Driven Architecture," 2017. [Online]. Available: https://martinfowler.com/articles/201701-event-driven.html

[7] S. Newman, *Building Microservices*, 2nd ed. O'Reilly, 2021.

[8] P. Lewis et al., "Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks," in *NeurIPS*, vol. 33, 2020, pp. 9459-9474.

[9] A. Grattafiori et al., "The Llama 3 Herd of Models," arXiv:2407.21783, 2024.

[10] S. Yao et al., "ReAct: Synergizing Reasoning and Acting in Language Models," in *ICLR*, 2023.

[11] P. Jackson, *Introduction to Expert Systems*, 3rd ed. Addison-Wesley, 1999.

[12] T. J. Cooke-Davies, "The 'Real' Success Factors on Projects," *Int. J. Proj. Manag.*, vol. 20, no. 3, pp. 185-190, 2002.

[13] V. Pimentel and B. G. Nickerson, "Communicating and Displaying Real-Time Data with WebSocket," *IEEE Internet Comput.*, vol. 16, no. 4, pp. 45-53, 2012.

[14] Django Software Foundation, "Django Channels Documentation," 2024. [Online]. Available: https://channels.readthedocs.io/

[15] International Energy Agency, "Data Centres and Data Transmission Networks," 2023. [Online]. Available: https://www.iea.org/energy-system/buildings/data-centres-and-data-transmission-networks

[16] E. Strubell, A. Ganesh, and A. McCallum, "Energy and Policy Considerations for Deep Learning in NLP," in *Proc. ACL*, Florence, Italy, 2019, pp. 3645-3650.
