<p align="center">
  <img src="docs/branding/obsidian-banner.svg" alt="SIEM AI GUARDIAN — Security operations and event correlation" width="100%"/>
</p>

# 🛡️ SIEM AI Guardian

**Enterprise SIEM Platform with Multi-Rule Detection Engine & LLM Incident Analysis**

[![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-blue.svg)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/backend-FastAPI-009688.svg)](https://fastapi.tiangolo.com/)
[![React](https://img.shields.io/badge/frontend-React%20%2B%20Vite-61DAFB.svg)](https://react.dev/)
[![SQLAlchemy](https://img.shields.io/badge/ORM-Async%20SQLAlchemy-red.svg)](https://www.sqlalchemy.org/)

**SIEM AI Guardian** is a full-stack Security Information and Event Management (SIEM) platform. It combines high-throughput log ingestion, a 5-rule MITRE ATT&CK threat detection engine, and Google Gemini AI incident analysis.

---

<!-- portfolio-project-index -->
## Engineering at a glance

*Security operations · Event correlation · Analyst decision support*

| Ingest | Detect | Investigate |
| :--- | :--- | :--- |
| Normalize incoming security events into the backend. [Source](backend) | Correlate events with detection rules and ATT&CK mappings. [Source](backend) | Inspect alert context and analyst workflows in the dashboard. [Source](frontend) |

**Explore the repository**

[API source](backend) · [Dashboard source](frontend) · [Documentation](docs) · [Runnable scripts](scripts)

**Verification and scope:** The backend regression suite uses disposable storage and synthetic events. The playbook approval workflow records decisions; it does not execute suggested commands.

---

## 📌 Architecture Pipeline

```mermaid
flowchart TB
    subgraph Log Sources["Log Ingestion"]
        API[API Log Collector / Ingest Script]
    end

    subgraph Backend["FastAPI Backend Engine"]
        Ingest[Log Ingestion Router]
        Engine[Detection Engine - 5 Rules]
        DB[(SQLite / PostgreSQL via Async SQLAlchemy)]
        Gemini[Gemini AI Analysis Service]
    end

    subgraph Frontend["React Dashboard"]
        UI[Live Log Stream & Alert Console]
    end

    API --> Ingest --> DB
    Ingest --> Engine
    Engine -->|Trigger Alert| DB
    DB --> Gemini --> UI
```

---

## 🛡️ Detection Engine & MITRE ATT&CK Rules

| Rule Name | Trigger Threshold | Severity | MITRE Tactic / Technique |
|---|---|:---:|---|
| **Brute Force Detection** | `>= 5` failed logins within 60s from same IP | HIGH | Credential Access / T1110 |
| **Port Scan Detection** | `>= 10` distinct ports probed within 30s | MEDIUM | Discovery / T1046 |
| **Threat Intel Match** | Source IP matches known malicious IP blacklist | HIGH | Command and Control / T1071 |
| **After-Hours Login** | Successful authentication between 22:00–06:00 UTC | LOW | Defense Evasion / T1078 |
| **Privilege Escalation** | `sudo` or `su root` execution keywords in log message | CRITICAL | Privilege Escalation / T1068 |

---

## 🚀 Quickstart

### Prerequisites
- Python 3.10+
- Node.js 18+
- Optional: Gemini API key for AI incident analysis ([Get free key](https://aistudio.google.com/app/apikey))

### 1. Backend Setup

```bash
# Navigate to backend directory
cd backend

# Create virtual environment
python -m venv venv
# On Windows:
.\venv\Scripts\Activate.ps1
# On Linux/macOS:
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Configure environment variables
cp .env.example .env
# Optionally set GEMINI_API_KEY for AI analysis.

# Run FastAPI backend server
uvicorn main:app --reload --port 8000
```
*API interactive documentation available at `http://localhost:8000/docs`.*

The sample configuration runs a local SQLite database. With `DEBUG=true` and no
configured JWT key, each process generates its own key and issued sessions
expire on restart. Generate a stable secret with
`python -c "import secrets; print(secrets.token_urlsafe(48))"` and set
`JWT_SECRET_KEY` privately when running multiple workers or with `DEBUG=false`.
Rotating the key invalidates existing sessions.

The existing telemetry store is shared within one deployment. Provision a
tenant while the server is bound to localhost, then set `TELEMETRY_TENANT_ID`
to that existing tenant ID and set `DEBUG=false` before accepting traffic.
Telemetry routes require a bearer token for a member of that active tenant.
Ingestion clients also need a token. Running with `DEBUG=true` and leaving the
tenant unset enables the original local demo mode. Use separate databases and
deployments for separate telemetry tenants.

### 2. Frontend Setup

```bash
# Navigate to frontend directory
cd frontend

# Install dependencies & launch Vite dev server
npm install
npm run dev
```
*Access Web Security Dashboard at `http://localhost:5173`.*

### 3. Seed Test Security Data

```powershell
# Run PowerShell test seed script (requires backend running)
.\scripts\seed_test_data.ps1
```

Generates synthetic telemetry triggering brute force attacks, port scans, privilege escalations, and normal baseline events.

---

## 🌐 API Reference

### Log Ingestion & Querying
- `POST /api/logs/ingest`: Ingests a single JSON log event.
- `POST /api/logs/ingest/bulk`: Bulk ingest up to 1,000 log events.
- `GET /api/logs`: Filterable log stream query endpoint.

### Alert Management & AI Analysis
- `GET /api/alerts`: List active security alerts.
- `GET /api/alerts/{id}`: Detailed alert metadata and correlated events.
- `PATCH /api/alerts/{id}`: Update alert triage status (`open`, `investigating`, `resolved`, `false_positive`).
- `POST /api/alerts/{id}/analyze`: Triggers automated Gemini AI incident analysis & remediation advice.

---

## 📁 Repository Structure

```
siem-ai-guardian/
├── backend/
│   ├── main.py                   # App entrypoint
│   ├── requirements.txt
│   └── app/
│       ├── api/                  # Log ingestion, alerts, and AI endpoints
│       ├── core/                 # App configuration & async DB connection
│       ├── models/               # SQLAlchemy DB models (LogEntry, Alert)
│       └── services/             # Detection engine & Gemini AI service
├── frontend/
│   ├── src/                      # React UI, hooks, and security components
│   ├── package.json
│   └── vite.config.js
├── scripts/
│   └── seed_test_data.ps1        # Test log generator script
└── README.md
```

---

## 📜 License

The README identifies the intended MIT license; a standalone license file is not included in this checkout. Confirm the applicable terms before redistribution.

### Backend regression tests

From `backend/`, run `python -m pip install -r requirements-dev.txt` and
`python -m pytest -q`. The test suite uses disposable SQLite storage and
synthetic events.

The disposable SOC regression exercises normalized JSON telemetry, rule and
correlation alerts, ATT&CK mapping, investigation updates, playbook approval,
and PDF export. Playbooks record decisions in memory. The approval route does
not execute the suggested commands. Analyst and administrator roles can
change alert and playbook state in configured-tenant mode.
