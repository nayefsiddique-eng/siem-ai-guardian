# Security Policy — SIEM AI GUARDIAN

## Scope

This policy covers `siem-ai-guardian` (`https://github.com/nayefsiddique-eng/siem-ai-guardian`).

## Reporting a Vulnerability

Please report security issues privately via email to `nayefsiddique42@gmail.com` with reproduction steps.
Do not open public issues for unpatched security vulnerabilities or credential exposures.

## Operational Guidance

Set a private `JWT_SECRET_KEY` and `TELEMETRY_TENANT_ID` with `DEBUG=false` before exposing beyond localhost. Playbook approval records decisions without executing shell commands.
