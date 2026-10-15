# 14 — Quotas, Ledger & Billing

Resource consumption is accounted for via an append-only usage ledger rather than mutable counters.

---

## 1. Multi-Dimensional Resource Metering

```mermaid
flowchart LR
    Job[Media Job Payload] --> M1[Input / Output Bytes Metered]
    Job --> M2[CPU Worker Seconds Metered]
    Job --> M3[GPU Inference Seconds Metered]
    Job --> M4[PDF Page Count Metered]
    
    M1 & M2 & M3 & M4 --> Ledger[(Append-Only Usage Ledger Table)]
    Ledger --> PlanCheck{Plan Entitlements}
    PlanCheck -->|Within Cap| Allow[Job Approved]
    PlanCheck -->|Exceeded| Block[QUOTA_EXCEEDED Error]
```\n