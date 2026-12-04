# Veridian Clinical — Companion Architecture Diagrams
## Principal AI Architecture & Forward Deployed Engineering Case Study
### Detailed Diagram Explanations

These diagrams accompany the Veridian Clinical monograph and are designed for technical density suitable for Principal AI Architect / VP AI review. Each includes a bottom LEGEND row defining flow types, states, and constraints.

---

## 01. System Context Diagram (C4 Level 1)
**Pairs with Chapters 1–2 (Problem Statement & Project Overview)**

This diagram establishes the system boundary of Veridian Clinical as a multi-tenant, zero-trust Enterprise Agentic AI Execution Platform on Microsoft Azure.

**Actors (left)**:
- Patient/Caregiver: multi-channel intake across 30+ languages (messaging, voice, handwritten/scanned documents) with step-up MFA.
- Care Coordinator / Clinical Operations: governed operational workflows and writeback oversight.
- Billing / Dispute Advocacy Team: bounded outbound voice (two-party consent, 15-minute cap).

**External Systems (right)**:
- Asymmetric Partner Ecosystems: JSON REST APIs, embedded CCDA XML, clearinghouse pipes, and non-API legacy portals served exclusively via signed CCDA/PDF handoff queues. Explicit rejection of browser RPA and portal credential custody.
- External Eligibility & Credentialing Gateways: Medicaid/clearinghouse systems under a hard 6-second synchronous cap (2.1 s median / 5.4 s p95) with async backoff and 24h / 1st-of-month TTL invalidation.

**Compliance & Audit Consumers (bottom)**:
- Apache Iceberg + Azure Blob WORM immutable snapshots enabling point-in-time valid_at / known_at reconstruction under HIPAA 45 CFR §164.312 and 42 CFR Part 2 consent segmentation.

**Legend**:
- Primary Flow (Trusted) — multi-channel intake and governed responses
- Response / Callback Flow — status and next-best-action returns
- External Integration Flow — partner writebacks and eligibility verification
- Governance / Audit Flow — WORM consumption and failure-isolated reconciliation

Key invariants surfaced in the center: Five-Gate Command Authority (≤380 ms p95), SPIFFE/mTLS, bitemporal FHIR spine, atomic ledger/outbox, and zero-trust boundary. Scale metrics (9M+ profiles, 180M+ messages, 20M+ documents, 99.9% availability) are shown as confirmed production counters.

---

## 02. 5-Tier + 2-Plane Reference Architecture (C4 Level 2)
**Pairs with Chapter 6 (Reference Architecture & Multi-Agent Orchestration Fabric)**

Maps the platform shape as a 5-tier distributed system plus two cross-cutting planes.

**Tiers**:
- T1 Channel & Edge: Azure APIM, WAF, step-up MFA; idempotent intake invariant.
- T2 Experience & API: FastAPI Five-Gate Command Authority (≤380 ms p95), SPIFFE/mTLS tenant claim verification.
- T3 Orchestration: Temporal / Azure Durable Functions, outbox dispatchers, UNCERTAIN reconcilers; crash-resilient durable execution.
- T4 Intelligence: Azure AI Foundry (Azure OpenAI & Agent Service) strictly behind typed read-only MCP adapters; egress-blocked zero-credential OCR sandbox.
- T5 Data & Knowledge: Azure PostgreSQL Flexible Server (RLS + bitemporal FHIR), Azure AI Search, Redis (24h/1st-of-month TTL), Apache Iceberg + Blob WORM.

**Cross-cutting Planes**:
- Control Plane: Five-Gate policy engine, 42 CFR Part 2 consent segmentation, versioned crosswalks.
- Governance Plane: 1,250-decision adversarial/regulatory CI gate, three-veto release pipeline, 5-tuple atomic manifest, PHI-scrubbed OTel, FinOps ledger.

**Legend** distinguishes primary request flow, control-plane policy evaluation, data-plane persistence, and governance attestation.

---

## 03. Five-Gate Command Authority & Timeout Reconciliation Sequence
**Pairs with Chapters 6.1, 7 & related control-flow sections**

