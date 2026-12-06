# Vlad Subbotin

**Backend, AI & Integration Engineer**

Building asynchronous **Python (FastAPI)** & **TypeScript/Node.js** backends, **LLM / RAG / MCP** pipelines, and high-reliability **CRM & billing integrations** (**HubSpot**, **Bitrix24**, **Stripe**, **n8n**) from requirements and database schema design to Docker production.

---

### Tech Stack

**Backend & Languages**  
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat-square&logo=sqlalchemy&logoColor=white)
![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white)
![Fastify](https://img.shields.io/badge/Fastify-000000?style=flat-square&logo=fastify&logoColor=white)

**AI, Agents & RAG**  
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white)
![Anthropic](https://img.shields.io/badge/Anthropic-191919?style=flat-square&logo=anthropic&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-Model%20Context%20Protocol-111827?style=flat-square)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![Qdrant](https://img.shields.io/badge/Qdrant-DC244C?style=flat-square)
![Pinecone](https://img.shields.io/badge/Pinecone-000000?style=flat-square)

**Data & Infrastructure**  
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=flat-square&logo=rabbitmq&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)

**CRM & Automation**  
![HubSpot](https://img.shields.io/badge/HubSpot-FF7A59?style=flat-square&logo=hubspot&logoColor=white)
![Bitrix24](https://img.shields.io/badge/Bitrix24-2FC6F6?style=flat-square&logoColor=white)
![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white)

---

### Featured Open-Source Projects

| Project | Description | Stack |
| :--- | :--- | :--- |
| [**spotwind**](https://github.com/Vadosishe/spotwind) | Real-time wind & ice forecasting service ([live demo](https://wind.cross-roads.pro)): multi-model accuracy verification (`ECMWF`/`ICON`/`GFS` MAE & Bias), physics-based ice model, and VK chart bot | `Python` · `FastAPI` · `APScheduler` · `SQLite` · `Pytest` |
| [**hubspot-mcp-server**](https://github.com/Vadosishe/hubspot-mcp-server) | Cross-platform MCP server connecting HubSpot CRM to AI assistants with browser OAuth 2.0 wizard and Zod-validated tools | `TypeScript` · `Node.js` · `MCP SDK` · `Zod` |
| [**cupidsbot**](https://github.com/Vadosishe/cupidsbot) | AI-powered Telegram profile audit bot with FastAPI admin panel, RQ workers, n8n orchestration, and 3-page WeasyPrint PDF reports | `Python` · `FastAPI` · `aiogram` · `Redis` · `n8n` |
| [**bitrix-property-subscription**](https://github.com/Vadosishe/bitrix-property-subscription) | Multi-tenant Bitrix24 webhook engine with 5s Redis debounce queue, OAuth 2.0 token lock, and field-level `old -> new` diffing | `Node.js` · `Fastify` · `PostgreSQL` · `Redis` |
| [**qr-scanner**](https://github.com/Vadosishe/qr-scanner) | Offline-first event QR check-in web app with SQLite sync queue, n8n webhooks, and zero external CDNs | `Node.js` · `Express` · `SQLite` · `Docker` |
| [**hubspot-user-imitator**](https://github.com/Vadosishe/hubspot-user-imitator) | Playwright-based HubSpot CRM QA & load simulator with GUI control panel, scheduler, and macro recorder | `Python` · `Playwright` · `Tkinter` |

---

### Selected Commercial Systems (NDA)

- **B2B LLM Outreach Microservice (FastAPI + Vue.js 3):** Designed and shipped end-to-end async pipeline with CRM webhook ingestion, web/LinkedIn enrichment, 77-product catalog matching (RU/EN/AR), automated 1–10 quality scoring with regeneration threshold, and multi-provider LLM fallback.
- **CRM Data-Integrity Service & API Gateway (FastAPI + PostgreSQL + Redis):** Built scheduled relationship verification across 10 entity link types (~19k records migrated out of low-code into Python + SQL) with priority Redis queuing and 429 retry/backoff.
- **Multi-Tenant SaaS CRM Sync Connectors (Node.js + BullMQ + Stripe):** Implemented bidirectional sync engines with OAuth 2.0, JWT SSO, PostgreSQL refresh-token race-condition protection, 38-field mapping, and seat-based Stripe billing.
- **Production n8n Infrastructure & Backups:** Standardized 6 production n8n instances in Docker Compose (PostgreSQL, Redis queue mode, Cloudflare Tunnel, Hookdeck buffering, Grafana -> Telegram alerts) with incremental nightly Git backups via GitHub Actions.

---

### Contact

- **Telegram:** [@vlvdvlvd](https://t.me/vlvdvlvd)
- **Email:** [vladsubbotin35@gmail.com](mailto:vladsubbotin35@gmail.com)
