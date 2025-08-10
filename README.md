
# DiagniX – AI-Powered Healthcare Vault using the Cloudflare Stack

**DiagniX** is an advanced, privacy-first healthcare data platform built entirely on the [Cloudflare Developer Platform](https://developers.cloudflare.com/). It allows users to securely store medical records, analyze health trends using AI, and generate smart health summaries via QR codes. With end-to-end encryption, multilingual support, and real-time analytics, DiagniX redefines digital health accessibility and intelligence in India and beyond.

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
  - [Core Vault](#1-core-vault-features)
  - [AI-Enhanced Features](#2-ai-enhanced-features)
  - [Innovation](#3-innovation)
  - [Accessibility & UX](#4-accessibility--ux)
  - [Analytics & Observability](#5-analytics--observability)
  - [DevOps & Deployment](#6-devops--deployment)
- [Tech Stack](#tech-stack)
- [Architecture Diagram](#architecture-diagram)
- [Folder Structure](#folder-structure)
- [Setup & Deployment](#setup--deployment)
- [License](#license)
- [Contact](#contact)

---

##  Overview

DiagniX is a full-stack AI health vault that enables patients and providers to interact with medical records securely, analyze trends with LLMs, generate multilingual summaries, and access data via a simple QR code. Designed using Cloudflare’s edge-first services, it ensures privacy, low latency, and compliance (HIPAA/GDPR-ready).

---

##  Features

### 1. Core Vault Features

| Feature                                              | Cloudflare Services Used          |
|------------------------------------------------------|-----------------------------------|
| Secure patient data storage (encrypted at rest)      | `R2`                              |
| Store metadata like file references, QR mapping      | `KV`                              |
| End-to-end encryption for uploads/downloads          | `Workers` + `R2`                  |
| Export health records as ZIP/PDF                     | `Workers`                         |
| AI-generated summary export as PDF                   | `Workers` + `Workers AI`          |

---

### 2. AI-Enhanced Features

| Feature                                              | Cloudflare Services Used                                       |
|------------------------------------------------------|----------------------------------------------------------------|
| OCR & text extraction from medical reports           | `Workers AI` (OCR model)                                       |
| Multilingual health summaries                        | `Workers AI` (Translation + LLaMA 2)                           |
| AI symptom checker                                   | `Workers AI` (LLaMA 2)                                         |
| Lab result analysis with trend detection             | `D1` + `Workers Analytics Engine`                              |
| Chronic disease risk prediction                      | `Workers AI` (custom ML models)                                |

---

### 3. Innovation

| Feature                                              | Cloudflare Services Used                                                              |
|------------------------------------------------------|----------------------------------------------------------------------------------------|
| QR code linked smart health summary                  | `Workers` (QR gen) + `KV` (link mapping) + `Workers AI` (summary generation)           |

---

### 4. Accessibility & UX

| Feature                       | Cloudflare Services Used                                  |
|-------------------------------|-----------------------------------------------------------|
| Multilingual UI               | `Pages` + `i18next`                                       |
| Voice input (symptom entry)   | `Workers AI` (Whisper)                                    |
| Voice output (TTS)            | `Workers AI` (Text-to-Speech)                             |
| Offline-first PWA support     | `Pages` + Browser caching/Service Workers                 |

---

### 5. Analytics & Observability

| Feature                                            | Cloudflare Services Used              |
|----------------------------------------------------|---------------------------------------|
| Health metrics logging (e.g. BP, sugar)            | `D1` + `Workers Analytics Engine`     |
| Lightweight user analytics (no JS bloat)           | `Zaraz`                               |
| Event-driven alerts for health risk                | `Queues` + `Workers`                  |
| Logs for AI/debug/data science                     | `Logpush`                             |

---

### 6. DevOps & Deployment

| Feature                    | Cloudflare Services Used                   |
|----------------------------|--------------------------------------------|
| API Hosting                | `Workers`                                  |
| AI Hosting                 | `Workers AI`                               |
| Storage                    | `R2`, `KV`                                 |
| Database                   | `D1`                                       |
| Frontend Hosting           | `Pages`                                    |
| CI/CD                      | `Wrangler`, `GitHub Actions`               |
| Canary Deployments         | `Workers Routes` (staged rollout)          |

---

##  Tech Stack

- **Cloudflare Workers** – Backend logic, API handling, QR endpoints
- **Cloudflare R2** – Encrypted medical file storage
- **Cloudflare KV** – Metadata, QR mappings, session caching
- **Cloudflare D1** – Patient records, structured health data
- **Workers AI** – OCR, TTS, multilingual AI, LLMs (LLaMA 2), Whisper
- **Cloudflare Pages** – Frontend hosting (Next.js/SvelteKit)
- **Cloudflare Queues** – Async alerts & event-driven workflows
- **Zaraz** – Analytics without JS bloat
- **Logpush** – Edge observability

---

##  Architecture Diagram

> _(Add this later using Mermaid.js or an image)_

```mermaid
graph TD
    UI[Frontend - Cloudflare Pages] -->|API| Workers
    Workers --> R2
    Workers --> KV
    Workers --> D1
    Workers --> WorkersAI
    Workers --> Queues
    UI --> KV
    UI --> D1
    Queues --> Workers
````

---

##  Folder Structure

```
/DiagniX
├── /client/                        # Frontend app (Next.js/SvelteKit)
├── /backend/
│   ├── /workers/                   # All Cloudflare Worker logic
│   ├── /storage/                   # R2 & KV schema and buckets
│   ├── /analytics/                 # Dashboards, usage metrics
│   ├── /ai-models/                 # AI prompts and model configs
│   └── /tests/                     # Unit + integration tests
├── /scripts/                       # Deployment & QR generation tools
├── /docs/                          # Architecture, API, roadmap
├── .gitignore
├── README.md
└── LICENSE
```

---

##  Setup & Deployment

### Prerequisites

* Node.js v18+
* `wrangler` CLI installed (`npm i -g wrangler`)
* Cloudflare account + API Token
* GitHub (for CI/CD + Pages integration)

### Local Development

1. **Clone the repo**

```bash
git clone https://github.com/coder-philospher/DiagniX.git
cd DiagniX
```

2. **Install dependencies**

```bash
cd backend/workers
npm install
```

3. **Run Workers locally**

```bash
wrangler dev
```

4. **Deploy to Cloudflare**

```bash
wrangler deploy
```

---

##  License

```text
MIT License

Copyright (c) 2025 Abdullah

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights  
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell      
copies of the Software, and to permit persons to whom the Software is          
furnished to do so, subject to the following conditions:                       

The above copyright notice and this permission notice shall be included in all  
copies or substantial portions of the Software.                                 

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR     
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,       
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE    
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER         
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,  
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE  
SOFTWARE.
```

---

##  Contact

**Abdullah Shaikh**
GitHub: [@Coder-Philosopher](https://github.com/Coder-Philosopher)\
X (Twitter): [@abdsbit](https://x.com/abdsbit)\
Email: [abdullahsknitrr@gmail.com](mailto:abdullahsknitrr@gmail.com)

---
\