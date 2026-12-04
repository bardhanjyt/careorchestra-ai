# CareOrchestra — Companion Architecture Diagrams
## Principal AI Architecture Case Study
### Detailed Diagram Explanations

These diagrams accompany the CareOrchestra monograph and follow the dense, color-coded, icon-rich enterprise architecture standard. Each includes a bottom LEGEND row defining flow types, states, policy decisions, and isolation boundaries. All metrics and mechanisms are drawn exclusively from confirmed outcomes in the monograph.

---

## 01. Multi-Site System Context Diagram (C4 Level 1)
**Pairs with Chapters 1–2 (Problem Statement & Project Overview)**

Establishes the system boundary of CareOrchestra as a multi-tenant distributed AI gateway and operations platform on AWS across 20 multi-site tenant networks.

**Actors / Channels (left)**:
- 20 Multi-Site Tenant Networks (400 active users)
- SMS / Voice / Fax channels with Twilio → Bandwidth failover
- Clinicians and operations staff consuming governed documentation and triage

**External Systems (right)**:
- External EHRs synchronized via FHIR If-Match ETag concurrency
- Eligibility / payer systems

**Compliance & Audit Consumers (bottom)**:
- 7-year S3 Glacier WORM (S3 Object Lock)
- Microsoft Presidio zero-PHI telemetry
- Matched-cohort auditors (12 intervention vs. 8 control sites)

**Legend**:
- Primary Flow — operational intake and documentation
- Channel Intake — SMS/voice/fax normalization
- EHR Sync — If-Match ETag writeback
- Compliance Flow — WORM archiving and zero-PHI telemetry

Confirmed scale: 20 networks, 400 users, 184,200 sessions (~275/day), 412,000 intake packets (~615/day) over 670 days. Central invariants: Multi-AZ AWS VPC, self-hosted in-VPC FHIR R4, tiered PrivateLink AI Gateway, zero-write AI IAM, 7-year S3 Glacier WORM.

---

## 02. Multi-AZ AWS VPC Control Plane & Data Plane Reference Architecture (C4 Level 2)
**Pairs with Chapters 5–6**

Maps the platform as five tiers plus two cross-cutting planes inside a Multi-AZ AWS VPC.

**Tiers**:
- T1 Channel & Edge: AWS WAFv2, per-tenant Cognito, SMS/voice (Twilio→Bandwidth), fax intake
- T2 Experience & API: ECS Fargate FastAPI, sub-5 ms OPA/Rego sidecars, TypeScript/React workspaces
- T3 Orchestration & Queue: Atomic outbox (FOR UPDATE SKIP LOCKED), EventBridge/SQS FIFO, deterministic 9-state work queue
- T4 Intelligence / AI Gateway: PrivateLink AI Gateway (Aho-Corasick → Platt → pgvector HNSW/BM25 k=60 RRF → Bedrock Claude Sonnet temp=0.0)
- T5 Data & Audit: RDS PostgreSQL 16 (RDS Proxy, RLS, pgvector), in-VPC FHIR R4, ElastiCache Valkey, 7-year S3 Glacier WORM

**Cross-cutting Planes**:
- Control Plane: OPA/Rego sidecars, 30s Valkey kill switches, 5-min KMS approval tokens
- Governance Plane: 500-case CI gates, Promptfoo/DeepEval, Presidio zero-PHI OTel, hourly PSI auto-rollback

**Legend** distinguishes control-plane policy evaluation, data-plane persistence, and governance attestation.

---

## 03. Four-Stage Tiered PrivateLink AI Gateway & FinOps Funnel
**Pairs with Chapters 5.2 & 9**

Engineered for both safety and unit economics.

**Stages**:
1. <5 ms Aho-Corasick deterministic pre-filter (urgent P1 signals and known patterns at near-zero cost)
2. Platt-calibrated Tier-1 classifier (routes routine intents away from frontier models)
3. Hybrid retrieval: pgvector HNSW + BM25 via Reciprocal Rank Fusion (k=60 RRF) inside tenant-isolated RDS PostgreSQL 16
4. Amazon Bedrock Claude Sonnet (temp=0.0) with prompt-prefix caching under zero-write IAM roles

