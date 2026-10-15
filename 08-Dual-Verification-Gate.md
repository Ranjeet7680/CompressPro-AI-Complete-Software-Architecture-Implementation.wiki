# 08 — Dual Verification Gate

To prevent corrupted outputs from ever reaching users, CompressPro AI employs a two-pass verification gate that re-inspects outputs before committing job state.

---

## 1. Verification Decision Tree

```mermaid
flowchart TD
    Artifact[Raw Generated Output] --> CheckExists{File Exists on Disk?}
    CheckExists -->|No| Fail1[OUTPUT_VALIDATION_FAILED: Missing]
    CheckExists -->|Yes| CheckSize{Bytes > 0?}
    CheckSize -->|No| Fail2[OUTPUT_VALIDATION_FAILED: Zero Bytes]
    CheckSize -->|Yes| DecodeProbe{Decoder Re-Open Probe}
    
    DecodeProbe -->|Decode Fails| Fail3[OUTPUT_VALIDATION_FAILED: Unreadable Stream]
    DecodeProbe -->|Success| MetricComp{Metric Verification}
    
    MetricComp --> Dims[Verify Width & Height within requested bounds]
    MetricComp --> Dur[Verify Duration matches Trim within 0.5s]
    MetricComp --> Pages[Verify Output Page Count matches Extract Spec]
    
    Dims & Dur & Pages --> Commit[Calculate SHA-256 Checksum & Pass Gate]
```\n