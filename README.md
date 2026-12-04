# Veridian Clinical — Enterprise Agentic AI Execution & Multi-System Interoperability Platform

![Cloud](https://img.shields.io/static/v1?label=Cloud&message=Microsoft+Azure&color=0078D4&style=flat-square)
![Role](https://img.shields.io/static/v1?label=Role&message=Principal+AI+Architect+%26+FDE+Lead&color=0F5257&style=flat-square)
![Duration](https://img.shields.io/static/v1?label=Duration&message=14+Months+%28Oct+2025+-+Nov+2026%29&color=1e293b&style=flat-square)
![Team](https://img.shields.io/static/v1?label=Programme&message=24+Members+%7C+5+Teams&color=475569&style=flat-square)
![Status](https://img.shields.io/static/v1?label=Availability&message=99.9%25+%7C+Zero+Unreconciled+Commits&color=16a34a&style=flat-square)

> **Anonymization & Confidentiality Notice:** *Veridian Clinical* is an anonymized codename for a US regulated digital-health enterprise programme. All metrics reflect verified production outcomes; illustrative snippets contain zero proprietary client code, credentials, or PHI.

---

## Executive Overview

Architected and forward-deployed a greenfield, multi-tenant **agentic AI execution and multi-system interoperability platform** on **Microsoft Azure** unifying fragmented external partner integrations, compliance verification, and document intake workflows across **9M+ profiles, 180M+ messages, 20M+ processed documents, and 30+ languages**.

- **Full Architecture Monograph (14-Page PDF):** [`docs/veridian-clinical-brief-case-study.pdf`](docs/veridian-clinical-brief-case-study.pdf)
- **Companion Diagrams Index:** [`diagrams/README.md`](diagrams/README.md)

---

## Confirmed Production Outcomes

| Metric | Baseline → Production Result | Architectural Driver |
|---|---|---|
| **Eligibility / Compliance Rejections** | **6.8% → 4.0%** (**-41%**) | Async verification engine (`2.1 s` median / `5.4 s` p95 within `6 s` cap) + bitemporal credential projection |
| **Multi-System Writeback Completion** | **91.4% → 99.4%** (**99.9%** availability) | Atomic two-table execution ledger/outbox + destination-state reconciliation on timed-out writes |
| **Duplicate External Dispatches** | **-96%** (zero un-reconciled commits) | Five-Gate Command Authority (`≤380 ms` p95) + optimistic concurrency (`409 STALE_PRECONDITION`) |
| **Manual Dispute Handling** | **-48%** | Calibrated `0.92` zero-credential OCR quarantine catching `99.2%` of ambiguous handwritten extractions |
| **Document Intake Unit Cost** | **$0.19 → $0.125/document** (**-34%**) | Unit-cost FinOps attribution + tiered OCR/Foundry routing (Sep–Nov 2026 cutover) |

---

## High-Level Architecture (Control Plane vs. Data Plane)

```mermaid
flowchart TB
    subgraph Clients["Multi-Channel Ingress (30+ Languages)"]
        U["Web / Portal / Voice / Partner Feeds"]
    end

    subgraph Edge["Edge & Identity"]
        APIM["Azure API Management + SPIFFE/mTLS + Step-Up MFA"]
    end

    subgraph CommandPlane["Command Authority & Agent Control Plane (AKS / ACA)"]
        CMD["Five-Gate FastAPI Command Authority (<=380 ms p95)"]
        FOUNDRY["Azure AI Foundry (Azure OpenAI & Agent Service)<br/>Read/Propose-Only via Typed MCP Adapters"]
        OCR["Zero-Credential OCR Sandbox<br/>(Azure Document Intelligence, 0.92 Quarantine)"]
        WF["Temporal / Durable Functions<br/>Async Verification & Outbound Reconciliation"]
    end

    subgraph DataPlane["Authoritative Bitemporal & Audit Tier"]
        PG["Azure PostgreSQL Flexible Server (RLS)<br/>Bitemporal (valid_at vs. known_at) + Execution Outbox"]
        SEARCH["Azure AI Search + Managed Redis"]
        WORM["Apache Iceberg + Azure Blob WORM (42 CFR Part 2)"]
    end

    subgraph External["External Clinical & Partner Systems"]
        EXT["Failure-Isolated FHIR R4 / API Adapters & Signed CCDA/PDF Queues"]
    end

    U --> APIM --> CMD
    CMD --> FOUNDRY
    CMD --> OCR
    CMD --> PG
    CMD --> WF
    FOUNDRY -. "Read-Only MCP" .-> SEARCH
    FOUNDRY -. "Read-Only MCP" .-> PG
    WF --> EXT
    PG --> WORM
```

---

## 4-Phase Delivery Timeline (Oct 2025 – Nov 2026)

1. **Phase 1 — Safety, Ledger & Identity Spine *(Oct 2025 – Jan 2026)*:** Five-gate FastAPI Command Authority (`≤380 ms` p95), atomic two-table execution ledger/outbox, bitemporal Azure PostgreSQL (RLS) + Iceberg/Blob WORM, zero-credential OCR sandbox (`0.92` quarantine), step-up MFA.
2. **Phase 2 — Async Verification & Adversarial Sandbox Gate *(Feb – Apr 2026)*:** Async external verification engine (`2.1 s` median / `5.4 s` p95, `24h`/1st-of-month TTLs), bitemporal credential projection, `1,250`-decision adversarial/regulatory sandbox CI gate, PHI-scrubbed OpenTelemetry tracing.
3. **Phase 3 — Forward-Deployed Multi-System Onboarding *(May – Aug 2026)*:** Embedded FDE pods deploying failure-isolated partner API adapters, tenant schema crosswalks, signed CCDA/PDF handoff queues, and 42 CFR Part 2 segmentation.
4. **Phase 4 — Production Cutover & Hardening *(Sep – Nov 2026)*:** Governed outbound voice (two-party consent, 15-min caps, warm human transfer), three-veto release pipelines, 5-tuple atomic manifest rollback, FinOps attribution, and primary-writer fencing DR drills.

---

## Key Architecture Decisions & Trade-Offs

- **Failure-Isolated API Adapters + Signed Handoff Queues over Headless Browser RPA:** Eliminated UI fragility and external portal credential custody while preserving deterministic writeback reconciliation.
- **Bitemporal RLS PostgreSQL (`valid_at` vs. `known_at`) over Pure Vector Memory:** Guaranteed auditable historical truth for clinical eligibility and retroactive disputes.
- **Five-Gate Command Authority (`≤380 ms` p95 overhead):** Accepted deterministic synchronous gate latency to enforce cryptographic `approval_ref`, step-up MFA, and optimistic concurrency (`409 STALE_PRECONDITION`)—achieving zero un-reconciled mutations.
- **Read/Propose-Only Foundry Models + Zero-Credential OCR Sandbox:** Neutralized indirect prompt injection and document payload poisoning from untrusted external forms.

---

## Core Tech Stack

| Layer | Technologies |
|---|---|
| **AI & Document Intelligence** | Azure AI Foundry, Azure OpenAI, Foundry Agent Service, Azure Document Intelligence, Typed Read-Only MCP |
| **Orchestration & APIs** | Python, FastAPI, Temporal / Durable Functions, Azure API Management, FHIR R4 |
| **Data, Search & Audit** | Azure PostgreSQL Flexible Server (RLS, Bitemporal), Apache Iceberg, Azure AI Search, Managed Redis, Azure Blob WORM |
| **Compute, Security & SRE** | AKS / Azure Container Apps, Docker, Terraform, Azure Key Vault, SPIFFE/mTLS, 42 CFR Part 2, PHI-Scrubbed OpenTelemetry |

---

## Programme Leadership & Team Topology (24 Members, 5 Teams)

- **Role:** Principal AI Architect *(Core Architecture: Oct 2025 – Apr 2026)* → Forward Deployed Engineering (FDE) Lead *(Production Cutovers: May – Nov 2026)*.
- **Governance:** Owned TOGAF ADM baseline-to-target/transition architecture, Zachman completeness checks, C4/ArchiMate views, Azure Well-Architected reviews, ADRs, and interface contracts.
- **Teams:** *Data & Health Graph · Multi-System Interoperability · Eligibility & Credentialing · AI Gateway & Command Platform · Security & Platform SRE* (1 Principal AI Architect, 2 Tech Leads, 4 AI/Agent, 2 Data, 5 Backend, 3 Integration, 2 Platform/SRE, 1 Security, 2 QA/Eval, 1 Engineering Manager, 1 Operations Lead).

---

## Repository Structure

```text
veridian-clinical-ai-platform/
├── README.md
├── LICENSE
├── SECURITY.md
├── .gitignore
├── .gitattributes
├── docs/
│   └── 01_Veridian_Clinical_Principal_AI_Architecture_Monograph.pdf
└── diagrams/
    └── README.md   # Companion architecture diagrams index (add .mmd / .png exports here)
```

---

## Author

**Jyotirmoy Bardhan** — Principal AI Architect & FDE Lead
