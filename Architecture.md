### 🚀 Current Features

* **Conversational Chat UI**

  * `ChatWidget`, `ChatHistory`, `ChatForm` & `ChatHeader`
  * Natural-language rule definition and refinement
  * “Include columns in chat” integration

* **Database Connection Management**

  * `NewDatabaseConnectionModal`, `DatabaseConnectionDetailModal`
  * `DatabaseConnectionsDrawer`
  * Support for multiple Postgres sources (ecommerce-db-1 & 2)

* **Schema & Table Exploration**

  * `DatabaseTables`, `TableAccordion`
  * Live fetch of tables and columns via FastAPI

* **Rule CRUD & Execution**

  * `NewRuleModal`, `ShowRuleModal`
  * Save, update and version rules in PostgreSQL
  * Worker (`worker/worker.py`) periodically applies active rules

* **Dashboard & Analytics**

  * `Dashboard`, `KpiTiles`, `TopTables`, `TrendChart`, `TopRules`
  * Visualize violations, trends and top offenders

* **Local LLM Service**

  * `llm_service/llm.py` + `main.py` using Mistral 3B via llama.cpp or Ollama
  * WebSocket interface for generating Python validation functions

* **Backend**

  * FastAPI (`backend/main.py`) REST & WebSocket endpoints
  * Init scripts (`backend/initdb/*.sql`) to bootstrap schema
  * PostgreSQL stores connections, rules, rule\_versions, violations

* **Containerized Dev Environment**

  * `infra/docker-compose.yml` with Postgres, Redis, backend, llm\_service, worker, frontend volumes

---

## 🏗️ Architecture Overview

Valiax is built as a set of loosely-coupled services communicating via REST and WebSocket. Below is a high-level diagram and service layout.

```mermaid
graph TD
  subgraph User
    A[Browser UI]
  end

  subgraph Frontend["Frontend\n(React + TypeScript + Tailwind)"]
    A -->|REST/WebSocket| B[FastAPI API]
    A -->|WebSocket| E[LLM Service]
  end

  subgraph Backend["API Service\n(FastAPI)"]
    B -->|Query schema & save| C[(PostgreSQL)]
    B -->|Prompt + context| E
    E -->|Generated Python| B
  end

  subgraph Worker["Worker\n(Celery or cron)"]
    F[Rule Executor] -->|Fetch rules| C
    F -->|Execute rules on| G[(SQL Source)]
    F -->|Store violations| C
  end

  subgraph “LLM Service”["LLM Service\n(Mistral 3B via llama.cpp/Ollama)"]
    E
  end
```

### 📦 Docker-Compose Layout

```yaml
version: "3"
services:
  postgres:
    image: postgres:15
    environment:
      POSTGRES_DB: Valiax
      POSTGRES_USER: user
      POSTGRES_PASSWORD: password
    volumes:
      - pgdata:/var/lib/postgresql/data
      - ../backend/initdb:/docker-entrypoint-initdb.d

  redis:
    image: redis:7
    ports:
      - "6379:6379"

  backend:
    build: ../backend
    ports: ["8000:8000"]
    environment:
      DATABASE_URL: postgresql://user:password@postgres:5432/Valiax

  llm_service:
    build: ../llm_service
    ports: ["9000:9000"]

  worker:
    build: ../worker
    depends_on:
      - redis

  frontend:
    build: ../frontend
    ports: ["3000:3000"]

volumes:
  pgdata:
```