Traces a single governed operation end-to-end with explicit success and abort branches.

**Sequence**:
1. Request enters via Azure APIM; untrusted documents route to zero-credential OCR sandbox (<0.92 confidence quarantined).
2. Azure AI Foundry queries read-only MCP adapters (PostgreSQL RLS + Azure AI Search) and emits a typed JSON proposal.
3. High-impact mutations trigger step-up MFA, minting a cryptographic approval_ref bound to the exact payload hash.
4. Five-Gate FastAPI Command Authority (≤380 ms p95) validates:
   - G1: SPIFFE/mTLS workload & tenant ownership
   - G2: 42 CFR Part 2 consent
   - G3: live eligibility & credentialing projection
   - G4: cryptographic approval_ref + MFA
   - G5: live expected_version → 409 STALE_PRECONDITION on stale state (abort branch)
5. Atomic commit of execution_ledger (PENDING) + transactional_outbox in one PostgreSQL transaction → 202 Accepted.
6. Temporal / Durable Functions dispatches to failure-isolated partner adapters or signed handoff queues. Timeout transitions ledger to UNCERTAIN and performs destination-state read reconciliation before any retry.

**Legend** clarifies gate semantics, abort conditions, and reconciliation protocol.

---

## 04. Zero-Credential OCR Sandbox & Indirect Prompt-Injection Containment
**Pairs with Chapters 9 & security sections on prompt-injection defense**

Illustrates the isolation boundary that neutralizes indirect prompt injection in uploaded PDFs, faxes, and multilingual messages.

**Flow**:
- Untrusted document enters egress-blocked Azure Document Intelligence container (zero keys, zero write roles, zero Managed Identity).
- Calibrated 0.92 confidence gate applied against human-adjudicated handwritten dosage sets.
- Extractions scoring <0.92 route to human quarantine queue (99.2% interception of ambiguous handwritten dosages).
- Extractions scoring ≥0.92 have prompt text stripped; only typed fields proceed to canonical store.
- No exfiltration path exists; models never receive write credentials.

**Legend** distinguishes sandbox isolation, quarantine path, and trusted canonical ingress.

---

## 05. Two-Table Execution Ledger & UNCERTAIN Reconciliation State Machine
**Pairs with Chapters 7, 8 & failure-semantics sections**

Deterministic state machine for the atomic two-table ledger + transactional outbox pattern.

**States & Transitions**:
- PENDING → DISPATCHED (on successful outbox claim)
- DISPATCHED → COMMITTED (partner write confirmed)
- DISPATCHED → UNCERTAIN (timeout after partner receives write)
- UNCERTAIN → destination-state read → COMMITTED (if already applied) or retry (if confirmed absent)
- Any state → FAILED (DLQ) on terminal error

Idempotency-key claiming and atomic insert of ledger + outbox eliminate duplicate external dispatches (96% reduction) and lift multi-system writeback completion from 91.4% to 99.4% with zero un-reconciled UNCERTAIN commits.

**Legend** color-codes terminal success (green), uncertain reconciliation (orange), and failure (red).

---

## 06. Async Eligibility Verification & Bitemporal Projection Flow
**Pairs with Chapters 4 & 7 on latency budget and bitemporal spine**

Protects interactive workers while handling slow external gateways and retroactive coverage changes.

**Flow**:
- Synchronous eligibility call under hard 6 s cap (confirmed 2.1 s median / 5.4 s p95).
- Slow Medicaid/clearinghouse gateways automatically transition to Temporal async backoff queue.
- Azure Managed Redis serves repeat lookups under 24 h and 1st-of-month TTL invalidation aligned to coverage rollover cliffs.
- Results update bitemporal PostgreSQL projection (valid_at = effective business time; known_at = system ingestion time).

This design cuts downstream eligibility/compliance rejections by 41% (6.8% → 4.0%).

**Legend** separates synchronous interactive path, async backoff path, and TTL invalidation rules.

---

