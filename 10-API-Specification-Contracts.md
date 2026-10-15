# 10 — API Specification Contracts

CompressPro AI exposes a versioned RESTful API under `/api/v1` with JSON contracts and idempotency guarantees.

---

## 1. Upload & Job Execution Flow

```mermaid
sequenceDiagram
    autonumber
    actor Client
    participant API as /api/v1 Gateway
    participant Storage as Storage Vault
    participant Dispatcher as Async Dispatcher

    Client->>API: POST /api/v1/uploads (multipart file)
    API->>Storage: Store blob & hash SHA-256
    API-->>Client: 200 OK {"file_id": "inputs/abc.jpg"}
    
    Client->>API: POST /api/v1/jobs {"input_file_ids": ["inputs/abc.jpg"], "operation": "image.compress"}
    API->>Dispatcher: Enqueue Job
    API-->>Client: 200 OK {"job_id": "job_123", "status": "queued"}
    
    loop Every 500ms
        Client->>API: GET /api/v1/jobs/job_123
        API-->>Client: {"status": "running", "progress": {"percent": 60}}
    end
    
    Client->>API: GET /api/v1/jobs/job_123
    API-->>Client: {"status": "succeeded", "artifacts": [{"id": "art_999"}]}
    
    Client->>API: GET /api/v1/artifacts/art_999/download
    API-->>Client: 200 OK (Binary stream)
```

---

## 2. Idempotency Conflict Resolution

```mermaid
flowchart TD
    Req[POST /api/v1/jobs with Idempotency-Key] --> Lookup{Key Exists in DB?}
    Lookup -->|No| Create[Create & Register New Job]
    Lookup -->|Yes| Compare{Payload Matches Exactly?}
    Compare -->|Yes| ReturnOld[Return Existing Job Record]
    Compare -->|No| Conflict[409 Conflict: Idempotency Key Reused with Different Settings]
```\n