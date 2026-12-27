# Briefline

**A multi-agent research and guide studio that turns a single-sentence prompt into a structured, citation-backed Markdown report.**

**Tech Stack:** FastAPI · LangGraph · LangChain Groq (`ChatGroq`) · Tavily Search · React 18 · Vite · SQLite (WAL mode) · JWT (`PyJWT`) · `bcrypt` · ClamAV (`pyclamd`) · `pypdf` · `marked` + `DOMPurify` · Langfuse · Docker Compose · Nginx

---

> This is a showcase repository. Source code is private; access is available on request.  
> Contact: parthsantoki5834@gmail.com

---

## Demo

https://github.com/user-attachments/assets/0013c0dc-60d7-4755-8532-17b25234033c


---

## Problem, Users, and Usefulness

Standard chat interfaces return linear, conversational replies that often lack structure, verifiable citations, or integration with a user's own documents. Turning a brief question into a decision-ready document usually requires manual web searches, reading through PDFs, and formatting the output by hand.

**Target Users:**
- **Students & Researchers:** Building structured study plans, literature breakdowns, and summaries from uploaded PDFs.
- **Engineers & Analysts:** Comparing frameworks, synthesizing technical topics, and querying structured project metrics alongside live web data.
- **Everyday Users:** Converting rough ideas or one-line questions into organized checklists, tables, and actionable guides.

**Why It Is Useful:**
Briefline automates the plan → research → synthesize → export loop in a single workspace, combining live web grounding with private, user-isolated PDFs and streaming every step transparently to the browser.

---

## Key Features

- **Editorial Landing & Authenticated Workspace:** Public landing page (`/`) routed to JWT-protected sign-in (`/login`), registration (`/register`), and the research studio (`/studio`).
- **One-Line Prompt with Configurable Depth:** Users submit a single-sentence prompt and select a research depth (`low`, `medium`, `high`, `ultra_high`) to control how many research rounds and sources are gathered.
- **Real-Time Multi-Agent Progress (SSE):** Streams node transitions (`node_start`, `node_end`), tool executions (`tool_start`, `tool_end`, `tool_error`), and writer tokens over Server-Sent Events with human-readable status updates.
- **User-Scoped Private PDF Library:** Upload PDFs (up to 15 MB), attach them to any prompt, and permanently delete them from both database and disk.
- **Sanitized Markdown Reader & Export:** Renders GitHub Flavored Markdown with comparison tables, checklists, clickable **Sources & References**, one-click clipboard copy, and `.md` file download.
- **Persistent Follow-Up Threads:** Revisit past inquiries from the sidebar, ask follow-up questions in the same thread, or delete threads cleanly.

---

## System Architecture

```mermaid
flowchart LR
    Browser["React + Vite SPA\n(Landing, Auth, Studio)"]
    Proxy["Nginx / Vite Reverse Proxy\n(CSP, 16 MB Upload Limit, Unbuffered SSE)"]
    API["FastAPI Backend\n(Auth, Chat/SSE, Documents, /healthz)"]
    AV["ClamAV Daemon\n(PDF Malware Scan)"]
    Graph["LangGraph Pipeline\n(Supervisor -> Researcher -> Writer -> Deliver)"]
    LLM["Groq Cloud LLM\n(Structured Decisions & Synthesis)"]
    Web["Tavily Search API\n(Live Web Grounding)"]
    PDF["PDF Reader\n(User-Scoped Text Extraction)"]
    MemSQL["Isolated In-Memory SQLite\n(Read-Only Analytics)"]
    AppDB["SQLite (app.db)\n(Users, Docs, Threads, Rate Limits)"]
    CPDB["SQLite (checkpoints.sqlite)\n(WAL-Mode Graph State)"]
    Obs["Langfuse\n(Traces & Tool Spans)"]

    Browser -->|"HTTPS / SSE"| Proxy
    Proxy --> API
    API --> AV
    API --> AppDB
    API -->|"astream_events"| Graph
    Graph --> CPDB
    Graph --> LLM
    Graph --> Web
    Graph --> PDF
    Graph --> MemSQL
    Graph -.->|"Callbacks & Spans"| Obs
```

**Component Responsibilities:**
- **React + Vite SPA:** Manages client-side routing, JWT session state, throttled SSE stream consumption, and sanitized Markdown rendering.
- **Nginx / Vite Proxy:** Serves static assets, enforces security headers (CSP, `X-Frame-Options`, `X-Content-Type-Options`), and proxies `/api` and `/healthz` with buffering disabled for SSE.
- **FastAPI Backend:** Validates environment secrets at startup, enforces rate limits and JWT ownership on all routes, and exposes `/healthz` dependency checks.
- **ClamAV Daemon:** Scans uploaded PDF byte streams for malware before files are accepted.
- **LangGraph Pipeline:** Orchestrates a cyclic `Supervisor → Researcher → Writer → Deliver` state machine with concurrent tool execution and timeouts.
- **SQLite (`app.db` & `checkpoints.sqlite`):** Stores user-scoped metadata, revoked JWTs, rate-limit counters, and LangGraph checkpoints in WAL mode.
- **Langfuse:** Captures nested LLM and tool execution telemetry.

