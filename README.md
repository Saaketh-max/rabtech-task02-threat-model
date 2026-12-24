# Authorized Lab Dossier — Task 02

## Overview
This repository contains the pre-engagement security documentation for a local intentionally vulnerable lab (OWASP Juice Shop), prepared for the RabTech Academy Cybersecurity Internship.

## Deliverables Included
1. **Asset Inventory:** [`authorized-lab-assets.csv`](./authorized-lab-assets.csv)
2. **Rules of Engagement:** [`rules-of-engagement.md`](./rules-of-engagement.md)
3. **STRIDE Threat Model:** [`stride-threat-model.md`](./stride-threat-model.md)
4. **Data-Flow Diagram:** Shown below.

## Data-Flow Diagram (DFD) & Trust Boundaries

```mermaid
flowchart LR
    User([Tester / Browser])

    subgraph TB1 [Trust Boundary 1: Local Web Tier]
        WebApp[OWASP Juice Shop\nhttp://127.0.0.1:3000]
        Auth[Authentication & API Module]
    end

    subgraph TB2 [Trust Boundary 2: Internal Data Tier]
        DB[(SQLite Database)]
        Logs[(Application Logs)]
    end

    User -->|HTTP Requests / Credentials| WebApp
    WebApp -->|Validate Session / JWT| Auth
    Auth -->|Parameterized / Raw Queries| DB
    DB -->|User Data / Order Records| WebApp
    WebApp -->|HTTP Responses| User
    WebApp -->|Write Events| Logs
```
