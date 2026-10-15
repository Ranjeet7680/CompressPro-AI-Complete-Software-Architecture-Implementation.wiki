# 09 — Storage Vault Lifecycle

The private storage vault organizes blobs across isolated prefixes with short-lived access and automated ephemeral cleanup.

---

## 1. Vault Directory Prefix Structure

```mermaid
graph TD
    Vault[storage_vault Root] --> Quar[quarantine/ - Ingested Payloads Before Validation]
    Vault --> Inputs[inputs/ - Validated Preflight Source Files]
    Vault --> Arts[artifacts/ - Verified Output Files Ready for Download]
    Vault --> Temp[temp/ - Sandboxed Workspace Directories]
```

---

## 2. Ephemeral Expiration Sweeper

```mermaid
sequenceDiagram
    autonumber
    participant Sweeper as Scheduled Cleanup Sweeper
    participant DB as Relational DB
    participant Vault as Storage Vault Filesystem

    Note over Sweeper: Runs periodically (e.g. hourly)
    Sweeper->>DB: Query FileAsset & Artifact WHERE expires_at < NOW()
    DB-->>Sweeper: List of expired records
    
    loop For Each Expired Record
        Sweeper->>Vault: Check file existence and delete blob
        Sweeper->>DB: Update status: EXPIRED (or purge row)
    end
```\n