---

## Main Workflow & Failure Handling

```mermaid
sequenceDiagram
    actor User
    participant UI as React UI
    participant API as FastAPI
    participant AV as ClamAV
    participant Graph as LangGraph Engine
    participant Tools as Groq / Tavily / PDF

    User->>UI: Sign in & optionally attach PDF
    opt PDF Upload
        UI->>API: POST /api/upload (Bearer JWT)
        API->>AV: Stream scan PDF bytes
        alt Scanner unavailable (fail-closed) or malware/JS detected
            AV-->>API: Reject
            API-->>UI: 400 / 503 Error
        else Clean PDF
            API-->>UI: Stored in user-isolated directory
        end
    end

    User->>UI: Submit prompt + depth
    UI->>API: POST /api/chat/start (SSE)
    API->>Graph: Stream pipeline execution

    loop Research Rounds (bounded by depth)
        Graph->>Tools: Execute web_search / pdf_reader / database_query
        alt Tool timeout or error
            Tools-->>Graph: Error / timeout caught
            Graph-->>UI: SSE tool_error (pipeline continues)
        else Success
            Tools-->>Graph: <untrusted_source> data
            Graph-->>UI: SSE tool_end
        end
    end

    Graph->>Tools: Writer synthesizes Markdown guide
    Tools-->>UI: SSE token stream
    Graph-->>UI: SSE final (or error if stream drops)
```

---

## Engineering Challenges, Solutions, and Trade-Offs

- **Windows SQLite File-Locking vs. Persistence:**  
  *Challenge:* Default SQLite journaling causes locking errors during concurrent reads/writes and server reloads on Windows.  
  *Solution:* Enabled SQLite **WAL mode**, `PRAGMA foreign_keys=ON`, and `busy_timeout` across `app.db` and `checkpoints.sqlite`, with automatic fallback to `MemorySaver` if `AsyncSqliteSaver` initialization fails.  
  *Trade-off:* SQLite avoids external database infrastructure, though it limits horizontal multi-node write scaling compared to PostgreSQL.

- **Preventing Prompt Injection & XSS from External Content:**  
  *Challenge:* Live web results and user-uploaded PDFs can contain untrusted instructions or malicious HTML/scripts.  
  *Solution:* Wrapped tool outputs in `<untrusted_source>` delimiters with system-level data-only instructions, and sanitized all rendered Markdown HTML on the frontend using `DOMPurify` (enforcing `target="_blank" rel="noopener noreferrer"`).  
  *Trade-off:* Strict sanitization strips raw HTML embeds from reports in favor of safety.

- **Safe Read-Only Analytics Tooling:**  
  *Challenge:* Allowing an LLM agent to run SQL queries against application data risks cross-tenant leaks or destructive statements.  
  *Solution:* Copied only the authenticated user's analytics rows into an ephemeral `:memory:` SQLite database protected by a C-level `set_authorizer()` allowlist, a 2-second `set_progress_handler()` timeout, and clamped row limits.  
  *Trade-off:* Per-query in-memory copying adds slight overhead but guarantees tenant isolation and zero write risk.

- **Bypassing Human-in-the-Loop (HITL) Gate for UX:**  
  *Challenge:* An editorial approval interrupt node (`human_approval`) was implemented in LangGraph, but pausing every run slowed down the one-line-to-guide experience.  
  *Solution:* Routed `writer` directly to `deliver` in the compiled graph while keeping the `human_approval` node and `/api/chat/resume` endpoint intact for future opt-in.

---

## Security, Testing, and Observability

- **Authentication & Authorization:** `bcrypt` password hashing (72-byte guarded, constant-time login), HS256 JWTs with `jti` revocation (`/api/auth/refresh`, `/api/auth/logout`), and per-user ownership checks on all `/api/chat/*` and `/api/documents*` endpoints.
- **Upload & Path Security:** 15 MB upload cap (matched by Nginx `16m`), `pypdf` structural and active JS/Launch inspection, fail-closed-aware ClamAV scanning, per-user document/storage quotas, and `os.path.realpath` + `commonpath` containment.
- **Rate Limiting & Headers:** Atomic SQLite sliding-window rate limits on auth, chat start, and upload endpoints; CORS origin allowlisting; Nginx CSP, `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, and `Referrer-Policy`.
- **Testing:** Automated `unittest` suite (`tests/test_security_and_api.py`) covering `401` auth blocking, CORS, SQLite authorizer bypass vectors and tenant isolation, PDF path traversal, JWT refresh/logout revocation, ClamAV fail-closed `503` behavior, and thread/document delete isolation.
- **Observability:** Structured logging with `X-Request-ID` middleware, `/healthz` dependency checks (database, checkpoints, compiled graph, Langfuse), and Langfuse `@observe` / `CallbackHandler` tracing.

---

## Role and Contributions

**Lead Engineer (Individual) — Parth Santoki:** Designed and built the full-stack system end-to-end—including the FastAPI backend, LangGraph multi-agent pipeline, SQLite persistence and security controls, React + Vite frontend, Nginx reverse-proxy configuration, Docker Compose stack, and automated security/API test suite.
