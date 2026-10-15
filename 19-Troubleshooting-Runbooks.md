# 19 — Troubleshooting & Runbooks

Operational runbooks for debugging and remediating common production scenarios.

---

## 1. Incident Remediation Flowchart

```mermaid
flowchart TD
    Alert[Incident Alert Triggered] --> Triage{Alert Category}
    
    Triage -->|Queue Backlog > Threshold| QB[Scale Worker Threads & Inspect Stuck Leases]
    Triage -->|Verification Gate Failure Spike| VG[Freeze Encoder Rollout & Rollback Worker Image]
    Triage -->|Database Lock Contention| DB[Verify WAL Mode Active & Synchronous=NORMAL]
    Triage -->|Storage Disk Pressure| SP[Trigger Immediate Ephemeral Sweeper Run]
    
    QB & VG & DB & SP --> Resolve[Verify Metrics Return to Baseline SLO]
```\n