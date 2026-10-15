# 02 — Zero-Trust Security Model

Media processing engines are high-risk attack surfaces. CompressPro AI enforces a Zero-Trust security perimeter across ingestion, parsing, command construction, and storage.

---

## 1. Multi-Layer Security Perimeter

```mermaid
flowchart TD
    Upload[Raw Ingested Payload] --> Sniff[1. Magic-Byte Sniffer]
    Sniff -->|Invalid Header| Reject1[REJECTED: Unsupported Format]
    Sniff -->|Valid| Bomb[2. Resource Bomb Check]
    Bomb -->|Pixels > 100M or Pages > 500| Reject2[REJECTED: Resource Limit Exceeded]
    Bomb -->|Clean| Sandbox[3. Unprivileged Workspace Allocation]
    
    subgraph ExecutionSandbox [Isolated Execution Sandbox]
        Sandbox --> Run[Non-Root Process]
        Run --> Args[Safe Argument Arrays - No Shell Concatenation]
        Run --> Alarm[Wall-Clock Timeout Alarm]
    end
    
    Alarm -->|Timeout Exceeded| Kill[Terminated with SIGKILL]
    Args --> Verify[4. Independent Probe & Sanity Verification]
    Verify -->|Corrupted Output| Alert[OUTPUT_VALIDATION_FAILED]
    Verify -->|Clean Output| Vault[5. Write to Private Vault with Random UUID]
```

---

## 2. Command Injection Prevention Matrix

```mermaid
flowchart LR
    subgraph UntrustedInput [Untrusted Client Input]
        P1["width: '1920; rm -rf /'"]
    end

    subgraph ValidationBarrier [Pydantic Type & Range Guard]
        V1["int(width) -> Validation Error Blocked!"]
    end

    subgraph SafeInvocation [Safe Subprocess Execution]
        A1["cmd = ['ffmpeg', '-i', in_path, '-vf', 'scale=1920:-2', out_path]"]
        A2["subprocess.run(cmd, shell=False, timeout=600)"]
    end

    UntrustedInput --> ValidationBarrier
    ValidationBarrier --> SafeInvocation
```\n