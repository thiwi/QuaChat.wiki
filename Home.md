# 🧠 Valiax – Data Quality Intelligence. In a Simple Conversation.

**Valiax** is a modern, conversational platform for defining and enforcing **data quality governance** using natural language and Large Language Models (LLMs). It empowers data engineers, data stewards, and analysts to manage validation logic collaboratively, without deep technical knowledge of programming or SQL.

The core idea: define **smart validation rules** through **simple conversations** – and let Valiax take care of translating them into Python functions, executing them, and visualizing the results.

---

## ✨ Key Features

### 🗣️ Conversational Rule Creation
- Interact with a local LLM (e.g., Mistral 3B) to define and refine data quality rules.
- Understand and contextualize database schema automatically.
- Supports rule generation, optimization, and explanation.

### 🧮 Python Rule Engine
- Generated rules are converted into executable Python code.
- Supports versioning of rules and rollback to previous versions.
- Runs validation logic against SQL tables at scheduled intervals.

### 📊 Dashboard Interface
- View violations grouped by database, table, and column.
- Real-time KPIs and historical views.
- Intuitive layout built with TailwindCSS and React.

### 🔧 Fully Local & Modular
- Local deployment using Docker or Kubernetes.
- Privacy-focused: no data leaves your infrastructure.
- Built to be extendable with other LLMs (e.g., GPT-4, Claude) in the future.

---

## 🧱 Architecture Overview


---

## 📦 Current Functionality

- ✅ Connect to PostgreSQL databases and fetch schema metadata.
- ✅ Create rules via chat using table and column context.
- ✅ Translate natural language to Python validation logic.
- ✅ Version rules and group them into rule sets.
- ✅ Run rules at defined intervals (daily, hourly, etc.).
- ✅ Store and display violations in a dashboard.
- ✅ Full local stack with no external API calls.

---

## 🧭 What’s Missing / Work in Progress

The following features are not yet implemented or are in early-stage prototypes:

### 🔐 Python Code Validation
- Validate generated code before storing it.
- Use static analysis (e.g., AST parsing) to reject dangerous or malformed code.

### ⚙️ Pluggable LLM Architecture
- Abstract the LLM interface to support multiple providers.
- Add config for switching between models (Mistral, GPT-4, Claude, etc.).

### 🧑‍💻 Rule Set Management
- Create, activate, and manage rule sets per domain, team, or data source.
- Associate rules with business domains or use cases.

### 🧪 Rule Testing (Pre-Deployment)
- Test a rule against sample data before activating it.
- Display expected violations in a preview mode.

### 👥 Authentication & Multi-User Support
- Implement optional user authentication.
- Role-based permissions (e.g., viewer, editor, admin).

### 📐 UI Improvements
- Increase spacing and fix label overlaps (e.g., "Rule name" input).
- Improve UX in modal dialogs and table views.

### 📦 Deployment Enhancements
- Kubernetes Helm chart.
- Ready-to-run demo with seeded ecommerce data and example rules.
- GitHub Actions for CI/CD.

### ✅ Test Coverage
- Backend: Pytest for API and worker validation.
- Frontend: Playwright or Cypress for UI testing.

---

## 🔧 Technologies Used

| Layer         | Technology |
|---------------|------------|
| Frontend      | React, TypeScript, TailwindCSS, Zustand |
| Backend API   | FastAPI (Python), WebSockets |
| LLM Service   | Mistral 3B (via Ollama) |
| Execution     | Celery + Redis |
| Database      | PostgreSQL |
| Deployment    | Docker, Kubernetes, Ingress |

---

## 🧰 Example Use Case

Imagine you're working with an ecommerce database, and you want to define a data quality rule like:

> “Flag all products with a negative price or a price outside the typical range.”

With Valiax, you can just type this in the chat, and the system will:
- Understand the schema,
- Generate the appropriate Python function,
- Allow you to review and test the rule,
- Schedule it to run daily,
- Store any violations in a structured table.

---

## 📌 Status

**Valiax is currently in Developer Preview stage.**  
You're welcome to explore, contribute, or fork it for your own use cases.

We’re actively working on stability, extensibility, and polishing the UX.

---

## 🤝 Contributions

Contributions are welcome!  
If you want to help with UI polish, LLM integration, or code validation – feel free to open an issue or pull request.

---

## 📬 Contact

If you're interested in collaboration, feedback, or commercial use, don’t hesitate to reach out via [GitHub Discussions](../../discussions) or email.

---

*Built with ❤️ by data engineers – for data teams.*