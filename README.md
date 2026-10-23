<div align="center">

# Hi, I'm Dhruv 👋

**Backend engineer** · APIs, integrations, data pipelines, cloud services

Rutgers CS '25 · 2× Engineering & IT Internships at UPS · New Jersey

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/dpat0103)
[![Email](https://img.shields.io/badge/dpatel8825@gmail.com-6366F1?style=flat-square&logo=gmail&logoColor=white)](mailto:dpatel8825@gmail.com)
<!-- Add once you have one hosted:
[![Resume](https://img.shields.io/badge/Resume-PDF-111827?style=flat-square&logo=readthedocs&logoColor=white)](LINK_TO_RESUME_PDF)
-->

</div>

I build backend systems that keep working when the services they depend on don't: API monitoring, identity provisioning, and data pipelines that check upstream data before trusting it. At UPS I worked on enterprise identity and integration systems. On my own time I build and run tools that real people use.

> **Now:** shipping RU SnipeZ v3, which puts course monitoring for all three Rutgers campuses in one always-on service.

---

## 💼 Experience

**UPS** — Information Security Intern · Enterprise Technology Intern

- Built a **SCIM provisioning pipeline with Microsoft Entra ID**, replacing hourly role syncs with near-real-time access provisioning
- Designed hash-based change detection over BigQuery permissions data, cutting sync query time **1.8s → 0.6s** with an auditable history
- Shipped a containerized **Flask REST API to GCP Cloud Run** through a Jenkins CI/CD pipeline
- Built a scheduled Python service reconciling **~1,000 employee access records daily** across SailPoint IIQ and Dayforce, with tests for malformed data, auth failures and upstream API errors

---

## 🚀 Featured Projects

### 🎓 RU SnipeZ — Rutgers open-seat alerts

<img align="right" width="300" src="https://raw.githubusercontent.com/dpat0103/RUSnipeZ/main/docs/screenshots/sample_noti.png" alt="RU SnipeZ seat-open alert">

Used by **100+ Rutgers students** over ~18 months. It watches **16,000+ sections** across New Brunswick, Newark and Camden and alerts students the moment a seat opens.

- Polls the registration feed every 30s and finds openings as a **set difference**, so a student never gets a duplicate alert
- Found that one of Rutgers' load-balanced backends serves stale data: it once **dropped 4,308 sections at once**. A change guard now holds suspicious snapshots until they're confirmed
- Restart-safe: the open-seat set is stored in PostgreSQL. I handled uptime and user support for the original deployment myself

`Python` `FastAPI` `PostgreSQL` `React` `TypeScript` `Docker` `discord.py`

[![Live](https://img.shields.io/badge/Live-ru--snipez.vercel.app-22C55E?style=flat-square)](https://ru-snipez.vercel.app)
[![Code](https://img.shields.io/badge/Code-RUSnipeZ-181717?style=flat-square&logo=github)](https://github.com/dpat0103/RUSnipeZ)
[![CI](https://github.com/dpat0103/RUSnipeZ/actions/workflows/ci.yml/badge.svg)](https://github.com/dpat0103/RUSnipeZ/actions/workflows/ci.yml)

<br clear="right">

### 🔭 IntegrationOps — API reliability & incident monitoring

<img align="right" width="300" src="https://raw.githubusercontent.com/dpat0103/IntegrationOps/main/docs/validation/dashboard-preview.png" alt="IntegrationOps dashboard">

Monitors the external APIs an application depends on. It classifies **8 failure modes**, opens an incident after **3 consecutive failures** and resolves it after 2 healthy checks.

- **Atomic claims and leases** let overlapping Celery workers coordinate and recover abandoned checks
- A **notification outbox** keeps incident alerts from being lost when Slack is down
- Cut latest-status lookups for 100 services from **100 SQL queries to 1** (median **36ms → 2.3ms**)

`Python` `FastAPI` `Celery` `Redis` `PostgreSQL` `Prometheus` `Grafana` `Playwright`

[![Live](https://img.shields.io/badge/Live-demo-22C55E?style=flat-square)](https://integrationops.onrender.com/)
[![Code](https://img.shields.io/badge/Code-IntegrationOps-181717?style=flat-square&logo=github)](https://github.com/dpat0103/IntegrationOps)
[![CI](https://github.com/dpat0103/IntegrationOps/actions/workflows/ci.yml/badge.svg)](https://github.com/dpat0103/IntegrationOps/actions/workflows/ci.yml)
<sub>Free-tier host: first load can take ~40s to wake.</sub>

<br clear="right">

### 🗺️ CivicLens — compare any two New Jersey towns

<img align="right" width="300" src="https://github.com/user-attachments/assets/15fab2eb-0b05-4437-ac82-b2da96de5a8b" alt="CivicLens town overview">

Combines Census and Labor Department data for **all 564 NJ municipalities** (15 indicators, 2019–2023, ~40,000 observations) into one comparable dataset.

- You can ask questions in plain English, but **every number comes from SQL**. Figures in AI-written text are checked against the source records before display
- Hybrid **BM25 + dense vector retrieval** with reciprocal-rank fusion handles open-ended questions

`Python` `FastAPI` `PostgreSQL` `SQLAlchemy` `Next.js` `TypeScript`

[![Live](https://img.shields.io/badge/Live-civic--lens-22C55E?style=flat-square)](https://civic-lens-khaki.vercel.app/)
[![Code](https://img.shields.io/badge/Code-CivicLens-181717?style=flat-square&logo=github)](https://github.com/dpat0103/CivicLens)
[![CI](https://github.com/dpat0103/CivicLens/actions/workflows/ci.yml/badge.svg)](https://github.com/dpat0103/CivicLens/actions/workflows/ci.yml)

<br clear="right">

<details>
<summary><b>More projects</b></summary>
<br>

<!-- TODO: this DealSense description must match whichever repo it links to.
     The public DealSense repo is currently a FastAPI + ML-model version (Feb 2026). -->
- **[DealSense](https://github.com/dpat0103/DealSense)**: used-car pricing intelligence. Estimates fair market value and scores each listing as a great deal, fair deal or overpriced, with comparable vehicles shown alongside. `Python` `FastAPI` `scikit-learn`
- **[RxInteract](https://github.com/dpat0103/RxInteract)**: REST API for drug–drug interactions and FDA label data, built on the NIH RxNorm and OpenFDA APIs. `Python` `FastAPI` `PostgreSQL`

</details>

---

## 🛠️ Toolkit

<p>
  <img src="https://skillicons.dev/icons?i=python,ts,js,postgres,fastapi,flask,redis,docker,gcp,jenkins,githubactions,prometheus,grafana,nextjs,react,linux&perline=16" alt="Python, TypeScript, JavaScript, PostgreSQL, FastAPI, Flask, Redis, Docker, GCP, Jenkins, GitHub Actions, Prometheus, Grafana, Next.js, React, Linux">
</p>

**Also:** BigQuery · Cloud Run · Celery · SQLAlchemy · Alembic · PyTest · Playwright · Microsoft Entra ID · SCIM · SailPoint IIQ

---

<div align="center">
<sub>Open to backend, platform, and data engineering roles. Happy to talk APIs, infrastructure, or cars.</sub>
</div>
