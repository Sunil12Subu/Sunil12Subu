# Sunil Subramaniam Sreedhar

### AI/ML Engineer · LLM applications, RAG & Document AI · Python · FastAPI · PostgreSQL

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/sunil-subramaniam-sreedhar)
[![Email](https://img.shields.io/badge/Email-sunil.subramaniam.s%40gmail.com-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:sunil.subramaniam.s@gmail.com)
![Location](https://img.shields.io/badge/Location-Chennai%2C%20India-555555?style=flat)
![Availability](https://img.shields.io/badge/Status-Available%20immediately-brightgreen?style=flat)

---

## About me

I build LLM applications on top of real data: agentic text-to-SQL, retrieval over documents,
document classification with self-hosted models, and APIs that handle personal data safely. Each project comes with tests, CI and an evaluation
set, so the results can be checked rather than taken on trust.

Before this I spent 5+ years in data engineering and BI. At the **Tamil Nadu e-Governance Agency
(TNeGA)** I led technical delivery of the **Chief Minister's Dashboard**: 500+ Power BI dashboards
across 35 state departments, a 40-person cross-functional team, and regular work with senior
IAS/IPS officers.

Open to **AI/ML Engineer, AI Engineer and Senior Data/BI** roles. Based in Chennai, open to
relocation. English (fluent), Tamil (native), German (intermediate).

---

## Featured projects

### 🤖 [Text-to-SQL BI Copilot](https://github.com/Sunil12Subu/text-to-sql-bi-copilot)
**LangGraph · Claude API · SQL Server · FastAPI · Streamlit · Docker · GitHub Actions**

Ask questions in plain English about Tamil Nadu crime statistics (2019-2023) and get the answer,
the SQL, a chart and the caveats. Built end to end on official SCRB reports: PDF extraction,
reconciliation checks against the reports' own totals, a Kimball star schema, and an agent with
schema-aware retrieval, a SQL safety guard and a read-only database login.

- 75-question execution-accuracy benchmark, including 25 questions written by an independent reviewer
- 50/50 on the development set; 24/24 auto-scored on the held-out set, plus 1 reviewed by hand; 11/11 unanswerable questions correctly refused
- Documented data-quality issues found in the published 2019-2020 reports

### ⚖️ [CCMS Petition Classifier](https://github.com/Sunil12Subu/ccms-prototype)
**Self-hosted LLM (qwen3:4b, Ollama) · RAG · scikit-learn · FastAPI · Docker · Google Cloud Run**

Reads a High Court petition PDF as filed and decides who must answer it (State, Central or Private)
and, for State cases, which of 38 Tamil Nadu departments must file the counter affidavit. A readable
rulebook handles the clear cases, a self-hosted open-source LLM with retrieved precedents gives a
second opinion on the hard ones, and code, not the model, decides what a person must check. Built as
a technical assignment for a court case monitoring system, on a synthetic set of 1,500 petitions.

- Rulebook + LLM + RAG routes 81.3% of petitions automatically at 98.1% accuracy, against 63.9% for the
  rulebook alone, cutting the manual review queue from 36% to 19%
- Evaluated with 5-fold cross-validation grouped by prayer template, after finding that a text classifier
  fell from 95% to 75% on unseen templates and that file names leaked the label
- Reported 170 petitions with conflicting labels for the team to resolve instead of overwriting them
- No document leaves the deployment: PDFs are read in memory and the LLM runs inside the same container

### 📜 [Policy & Scheme Document Assistant (RAG)](https://github.com/Sunil12Subu/policy-scheme-rag-assistant)
**Claude API · BM25 + FAISS · cross-encoder · FastAPI · Streamlit · RAGAS · Docker · GitHub Actions**

Answers citizens' questions about Tamil Nadu government schemes from six official 2026-27 policy
notes (~1,100 pages), citing the document and page for every fact, and says so when the notes do
not contain the answer. Hybrid retrieval chosen by benchmark, and every citation's quote is checked
in code against its page, including a rule that catches changed rupee amounts.

- Recall@5 0.93; 70/71 citation quotes verified on the cited page; 10/10 unanswerable questions refused
- RAGAS faithfulness 0.965 and context precision 0.84 on a 41-question development set; held-out set in progress
- Three prompt versions, each kept or dropped by evaluation, with a written review of every failure

### 🔐 [Citizen Registry API](https://github.com/Sunil12Subu/citizen-registry-api)
**FastAPI · PostgreSQL 16 · SQLAlchemy 2.0 · Alembic · Docker · GitHub Actions**

Reference REST API for citizen records in line with India's **DPDP Act 2023**: consent per
purpose, data-principal rights (access, correction, erasure), a full audit trail with no personal
data in the logs, and Aadhaar numbers stored only as a keyed hash (HMAC). Synthetic data only;
design decisions recorded as ADRs.

### 📊 [Manufacturing OEE Dashboard](https://github.com/Sunil12Subu/Manufacturing-OEE-Dashboard)
**Power BI · DAX · Star schema**

OEE tracking for a multi-shift plant: availability, performance and quality KPIs, six-big-losses
Pareto, downtime drill-through and shift comparison, on a 10-table star schema.

### 🚧 In progress

- **Customer Support Automation Agent** (built, piloted with a Chennai e-commerce seller; evaluation
  in progress): classifies incoming support emails, drafts replies from a policy knowledge base with
  Pydantic AI and Claude, and lets deterministic guardrails decide whether to send or escalate to a human
- **Fine-tuned open model for the RAG assistant**: QLoRA on Mistral-7B for cited answers and
  refusals, compared with Claude on the same retrieved context

---

## Academic projects

- **Automatic Number Plate Recognition** (M.Sc. thesis, LJMU): YOLOv8 detection, OpenCV and OCR;
  98.5% mAP@0.5, 99.9% precision and 98.8% recall on the validation set
- **Credit Card Fraud Detection** (capstone, IIIT Bangalore): PySpark pipeline with feature
  engineering, classification and anomaly detection

---

## Tech stack

**AI & LLMs**

![Claude API](https://img.shields.io/badge/Claude%20API-D97757?style=flat&logo=anthropic&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat&logo=langchain&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat&logo=langchain&logoColor=white)
![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=flat&logo=pydantic&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat&logo=huggingface&logoColor=black)
![FAISS](https://img.shields.io/badge/FAISS-0467DF?style=flat&logo=meta&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat&logo=ollama&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikitlearn&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat&logo=opencv&logoColor=white)

**Backend & data**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?style=flat&logo=microsoftsqlserver&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat&logo=streamlit&logoColor=white)

**Engineering**

![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Google Cloud Run](https://img.shields.io/badge/Cloud%20Run-4285F4?style=flat&logo=googlecloud&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat&logo=githubactions&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat&logo=pytest&logoColor=white)
![uv](https://img.shields.io/badge/uv-DE5FE9?style=flat&logo=uv&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)

**BI**

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-F2C811?style=flat&logo=powerbi&logoColor=black)

---

## Experience

| Role | Organisation | Period |
|------|--------------|--------|
| Freelance AI Engineer | Self-employed, remote | Aug 2025 - present |
| Senior BI Developer (Team Lead) | Tamil Nadu e-Governance Agency (TNeGA), Chennai | Jul 2023 - Jul 2025 |
| Data Analyst | Tamil Nadu e-Governance Agency (TNeGA), Chennai | Jan 2022 - Jul 2023 |
| Freelance Data Analyst | Manufacturing, logistics and SME clients | Apr 2020 - May 2021 |

---

## Education

| Degree | Institution | Year |
|--------|-------------|------|
| M.Sc. Data Science (Merit) | Liverpool John Moores University, UK | 2023-2024 |
| Executive PG Diploma, Data Science & Engineering (Merit) | IIIT Bangalore, India | 2021-2022 |
| M.Sc. Mechatronics (90 ECTS) | Universität Siegen, Germany | 2015-2020 |
| B.E. Mechanical Engineering (Hons, Rank Holder) | St. Joseph's College of Engineering, Anna University | 2010-2014 |

---

## Certifications

- **AI:** Agentic AI, DeepLearning.AI (2026) · Introduction to Generative AI learning path · Google AI, Google (2026)
- **Microsoft:** Power BI Data Analyst (PL-300) · Querying Data with Transact-SQL (DP-080) · Programming in Python (55264-A)

---

## Contact

- 📧 [sunil.subramaniam.s@gmail.com](mailto:sunil.subramaniam.s@gmail.com)
- 💼 [linkedin.com/in/sunil-subramaniam-sreedhar](https://linkedin.com/in/sunil-subramaniam-sreedhar)
