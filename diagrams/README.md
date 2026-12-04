# Companion Architecture Diagrams — Veridian Clinical

1. `01-system-context-c4.png` — Enterprise System Context & Control vs. Data Plane (C4 L1–L2)
2. `02-azure-network-isolation.png` — Azure APIM, AKS/ACA, Key Vault, SPIFFE/mTLS & 42 CFR Part 2 Boundary
3. `03-five-gate-command-authority.png` — Five-Gate FastAPI Command Authority Sequence (`<=380 ms` p95)
4. `04-two-table-outbox-reconciliation.png` — Atomic Ledger/Outbox & Timed-Out Write Reconciliation State Machine
5. `05-bitemporal-health-graph.png` — Bitemporal PostgreSQL (`valid_at` vs. `known_at`) + Iceberg/WORM Data Spine
6. `06-zero-credential-ocr-quarantine.png` — Zero-Credential OCR Sandbox (`0.92` Quarantine) & Prompt-Injection Defense
7. `07-async-verification-engine.png` — Async External Verification Engine (`2.1 s` median / `5.4 s` p95, 6 s Cap)
8. `08-foundry-readonly-mcp.png` — Azure AI Foundry Read/Propose-Only Typed MCP Tool Boundary
9. `09-release-governance-5tuple.png` — 1,250-Case Adversarial CI Gate, Three-Veto Pipeline & 5-Tuple Rollback
10. `10-fde-multi-system-cutover.png` — FDE Partner Onboarding Topology (Adapters, Crosswalks & Signed CCDA/PDF Queues)
