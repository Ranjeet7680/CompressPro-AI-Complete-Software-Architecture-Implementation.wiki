# 18 — Architecture Decision Records

Consequential technical decisions are codified in formal Architecture Decision Records (ADRs).

---

## ADR Index

| ADR ID | Title | Status | Core Technical Decision |
|---|---|---|---|
| [[ADR-001]] | Modular Monolith with Isolated Workers | Accepted | Keep API control plane unified while delegating compute to separate worker threads/processes. |
| [[ADR-002]] | Deterministic Media Engine Strategy | Accepted | Standardize on Pillow, PyMuPDF, and static FFmpeg v7.1 with safe argument array construction. |
| [[ADR-003]] | Ephemeral Storage Vault & Retention | Accepted | Enforce privacy-by-default with short-lived expiration and SHA-256 cryptographic checksums. |\n