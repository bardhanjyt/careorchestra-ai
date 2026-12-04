# CareOrchestra — Multi-Tenant Distributed AI Gateway & Governed Operations Platform

![Cloud](https://img.shields.io/static/v1?label=Cloud&message=Amazon+Web+Services+%28AWS%29&color=FF9900&style=flat-square)
![Role](https://img.shields.io/static/v1?label=Role&message=Principal+AI+Architect&color=0F5257&style=flat-square)
![Duration](https://img.shields.io/static/v1?label=Duration&message=22+Months+%28Jan+2024+-+Oct+2025%29&color=1e293b&style=flat-square)
![Team](https://img.shields.io/static/v1?label=Programme&message=19+Members+%7C+4+Workstreams&color=475569&style=flat-square)
![Status](https://img.shields.io/static/v1?label=Availability&message=99.9%25+%7C+56%25+Unit-Cost+Cut&color=16a34a&style=flat-square)

> **Anonymization & Confidentiality Notice:** *CareOrchestra* is an anonymized codename for a US multi-site regulated operations platform. All metrics reflect verified 670-day production outcomes including matched-cohort evaluation (12 intervention vs. 8 control sites); illustrative patterns contain zero proprietary client code, credentials, or PHI.

---

## Executive Overview

Architected and scaled a multi-tenant **AWS AI Gateway and governed operations platform** unifying fragmented messaging, voice, document intake, and external workflows across **20 multi-site tenant networks, 400 users, 184,200 audited sessions (`~275/day`), and 412,000 intake packets (`~615/day`)** over 670 days (`5% → 25% → 100%` canary rollout).

- **Full Architecture Monograph (11-Page PDF):** [`docs/CareOrchestra_Principal_AI_Architect.pdf`](docs/CareOrchestra_Principal_AI_Architect.pdf)
- **Companion Diagrams Index:** [`diagrams/README.md`](diagrams/README.md)

---

## Confirmed Production Outcomes (Matched-Cohort: 12 Intervention vs. 8 Control Sites)

| Metric | Baseline → Production Result | Architectural Driver |
|---|---|---|
| **Median Completion Time** | **11.4 → 4.8 min** (**-54.8% net**) | Layered PrivateLink AI Gateway + deterministic 9-state intake queue |
| **After-Hours Staff Time Reclaimed** | **3.9 hrs/week** per staff member | Streaming Transcribe + Textract OCR + governed drafting workflows |
| **Intake SLA & P1 Triage** | **64.2% → 94.6%** SLA · **78 → 14 min** P1 | `<5 ms` Aho-Corasick pre-filtering + Platt Tier-1 routing + EventBridge/SQS FIFO |
| **Downstream Rejections** | **7.4% → 2.6%** | Self-hosted in-VPC FHIR R4 (`If-Match` ETag concurrency) + read-before-retry idempotency |
| **Inference Unit Cost & Payback** | **$0.94 → $0.41/unit** (**-56%**, 4.6-mo payback) | Layered routing + pgvector HNSW/BM25 (`k=60` RRF) + Bedrock prefix caching (`≤500 ms` p95 at 10× load) |
| **Reliability & Security** | **99.9%** availability · **Zero** unauthorized writes | Zero-write AI IAM roles + 5-min KMS approval tokens + sub-5 ms OPA/Rego sidecars + Multi-AZ DR |

---

## High-Level Architecture (Private-VPC AI Gateway & Control Plane)

```mermaid
flowchart TB
    subgraph Channels["Multi-Site Channels (20 Tenant Networks · 400 Users)"]
        UI["React / TypeScript Workbench · Voice (Twilio -> Bandwidth Failover) · Intake Docs"]
    end

    subgraph Edge["Multi-Tenant Edge & Identity"]
        WAF["AWS WAFv2 + Per-Tenant Amazon Cognito User Pools"]
    end

    subgraph Control["Control Plane & Security (Multi-AZ ECS Fargate)"]
        API["FastAPI Services + Sub-5 ms Deny-by-Default OPA/Rego Sidecars"]
        KS["ElastiCache Valkey (30s Tenant AI Kill Switches)"]
        OUT["Atomic Outbox (FOR UPDATE SKIP LOCKED) -> EventBridge / SQS FIFO"]
    end

    subgraph AIGW["PrivateLink AI Gateway (Zero-Write AI IAM Roles)"]
        PRE["<5 ms Aho-Corasick + Platt Tier-1 Router"]
        RAG["pgvector HNSW + BM25 (k=60 RRF) + Textract / Transcribe"]
        BED["Amazon Bedrock (Claude Sonnet temp=0.0 + Prefix Caching)"]
    end

    subgraph Data["Private-VPC Data & WORM Audit Tier"]
        PG["RDS PostgreSQL 16 (RDS Proxy, RLS, Per-Tenant KMS CMKs)"]
        FHIR["Self-Hosted In-VPC FHIR R4 (If-Match ETag + 5-Min KMS Approval Tokens)"]
        WORM["Presidio Zero-PHI OTel -> 7-Year S3 Glacier WORM"]
    end

    UI --> WAF --> API
    API <--> KS
    API --> PRE --> RAG --> BED
    API --> OUT --> FHIR
    API --> PG
    API -.-> WORM
```

---

## 4-Phase Delivery Timeline (Jan 2024 – Oct 2025)

1. **Phase 1 — Multi-Tenant Control Plane *(Jan – May 2024)*:** Multi-AZ AWS VPC on ECS Fargate + RDS PostgreSQL 16 (RDS Proxy), per-tenant Cognito/KMS CMKs, RLS, sub-5 ms OPA/Rego sidecars, atomic outbox (`FOR UPDATE SKIP LOCKED`), EventBridge/SQS FIFO, deterministic 9-state queue.
2. **Phase 2 — Private-VPC Data Plane & AI Gateway *(Jun – Nov 2024)*:** Self-hosted in-VPC FHIR R4 synced via `If-Match` ETag concurrency, Textract OCR, streaming Transcribe, Twilio → Bandwidth failover, PrivateLink AI Gateway (`<5 ms` Aho-Corasick, Platt Tier-1 routing, `pgvector` HNSW/BM25 `k=60` RRF, Bedrock Claude Sonnet `temp=0.0` + prefix caching).
3. **Phase 3 — Red-Teaming & Load Hardening *(Dec 2024 – Apr 2025)*:** Zero-write AI IAM roles, 5-min KMS-signed approval tokens, read-before-retry idempotency, append-only compensation, 500-case golden-set adversarial/counterfactual CI gates (`Sev-1 <0.5%`, `100%` critical recall, `κ ≥ 0.80`), 10× Locust/k6 load validation (`≤500 ms` p95), Presidio zero-PHI OTel → 7-year S3 Glacier WORM.
4. **Phase 4 — Canary & Platform SDK *(May – Oct 2025)*:** Staged canary rollout (`5% → 25% → 100%`) across 20 networks, two-breach hourly PSI auto-rollback, 30s Valkey tenant kill switches, Multi-AZ DR drills (`<4h` RTO, `<15m` RPO), and reusable Control Plane / AI Gateway SDK onboarding three downstream modules.

---

## Key Architecture Decisions & Trade-Offs

- **Self-Hosted In-VPC FHIR R4 over Third-Party SaaS:** Eliminated external PHI exposure and enabled `If-Match` ETag optimistic concurrency.
- **Zero-Write AI IAM Roles + 5-Min KMS Approval Tokens + Sub-5 ms OPA/Rego Sidecars:** Guaranteed zero unauthorized mutations while keeping authorization overhead sub-5 ms.
- **Layered PrivateLink Routing + Prompt-Prefix Caching:** Cut per-unit inference cost **56%** (`$0.94 → $0.41/unit`) with a **4.6-month payback** while holding `≤500 ms` p95 under 10× load.
- **Two-Breach Hourly PSI Auto-Rollback & 30s Valkey Kill Switches:** Enabled deterministic tenant-scoped containment without disrupting unaffected networks.

---

## Core Tech Stack

| Layer | Technologies |
|---|---|
| **AI & Retrieval** | Amazon Bedrock (Claude Sonnet, Titan Embeddings), AWS Textract, AWS Transcribe, AWS PrivateLink, `pgvector` (HNSW + BM25 RRF), Promptfoo / DeepEval |
| **Application & Eventing** | Python, FastAPI, TypeScript, React, AWS ECS Fargate, Amazon EventBridge, SQS FIFO, ElastiCache Valkey |
| **Data & Clinical State** | Amazon RDS PostgreSQL 16 (RDS Proxy, RLS), Self-Hosted In-VPC FHIR R4, S3 Object Lock (7-Year Glacier WORM) |
| **Security, IaC & SRE** | OPA/Rego, AWS WAFv2, AWS KMS (Per-Tenant CMKs), Amazon Cognito, Microsoft Presidio, OpenTelemetry, Amazon CloudWatch, Docker, Terraform |

---

## Programme Leadership & Team Topology (19 Members, 4 Workstreams)

- **Role:** Principal AI Architect owning TOGAF ADM 4-phase transition architecture, Zachman governance checks, C4/ArchiMate views, AWS Well-Architected reviews, ADRs, matched-cohort ROI methodology, and co-chairing the executive AI Governance Board.
- **Workstreams:** *Control Plane & Security · External Integrations & Queue · AI/Retrieval Services · Validation & Platform SRE* (1 Principal AI Architect, 2 Tech Leads, 3 AI/Retrieval, 4 Backend/Full-Stack, 2 Integration, 2 Platform/SRE, 1 Security, 2 QA/Eval, 1 Engineering Manager, 1 Domain SME / Clinical Liaison).

---

## Repository Structure

```text
careorchestra-ai-gateway/
├── README.md
├── LICENSE
├── SECURITY.md
├── .gitignore
├── .gitattributes
├── docs/
│   └── 03_CareOrchestra_Principal_AI_Architecture_Monograph.pdf
└── diagrams/
    └── README.md   # Companion architecture diagrams index (8 diagrams)
```

---

## Author

**Jyotirmoy Bardhan** — Principal AI Architect
