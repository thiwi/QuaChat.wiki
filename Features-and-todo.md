# Features & To-Do

This page documents the current capabilities (“Features”) of Valiax and a detailed list of remaining work (“To-Do”) to bring it to a 1.0 release.

---

## 🚀 Features

### 1. Conversational Chat UI  
- **Natural-Language Rule Definition**  
  - `ChatWidget`, `ChatHistory`, `ChatForm`, `ChatHeader` components  
  - Users type in plain English (e.g. “Check that price > 0”) and get back a preview of the generated validation logic  
- **Contextual Column Inclusion**  
  - “Include columns in chat” button to pull live column names into the prompt  
- **Live Editing & Confirmation**  
  - Inline rule preview, floating labels, snackbars for “rule stored” confirmations  
  - Error handling with descriptive messages

### 2. Local LLM Integration  
- **LLM Service**  
  - `/llm_service/main.py` + `llm_service/llm.py`  
  - WebSocket interface: receives `{ prompt, schema }`, returns Python function text  
  - Uses Mistral 3B via `llama.cpp` or Ollama  
- **Prompt Engineering**  
  - Schema + user text → crafted LLM prompt template  
  - Post-processing: ensure minimum safety (basic string sanitization)

### 3. Rule Management & Versioning  
- **CRUD API**  
  - FastAPI endpoints under `/api/db-connections/.../rules` (POST, PUT, GET, DELETE)  
- **Version History**  
  - `rule_versions` table records each update  
- **Metadata**  
  - `rules` stores `name`, `interval`, `severity`, `description`  
  - Client-side forms with fields for each attribute

### 4. Execution Engine  
- **Celery Worker** (`worker/worker.py`)  
  - Periodic task: fetch active rules, execute against target DB, record violations  
  - Configurable schedule: hourly, daily, weekly, monthly  
- **Violation Tracking**  
  - `violations` table: timestamp, rule_id, row_primary_key, error detail

### 5. Dashboard & Analytics  
- **Overview Page** (`frontend/src/pages/Dashboard.tsx`)  
  - KPI tiles (`KpiTiles`): total violations, rules run, error rate  
  - Trend charts (`TrendChart`): violations over time  
  - Top offenders (`TopTables`, `TopRules`) lists  
- **Table-Level Drill-Down**  
  - Click a KPI to see individual row-level errors in a data table  
- **Theming**  
  - Tailwind CSS + custom `theme.ts` colors (purple, green, turquoise, dark-blue)

### 6. Database & Connection Management  
- **Multiple Postgres Sources**  
  - `DatabaseConnectionsDrawer`, `NewDatabaseConnectionModal`, `DatabaseConnectionDetailModal`  
- **Schema Discovery**  
  - FastAPI fetches `information_schema` tables and columns on demand  
- **Persistent Storage**  
  - `connections`, `rules`, `rule_versions`, `rule_sets`, `violations` in PostgreSQL

### 7. Dev Environment & Deployment  
- **Docker Compose** (`infra/docker-compose.yml`)  
  - Services: `postgres`, `redis`, `backend`, `llm_service`, `worker`, `frontend`  
  - Init scripts: `backend/initdb/*.sql` seed sample ecommerce schemas  
- **Localtest.me Ingress** (planned)  
  - `chat.localtest.me`, `api.localtest.me`, `llm.localtest.me` hostnames via `/etc/hosts`

---

## 🛠️ To-Do / Roadmap

### A. Safety & Validation  
1. **Sandboxed Python Execution**  
   - Integrate AST parsing or a restricted execution environment (e.g. `pyodide`, Docker)  
   - Whitelist only safe built-ins and library calls  
2. **Linting & Static Analysis**  
   - Run `flake8`/`pylint` on generated code  
   - Reject or highlight suspicious patterns (e.g. `exec`, `os.system`)

### B. LLM Backend Modularity  
1. **Abstract LLM Adapter**  
   - Define interface for `generate(prompt: string): Promise<string>`  
   - Provide adapters for Mistral, OpenAI, Anthropic, etc.  
2. **Configurable Endpoint**  
   - Expose env var `LLM_BACKEND_URL` or plugin mechanism

### C. UI Polish & Accessibility  
1. **Layout & Spacing Fixes**  
   - Ensure `Rule name` label never overlaps header (adjust `mt` and z-index)  
   - Add consistent `<hr>` separators under all `DialogTitle`s  
   - Increase padding on all modals (min. `p-6`)  
2. **Dark Mode Support** (future-proof)  
3. **ARIA Roles & Labels**  
   - Add `aria-label` to all buttons and form fields  
   - Ensure keyboard navigation in modals

### D. Rule-Set & Workflow Enhancements  
1. **Grouping & Prioritization**  
   - UI to create “rule sets” and assign execution order or priority  
2. **Live Test Mode**  
   - “Run against sample data” button in `NewRuleModal`  
   - Display immediate feedback chart/table without persisting

### E. Security & Multi-Tenancy  
1. **Authentication & RBAC**  
   - Integrate OAuth2 / JWT login in FastAPI  
   - Role management: Admin vs. Reader vs. Editor  
2. **Encryption at Rest & In Transit**  
   - SSL for Postgres, HTTPS for API

### F. Deployment & CI/CD  
1. **Kubernetes Helm Chart**  
   - Configurable values: replicas, resource limits, ingress rules  
2. **GitHub Actions Pipeline**  
   - Build & push Docker images  
   - Run tests (pytest, Playwright)  
   - Deploy to a staging cluster

### G. Testing & Monitoring  
1. **Unit & Integration Tests**  
   - Backend: `pytest` coverage ≥ 80%  
   - Frontend: React Testing Library + Playwright end-to-end  
2. **Health Checks & Metrics**  
   - Expose `/healthz` and Prometheus metrics in FastAPI  
3. **Logging & Alerting**  
   - Centralized logs via ELK or Grafana Loki  

---