# ⚛️ IRIS: Intelligent Retrieval and Information System

## 🌟 Project Overview
IRIS is an enterprise-grade, AI-powered documentation and knowledge management platform designed to serve contextual answers based on secure, structured organizational data. It implements a strict 4-level hierarchy (Department -> Team -> Sub-Team -> Project) and advanced Role-Based Access Control (RBAC) at the Vector Database level to ensure sensitive information never leaks.

**Architectural Philosophy:** Event-Driven Architecture (EDA) over heavy, proprietary workflow engines (e.g., Camunda). The focus is on a lean, scalable, and highly reliable microservice setup.

---

## 🛠️ Technology Stack

| Layer | Technology | Purpose | Key NFRs Addressed |
| :--- | :--- | :--- | :--- |
| **Frontend** | **Angular 17+ (Standalone/Signals)** | Intuitive UI, Hierarchy Tree, Role-Gated Views. | NFR5 (Responsiveness) |
| **Backend API** | **Node.js/Express (TypeScript)** | REST API, Business Logic, RBAC Gateway. | NFR5, NFR6 (Asynchronous) |
| **Primary DB** | **PostgreSQL** | Source of Truth: Hierarchy, Users, Roles, Permissions (ACID Compliance). | NFR3 (Data Integrity) |
| **Async & Cache** | **Redis Stack (BullMQ)** | Task Queues for Ingestion, Notifications, and **Automated Expiry Revocation** (The "Time Bomb"). | NFR6, NFR9 (Reliability) |
| **AI/RAG** | **Redis Stack (Vector)** | Vector Database for documentation embeddings. **Metadata Filtering** for core security. | NFR1, NFR2 (Data Leak Prevention) |
| **AI Orchestration** | **LangChain.js** | Manages the RAG pipeline (chunking, embedding, querying LLM). | FR5 (AI Capabilities) |

---

## 🔑 Core Security & Design Features

### 1. **Secure RAG via Metadata Filtering (NFR1)**
The most critical feature. When a search runs, the system dynamically generates a Redis filter based on the user's role and granted access. This filter ensures the Vector DB **only returns relevant, non-private document chunks**, preventing the LLM from ever seeing unauthorized data.

### 2. **Stateless Workflow Engine (FR19, NFR9)**
The **Access Request Workflow** is managed by a custom state machine built on **BullMQ Delayed Jobs**.
* `access-expiry-queue` schedules the automatic revocation of temporary access when the timer expires.
* The system is highly reliable, surviving server restarts and ensuring timed events run correctly.

### 3. **Hierarchical RBAC Enforcement (FR10, FR12)**
Access is controlled at four levels:
* **Database (Postgres):** Holds the explicit `project_access` records.
* **Vector DB (Redis):** Enforces visibility via **metadata filters**.
* **Backend API (Express):** Validates the user's role for every write/read operation.
* **Frontend (Angular):** Renders the UI (e.g., padlock icons) based on role visibility.

---

## 🚀 Getting Started (Initial Setup)

### Prerequisites
* Node.js (LTS version)
* PostgreSQL
* Docker (Recommended for Redis Stack setup)

### Setup Steps

1.  **Database:** Start the PostgreSQL server and run the schema creation scripts (to be added in `./backend/db/schema.sql`).
2.  **Caching/Queue:** Run the Redis Stack container (e.g., via Docker Compose).
3.  **Backend:**
    ```bash
    cd backend/
    npm install
    # Setup environment variables (POSTGRES_URL, REDIS_URL, OPENAI_KEY, etc.)
    npm run dev
    ```
4.  **Frontend:**
    ```bash
    cd frontend/
    npm install
    ng serve
    ```

---

## 📄 Project Documentation

| File | Description |
| :--- | :--- |
| `requirements.txt` | The complete, ratified Functional and Non-Functional requirements (The Source of Truth). |
| `ROLE_BREAKDOWN.md` | Detailed functional constraints and capabilities for USER, SUPERVISOR, and ADMIN. |
| `UI_UX_STRUCTURE.md` | The visual design, component breakdown, and user flow specification for the Angular application. |
| `backend/db/seed.sql` | SQL queries to populate the initial organizational hierarchy data. |