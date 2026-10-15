# 📚 CompressPro AI — Architecture & Engineering Wiki

Welcome to the comprehensive technical documentation for **CompressPro AI**, the all-in-one image, PDF, and video workspace.

---

## 🧭 System Ecosystem Overview

```mermaid
flowchart TD
    Client[Web & Mobile Clients] -->|REST / Uploads| Gateway[FastAPI Control Plane]
    Gateway -->|Metadata & Ledgers| Database[(Real DB: SQLite WAL / PostgreSQL)]
    Gateway -->|Enqueues Job| Dispatcher[Async Job Orchestrator]
    
    subgraph Compute [Sandboxed Worker Pool]
        Dispatcher -->|Process Image| W_Img[Image Worker - Pillow]
        Dispatcher -->|Process PDF| W_PDF[PDF Worker - PyMuPDF]
        Dispatcher -->|Process Video| W_Vid[Video Worker - FFmpeg v7.1]
        Dispatcher -->|Enhance| W_AI[AI Worker - GPU Pool]
    end
    
    subgraph Storage [Private Storage Vault]
        Client -->|Direct Stream| S_In[(quarantine / inputs)]
        Compute -->|Commit Artifact| S_Out[(artifacts)]
        Compute -->|Temp Scratch| S_Tmp[(temp)]
    end
```

---

## 📋 Wiki Navigation Index (20 Architectural Modules)

| # | Section / Page | Primary Technical Specifications |
|---|---|---|
| 01 | [[01-System-Architecture]] | Modular monolith design, 4 architectural planes, component boundaries |
| 02 | [[02-Zero-Trust-Security-Model]] | Magic-byte sniffing, threat modeling, sandboxing, injection defense |
| 03 | [[03-Database-Architecture]] | Relational schema, SQLite WAL concurrency, PostgreSQL migration |
| 04 | [[04-Job-State-Machine]] | Deterministic state transitions, retries, and cooperative cancellation |
| 05 | [[05-Image-Processing-Engine]] | Pillow Lanczos downsampling, WebP/PNG/JPEG quality controls, EXIF strip |
| 06 | [[06-PDF-Processing-Engine]] | PyMuPDF stream deflation, garbage collection, merge, split, rotate |
| 07 | [[07-Video-Processing-Engine]] | Bundled FFmpeg v7.1 execution, stream probing, H.264/AAC transcode |
| 08 | [[08-Dual-Verification-Gate]] | Two-pass post-transformation verification and probe checks |
| 09 | [[09-Storage-Vault-Lifecycle]] | Partitioned storage vault, SHA-256 integrity, automated retention |
| 10 | [[10-API-Specification-Contracts]] | REST endpoints, JSON schemas, error catalogues, idempotency keys |
| 11 | [[11-Frontend-UX-Architecture]] | Responsive Single Page App, live stage polling, before/after preview |
| 12 | [[12-Testing-Strategy-280-Catalog]] | 280 test specifications across 9 domains, release gating rules |
| 13 | [[13-AI-Enhancement-Architecture]] | Model registry, opt-in GPU worker pool, evaluation metrics |
| 14 | [[14-Quotas-Ledger-Billing]] | Multi-dimensional resource metering, abuse mitigation, usage ledgers |
| 15 | [[15-Operations-Reliability]] | SLO definitions, health checks, memory budgets, failover runbooks |
| 16 | [[16-Deployment-Vercel-Cloud]] | Serverless Vercel zero-configuration deployment and Docker manifests |
| 17 | [[17-TypeScript-Client-SDK]] | Strongly typed API client SDK, contracts, and frontend consumption |
| 18 | [[18-ADR-Architecture-Decisions]] | Architecture Decision Records (ADR-001, ADR-002, ADR-003) |
| 19 | [[19-Troubleshooting-Runbooks]] | Incident playbooks, queue backlog recovery, stuck job sweeps |
| 20 | [[20-Glossary-Standards]] | Domain terminology, media engineering standards, codec reference |

---

## 🏛️ System Boundary Guarantees

```mermaid
graph LR
    subgraph MUST_DO [Mandatory System Guarantees]
        G1[Sniff Binary Magic Bytes]
        G2[Strip Private EXIF GPS by Default]
        G3[Re-verify Decodable Streams Before Commit]
        G4[Enforce Idempotency on Mutating Jobs]
    end
    subgraph MUST_NOT_DO [Prohibited Practices]
        P1[Trust File Extensions Alone]
        P2[Use shell=True for Command Construction]
        P3[Store Media Blobs in Relational Rows]
        P4[Run Heavy Transcoding on API Thread]
    end
```\n