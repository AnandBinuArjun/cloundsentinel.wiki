# CloudSentinel — Security Intelligence Workspace Wiki

Welcome to the official documentation wiki for **CloudSentinel (`v1.0.0`)**, an enterprise Multi-Cloud Security Posture Management (CSPM) and Threat Detection Platform for **Amazon Web Services (AWS)** and **Microsoft Azure**.

---

## Core Operating Principle: Proof Before Action

- **Deterministic Evidence**: Every finding records its `rule_id`, `rule_version`, cloud provider, account/subscription, canonical resource ID, expected vs. observed configuration diff, transparent 0–100 risk breakdown, and remediation guidance.
- **Explicit Provenance**: Every record is tagged as `live` or `synthetic_fixture` (`data_source`) — failed API checks are never coerced into `PASS`.
- **Read-Only by Default**: AWS assessments use cross-account STS `AssumeRole` + `ExternalId`; Azure assessments use Managed / Workload Identity with `Reader` + `Security Reader`.

---

## Wiki Pages

### Architecture & Product
- [[Product Requirements|Product-Requirements]]
- [[System Architecture|System-Architecture]]
- [[Technical Specification|Technical-Specification]]
- [[Implementation Plan|Implementation-Plan]]
- [[Changelog|Changelog]]

### Security, API & Data
- [[Security Model|Security-Model]]
- [[STRIDE Threat Model|Threat-Model]]
- [[REST API Contracts|API-Contracts]]
- [[Database Schema & PostgreSQL RLS|Database-Schema]]
- [[Cloud Permissions (AWS & Azure)|Cloud-Permissions]]

### UI/UX Design System
- [[UI Design System|UI-Design-System]]
- [[UX Architecture|UX-Architecture]]
- [[Component Library|Component-Library]]
- [[Accessibility (WCAG 2.2 AA)|Accessibility]]
- [[UI Implementation Plan|UI-Implementation-Plan]]

### Operations & QA
- [[Deployment Guide|Deployment-Guide]]
- [[Testing Strategy|Testing-Strategy]]

---

## Author

- **Anand Binu Arjun** — [abarjun.online](https://abarjun.online) · [@AnandBinuArjun](https://github.com/AnandBinuArjun)
