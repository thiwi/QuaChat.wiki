## Architecture Diagram

```mermaid
%%{init: {'flowchart': {'nodeSpacing': 100, 'rankSpacing': 100, 'edgeLength': 120}}}%%
flowchart LR
  %% User Interface
  subgraph User
    U[Browser UI]
  end

  %% Frontend
  subgraph Frontend["Frontend (React + TypeScript + TailwindCSS)"]
    U -->|REST / WebSocket| API[FastAPI API Service]
    U -->|WebSocket| LLM[LLM Service]
  end

  %% API Service
  subgraph API["FastAPI API Service"]
    API -->|"Read/Write Schema & Rules"| PG[(PostgreSQL)]
    API -->|Prompt + Context| LLM
    LLM -->|Generated Python Code| API
  end

  %% Rule Engine
  subgraph Worker["Rule Engine (Celery Worker)"]
    W[Executor] -->|Fetch Active Rules| PG
    W -->|Run Rules on| Src[(External SQL Source)]
    W -->|Store Violations| PG
  end

  %% LLM Service
  subgraph LLMService["Local LLM Service (Mistral 3B via Ollama)"]
    LLM
  end

  %% Styling
  style PG fill:#f9f,stroke:#333,stroke-width:1px
  style Src fill:#ff9,stroke:#333,stroke-width:1px
  style W fill:#9ff,stroke:#333,stroke-width:1px
