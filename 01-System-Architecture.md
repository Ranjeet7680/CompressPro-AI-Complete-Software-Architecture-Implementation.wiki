# 01 — System Architecture

CompressPro AI adopts a **Modular Monolith** architecture for its control plane paired with an **Asynchronous Worker Pool** for compute-intensive media transformations.

---

## 1. The Four Architectural Planes

```mermaid
flowchart TD
    subgraph ClientPlane [1. Client Plane]
        Web[Next.js / Responsive SPA]
        Mobile[Mobile WebView / Android SDK]
    end

    subgraph ControlPlane [2. Control Plane]
        API[FastAPI Modular Gateway]
        Auth[Auth & Quota Guard]
        State[Job State Manager]
    end

    subgraph StoragePlane [3. Storage Plane]
        Vault[Storage Vault: quarantine, inputs, artifacts]
        Relational[(Real DB: SQLite WAL / Postgres)]
    end

    subgraph ComputePlane [4. Compute Plane]
        WorkerImg[Pillow Image Workers]
        WorkerPDF[PyMuPDF PDF Workers]
        WorkerVid[FFmpeg Video Workers]
        WorkerAI[Isolated GPU Inference]
    end

    ClientPlane -->|HTTP / REST| ControlPlane
    ControlPlane -->|Read / Write Metadata| StoragePlane
    ControlPlane -->|Dispatch Task| ComputePlane
    ComputePlane -->|Read Input & Write Output| StoragePlane
```

---

## 2. End-to-End Processing Protocol

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant Client as Web Frontend
    participant API as FastAPI Monolith
    participant DB as Relational DB
    participant Dispatcher as Async Dispatcher
    participant Worker as Media Worker
    participant Vault as Storage Vault

    User->>Client: Selects media file & settings
    Client->>API: POST /api/v1/uploads (multipart stream)
    API->>Vault: Write to quarantine & hash SHA-256
    API->>DB: Insert FileAsset row
    API-->>Client: Returns file_id & detected MIME
    Client->>API: POST /api/v1/jobs (Idempotency-Key)
    API->>DB: Insert Job row (CREATED)
    API->>Dispatcher: Submit job_id
    Dispatcher->>DB: Transition state: QUEUED
    Dispatcher->>Worker: Spawn sandboxed process
    Worker->>Vault: Read input & verify magic bytes
    Worker->>Worker: Execute transform & verify output
    Worker->>Vault: Write artifact & hash SHA-256
    Worker->>DB: Commit Artifact & state: SUCCEEDED
    Client->>API: Poll GET /api/v1/jobs/{id}
    API-->>Client: State: SUCCEEDED with Artifact link
    User->>Client: Click Download
```\n