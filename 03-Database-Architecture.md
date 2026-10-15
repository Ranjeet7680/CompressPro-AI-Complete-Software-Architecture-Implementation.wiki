# 03 — Database Architecture

CompressPro AI stores relational state in a schema that supports both embedded SQLite (with Write-Ahead Logging) and PostgreSQL for high-scale multi-replica setups.

---

## 1. Complete Entity-Relationship (ER) Model

```mermaid
erDiagram
    USERS ||--o{ FILE_ASSETS : owns
    USERS ||--o{ JOBS : creates
    JOBS ||--|{ JOB_INPUTS : contains
    FILE_ASSETS ||--o{ JOB_INPUTS : maps_to
    JOBS ||--o{ ARTIFACTS : produces
    USERS ||--o{ USAGE_LEDGER : records
    USERS ||--o{ AUDIT_EVENTS : triggers

    USERS {
        string id PK
        string email UK
        string role
        string status
        datetime created_at
    }

    FILE_ASSETS {
        string id PK
        string owner_id FK
        string object_key UK
        string original_filename
        string detected_mime
        int bytes
        string checksum_sha256
        datetime created_at
    }

    JOBS {
        string id PK
        string owner_id FK
        string operation
        string state
        string settings_json
        string progress_stage
        int progress_percent
        string idempotency_key
        datetime created_at
        datetime completed_at
    }

    ARTIFACTS {
        string id PK
        string job_id FK
        string object_key UK
        string filename
        string mime
        int bytes
        string checksum_sha256
        float savings_percent
        float compression_ratio
    }
```

---

## 2. SQLite WAL High-Concurrency Architecture

```mermaid
flowchart LR
    AppThread1[API Request Thread 1] -->|Concurrent Reads| DB_File[(compresspro.db)]
    AppThread2[API Request Thread 2] -->|Concurrent Reads| DB_File
    WorkerThread[Worker Background Task] -->|Atomic Append| WAL_File[(compresspro.db-wal)]
    WAL_File -.->|Automatic Checkpoint| DB_File
```\n