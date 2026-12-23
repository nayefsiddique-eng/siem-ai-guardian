<p align="center">
  <img src="assets/branding/banner.svg" alt="SIEM AI GUARDIAN â€” SECURITY OPERATIONS &amp; CORRELATION" width="100%"/>
</p>

<p align="center">
  <a href="#problem-statement">Problem</a> Â·
  <a href="#proposed-solution">Solution</a> Â·
  <a href="#core-capabilities">Capabilities</a> Â·
  <a href="#system-architecture">Architecture</a> Â·
  <a href="#installation">Installation</a> Â·
  <a href="#testing--evaluation">Testing</a> Â·
  <a href="#security-considerations">Security</a>
</p>

---

**SIEM AI GUARDIAN** â€” Real-time log ingestion, 5 MITRE ATT&CK rules & LLM-assisted alert triage.

## Working Product Showcase

<p align="center">
  <img src="assets/demos/demo.gif" alt="SIEM AI GUARDIAN Live Demonstration" width="92%"/>
</p>

| Api Docs | Mobile |
| :---: | :---: |
| ![Api Docs](assets/screenshots/api-docs.png) | ![Mobile](assets/screenshots/mobile.png) |

| Overview |
| :---: |
| ![Overview](assets/screenshots/overview.png) |

---

## Problem Statement

Small security teams struggle to correlate raw authentication, port-scan, and privilege-escalation events into actionable MITRE ATT&CK incidents.

## Proposed Solution

SIEM AI Guardian provides async FastAPI log ingestion (single and 1,000-event bulk), a 5-rule MITRE ATT&CK detection engine, tenant-isolated JWT sessions, human-approved response playbooks, and a React SOC console.

---

## Core Capabilities

- Single and 1,000-event bulk JSON log ingestion via FastAPI and Async SQLAlchemy
- 5 MITRE ATT&CK rules: Brute Force (`T1110`), Port Scan (`T1046`), C2 IP (`T1071`), After-Hours (`T1078`), PrivEsc (`T1068`)
- Tenant-isolated bearer JWT authentication and analyst/administrator RBAC
- Optional Gemini AI incident summarization and PDF report export

---

## System Architecture Overview

<p align="center">
  <img src="docs/architecture/system-architecture.svg" alt="siem-ai-guardian System Architecture" width="100%"/>
</p>

---

## Architecture Pipeline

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

## Detection Engine & MITRE ATT&CK Rules

| Rule Name | Trigger Threshold | Severity | MITRE Tactic / Technique |
|---|---|:---:|---|
| **Brute Force Detection** | `>= 5` failed logins within 60s from same IP | HIGH | Credential Access / T1110 |
| **Port Scan Detection** | `>= 10` distinct ports probed within 30s | MEDIUM | Discovery / T1046 |
| **Threat Intel Match** | Source IP matches known malicious IP blacklist | HIGH | Command and Control / T1071 |
| **After-Hours Login** | Successful authentication between 22:00–06:00 UTC | LOW | Defense Evasion / T1078 |
| **Privilege Escalation** | `sudo` or `su root` execution keywords in log message | CRITICAL | Privilege Escalation / T1068 |

---

## Quickstart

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

## API Reference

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

## Repository Structure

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

## License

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

---

## Security & Contribution Governance

- Vulnerability reporting: [`SECURITY.md`](SECURITY.md)
- Contribution workflow: [`CONTRIBUTING.md`](CONTRIBUTING.md)
- Change history: [`CHANGELOG.md`](CHANGELOG.md)
