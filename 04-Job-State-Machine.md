# 04 — Job State Machine

All processing jobs adhere to a deterministic 10-state finite state machine governed by atomic transitions and idempotency guards.

---

## 1. Comprehensive State Transition Diagram

```mermaid
stateDiagram-v2
    [*] --> CREATED: Job Registered
    CREATED --> VALIDATING: Ingest Check
    CREATED --> REJECTED: Payload Invalid
    
    VALIDATING --> QUEUED: Signature & Quota OK
    VALIDATING --> REJECTED: Corrupt / Bomb
    
    QUEUED --> RUNNING: Worker Lease Claimed
    QUEUED --> CANCELLED: User Signal
    
    RUNNING --> FINALIZING: Transform Finished
    RUNNING --> CANCELLED: Cooperative Halt
    RUNNING --> FAILED: Engine Exception
    
    FINALIZING --> SUCCEEDED: Output Probe Passed
    FINALIZING --> FAILED: Verification Failed
    
    SUCCEEDED --> EXPIRED: Retention Window Elapsed
    FAILED --> QUEUED: Retry Policy Triggered
    
    REJECTED --> [*]
    CANCELLED --> [*]
    EXPIRED --> [*]
```

---

## 2. Cooperative Cancellation Protocol

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant API as API Handler
    participant DB as Relational DB
    participant Dispatcher as Dispatcher Queue
    participant Worker as Sandboxed Worker

    User->>API: POST /api/v1/jobs/{id}/cancel
    API->>DB: Check state: RUNNING
    API->>Dispatcher: Signal cancellation flag {job_id}
    Dispatcher-->>API: Acknowledged
    API-->>User: {"status": "cancellation_requested"}
    
    loop At Stage Boundary
        Worker->>Dispatcher: Check cancellation flag
        Dispatcher-->>Worker: Flag is ACTIVE
        Worker->>Worker: Terminate subprocess (SIGTERM)
        Worker->>Worker: Delete temporary workspace directory
        Worker->>DB: Update state: CANCELLED
    end
```\n