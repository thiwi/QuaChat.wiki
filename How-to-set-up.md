## 🚀 How to Set Up Valiax Locally

This guide walks you through getting Valiax up and running on your local machine using Docker Compose. You’ll spin up all required services (PostgreSQL, Redis, FastAPI backend, LLM service, worker, and React frontend).

> **Note:** The code currently **mocks** responses from the `llm_service`. If you’re not actively developing LLM prompts or model integration, you can **skip starting the `llm_service` container** to save RAM/CPU.

---

### Prerequisites

1. **Git** (v2.0+)  
2. **Docker** (v20.10+) & **Docker Compose** (v1.29+)  
3. **Node.js** & **npm** (only if you want to run the frontend without Docker)  
4. **Operating System**: macOS, Linux or Windows 10+ (with WSL2)

---

### 1. Clone the Repository

```bash
git clone https://github.com/your-org/valiax.git
cd valiax
````
---

### 2. Prepare the Database

Valiax ships with SQL scripts to bootstrap schemas and seed demo data:

* Inspect `/backend/initdb/*.sql` to adjust schemas or sample data.
* Docker‐Compose will automatically run these on first startup.

---

### 3. Launch the Stack

From the project root:

```bash
docker-compose up --build
```

This command will:

* Pull/build Docker images for **postgres**, **redis**, **backend**, **llm\_service**, **worker**, and **frontend**
* Initialize the database
* Start each service on its assigned port:

  * **PostgreSQL** → `localhost:5432`
  * **Redis**      → `localhost:6379`
  * **FastAPI**    → `localhost:8000`
  * **LLM**        → `localhost:9000` *(optional if you want real LLM responses)*
  * **Worker**     → background Celery process
  * **Frontend**   → `localhost:3000`

> If you opted to skip the `llm_service`, Docker Compose will still bring up the other containers; mocked responses will be used by the backend.

Allow 1–2 minutes for all services to come online. You’ll see log output indicating readiness.

---

### 4. Verify & Explore

1. **API docs**:
   Open [http://localhost:8000/docs](http://localhost:8000/docs) to browse the FastAPI OpenAPI schema and test endpoints.

2. **Frontend**:
   Navigate to [http://localhost:3000/](http://localhost:3000) to launch the Valiax UI.

3. **LLM Service** (Optional):
   If you did start `llm_service` and want to inspect prompts or raw responses, connect a WebSocket client to `ws://localhost:9000`.

---

### 5. (Optional) Running Frontend or Backend Standalone

* **Frontend** (without Docker):

  ```bash
  cd frontend
  npm install
  npm run dev
  ```

* **Backend** (without Docker):

  ```bash
  cd backend
  pip install -r requirements.txt
  uvicorn main:app --reload --host 0.0.0.0 --port 8000
  ```

Be sure to point your `.env`-driven `DATABASE_URL` and `LLM_BACKEND_URL` to the correct hosts.

---

### 6. Common Pitfalls

* **Port conflicts**: Ensure nothing else is listening on ports **3000**, **8000**, **6379**, **5432**, **9000**.
* **Model files**: If you start `llm_service` but haven’t placed Mistral 3B weights in `llm_service/models/`, it will fail—follow your llama.cpp setup instructions.

---

🎉 **Congratulations!** You now have the full Valiax stack running locally with mocked LLM responses by default.
Feel free to open issues or submit PRs if you run into any setup hiccups.
