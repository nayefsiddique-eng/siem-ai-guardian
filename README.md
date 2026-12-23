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

## System Architecture

<p align="center">
  <img src="docs/architecture/system-architecture.svg" alt="SIEM AI GUARDIAN System Architecture" width="100%"/>
</p>

```mermaid
flowchart LR
  Ingest[/api/logs/ingest] --> Engine[5-Rule ATT&CK Engine]
  Ingest --> DB[(Async SQLAlchemy DB)]
  Engine --> DB --> Triage[Gemini Triage & Playbooks]
  Triage --> React[Sentinel-Ops React UI]
```

---

## Technology Stack

Python 3.10+, FastAPI, Async SQLAlchemy, React, Vite, Pytest

---

## Installation

```bash
git clone https://github.com/nayefsiddique-eng/siem-ai-guardian.git
cd siem-ai-guardian/backend && pip install -r requirements.txt
uvicorn main:app --reload --port 8000
# Frontend: cd ../frontend && npm install && npm run dev
```

See [`.env.example`](backend/.env.example) for required environment variables and [`CONTRIBUTING.md`](CONTRIBUTING.md) for development guidelines.

## API & Interactive Documentation

When running locally, interactive OpenAPI / Swagger documentation is served at `http://127.0.0.1:8000/docs`.

---

## Testing & Evaluation

- **Backend Regression:** `cd backend && python -m pytest -q` exercises normalized JSON telemetry, rule/correlation alerts, ATT&CK mapping, playbook approval, and PDF export.

---

## Security Considerations

Set a private `JWT_SECRET_KEY` and `TELEMETRY_TENANT_ID` with `DEBUG=false` before exposing beyond localhost. Playbook approval records decisions without executing shell commands.

See [`SECURITY.md`](SECURITY.md) for vulnerability reporting and disclosure practices.

## Known Limitations

SQLite default storage is intended for single-node evaluation; high-volume production ingestion requires PostgreSQL.

## Roadmap

- Syslog/CEF UDP & TLS collector
- Sigma rule YAML import compatibility
