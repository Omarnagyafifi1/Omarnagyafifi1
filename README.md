# Omar Nagy — Machine Learning Engineer (LLM Apps · RAG · ML Platforms)

I build **production-grade LLM applications** and **ML pipelines**: retrieval systems, evaluation loops, and deployable APIs—optimized for **latency, cost, and reliability**.

- **Focus:** RAG systems, LLM orchestration, vector search, and end-to-end ML delivery
- **What I ship:** APIs, data/ML pipelines, CI for reproducible models, and usable frontends
- **Interests:** search & ranking, agentic workflows, observability for LLMs

---

## Highlights
- **RAG in practice:** ingestion → chunking → embeddings → vector store → grounded generation
- **Systems mindset:** clean boundaries (services/tools), config-driven deployments, reproducible runs
- **Deployment-first:** REST APIs, container-ready services, and developer-friendly READMEs

---

## Tech Stack
**LLM / RAG:** LangChain, vector search, embeddings, prompt engineering

**ML:** scikit-learn, XGBoost, feature pipelines

**Backend:** FastAPI, Flask

**Data & MLOps:** DVC, CML, experiment tracking patterns

**Frontend:** Next.js, TypeScript

---

## Featured Projects
### 1) EnglishMedicalChatbot — RAG Medical Q&A
**Problem:** clinicians/students need fast, sourced answers over long medical PDFs.

**Solution:** a RAG pipeline that indexes PDFs into a vector DB and generates grounded answers via an LLM, exposed through a simple chat UI.

**Tech:** LangChain · Pinecone · Groq LLM · Flask · HuggingFace embeddings

**Impact:** fast semantic retrieval + context-grounded answers; ready to extend with eval + guardrails.

→ https://github.com/Omarnagyafifi1/EnglishMedicalChatbot

### 2) HousePriceAI — Deployable Regression System (API + UI)
**Problem:** demonstrate real-world ML delivery beyond notebooks.

**Solution:** trained XGBoost regression model packaged with preprocessing pipeline, served via Flask REST API with a modern Next.js frontend demo.

**Tech:** XGBoost · scikit-learn pipeline · Flask · Next.js · TypeScript

**Impact:** end-to-end pattern: train → export artifacts → serve → consume from UI.

→ https://github.com/Omarnagyafifi1/HousePriceAI

### 3) datapilot-ai — LLM-Orchestrated Data Assistant Backend
**Problem:** LLM-backed analytics assistants often become unmaintainable without clear layering.

**Solution:** a FastAPI backend structured into API/services/agents/tools/state with a graph-style orchestrator for “question → SQL → execution → response”.

**Tech:** FastAPI · Pydantic · provider abstraction for LLMs · graph orchestration

**Impact:** clean architecture that’s easy to test, extend, and swap LLM providers.

→ https://github.com/Omarnagyafifi1/datapilot-ai

### 4) Churn-Dvc-and-Cml — Reproducible ML with DVC + CML
**Problem:** ML results are hard to reproduce without data/model versioning and CI reporting.

**Solution:** a workflow using DVC for dataset/model versioning and CML for CI-driven reporting.

**Tech:** DVC · CML · Python

**Impact:** establishes a repeatable pattern for ML experiments and artifact management.

→ https://github.com/Omarnagyafifi1/Churn-Dvc-and-Cml

---

## Contact
- **Email:** onagy489@gmail.com
- **GitHub:** https://github.com/Omarnagyafifi1