## 07. Zero-Trust Identity, Consent & Data-Exfiltration Boundary
**Pairs with Chapters 6.2 & 10 on tenancy isolation and security**

Layered defense against privilege escalation, consent bypass, and data exfiltration.

**Boundaries**:
- SPIFFE/mTLS workload identity per service (prevents lateral spoofing).
- PostgreSQL RLS keyed on verified tenant_id (engine-enforced, not ORM).
- Azure Key Vault envelope encryption.
- Zero-credential OCR sandbox (no egress, no secrets).
- 42 CFR Part 2 consent segmentation at Gate 2 and signed CCDA/PDF handoff queues.
- PHI-scrubbed OpenTelemetry collectors.
- Immutable Apache Iceberg + Azure Blob WORM snapshots.

**Legend** maps each control to the exfiltration path it closes (PDF→HTTP, cross-tenant session, unconsented SUD handoff, telemetry leakage, portal credentials).

---

## 08. Governed Outbound Voice & Dispute Advocacy State Flow
**Pairs with Chapter 13 (Governed Outbound Voice)**

Bounded voice advocacy that reduces manual billing-dispute handling time by 48%.

**States**:
- Two-party recording consent gate (mandatory before media capture).
- Bounded 15-minute call timer.
- Member-signed settlement approval.
- Warm human coordinator transfer.

Legal and operational boundaries are enforced at every transition; no session proceeds without consent or exceeds the hard duration cap.

**Legend** identifies consent, timer, settlement, and transfer states.

---

## 09. Release Governance, 5-Tuple Atomic Rollback & Primary-Writer Fencing DR
**Pairs with Chapters 8, 10 & 11 on evaluation, LLMOps, and resilience**

Code-enforced release discipline that eliminates partial rollback skew and split-brain writes.

**Pipeline**:
- Every release candidate executes the 1,250-decision adversarial/regulatory CI sandbox gate.
- Three independent vetoes required (Architecture, Security/Compliance, Operations).
- 5-tuple atomic manifest binds: (1) command/adapter container digest, (2) prompt & MCP manifest digest, (3) policy bundle digest, (4) tenant schema crosswalk version, (5) eval attestation.
- Rollback reverts all five artifacts as one indivisible unit.
- Primary-writer fencing DR drills fence a demoted primary before promoting standby (prevents split-brain external writes).

**Legend** distinguishes promotion path, atomic rollback, and DR fencing controls.

---

## 10. Layered Core Tech Stack Map
**Pairs with Chapter 13 (Core Tech Stack & FDE Tooling)**

Horizontal layer view of the confirmed stack with explicit build-vs-buy rationale and rejected alternatives.

**Layers**:
- AI Reasoning & Document Extraction: Azure AI Foundry / OpenAI + Document Intelligence behind read-only MCP; zero-credential sandbox (rejected: direct LLM write tool-calling, un-sandboxed PDF-to-LLM).
- Command Plane & Orchestration: Python / FastAPI Five-Gate + Temporal / Durable Functions (rejected: synchronous blocking chains, linear scripts lacking durable timers).
- Canonical Data, Cache & Audit: PostgreSQL Flexible Server (RLS + bitemporal), Iceberg, AI Search, Redis, Blob WORM (rejected: vector-only memory, mutable CRUD, un-partitioned caches).
- Cloud Compute, API & Zero-Trust: AKS / ACA, APIM, Key Vault, SPIFFE/mTLS, Terraform (rejected: shared un-segmented pools, static long-lived API keys).
- Observability, Eval & FDE Tooling: OpenTelemetry, 1,250-decision CI gate, Tenant Schema Crosswalk Harnesses, Regulatory Sandbox (rejected: headless browser RPA, un-scrubbed APM logs, manual checklists).

**Legend** marks build vs. buy decisions and isolation boundaries.

---

*All diagrams are grounded exclusively in confirmed outcomes and architectural decisions from the Veridian Clinical monograph. Unmeasured telemetry (peak QPS, actual monthly Azure spend) is excluded.*
