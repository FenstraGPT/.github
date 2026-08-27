<div align="center">

# 🪟 Fenestra AI
### The Enterprise AI Operating System & CompanyGPT Platform

<p align="center">
  <b>Transforming service enterprise operations with domain-grounded intelligence, multimodal workflows, and autonomous AI team coordination.</b>
</p>

[![Website](https://img.shields.io/badge/Website-fenestragpt.com-4F46E5?style=for-the-badge&logo=google-chrome&logoColor=white)](https://fenestragpt.com)
[![API Gateway](https://img.shields.io/badge/API-api.fenestragpt.com-0EA5E9?style=for-the-badge&logo=fastapi&logoColor=white)](https://api.fenestragpt.com)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.7+-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Google Gemini](https://img.shields.io/badge/Google_Gemini-3.6_Flash_%7C_3.1_Pro-EA4335?style=for-the-badge&logo=google&logoColor=white)](https://aistudio.google.com/)
[![React](https://img.shields.io/badge/React-19.2+-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![License](https://img.shields.io/badge/License-Proprietary-gray?style=for-the-badge)](LICENSE)

---

</div>

## 🌐 Welcome to the Fenestra Ecosystem

**Fenestra** is an enterprise AI operating system engineered specifically for established and growing service businesses (Windows & Doors, Roofing, HVAC, Garage Doors, Flooring, Kitchen & Bath, Landscaping, and more).

Rather than deploying isolated chatbots, Fenestra builds a business-specific **CompanyGPT** powered by the organization’s **Business DNA**—a unified knowledge graph connecting people, systems, documents, vendor networks, job boards, and standard operating procedures (SOPs).

```mermaid
flowchart TB
    subgraph Client["🖥️ Client Experience (Fenestra-Website)"]
        UI["Conversational Interface & Interactive Demo"]
        JB["Live Simulated Workday JobBoard"]
        Dept["10 AI Departmental Workflows"]
    end

    subgraph Gateway["⚡ Intelligence Gateway (Fenestra-Backend)"]
        Router["Stage 1: Intent Analysis & Smart Model Routing"]
        RAG["Stage 2: Canonical Knowledge Retrieval (BM25)"]
        Gen["Stage 3: Structured Gemini Inference & Code Engine"]
    end

    subgraph Models["🧠 AI Foundation Models"]
        Flash["Google Gemini 3.6 Flash\n(Fast, Realtime Ops, Scheduling)"]
        Pro["Google Gemini 3.1 Pro Preview\n(Deep Reasoning, Blueprints & Auditing)"]
    end

    subgraph Outputs["📦 Enterprise Generative Artifacts"]
        CSV["Automated CSV Reports"]
        SVG["Architecture & Workflow Diagrams"]
        HTML["Interactive Invoices & Dashboards"]
        PY["Automation Scripts"]
    end

    UI --> Router
    Router --> Flash
    Router --> Pro
    RAG --> Gen
    Flash --> Gen
    Pro --> Gen
    Gen --> Outputs
    Outputs --> UI
```

---

## 🏛️ Core Repositories

| Repository | Description | Key Tech Stack |
| :--- | :--- | :--- |
| [**`Fenestra-Website`**](https://github.com/FenstraGPT/Fenestra-Website) | The conversation-first frontend, marketing canvas, and interactive workday simulation engine. | React 19, TypeScript, Vite 7, Tailwind CSS, Radix UI, Lucide Icons |
| [**`Fenestra-Backend`**](https://github.com/FenstraGPT/Fenestra-Backend) | The secure Express + TypeScript intelligence gateway, canonical RAG engine, dynamic Gemini router, and multimodal file generation service. | Node.js, Express, TypeScript, Google Gemini API, Zod, SQLite |
| [**`.github`**](https://github.com/FenstraGPT/.github) | Organization profile, architectural blueprints, standard templates, and enterprise development guidelines. | GitHub Community & CI/CD Specs |

---

## 💡 Key Architectural Pillars

### 1. 🧬 Business DNA Engine
Every enterprise operates with unique tacit knowledge, vendor relationships, pricing formulas, and job stages. Fenestra formalizes this into an operational blueprint that allows AI agents to act with organizational context and executive accuracy.

### 2. 🚦 Smart Model Routing (3-Stage Pipeline)
* **Stage 1 (Intent & Quality Analysis):** Fast pre-flight inference inspects user prompts and multimodal attachments, rating query complexity and assigning optimal model tiers.
* **Stage 2 (Domain Knowledge Grounding):** Ingests verified domain-specific corpora using BM25 lexical indexing and structured section manifests to prevent hallucinations.
* **Stage 3 (Structured Generation):** Executes model calls against Google Gemini 3.6 Flash (for rapid operational queries) or Gemini 3.1 Pro (for complex financial, estimation, and architectural reasoning).

### 3. 📂 Multimodal Ingestion & Generation
* Ingests high-resolution blueprints, multi-page PDFs, spreadsheets, audio memos, and job site imagery (up to 30 MB).
* Autonomously generates ready-to-run business artifacts: CSV schedule exports, JSON schemas, SVG flowcharts, HTML client proposals, and Python data pipelines.

### 4. 👥 10 Autonomous AI Department Roles
Pre-configured operational workflows across core service enterprise departments:
- 📊 **Sales & Estimating** (Takeoffs, material pricing, proposal generation)
- 📅 **Scheduling & Dispatch** (Technician routing, weather contingencies)
- 📦 **Ordering & Procurement** (PO generation, supplier coordination)
- 💰 **Finance & Accounting** (Progress billing, margin auditing)
- 🛠️ **Installation & Field Operations** (Checklists, punch lists, QA verification)
- 🔍 **Measurement & Inspection** (Laser measurement auditing, code compliance)

---

## 🚀 Quick Start for Developers

To run the complete Fenestra ecosystem locally:

### 1. Prerequisites
- **Node.js**: v18.0.0+ (v20+ LTS recommended)
- **Package Manager**: npm v9+
- **Google Gemini API Key**: [Get key from Google AI Studio](https://aistudio.google.com/)

### 2. Clone Repositories
```bash
# Clone the complete workspace
git clone https://github.com/FenstraGPT/Fenestra-Backend.git
git clone https://github.com/FenstraGPT/Fenestra-Website.git
```

### 3. Setup & Start Backend
```bash
cd Fenestra-Backend
npm install
cp .env.example .env

# Edit .env and set your GEMINI_API_KEY
# GEMINI_API_KEY=your_gemini_api_key_here

npm run dev
# Backend running at http://localhost:5000 (API at http://localhost:5000/api)
```

### 4. Setup & Start Frontend
```bash
cd ../Fenestra-Website
npm install
cp .env.example .env.local

# Edit .env.local:
# VITE_BACKEND_URL=http://localhost:5000/api

npm run dev
# Frontend running at http://localhost:3000
```

---

## 🔒 Security, Privacy & Reliability

- 🛡️ **Zero Credential Exposure:** All LLM keys, embeddings, and prompt configurations remain strictly server-isolated within the backend gateway.
- 🧱 **Data Boundary Isolation:** Strict separation between public demonstration knowledge, gated user context, and proprietary customer tenant data.
- 🔁 **Automatic Fallback Recovery:** Graceful degradations and circuit-breakers handle upstream LLM rate limits without interrupting end-user conversation state.
- 👤 **Human-in-the-Loop Safeguards:** Strategic decisions, contract approvals, and financial disbursements require authenticated human sign-off.

---

## 🤝 Contributing & Community Standards

We maintain rigorous standards for type safety, architectural modularity, and operational clarity:

1. **Strict TypeScript:** All shared contracts, API request/response schemas, and content blocks must use strict TypeScript definitions and Zod validation.
2. **Deterministic Fallbacks:** UI components and conversational state machines must handle network interruptions and offline modes gracefully.
3. **Clean Commits:** Follow conventional commits (`feat:`, `fix:`, `docs:`, `refactor:`, `perf:`).

---

## 📬 Contact & Connect

- 🌍 **Official Website:** [fenestragpt.com](https://fenestragpt.com)
- 💼 **Business DNA Assessment:** [Transform your service business](https://fenestragpt.com/#pricing)
- ✉️ **Inquiries & Partnerships:** [sachins@fenestragpt.com](mailto:sachins@fenestragpt.com)

<div align="center">
  <sub>Built with precision by the Fenestra Engineering Team. © 2026 Fenestra AI. All rights reserved.</sub>
</div>
