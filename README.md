# Defensa.ai: Legal-Tech SaaS B2B Architecture Case Study

An architectural breakdown of **Defensa.ai**, a specialized AI-powered SaaS platform designed for criminal defense lawyers in Brazil. The platform automates case management, monitors Official Gazettes (Diários Oficiais) in real time, calculates complex prison regime progressions, and drafts high-fidelity legal petitions using Generative AI.

This repository serves as a **public documentation showcase** of the system's architecture, security boundaries, and engineering decisions. The core product code remains proprietary and closed-source.

---

## 🏗️ System Architecture

Defensa.ai utilizes a modern, decoupled microservices-inspired architecture designed for high availability, real-time feedback, and secure data processing.

```mermaid
graph TD
    User[Lawyer Dashboard - Next.js] -->|HTTPS REST / WebSockets| API[FastAPI Gateway]
    API -->|Read/Write| DB[(PostgreSQL)]
    API -->|Task Trigger| Redis[(Redis Broker)]
    
    Redis -->|Queue| Worker[Celery Worker]
    Worker -->|Scrape / Poll| CourtAPI[Court APIs & Official Gazettes]
    Worker -->|Write Status| DB
    
    API -->|Orchestrate Agent| LLM[Google Gemini API]
    LLM -->|Generate Drafts| API
    
    API -->|Send Notifications| WA[WhatsApp API Gateway]
```

### 1. Frontend: Interactive Dashboard (Next.js)
*   **Stack:** Next.js (App Router), Tailwind CSS, Lucide React icons, Recharts (for analytics).
*   **Design Pattern:** Component-driven design, real-time client-state synchronization via WebSockets (for active scrapers and logs monitoring).

### 2. Backend: High-Throughput Gateway (FastAPI)
*   **Stack:** FastAPI (Python 3.11), SQLAlchemy ORM, Pydantic (data validation).
*   **Rationale:** FastAPI was selected for its native support for asynchronous event-driven endpoints (WebSockets) and extreme execution speed, which is crucial for handling multiple concurrent stream logs from background agents.

### 3. Asynchronous Tasks & Cron Scheduling (Celery & Redis)
*   **Stack:** Celery, Redis (as broker and result backend).
*   **Workflow:** Operations like parsing massive PDFs, scraping daily court gazettes, or sending bulk WhatsApp notifications are offloaded to asynchronous Celery workers to prevent blocking the main HTTP event loop.

---

## 🔒 Security, Compliance & LGPD Boundary

Processing criminal law records requires compliance with the **LGPD (Lei Geral de Proteção de Dados)** and the preservation of **attorney-client privilege**. The system isolates data at rest and in transit via the following strategies:

```mermaid
flowchart LR
    subgraph Public Gateway
        A[API Endpoint]
    end
    subgraph Isolated Backend
        B[Anonymization Engine]
        C[(Encrypted PostgreSQL DB)]
    end
    subgraph Third-Party APIs
        D[Jusbrasil API]
        E[Gemini API]
    end
    
    A --> B
    B -->|Sanitized Prompt| E
    B -->|Encrypted Record| C
    B -->|API Request| D
```

1.  **Strict Data Anonymization Engine:**
    *   Before sending any police report, witness statement, or court record to LLM APIs (like Google Gemini), a local regex-based anonymization engine strips out sensitive personal identifiable information (PII) including CPF, RG, full names, addresses, and telephone numbers.
    *   PII is replaced with generic placeholders (e.g., `[DEFENDANT_1]`, `[WITNESS_A]`).
2.  **Row-Level Security (RLS) & Multi-Tenancy:**
    *   Database tables are strictly partitioned. Every query is scoped by the authenticated lawyer's organization ID (`tenant_id`).
    *   Access to case attachments (PDFs, images) is guarded by short-lived, pre-signed URLs with a maximum expiration window of 15 minutes.

---

## 📂 Core Modules & Data Flow

Defensa.ai is structured into modular domains. Below is the detailed sequence flow of the two most complex modules:

### 1. Court Gazette Crawler & Event Notifications
Monitors daily publication journals for specific lawyer OAB numbers or defendant names.

```mermaid
sequenceDiagram
    participant Court as Court Gazettes API
    participant Worker as Celery Worker
    participant DB as database
    participant WS as WebSockets Handler
    participant User as Next.js Client
    
    loop Every 6 hours (Cron)
        Worker->>Court: Fetch daily updates for registered OABs
        Court-->>Worker: Return matches (PDF extracts)
        Worker->>Worker: Parse text & extract relevance index
        Worker->>DB: Save new records with status 'unread'
        Worker->>WS: Push update notification event
        WS->>User: Display desktop alert
    end
```

### 2. Legal Petition Synthesis Agent
Generates contextual defense briefs (e.g., Habeas Corpus, Relaxamento de Prisão) using police reports and current legislation.

1.  **Ingestion:** User uploads a scanned PDF of a police report.
2.  **OCR & Parsing:** System extracts text using Tesseract/OCR engine if scanned, or reads text layers.
3.  **Sanitization:** The Anonymization Engine redacts PII.
4.  **Prompt Engineering & Grounding:** The sanitized text is combined with legal templates (grounded in the Brazilian Penal Code - CP and Criminal Procedure Code - CPP).
5.  **Generation:** The model drafts the document.
6.  **De-anonymization:** The backend restores the client's actual name and details in the document editor before showing it to the lawyer, ensuring no raw data leaked to third-party endpoints.

---

## 📜 Architectural Decision Records (ADRs)

### ADR 001: Choosing SQLite for Development and PostgreSQL for Production
*   **Context:** The application needs a relational database to handle structured foreign key relations between Lawyers, Clients, Cases, and Timeline Events.
*   **Decision:** Use SQLite locally for Zero-Configuration development (speeding up local agent testing) and PostgreSQL in production to leverage concurrent transactional scaling and connection pooling.
*   **Consequences:** Migration files (managed via Alembic) must be kept clean and compatible with both SQL engines (avoiding database-specific dialetics where possible).

### ADR 002: Local PII Sanitization instead of Cloud-based DLP
*   **Context:** General Data Protection Regulation requires PII safety, and third-party AI APIs cannot store or train on client-attorney data.
*   **Decision:** Build a lightweight, custom Python sanitization class in the FastAPI backend rather than subscribing to enterprise cloud DLP services (like Google Cloud DLP).
*   **Consequences:** Lower operating costs and zero external dependencies for regulatory compliance, but requires continuous regex and dictionary updates as new document formats are discovered.
