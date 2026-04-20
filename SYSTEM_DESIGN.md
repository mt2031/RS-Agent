# RS-Agent System Design

## Overview
The RS-Agent is an automated system designed to monitor and process intake emails for Skyline Legal, a real estate law firm. It integrates with existing tools (Outlook, Adobe Sign, CosmoLex, OneDrive, Microsoft Booking) while recommending additional cloud-based infrastructures to handle processing, storage, and user interfaces. The design follows a serverless, event-driven architecture for scalability and cost-efficiency.

## Workflow Description
The workflow follows the 7 phases outlined in the requirements, triggered by incoming emails:

1. **Email Reception (Phase 1)**: Emails arrive at `realestate@skylinelegal.ca` via Outlook webhook. The system ingests and parses the email content, attachments (primarily PDFs), and metadata.

2. **Sender Identification & Routing (Phase 2)**: Classify the sender (e.g., Realtor) using AI/NLP or rule-based logic. Notify the team lead (Henry Zhang) via dashboard for approval. Send auto-reply to the sender.

3. **Information Validation (Phase 3)**: Extract client details (name, email, lawyer, phone) from email body and attachments using OCR/text extraction. Validate formats. If incomplete, request missing info via email; escalate to team lead if unresolved.

4. **Client Engagement (Phase 4)**: Send customized engagement letter via Adobe Sign. Track reads/signatures. Assess if repeat client by querying CosmoLex and confirming with client.

5. **Intake Forms & Document Management (Phase 5)**: Send intake forms (vendor/purchase) via web portal. Track submissions. Auto-create OneDrive folders, save emails (EML) and attachments.

6. **Case Setup in CosmoLex (Phase 6)**: Create matters in CosmoLex via API, sync client data, set status to "active".

7. **Assignment & Scheduling (Phase 7)**: Assign assistants based on rules (e.g., partners delegate). Notify via dashboard. Generate Microsoft Booking links for responsible lawyers, send emails, and integrate with Outlook calendar.

The process is asynchronous, with retries, escalations, and notifications handled via queues and dashboards.

## Workflow Diagram
```mermaid
graph TD
    A[Email Received via Outlook Webhook] --> B[Phase 1: Email Reception]
    B --> C[Phase 2: Sender Identification & Routing]
    C --> D{Team Lead Approval?}
    D -->|Yes| E[Phase 3: Information Validation]
    D -->|No| F[Manual Review]
    E --> G[Extract Client Info]
    G --> H{Missing Info?}
    H -->|Yes| I[Request Missing Info]
    I --> J[Client Response]
    J --> G
    H -->|No| K[Phase 4: Client Engagement]
    K --> L[Send Engagement Letter via Adobe Sign]
    L --> M[Track Signature]
    M --> N{Repeat Client?}
    N -->|Yes| O[Skip Intake]
    N -->|No| P[Phase 5: Intake Forms]
    P --> Q[Send Forms via Web Portal]
    Q --> R[Track Submission]
    R --> S[Phase 5.3: Document Management]
    S --> T[Create OneDrive Folder & Save Files]
    T --> U[Phase 6: CosmoLex Setup]
    U --> V[Create Matter & Sync Client]
    V --> W[Phase 7: Assignment & Scheduling]
    W --> X[Assign Assistant]
    X --> Y[Generate Booking Link]
    Y --> Z[Send Email & Calendar Integration]
```

## Recommended Infrastructures
Given the law firm's lack of mature infrastructure, the following cloud-based setup is recommended. Microsoft Azure is chosen for compatibility with existing Microsoft tools (Outlook, OneDrive, Booking).

### Core Components
- **Cloud Platform**: Microsoft Azure (primary provider for integration with Microsoft 365).
- **Compute**:
  - Azure Functions (serverless) for processing emails, validations, and API calls. Supports event-driven triggers (e.g., webhooks).
  - Azure Logic Apps for workflow orchestration (e.g., conditional routing, notifications).
- **Database**:
  - Azure SQL Database or Azure Cosmos DB for storing sender classifications, client data, case statuses, and metadata. Enables querying for repeat clients and reporting.
- **Storage**:
  - Azure Blob Storage for temporary processing of attachments (e.g., OCR extraction) and backups.
  - OneDrive (existing) for long-term case file storage.
- **Messaging & Queues**:
  - Azure Service Bus or Queue Storage for asynchronous tasks (e.g., notifications, escalations, retries).
- **Web Portal**:
  - Azure App Service or Static Web Apps for hosting the intake form submission portal (secure web forms for clients).
- **Dashboard & Notifications**:
  - Power BI or a custom web app (Azure App Service) for team lead/assistant dashboards. Integrates with Azure SQL for real-time updates.


### Integration Points
- **Existing Tools**: Direct API/webhook integrations with Outlook, Adobe Sign, CosmoLex, OneDrive, Microsoft Booking.
- **Data Flow**: Emails → Azure Functions → Database/Queues → Integrations → Notifications.


## Local Development Plan
To develop the RS-Agent locally before deploying to Azure, we can simulate the environment using open-source tools and mocks. This allows iterative testing without relying on production APIs immediately.

### What We Already Have
Based on the technical requirements, the following APIs, tools, and storage are already available or accessible:
- **Email Service**: Outlook (Microsoft 365) with webhook support for real-time email reception. Dedicated inbox: `realestate@skylinelegal.ca`. API access needs confirmation from IT.
- **Storage**: OneDrive (Microsoft 365) for storing intake forms (PDFs) and case files. API access via Microsoft Graph.
- **E-Signature**: Adobe Sign with API support for sending and tracking engagement letters.
- **Practice Management**: CosmoLex with API available (via Zapier or direct) for creating matters and syncing client data.
- **Scheduling**: Microsoft Booking for generating links and Outlook Calendar for event integration.
- **Local Environment**: Ubuntu 24.04.4 LTS dev container with Git, Docker, Python/Node.js pre-installed.
- **Repository**: Git repo with documentation (requirements, design).

### What We Need to Add
The following are not currently available and need to be set up for local development:
#### Development Tools & Frameworks
- **Programming Language**: Python (for agent logic, API integrations) or Node.js (for serverless-like functions).
- **Frameworks**:
  - FastAPI or Flask for building local APIs/webhooks.
  - LangChain or similar for orchestrating agent workflows and LLM integrations.
  - Celery or RQ for local message queues (simulate Azure Service Bus).
- **Database**: Use CosmoLex?
- **Storage Simulation**: Use Ondrive?
- **Web Portal**: Simple HTML/JS forms or Streamlit for intake form submission portal (not currently available).
- **Dashboard**: Basic web app (Flask/Django) or Jupyter Notebook for team lead/assistant notifications (not currently available).
- **LLM APIs**: OpenAI API (GPT-4 for text extraction, sender classification) or local models (Ollama with Llama) for AI features (not mentioned in requirements, but recommended for advanced extraction).
- **OCR/Text Extraction**: Tesseract or PyMuPDF for PDF processing (attachments are PDFs).
- **Containerization**: Docker for running services (DB, queues, web apps) locally.