**Confirmed outcomes**: Unit cost reduced 56% ($0.94 → $0.41/unit), 4.6-month payback, ≤500 ms p95 sustained at 10× Locust/k6 load.

**Legend** maps each stage and the cost/latency lever it provides.

---

## 04. Zero-Write AI Sign-Off & If-Match ETag Commit Sequence
**Pairs with Chapters 6.1 & 7**

Guarantees zero unauthorized writes even under prompt injection.

**Sequence**:
1. AI draft generation under zero-write IAM roles via PrivateLink Bedrock
2. Human sign-off mints a 5-minute KMS-signed approval token bound to (tenant_id, resource_id, etag)
3. Atomic PostgreSQL outbox claim via FOR UPDATE SKIP LOCKED
4. Layer 4 If-Match ETag check at commit time against live FHIR resource
5. Read-before-retry + append-only compensation on uncertain writes
6. Zero-PHI OTel traces archived to 7-year S3 Glacier WORM

**Legend** clarifies zero-write boundary, time-bounded approval token, and ETag optimistic concurrency. Stale ETag abort path is explicit.

---

## 05. Deterministic 9-State Operational Work Queue & P1 Triage State Machine
**Pairs with Chapters 2–3**

Normalizes multi-channel intake into a single deterministic queue with priority escalation.

**Flow**:
- Intake packets ingested via AWS Textract (OCR) and streaming Transcribe
- Deterministic 9-state work queue with priority ordering
- P1 urgent escalation path (78 min → 14 min confirmed reduction)
- Terminal completion driving intake SLA from 64.2% → 94.6%
- EventBridge / SQS FIFO ordering

**Legend** identifies queue states, P1 priority path, and confirmed SLA metrics.

---

## 06. Multi-Tenant Isolation & Zero-PHI Telemetry Boundary
**Pairs with Chapters 6.2 & 10**

Defense-in-depth isolation across identity, encryption, database, policy, AI execution, and audit.

**Layers**:
- Per-tenant Amazon Cognito User Pools
- Per-tenant AWS KMS CMKs with EncryptionContext binding
- Transaction-scoped PostgreSQL 16 RLS + tenant-filtered pgvector
- Sub-5 ms deny-by-default OPA/Rego sidecars on every ECS Fargate task
- 30-second ElastiCache Valkey tenant AI kill switches
- Microsoft Presidio zero-PHI scrubbing of OpenTelemetry spans
- 7-year S3 Glacier WORM (S3 Object Lock)

**Legend** maps each boundary to the cross-tenant or exfiltration risk it closes.

---

## 07. Canary Rollout, PSI Auto-Rollback & Multi-AZ DR Topology
**Pairs with Chapters 8 & 11**

Code-enforced release discipline and resilience validated under matched-cohort conditions.

**Controls**:
- 500-case adversarial / counterfactual CI gates (Sev-1 <0.5%, 100% critical recall, κ ≥ 0.80) via Promptfoo/DeepEval
- Staged canary rollout 5% → 25% → 100% across 20 networks (12 intervention vs. 8 control matched-cohort)
- Two-breach hourly PSI auto-rollback
- Twilio → Bandwidth voice carrier failover
- Multi-AZ DR drills (<4h RTO, <15m RPO)
- 30-second Valkey tenant kill switches

**Confirmed outcomes**: 54.8% net reduction in median completion time (11.4 → 4.8 min), 99.9% availability, ≤500 ms p95 at 10× load.

**Legend** distinguishes canary stages, PSI rollback trigger, and DR fencing.

---

## 08. Reusable Control Plane / AI Gateway Terraform SDK Architecture
**Pairs with Chapters 2.1 & 13**

Shared platform SDK that onboarded three downstream product modules without duplicating governance.

**Components**:
- Terraform-provisioned Control Plane (per-tenant Cognito, KMS CMKs, OPA/Rego sidecars, Valkey kill switches)
- PrivateLink AI Gateway module (four-stage funnel, zero-write IAM)
- Three downstream product modules consuming the shared SDK

**Legend** identifies shared SDK boundary, consuming modules, and uniform isolation/governance guarantees.

---

*All diagrams are grounded exclusively in confirmed outcomes and architectural decisions from the CareOrchestra monograph (Jan 2024 – Oct 2025, 19-member programme, 20 multi-site tenant networks).*
